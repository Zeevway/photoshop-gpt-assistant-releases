# GPT 图像助手 0.8.57

在 Photoshop 中框选目标，直接输入修改要求即可，例如“把吹风机改为卷发棒”。

## 选区编辑

- 发送时读取当前文档、图层和选区，避免沿用框选前的整图范围。执行前若目标发生变化，插件会停止这次操作。
- 修正普通局部编辑被分层任务条件拦截的问题。替换物体时允许新物体改变形状，调整颜色或材质时要求保留原轮廓。
- 通过审核的结果自动写回。未通过审核的可用候选保留预览和手动置入选项。未收到可用图片时，来源预览与生成结果分开显示，上一轮图片不会被当成本轮结果。
- 失败时区分处理阶段、图片请求状态和错误详情。是否计费以服务商记录为准。

## Windows 安装

保存文档并退出 Photoshop 2026 或更高版本，运行 [Windows 安装包](https://github.com/Zeevway/photoshop-gpt-assistant-releases/releases/download/v0.8.57/GPT-Photoshop-Assistant-0.8.57-Setup.exe)，按系统提示确认管理员权限。安装包包含插件与本机引擎，并为引擎设置登录启动。安装完成后，在 Photoshop 的“增效工具”中打开“GPT 图像助手”。

## SHA-256

| 文件 | 校验值 |
| --- | --- |
| GPT-Photoshop-Assistant-0.8.57-Setup.exe | `667258B006F3E93B82D30F24C965F5C27577DBBA6FA7FA484C7BBA09F1348323` |
| GPT-Photoshop-Assistant-0.8.57.ccx | `C44C70DCD7CD1D796746B577E228F4F14AFE3B3FE5CC9B6EF28AEC86B2250EDE` |
| GPT-Photoshop-Assistant-0.8.57-Engine.zip | `9F0173614672B4633CCB3191CE4A521D108A8749C8CE91F1E9614DBFD788AE10` |
