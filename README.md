# 荣耀后台 (HonorRecents)

在多任务（最近任务）界面底部加一条常用应用栏。

系统原本只有一行「清空」键孤零零地待在底部，两边是大片空白。这个模块把那条底板利用起来：
左边三个常用应用、中间是原生的「清空」键、右边三个常用应用，点图标直接打开对应应用。

**不改动任务卡片的排版**，只是把底部那条已有底板填满。

## 效果预览

<p align="center">
  <img src="screenshots/preview.jpg" width="300" alt="多任务界面底部的常用应用栏">
</p>

## 功能

- 多任务界面底部显示一条常用应用栏，六个位置可自定义
- 与系统原生「清空」键同处一条底板，位置对齐清空键
- 点击图标直接打开对应应用
- 桌面端设置页：搜索应用名或包名、按位置逐个指定、可清空
- 可整体开关，关闭后系统后台完全保持原样

## Hook 点

作用域：`com.hihonor.android.launcher`

- `Application#attach(Context)`
- `com.hihonor.android.launcher.extension.quickstep.views.HnRecentsView`（`getRecentClearView` / `isOverviewState` / `getTaskViewCount`）
- `com.hihonor.android.launcher.extension.quickstep.stackrecents.RecentsStyleManager`（`isStackRecents`）
- `com.hihonor.android.launcher.quickstep.util.RecentsAnimUtils`

## 使用要求

- **仅限荣耀 MagicOS 11 / PTP-AN00**，模块内有严格的机型与版本校验，不匹配时直接不加载
- LSPosed，作用域勾选「桌面」（`com.hihonor.android.launcher`）
- 需在系统界面/桌面作用域生效后重新进入一次多任务界面

## 兼容性说明

本模块针对 MagicOS 11 的 `HnRecentsView` 与 `RecentsStyleManager` 实现，属于深度定制类，
荣耀后续版本改动这两个类就可能失效。

模块在加载前会校验 `Build.MANUFACTURER`、`Build.MODEL`、`Build.DEVICE`、
`Build.VERSION.SDK_INT`、`Build.DISPLAY`，任何一项不匹配就跳过，不会在其它机型上乱改。

底栏创建失败时会自动降级为不显示并写入 Xposed 日志，不影响多任务界面本身。

## 已知限制

- 仅竖屏布局经过验证
- 「常用应用栏」样式设为平铺时效果最好，卡片式布局下位置可能需要微调
