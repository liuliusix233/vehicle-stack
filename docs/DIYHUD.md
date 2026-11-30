# DIYHUD 960×240（浏览器 kiosk 版）

> 供参考的完整技术档案。仓库内另有更新更省内存的 `fb_dash.py`（PIL 直写 `/dev/fb0`，240×960 竖屏）——实际车上跑的是后者；本页记录 960×240 浏览器方案的数据链路与版式规格。

Pi 上运行、Pi 显示器全屏显示的驾驶 HUD。深色路网 + 车速/挡位 + 红绿灯倒计时 + 导航区。

## 目录

| 文件 | 作用 |
|---|---|
| `index.html` | 单文件 HUD（canvas 绘制，960×240 逻辑分辨率，按 DPR 缩放） |
| `tile_server.py` | 本地 HTTP 服务（页面 + `/t/{z}/{x}/{y}.png` 深色路网瓦片，磁盘缓存） |
| `pi/bridge.py` | 数据桥：**借用**已有 OBD 桥 `:8077` 的 JSON → `state.json` |
| `pi/kiosk.sh` | 一键启动：瓦片服务 + 数据桥 + Chromium kiosk |
| `state.json` | 实时状态（bridge 写，页面 150ms 轮询）——运行时生成，不进仓库 |

## 数据来源（不自己读 OBD）

Pi 上已有 `obd_http.py`（V-LINK，10Hz，`:8077`）：

```json
{"rpm": 873.0, "speed": 0.0, "odo": 42398.2, "soc": 45.5, "volt": 12.62,
 "fuel": 100.0, "amb": 18.0, "oil": 102.0, "intake": 23.0, "thr": 22.7,
 "cool": 95.0, "load": 39.6, "hz": 3.04, "ts": 1793122435.7}
```

bridge 只做「取数 + 换算」，挡位用与车机端 CastSink 同一张速比表：

```python
RA_BY_GEAR = [8.84, 12.52, 16.98, 21.58, 26.73, 32.37, 41.43, 51.79, 66.83]
# speed < 1.5 → P；否则 speed/(rpm/1000) 最近邻取 1–9
```

车机侧 CastSink 走的是同源数据：`HudBus`（广播 `com.vox.hud.UPDATE`）和 `ObdNet`（HTTP `:8077`），
另有 `#HYB`（SOC/功率/车速）、`#GPS`、`#VEHICLE`（点火/驾驶模式）等 ShellService 命令。

## 启动

```bash
# Pi 全屏（默认读本机 127.0.0.1:8077）
./pi/kiosk.sh

# 指定数据源 / 额外补 GPS
HUD_SRC=http://<PI_TAILSCALE_IP>:8077/ HUD_BRIDGE_ARGS="--gps /dev/serial0" ./pi/kiosk.sh

# 纯前端调试（高德 key 自备）
python3 tile_server.py 8477   # 打开 http://<ip>:8477/index.html?bare=1&key=<KEY>&sec=<SEC>
```

地图基于高德 JS API：**仓库不含 key / 安全密钥**，需自行申请后通过 `?key=`/`?sec=` 传入。

## 输出契约（state.json）

```json
{"speed": 0.0, "rpm": 873.0, "gear": "P", "lat": 31.2304, "lon": 121.4737,
 "heading": 0.0, "gps_fix": false, "ts": 1793130157.7, "src_ok": true,
 "odo": 42398.2, "soc": 45.5, "volt": 12.62, "cool": 95.0, "load": 39.6}
```

页面等价接口：

```js
HUD.feed({ speed, heading, gear, lat, lon, nav: { distance, road, remain, eta }, countdown })
```

- `distance` <50m → 「现在」，<1000m → `m`，≥1000m → `km`（一位小数）
- `gear` 显示为 `D1`…`D9`（P/R 直接显示）
- `nav.road` 用 `·` 分隔：左「靠右」右「示例路」

## GPS

- 优先车机 GNSS（CastSink 有 `applyLoc`，并可 `#GPS` 取坐标）
- Pi 侧可选 NMEA 串口：`--gps /dev/serial0`（`raspi-config` 关串口登录、开 UART）
- WGS-84 → GCJ-02 偏移在页面内置，栅格层自动转换

## 版式

- 左区：红绿灯胶囊（y=52，右对齐 296）、车速（128px，三位数自动缩号，右对齐 196）、
  挡位 `Dn`（66px，右对齐 296，同基线 198）、速度条（y=222，24→296）
- 右区（664→936）：块状图标 + 转向距离（66px）、`靠右 / 示例路`（38px）、
  `剩余 / 到达`（22/26px）、进度条（y=222）
- 地图：中线 320px，车标 (480,160)（下三分之一，前方留视野），航向旋转以车标为轴
- 缩放：2km(0km/h) → 5km(120km/h) 线性

## 已知问题

1. **栅格底图标注去不掉**：路名/POI 与道路像素相连，阈值/腐蚀/连通块三种剥离均失败。
   彻底干净需自建矢量瓦片（tileserver-gl + 只含 road 图层）。
2. **高德自定义样式不生效**：JSAPI 1.4/2.0 均接受 style id（`getMapStyle()` 正确返回）但渲染回落默认；
   已排除 key 类型、安全域名、发布状态、安全密钥、安全域名白名单。当前默认走栅格层。
3. `?vec=1` 矢量模式保留但不作默认（`complete` 事件在部分网络不触发）。

## URL 参数

| 参数 | 作用 |
|---|---|
| `bare=1` | 纯屏（隐去控制面板） |
| `vec=0` / `vec=1` | 强制栅格 / 试矢量 |
| `speed=87&head=30` | 锁定车速/航向 |
| `dist=2200` | 锁定转向距离 |
| `m=right\|left\|uturn\|round\|arrive\|straight\|sright\|sleft` | 锁定动作图标 |
| `live=0` | 关闭 state.json 轮询 |

## 数据链路（2026-10-28 重构）

单一真值，禁止抢 ELM327：

- OBD（车速/转速/档位/水温/油量）：Pi `obd-http.service` `:8077`，唯一持有 ELM327；旧的 obd-bridge 已停用
- 车机导航/GPS/红绿灯：`car-pull.service` → `pi/car_pull.py`，1Hz 经 Tailscale 拉车机 ShellBridge（`<CAR_TAILSCALE_IP>:8888`），推送 Pi `:8899`
- 聚合：`pi/bridge.py` 合并 OBD + `/state` + `/light` + `/route` → `state.json`（10Hz，页面 150ms 轮询）

关键端点：`:8899/state`（TBT+GPS）、`:8899/light`（灯相位）、`:8899/route`（OSRM ring）、`:8899/dest`（终点）

页面规则：无数据一律显示横杠；缩放 500m→3km；熄火 20 分钟叠纯黑，rpm>50 立即恢复。
坐标系：车机 GPS 与高德瓦片同为 GCJ，只有 OSRM ring 是 WGS，画前转一次。

## 界面

| | |
|---|---|
| ![layout](gallery/diyhud-layout.jpg) | ![render](gallery/diyhud-render.jpg) |
| 版式：左车速/挡位 + 中地图 + 右导航（示例数据） | 深色栅格底图 + 导航条（示例路名） |

| |
|---|
| ![testbench](gallery/diyhud-testbench.jpg) |
| 调试台：车速/导航/灯相位 + OBD 字段（示例数据） |

> 图中路名、坐标均为示例，非真实行驶数据。
