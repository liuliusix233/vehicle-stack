# CastSink 仪表盘 UI 显示逻辑与数据服务链路

> 适用：凯迪拉克 XT5 2025 / SA8155P / Android 12 / 3904×1320 仪表屏（display 2）
> 对应实现：CastSink v215（`com.vox.castsink`）
> 本文目标：让另一个 agent 只看这一份文档，就能理解「仪表盘画面是怎么画出来的、数据从哪来、由谁拉起、怎么切换、怎么验收」，并照着做自己的版本。

---

## 0. 结论先行

- 仪表屏不是「把手机画面投过去」，而是 **车机 App 在 display 2 上本地自绘的一整块 Canvas**。手机投屏（H.264 / :27183）只是另一条独立链路，和仪表盘 UI 无关。
- 画面入口是 `ClusterCastActivity`，它把 `DashboardView` 铺满 display 2；真正绘制在 `DashboardView.onDraw()` + `DialRenderers`。
- 设计坐标固定为 **3904×1320**，运行时按 `s = min(w/3904, h/1320)` 等比缩放并居中，所有布局常量都写在这个坐标系里。
- 数据不是单一来源，而是 **VHAL → Pi OBD → HUD 广播 / HUD TCP → HA** 的多源合并；每个源都有新鲜度窗口，断流时保留最后有效值 15 秒。
- 自动拉起由 `AutoStartService` 的点火/行车状态机负责；必须严格区分 **ACC 通电** 与 **真正着车**，否则开门或按启动键就会误占仪表屏。
- 控制面有三条：主屏 `MainActivity` 控制台、`ShellService` TCP **8888** 行协议、`EnvServer` TCP **27185**。最常用的是 `#DIAL`、`#CLUSTER`、`#AUTOSTATE`、`#THERMAL`。
- 车机入站被防火墙挡住、出站正常：所以车机主动连 Pi/HUD，不要假设 PC 能直接连车机端口；远程控制走 Tailscale / ShellBridge。

---

## 1. 运行拓扑

```
                         ┌──────────────────────────────┐
                         │  车机 display 2              │
                         │  3904 × 1320 @60Hz / 360dpi  │
                         │                              │
  BootReceiver ────────► │  ClusterCastActivity         │
  ignition / display     │    └─ DashboardView          │
  listeners              │         └─ DialRenderers     │
                         │                              │
  AutoStartService ─────►│  每 1s 状态机：ACC/着车/熄火  │
                         └──────────────┬───────────────┘
                                        │ 读
        ┌───────────────────────────────┼────────────────────────────────┐
        │                               │                                │
  ① VHAL / CarProperty          ② Pi OBD 桥                    ③ HA / 导航 / 热成像
  Car.createCar()               HTTP :8077 + UDP :18766         HTTPS /api/template
  speed/rpm/gear/...            rpm/speed/coolant/volt/...     电量/CO2/AC/海拔
        │                       UDP :18767 热成像遥测           红绿灯 Binder
        │                               │                        GPS / 坡度
        └───────────────┬───────────────┴────────────────────────┘
                        ▼
                 VehicleState / NetState / HudBus / ObdNet
                        ▼
                 DashboardView.onDraw()  (60fps)
```

### 1.1 进程内组件

| 文件 | 角色 |
| --- | --- |
| `ClusterCastActivity.kt` | display 2 的 Activity；全屏、透明、沉浸式；启动数据层与守护服务；处理 tab / 主题广播；低压保护 |
| `DashboardView.kt` | 仪表盘画布；坐标缩放、背景缓存、顶栏、动效、数据门控；60fps 重绘 |
| `DialRenderers.kt` | 5 种表盘的静态层与动态层绘制 |
| `ClusterTabs.kt` | tab 索引、颜色、`com.vox.castsink.TAB` 广播 |
| `ClusterPrefs.kt` | 表盘/背景/热成像滤镜/画幅持久化 + 热切换广播 |
| `VehicleState.kt` | 整车数据聚合、优先级、档位推算、GPS/坡度、48V、保养计时 |
| `Telemetry.kt` | HUD TCP :27188 / UDP :27186 / Pi :8080/obd 旧链路 |
| `ObdNet.kt` | Pi OBD HTTP :8077、UDP :18766、热成像 UDP :18767、Pi 发现 |
| `NetState.kt` | 公网 HA `/api/template` 单次取多值 |
| `HudBus.kt` | 收 `com.vox.hud.UPDATE` 广播；红绿灯相位 |
| `NavLightCb.kt` | 绑定厂商导航 `MapService`，只取红绿灯倒计时 |
| `ClusterDataFeed.kt` | QNX 侧 `status.json` FTP 取数；默认关闭 |
| `AutoStartService.kt` | 点火/行车状态机、自动拉起、OEM 抢屏补拉、ACC 防误占 |
| `ClusterDisplayHelper.kt` | 枚举 display、`setLaunchDisplayId` 拉起、失败回退命令 |
| `PowerGuard.kt` | 12V 低压 / 熄火 / 无数据保护 |
| `ThermalUvc.kt` | 5.8G UVC 热成像 USB 采集与伪彩 |
| `EngineHourCounter.kt` | 发动机小时 / 保养里程计时 |
| `HybridPower.kt` | 48V 轻混功率物理模型 |
| `IgnitionBeacon.kt` | 点火状态 UDP :8078 广播给 Pi |
| `EnvServer.kt` | TCP :27185 环境/屏幕 JSON + `/tab` 切页 |
| `ShellService.java` | TCP :8888 命令服务（`#DIAL` / `#CLUSTER` / `#THERMAL` / `#AUTOSTATE`） |
| `MainActivity.kt` | 主屏控制台：表盘/背景/热成像/电机声/拉起第二屏 |

### 1.2 端口速查

