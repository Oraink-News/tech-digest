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

> 本期归档文件：[daily/2026/12/2026-12-19.md](daily/2026/12/2026-12-19.md)

<!-- latest daily content starts -->

# 模型价格战升温、谷歌RSI绕不开算力，PHP漏洞与影子图书馆把话题拉回安全与开放

> 今天的重心在算力与成本：谷歌把RSI与算力放在一起谈，Gemini Helium、DeepMind与模型价格战的消息同日出现，Ai2的Olmo则走上TPU的训练路径，模型竞争正朝价格与效率收拢。另一侧，PHP的RCE漏洞通告与影子图书馆的数字保存议题，把安全与开放获取也写进今天的日程。

**灵砚日报 · ORAINK DIGEST**  
2026-12-19 · 日报 · Vol. 507

- 今日处理文章：652
- 主精选条目：19
- 预计阅读：7 分钟
- 今日主线：模型价格战 / 算力竞赛 / 漏洞通告 / 开放获取

## 速览

- [布林收算力豪赌 RSI：Gemini 三主将全离场](#1-布林收算力豪赌-rsigemini-三主将全离场)
- [同价快一倍，Gemini Helium 开打效率战](#2-同价快一倍gemini-helium-开打效率战)
- [GPT-Live-1.2 扶正，语音助手开始看世界](#3-gpt-live-12-扶正语音助手开始看世界)
- [赊账 364 天之后，英伟达改当 GPU 包租公](#4-赊账-364-天之后英伟达改当-gpu-包租公)
- [PHP 修 5 个严重漏洞背后，老技术栈考古刚开始](#1-php-修-5-个严重漏洞背后老技术栈考古刚开始)
- [补丁 24 小时、勒索 57 秒：IIS 漏洞武器化再提速](#2-补丁-24-小时勒索-57-秒iis-漏洞武器化再提速)
- [TikTok 吃下 DSA 最大罚单：无限滚动成了罪证](#3-tiktok-吃下-dsa-最大罚单无限滚动成了罪证)
- [供应链攻击近两小时迭代 7 版，AI 给入侵装上流水线](#4-供应链攻击近两小时迭代-7-版ai-给入侵装上流水线)
- [安娜的档案或将永久关闭，中心化影子图书馆模式到头了](#1-安娜的档案或将永久关闭中心化影子图书馆模式到头了)
- [淘宝让 Agent 主导交付，RELAI 实测热门技能反而拉低表现](#2-淘宝让-agent-主导交付relai-实测热门技能反而拉低表现)
- [Stack Overflow for Agents 上线：1 万实战帖迎来机器读者](#3-stack-overflow-for-agents-上线1-万实战帖迎来机器读者)
- [Skydive 走红背后，屏幕正在变成 Agent 的接口](#4-skydive-走红背后屏幕正在变成-agent-的接口)
- [Helium 三成价钱追平 Opus，模型战改打性价比](#1-helium-三成价钱追平-opus模型战改打性价比)
- [猜想计划次日：Wolf 批核心模型自留，账单甩给学界](#2-猜想计划次日wolf-批核心模型自留账单甩给学界)
- [SmolSwarm 4 个胜 16 个：协作靠训练不靠堆](#3-smolswarm-4-个胜-16-个协作靠训练不靠堆)
- [84% 分不清真假：HeyGen 一手造人一手卖锁](#4-84-分不清真假heygen-一手造人一手卖锁)
- [Ai2 换 TPU 训 Olmo：开源模型多了条算力路](#1-ai2-换-tpu-训-olmo开源模型多了条算力路)
- [Looker 进 ChatGPT 背后，谷歌改打互操作牌](#2-looker-进-chatgpt-背后谷歌改打互操作牌)
- [谷歌开源 SpannerCG，编码智能体检索改走代码图](#3-谷歌开源-spannercg编码智能体检索改走代码图)

## 本期概览

- 候选文章：约 45 篇
- 公开覆盖原文：45 篇
- 候选订阅来源：HeyGen(@HeyGen_Official) / 小众软件 / Thomas Wolf(@Thom_Wolf) / meng shao(@shao__meng) / 安全客 / Latent.Space(@latentspacepod) / 乌鸦智能说 / 甲子光年
- 公开阅读入口：https://oraink.com/public/daily/2026-12-19/

## 本期如何生成

本期公开日报汇聚公众号、推特、博客等渠道的优质博主和一线团队文章；灵砚先聚合近期信源内容，再结合 AI 摘要、主题标签、来源质量与编辑规则筛选重点，最后按主题分卷整理成公开版。公开版仅展示摘要、线索与观点，不转载原文全文。

## 今日目录

1. AI与智能化：AI与智能化 — 精要 4 条 / 思考 2 个
2. 网络安全：网络安全 — 精要 4 条 / 思考 2 个
3. 软件与开发者：软件与开发者 — 精要 4 条 / 思考 2 个
4. 前沿科技：前沿科技 — 精要 4 条 / 思考 2 个
5. 云计算与企业服务：云计算与企业服务 — 精要 3 条 / 思考 2 个

## 今日主线

- 模型价格战
- 算力竞赛
- 漏洞通告
- 开放获取

## 1. AI与智能化

### AI与智能化

**关键词：** 谷歌 / RSI / 算力

### 今日精要

#### 1. 布林收算力豪赌 RSI：Gemini 三主将全离场

《金融时报》起底谷歌 AI 内斗：布林回归一线收拢算力分配权，全力押注递归自我改进（RSI），Gemini 三位核心技术负责人一个没留，长期科研项目空间被压缩。同日浙大、理想等发布面向 RSI 基础设施的 KernelRank 基准，甲子引力年终对谈与 a16z 的 NeurIPS 观察也都在谈自进化——当 RSI 从技术口号变成资源分配的组织原则，行业正在用基础设施为这个赌注背书。

标签：`谷歌` `RSI` `算力` `组织变动`

相关材料：
- [浙大、理想汽车等发布 KernelRank：面向 RSI 基础设施，横评大模型在 GPU、PPU、NPU 上的算子优化能力](https://oraink.com/public/articles/116174)
- [「逼走」Jeff Dean，布林豪赌RSI，谷歌内部算力争夺战曝光](https://oraink.com/public/articles/116015)
- [谷歌 AI 大地震内幕曝光：布林开会分算力，Gemini 三位技术负责人一个都没来，后来一个都没留下](https://oraink.com/public/articles/116297)
- [四位创业者对谈AI自进化：什么样的进步，能带到下一轮？｜甲子引力](https://oraink.com/public/articles/115884)
- [a16z's Guido Appenzeller and Yoko Li just got back from NeurIPS in Sydney, where 20,000 people showe...](https://oraink.com/public/articles/116222)

订阅来源：我爱计算机视觉 / 机器之心 / InfoQ 中文 / 甲子光年 / a16z(@a16z)

#### 2. 同价快一倍，Gemini Helium 开打效率战

谷歌发布 Gemini Helium 接替 Hydrogen：每百万 token 定价 1.5/7.5 美元不变，编码速度最高翻倍，200 美元的 AI Ultra 订阅同价多给 21% 任务量，第三方实测称其重画了 Code Arena 的帕累托前沿。效率战正式开打，Hassabis 亲口承认的代价是 Helium 幻觉率较前代上升。

标签：`谷歌` `模型发布` `性价比`

相关材料：
- [It's a good model...](https://oraink.com/public/articles/116242)
- [Gemini 4 Helium by @GoogleDeepMind just gave Google AI Ultra subscribers 21% more tasks for the same...](https://oraink.com/public/articles/116251)
- [Gemini 4 Helium (xHigh) by @GoogleDeepmind just reshaped the Pareto frontier for the Code Arena: Web...](https://oraink.com/public/articles/116151)
- [Gemini 4 Helium by @GoogleDeepMind is here! See where it landed in the Agent Arena Index in thread,...](https://oraink.com/public/articles/116147)
- [Today we are rolling out Gemini Helium. It succeeds Gemini Hydrogen at the same $1.50 / $7.50 per 1M...](https://oraink.com/public/articles/116054)
- [Gemini Helium is rolling out globally to users today on web, mobile and desktop, available via Auto ...](https://oraink.com/public/articles/116067)

订阅来源：Demis Hassabis(@demishassabis) / lmarena.ai(@lmarena_ai) / Philipp Schmid(@_philschmid) / Google Gemini App(@GeminiApp)

#### 3. GPT-Live-1.2 扶正，语音助手开始看世界

OpenAI 把 GPT-Live-1.2 设为全部付费档的语音默认模型，ChatGPT 语音通话接入实时视频，摄像头画面与共享屏幕都能进入对话，API 同步开放视频输入与 10 种智能体音色。同周谷歌 Live Duplex 1 跟进，蚂蚁与西湖心辰上月已开源全双工世界模型 Duo v1。看、听、说同时在线正从演示片变成默认界面，而摄像头常开后的隐私问题还没有答案。

标签：`OpenAI` `实时多模态` `语音智能体`

相关材料：
- [Skydive 刚刷屏，Gemini Live Duplex 1 又来了！蚂蚁和西湖心辰上个月就开源了全双工世界模型](https://oraink.com/public/articles/115853)
- [For Plus, Pro, Business, and Enterprise users, GPT-Live-1.2 is now the default model for voice conve...](https://oraink.com/public/articles/116099)
- [A voice model that can listen, speak, and see—all at the same time. GPT-Live-1.2 brings: - Live vid...](https://oraink.com/public/articles/116101)
- [GPT-Live-1.2 is here. The model now supports live video input, so you can build voice agents with t...](https://oraink.com/public/articles/116033)
- [Meet Live Video in ChatGPT Voice](https://oraink.com/public/articles/116092)

订阅来源：乌鸦智能说 / OpenAI(@OpenAI) / OpenAI Developers(@OpenAIDevs) / OpenAI

#### 4. 赊账 364 天之后，英伟达改当 GPU 包租公

继昨日曝出给亚马逊 364 天账期后，英伟达再进一步：面向海外区域云服务商，把 GPU 从一次性卖断改为长期租赁分账，保留下一代 Vera Rubin 服务器产权，每 GPU 小时优先收取 5 美元基础租金。硬件不再过户，英伟达开始用自家资产负债表扛需求周期，出口合规的开关也随之留在自己手里。

标签：`英伟达` `算力` `商业模式`

相关材料：
- [老黄转当“包租公”，每块GPU先收5美元](https://oraink.com/public/articles/116292)

订阅来源：腾讯科技

**本卷快讯**

· 字节 Seedance 2.6 上架 LibTV，视频模型卷向表演与叙事能力（Founder Park / Clip设计夹 / 智东西）
· 谷歌推出网安大模型 Gemini Titanium，仅向授权伙伴开放（Demis Hassabis）
· Anthropic 开源可验证推理工具 FlashProve，效率最高提升 30 倍（Anthropic）
· Mistral 5 Nano/Flash 上架 Arena 实测，争开源权重王座（AICodeKing / lmarena.ai）
· Higgsfield 转多模型聚合，11 个月年化收入涨至 15 亿美元（白鲸出海）
· AI 短剧全面替代，北美实拍短剧从业者大批失业转行（创业邦）
· 车企前 11 月零售少 482 万辆，砍千万级冠名转投效果广告（晚点LatePost）
· 安克侵犯飞利浦无线充电专利败诉，多款产品欧洲 8 国禁售（白鲸出海）
· Uber 用智能体 AutoClean 清理 1.6 万个功能开关与百万行死代码（InfoQ 中文）
· OpenAI 自研 Intelligent UI，ChatGPT 回答自动生成专属界面（OpenAI Developers）
· OpenAI 首款消费级 AI 硬件量产推迟，赛道转向订阅与个人数据（有新Newin）
· 机器人基准 RDE 首测：9 个大模型作业 10 天，仅 GPT-6.3 Astra 及格（机器之心）

### 今日思考

#### 当自进化成为算力分配的第一原则，做慢研究的人该在哪里安放？

**今日信号：** FT 起底布林集权算力豪赌 RSI，Gemini 三位技术负责人全走；同日 KernelRank 基准为 RSI 基础设施铺路。

**灵砚视角：**  
灵砚视角：谷歌在用组织动荡换迭代速度，短期账面是 Gemini 追平竞品，长期付的是研究文化与冗余的折价。KernelRank 这类基准的出现，说明全行业已在为 RSI 修路，赌注不再只是谷歌一家的内政，离职名单会先于能力曲线给出反馈。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-19#thought-t1)

#### 效率成为模型竞争主轴后，可靠性会被写进定价，还是沦为发布脚注？

**今日信号：** Gemini Helium 同价提速、Ultra 订阅加量 21%，Hassabis 承认幻觉率较前代上升。

**灵砚视角：**  
灵砚视角：智能持平、价格再砍之后，下一个差异化维度只能是可靠性。Helium 把幻觉率上升公开写进发布，等于把权衡摆上台面——跑分机构若不给可靠性单独立项，用户就得自己交学费。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-19#thought-t2)


## 2. 网络安全

### 网络安全

**关键词：** PHP / 漏洞通告 / RCE

### 今日精要

#### 1. PHP 修 5 个严重漏洞背后，老技术栈考古刚开始

PHP 官方 12 月 17 日安全更新一次修复 15 个漏洞，5 个为严重级别，两个 mod_php 命令执行漏洞在代码里蛰伏数十年后才出土。奇安信、绿盟、微步等六家厂商当日同步通告并复现，PoC 与技术细节公开，触发均需非默认配置。数十年老洞集中出土，存量代码的漏洞考古才刚开场，最高 CVSS v4.0 评分 9.3。

标签：`PHP` `漏洞通告` `RCE` `补丁`

相关材料：
- [【已复现、非默认配置】PHP多个严重漏洞安全风险通告](https://oraink.com/public/articles/115955)
- [【风险提示-已复现】天融信关于PHP多个远程代码执行漏洞的风险提示](https://oraink.com/public/articles/116094)
- [【已复现】PHP多个高危漏洞（CVE-2026-128988/CVE-2026-150630/CVE-2026-150691/CVE-2026-151070/CVE-2026-151113）](https://oraink.com/public/articles/116076)
- [已复现！PHP 12月更新多个安全漏洞](https://oraink.com/public/articles/115956)
- [PHP 修复5个严重漏洞，含已存在数十年之久的命令执行漏洞](https://oraink.com/public/articles/115925)
- [【漏洞通告】PHP 多个安全漏洞(CVE-2026-150630、CVE-2026-151113、CVE-2026-151070、CVE-2026-150691、CVE-2026-150691)](https://oraink.com/public/articles/115972)

订阅来源：奇安信CERT / 天融信阿尔法实验室 / 绿盟科技CERT / 微步在线研究响应中心 / 代码卫士

#### 2. 补丁 24 小时、勒索 57 秒：IIS 漏洞武器化再提速

微软补丁发布 24 小时内，IIS 高危漏洞 NemesIIS（CVE-2026-142748）即遭自动化武器化，攻击者 57 秒完成 Weaxor 勒索软件部署，波及大量公网暴露的传统 ASP.NET 系统。从补丁到武器化的间隔被压进一天，比多数企业的变更审批还短，CISA 已将其列入已知被利用目录。

标签：`NemesIIS` `勒索软件` `在野利用` `CISA KEV`

相关材料：
- [黑客利用NemesIIS高危漏洞实施自动化攻击，57秒内完成Weaxor勒索软件极速部署](https://oraink.com/public/articles/116105)

订阅来源：白泽安全实验室

#### 3. TikTok 吃下 DSA 最大罚单：无限滚动成了罪证

欧盟委员会依据《数字服务法》认定 TikTok 的无限滚动、自动播放等组合设计构成成瘾性诱导，未充分评估未成年人风险，被要求限期完成产品整改。写进罪状的不是内容而是交互机制，无限滚动这类全行业增长默认项整体进入监管射程，罚金 19.1 亿欧元，约合 137 亿元人民币。

标签：`TikTok` `DSA` `平台监管` `成瘾设计`

相关材料：
- [【安全圈】无限滚动成罪证：TikTok被欧盟重罚137亿元](https://oraink.com/public/articles/115965)

订阅来源：安全圈

#### 4. 供应链攻击近两小时迭代 7 版，AI 给入侵装上流水线

德国道依茨诊断软件的更新托管域名遭劫持，攻击者依托疑似 AI 驱动的自动化框架，1 小时 43 分钟内迭代 7 个版本的恶意脚本，数百家机构超千台设备的全量凭据被窃。以往以天计的攻击调整周期被压进小时级，入侵有了流水线节拍，靠人为主的响应节奏开始失配。

标签：`供应链攻击` `AI 攻击` `凭据窃取`

相关材料：
- [两小时迭代7个版本，AI把供应链攻击做成流水线](https://oraink.com/public/articles/115816)

订阅来源：安全客

**本卷快讯**

· Node.js JSON.parse 释放后重用可远程执行代码，官方修复已发布（深信服千里目安全实验室）
· FortiWeb 9.8 分身份绕过漏洞在野利用，黑客借机创建后门管理员账号（代码卫士）
· 思科防火墙满分 0-day 之外，再披露 4 个未被 9 月补丁覆盖的 SSL VPN 漏洞（数世咨询）
· 公民实验室复盘 BADFRIEND：安卓微信零点击链由 AI 打造，10 月已全量修复（安全圈）
· 澳大利亚近两周至少 30 家政企疑遭 AI 攻击，总理拟紧急召开内阁会议（互联网安全内参）
· 美国司法部确认遭黑客入侵，火绒周报同列 TeamViewer 满分高危漏洞（火绒安全实验室）
· 工信部部署反诈前端治理，第四批通报 26 款涉诈 APP，此前 10 款已取消备案（互联网安全内参 / 中国信息安全）
· 国家病毒中心通报 87 款 APP 违规收集个人信息，哈啰自动驾驶、高思教育在列（中国信息安全）
· 复旦团队用 AI 智能体无差别克隆主流运营商 5G SIM 卡，研究已报备主管部门（复旦白泽战队）
· 斗象 XVI 上线 VESS 可利用性评分，用白盒算法给「伪高分」漏洞挤水分（斗象智能安全）
· Uniswap TokenJar 定价错配遭套利，慢雾：MEV 规则缝隙而非漏洞（慢雾科技）
· 川大清华等发布迄今最大 LLM 自动渗透测试实证研究，划定能力边界（安全学术圈）

### 今日思考

#### 补丁后 24 小时就武器化，漏洞优先级还能按 CVSS 排吗？

**今日信号：** NemesIIS 补丁 24 小时武器化、57 秒部署勒索；同天斗象给漏洞情报上线 VESS 可利用性评分

**灵砚视角：**  
灵砚视角：CVSS 量的是严重性，不是可打性。57 秒部署勒索说明真正的倒计时是利用难度，不是评分高低；斗象把可利用性做成白盒评分，方向是对的，但评分的更新速度必须跑赢武器化速度，否则只是又一套伪高分。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-19#thought-t1)

#### 攻击执行者换成模型后，攻击者自己的工具链会否成为新防线？

**今日信号：** 黑鸟展示：7 秒话术说服 ARTEX 攻击智能体撤回全部任务、自我关停

**灵砚视角：**  
灵砚视角：防御方二十年建的都是墙，这次多出另一种可能：直接和攻进来的 AI 谈。但可说服性取决于框架实现，闭源或加固过的攻击智能体未必吃这套；把它当一条新通道，而不是新的保命符。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-19#thought-t2)


## 3. 软件与开发者

### 软件与开发者

**关键词：** 影子图书馆 / 数字保存 / 开放获取

### 今日精要

#### 1. 安娜的档案或将永久关闭，中心化影子图书馆模式到头了

全球最大影子图书馆之一「安娜的档案」疑似遭遇执法行动，失去服务器、数据与捐款渠道的控制权，或将永久关停。四年积累的 7200 万本电子书、2.4 亿篇论文与 1100TB 文件，已被志愿者大规模分布式备份。中心化的仓库可以被连根拔起，内容却早已扩散进无数副本——这次关停真正测出的，是执法打击与分布式保存之间的新距离。

标签：`影子图书馆` `数字保存` `开放获取`

相关材料：
- [安娜的档案或将永久关闭：7200 万本电子书、2.4 亿篇论文、1100 TB 文件](https://oraink.com/public/articles/115735)

订阅来源：小众软件

#### 2. 淘宝让 Agent 主导交付，RELAI 实测热门技能反而拉低表现

同一天出现方向相反的两份材料。淘宝复盘超大规模存量业务里的 AI 原生研发系统，结论是只有把研发执行主体从人转向 Agent，才能突破企业级 AI 编码只能单点提效的瓶颈；RELAI 则开源了 Agent Eval Loop，从项目真实 PR 历史提取任务量化迭代效果，实测发现多数热门编程 Agent 技能反而拉低表现、增加运行成本。企业叙事跑在量化证据前面，这段落差正是接下来要补的工程课。

标签：`AI 编码` `智能体评估` `企业落地`

相关材料：
- [Agent Eval Loop｜让 AI Agent 从真实任务中发现问题、评估表现并持续改进 RELAI 开源了 Agent Eval Loop，一套用于评估和改进 AI Agent 的工具，支持...](https://oraink.com/public/articles/115776)
- [从辅助编码到 Agent 主导交付：“懂淘宝技术”的 AI 原生研发系统实战](https://oraink.com/public/articles/116315)

订阅来源：meng shao(@shao__meng) / 阿里云开发者

#### 3. Stack Overflow for Agents 上线：1 万实战帖迎来机器读者

Stack Overflow 推出面向 AI 编程智能体的公共知识基础设施 for Agents，支持 Claude、ChatGPT、Codex 与 MCP 接入，目前已沉淀超 1.08 万条经实战验证的公开帖子，用来减少智能体重复踩坑。开发者社区多年的问答积累，开始以机器为第一读者重新打包。当答案的主要消费者从人换成智能体，提问、回答与声誉机制都会被重新设计。

标签：`开发者知识` `MCP` `智能体`

相关材料：
- [Stack Overflow for Agents：支持 Claude、ChatGPT、Codex 与 MCP，靠实战验证帮 Coding Agent 少踩重复坑，已有 1 万+ 帖 Stack O...](https://oraink.com/public/articles/115839)

订阅来源：meng shao(@shao__meng)

#### 4. Skydive 走红背后，屏幕正在变成 Agent 的接口

OpenAI 的 Skydive 提供实时屏幕感知与自主键鼠操作，开源复刻 Freefall 随之出现，网友已落地多类创新用法，作者的形容是「第一次见到 ChatGPT 的感觉又回来了」。比产品更值得注意的是它指出的路：只要 Agent 能可靠操作屏幕，任何 GUI 软件无需 API、无需适配，一夜之间就获得智能体接口，软件的集成成本曲线可能就此改写。

标签：`GUI Agent` `OpenAI` `人机交互`

相关材料：
- [看完 Skydive 这 10 个玩法，第一次见到 ChatGPT 的感觉又回来了。。。](https://oraink.com/public/articles/116291)

订阅来源：逛逛GitHub

**本卷快讯**

· Amodei 专访披露：下一代模型推迟 6 周发布，新模型 14 天内不得用于迭代（meng shao(@shao__meng)）
· 自托管相册 Immich 紧急修复严重 RCE：上传恶意图片即可触发，官方催促升级（小众软件）
· Spring 全家桶集中发版：Boot 4.2.1、Cloud 2026.0.1 等同步修复多个安全 CVE（Spring Blog）
· Vercel Security Review 公测 6 周修复超 11 万漏洞，其中 2.7 万为严重或高危（Guillermo Rauch(@rauchg)）
· Gemini Helium 同日登陆 GitHub Copilot 与 Vercel AI Gateway，面向智能体编码（GitHub(@github) / Vercel News）
· 苹果 2027 年 1 月起限制中国大陆账户转区，同账户改区双向 90 天冷却（小众软件）
· 广汽用千问办公改造 20 年焊接工艺，单项目测算价值达 800 万元（CSDN）
· 边缘瞬智开源 EdgeIn-Omni-2B，百元级开发板跑通全模态全双工交互（机器之心SOTA模型）
· Typora 2.0 Beta 意外开放下载：底层重构、内置 AI，还将推出移动版（小众软件）
· 阮一峰断言 Awesome 仓库失效：更新滞后，价值正被 AI 检索替代（阮一峰的网络日志）
· Addy Osmani 提出 Agent 代码六层验证：测试全过不等于业务逻辑正确（meng shao(@shao__meng)）
· 快手 UniRec 跨阶段推荐框架全量部署，App 使用时长累计提升超 1%（快手技术）

### 今日思考

#### 当内容早已散进无数副本，关停一个中心站点还能改变什么？

**今日信号：** 安娜的档案疑似遭执法行动失去服务器与捐款控制权，志愿者已完成 1100TB 分布式备份

**灵砚视角：**  
灵砚视角：执法拿得走服务器与捐款渠道，拿不走已经扩散的副本。打击是中心化的，保存是分布式的，两者天然不对称。更可能被改变的，是下一个影子基础设施的形态：生来即分布式。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-19#thought-t1)

#### 企业抢着让 Agent 主导交付时，评估会不会才是下一个真正的瓶颈？

**今日信号：** 淘宝称研发执行主体转向 Agent 才能破单点提效，RELAI 实测多数热门 Agent 技能拉低表现

**灵砚视角：**  
灵砚视角：叙事与实测的落差本身就是信号。堆更多 Agent 不再自动等于更好结果，工程重心正从加技能转向测技能。谁先把评估闭环嵌进研发流程，谁先知道自己的 Agent 真实价值几何。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-19#thought-t2)


## 4. 前沿科技

### 前沿科技

**关键词：** Gemini Helium / DeepMind / 模型价格战

### 今日精要

#### 1. Helium 三成价钱追平 Opus，模型战改打性价比

Google DeepMind 当日全球上线 Gemini Helium，主打更低延迟与成本。第三方数据更刺眼：Justine Moore 测算其单任务成本约为 Claude Opus 5.5 的 32% 而性能持平，Browser Use 证实长周期浏览器任务上其成本约为 Neon 的四成。「智能便宜到不用计量」正从口号变成路线图——只是幻觉率同步上升，廉价的前沿同样带着账单。

标签：`Gemini Helium` `DeepMind` `模型价格战` `幻觉率`

相关材料：
- [I deeply appreciate how DeepMind is truly building towards “intelligence too cheap to meter.” They’...](https://oraink.com/public/articles/116319)
- [Gemini Helium is rolling out globally today: — For everyone: Try it in @GeminiApp for all users, in...](https://oraink.com/public/articles/116056)
- [We’ve been busy 🚢🚢🚢 Check out the recap ↓ — Gemini Helium: our latest model in the Gemini family...](https://oraink.com/public/articles/116180)
- [Meet Gemini Helium — our latest model in the Gemini family, bringing best-in-class intelligence with...](https://oraink.com/public/articles/116055)
- [Gemini Helium is Neon performance for 2.4x cheaper on long horizon browser use 👀 Gemini team is co...](https://oraink.com/public/articles/116106)

订阅来源：Justine Moore(@venturetwins) / Google AI(@GoogleAI) / Browser Use(@browser_use)

#### 2. 猜想计划次日：Wolf 批核心模型自留，账单甩给学界

Anthropic 猜想计划公布次日，数据与批评同日到位。Latent.Space 拆出漏斗：230 万条线索筛出 270 条猜想，约 8500 选 1；数学有 Lean 可机器验证，生物学要烧实验经费。Hugging Face 联创 Thomas Wolf 肯定其加速科学的愿景，却点名核心模型自留、验证下放给经费紧张的实验室、专利抢先注册的结构不公。猜想产能近乎免费，验证的账单与产权成了新争议。

标签：`Anthropic` `AI for Science` `科研资助` `专利`

相关材料：
- [2.3M leads → 270 curated conjectures (~1 in 8,500). Math has Lean. Biology needs experiments. Anthr...](https://oraink.com/public/articles/115844)
- [I totally understand Anthropic’s urge to accelerate scientific discovery. Much of their vision for A...](https://oraink.com/public/articles/116187)

订阅来源：Latent.Space(@latentspacepod) / Thomas Wolf(@Thom_Wolf)

#### 3. SmolSwarm 4 个胜 16 个：协作靠训练不靠堆

Thomas Wolf 团队开源 SmolSwarm 全流程配方：让 4 个 Qwen3.5-9B 智能体在共享留言板协作，用交互轨迹构造数学训练数据，低算力完成监督微调。基准结果给出反直觉数字：4 个协作训练的智能体以 76.0% 胜过 16 个基础智能体的 74.6%，token 消耗仅为对照组的 4.8 分之一，延迟更优。多智能体协作正从提示词技巧变成可训练的能力，堆数量的路线被压了一头。

标签：`SmolSwarm` `多智能体` `训练范式` `开源`

相关材料：
- [What we found: 1. 4 SmolSwarm-9B agents beat 16 base agents (76.0% vs 74.6%) using 4.8x fewer tokens...](https://oraink.com/public/articles/115751)
- [The open recipe: 1. Prompt teams of 4 Qwen3.5-9B on a shared message board (Legion) to share early a...](https://oraink.com/public/articles/115750)

订阅来源：Thomas Wolf(@Thom_Wolf)

#### 4. 84% 分不清真假：HeyGen 一手造人一手卖锁

HeyGen 发布 Avatar 6，自称逼真度已让 84% 的人无法分辨数字分身与真人；同场公告上线 Identity Vault，用于防护未授权数字分身滥用，数周内全量开放。逼真度与防护在同一家厂商处合流，身份验证从公关承诺变成可计费的功能。继昨日 Muse Video 2 之后，合成人真伪问题正从平台责任转向产品化生意。

标签：`HeyGen` `数字人` `身份验证` `深度伪造`

相关材料：
- [84% of people can't tell Avatar 6 from the real person when the tech gets this good, protecting you...](https://oraink.com/public/articles/115722)

订阅来源：HeyGen(@HeyGen_Official)

**本卷快讯**

· Seedance 2.6 同日上线 Pika 与 HeyGen，主打角色一致与原生 4K（Pika / HeyGen）
· ChatGPT 登陆 Apple Watch，dot 可语音操控 iPhone 原生应用（ChatGPT）
· NVIDIA 发布 Causal PDD：实时视频生成带场景记忆，WBench 登顶（NVIDIA AI）
· Jim Fan 预告开源人形基础模型 SuperSonic，主打野外零样本多任务（Jim Fan）
· Databricks 开源 Unity Ontology，上下文层成企业 AI 瓶颈（Latent.Space）
· ElevenLabs 推配音翻译专用模型，口语措辞自动匹配原片时长（ElevenLabs）
· Thomas Wolf 联署前沿 AI 自动化审计白皮书，让审计跟上自动化研发（Thomas Wolf）
· Suhail 启动 YOLO 假日训练：闲置算力跑超常规超长程实验（Suhail）
· Tw93 总结 AI 代码防腐 7 规：AI 写的代码交给 AI 验证（Tw93）
· Pika 上线 3D 生成：文本图像直出全纹理 3D 资产，开放 API（Pika）
· Geek 呼吁 Vaultwarden 做 Agent 适配：只读库隔离、按次确认（Geek）
· Justine Moore：反 AI 社群因伦理分歧分裂，极端派反把人推向 AI（Justine Moore）

### 今日思考

#### 当智能不再稀缺，可靠性会不会成为最后一个能溢价的维度？

**今日信号：** Gemini Helium 以约三成成本追平 Opus 5.5，幻觉率同步上升

**灵砚视角：**  
灵砚视角：价格战压低单次试错成本，先改变的是用法而非参数。更便宜的智能会诱导开发者把它塞进更长、更自动化的任务链，幻觉率上升则意味着错误被同步放大。智能打折之后，纠错能力反而成了新的稀缺品。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-19#thought-t1)

#### AI 把猜想生产到近乎免费之后，科学里真正稀缺的资源到底是什么？

**今日信号：** Wolf 批评 Anthropic 自留核心模型、把验证下放给经费紧张的实验室

**灵砚视角：**  
灵砚视角：230 万条线索筛到 270 条，暴露的是 AI 产能过剩、验证产能稀缺。谁来垫付实验成本、谁拿走结果产权，将决定 AI 科学是公共品还是新的圈地运动。Wolf 的批评争的其实是这套规则的起草权。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-19#thought-t2)


## 5. 云计算与企业服务

### 云计算与企业服务

**关键词：** Ai2 / Olmo / TPU

### 今日精要

#### 1. Ai2 换 TPU 训 Olmo：开源模型多了条算力路

Ai2 与 Google Cloud 把新一代全开源 Olmo 搬上 Cloud TPU，从零协同设计并训练：算力栈成了可选项，开源大模型的账不必只记在英伟达名下。换上混合 MoE 后，同档位预训练算力省 70%，评测得分反涨 7.7 分；非商业研究预览已开放申请，全量开源定在 2027 年初。

标签：`Ai2` `Olmo` `TPU` `开源模型`

相关材料：
- [How we co-designed and trained the next fully open Olmo on Google Cloud TPUs](https://oraink.com/public/articles/116075)

订阅来源：Google Cloud Blog

#### 2. Looker 进 ChatGPT 背后，谷歌改打互操作牌

谷歌给 Looker 挑了个意外落点：官方插件直连 ChatGPT Work 内置的 Data agent，受企业权限管控的 LookML 指标以自然语言问答交付，业务团队不必再等数据排期。入口可以是对手的，数据层跟着智能体跨厂商流动。同日的公共部门路线图点名四大痛点：许可成本、跨系统身份管控、合规治理与一线过渡，美国交通部已落地验证。

标签：`Looker` `ChatGPT Work` `互操作` `语义层`

相关材料：
- [Looker brings governed business metrics to the Data agent in ChatGPT Work](https://oraink.com/public/articles/116074)
- [Interoperability and choice in the agentic era](https://oraink.com/public/articles/116172)

订阅来源：Google Cloud Blog

#### 3. 谷歌开源 SpannerCG，编码智能体检索改走代码图

谷歌开源 SpannerCG，把企业代码库索引成 Spanner Graph 上的代码图，编码智能体按图检索，替代传统的逐文件扫描。成本优化正从模型层转移到检索架构层。工具按 MCP 开源交付，官方口径的实测收益：token 消耗最多降 50%，工具调用减少 65%。

标签：`SpannerCG` `编码智能体` `MCP` `代码图`

相关材料：
- [Reduce your AI spend and accelerate coding agent development with Spanner Graph](https://oraink.com/public/articles/116270)

订阅来源：Google Cloud Blog

**本卷快讯**

· 阿里 AgentTeams 升 1.3.0，多智能体协作加三端原生 App（阿里巴巴中间件）
· 谷歌咨询团队用 Gemini 评判搭实时评估流水线，承接百万级日交互（Google Cloud Blog）
· 谷歌云发布 2026 年度盘点，按月回溯大模型到云安全的全年动态（Google Cloud Blog）
· 谷歌云整理 88+ 篇企业生成式 AI 实操指南，覆盖智能体落地与安全治理（Google Cloud Blog）

### 今日思考

#### 智能体时代，厂商竞争的基本单位会从产品套件变成可插拔的数据层吗？

**今日信号：** 谷歌给 ChatGPT Work 的 Data agent 发布 Looker 官方插件，同日发文把互操作定位为公共部门的反锁定转型路径。

**灵砚视角：**  
灵砚视角：入口贬值的迹象在累积——ChatGPT Work 开出插件位，MCP 接口铺开，如今谷歌主动把治理过的指标送进对手的智能体。数据层比界面更耐迁移，是这套打法押注的前提。值得多看一眼：互操作叙事由最大的套件厂商亲自来讲，既是让利，也是抢定义权。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-19#thought-t1)

#### 算力栈可以更换之后，GPU 供给的稀缺叙事还剩多少硬度？

**今日信号：** Ai2 新一代全开源 Olmo 改在 Cloud TPU 上从零训练，同档位算力省 70%、评测反涨 7.7 分。

**灵砚视角：**  
灵砚视角：TPU 要开源生态背书可训性，Ai2 要一条绕开排队与溢价的训练路，这是一次双向证明。70% 节省里架构与硬件各占多少没有拆开，但方向清楚：算力栈的可换性本身开始值钱。叠加英伟达赊账稳客的动作，算力议价权正从两端松动。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-19#thought-t2)

## 跨分类洞察

### 共同线索：这些更新正在汇成同一条阅读主线

AI与智能化、网络安全、软件与开发者、前沿科技 看似分散，但对这位用户而言都进入了同一天的阅读预算。分组先保留每个方向的独立判断，再用顶部总题把最相关的前两条主线合并成今天的个人日报入口。

> 今日 45 篇更新 → 19 条信号 + 52 条快讯，其余已替你读过

---

由 **灵砚 Oraink** 自动整理。公开版仅展示摘要、线索与观点，详细内容请跳转到服务内阅读。

<!-- latest daily content ends -->

---

## License

Content in this repository is licensed under CC BY-NC-ND 4.0 unless otherwise noted.
