# Oraink Tech Digest

灵砚 Oraink 公开科技互联网日报 / 周报归档。  
汇聚公众号、推特、博客、Newsletter 等渠道的优质博主和一线团队文章，由灵砚整理为每日线索、主题分卷和周度趋势。

## 目录

- [今日日报](#今日日报)
- [往期日报](daily/)
- [周报归档](weekly/)
- [License](#license)

---

## 今日日报

> 本期归档文件：[daily/2026/12/2026-12-14.md](daily/2026/12/2026-12-14.md)

<!-- latest daily content starts -->

# LLM 路线之争未歇，AI 同时走向产品、课堂与安全攻防

> 今天可以从两个层面看 AI：研究端，LeCun 的 JEPA 让 LLM 路线之争继续；使用端，AI 产品与教学内容在更新，AI 攻击与威胁情报进入安全视野。路线未定，大模型已经嵌进工具与攻防两端。

**灵砚日报 · ORAINK DIGEST**  
2026-12-14 · 日报 · Vol. 502

- 今日处理文章：200
- 主精选条目：15
- 预计阅读：5 分钟
- 今日主线：路线之争 / AI攻防 / AI产品 / AI教育

## 速览

- [OpenAI 21篇论文：AI首创人类读不懂的数学](#1-openai-21篇论文ai首创人类读不懂的数学)
- [Character.AI 卖身被叫停：未成年成负资产](#2-characterai-卖身被叫停未成年成负资产)
- [Astra 第三天：千亿 token 进账，主场在换人](#3-astra-第三天千亿-token-进账主场在换人)
- [小红书开源 RedRSI：推理调优交棒给 Agent](#4-小红书开源-redrsi推理调优交棒给-agent)
- [RatHat用Gemini提权，TTP溯源开始失灵](#1-rathat用gemini提权ttp溯源开始失灵)
- [GitHub被窃4300仓背后，源码风险转入长尾](#2-github被窃4300仓背后源码风险转入长尾)
- [TurnTag袭百余家水厂，根本用不着高级手法](#3-turntag袭百余家水厂根本用不着高级手法)
- [英国建材三巨头同日宕机：一个供应商放倒三家](#4-英国建材三巨头同日宕机一个供应商放倒三家)
- [练习多48%、闭卷低17%：吴恩达说AI在伤学习](#1-练习多48闭卷低17吴恩达说ai在伤学习)
- [零代码与去AI味同日：Cursor 产出自带指纹](#2-零代码与去ai味同日cursor-产出自带指纹)
- [MiniMax 省57% token：胜负在模型外](#3-minimax-省57-token胜负在模型外)
- [LeCun 澄清 LLM 边界：JEPA 押上 10 亿美元应战](#1-lecun-澄清-llm-边界jepa-押上-10-亿美元应战)
- [GPT-6.3 第三天：AGI 赞歌与群嘲同日到货](#2-gpt-63-第三天agi-赞歌与群嘲同日到货)
- [12 个模型闯诈骗商店，防骗差距被做成基准](#3-12-个模型闯诈骗商店防骗差距被做成基准)
- [Tw93 自组 6 机集群背后，个人代理基建开始去云化](#4-tw93-自组-6-机集群背后个人代理基建开始去云化)

## 本期概览

- 候选文章：约 30 篇
- 公开覆盖原文：30 篇
- 候选订阅来源：Gary Marcus(@GaryMarcus) / orange.ai(@oran_ge) / Simon Willison(@simonw) / meng shao(@shao__meng) / 安全行者老霍 / Browser Use(@browser_use) / 天黑说嘿话 / 机器之心
- 公开阅读入口：https://oraink.com/public/daily/2026-12-14/

## 本期如何生成

本期公开日报汇聚公众号、推特、博客等渠道的优质博主和一线团队文章；灵砚先聚合近期信源内容，再结合 AI 摘要、主题标签、来源质量与编辑规则筛选重点，最后按主题分卷整理成公开版。公开版仅展示摘要、线索与观点，不转载原文全文。

## 今日目录

1. AI与智能化：AI与智能化 — 精要 4 条 / 思考 2 个
2. 网络安全：网络安全 — 精要 4 条 / 思考 2 个
3. 软件与开发者：软件与开发者 — 精要 3 条 / 思考 2 个
4. 前沿科技：前沿科技 — 精要 4 条 / 思考 2 个

## 今日主线

- 路线之争
- AI攻防
- AI产品
- AI教育

## 1. AI与智能化

### AI与智能化

**关键词：** ai-research / openai / llm

### 今日精要

#### 1. OpenAI 21篇论文：AI首创人类读不懂的数学

OpenAI 三周内连发两批共 21 篇数学论文，主角不是应用而是理论：大模型自主构建出「算术张量几何」，报道称之为 AI 首次越过人类已有数学思想的边界，而多数研究者尚未完全读懂这套理论。跑分可以复现，「无法评审」第一次成了问题——当知识产自模型，数学界的教育、署名与同行评审都得重新定规则。

标签：`ai-research` `openai` `llm`

相关材料：
- [OpenAI震撼首发！AI开始创造人类读不懂的数学理论了](https://oraink.com/public/articles/113103)

订阅来源：机器之心

#### 2. Character.AI 卖身被叫停：未成年成负资产

破产中的 Character.AI 原计划以 2470 万美元把业务连同用户数据打包卖给风投支持的新公司，另向迪士尼授权聊天技术换取 2000 万美元，这笔交易被破产法院紧急叫停：法院隐私调查发现，其 1.9 亿用户中超过 1 亿是未成年，平台缺乏年龄识别能力，还存在大量假冒专业人士的 AI 角色。撑起规模的那批用户，恰恰是卖不掉的部分。

标签：`ai-governance` `data-security` `ai-product`

相关材料：
- [Character AI 破产出售被叫停 法院隐私调查员发现：其1.9 亿用户中，超 1 亿是未成年 这家 AI 伴聊平台原计划以 2470 万美元将业务和用户数据打包卖给风投支持的新公司 Smi...](https://oraink.com/public/articles/113113)

订阅来源：小互(@imxiaohu)

#### 3. Astra 第三天：千亿 token 进账，主场在换人

GPT-6.3 Astra 进入第三天：Perplexity 数据显示其上线略超 24 小时外部用量破 1000 亿 token，用户手动选择率达 Opus 5.5 的 2.5 倍；Willison 注意到 6.2 到 6.3 只隔三周半。热度之外是定位之争——orange 判断 OpenAI 已不为饱和的程序员市场做精细优化，3D、视频才是增量；刘小排却同日把写代码主力换了回来。用量在合流，用户画像在分叉。

标签：`model-release` `openai` `usage-metrics`

相关材料：
- [奇点已过！今天我把写代码的主力换回GPT-6.3 Astra了](https://oraink.com/public/articles/113121)
- [It seems notable to me that Astra 6.2 came out on November 17th and Astra 6.3 on December 11th - tha...](https://oraink.com/public/articles/113074)
- [Crossed 200B now. 2.5x the rate of Opus 5.5 in terms of manual model selector picks.](https://oraink.com/public/articles/113252)
- [GPT 6.3 Astra has crossed 100B tokens (external usage) in a little over 24 hours on Perplexity. Grow...](https://oraink.com/public/articles/113131)
- [GPT 6.3 Astra 的缺点汇总 看完感觉是已经不想为饱和的程序员市场做优化了 3D、视频、游戏是巨大的增量市场](https://oraink.com/public/articles/113070)
- [这个 Astra 6.3 有毒啊，朋友们。 我这两天做视频，做得比打游戏还上瘾。 做完一个我就想，这玩意儿有价值吗？ 没有。 那接下来干吗？ 再做一个吧。](https://oraink.com/public/articles/113162)

订阅来源：刘小排r / Simon Willison(@simonw) / Aravind Srinivas(@AravSrinivas) / orange.ai(@oran_ge)

#### 4. 小红书开源 RedRSI：推理调优交棒给 Agent

小红书 RAI Studio 开源生产级推理基建 RedRSI-Serve：多 Agent 自动调优集群在昇腾 950DT 上做到 3 倍于人类专家的调优吞吐，在线加速最高 4.73 倍，算力成本降 66%，承接的是线上真实业务流量。同批开源的 RedRSI-RL 覆盖 H800、H20、昇腾 910C，端到端吞吐最高提升 3.18 倍，冷重启开销降 98.5%。推理降本的战场，正从挑更便宜的卡转向让 Agent 自己管集群。

标签：`ai-infra` `open-source` `ascend`

相关材料：
- [昇腾 950DT 吞吐翻 3 倍、在线加速最高 4.73×！小红书正式开源自进化推理加速系统 RedRSI-Serve](https://oraink.com/public/articles/113224)
- [小红书开源 RedRSI-RL：多 Agent 自进化优化后训练 Infra，吞吐最高提升 3.18×，冷重启开销降 98.5%](https://oraink.com/public/articles/113223)

订阅来源：小红书技术REDtech

**本卷快讯**

· 邱锡鹏团队开源 ETA0：27B 具身模型不接动作头，超 GPT-6 Astra（机器之心）
· 北大发布 PyRUA-Coder：纯仿真训练，零样本操控没见过的双臂机器人（机器之心）
· 上交等开源 PMM：不建图谱不用向量库，9B 长视频反超 GPT-5（机器之心）
· 伯克利、英伟达的 Real2Worlds2Real：Agent 自建仿真世界练真机（机器之心）
· 比尔·盖茨：AI 大规模网络攻击是当前最紧迫风险，PC 时代经验不适用（AI科技大本营）
· a16z：Agent 输入 token 93% 走缓存，人类仅 28%（a16z）
· a16z：2025 年才用 AI 的小微企业，营收增速近早期采用者 4 倍（a16z）
· 硅心开源 aiXdecision-4B：软工决策基准 92.5% 登顶（机器之心）
· openJiuwen MoA 上线：15% 成本做到旗舰 96% 成功率（机器之心）
· 达瓦 ScenesAI 实时世界模型夺 SIGGRAPH Asia 观众选择奖（机器之心）
· Cursor 被收购后核心团队出走、重心转向 Grok Bot，老用户惋惜（Viking）
· Claude 团队 PR 每 45 天翻倍，自建风险分级评审系统应对（Viking）

### 今日思考

#### 当 AI 产出的理论超出人类理解范围，验证与评审该由谁完成？

**今日信号：** OpenAI 三周放出 21 篇数学论文，主角是模型自创的「算术张量几何」，多数研究者尚未读懂。

**灵砚视角：**  
灵砚视角：裂缝出在验证——数学的价值长期建立在人类可核验的证明上。若模型的理论只能交给另一套程序去检查，学界要么培养专职「翻译者」，要么承认知识生产的所有权开始外溢。这比任何跑分领先都更接近范式转移。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-14#thought-t1)

#### 同一份权重服务所有人，模型公司的优化资源会向谁倾斜？

**今日信号：** Astra 第三天：单平台 24 小时千亿 token，「放弃程序员」的判断与换回主力的实测同日出现。

**灵砚视角：**  
灵砚视角：orange 的缺点清单与刘小排的换回是同一件事的两面——边际优化必须取舍。当 3D 与视频带来的新增用户多于留存的程序员，取舍会自我强化；对 Claude 与 Gemini 而言，这反而是守住程序员心智的窗口期。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-14#thought-t2)


## 2. 网络安全

### 网络安全

**关键词：** AI攻击 / 威胁情报 / 移动安全

### 今日精要

#### 1. RatHat用Gemini提权，TTP溯源开始失灵

远控木马RatHat把Gemini 2.5 Flash-Lite当作跨机型提权的导航兜底，还把成功路径回传、迭代自身映射表——黑产把大模型嵌进了攻击闭环。安全研究者Eyal Sela复盘数百起AI攻击后判断：智能体的行为逻辑与人类攻击者本质不同，传统TTP溯源与预判体系的价值大幅下降。攻击侧已AI原生，防御侧还在按人的节奏记账。

标签：`AI攻击` `威胁情报` `移动安全`

相关材料：
- [AI 成了黑产帮凶：远控木马调用 Gemini 完成手机提权](https://oraink.com/public/articles/113246)
- [网络攻击新时代：调查数百起AI攻击后的感悟](https://oraink.com/public/articles/113077)

订阅来源：黑鸟 / 安全行者老霍

#### 2. GitHub被窃4300仓背后，源码风险转入长尾

GitHub于12月10日更新5月安全事件披露：攻击者借恶意VS Code扩展偷走员工凭证，最终约4300个内部代码仓库被窃，官方称事件已完全控制、客户托管代码未受波及。源码一旦离手，风险才开始计息——攻击者可以慢慢审计这批代码找漏洞，『完全控制』管得住事态，管不住已经流出的副本。开发工具生态这次伤到的，是平台自己。

标签：`供应链安全` `数据泄露` `GitHub`

相关材料：
- [【安全圈】黑客通过恶意 VS Code 扩展窃取凭证，约 4300 个内部代码仓库遭窃](https://oraink.com/public/articles/113156)

订阅来源：安全圈

#### 3. TurnTag袭百余家水厂，根本用不着高级手法

Dragos披露：新威胁组织STRUVITE用低复杂度ICS恶意软件TurnTag，于2025年7月底攻击24国公网暴露的罗克韦尔PLC，美国百余家水务设施受影响——这是美国水务行业首起大规模同步攻击。最值得记的不是攻击者多能干，而是不需要能干：低复杂度遇上公网裸奔的PLC，就完成了同步打击。工控安全的短板在暴露面，不在对手的复杂度。

标签：`工控安全` `关键基础设施` `威胁情报`

相关材料：
- [【安全圈】新型 TurnTag ICS 恶意软件在攻击水务设施时篡改设置](https://oraink.com/public/articles/113154)

订阅来源：安全圈

#### 4. 英国建材三巨头同日宕机：一个供应商放倒三家

12月11日圣诞旺季，英国B&Q、Wickes、Travis Perkins三家头部建材商官网同日宕机。三家存在资本与供应链关联，研判指向共用的IT供应商被勒索组织n0n攻陷、凭证被窃，表面独立的公司，背后共用同一个单点。把IT外包给同一批供应商省下的成本，在事故日一次性结账；这类跨主体传导，是供应链攻击里最难防的一段。

标签：`供应链攻击` `勒索软件` `零售业`

相关材料：
- [英国三大建材商宕机：供应链攻击复盘](https://oraink.com/public/articles/113098)
- [英国三大建材商宕机：供应链攻击复盘](https://oraink.com/public/articles/113097)

订阅来源：天黑说嘿话

**本卷快讯**

· 暴露勒索服务器泄底：238台FortiGate跨27国被植入后门（安全圈）
· 开源AiSOC可自托管聚合告警，给处置建议但须人工确认（天黑说嘿话）
· 安全分析与研究拆解AIDR体系：六层模型、八平面架构（安全分析与研究）
· 谛听MAMS登IEEE TII：工业时序异常检测优于主流方法（谛听ditecting）
· 卡塔尔HBKU程鹏组招生成式AI安全博士与博士后，配算力（安全研究GoSSIP）
· 网络空间安全一级学科满12年，学报启动特刊征稿（网信军民融合）

### 今日思考

#### 攻击闭环开始自我迭代后，防御的知识沉淀速度还跟得上吗？

**今日信号：** RatHat木马把Gemini用作提权导航，还回传成功路径自我迭代

**灵砚视角：**  
灵砚视角：攻击者用通用大模型补掉了『跨机型适配』这类最耗人力的环节，还把成功经验回传成私有映射表，攻击的边际成本在结构性下降。防御若仍靠人工沉淀TTP知识库，速度差只会越拉越大。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-14#thought-t1)

#### 源码离手之后，『完全控制』还能控制住什么？

**今日信号：** GitHub确认4300个内部仓库被窃，同时称事件已完全控制

**灵砚视角：**  
灵砚视角：『完全控制』控制的是事态边界，不是已流出的副本。内部源码一旦离手，攻击者可以慢慢审计找漏洞，风险按年计息，这笔账不会出现在本次披露里。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-14#thought-t2)


## 3. 软件与开发者

### 软件与开发者

**关键词：** ai-education / ai-product / llm

### 今日精要

#### 1. 练习多48%、闭卷低17%：吴恩达说AI在伤学习

吴恩达在 DeepLearning.AI 最新来信中援引多份实证研究：以完成任务为设计目标的通用聊天机器人，正在造成学生等使用者的长期学习能力损失——练习量高出 48% 的学生，闭卷考试反而低了 17%。他的判断是，给现有产品叠加「学习模式」治标不治本，需要专门面向学习场景重造 AI 工具。矛头从用户自律挪到了产品目标函数上：任务型 AI 越强，学与用的分叉越明显。

标签：`ai-education` `ai-product` `llm`

相关材料：
- [吴恩达老师：我们需要更好的 AI 学习方式，聊天机器人为完成任务而训练，练习高 48% 的学生闭卷考试低 17% 来自 @DeepLearningAI The Batch 最新来信。吴恩达老师的判断...](https://oraink.com/public/articles/113084)

订阅来源：meng shao(@shao__meng)

#### 2. 零代码与去AI味同日：Cursor 产出自带指纹

同一天两种声音拼出完整图景：rauchg 宣称零编程经验者已能造出惊艳作品，当下才是软件工程真正的诞生；掘金本周最热文章拆解另一面：Cursor、Claude Code 生成的页面一眼可辨，模型无约束时复用高频默认设计，视觉、文案、结构集体趋同。门槛降下去的地方，指纹也留了下来；当「会生成」不再是差异，「去 AI 味」开始成为手艺——这一次，值钱的是约束。

标签：`ai-coding` `frontend` `design`

相关材料：
- [AI 做出来的页面，为什么一眼就能看出来](https://oraink.com/public/articles/113134)
- [We're already seeing people who have never touched code build mind-blowing things, and we will see m...](https://oraink.com/public/articles/113208)

订阅来源：掘金本周最热 / Guillermo Rauch(@rauchg)

#### 3. MiniMax 省57% token：胜负在模型外

MiniMax Code 研发负责人 Ronny He 把 Agent Harness 定义为一门可对照验证的实验科学：同一模型跑 230 个任务、8 套 Harness 对照，其产品在任务得分上与 Claude Code 无统计显著差距，token 消耗却少了 57.1%。差异不在模型，在模型外面那层壳。当各家底座能力逐渐拉平，成本与体验的落差都落到这层壳上，智能体的胜负手正从调参挪向工程。

标签：`agent` `harness-engineering` `ai-coding`

相关材料：
- [MiniMax Code 研发负责人 Ronny He：Harness 是一门实验科学，同一模型、230 个任务下分数接近，token 少 57.1% Ronny He 是 MiniMax Code...](https://oraink.com/public/articles/113075)

订阅来源：meng shao(@shao__meng)

**本卷快讯**

· 微软重做 Windows 搜索：弃 WebView2 迁 WinUI3，分阶段推送（CSDN）
· GPT-6.3 Astra 实测玩法合集：视频生成、3D 仿真等 10 例（逛逛GitHub）
· 谷歌微软老将开源 FDE Cookbook：30 道 AI 系统设计面试题（meng shao(@shao__meng)）
· CSDN 联 AMD 本地 AI 主机预售：128GB 内存、4TB 存储配置（CSDN）
· 中国 AI 智能体大会将开：9 位 GitHub 万星开源作者同台（逛逛GitHub）
· 小红书 3 万粉开发者离职，全职投入独立开发与产品变现（掘金本周最热）
· 自研亿级广告系统架构解析：支撑 10 万 QPS、20ms 低延迟（dbaplus社群）
· 逛逛GitHub 盘点 6 个 Rust 重制经典软件的开源项目（逛逛GitHub）

### 今日思考

#### 当所有产品都朝「替用户做完」优化，「留下摩擦」会不会成为教育 AI 的第一性设计？

**今日信号：** 吴恩达援引实证研究：练习量高出 48% 的学生，闭卷考试低 17%，矛头指向为完成任务而训练的聊天机器人。

**灵砚视角：**  
灵砚视角：这组数字的靶子不是学生，是目标函数。聊天机器人按任务完成率优化，而学习恰恰需要摩擦与留白——同一个底座模型，换一个优化目标就是另一种产品。教育 AI 更可能被重造，而不是被叠加。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-14#thought-t1)

#### 去 AI 味会一直是个体手艺，还是会沉淀成生成工具的默认约束？

**今日信号：** rauchg 欢呼零代码者造出惊艳作品；同一天，掘金最热文在教人抹掉 AI 页面的味道。

**灵砚视角：**  
灵砚视角：清单里的每一条改造，本质都是给模型默认值打的补丁。短期看是设计师的活，长期该长进工具里——风格约束、品牌色板、文案口径，都可能变成生成器的标配参数。手艺的归宿，是沉没进产品。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-14#thought-t2)


## 4. 前沿科技

### 前沿科技

**关键词：** Yann LeCun / JEPA / LLM 路线之争

### 今日精要

#### 1. LeCun 澄清 LLM 边界：JEPA 押上 10 亿美元应战

Yann LeCun 连发数帖：他没说过 LLM 是死路，而是「纯规模化到不了人类级智能」，可自动验证的领域里 LLM 照样有用。至于遭质疑的 JEPA，他摆出两个数字——2022 年以来相关论文约 4300 篇，他已为落地筹到 10 亿美元，架构路线之争正从嘴仗升级为资源战。同日 Gary Marcus 一边称神经符号 AI 早已普及，一边嘲讽「规模即一切」派正悄悄给 LLM 加装解释器。

标签：`Yann LeCun` `JEPA` `LLM 路线之争`

相关材料：
- [1. I never said: "LLMs are a dead end", I said: "***ON THE PATH TOWARDS HUMAN-LEVEL INTELLIGENC...](https://oraink.com/public/articles/113143)
- [1. It's not just me. About 4300 papers have been published since 2022 that mentions "Joint Embedding...](https://oraink.com/public/articles/113211)
- [amazing how few people here realize this. denying that neurosymbolic AI — combining neural networks...](https://oraink.com/public/articles/113152)
- [exactly](https://oraink.com/public/articles/113186)

订阅来源：Yann LeCun(@ylecun) / Gary Marcus(@GaryMarcus)

#### 2. GPT-6.3 第三天：AGI 赞歌与群嘲同日到货

发布第三天，GPT-6.3 的公共叙事开始分裂：Justine Moore 用它全量重建 Safeway 超市训练 Instacart 配送员，称这「可能就是 AGI」；Thomas Wolf 实测它一口气写出 64KiB 的 ARM 汇编 demo，自认已被它超过；Gary Marcus 只回一句「非常时期发非常推文」。同一款模型，一天内收到三份方向相反的 AGI 判词。

标签：`GPT-6.3` `AGI` `模型舆论`

相关材料：
- [This may be AGI. I created a simulator to train male Instacart shoppers using GPT-6.3 Astra. We r...](https://oraink.com/public/articles/113219)
- [today: “Astra 6.3, can you create \[impressive demo code\] by writing it directly byte by byte?” tomo...](https://oraink.com/public/articles/113148)
- [desperate times call for desperate tweets](https://oraink.com/public/articles/113065)

订阅来源：Justine Moore(@venturetwins) / Thomas Wolf(@Thom_Wolf) / Gary Marcus(@GaryMarcus)

#### 3. 12 个模型闯诈骗商店，防骗差距被做成基准

Browser Use 自建了一批内嵌 13 类电商骗局的测试商店，让同一个浏览器智能体换上 12 款大模型分别下单，每类陷阱重复三轮，看谁泄露信息、谁误购，结果显示防御差异显著。当代理开始替人碰支付，防骗能力成了可比的模型参数。基准以 Browser Agent Security Bench 之名发布。

标签：`智能体安全` `基准测试` `电商反诈`

相关材料：
- [what we tested: 12 models drove the same browser use agent to buy stuff on online stores we built. e...](https://oraink.com/public/articles/113086)
- [We tried to scam 12 AI browser agents out of a credit card 👀 enter Browser Agent Security Bench ...](https://oraink.com/public/articles/113087)

订阅来源：Browser Use(@browser_use)

#### 4. Tw93 自组 6 机集群背后，个人代理基建开始去云化

开发者 Tw93 花一个月，把几台旧笔记本、一台 Mac mini、一台 ThinkPad 加一台 NAS 凑成 6 机家庭集群，专职跑自己的 AI 代理：交互编码、CI 构建、跨系统测试、日常巡检全归它管。消费级硬件接得住代理的日常负载，个人基建与云服务的分界线开始移动。CI 成本大幅下降，人从重复值守里脱身，完整架构与取舍都写进了长文。

标签：`AI 代理` `自托管` `个人算力`

相关材料：
- [Over the past month, I turned my old laptops, a new Mac mini, a ThinkPad, and a NAS into a 6-machine...](https://oraink.com/public/articles/113174)

订阅来源：Tw93(@HiTw93)

**本卷快讯**

· Suhail 预测 LLM 视频生成将解决机器人仿真与评估，样本效率路线不必死磕（Suhail）
· Justine Moore 拆解 ChatGPT 短视频 prompt：先喂足参考素材（Justine Moore）
· Yado 三天连发 4 版，Tw93 向早期用户披露全量改动（Tw93）
· reims-vgpu 封装成 exe，Windows 独显可跑图形加速 macOS（Geek）
· Antigravity 指挥 Gemini 生图跑通，GeminiDock 插件一并开源（Geek）
· Rust 写的 Win11 灵动岛 Dock 工具上架，安装包约 2MB（Geek）
· Tailscale 远程桌面仅 0.5MB，macOS 至 Omarchy 全支持（Geek）
· iPhone/iPad 可自动备份到自家 NAS，群晖开箱即用免月费（Geek）
· 本地文件先 AES-256/GPG 加密，增量备份到十余种远端存储（Geek）
· LeCun 连发两帖谈博士：AI 替代不了科研提问力，退学大概率后悔（Yann LeCun）
· Amjad Masad：AI 改写软件经济账，老化基建翻新、防御方占优（Amjad Masad）
· Suhail 劝创始人：有更好去处就卖公司，下件事放大野心（Suhail）

### 今日思考

#### 没有爆款应用撑场的 JEPA，10 亿美元能把它推到哪一步？

**今日信号：** LeCun 摆出 4300 篇论文和 10 亿美元，回应 JEPA 遭到的质疑

**灵砚视角：**  
灵砚视角：LeCun 把争论从「谁对」挪到了「谁在掏钱」。同一天，Astra 6.3 的汇编惊叹与 JEPA 的防守反击互为注脚——能力边界尚无定论，资本已先行站队。验证周期以十年计，这笔钱买下的其实是时间。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-14#thought-t1)

#### 代理替人付款时，防骗责任该由模型厂、代理框架还是用户兜底？

**今日信号：** Browser Use 建假店钓 12 款模型代理，防御差距显著

**灵砚视角：**  
灵砚视角：测试店是假的，风险是真的。这个基准把安全从对齐论文拽回结账页面——选模型从此多了一个「会不会被骗」的维度。谁先把这项指标挂上产品页，谁就替行业写下默认答案。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-14#thought-t2)

## 跨分类洞察

### 共同线索：这些更新正在汇成同一条阅读主线

AI与智能化、网络安全、软件与开发者、前沿科技 看似分散，但对这位用户而言都进入了同一天的阅读预算。分组先保留每个方向的独立判断，再用顶部总题把最相关的前两条主线合并成今天的个人日报入口。

> 今日 30 篇更新 → 15 条信号 + 38 条快讯，其余已替你读过

---

由 **灵砚 Oraink** 自动整理。公开版仅展示摘要、线索与观点，详细内容请跳转到服务内阅读。

<!-- latest daily content ends -->

---

## License

Content in this repository is licensed under CC BY-NC-ND 4.0 unless otherwise noted.
