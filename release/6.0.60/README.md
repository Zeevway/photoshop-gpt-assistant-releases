# GPT 图像助手 6.0.60 预发布版

[下载安装包](https://github.com/Zeevway/photoshop-gpt-assistant-releases/releases/download/v6.0.60/GPT-Photoshop-Assistant-6.0.60-Setup.exe) · [校验值](https://github.com/Zeevway/photoshop-gpt-assistant-releases/releases/download/v6.0.60/GPT-Photoshop-Assistant-6.0.60-Setup-SHA256.txt) · [验收资料包](https://github.com/Zeevway/photoshop-gpt-assistant-releases/releases/download/v6.0.60/GPT-Photoshop-Assistant-6.0.60-Reports.zip) · [公开发布页](https://github.com/Zeevway/photoshop-gpt-assistant-releases/releases/tag/v6.0.60)

**适合提前验证新功能。** 6.0.60 已有实机结果，完整验收仍在进行。日常使用可继续选择 [5.0.4 稳定版](https://github.com/Zeevway/photoshop-gpt-assistant-releases/releases/tag/v5.0.4)。[3.0.0 回退版本](https://github.com/Zeevway/photoshop-gpt-assistant-releases/releases/tag/v3.0.0)仍然保留。

## 开发进展

- 一句话描述目标，插件根据画布、选区和附件判断修改对象。跨步骤任务分别核对预览、图层、文件和撤销结果。
- 局部改色时，6.0.60 会检查缩放造成的细微错位，在保护区和颜色证据充分时沿用原图纹理。不能确认时保留预览。
- 6.0.60 实机已执行 8/200 题，18 项内容条件均满足。四方同题结论 4/200，其中 2 题有四方画面评分。20 项受控故障与纠错测试全部通过。还有 192 题未实测，独立对账和自动修正样本仍缺，正式计入 0/200。历史结果单列。

## 下载与安装

适用于 Windows 和 Photoshop 27.0.0 及以上版本。请先保存工作、退出 Photoshop，核对 Setup 文件的 SHA-256 后运行。安装需要管理员确认，安装包未附 Windows 数字签名。Setup 已包含插件和本机引擎，无需另外安装 CCX 和引擎 ZIP。使用外部服务可能产生费用。

| 下载 | 字节 | SHA-256 |
| --- | ---: | --- |
| [Windows 安装包](https://github.com/Zeevway/photoshop-gpt-assistant-releases/releases/download/v6.0.60/GPT-Photoshop-Assistant-6.0.60-Setup.exe) | 68771840 | `4280EB0963B8FDFEE8E5070D414174CAA72C0E94F88BC7E9640FFD583861774F` |
| [Adobe CCX](https://github.com/Zeevway/photoshop-gpt-assistant-releases/releases/download/v6.0.60/GPT-Photoshop-Assistant-6.0.60.ccx) | 801205 | `721379316A35B9E4321840A81370E3FEEB2DE11C434DEF7263ED51876D0D72D4` |
| [本机引擎](https://github.com/Zeevway/photoshop-gpt-assistant-releases/releases/download/v6.0.60/GPT-Photoshop-Assistant-6.0.60-Engine.zip) | 67902172 | `91ECC78C739F93D3D4B88AB63EC712492FC401D43C7B1502B48C166E310B789D` |
| [验收资料](https://github.com/Zeevway/photoshop-gpt-assistant-releases/releases/download/v6.0.60/GPT-Photoshop-Assistant-6.0.60-Reports.zip) | 94786 | `AFCFA3D4426179D7C70E596218F46B652D5E4C528F2E5F9681A230FD219FAE82` |

## 验收与开发资料

[资料目录](reports/README.md) · [实机报告与进度](reports/acceptance-status-6060.md) · [220 项评估清单](reports/evaluation-220.csv) · [四方盲评](reports/four-way.csv) · [问题追踪](reports/regressions-6060.md) · [长期开发准则](reports/principles.md) · [构建核验](reports/build.md)