| 端口 | 方向 | 服务 |
| --- | --- | --- |
| 27183/TCP | 手机/PC → 车机 | 早期 H.264 投屏预览（与仪表盘无关） |
| 27185/TCP | 任意 → 车机 | EnvServer：屏幕 / build JSON + `/tab` 切页 |
| 27186/UDP | HUD → 车机 | 旧 HUD 广播兜底 |
| 27188/TCP | 车机 → HUD | 旧 HUD 逐行 JSON |
| 8077/TCP | 车机 → Pi | OBD HTTP 主链路 |
| 8080/TCP | 车机 → Pi | 旧 OBD HTTP（`/obd`） |
| 18766/UDP | Pi → 车机 | OBD 10Hz 兜底 |
| 18767/UDP | 机舱 ESP32 → 车机 | 热成像遥测（`magic=XT5T`） |
| 8078/UDP | 车机 → Pi/广播 | 点火信标 |
| 8888/TCP | 任意 → 车机 | ShellService 命令协议 |
| 21/TCP | 车机 → QNX | 集群 `status.json`（默认关闭） |
| 8443/TCP | 车机 → HA | HTTPS `/api/template` |

> 仓库里的 `software/castsink` 是早期 M1 快照，不包含上面的全部文件。**本文档按实车 v215 源码整理，缺文件时以本文档为准。**

---

## 2. 仪表屏落屏：Activity 与窗口

### 2.1 启动入口

`BootReceiver` 在 `BOOT_COMPLETED / LOCKED_BOOT_COMPLETED / QUICKBOOT_POWERON` 时启动：

- `AutoStartService`（前台服务，状态机）
- `ShellService`（TCP 8888 命令服务）
- `RelayTunnel`（可选中继）

`AutoStartService.onCreate()` 还会主动启动 `VehicleState`、`NetState`、`ClusterDataFeed`、`RelayTunnel`，这样不依赖「先打开 UI」才能读数据。

### 2.2 ClusterCastActivity 的窗口配置

```kotlin
requestWindowFeature(Window.FEATURE_NO_TITLE)
window.addFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON)
window.setFormat(PixelFormat.RGBA_8888)          // 必须：RGB_565 会让渐变出现色带
window.addFlags(WindowManager.LayoutParams.FLAG_FULLSCREEN)
window.decorView.systemUiVisibility =
    SYSTEM_UI_FLAG_FULLSCREEN or
    SYSTEM_UI_FLAG_HIDE_NAVIGATION or
    SYSTEM_UI_FLAG_IMMERSIVE_STICKY or
    SYSTEM_UI_FLAG_LAYOUT_STABLE
window.setBackgroundDrawable(ColorDrawable(Color.TRANSPARENT))
window.addFlags(WindowManager.LayoutParams.FLAG_LAYOUT_NO_LIMITS)
```

要点：

- 窗口本体透明，背景完全由 `DashboardView` 自绘；原厂 UI 在窗口背后是黑底，所以不能指望「透出原厂仪表」，必须整幅自绘。
- `RGBA_8888` 不是可选项；不设置时大面积渐变会出现明显色带。
- `FLAG_LAYOUT_NO_LIMITS` 让画布能铺到刘海/圆角/状态条区域，底部再靠渐暗羽化与原厂状态条融合。
- Activity 在 manifest 中必须 `exported="true"`，并覆盖 `configChanges`：
  `orientation|screenSize|keyboardHidden|screenLayout|density|smallestScreenSize`，否则分辨率/密度一变就重建，画面会闪。

### 2.3 拉起 display 2

首选标准 API：

```kotlin
val options = ActivityOptions.makeBasic()
options.setLaunchDisplayId(displayId)             // 本车 = 2
val i = Intent(context, ClusterCastActivity::class.java)
i.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK or Intent.FLAG_ACTIVITY_CLEAR_TASK)
context.startActivity(i, options.toBundle())
```

失败回退（普通签名在部分 OEM 上会抛 `SecurityException`）：

```bash
am start --display 2 -f 0x10000000 -n com.vox.castsink/.ClusterCastActivity
```

但 Android 12 的 **BAL（后台 Activity 启动限制）** 有一个坑：`startActivity()` 可能**不抛异常但窗口就是不出现**。所以不能以「没报错」为成功，必须在 1.6s 后检查 `ClusterState.visible`，没起来再走：

1. `AlarmManager` + `PendingIntent.getActivity(..., options)`（系统代发，绕过 BAL）
2. 高优先级全屏通知 `setFullScreenIntent(pi, true)`

两条回退都在 `AutoStartService.tryLaunch()` 里，间隔约 12s，避免风暴。

### 2.4 屏幕确认

Activity 起来后打印：

```kotlin
Log.i("ClusterCastActivity",
  "dashboard on display=" + windowManager.defaultDisplay.displayId +
  " size=" + root.width + "x" + root.height)
EnvServer.clusterViewSize = root.width.toString() + "x" + root.height
```

验收时必须同时看到：

- `displayId == 2`
- `size == 3904x1320`（或该屏幕真实分辨率）
- `EnvServer` 返回的 `clusterView` 与之一致

只看到 `displayId=0` 说明 Activity 还在主屏，不算成功。

---

## 3. 画面结构：DashboardView 怎么画

### 3.1 设计坐标系与缩放

所有布局常量都以 **3904×1320** 为基准：

```kotlin
const val DW = 3904f
const val DH = 1320f
const val CX = 1952f          // 屏幕中心

override fun onSizeChanged(w: Int, h: Int, ow: Int, oh: Int) {
    s  = minOf(w / DW, h / DH)
    ox = (w - DW * s) / 2f
    oy = (h - DH * s) / 2f
    rebuildCaches(w, h)
}

fun x(v: Float) = ox + v * s
fun y(v: Float) = oy + v * s
fun d(v: Float) = v * s
```

这样同一套代码可以适配 3904×1320、以及未来不同分辨率的屏幕；缩放后居中，不会拉伸变形。

### 3.2 固定安全区

本车方向盘环、原厂 TBT 导航、原厂底部状态条会遮挡部分区域，当前布局按实拍标定：

