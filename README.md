# GPT 图像助手 · 安装包与更新

Photoshop 插件的公开下载与更新源。源码仓库保持私密，这里发布 Windows 安装器及校验文本。安装包包含可提取的客户端代码，不是源码保密措施。

## 最新版本 0.8.47

打开 Photoshop 插件的「运行」页，可以直接用自然语言指挥助手。执行器现在直接消费已编译的操作计划，执行阶段不再重复解释同一条指令。计划路由、目标和来源会在写回 Photoshop 前重新核对，旧计划不能写入已变化的文档。

[下载 Windows 完整安装器](https://github.com/Zeevway/photoshop-gpt-assistant-releases/releases/download/v0.8.47/GPT-Photoshop-Assistant-0.8.47-Setup.exe) · [查看更新说明](https://github.com/Zeevway/photoshop-gpt-assistant-releases/releases/tag/v0.8.47) · [SHA-256](https://github.com/Zeevway/photoshop-gpt-assistant-releases/releases/download/v0.8.47/GPT-Photoshop-Assistant-0.8.47-Setup-SHA256.txt)

本版包含 Adobe CCX、Windows Setup、引擎 ZIP 和 Setup 校验文件。Setup SHA-256 为 `EF242BDB888A5075A28E8904D0AFBD4645AC41B0EB1BCB29CFFC3A3A6993865B`，CCX SHA-256 为 `2FE8358BF6C26AA735ABC40DA09F9EF543008D14FFD02E1F040F1B663A2A6C6F`，引擎 ZIP SHA-256 为 `AED7FE382F88849D09DBC79A7FAED13C5F4544E0BC2AD95C042D70A112B3301B`。

2846 项 Node.js 测试、浏览器工作台验收和 40 项安装器自检通过。安装后 115 个插件文件与 CCX 逐文件一致，本机引擎健康版本为 0.8.47。Adobe UXP CLI 打包时 Photoshop 未连接，严格宿主 manifest 校验因此跳过。安装后未重启 Photoshop 做原生界面验收。

## 安装与更新

需要 Windows x64、Photoshop 2026（27.0）或更新版本，以及管理员安装权限和 Adobe Creative Cloud 提供的安装组件。先保存文档并退出 Photoshop，再运行完整安装器。更新会保留已保存的 API 配置，但会释放当前会话素材。

安装包内含本机高清引擎和 Real-ESRGAN 基础模型。API 功能需要自行配置服务商 Key 和可用接口，模型能力取决于本机硬件与配置。包内不包含作者的 Key、配置、聊天或图片。

已支持更新的插件可在「设置 → 插件更新」检查并下载安装。下载更新无需访问私密源码仓库或提供 GitHub Token。
