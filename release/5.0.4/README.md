# GPT 图像助手 5.0.4

[下载 Windows 安装包](https://github.com/Zeevway/photoshop-gpt-assistant-releases/releases/download/v5.0.4/GPT-Photoshop-Assistant-5.0.4-Setup.exe) · [校验文件](https://github.com/Zeevway/photoshop-gpt-assistant-releases/releases/download/v5.0.4/GPT-Photoshop-Assistant-5.0.4-Setup-SHA256.txt) · [保留的 3.0.0 版本](https://github.com/Zeevway/photoshop-gpt-assistant-releases/releases/tag/v3.0.0)

## 从 3.0.0 升级后有哪些变化

- 直接说想得到什么。只想换背景时，助手可合并抠图与换底步骤。明确需要独立蒙版、图层、尺寸或多份导出时，会分别核对交付要求。
- 检查修改结果时以原始指令为准。符合条件的图片会对照原图与候选的边缘细节。简单纯色换底时，本机引擎会在能够可靠对齐时尝试恢复主体细节。
- 通过检查且有写入权限时自动置入。无法确认效果时保留可用预览和适用的手动置入选项。撤销成功后会清除旧进度，并更新可核实的图像置入状态。
- 额外付费修正默认关闭，可按服务配置授权每轮最多 1 次或 2 次。文字方案校正与图片修正共用额度。理解、制图与审核可能产生费用，以所选服务商为准。

## Windows 安装

请先安装 Creative Cloud 桌面应用和 Photoshop 2026（27.0 或更高版本）。保存文档，退出 Photoshop，运行上方安装包并按提示确认管理员权限。安装包已包含插件和本机引擎，引擎会随 Windows 登录启动。重开 Photoshop 后，从「增效工具」打开「GPT 图像助手」。

首次使用需配置 API 服务。共享整图后，编辑请求可向所选服务商发送完整可见画面。选区默认用于指示位置，编辑可能延伸到选区外。

## 验证范围

已在 Photoshop 27.0.0 使用合成素材验证安装、原生组合操作与撤销。5.0.3 的真实换底结果和 5.0.4 的本机回放分别验证了不同环节。复杂人像和发丝仍需检查，生成式编辑无法保证主体像素完全不变。尚未完成完整的同题盲评。

## SHA-256

| 文件 | 校验值 |
| --- | --- |
| GPT-Photoshop-Assistant-5.0.4-Setup.exe | `94C124026C2C773E0CE6838007C3561B6AE39B712A40B34AFC79011821F9A5FD` |
| GPT-Photoshop-Assistant-5.0.4.ccx | `D68E6262F0049B83F5319DE2736C468C29CCC092BBDB96060CB501E7F2267805` |
| GPT-Photoshop-Assistant-5.0.4-Engine.zip | `EFB1A6441B61D788FC65F37B5327BE1B1F1142B4821457700AC88045AC4DCBE5` |