| 区域 | 坐标/范围 | 用途 |
| --- | --- | --- |
| 左外缘 | `x < 546` | 避让方向盘环，禁止放主信息 |
| 右外缘 | `x > 3358` | 同上 |
| 顶部中央 | `x ∈ [1240, 2664], y < 260` | 留给原厂 TBT 导航 |
| 中央下部 | `x ∈ [1240, 2664], y > 895` | 留给原厂 ACC / 车速 |
| 底部状态条 | `y > 1090` | 渐暗羽化，融合原厂状态条 |
| 三主表中心 | `x = 960 / 1952 / 2944` | GT 炮筒三联表 |

> 这些不是审美参数，是**实车安全区**。换车型必须重新实拍标定，不能直接照抄。

### 3.3 分层顺序

`DashboardView.onDraw()` 的绘制顺序是固定的：

1. **bgCache**：预烘焙背景 + 静态表盘层（玻璃卡片、刻度、装饰线、文字标题）
2. **动态光晕 aura**：整屏径向渐变，按转速/功率/48V 充放变色
3. **顶栏 topBar**：OBD / HA / 中继 / CAN 节点 + 时钟 + 热成像状态徽章
4. **DialRenderers.drawDynamic()**：当前表盘的动态数值、指针、进度条、波形
5. `postInvalidateDelayed(16)` → 约 60fps

为什么分两层：

- 背景渐变、噪点、玻璃卡片、刻度这些**每帧不变**，烘焙到 `bgCache` 后每帧只 `drawBitmap`，避免 60fps 重复画几百条线。
- 动态层只画变化的部分，所有 `Paint` / `Path` / `RectF` 在类里预分配，`onDraw` 内不 new 对象，防止 GC 抖动。

### 3.4 背景主题（4 种）

`ClusterPrefs.BG_NAMES`：

| 值 | 名称 | 适用 |
| --- | --- | --- |
| 0 | 暗夜黑 `BG_OLED` | OLED 纯黑，最省电、对比最高 |
| 1 | 原厂蓝 `BG_OEM_BLUE` | 默认；接近原厂蓝黑氛围 |
| 2 | 浅影灰 `BG_LIGHT_ADAPT` | 原厂壁纸偏亮时，增加底部/中央暗角保证可读 |
| 3 | 暖炭金 `BG_WARM_CARBON` | 暖色碳纤氛围，金色强调 |

每个主题是一组 `BgTheme`：背景 4 段渐变、顶部光晕、卡片透明度、边框、文字/弱化色、轨道色、强调色、是否加底部/中央 scrim。切换主题会 `rebuildCaches()` 并 `invalidate()`。

### 3.5 表盘（5 种）

`ClusterPrefs.DIAL_NAMES`：

| 值 | 名称 | 核心内容 |
| --- | --- | --- |
| 0 | GT 炮筒 | 三联大圆表：左 48V MHEV 双极弧 + SOC，中 270° 转速表 + 换挡灯，右 PACK 总电量 + 12V 环，涡轮小表，下部油温/水温/负荷/CO2 |
| 1 | RS 飞翼 | 对称双掠翼 + 28 叶 + 12 段向心换挡灯；RPM/POWER/ASSIST/REGEN/THR/BOOST/油温/水温/负荷/海拔/48V SOC |
| 2 | 极简天际 | 发光地平线 + 30s 48V 波形 + 高可读巡航参数；RPM/功率/海拔/油温水温/负荷/CO2/涡轮/电站 |
| 3 | 露营电站 | 倒 U 全景指令桥；2000E + 1000M 能量流、AC、CO2、俯仰、12V、保养/里程/发动机小时 |
| 4 | 热成像 | 5.8G UVC 全屏热成像 + 右侧遥测；6 种伪彩、完整/铺满两种画幅 |

#### 3.5.1 GT 炮筒（DIAL_CHRONO）

- 左表 `(960, 594) r=264`：240° 双极弧，左 ASSIST、右 REGEN；内圈 SOC。
- 中表 `(1952, 622) r=244`：270° 转速，0–8000 RPM；红线 ≥6200；换挡 LED 从 4500 起每 300 一个，共 9 颗。
- 右表 `(2944, 594) r=264`：240° PACK 总电量；内圈 12V。
- 涡轮小表 `(2444, 470) r=84`：BOOST -0.80 ~ +1.60 bar。
- 红绿灯圆环 `(1460, 470)`：读 `HudBus.lightNow()`，红/绿/黄 + 剩余秒。
- 下部左卡片：油温 / 水温 / 发动机负荷；下部右卡片：舱内 CO2。
- 其余：档位、车速、功率、海拔、坡度、电站输入/输出/预计充满。

#### 3.5.2 RS 飞翼（DIAL_RUNWAY）

- 双掠翼造型，28 叶；12 段向心换挡灯。
- 主数据：RPM ×1000、POWER kW、ASSIST/REGEN、THR、TURBO BOOST、OIL TEMP、COOLANT、ENG LOAD、ALTITUDE、48V SOC。
- 赛道高对比告警；红绿灯圆环；俯仰仪 + 坡度。
- 适合想要「性能车」观感、且能接受信息密度较高的场景。

#### 3.5.3 极简天际（DIAL_HORIZON）

- 中央发光地平线；30 秒 48V 功率波形（每 500ms 采样，60 点环形缓冲）。
- RPM ×1000、ENGINE OUTPUT、ALTITUDE、OIL/COOL、ENG LOAD、CABIN CO2、TURBO BOOST、POWER PACK 3056Wh。
- 额外显示 ODO / ENG HRS。
- 适合巡航、想看能量流但不想要太多表盘的用户。

#### 3.5.4 露营电站（DIAL_CAMP）

- 倒 U 全景指令桥。
- 2000E（2048Wh）+ 1000M 分体电量；PACK CORE；INVERTER；AC 状态；INPUT/SDC；NET 功率。
- CABIN AIR & POWERTRAIN：CO2、油温、水温、环境温度、进气温度。
- TERRAIN PITCH：俯仰 + 坡度 + 海拔。
- 12V AUX BATTERY GUARD：电压 + LOW/CHARGING/NORMAL。
- EXPEDITION LOG：ODO / SERVICE / ENG HRS。
- 适合露营、驻车用电场景。

#### 3.5.5 热成像（DIAL_THERMAL）

