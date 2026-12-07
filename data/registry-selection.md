# CT.gov ALS 精选登记范围

本清单是中文 ALS 药物监测站使用的**精选子集，并非 ClinicalTrials.gov 的全部 ALS 研究**。本次通过 ClinicalTrials.gov API v2 `/api/v2/studies` 查询 `query.cond=Amyotrophic Lateral Sclerosis` 与 `filter.overallStatus=RECRUITING,ACTIVE_NOT_RECRUITING,NOT_YET_RECRUITING`，使用分页令牌完整读取 3 页（100、100、82 条；共 282 条），而不是仅用首批结果。随后优先保留明确涉及 ALS、`INTERVENTIONAL` 且包含药物或生物制品干预的研究，排除观察研究、单纯器械/手术或诊断示踪剂研究；对多疾病研究检查其登记条件及干预相关性。

初始收录 31 条：包含 SOD1（如 tofersen、ALN-SOD、AMT-162、RAG-17）、FUS（ION363、RAG-21）、个体化 ASO/基因与细胞疗法、HEALEY 平台和其他代表性临床开发项目，并涵盖 2026 年更新的登记记录。另按补充要求纳入 BANYAN（NCT07688239）：CT.gov 的 2026-10-21 更新显示 `NOT_YET_RECRUITING`，保留该登记状态；外部临床进展公告不覆盖注册局字段，页面可另行说明差异。另逐一核对预选的 NCT04297683、NCT05021536、NCT06307301、NCT02166944、NCT04993755、NCT04768972、NCT05633459、NCT06665165、NCT06556394、NCT06973629、NCT07174492；全部在本次读取时可查且与 ALS 药物/生物干预相关，故保留。它们并非全都已结束：API 当前将部分登记为招募中、尚未招募或进行中。NCT05021536 的登记状态为 `UNKNOWN`；忠实保留注册状态值，不据此推断研究结果。

数据字段直接映射 API 登记内容；`hasResults` 仅表示登记记录是否带有结果模块，不代表疗效有效、结果已判读或临床获益。`refresh_trials.py` 只刷新 `trials.json` 已跟踪的 NCT ID，不自动增删精选成员；所有记录通过校验后才以同目录临时文件原子替换目标文件。

整合研究卡片时，补充读取其关联的 13 项登记（包括已完成试验与 ATLAS），现收录 44 项。另将已登记的新 pridopidine III 期试验作为独立登记进度卡片，不改变早期阴性试验结果。


本轮（2026-10-19—2026-10-26）新增跟踪 Eli Lilly 的 LY3873862 I 期登记（NCT07883590）、Biogen 的 BIIB147/HORIZON I/II 期登记（NCT07855211）及 Shionogi 口服 edaravone IIIb 期已终止延续研究的更新结果记录（NCT05151471）；另记录已跟踪 ATLAS（NCT04856982）的主要终点修订。新增记录均经核对为 ALS 药物干预；结果修订不等于首次发布，也不改变注册状态或推断疗效。


本轮（2026-10-26—2026-11-02）新增跟踪 NI112 I 期（NCT07906665）、Prosetin / PRO-101 I 期（NCT05279755，因本轮申办方报告而纳入）及已完成 Treg/IL-2 II 期结果记录（NCT04055623）。BANYAN（NCT07688239）现行登记于 2026-10-28 改为 `ENROLLING_BY_INVITATION`；它此前的 2026-10-21 状态仅作为历史基线。ALT001 的 NCT07833618 是另一项 2026-09-22 首次发布的中国 II 期登记，不是 Darwin 本轮报告的中国 I 期结果；本轮不将二者混合为同一研究。


本轮（2026-11-02—2026-11-09）新增精选跟踪 NX210c II 期（NCT06365216）与 orelabrutinib I 期（NCT07875972）。既有 LY4256984（NCT07100119）第 9 版于 2026-11-05 发布；CT.gov API 仍回传第 8 版，因此 `lastUpdatePosted` 按当前官方网页及第 8–9 版历史比较手动更新为 2026-11-05，其他 API 字段照旧。新登记 NCT07922031 被列入研究更新卡，但记录将 Alsum30 分类为膳食补充剂，且标题“随机”与设计字段单组无对照矛盾；不纳入固定药物/生物制品快照。

本轮（2026-11-09—2026-11-16）因 Nature 发布 UNC13A 剪接修复 ASO 临床前研究，补充精选跟踪相关的 TRCN-1023 I/II 期药物试验 NCT07674667。ClinicalTrials.gov 当前登记为招募中、实际研究开始日 2026-08-20、未提交结果；它是相关临床开发项目，不是新论文中的实验化合物或本轮新启动的试验。另记录既有 AMT-162（NCT06100276）第 14 版时间表变更；状态仍 Active, not recruiting。
另因本轮首次发表 EMERALD 人体试验论文，补充其历史药物试验 NCT03690791：ClinicalTrials.gov 标为 Phase 3、当前 Unknown（最后已知 Active, not recruiting）、无登记结果；论文称 II 期，保留并注明该分期差异。该登记为论文背景，不代表本轮新注册或状态变化。
本轮（2026-11-16—2026-11-23）因登记排除条件文字实质修订，纳入跟踪 ranolazine ALS II 期 NCT06527222；该研究并非本轮新登记，状态 Recruiting、无登记结果。另记录 DAZALS NCT05407324 时间估计修订及 DNL343 NCT05842941 已有结果记录修订，均不表示新批准。
本轮（2026-11-23—2026-11-30）因登记状态变化或新发表的临床试验论文，新增精选 ALT001 II 期 NCT07833618、SPG302 延长期 NCT06903286、usnoflast NCT07023835、istradefylline/AIH NCT05377424、HML-2 联合抗逆转录病毒 NCT02437110 与 ADORE NCT05178810；这些是已登记研究的补充跟踪，不是本轮首次注册。NCT05377424 的普通页面显示旧版本，历史第 11 版和 API 显示 Completed；SPG302 延长期新旧入组数字不一致，不能据此推断原因。


本轮（2026-11-30—2026-12-07）因 ALS Canada 2026-12-02 报告 NB-4746 新增多伦多中心，补充精选跟踪 NCT07369076。ClinicalTrials.gov 当前登记为 Phase 1/2、Recruiting、无结果；登记最后更新日期为 2026-09-17。该登记不是本轮新注册或状态变化，中心实际加入日期在组织页面未注明。

补充核查说明（2026-12-07）：NCT07660614（LTX-002）单条 ClinicalTrials.gov API 显示 Last Update Posted 为 2026-12-03、状态 Recruiting；公开版本历史仍只显示 2026-08-17 版本。由于无法从官方版本历史确认本次具体改动，不将其作为已核实的实质进展卡；`trials.json` 保留刷新时 API 返回的登记字段，并应将历史页面与 API 日期不一致视为核查限制。