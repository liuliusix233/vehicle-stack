# CastSink

本目录是 **早期 M1 投屏接收端快照**：H.264 over TCP `:27183` → MediaCodec → Surface，验证「车机可以当第二块屏用」。

> **当前实车仪表盘（display 2 本地自绘、5 种表盘、VHAL/Pi OBD/HA/热成像、自动拉起、`#DIAL`/`#CLUSTER` 控制）的完整逻辑不在这里。**
> 请先读：[docs/CASTSINK-DASHBOARD.md](../../docs/CASTSINK-DASHBOARD.md)

## 这份快照能看什么

- 投屏接收端最小链路：TCP 分帧 → H.264 Annex-B → MediaCodec → Surface。
- `ClusterDisplayHelper` 的屏幕枚举 / `setLaunchDisplayId` / `am start --display` 回退思路。
- 早期 `DashboardView` 的双圆表本地绘制雏形。

## 不能直接当 v215 用

- 目录里没有 `DialRenderers.kt`、`ClusterDataFeed.kt`、`ThermalUvc.kt`、`ObdNet.kt`、`AutoStartService.kt` 等 v215 文件。
- `build.sh` 仍是 M1 版本，不编译热成像 JNI、不打包 `jniLibs`。
- 不要用这份快照的 manifest / 权限 / 包名直接覆盖现车版本。

## 早期 M1 构建（仅历史参考）

```bash
export ANDROID_TOOLS=/path/to/android-tools   # 含 kotlinc/、android-sdk/、debug.keystore
./build.sh
# 产物 dist/CastSink.apk
```

## 相关文档

- [仪表盘 UI 显示逻辑与数据服务链路（v215）](../../docs/CASTSINK-DASHBOARD.md) ★
- [投屏接收端原理拆解](../../docs/CASTSINK-TUTORIAL.md)
- [车机环境档案：display 2 / 分辨率 / density](../../docs/CLUSTER-ENV.md)
- [仪表投屏迭代日志 v1–v9](../../docs/CLUSTER-CHANGELOG.md)