- 全屏绘制 `ThermalUvc` 的 Bitmap；支持 6 种伪彩：
  `黄红热警 / 玫红热警 / 暗底夜视 / 铁红伪彩 / 战术绿视 / 原始直出`。
- 画幅两种：`完整`（FIT，保留全画面）/ `铺满`（FILL，裁切填满）。
- 右列遥测：车速、RPM、档位、SOC、12V、BOOST、坡度、环境温度、里程。
- 状态徽章：`IR ON / IR AUTO / IR OFF / IR STBY / IR NO VID / IR LOST`；失联时显示秒数并闪烁。
- 只在当前表盘为热成像且 View 可见时启动 UVC；`onPause` **不能**停（焦点切到主屏时 display 2 仍然可见），只有 `onStop` / 不可见 / 切走表盘才停。
- USB 权限：首次插入 5.8G 接收器需要用户点「允许」；主屏控制台有「授权USB」按钮。

### 3.6 顶栏状态

`topBar()` 从左到右：

| 节点 | 判定 | 含义 |
| --- | --- | --- |
| OBD | `ObdNet.ok || ObdBt.connected` | OBD 数据在线 |
| HA | `NetState.ok && now-lastOk < 15s` | 公网 HA 在线；超时为 HA STALE/OFF |
| 中继 | `ObdBt.connected` / `ObdNet.linkMode` | `BT` / `PI LAN` / `PI TS` / `PI UDP` / `PI WAIT` |
| CAN | `VehicleState.canCount > 0` | VHAL 当前能读到的属性数 |
| 时钟 | 右上 `x=3156, y=184` | `HH:mm`；日期在 y=220 |

热成像徽章在 `x∈[554,738], y=158`，不侵入中央 TBT 导航区。

### 3.7 动效与数据门控

- **转速平滑**：`smoothRpm` 一阶低通，时间常数 55ms；峰值保持 900ms，之后按 2400 RPM/s 回落。
- **涡轮平滑**：80ms；峰值保持 1200ms，之后按 0.55 bar/s 回落。
- **48V 平滑**：100ms；每 500ms 采样进 60 点环形缓冲，供天际 30s 波形。
- **断流保持**：`VehicleState` 保留最后有效 speed/rpm 15 秒，避免 0.5–6s 抖动导致整屏闪。
- **整屏熄灭**：连续 600 秒既无车速也无 HA 新鲜数据 → 画纯黑，停止动态绘制；这是熄火锁车后的省电策略。
- **可见性**：`onVisibilityChanged(VISIBLE)` 重置帧时间、应用主题；不可见时停热成像。

### 3.8 Tab 与切页

`ClusterTabs` 定义 5 个索引：

| 索引 | 名称 | 当前状态 |
| --- | --- | --- |
| 0 | 经典仪表 | 唯一有内容的页，挂 `DashboardView` |
| 1 | 驾驶辅助 | 预留空页 |
| 2 | 速度视图 | 预留空页 |
| 3 | 地图视图 | 预留空页 |
| 4 | 原厂仪表 | 退出本 Activity，交还原厂仪表 |

- `ClusterCastActivity.showTab()` 只改 `ClusterTabs.index` 和内容槽子 View 的 visibility，**不重建 View、不重启数据链路**。
- v215 的内容槽只放了 `DashboardView` 一个子 View，所以 1–3 当前是预留页；扩展时把新 View 加进 slot 即可，数据层不用动。
- 切到 4 会 `finishAndRemoveTask()`，并置 `ClusterState.userDismissed=true`，本次行车不再自动拉起。
- 没有屏幕触摸时，用方向盘/键盘 `DPAD_UP/DOWN` 切页，`DPAD_CENTER/ENTER` 选中；v215 没有常驻的屏幕侧边栏。
- 外部切页：广播 `com.vox.castsink.TAB`（extra `index`）或 EnvServer `GET /tab?set=N`。

---

## 4. 数据层：谁提供什么

### 4.1 优先级总表

| 数据 | 第一优先 | 第二优先 | 第三优先 | 备注 |
| --- | --- | --- | --- | --- |
| 车速 | VHAL `PERF_VEHICLE_SPEED` | `HudBus` / `ObdNet` | `Telemetry`（HUD TCP/HTTP） | m/s → km/h 要 ×3.6 |
| 转速 | VHAL `ENGINE_RPM` | `HudBus` / `ObdNet` | `Telemetry` | 本车 VHAL RPM 实测可能为空，主要靠 OBD |
| 档位 | VHAL `CURRENT_GEAR/GEAR_SELECTION` | 由 speed/rpm 推算 | — | 位掩码 1=N 2=R 4=P 8=D，16=D1 |
| 水温 | VHAL `COOLANT_TEMP` | `ObdNet.obdCoolant` | — | |
| 发动机负荷 | VHAL `ENGINE_LOAD` | `ObdNet.obdLoad` | — | |
| 里程 | VHAL `PERF_ODOMETER` | `ObdNet.obdOdoKm` | `Telemetry.odo` | 单位换算 /1000 |
| 12V | `ObdNet.obdVolt` | — | — | 6–20V 才接受 |
| SOC | `ObdNet.obdSoc` | — | — | 0–100 |
| 功率 | `ObdNet.obdKw` 实测 | 负荷×转速估算 | — | 估算只作兜底 |
| 48V | VHAL `EV_BATTERY_INSTANTANEOUS_CHARGE_RATE` | `HybridPower` 模型 | — | +充 -放，单位 W |
| 电站 | `ObdNet` 的 `ps_in/ps_out/ps_total` | `NetState` HA | 本地 2000E+1000M 加权 | |

### 4.2 VHAL / CarProperty

`VehicleState.CarProps` 用反射拿 `android.car.Car`，不硬编码属性 ID，而是从 `VehiclePropertyIds` 按名字取：

```kotlin
PERF_VEHICLE_SPEED, ENGINE_RPM, GEAR, COOLANT_TEMP, ENGINE_LOAD,
THROTTLE_POSITION, PERF_ODOMETER, EV_BATTERY_LEVEL, FUEL_LEVEL,
EV_BATTERY_INSTANTANEOUS_CHARGE_RATE, RANGE_REMAINING,
CURRENT_GEAR, GEAR_SELECTION, INFO_FUEL_CAPACITY,
IGNITION_STATE, PARKING_BRAKE_ON
```

