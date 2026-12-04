# FirstRun Kit for Flutter（中文）

**在真实设备上站得住的首次启动流程。** 引导轮播、权限申请预热、以及跟随控件的聚光灯功能导览——**零第三方依赖**。

<p align="center">
  <img src="showcase/nine-screens.png" alt="九张实景截图" width="900">
</p>

> **本仓库是展示页，完整源码是商业套件：**
> **[Gumroad — $2.90](https://stephencolor.gumroad.com/l/flutter-firstrun-kit)** ·
> [Codester — $15](https://www.codester.com/items/77939/firstrun-kit-flutter-onboarding-tour-ui)

## 这套东西解决什么

每个 App 都要在开场一分钟内回答三个问题，而大多数答得很糟：

1. **这是什么？** 引导轮播谁都会写，但一开 3.0 倍字号就溢出、插画是占位 PNG、最后一页忘了藏 Skip。
2. **能信你吗？** 没有任何说明的系统弹窗会被拒绝，而在 iOS 上第一次拒绝就已经是永久拒绝——系统只弹一次，之后只能到设置里手动打开（Android 11+ 则是拒绝两次后不再弹窗）。理由必须放在弹窗之前，永久拒绝之后必须有去处。
3. **功能在哪？** 提示卡片盖住它要解释的按钮，比不做导览更糟。

FirstRun Kit 把这些"难看的中间状态"一起实现了：永久拒绝、目标滚出屏幕、320dp 窄屏 + 3.0 倍字号、用户连点两次。

## 包含什么

| 模块 | 内容 |
| --- | --- |
| **引导** | 滑动/按钮、进度点、跳过、返回，五种 `CustomPainter` 插画（无图片资源），自适应尺寸，可选控制器与结束回调 |
| **权限** | 逐项真实理由、"稍后再说"、防连点、平台异常可重试、永久拒绝→设置恢复卡、回前台自动复查，`PermissionGateway` 由你对接 |
| **功能导览** | 用任意 `GlobalKey` 锚定、真实路径挖孔聚光灯、自动上下摆放、自动滚动到目标、安全区与键盘适配、锚点缺失回退 |
| **首启门控** | 版本化 JSON 记录、引导/导览完成标记、写入串行化、设置内重播、可插拔存储接口 |
| **主题** | 一个种子色生成深浅主题、可选字体、状态栏与导航栏字色、48dp 触控目标 |
| **演示** | *Lumen* 习惯打卡 App，完整跑通全流程，含相机永久拒绝场景 |
| **质量** | `flutter analyze` 0 issue、**179 项测试**、320dp 下 2.0×/3.0× 字号、深浅主题、RTL、键盘弹起，ZIP 解压后复测 |

## 通常被跳过的细节

- **永久拒绝 ≠ 普通拒绝**：系统不再弹窗后，卡片换成设置路径 + 打开设置 + 我已经打开了 + 稍后再说，回到前台自动复查。
- **平台调用失败 ≠ 跳过**：请求留在原地并提供重试；连点两次只弹一次系统框。
- **导览是量出来的**：锚点丢失、滚出屏幕或可见部分小于 24px 时卡片居中且不画聚光灯，而不是指向过期矩形。
- **门控先写后跳**：等写入完成再进主界面；写入串行化，避免导览完成时用旧记录覆盖引导版本；存储失败也先进主界面。

## 测试

```bash
flutter pub get
flutter analyze        # No issues found!
flutter test           # 179 项全过
```

## 截图

<p align="center">
  <img src="showcase/screen-3-onboarding-setup.png" width="200">
  <img src="showcase/screen-5-permission-primer.png" width="200">
  <img src="showcase/screen-8-tour-streak.png" width="200">
  <img src="showcase/screen-9-tour-add-dark.png" width="200">
</p>

更多见 [`showcase/`](showcase)。

## 环境

Flutter 3.35+ / Dart 3.9+、Material 3，适配 Navigator、go_router 或自定义壳。套件不内置权限插件：用你项目已有的插件实现三个方法即可。

## 许可

商业授权：一次购买、无限应用、可修改、可闭源发布；不得转售或公开源码。完整条款随套件提供。

Flutter、Dart 为 Google LLC 的商标，本套件与 Google 无关联。
