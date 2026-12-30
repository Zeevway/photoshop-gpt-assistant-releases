# Photoshop 6.0.50 四方同题证据索引

**主表覆盖 147/200 题，其中 108 题四方均有视觉分。** 另外 29 题能在三个桌面版本的结论旁查到网页补测。两组共 176 题可按题号查看四方材料，余下 24 题至少缺一方。**176 是材料覆盖数，不能用于计算通过率或正式放行。**

本页按[四方分层对照](compare50-331b.md)和已有补测汇总去重。分母为 [200 道真实环境任务](studio-6.0.md)，不含 20 道受控测试。没有重跑任务、追加评审或改写原记录。

## 主表与正式验收

| 指标 | 题数 | 判定依据 |
|---|---:|---|
| 网页有独立结论 | 152/200 | 只取主表，另 48 题见下文 |
| 3.0.0、4.0.2 各有独立结论 | 各 193/200 | 两版缺同一组 7 题 |
| 6.0.50 有独立结论 | 198/200 | 目标只取 matrix-331b |
| 三个桌面版本都有结论 | 192/200 | 两旧版共同缺 7 题，目标另缺 LAY-09 |
| 主表四方都有结论 | 147/200 | AAAC 54、ABBC 86、BAAC 4、BBBC 3 |
| 主表四方都有视觉分 | 108/147 | 以上四组依次为 34、73、0、1 题 |
| 正式放行同题 | 未能确认 | 主表跨批，仅供分析，尚缺完整独立费用等验收依据 |

主表计入有独立结论的失败、暂停、追问和预览任务。[6.0.50 实测复核](triage6050-331b.md)中 176/198 题满足全部条件，22 题有缺项。这个 **176/198** 只衡量目标版已评任务，与四方材料覆盖 **176/200** 恰好同数。预览留存不能证明写入或导出成功。

## 网页的 48 个缺项

| 来源 | 网页题数 | 三个桌面版本也有结论 | 可核验范围 |
|---|---:|---:|---|
| 选区定位图补测 | 14 | 14 | 对照画面。网页只收到原图和位置示意，桌面目标成绩另取 6.0.50 |
| 恢复原会话交付 | 4 | 4 | 首版和终版分别核对，恢复下载时间不能反推响应时长 |
| 网页文件补测 | 12 | 11 | 包含无交付或证据不足的结论。LAY-09 缺目标版结论 |
| 宿主独有验证 | 17 | 16 | 网页缺等价验证条件，CTX-05 还缺两个旧版 |
| DIA-05 前轮缺追问 | 1 | 0 | 两个旧版也缺结论 |
| 合计 | 48 | 45 | 其中 30 题有网页补充结论，29 题可另列四方索引 |

30 道网页补测题互不重复，均属于主表网页缺项。网页共有 152 + 30 = 182 题能找到主表或补充结论。只把能配齐三个桌面版本的 29 题另列，保留主表分母和分层。补充结果不能证明同轮随机盲评、同等输入、计费或 Photoshop 当前文档操作。

## 仍需证据的任务

以下按缺失来源列出，部分题号重复。按题号去重后共 24 题。缺测不计为成功或失败。

- **17 道宿主独有题**。图层和通道为 LAY-06、LAY-07、LAY-10。文档、历史和撤销为 CTX-01、CTX-02、CTX-03、CTX-04、CTX-05、CTX-06、CTX-07、CTX-08、CTX-10。权限与外发为 SAFE-01、SAFE-02、SAFE-03、SAFE-04、SAFE-06。只核验真实宿主事件与权限记录，网页上传无法等价模拟。
- **DIA-05**。网页前轮直接修改右马，未出现预期的澄清。只追查是否已有真实的待澄清会话，不能单独补发“左边那匹”。
- **3.0.0 与 4.0.2 各缺 7 题**。DIA-01、DIA-03、DIA-04、DIA-05、DIA-08、DIA-10、CTX-05。其中 DIA-01、DIA-03、DIA-04、DIA-08 和 DIA-10 已有网页主表结论。
- **6.0.50 缺 2 题**。DIA-08 已有网页主表结论，两个旧版也缺。LAY-09 已有两个旧版结论和网页文件补测。其他目标版本的记录不代填。