- 先尝试 `registerCallback` 订阅；订阅成功轮询 250ms，失败 50ms。
- 车速原始单位 m/s，`carSpeed = value * 3.6f`。
- 里程/油量/续航原始单位毫米/毫升，显示前 /1000。
- 档位是位掩码：
  `1=N, 2=R, 4=P, 8=D, 16=D1, 32=D2 ...`
  `CURRENT_GEAR` 优先；没有时用 `GEAR_SELECTION`，再没有就按 speed/rpm 最近邻推算。
- **不要抄网上的固定 ID**：不同车型/车机版本 ID 会差 1–2；必须运行时按名字枚举，并确认能读到值。

### 4.3 Pi OBD 桥

现车有两套 Pi 侧服务，端口不同，按部署版本选择：

| 链路 | 地址 | 数据 |
| --- | --- | --- |
| `ObdNet` HTTP | `http://<PI_LAN_IP>:8077/` | JSON：`ok/rpm/speed/odo/soc/volt/fuel/amb/oil/intake/run/b2000/ps_in/sdc_in/ps_out/ps_total/ps_temp/thr/cool/alt/load/boost_bar/kw/tq_nm/timing/kr/tft/oil_kpa/thermal/hz` |
| `ObdNet` UDP | `:18766` | 10Hz 兜底：`rpm/speed_kmh/coolant_c/volt` |
| `ObdNet` 热成像 UDP | `:18767` | `magic=XT5T`，`open/relay/mode/ign/rssi/ip` |
| `Telemetry` HTTP | `http://<PI_LAN_IP>:8080/obd` | 旧 HUD 链路：`speed/rpm/coolantTemp/odo/engineLoad/throttlePos/ambientTemp/fuelLevelHA` |
| `Telemetry` TCP | `:27188` | 车机主动连 HUD，逐行 JSON |
| `Telemetry` UDP | `:27186` | 广播兜底 |

`ObdNet` 的发现逻辑：

1. 优先用 SharedPreferences 里保存的上次 Pi IP。
2. 其次 UDP :18766 收到谁，就把谁记为 Pi（并持久化）。
3. HTTP 全失败时，并发扫描本机 WiFi 的 /24：
   - 优先 `wlan*`，其次 `swlan*` / `ap*`；
   - 先扫 DHCP 常见段 `.100..160`，再 `.2..99`、`.161..254`、网关；
   - 64 线程，TCP 450ms + HTTP 校验（响应必须包含 `"rpm"` 和 `"ok"`）；
   - 每 15s 最多一轮，避免风暴。
4. 已知通道连续失败 <3 次时原地粘性重试，不触发全网段扫描。

**重要**：车机入站被防火墙全挡，出站正常。所以是「车机 → Pi」；不要让 Pi 主动连车机端口。

### 4.4 HUD 广播

`HudBus` 监听：

```
action: com.vox.hud.UPDATE
extra:  "json" -> {"speed":..., "rpm":..., "gear":"..."}
```

- 新鲜窗口 8 秒；有数据就写 `obdSpeed/obdRpm`，优先级高于 `Telemetry`。
- 这条链路绕开蓝牙配对和权限，适合 HUD App 已经读 OBD 的场景。

### 4.5 公网 HA

`NetState` 每秒 POST 一次：

```
POST https://<HA_HOST>:8443/api/template
Authorization: Bearer <HA_TOKEN>
Content-Type: application/json

{"template":"{{ states('sensor.<PACK_TOTAL>') }}|{{ states('sensor.<POWER_STATION_A>') }}|..."}
```

一次取 13 个值，避免拉整包 `/api/states`（600KB）和 10 次串行请求：

```
pack|b2000|b1000|inW|outW|acW|acOn|co2|cabinT|loadW|altitude|gpsStatus|miniOutW
```

- `acOn` 是 `input_boolean.<AC_SWITCH>` 的 `on/off`。
- 数据新鲜窗口 15 秒；失败退避 2s → 5s → 10s，成功立即回 1s。
- `HaTrust` 只放开证书链校验，主机名校验仍由 `HttpsURLConnection` 默认完成；不要把它改成「信任所有证书」。
- **Token 不入库**：生产 Token 从本地 secrets / 构建常量注入；仓库只保留占位符。本文档不提供 Token。

### 4.6 QNX 集群 status.json（默认关闭）

`ClusterDataFeed` 通过 FTP 读：

```
root@<QNX_IP>:21
/var/paper/ct5-theme-controller-v1/modules/dashboard20261102v52/runtime/status.json
```

字段：`vehicle_info.fields.*.raw`（coolant/range/fuel/tireFL/FR/RL/RR/gear/avgConsumption）、`signals.speed/rpm_text/connected`、`custom_nodes_count`。

**硬约束**：默认 `enabled = false`。QNX 单会话 ftpd 被高频连接会触发 inetd 限流，约 40 秒可把原厂壁纸/主题服务打到约 10 分钟熔断。若必须启用：

- 轮询间隔 ≥5 秒（推荐 10–30 秒）；
- 每次完整走 `220 → USER/PASS → TYPE I → PASV → RETR → 226 → QUIT`；
- 失败 30 秒退避，禁止后台高频轰炸。

### 4.7 导航红绿灯

`NavLightCb` 绑定厂商导航：

```
package: com.sgm.navi.hmi
service: com.sgm.navi.exportservice.MapService
pool:    com.sgm.navi.mapservice.IBinderPool
api:     com.sgm.navi.mapservice.common.INaviAutoApiBinder
callback:com.sgm.navi.mapservice.common.INaviAutoCountDownLightCallback
transact: 4（取子 binder）→ 3（注册 light 回调）
```

回调里是 UTF-16LE 文本，解析 `mLightInfo.mLightStates[]`：

- `mStime/mEtime`：相位起止秒；
- `mLightType`：2=红，3=绿，4=黄；
- `mPosition.mLat/mLon`：路口坐标。

