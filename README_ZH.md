# FirstRun Kit for Flutter（中文）

> ### 🎮 [在线交互试玩 →](https://stephencolor.github.io/flutter-ai-starter-kit/)
>
> 这一系列套件的可点击 HTML 演示：流式 Markdown 对话、一次完整语音回合、一块看板，十款套件一页看完。不用安装、不用注册。

**在真实设备上站得住的首次启动流程。** 引导轮播、权限申请预热、以及跟随控件的聚光灯功能导览——**零第三方依赖**。

<p align="center">
  <img src="showcase/nine-screens.png" alt="九张实景截图" width="900">
</p>

> **本仓库是展示页，完整源码是商业套件：**
> **[Gumroad — $1.90](https://stephencolor.gumroad.com/l/flutter-firstrun-kit?utm_source=github&utm_medium=repo&utm_campaign=flutter-firstrun-kit)** ·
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
| **质量** | `flutter analyze` 0 issue、**180 项测试**、320dp 下 2.0×/3.0× 字号、深浅主题、RTL、键盘弹起，ZIP 解压后复测 |

## 通常被跳过的细节

- **永久拒绝 ≠ 普通拒绝**：系统不再弹窗后，卡片换成设置路径 + 打开设置 + 我已经打开了 + 稍后再说，回到前台自动复查。
- **平台调用失败 ≠ 跳过**：请求留在原地并提供重试；连点两次只弹一次系统框。
- **导览是量出来的**：锚点丢失、滚出屏幕或可见部分小于 24px 时卡片居中且不画聚光灯，而不是指向过期矩形。
- **门控先写后跳**：等写入完成再进主界面；写入串行化，避免导览完成时用旧记录覆盖引导版本；存储失败也先进主界面。

## 测试

```bash
flutter pub get
flutter analyze        # No issues found!
flutter test           # 180 项全过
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

---

## Flutter Production Suite 全家桶

十款零依赖 Flutter 套件，合计 1,731 项测试。本仓是其中之一——[10-in-1 全家桶](https://stephencolor.gumroad.com/l/flutter-production-suite?utm_source=github&utm_medium=repo&utm_campaign=flutter-firstrun-kit) 一次拿到全部十款，**$14.90**，逐款单买则要 $19.00。

<p align="center">
  <a href="https://stephencolor.gumroad.com/l/flutter-production-suite?utm_source=github&utm_medium=repo&utm_campaign=flutter-firstrun-kit">
    <img src="showcase/series-cover-1280x720.png" alt="Flutter Production Suite 十款套件" width="880">
  </a>
</p>

| # | 套件 | 它解决什么 |
|---|------|-----------|
| 01 | [AI Starter Kit](https://github.com/StephenColor/flutter-ai-starter-kit) | 流式 AI 对话 + 订阅付费墙 |
| 02 | [VoiceMode Kit](https://github.com/StephenColor/flutter-voice-mode-kit) | 全屏语音助手：波形、聆听与打断 |
| 03 | [StreamKit](https://github.com/StephenColor/flutter-streaming-markdown-kit) | 流式 Markdown 聊天界面：代码块与工具调用卡片 |
| 04 | [PaywallFlow Kit](https://github.com/StephenColor/flutter-paywall-flow-kit) | 六套付费墙与试用漏斗，共用一套购买状态机 |
| 05 | [SyncSpool Kit](https://github.com/StephenColor/flutter-syncspool-kit) | 离线优先同步队列与同步状态 UI |
| 06 | **FirstRun Kit**（本套件） | 首启引导、权限预热与聚光灯导览 |
| 07 | [FormCraft Kit](https://github.com/StephenColor/flutter-formcraft-kit) | 多步向导表单：异步校验、分支与草稿续填 |
| 08 | [PaletteKit](https://github.com/StephenColor/flutter-palette-kit) | 命令面板：模糊搜索、排序与标签分面 |
| 09 | [SlotForge Kit](https://github.com/StephenColor/flutter-slotforge-kit) | 预约时段、日程与跨时区墙钟时间 |
| 10 | [BoardForge Kit](https://github.com/StephenColor/flutter-boardforge-kit) | 看板引擎：分数排序键、WIP 上限、批量撤销 |

每个仓库的授权一致：可用于任意数量的 App、可修改、可闭源发布。购买全家桶拿到的是同样的十个包，
外加一份总览 README 和一个列明每款版本与测试数的清单。
