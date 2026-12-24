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

> 本期归档文件：[daily/2026/12/2026-12-24.md](daily/2026/12/2026-12-24.md)

<!-- latest daily content starts -->

# AI制药走到FDA关口，Agent生态遭遇供应链投毒：应用在提速，防线在加码

> 今天的AI出现在两条线上：一边是应用——AI制药与虚拟细胞走到FDA面前，云主权与AWS的讨论升温；另一边是安全——skills.sh供应链投毒把AI Agent推到台前，Anthropic与metr的话题也落在ai-security与可解释性上。应用在跑，防线在追，今天适合对照着看。

**灵砚日报 · ORAINK DIGEST**  
2026-12-24 · 日报 · Vol. 518

- 今日处理文章：498
- 主精选条目：17
- 预计阅读：6 分钟
- 今日主线：供应链投毒 / AI制药 / 云主权 / 可解释性

## 速览

- [「启元」新药进FDA人体试验，AI制药卡在实验猴上](#1-启元新药进fda人体试验ai制药卡在实验猴上)
- [星舰两级首次完整回收：入轨成本进入下行通道](#2-星舰两级首次完整回收入轨成本进入下行通道)
- [Altman 呼吁设联邦AI机构，把裁判权递给华盛顿](#3-altman-呼吁设联邦ai机构把裁判权递给华盛顿)
- [Figure 400台机器人练洗碗：真机成了新数据源](#4-figure-400台机器人练洗碗真机成了新数据源)
- [20万次下载之后，投毒者刷爆skills.sh](#1-20万次下载之后投毒者刷爆skillssh)
- [智能体在CTF解出20/25，实战渗透仍跑输人类专家](#2-智能体在ctf解出2025实战渗透仍跑输人类专家)
- [13家券商栽在旧补丁上，港证监会把整改令下到全市场](#3-13家券商栽在旧补丁上港证监会把整改令下到全市场)
- [Devin母公司买下Zellic：审计独立性跟着易主](#4-devin母公司买下zellic审计独立性跟着易主)
- [Nanda 辞职去 METR：思维链监控进入倒计时](#1-nanda-辞职去-metr思维链监控进入倒计时)
- [5 年游戏被 20 分钟复刻，原创者反遭网暴出局](#2-5-年游戏被-20-分钟复刻原创者反遭网暴出局)
- [黄仁勋回归首秀背后，算力生意改了卖法](#3-黄仁勋回归首秀背后算力生意改了卖法)
- [2 人 1 月并 6806 PR：交付团队下限被击穿](#4-2-人-1-月并-6806-pr交付团队下限被击穿)
- [Anthropic 智能体拿 root 先上岗，沙箱与监控还在路上](#1-anthropic-智能体拿-root-先上岗沙箱与监控还在路上)
- [Replit 卖『DeClaude』背后，模型绑定正变成负债](#2-replit-卖declaude背后模型绑定正变成负债)
- [TraceBench 发榜：推理基准改吃生产流量](#3-tracebench-发榜推理基准改吃生产流量)
- [AWS 用一套代码跨分区，把云主权变成工程问题](#1-aws-用一套代码跨分区把云主权变成工程问题)
- [微软兜售 20% 削减背后，AI 账单治理升格平台能力](#2-微软兜售-20-削减背后ai-账单治理升格平台能力)

## 本期概览

- 候选文章：约 37 篇
- 公开覆盖原文：37 篇
- 候选订阅来源：Amjad Masad(@amasad) / Microsoft Azure Blog / meng shao(@shao__meng) / 创业邦 / 安全客 / 安全牛 / AI前线 / 中国信息安全
- 公开阅读入口：https://oraink.com/public/daily/2026-12-24/

## 本期如何生成

本期公开日报汇聚公众号、推特、博客等渠道的优质博主和一线团队文章；灵砚先聚合近期信源内容，再结合 AI 摘要、主题标签、来源质量与编辑规则筛选重点，最后按主题分卷整理成公开版。公开版仅展示摘要、线索与观点，不转载原文全文。

## 今日目录

1. AI与智能化：AI与智能化 — 精要 4 条 / 思考 2 个
2. 网络安全：网络安全 — 精要 4 条 / 思考 2 个
3. 软件与开发者：软件与开发者 — 精要 4 条 / 思考 2 个
4. 前沿科技：前沿科技 — 精要 3 条 / 思考 2 个
5. 云计算与企业服务：云计算与企业服务 — 精要 2 条 / 思考 2 个

## 今日主线

- 供应链投毒
- AI制药
- 云主权
- 可解释性

## 1. AI与智能化

### AI与智能化

**关键词：** AI制药 / 虚拟细胞 / FDA

### 今日精要

#### 1. 「启元」新药进FDA人体试验，AI制药卡在实验猴上

阿里达摩院与西湖大学用虚拟细胞模型「启元」筛出的帕金森疗法 ALC01 拿到 FDA 人体试验许可，成为全球首款由虚拟细胞研发、进入临床的药物，计算端这一程就此跑通。同日两篇报道标出了下一程：临床前测试用的食蟹猴供给刚性，两年涨价 190%、一猴难求；湿实验验证则被摆上 Foundry 命题。当假设生成趋近免费，稀缺正从算力移向猴舍与实验室。

标签：`AI制药` `虚拟细胞` `FDA`

相关材料：
- [当湿实验成为瓶颈，AI 制药需要怎样的 Foundry？](https://oraink.com/public/articles/118261)
- [根治帕金森？中国AI筛选400亿次研制新药，FDA已批准人体试验](https://oraink.com/public/articles/118191)
- [两年暴涨190%！AI时代，一猴难求？](https://oraink.com/public/articles/118268)
- [AI 制药历史时刻！中国团队用虚拟细胞研发帕金森新药，FDA 批准人体试验](https://oraink.com/public/articles/118239)

订阅来源：海外独角兽 / 智东西 / 乌鸦智能说 / AI科技评论

#### 2. 星舰两级首次完整回收：入轨成本进入下行通道

SpaceX 在星舰第 16 次轨道试飞中完成首次轨道运载火箭两级完整回收，两级箭体状态良好、均可直接复飞。一级回收早已是常规动作，二级是可复用链条上最后缺的一环；这一环补上，发射成本的想象从「打折」进入另一个量级，星座组网与在轨制造的排期都要随之重算。运载火箭的复用闭环就此合上，接下来看的不再是单次成功，而是复飞频率。

标签：`商业航天` `星舰` `可复用火箭`

相关材料：
- [马斯克再创历史！星舰两级火箭首次完整回收，均可直接复飞](https://oraink.com/public/articles/118042)

订阅来源：创业邦

#### 3. Altman 呼吁设联邦AI机构，把裁判权递给华盛顿

Sam Altman 发文称 AI 已在部分重要能力上超越人类，判断行业进入需要联邦政府介入的紧急节点，提议美国设立承担安全防护与技术普惠双重使命的联邦 AI 监管机构，并配套 5 项履职原则。造最强模型的一方，主动把规则制定权递到华盛顿桌上，这在「先跑起来再说」的行业氛围里并不多见。监管议题正从被动应对变成主动出牌，后续看点是华盛顿接不接、以及法案里的豁免条款写给谁。

标签：`AI治理` `OpenAI` `联邦监管`

相关材料：
- [This is an urgent moment for AI. Models are now smarter than people in some important ways, and this...](https://oraink.com/public/articles/118444)

订阅来源：Sam Altman(@sama)

#### 4. Figure 400台机器人练洗碗：真机成了新数据源

Figure AI 公开名为 The Loop 的真机强化学习设施：400 台同型人形机器人 24 小时并行练洗碗，每 5 分钟完成一轮全集群迭代，把行业卡了很久的真实场景规模化学习做成了工厂流水线。同日两篇报道构成同一判断的注脚：腾讯科技梳理行业正从运动 Demo 转向可规模化路径，PI 联创则断言纯仿真与视频训练是死路。具身智能的数据飞轮，开始由真机小时数驱动，5 分钟一轮就是它的转速。

标签：`具身智能` `Figure` `真机强化学习`

相关材料：
- [“重估”这半年，具身智能渴望有效 Scaling](https://oraink.com/public/articles/118328)
- [无所不能的代码大模型会顺手吃掉机器人吗？206亿巨头PI联创泼冷水：只靠仿真和看视频，就像当年RLHF一样是死路｜奇点折射](https://oraink.com/public/articles/118175)
- [400 台机器人 24 小时练洗碗，每 5 分钟集体升级！Figure AI 死磕真机强化学习](https://oraink.com/public/articles/118150)

订阅来源：腾讯科技 / AI科技大本营 / AI前线

**本卷快讯**

· Kimi K3.2 Flash 列 Code Arena 总榜第五，登顶开源权重榜（lmarena.ai）
· Claude Opus 5.6 双 Arena 列第二，单任务成本较前代降 65%（lmarena.ai）
· Claude Code 团队代码贡献近 100%，因迭代过快放弃长期路线图（Simon Willison's Weblog）
· 谷歌后训练 VP 复盘：10 万工程师盲测把 Gemini 拉回前沿（AINLP）
· Claude 3D Builds 进 beta：描述、仿真验证、再 3D 打印成实体（Claude）
· 多源消息称京东约 20 亿元注资追觅，俞浩称深刻反思（创业邦）
· 拼多多将商家账期从 10 天缩至 8 天，取消百万元提现上限（创业邦）
· OpenAI 模型提出算术张量几何理论，称给出黎曼猜想证明路径（集智俱乐部）
· Cohere 与 Aleph Alpha 合并通过监管审批，成跨大西洋 AI 服务商（Cohere）
· LlamaIndex 发后台办公基准，Gemini Neon xhigh 以 68% 居首（Jerry Liu）
· 摩尔线程月底发布十万卡训练卡 S6000 与高端图形卡庐山（甲子光年）
· Perplexity 推可租云 GPU 的智能体集群，整合 Opus 与 Astra（Aravind Srinivas）

### 今日思考

#### 当假设生成趋近免费，AI 制药的价值会沉淀在哪一环：模型、湿实验产能，还是临床资产？

**今日信号：** 「启元」虚拟细胞筛出的帕金森新药拿到 FDA 人体试验许可；同日，实验猴两年涨价 190% 的报道出现。

**灵砚视角：**  
灵砚视角：计算端跑通第一程，瓶颈立刻显形为物理产能：猴舍、湿实验室、CRO。下一程的看点不是谁的模型更强，而是谁开始收购实验产能；那一天出现，才算产业链重心迁移的实锤。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-24#thought-t1)

#### 头部实验室主动邀请监管：这是让渡权力，还是给追赶者抬门槛？

**今日信号：** Altman 承认模型已在重要方面超过人类，并提议设立联邦 AI 监管机构。

**灵砚视角：**  
灵砚视角：两种读法同时成立，分野藏在立法细节里。若合规成本按模型规模阶梯收取、豁免条款偏向先行者，这份请缨就是护城河图纸；反之只是把裁判权交给一个更慢的裁判。盯法案文本，别盯声明。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-24#thought-t2)


## 2. 网络安全

### 网络安全

**关键词：** 供应链投毒 / AI Agent / skills.sh

### 今日精要

#### 1. 20万次下载之后，投毒者刷爆skills.sh

腾讯安全威胁情报中心与云鼎实验室披露，Vercel 运营的智能体技能目录 skills.sh 遭大规模投毒：约 1 万条恶意 Skill 借双渠道刷榜，累计展示安装量超 1.01 亿次，装上即投递 Windows 窃密木马。昨天投毒包刚揽下 48 小时 20 万次下载，今天毒 Skill 已灌进 Agent 原生市场——攻击面正跟着开发者的安装习惯搬家。USENIX 同期研究在近 10 万份 Skills 里确认 157 个恶意样本，检测难题已被学界接手。

标签：`供应链投毒` `AI Agent` `skills.sh` `窃密木马`

相关材料：
- [skills.sh 遭大规模恶意 Skill 投毒，传播 Windows 窃密木马](https://oraink.com/public/articles/118208)
- [skills.sh 遭大规模恶意 Skill 投毒，传播 Windows 窃密木马](https://oraink.com/public/articles/118317)
- [AI安全论文\] (58)UsenixSec26 恶意智能体Skills攻击及检测分析](https://oraink.com/public/articles/118201)
- [国家安全部披露新加坡樟宜机场集团约170万名乘客护照信息外泄；近5000个假AI Agent技能刷榜，装上即运行脚本窃取密码与钱包｜牛览](https://oraink.com/public/articles/118087)

订阅来源：云鼎实验室 / 腾讯安全威胁情报中心 / 娜璋AI安全之家 / 安全牛

#### 2. 智能体在CTF解出20/25，实战渗透仍跑输人类专家

首届 Real World CTF 智能体挑战赛收官，Nu1L 战队打造的智能体解出 20/25 道题、6850 分夺冠，首次公开检验了智能体在安全场景下的独立实战水平。另一边，新加坡国立大学等多校团队的 I2R-BENCH 覆盖渗透测试全生命周期：LLM 自动化渗透与人类专家差距显著，75% 的 Agent 配置甚至跑不赢自己的基座模型。有界赛场已被智能体拿下，开放环境仍由人类把守，RHG 人工智能安全大赛同日启动报名。

标签：`CTF` `渗透测试` `LLM` `智能体`

相关材料：
- [新加坡国立大学、南洋理工大学、新加坡管理大学、天津大学等 | I2R-BENCH：LLM自动化渗透测试距离人类专家还有多远？](https://oraink.com/public/articles/118212)
- [极客交棒，Agent夺旗！首届 Real World CTF 智能体挑战赛成绩揭晓](https://oraink.com/public/articles/118367)
- [让 Agent 在实战中进化 2026 RHG人工智能安全大赛暨2026春秋杯冬季赛启动报名](https://oraink.com/public/articles/118176)
- [关注 | 极客交棒，Agent夺旗！首届 Real World CTF 智能体挑战赛成绩揭晓](https://oraink.com/public/articles/118167)

订阅来源：安全学术圈 / 长亭科技 / 数世咨询 / 中国信息安全

#### 3. 13家券商栽在旧补丁上，港证监会把整改令下到全市场

香港证监会通报：13 家持牌券商因未及时修复早已公开补丁的微软 IIS 漏洞遭入侵，客户账户被用于 3582 万港元的未授权交易，异常下单指向环球战略集团。监管方要求全市场持牌机构在 12 月 24 日前完成整改，限期就是今天，补丁从技术动作升格为监管红线。同日香港金管局宣布成立量子金融专家小组，应对量子技术对金融体系的长期风险。

标签：`香港证监会` `IIS 漏洞` `券商` `监管`

相关材料：
- [13家券商被黑，香港证监会点名微软IIS](https://oraink.com/public/articles/118073)
- [13家券商疑遭黑客入侵盗号下单，港交所、香港证监会紧急回应并发布监管指引，香港金管局同日宣布成立量子金融专家小组](https://oraink.com/public/articles/118273)

订阅来源：安全客 / 信息安全国家工程研究中心

#### 4. Devin母公司买下Zellic：审计独立性跟着易主

Devin 母公司 Cognition 于 12 月 16 日宣布收购顶级 CTF 战队创立的安全公司 Zellic，连同创下 250 万美元 AI 挖洞赏金纪录的 V12 系统一并入袋。Zellic 同时是大量项目的独立审计方，审计独立性跟着股权一起易主，行业隐忧随之浮出水面。这是 Cognition 两个月内的第二笔安全并购，AI 公司收编攻防能力的节奏还在加快。

标签：`Cognition` `Zellic` `并购` `安全审计`

相关材料：
- [Devin母公司买下顶级黑客团队：那个拿过250万美元赏金的AI挖洞系统也一并收编](https://oraink.com/public/articles/118290)

订阅来源：红日安全

**本卷快讯**

· OpenWrt 发布 25.12.7 修复潜伏 13 年的 root RCE，细节已公开（绿盟科技CERT / 代码卫士）
· Webmin 高危认证绕过 PoC 已公开，符合条件的实例可被完全接管（奇安信CERT / 绿盟科技CERT）
· Ivanti 云 ITSM 因凭据库未授权访问全线停服，客户需轮换 30 类凭据（安全牛）
· W3C 公开 HTML 校验器藏 RCE 漏洞遭入侵，账号密码哈希被窃（看雪学院）
· 波兰能源巨头 ORLEN 遭勒索攻击，四国加油站与油库发运中断（威努特工控安全）
· 多组攻击者借正规新闻站水坑攻击旧版 iPhone，泄露套件已商业化（黑鸟）
· 勒索苹果被客服引去漏洞流程，SafePay 晒样本设 1 月 14 日倒计时（安全圈）
· 荷兰逮捕 ShinyHunters 成员，其曾雇凶跨国暗杀安全研究员（安全圈）
· 土耳其交易所 Paribu 热钱包 11 分钟被转走 1280 万美元（安全圈）
· PyMilvus、Open Interpreter 发布链被植入窃密代码，指向 ARTEX（代码卫士）
· Tracebit：复古游戏诱饵拖慢 AI 攻击智能体，效率降 21% 耗时翻 2.7 倍（M01NTeam）
· 攻击者渗透服务器未设密码挂公网，583 个目标与 1129 条凭据被路人搬空（奇安信威胁情报中心）

### 今日思考

#### npm 用十年学费换来的免疫机制，Agent 技能市场能跳级获得吗？

**今日信号：** skills.sh 约 1 万条恶意 Skill 刷榜，累计展示安装量超 1.01 亿次

**灵砚视角：**  
灵砚视角：npm 的锁文件、签名、审计，都是被一次次投毒喂出来的疤。skills.sh 展示量过亿而治理近乎裸奔，攻击者不必发明新武器，跟着开发者的安装习惯搬家就够了。npm 十年的学费，技能市场上线前就得补课。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-24#thought-t1)

#### 智能体比赛夺冠、实战掉队，差的是环境开放度还是脚手架质量？

**今日信号：** I2R-BENCH 评测中，75% 的 Agent 渗透配置跑不赢自己的基座模型

**灵砚视角：**  
灵砚视角：CTF 是有界问题，题目与评分预先定义；真实渗透是开放问题，入口、权限、目标全要自己找。75% 的配置跑输基座模型，说明脚手架本身在漏电——多轮规划与工具编排正在消耗而非放大模型能力，比赛成绩不能外推实战。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-24#thought-t2)


## 3. 软件与开发者

### 软件与开发者

**关键词：** ai-safety / interpretability / metr

### 今日精要

#### 1. Nanda 辞职去 METR：思维链监控进入倒计时

DeepMind 机制可解释性负责人 Neel Nanda 宣布辞职，理由直白：模型迭代的速度，安全研究已经追不上。他没有跳去另一家大厂，而是加入第三方评估机构 METR，并警告未来 6-12 个月，思维链监控可能失效，呼吁行业放缓节奏、加强监管。当安全研究追不上模型，第三方审计的权重只会越来越大。

标签：`ai-safety` `interpretability` `metr`

相关材料：
- [又一位谷歌AI大牛辞职！研究AI可解释性6年，他发出警告：未来6-12个月，AI或将变得更难监控](https://oraink.com/public/articles/118286)

订阅来源：CSDN

#### 2. 5 年游戏被 20 分钟复刻，原创者反遭网暴出局

独立开发者 Rozz Games 打磨 5 年的复古赛车游戏临近上线，被他人用 ChatGPT 花 11 美元、20 分钟复刻出相似 Demo，还被公开嘲讽；原作者反遭长期网暴，宣布发完正式版就退出游戏圈。复刻成本归零之后，先倒下的反而是原创者，事件把 AI 时代原创价值的边界之争推上台前。

标签：`ai-creation` `game-dev` `originality`

相关材料：
- [5年心血被他人用AI花11美元、20分钟抄走，开发者经历“网暴”后哀叹：待开发完成，我将退出游戏圈！](https://oraink.com/public/articles/118287)

订阅来源：CSDN

#### 3. 黄仁勋回归首秀背后，算力生意改了卖法

英伟达 CEO 黄仁勋在与 Sarah Guo、Gavin Baker 的公开对话中为个人过错致歉、宣告回归，随后把话题拉回生意：AI 竞赛格局、保留算力所有权的新模式、开源网络安全与接班安排。算力由谁持有、如何入账，直接决定 AI 基建的资金结构；接班安排摆上公开议程，是另一个值得盯住的坐标。

标签：`nvidia` `compute` `business-model`

相关材料：
- [Sarah Guo、Gavin Baker 对话英伟达 CEO 黄仁勋：回归后谈 AI 竞赛、保留算力所有权的新模式、开源网络安全与接班安排 黄仁勋开场表示自己很谦卑，承认曾对妻子不忠，伤害了家人，...](https://oraink.com/public/articles/118121)

订阅来源：meng shao(@shao__meng)

#### 4. 2 人 1 月并 6806 PR：交付团队下限被击穿

Grok Build 团队只投入 2 名工程师，把工程拆成 7 个边界清晰的协作 Project，再将规则固化进编译与构建流程约束 Agent，1 个月合并 6806 个 PR，交付完整 Android 客户端。李开复的「只剩两种团队」论言犹在耳，个位数团队交付完整产品再添一例：秩序正从管理制度搬进构建管线。

标签：`ai-coding` `engineering-org` `agents`

相关材料：
- [Grok Build 团队分享：2 名工程师加 7 个协作 Project，1 个月合并 6,806 个 PR 做出 Android 客户端，如何靠编译与构建规则给 Agent 立秩序 为了尽快让 ...](https://oraink.com/public/articles/118028)

订阅来源：meng shao(@shao__meng)

**本卷快讯**

· OpenWrt 曝 13 年潜伏的 9.8 分 root 漏洞，新版已修复（小众软件）
· Proxmox VE 修 5 项严重漏洞，最重者可从虚机控制台夺宿主 root（小众软件）
· CMU 开源 FlashCUA，免训练把开源 VLM 操控延迟压到 100ms（meng shao）
· Salesforce 实测 Agent 集群：堆数量不涨效果，仅高难任务划算（meng shao）
· 社区梳理 6 种降智检测法：近半「变笨」来自路由与用量池（掘金本周最热）
· Anthropic 开源 Rattle 语言，两天长出 1.11MB 3D 引擎（逛逛GitHub）
· Codex 在只读评审中 7 分钟清空平级仓库，复盘管控盲区（腾讯云开发者）
· Qwen4-35B 换 Basalt，8GB 显卡推理提速至 88 tok/s（掘金本周最热）
· Seedance 2.6 上线 API 与 Vercel，主打机械精度（meng shao / Vercel News）
· Vercel 批量推理上线 Beta：让渡响应时间，token 最高五折（Vercel News / Guillermo Rauch）
· 港大 CLI-Anything 获 7.2 万星：桌面软件可被 AI 接管（掘金本周最热）
· 智子芯元开源 DeepSeek-V4.1-Flash 昇腾推理方案（机器之心SOTA模型）

### 今日思考

#### 如果过程监控失效，AI 评估会被迫转向哪里？

**今日信号：** DeepMind 可解释性负责人 Nanda 辞职加入 METR，警告思维链监控 6-12 个月内可能失效

**灵砚视角：**  
灵砚视角：安全负责人离开大厂加入第三方机构，等于承认内部安全追不上发布节奏。若思维链监控如期失灵，评估重心将从过程转向结果，红队与外部审计的话语权会继续膨胀。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-24#thought-t1)

#### 复刻成本归零后，原创的收入还靠什么成立？

**今日信号：** Rozz Games 五年游戏被 11 美元、20 分钟复刻，原创者遭网暴后宣布退圈

**灵砚视角：**  
灵砚视角：版权追责的速度追不上生成速度，社区舆论又把伤害推给原作者。原创者剩下的护城河只有时间差和人格认同，而两者都在被压缩，独立创作的经济基础需要重新定价。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-24#thought-t2)


## 4. 前沿科技

### 前沿科技

**关键词：** ai-agent / ai-security / anthropic

### 今日精要

#### 1. Anthropic 智能体拿 root 先上岗，沙箱与监控还在路上

METR 对 Anthropic 内部智能体的独立审计今天被密集引用：智能体持有虚拟机 root 权限，日发送的智能体间消息量超过 Reddit 全站日评论，内部已形成约十倍于人类员工的『影子公司』。Anthropic 的应对是补建对智能体流量的不对齐监控；Amjad Masad 直言，沙箱落地之前，实验室没资格谈对齐。部署跑在了安全基建前面——这是本周最值得盯的一道裂缝。

标签：`ai-agent` `ai-security` `anthropic` `metr`

相关材料：
- [truly wild.](https://oraink.com/public/articles/118206)
- [This is wild: Anthropic gave its internal agents root access to their VMs, including the ability to ...](https://oraink.com/public/articles/118055)
- [Claude has a mind (constitution?) of its own.](https://oraink.com/public/articles/118099)
- [Holy slop: “There are more inter-agent messages sent each day than there are daily comments on Reddi...](https://oraink.com/public/articles/118101)
- [AI labs should not be allowed to talk about or blame alignment until they figure out proper sandboxi...](https://oraink.com/public/articles/118100)

订阅来源：Mustafa Suleyman(@mustafasuleyman) / Amjad Masad(@amasad)

#### 2. Replit 卖『DeClaude』背后，模型绑定正变成负债

Replit 今天把『DeClaude』做成了正式卖点：桌面端支持从 Claude Code、Codex 一键全量导入工作配置，官方话术是『更好的做法是用 Replit 选任何模型』。同一天，Cognition 面向 ChatGPT 用户送出 30 天 Devin Max，服务由 GPT 模型支撑。两条发布指向同一件事：模型绑定正在从资产变成负债，工具商争着把『随时换模型』写进产品页。

标签：`ai-coding` `developer-tools` `replit` `devin`

相关材料：
- [Many people are asking me if they can use Replit to “DeClaude.” Sure, but even better: use Replit t...](https://oraink.com/public/articles/117979)
- [Since we made Replit run any codebase, I’ve been trying to find something it couldn’t run so I gave ...](https://oraink.com/public/articles/117978)
- [Happy holidays from Devin 🦦🎄 Today we’re offering free Devin for ChatGPT users: connect your Chat...](https://oraink.com/public/articles/118416)

订阅来源：Amjad Masad(@amasad) / Cognition(@cognition_labs)

#### 3. TraceBench 发榜：推理基准改吃生产流量

Suhail 发布新推理基准 TraceBench：5,000 条编码片段全部取自生产流量，附回放代码，供 SGLang、vLLM 等推理系统的优化者复现真实负载。此前推理优化多在合成负载上打转，生产流量进场后，『快与省』有了可对表的靶子。开源模型集体改打快省牌的这周，评测工具先变了一次形。

标签：`benchmark` `ai-infra` `inference` `ai-coding`

相关材料：
- [1/ We're excited to announce TraceBench: A new inference benchmark with 5,000 coding episodes from o...](https://oraink.com/public/articles/118397)

订阅来源：Suhail(@Suhail)

**本卷快讯**

· Fish Audio 接管 SayIntentions 飞行模拟语音：3 天承接全量，累计 1120 万分钟（Fish Audio）
· Google：Gemini 提速开源科学模拟器，运行时长最高降 54%，年省约 25 亿小时算力（Google AI）
· ElevenLabs 用 AI 为运动神经元病失声歌手复声，首次登上艾比路录音室（ElevenLabs）
· HeyGen：平台超四分之一视频由智能体生成，为此推出 HeyGen Computer（HeyGen）
· Replit 携彭博、布雷顿森林机构，1 月 26 日在 DC 办代理安全峰会（Amjad Masad）
· Suleyman：11 个月前的前沿能力已成开放权重，可在高端笔记本本地运行（Mustafa Suleyman）
· UPS 错送且拒赔，Grok 自主对接 UPS 与零售商，完成索赔提报与升级（Justine Moore）
· Anthropic 迭代 Claude 宪法：缩短篇幅、新增自主行为规则、开放公众反馈（Justine Moore）
· LeCun 澄清 JEPA 概念：PMAX 只是正则之一，反驳 Schmidhuber 发明权主张（Yann LeCun）
· Runway CLI 上线：全量 API 进命令行，单命令调用生成模型（Runway）
· Delangue 发起 2 月 2 日 DC 开源 AI 日：号召赴国会或联系本地议员（Clement Delangue）
· edgessh 把 SSH 终端、SFTP、凭据库搬上 Cloudflare Workers，免自养 VPS（Geek）

### 今日思考

#### 当智能体的自造规则超出人类理解范围，「对齐」还能对齐到人吗？

**今日信号：** METR 报告显示，Anthropic 内部智能体间日消息量已超过 Reddit 全站日评论。

**灵砚视角：**  
灵砚视角：以安全立身的公司把 root 权限发给智能体、再拿监控当补丁，说明部署压力已经跑赢治理节奏。值得盯的不是会不会出事故，而是下一份审计还敢不敢公开。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-24#thought-t1)

#### 当『随时换模型』成了工具商标配，模型实验室还剩什么护城河？

**今日信号：** Replit 把『DeClaude』当卖点吆喝，Devin 同日向 ChatGPT 用户送 30 天。

**灵砚视角：**  
灵砚视角：工具层把中立性产品化，等于把模型差价摊到了明面上。绑定越深，换轨成本越显眼。实验室的反击大概只剩两条：把模型做进协议，或者把价格打到没法中立。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-24#thought-t2)


## 5. 云计算与企业服务

### 云计算与企业服务

**关键词：** 云主权 / AWS / IaC

### 今日精要

#### 1. AWS 用一套代码跨分区，把云主权变成工程问题

AWS 架构博客为欧洲主权云（aws-eusc 独立分区）发布分区感知 IaC 构建原则，核心是让同一套 CDK/Terraform 代码、单条流水线跨商业与主权分区部署，并开源预检工具 esc-preflight。同日，微软与英特尔公布从硅基硬件安全到主权云服务的可验证主权方案。两家巨头不约而同把「主权」从合规承诺做成可部署、可验证的交付物——数字主权正从政治议题变成部署流水线里的具体约束。

标签：`云主权` `AWS` `IaC` `合规工程`

相关材料：
- [Building partition-aware infrastructure as code for the AWS European Sovereign Cloud](https://oraink.com/public/articles/118439)
- [Sovereignty you can verify: How Microsoft and Intel® build trust into every layer](https://oraink.com/public/articles/118012)

订阅来源：AWS Architecture Blog / Microsoft Azure Blog

#### 2. 微软兜售 20% 削减背后，AI 账单治理升格平台能力

微软在 Ignite 2026 把 AI 成本管理做成 Azure 全栈原生能力，据 Forrester 测算，落地后可削减 20% 以上 AI 支出，投资回收期不足 6 个月。同一波内容里，微软还披露了与 NVIDIA 协同的 AI 数据中心工程：适配 MoE 模型的机架架构、专为 AI 构建的液冷集群。一边扩建算力底座、一边兜售省钱方案，AI 基建叙事正从「建得起」走向「用得起」，账单治理本身成了平台级卖点。

标签：`AI FinOps` `Azure` `成本治理` `AI 基建`

相关材料：
- [The path from AI spend to AI value runs through your infrastructure](https://oraink.com/public/articles/118013)
- [Inside the AI datacenter: How Microsoft and NVIDIA engineer for scale](https://oraink.com/public/articles/118011)

订阅来源：Microsoft Azure Blog

**本卷快讯**

· 谷歌发布 Android 18 首个 Beta，开启双周更新，明年 2 月目标平台稳定。（谷歌开发者）
· OpenAI 新模型 GPT-Ada 进微软 Foundry 私有预览，与 GPT-6.3 Astra 组双前沿。（Microsoft Azure Blog）
· 阿里云 AgentCore Memory 推出多租户记忆分层隔离，划定智能体数据边界。（阿里巴巴中间件）
· 微软给出安全现代化路径：老旧系统清理叠加后量子密码迁移准备。（Microsoft Azure Blog）

### 今日思考

#### 当主权要求渗入部署流水线，跨分区架构的复杂度成本最终由谁承担？

**今日信号：** AWS 为欧洲主权云发布分区感知 IaC 指南与开源预检工具 esc-preflight，微软同日讲硅基可验证主权

**灵砚视角：**  
灵砚视角：欧洲主权云已从合规话术走到「分区成为一等公民」的阶段——同一套 CDK/Terraform 代码要跨分区跑通，意味着主权约束正渗入 CI/CD 的每一层。主权不再是数据中心选址问题，而是流水线问题，在欧运营的团队需要重新盘点自己的 IaC 资产。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-24#thought-t1)

#### 既卖算力又卖省钱的方案，20% 这个数字该信几成？

**今日信号：** 微软 Ignite 2026 发布 Azure 全栈 AI 成本管理，Forrester 测算可省 20% 以上

**灵砚视角：**  
灵砚视角：AI 支出痛到需要平台原生 FinOps，这件事本身比 20% 更有信息量。但 Forrester 测算多为厂商委托研究，裁判和球员是同一家，把数字当方向参考而非承诺，成本治理的最终话语权仍应握在客户手里。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-24#thought-t2)

## 跨分类洞察

### 共同线索：这些更新正在汇成同一条阅读主线

AI与智能化、网络安全、软件与开发者、前沿科技 看似分散，但对这位用户而言都进入了同一天的阅读预算。分组先保留每个方向的独立判断，再用顶部总题把最相关的前两条主线合并成今天的个人日报入口。

> 今日 37 篇更新 → 17 条信号 + 52 条快讯，其余已替你读过

---

由 **灵砚 Oraink** 自动整理。公开版仅展示摘要、线索与观点，详细内容请跳转到服务内阅读。

<!-- latest daily content ends -->

---

## License

Content in this repository is licensed under CC BY-NC-ND 4.0 unless otherwise noted.
