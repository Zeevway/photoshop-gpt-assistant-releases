# GPT 图像助手 · 安装包与更新

Photoshop 插件的公开下载与更新源。源码仓库保持私密，这里发布 Windows 安装器及校验文本。

## 最新版本 0.8.54

[下载 Windows 完整安装器](https://github.com/Zeevway/photoshop-gpt-assistant-releases/releases/download/v0.8.54/GPT-Photoshop-Assistant-0.8.54-Setup.exe) · [查看更新说明](https://github.com/Zeevway/photoshop-gpt-assistant-releases/releases/tag/v0.8.54) · [SHA-256](https://github.com/Zeevway/photoshop-gpt-assistant-releases/releases/download/v0.8.54/GPT-Photoshop-Assistant-0.8.54-Setup-SHA256.txt)

0.8.54 同步了精准局部编辑、选区范围保护、结果预览和歧义意图澄清修复。插件在写回 Photoshop 前会重新核对当前文档、图层、选区和结果来源。

本版包含 Adobe CCX、Windows Setup、引擎 ZIP 和校验文件。

Setup SHA-256: `31A4B316D7B89006051B927741920DC0B0CEADD0D7761BD306D63035A6A0E4DE`

CCX SHA-256: `E4C3032AD7608B98D7BACD139D7EC20E09B7518BCCDC7F9145A238BF986A701C`

Engine ZIP SHA-256: `323227C51E8BE410EC39F579891C82C19292845CEE22B180B022DC6E637BE0BD`

源码仓库地址为 [photoshop-gpt-assistant](https://github.com/Zeevway/photoshop-gpt-assistant)。

## 安装与更新

需要 Windows x64、Photoshop 2026（27.0）或更新版本，以及管理员安装权限和 Adobe Creative Cloud 安装组件。先保存文档并退出 Photoshop，再运行完整安装器。更新会保留已保存的 API 配置，但会释放当前会话素材。

安装包内含本机高清引擎和 Real-ESRGAN 基础模型。API 功能需要自行配置服务商 Key 和可用接口。包内不包含作者的 Key、配置、聊天或图片。