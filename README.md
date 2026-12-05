# ChatGPT 流光背景 · Flow

<img src="https://raw.githubusercontent.com/NorthWolf8192/ChatGPT-Flow/47-1.0.46/package/res/drawable-xxxhdpi/ic_flow_foreground.png" width="160" alt="ChatGPT Flow 彩色交织图标">

为 ChatGPT Android 添加经典流光、Miuix 背景主题和可调磨砂材质，支持上下滚动边缘磨砂与可选键盘遮罩兼容。

[下载正式版](https://github.com/Xposed-Modules-Repo/io.github.northwolf8192.chatgptflow/releases/latest) · [源码与完整兼容列表](https://github.com/NorthWolf8192/ChatGPT-Flow#兼容性)

## 使用环境

- Android 12L / API 32 及以上。Miuix 背景需要 Android 13 / API 33。
- 支持现代 libxposed API 102 的 LSPosed。
- 作用域为 `com.openai.chatgpt`。

## 安装

下载并安装 Release 中的 APK。在 LSPosed 启用模块并选择 ChatGPT 作用域。安装或升级后打开一次模块以同步外观设置，然后强行停止并重新打开 ChatGPT。

从旧测试版迁移时，保留旧版直至新版完成首次参数导入，之后在 LSPosed 禁用旧模块并启用新版。

作者 [NorthWolf8192](https://github.com/NorthWolf8192)。模块包名为 `io.github.northwolf8192.chatgptflow`。本项目与 OpenAI 无关联。
