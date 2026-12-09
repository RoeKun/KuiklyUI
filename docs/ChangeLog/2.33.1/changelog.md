# 2.33.1 变更说明

## Part 1 总体说明

2.33.1 以稳定性修复为主：修正 Compose 路径绘制边界与形状状态、iOS 日历模块时区，以及 Android 渲染层销毁时序。具体如下：

- **Compose 路径绘制**：Path 边界改由贝塞尔极值计算而非控制点，add 后形状状态保持一致，路径的命中与描边范围更准确。
- **iOS 日历模块时区**：CalendarModule 跟随系统时区而非硬编码 Asia/Shanghai，跨时区场景下返回的时间更符合预期。
- **Android 渲染层销毁时序**：渲染层在待执行 UI 任务完成后才触发 onDestroy，避免销毁时序导致的异常。

历史提交可见 [2.33.0...2.33.1](https://github.com/Tencent-TDS/KuiklyUI/compare/2.33.0...2.33.1)，完整条目见下方 Part 2。

---

## Part 2 变更汇总

### Android

- fix(android): run render layer onDestroy after pending UIschedulertasks · [#1947](https://github.com/Tencent-TDS/KuiklyUI/pull/1947)

### iOS

- fix(ios): follow system timezone in CalendarModule instead of hardcoded Asia/Shanghai · [#1945](https://github.com/Tencent-TDS/KuiklyUI/pull/1945)

### Compose

- fix(compose): derive Path bounds from bezier extrema instead of control points · [#1825](https://github.com/Tencent-TDS/KuiklyUI/pull/1825)
- fix(compose): align Path add shape state · [#1946](https://github.com/Tencent-TDS/KuiklyUI/pull/1946)

---

## Part 3 破坏性变更

本版无业务可感知的破坏性变更。