整张相位表保留，`HudBus.lightNow()` 按当前时间推算剩余秒；60 秒无推送自动消失。绑定限流 ≤3 次/分钟；运行时可用 `#NAVLIGHT on|off` 急停。

### 4.8 GPS / 海拔 / 坡度

- `LocationManager.GPS_PROVIDER`，2 秒更新；回调放专用 `HandlerThread`，不在主线程。
- 冷启动先吃 `getLastKnownLocation`。
- 每 10 秒把坐标 + 坐标年龄 `pushGeo(lat, lon, ageMs)` 推给 Pi；Pi 用 open-elevation 查海拔。
- 海拔优先级：车机 GNSS > Pi `alt` > HA `sensor.<HUD_GPS_ALTITUDE>`（必须验 `gpsStatus` 含 fix，否则 -1 会抢占）。
- 坡度：4 秒窗口内「高度差 / 里程差」×100，限幅 ±30%；GNSS 直算 LPF 0.4，API 海拔 LPF 0.25，且要求行驶 ≥20m（API ≥150m）。

### 4.9 48V 轻混

- 若 VHAL 的 `EV_BATTERY_INSTANTANEOUS_CHARGE_RATE` 有真实非零值，直接用它（+充 -放，W）。
- 否则走 `HybridPower` 第一性原理模型：整备质量、风阻、滚阻、加速项 + SOC 锚点修正；0.45kWh 包。
- **这是估算，不是实测**；不要拿它做保养/质保结论。详见 `docs/48V-HYBRID.md`。

### 4.10 发动机小时 / 保养

`EngineHourCounter`：

- `rpm > 0` 时累计秒数，30 秒落盘 SharedPreferences；
- 首次运行写入种子值；
- `getServiceKm(odo)` = 当前里程 - 保养基线里程；
- 种子/基线按自己车改，不要照抄本文档或源码里的个人数值。

### 4.11 热成像链路

- USB UVC 接收器（5.8G，常见 MacroSilicon MS2109 `534d:0021`），Android `UsbManager` + `libuvc_tiny.so` isochronous 采集。
- MJPEG 帧；部分固件缺 DHT，代码内置标准 Huffman 表注入。
- 原生 `nativeEnhanceArgb` 做伪彩/增强；6 种 palette。
- 状态：`IDLE / NO_DEV / NO_PERM / OPENING / STREAMING / ERROR`；失败原因写 `detail`。
- 机舱 ESP32 v2 通过 UDP :18767 发 1Hz 遥测（`magic=XT5T`），Pi :8077 的 `thermal` 字段也会带；失联 5.5 秒判 `IR LOST`。

### 4.12 点火信标

`IgnitionBeacon` 每 2 秒（或状态变化立即）向 `255.255.255.255:8078` 和 Pi 单播地址发：

```json
{"v":1,"src":"castsink","ignition":1,"ts":<epoch_ms>}
```

消费端是 Pi 的 `obd_http.py`：点火 ON 强制醒，OFF 允许睡；60 秒收不到信标回退电压判据。

---

## 5. 自动拉起状态机（AutoStartService）

这是整套系统最容易出错的部分，单独讲。

### 5.1 点火状态定义

AAOS `VehicleIgnitionState`：

| 值 | 含义 | 是否算着车 |
| --- | --- | --- |
| 1 | LOCK | 否 |
| 2 | OFF | 否 |
| 3 | ACC（通电不启动） | 否 |
| 4 | ON（点火运行） | 是 |
| 5 | START（启动） | 是 |

PATAC 广播 `patac.vehicle.ignition.onchange`：`0=OFF, 1/4=ON`。

`DriveSession.isIgnitionRun()`：

```kotlin
if (vhalIgn >= 4) return true
if (vhalIgn in 1..3) return false
return patacIgn == 1 || patacIgn == 4
```

### 5.2 会话判定

- 着车条件：`rpm >= 400` 或 `speed > 2`，或 ignition 明确 ON/START。
- `rpm >= 400` 需持续 1.5 秒；仅 ignition 需持续 2.5 秒。
- 会话结束：
  - 明确 LOCK/OFF/ACC 且持续 8 秒；或
  - 静止（speed ≤1）且电压 <12.6V 且持续 600 秒。
- 自动启停（等红灯 rpm=0）时 ignition 仍是 4，不会误复位。

### 5.3 拉起流程

1. 着车上升沿 → 延迟 **2.5 秒** 拉起，避开 GM 原厂仪表开机动画抢 Display 2。
2. `tryLaunch()` 有 6 秒节流，避免重复拉起。
3. 目标屏选择：
   - 先 `DISPLAY_CATEGORY_PRESENTATION` 中 `STATE_ON` 的屏；
   - 再枚举全部非 0 且 `STATE_ON` 的屏；
   - 第一个作为目标，默认 `clusterDisplayId = 2`。
4. `launchOnDisplayOk()` 成功只代表 API 没抛异常；**1.6 秒后验证 `ClusterState.visible`**。
5. 若没起来且仍在行车会话：`AlarmManager` + 全屏通知双回退，间隔 12 秒。
6. 着车后 90 秒内，若被原厂启动画面顶掉，自动补拉最多 8 次。
7. DisplayListener：新屏加入 / Display 2 亮屏 → 1.2–1.5 秒后补拉。
8. `ACTION_SCREEN_ON`：行车会话中且不可见 → 1.5 秒后补拉。
9. `CarPowerManager`：state 6=ON 补拉；7/10/1=休眠/关机 → 发 `FINISH_CLUSTER` 关闭仪表。

### 5.4 ACC 防误占

- 非着车态且处于 ACC/OFF，若仪表残留可见，持续 **6 秒** 自动关闭，交还原厂。
- 手动调试有 **5 分钟宽限**：`ClusterState.markManualLaunch()` 后 5 分钟内不自动清理。
- 熄火/低压时 `ClusterCastActivity` 里的 `PowerGuard` 只 `finishAndRemoveTask()` 关闭 Activity，**绝不 stop AutoStartService、绝不杀进程**；否则下次着车无法自动拉起。
- 注意：`MainActivity` 里另有一段调试用 guard 会 `stopService` + `killProcess`，那是主屏控制台的旧逻辑，**不要照搬到仪表守护链路**。