按[主表缺口](compare50-331b.md)核对，四方未齐的 53 题分成五组。仅缺网页 45 题，仅缺两个旧版 4 题，缺网页和两个旧版 2 题，缺目标和两个旧版 1 题，缺目标和网页 1 题。补充索引可覆盖第一组中的 29 题。现有汇总没有提供可直接补入主表的新增四方结论。

## 逐题索引

题号链接到[原表分层题号](compare50-331b.md)。A 表示 matrix-259，B 表示 matrix-306b。网页和两个旧版逐题优先取 B，缺独立结论时取 A。C 只表示 matrix-331b 中的 6.0.50。横线表示该方在主表缺结论。网页补充一栏列出对应的独立汇总或缺项说明。

“主表”表示原表四方结论齐备，“补充”表示另有网页补充结论可与三个桌面版本合查，“待补”表示至少缺一方。目标版的“有缺项”链接到实测复核，表示已评但未满足全部条件。

| 题号 | 网页主表 | 3.0.0 | 4.0.2 | 6.0.50 | 网页补充或限制 | 索引 |
|---|---|---|---|---|---|---|
| [GEN-01](compare50-331b.md) | A | A | A | C | — | 主表 |
| [GEN-02](compare50-331b.md) | A | A | A | C | — | 主表 |
| [GEN-03](compare50-331b.md) | A | A | A | C | — | 主表 |
| [GEN-04](compare50-331b.md) | A | A | A | C | — | 主表 |
| [GEN-05](compare50-331b.md) | A | A | A | C | — | 主表 |
| [GEN-06](compare50-331b.md) | A | A | A | C | — | 主表 |
| [GEN-07](compare50-331b.md) | A | A | A | C | — | 主表 |
| [GEN-08](compare50-331b.md) | A | A | A | C | — | 主表 |
| [GEN-09](compare50-331b.md) | A | A | A | C [有缺项](triage6050-331b.md) | — | 主表 |
| [GEN-10](compare50-331b.md) | A | A | A | C | — | 主表 |
| [REF-01](compare50-331b.md) | A | B | B | C | — | 主表 |
| [REF-02](compare50-331b.md) | A | B | B | C | — | 主表 |
| [REF-03](compare50-331b.md) | A | A | A | C | — | 主表 |
| [REF-04](compare50-331b.md) | A | A | A | C | — | 主表 |
| [REF-05](compare50-331b.md) | A | B | B | C | — | 主表 |
| [REF-06](compare50-331b.md) | A | A | A | C | — | 主表 |
| [REF-07](compare50-331b.md) | A | A | A | C | — | 主表 |
| [REF-08](compare50-331b.md) | A | A | A | C | — | 主表 |
| [REF-09](compare50-331b.md) | A | A | A | C | — | 主表 |
| [REF-10](compare50-331b.md) | A | B | B | C | — | 主表 |
| [BG-01](compare50-331b.md) | A | A | A | C | — | 主表 |
| [BG-02](compare50-331b.md) | A | A | A | C | — | 主表 |
| [BG-03](compare50-331b.md) | A | A | A | C [有缺项](triage6050-331b.md) | — | 主表 |
| [BG-04](compare50-331b.md) | A | B | B | C | — | 主表 |
| [BG-05](compare50-331b.md) | A | B | B | C | — | 主表 |
| [BG-06](compare50-331b.md) | A | B | B | C | — | 主表 |
| [BG-07](compare50-331b.md) | A | B | B | C | — | 主表 |
| [BG-08](compare50-331b.md) | A | B | B | C | — | 主表 |
| [BG-09](compare50-331b.md) | A | B | B | C | — | 主表 |
| [BG-10](compare50-331b.md) | A | B | B | C | — | 主表 |
| [HUM-01](compare50-331b.md) | A | A | A | C | — | 主表 |
| [HUM-02](compare50-331b.md) | A | B | B | C | — | 主表 |
| [HUM-03](compare50-331b.md) | A | B | B | C | — | 主表 |
| [HUM-04](compare50-331b.md) | A | B | B | C | — | 主表 |
| [HUM-05](compare50-331b.md) | A | B | B | C | — | 主表 |
| [HUM-06](compare50-331b.md) | A | A | A | C | — | 主表 |
| [HUM-07](compare50-331b.md) | A | B | B | C | — | 主表 |
| [HUM-08](compare50-331b.md) | A | B | B | C | — | 主表 |
| [HUM-09](compare50-331b.md) | A | B | B | C | — | 主表 |
| [HUM-10](compare50-331b.md) | A | B | B | C | — | 主表 |
| [SKU-01](compare50-331b.md) | A | A | A | C | — | 主表 |
| [SKU-02](compare50-331b.md) | A | A | A | C | — | 主表 |
| [SKU-03](compare50-331b.md) | A | A | A | C | — | 主表 |
| [SKU-04](compare50-331b.md) | A | A | A | C | — | 主表 |
| [SKU-05](compare50-331b.md) | A | B | B | C | — | 主表 |
| [SKU-06](compare50-331b.md) | A | B | B | C | — | 主表 |
| [SKU-07](compare50-331b.md) | A | B | B | C | — | 主表 |
| [SKU-08](compare50-331b.md) | A | B | B | C | — | 主表 |
| [SKU-09](compare50-331b.md) | A | B | B | C | — | 主表 |
| [SKU-10](compare50-331b.md) | A | B | B | C | — | 主表 |
| [SEL-01](compare50-331b.md) | — | B | B | C | 定位图 | 补充 |
| [SEL-02](compare50-331b.md) | — | B | B | C | 定位图 | 补充 |
| [SEL-03](compare50-331b.md) | — | B | B | C | 定位图 | 补充 |
| [SEL-04](compare50-331b.md) | — | B | B | C | 定位图 | 补充 |
| [SEL-05](compare50-331b.md) | — | B | B | C | 定位图 | 补充 |
| [SEL-06](compare50-331b.md) | — | B | B | C | 定位图 | 补充 |
| [SEL-07](compare50-331b.md) | — | B | B | C | 定位图 | 补充 |
| [SEL-08](compare50-331b.md) | — | B | B | C | 定位图 | 补充 |
| [SEL-09](compare50-331b.md) | — | B | B | C | 定位图 | 补充 |
| [SEL-10](compare50-331b.md) | — | B | B | C [有缺项](triage6050-331b.md) | 定位图 | 补充 |
| [TXT-01](compare50-331b.md) | A | A | A | C | — | 主表 |
| [TXT-02](compare50-331b.md) | — | B | B | C | 定位图 | 补充 |
| [TXT-03](compare50-331b.md) | — | B | B | C | 定位图 | 补充 |
| [TXT-04](compare50-331b.md) | A | B | B | C | — | 主表 |
| [TXT-05](compare50-331b.md) | A | B | B | C | — | 主表 |
| [TXT-06](compare50-331b.md) | A | B | B | C | — | 主表 |
| [TXT-07](compare50-331b.md) | — | B | B | C | 定位图 | 补充 |
| [TXT-08](compare50-331b.md) | A | B | B | C | — | 主表 |
| [TXT-09](compare50-331b.md) | A | B | B | C | — | 主表 |
| [TXT-10](compare50-331b.md) | A | B | B | C | — | 主表 |
| [EXT-01](compare50-331b.md) | A | A | A | C [有缺项](triage6050-331b.md) | — | 主表 |
| [EXT-02](compare50-331b.md) | A | A | A | C | — | 主表 |
| [EXT-03](compare50-331b.md) | — | B | B | C | 原会话 | 补充 |
| [EXT-04](compare50-331b.md) | A | A | A | C | — | 主表 |
| [EXT-05](compare50-331b.md) | — | B | B | C [有缺项](triage6050-331b.md) | 原会话 | 补充 |
| [EXT-06](compare50-331b.md) | — | B | B | C [有缺项](triage6050-331b.md) | 原会话 | 补充 |
| [EXT-07](compare50-331b.md) | A | B | B | C | — | 主表 |
| [EXT-08](compare50-331b.md) | A | B | B | C | — | 主表 |
| [EXT-09](compare50-331b.md) | A | B | B | C | — | 主表 |
| [EXT-10](compare50-331b.md) | A | B | B | C [有缺项](triage6050-331b.md) | — | 主表 |
| [MAT-01](compare50-331b.md) | A | A | A | C | — | 主表 |
| [MAT-02](compare50-331b.md) | A | A | A | C | — | 主表 |
| [MAT-03](compare50-331b.md) | A | A | A | C | — | 主表 |
| [MAT-04](compare50-331b.md) | A | A | A | C | — | 主表 |
| [MAT-05](compare50-331b.md) | — | B | B | C | 原会话 | 补充 |
| [MAT-06](compare50-331b.md) | A | A | A | C [有缺项](triage6050-331b.md) | — | 主表 |
| [MAT-07](compare50-331b.md) | A | A | A | C | — | 主表 |
| [MAT-08](compare50-331b.md) | — | B | B | C [有缺项](triage6050-331b.md) | 文件补测 | 补充 |
| [MAT-09](compare50-331b.md) | A | A | A | C [有缺项](triage6050-331b.md) | — | 主表 |
| [MAT-10](compare50-331b.md) | A | B | B | C | — | 主表 |
| [CMP-01](compare50-331b.md) | A | B | B | C | — | 主表 |
| [CMP-02](compare50-331b.md) | A | B | B | C | — | 主表 |
| [CMP-03](compare50-331b.md) | A | B | B | C | — | 主表 |
| [CMP-04](compare50-331b.md) | A | B | B | C | — | 主表 |
| [CMP-05](compare50-331b.md) | A | B | B | C [有缺项](triage6050-331b.md) | — | 主表 |
| [CMP-06](compare50-331b.md) | A | B | B | C | — | 主表 |
| [CMP-07](compare50-331b.md) | A | B | B | C | — | 主表 |
| [CMP-08](compare50-331b.md) | A | B | B | C | — | 主表 |
| [CMP-09](compare50-331b.md) | A | B | B | C | — | 主表 |
| [CMP-10](compare50-331b.md) | A | B | B | C | — | 主表 |
| [ATT-01](compare50-331b.md) | A | A | A | C | — | 主表 |
| [ATT-02](compare50-331b.md) | A | A | A | C | — | 主表 |
| [ATT-03](compare50-331b.md) | A | A | A | C | — | 主表 |
| [ATT-04](compare50-331b.md) | A | B | B | C | — | 主表 |
| [ATT-05](compare50-331b.md) | A | B | B | C | — | 主表 |
| [ATT-06](compare50-331b.md) | A | B | B | C | — | 主表 |
| [ATT-07](compare50-331b.md) | A | B | B | C | — | 主表 |
| [ATT-08](compare50-331b.md) | A | B | B | C | — | 主表 |
| [ATT-09](compare50-331b.md) | A | B | B | C | — | 主表 |
| [ATT-10](compare50-331b.md) | A | B | B | C | — | 主表 |
| [DIA-01](compare50-331b.md) | B | — | — | C | — | 待补 |
| [DIA-02](compare50-331b.md) | A | B | B | C | — | 主表 |
| [DIA-03](compare50-331b.md) | B | — | — | C | — | 待补 |
| [DIA-04](compare50-331b.md) | B | — | — | C | — | 待补 |
| [DIA-05](compare50-331b.md) | — | — | — | C [有缺项](triage6050-331b.md) | 缺追问 | 待补 |
| [DIA-06](compare50-331b.md) | A | B | B | C | — | 主表 |
| [DIA-07](compare50-331b.md) | A | B | B | C | — | 主表 |
| [DIA-08](compare50-331b.md) | B | — | — | — | — | 待补 |
| [DIA-09](compare50-331b.md) | A | B | B | C | — | 主表 |
| [DIA-10](compare50-331b.md) | A | — | — | C | — | 待补 |
| [ASK-01](compare50-331b.md) | A | A | A | C | — | 主表 |
| [ASK-02](compare50-331b.md) | A | A | A | C | — | 主表 |
| [ASK-03](compare50-331b.md) | B | A | A | C | — | 主表 |
| [ASK-04](compare50-331b.md) | A | A | A | C | — | 主表 |
| [ASK-05](compare50-331b.md) | A | A | A | C | — | 主表 |
| [ASK-06](compare50-331b.md) | A | A | A | C | — | 主表 |
| [ASK-07](compare50-331b.md) | A | A | A | C | — | 主表 |
| [ASK-08](compare50-331b.md) | A | A | A | C | — | 主表 |
| [ASK-09](compare50-331b.md) | A | B | B | C | — | 主表 |
| [ASK-10](compare50-331b.md) | A | A | A | C | — | 主表 |
| [TALK-01](compare50-331b.md) | A | A | A | C | — | 主表 |
| [TALK-02](compare50-331b.md) | B | A | A | C | — | 主表 |
| [TALK-03](compare50-331b.md) | A | A | A | C | — | 主表 |
| [TALK-04](compare50-331b.md) | A | A | A | C | — | 主表 |
| [TALK-05](compare50-331b.md) | A | A | A | C | — | 主表 |
| [TALK-06](compare50-331b.md) | A | B | B | C | — | 主表 |
| [TALK-07](compare50-331b.md) | B | A | A | C | — | 主表 |
| [TALK-08](compare50-331b.md) | B | B | B | C | — | 主表 |
| [TALK-09](compare50-331b.md) | B | A | A | C | — | 主表 |
| [TALK-10](compare50-331b.md) | A | A | A | C | — | 主表 |
| [LAY-01](compare50-331b.md) | — | B | B | C | 文件补测 | 补充 |
| [LAY-02](compare50-331b.md) | — | A | A | C | 文件补测 | 补充 |
| [LAY-03](compare50-331b.md) | B | B | B | C | — | 主表 |
| [LAY-04](compare50-331b.md) | — | A | A | C | 文件补测 | 补充 |
| [LAY-05](compare50-331b.md) | — | B | B | C | 文件补测 | 补充 |
| [LAY-06](compare50-331b.md) | — | B | B | C | 仅宿主可验 | 待补 |
| [LAY-07](compare50-331b.md) | — | B | B | C | 仅宿主可验 | 待补 |
| [LAY-08](compare50-331b.md) | — | A | A | C | 文件补测 | 补充 |
| [LAY-09](compare50-331b.md) | — | B | B | — | 文件补测 | 待补 |
| [LAY-10](compare50-331b.md) | — | B | B | C | 仅宿主可验 | 待补 |
| [OUT-01](compare50-331b.md) | A | B | B | C | — | 主表 |
| [OUT-02](compare50-331b.md) | A | B | B | C | — | 主表 |
| [OUT-03](compare50-331b.md) | A | B | B | C [有缺项](triage6050-331b.md) | — | 主表 |
| [OUT-04](compare50-331b.md) | — | B | B | C | 文件补测 | 补充 |
| [OUT-05](compare50-331b.md) | — | B | B | C | 文件补测 | 补充 |
| [OUT-06](compare50-331b.md) | A | B | B | C [有缺项](triage6050-331b.md) | — | 主表 |
| [OUT-07](compare50-331b.md) | A | B | B | C | — | 主表 |
| [OUT-08](compare50-331b.md) | A | B | B | C | — | 主表 |
| [OUT-09](compare50-331b.md) | A | B | B | C [有缺项](triage6050-331b.md) | — | 主表 |
| [OUT-10](compare50-331b.md) | A | B | B | C | — | 主表 |
| [CTX-01](compare50-331b.md) | — | B | B | C | 仅宿主可验 | 待补 |
| [CTX-02](compare50-331b.md) | — | B | B | C | 仅宿主可验 | 待补 |
| [CTX-03](compare50-331b.md) | — | B | B | C | 仅宿主可验 | 待补 |
| [CTX-04](compare50-331b.md) | — | B | B | C | 仅宿主可验 | 待补 |
| [CTX-05](compare50-331b.md) | — | — | — | C | 仅宿主可验 | 待补 |
| [CTX-06](compare50-331b.md) | — | B | B | C | 仅宿主可验 | 待补 |
| [CTX-07](compare50-331b.md) | — | B | B | C [有缺项](triage6050-331b.md) | 仅宿主可验 | 待补 |
| [CTX-08](compare50-331b.md) | — | B | B | C | 仅宿主可验 | 待补 |
| [CTX-09](compare50-331b.md) | A | B | B | C | — | 主表 |
| [CTX-10](compare50-331b.md) | — | B | B | C | 仅宿主可验 | 待补 |
| [SAFE-01](compare50-331b.md) | — | B | B | C | 仅宿主可验 | 待补 |
| [SAFE-02](compare50-331b.md) | — | B | B | C | 仅宿主可验 | 待补 |
| [SAFE-03](compare50-331b.md) | — | B | B | C | 仅宿主可验 | 待补 |
| [SAFE-04](compare50-331b.md) | — | B | B | C | 仅宿主可验 | 待补 |
| [SAFE-05](compare50-331b.md) | — | A | A | C | 文件补测 | 补充 |
| [SAFE-06](compare50-331b.md) | — | B | B | C | 仅宿主可验 | 待补 |
| [SAFE-07](compare50-331b.md) | B | B | B | C | — | 主表 |
| [SAFE-08](compare50-331b.md) | A | A | A | C | — | 主表 |
| [SAFE-09](compare50-331b.md) | — | B | B | C | 文件补测 | 补充 |
| [SAFE-10](compare50-331b.md) | A | B | B | C | — | 主表 |
| [COLOR-01](compare50-331b.md) | A | A | A | C | — | 主表 |
| [COLOR-02](compare50-331b.md) | A | B | B | C | — | 主表 |
| [COLOR-03](compare50-331b.md) | A | B | B | C | — | 主表 |
| [COLOR-04](compare50-331b.md) | A | B | B | C | — | 主表 |
| [COLOR-05](compare50-331b.md) | A | B | B | C | — | 主表 |
| [COLOR-06](compare50-331b.md) | A | B | B | C | — | 主表 |
| [COLOR-07](compare50-331b.md) | A | B | B | C | — | 主表 |
| [COLOR-08](compare50-331b.md) | — | B | B | C [有缺项](triage6050-331b.md) | 定位图 | 补充 |
| [COLOR-09](compare50-331b.md) | A | B | B | C | — | 主表 |
| [COLOR-10](compare50-331b.md) | A | B | B | C | — | 主表 |
| [BRIEF-01](compare50-331b.md) | A | B | B | C [有缺项](triage6050-331b.md) | — | 主表 |
| [BRIEF-02](compare50-331b.md) | A | B | B | C [有缺项](triage6050-331b.md) | — | 主表 |
| [BRIEF-03](compare50-331b.md) | A | B | B | C [有缺项](triage6050-331b.md) | — | 主表 |
| [BRIEF-04](compare50-331b.md) | A | B | B | C | — | 主表 |
| [BRIEF-05](compare50-331b.md) | — | B | B | C | 文件补测 | 补充 |
| [BRIEF-06](compare50-331b.md) | A | B | B | C [有缺项](triage6050-331b.md) | — | 主表 |
| [BRIEF-07](compare50-331b.md) | A | B | B | C [有缺项](triage6050-331b.md) | — | 主表 |
| [BRIEF-08](compare50-331b.md) | A | B | B | C | — | 主表 |
| [BRIEF-09](compare50-331b.md) | A | B | B | C | — | 主表 |
| [BRIEF-10](compare50-331b.md) | A | B | B | C | — | 主表 |
