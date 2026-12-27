# GPT 图像助手 3.0.0

在 Photoshop 里直接说出你想要的结果。可以从一句描述开始，也可以加上画布、选区或标注过的参考图。

## 这次更新

- 生图、改图和咨询共用一个输入框。没有打开文档时也能请求新图。需要补充信息时，可以接着上轮回答。
- 将编辑目标和参考图分开处理。例如「把人物上衣换成附件里的衬衫，保持姿态」，画布中的人物是编辑目标，附件提供衣服样式。
- 选区默认用于指明修改位置。为了让边缘自然衔接，修改可能延伸到选区外。开启共享整图后，编辑请求可向所选服务发送完整可见画面。
- 可以查看进度、停止处理、预览结果或标注后继续修改。画布编辑通过审核和写入检查后可自动置入新图层。可用候选未通过审核时保留预览和手动置入选项。

## Windows 安装

请先安装 Creative Cloud 桌面应用和 Photoshop 2026（27.0 或更高版本）。保存文档并退出 Photoshop，运行 [Windows 安装包](https://github.com/Zeevway/photoshop-gpt-assistant-releases/releases/download/v3.0.0/GPT-Photoshop-Assistant-3.0.0-Setup.exe)，按提示确认管理员权限。安装包包含插件和本机引擎，并设置引擎随登录启动。重开 Photoshop，从「增效工具」打开「GPT 图像助手」。

普通安装只需下载 Setup.exe。使用前请配置自己的 API 服务。模型理解、图片生成和审核可能产生费用，实际效果和计费取决于服务商。

## SHA-256

| 文件 | 校验值 |
| --- | --- |
| GPT-Photoshop-Assistant-3.0.0-Setup.exe | `63172C478AE9204E634CC1F7FE4B8E9C27123E8E26282E432537888ECA00E201` |
| GPT-Photoshop-Assistant-3.0.0.ccx | `F8CE8CA66969B55EB7E26E644A2906B75FF90FB79DCC2231E73734A06288E508` |
| GPT-Photoshop-Assistant-3.0.0-Engine.zip | `7FA133B27976D1818B43FA0D9ABB773881D8D9434564AA16DC3DE24F2585FDE1` |