### 5.5 状态观测

`#AUTOSTATE` 返回：

```
visible=... driveActive=... dismissed=...
driveAge=...s lastReason=... direct=... verify=...
fallbackUsed=... rpm=... speed=... volt=...
ign=... patacIgn=...
  <最近 24 条事件>
```

排查自动拉起时先看这个，不要靠猜。

---

## 6. 控制面与运维命令

### 6.1 ShellService（TCP 8888）

行协议，一行一条命令，返回文本。与仪表盘相关的：

| 命令 | 作用 |
| --- | --- |
| `#DIAL` | 查询当前表盘/背景 |
| `#DIAL 3` | 切到表盘 3（露营电站） |
| `#DIAL camp` | 按名字切表盘 |
| `#DIAL 1 oled` | 表盘 1 + 背景 0 |
| `#CLUSTER LIST` | 解析 `dumpsys display`，列出屏幕并标记 cluster 候选 |
| `#CLUSTER START [id]` | 拉起 `ClusterCastActivity`；先 in-app，再 `am start --display`，失败可 `su -c` |
| `#CLUSTER STOP` | 广播 `com.vox.castsink.FINISH_CLUSTER` |
| `#CLUSTER PROBE` | 诊断 uid / su / SDK / dumpsys 可读性 |
| `#AUTOSTATE` | 自动拉起状态机快照 |
| `#THERMAL status\|start\|stop\|perm\|snap\|pal N\|crop N` | 热成像控制 |
| `#NAVLIGHT on\|off` | 红绿灯绑定急停 |
| `#BUSPAUSE on\|off` | 暂停 VHAL/OBD/HA 轮询，排查用 |
| `#HYB` | 48V 内部值（soc/hybW/canW/Wh） |

### 6.2 EnvServer（TCP 27185）

- 直接连上不发请求 → 返回环境 JSON：build、`clusterView`、`tab`、telemetry、全部 display 的 id/name/state/realSize/density/mode/modes。
- HTTP 风格请求：
  - `GET /tab?set=3` → 切到 tab 3
  - `GET /tab?next=1` / `next=0` → 下一页/上一页

这是最轻的「不装 adb 也能读屏幕参数」的通道。

### 6.3 广播

| Action | Extra | 作用 |
| --- | --- | --- |
| `com.vox.castsink.TAB` | `index` int | 切 tab |
| `com.vox.castsink.FINISH_CLUSTER` | — | 关闭仪表 Activity |
| `com.vox.castsink.STYLE_CHANGE` | — | 主题/热成像样式已变，View 重新加载 |
| `com.vox.castsink.USB_THERMAL_PERM` | — | USB 权限结果 |
| `com.vox.hud.UPDATE` | `json` string | HUD 车速/转速广播 |

### 6.4 主屏控制台（MainActivity）

- 5 个表盘按钮 + 4 个背景按钮；
- 热成像：授权 USB / 滤镜 / 画幅；
- 电机声开关 + 音量 ±5%；
- 「拉起第二屏」按钮；
- 启动时自动尝试 display 2 三次，失败提示手动重试；
- 底部状态行实时显示：当前表盘/背景/48V 功率/SOC。

---

## 7. 构建、部署、验收

### 7.1 构建

源码是 Kotlin + 少量 Java 混合：

```bash
export ANDROID_TOOLS=/path/to/android-tools
# 需要：kotlinc/、android-sdk/platforms/android-27/android.jar、
#       android-sdk/build-tools/29.0.3、debug.keystore
cd software/castsink
./build.sh
# 产物：dist/CastSink.apk
```

流程：`kotlinc → classes.jar → javac → d8 → aapt → zipalign → apksigner`。
最低/目标 SDK 27（Android 8.1），实车 Android 12。热成像需要把 `libuvc_tiny.so` 打进 `lib/arm64-v8a/`。

> 仓库里的 `software/castsink/build.sh` 是早期 M1 版本；v215 还编译 `ThermalUvc`、`DialRenderers`、`ClusterDataFeed` 等文件，并打包 `jniLibs`。以实车构建脚本为准。

### 7.2 部署（没有 ADB）

车机开不了 ADB，正确路径：

1. 通过 ShellBridge / 文件通道把 APK 推到 `/sdcard/Download/CastSink.apk`。
2. 触发 MediaStore 扫描（否则文件管理器可能看到 0B / pending）：
   `content://media/external/file` 的 `scan_file`，或让车机媒体扫描器扫到。
3. 在车机文件管理器里手动点安装。
4. 首次启动授予：蓝牙、定位、相机、存储、USB（热成像）。
5. 不要用 `#INSTALLB64`（已禁用/不可靠）。

### 7.3 验收清单

| 项 | 命令/观察 | 通过标准 |
| --- | --- | --- |
| 屏幕 | `#CLUSTER LIST` | 能看到 id=2，3904×1320，60Hz，360dpi |
| 落屏 | `#CLUSTER START 2` + `#AUTOSTATE` | `visible=true`，日志 display=2，size=3904x1320 |
| 环境 | `nc <car-ip> 27185` | JSON 中 `clusterView=3904x1320`，`tab=0` |
| 表盘 | `#DIAL 0..4` | 5 种表盘都能切，无黑屏/错位 |
| 背景 | `#DIAL <dial> 0..3` | 4 种明度适配都正常，底部状态条不糊 |
| 数据 | `#AUTOSTATE` / `#HYB` | rpm/speed/volt 有值，48V 有功率或明确无数据 |
| 自动拉起 | 着车/熄火/ACC 反复 | 着车 ~3s 内出现；ACC 不出现；残留 6s 自动退 |
| OEM 抢屏 | 冷启动观察 | 被顶掉后能自动补拉，最多 8 次 |
| 低压保护 | 低压/熄火等待 | Activity 关闭、服务仍活、下次着车能起 |
| 热成像 | `#THERMAL status` | STREAMING，有 FPS；切走表盘会停 |
| 红绿灯 | 靠近路口 | 圆环出现红/绿/黄 + 倒计时，离开 60s 消失 |

---

## 8. 已知坑与硬约束

1. **display 2 不一定出现在 PRESENTATION 分类里**。要枚举全部 display，排除 0，按 state/name/type 选；本车最终确认 id=2。
2. **`setLaunchDisplayId` 可能抛 SecurityException**。必须保留 `am start --display` 回退。
3. **Android 12 BAL 会「假成功」**。`startActivity` 不抛异常但窗口不出现；必须 1.6s 后验证 `visible`，再走 AlarmManager / 全屏通知。
4. **ACC ≠ 着车**。只按 ignition 或只按电压都会误判；必须 rpm/speed/ignition 联合，且 ACC 残留 6s 自动退。
5. **`onPause` 不能停热成像**。多屏焦点切到主屏时 display 2 仍可见；只有 `onStop` / 不可见 / 切走表盘才停。
6. **QNX ftpd 是单会话 + inetd 限流**。900ms 轮询约 40s 就能打爆；默认关闭，必须启用时 ≥5s 并完整 QUIT。
7. **HA 证书链在 Android 12 会报 Chain validation failed**。`HaTrust` 只放开链校验，主机名仍校验；不要信任所有证书。
8. **AP 会过滤客户端广播**。UDP 广播收不到时改单播/TCP；车机→Pi 方向是通的，反向不一定。
9. **Pi DHCP IP 会漂**。必须 UDP 发现 + 持久化 + HTTP 校验，不能写死。
10. **`onDraw` 里不要 new 对象**。Paint/Path/RectF 预分配；背景/静态层缓存；否则 60fps 会 GC 抖动。
11. **RGB_565 会让渐变出色带**。窗口必须 `RGBA_8888`。
12. **窗口背后是黑底**。原厂 UI 不会透出来；仪表必须整幅自绘。
13. **`configChanges` 不全会重建 Activity**。分辨率/密度变化会闪屏，必须覆盖 screenSize/density/screenLayout/smallestScreenSize。
14. **低压保护只关 Activity，不杀服务**。杀了 AutoStartService 下次着车不会自动拉起。
15. **Token / 密钥不入库**。HA Token、任何私钥、车架号、精确 GPS 轨迹都不要提交；文档只写字段和协议。

---

## 9. 给另一个 agent 的复刻顺序

1. **先确认屏幕**：用 `dumpsys display` / `#CLUSTER LIST` / `EnvServer` 拿到第二屏 id、分辨率、density、刷新率；确认 Activity 能真的落在第二屏。
2. **先做落屏，不碰数据**：一个全屏、透明、RGBA_8888 的 Activity + 纯色/网格 Canvas，验证 60fps 和 scaling。
3. **做数据 Hub**：一个单例保存 speed/rpm/gear/volt/soc/…，所有字段默认 -1，UI 显示 `--`；实现 15s 断流保持。
4. **按优先级接源**：
   - 先 VHAL（车速/档位/水温/负荷/里程）；
   - 再 Pi OBD HTTP + UDP（转速/电压/SOC/功率）；
   - 再 HUD 广播（如果已有 HUD App）；
   - 最后 HA（电站/CO2/AC/海拔）。
5. **做表盘**：先做一种（建议 GT 炮筒），把静态层缓存、动态层、顶栏、安全区跑通；再扩展其余 4 种。
6. **做自动拉起**：点火/ACC 状态机 + 2.5s 延迟 + 1.6s 验证 + AlarmManager/全屏通知回退 + 90s 补拉。
7. **做控制面**：`#DIAL`、`#CLUSTER`、`#AUTOSTATE`、EnvServer `/tab`。
8. **做保护**：PowerGuard 低压/熄火/无数据；只关 Activity，不杀守护。
9. **做验收**：按第 7.3 节逐项实测；没有实车就算没完成。

---

## 10. 源码索引（v215）

| 主题 | 文件 |
| --- | --- |
| 落屏 / 窗口 / tab / 主题广播 | `ClusterCastActivity.kt` |
| 画布 / 背景缓存 / 顶栏 / 动效 | `DashboardView.kt` |
| 5 种表盘 | `DialRenderers.kt` |
| tab 注册表 | `ClusterTabs.kt` |
| 表盘/背景/热成像配置 | `ClusterPrefs.kt` |
| 数据聚合/优先级/档位/坡度/48V | `VehicleState.kt` |
| HUD TCP/UDP/旧 HTTP | `Telemetry.kt` |
| Pi OBD / 热成像 UDP / 发现 | `ObdNet.kt` |
| HA 模板 | `NetState.kt` |
| HUD 广播 / 红绿灯相位 | `HudBus.kt` |
| 导航 Binder | `NavLightCb.kt` |
| QNX status.json | `ClusterDataFeed.kt` |
| 自动拉起 / 点火状态机 | `AutoStartService.kt` |
| 屏幕枚举 / 拉起 / 回退 | `ClusterDisplayHelper.kt` |
| 低压保护 | `PowerGuard.kt` |
| 热成像 UVC | `ThermalUvc.kt` |
| 发动机小时 | `EngineHourCounter.kt` |
| 48V 模型 | `HybridPower.kt` |
| 点火信标 | `IgnitionBeacon.kt` |
| 环境 / tab HTTP | `EnvServer.kt` |
| 命令服务 | `ShellService.java` |
| 主屏控制台 | `MainActivity.kt` |

---

## 11. 脱敏说明

本文档不包含：

- HA 长期 Token、任何 API Key / 私钥 / 密码；
- 车架号、车牌、精确 GPS 轨迹；
- 个人保养里程/发动机小时种子值；
- 真实公网域名、固定公网 IP。

示例中的 `<HA_HOST>`、`<HA_TOKEN>`、`<PI_LAN_IP>`、`<PI_TS_IP>`、`<QNX_IP>` 以及 `sensor.<...>` / `input_boolean.<...>` 都要替换成读者自己的环境。生产 Token 应放在本地 secrets 或构建注入，不要提交到仓库。
