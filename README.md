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

> 本期归档文件：[daily/2026/12/2026-12-23.md](daily/2026/12/2026-12-23.md)

<!-- latest daily content starts -->

# 智能体从产品发布走向安全与持续学习，Kimi 的开源模型进入评测与定价时刻

> 今天的版面由两条线撑开。一条是 ai-agent：前沿科技报产品发布与智能体环境，网络安全一侧是供应链与智能体安全，开发者则讨论大模型的持续学习，同一个词落在三块版面。另一条是 Kimi：开源模型既进了评测，也进了定价，能力与价格被放到同一张桌上。智能体的边界在长，模型的标尺在落，今天读的就是这两件事的同时发生。

**灵砚日报 · ORAINK DIGEST**  
2026-12-23 · 日报 · Vol. 517

- 今日处理文章：613
- 主精选条目：18
- 预计阅读：7 分钟
- 今日主线：智能体 / 供应链 / 持续学习 / 开源模型 / 模型定价

## 速览

- [K3.2 Flash 双榜登顶：开源改打快省牌](#1-k32-flash-双榜登顶开源改打快省牌)
- [12%到0.3%：Anthropic 给自改进踩刹车](#2-12到03anthropic-给自改进踩刹车)
- [研究锁的另一面：Altman 给密码学开白名单](#3-研究锁的另一面altman-给密码学开白名单)
- [「对《MATCH法案》感到担忧」：ASML 警示管制反噬](#4-对match法案感到担忧asml-警示管制反噬)
- [48小时20万次下载背后，投毒者的新猎物是智能体](#1-48小时20万次下载背后投毒者的新猎物是智能体)
- [Samba 9.8 匿名读内存，信息泄露正变成域控失守](#2-samba-98-匿名读内存信息泄露正变成域控失守)
- [思科防火墙 RCE 遭在野利用：边缘设备仍是首选入口](#3-思科防火墙-rce-遭在野利用边缘设备仍是首选入口)
- [纳德拉警告「永久性税负」，网络保险索赔先涨10倍](#4-纳德拉警告永久性税负网络保险索赔先涨10倍)
- [Qubot、微信、BAIR 殊途同归：部署流量反哺模型](#1-qubot微信bair-殊途同归部署流量反哺模型)
- [「不再需要手写代码的人」：RetroStyle 裁光程序员](#2-不再需要手写代码的人retrostyle-裁光程序员)
- [Allstate 宕机数周背后：AI 攻击把防御逼成关停](#3-allstate-宕机数周背后ai-攻击把防御逼成关停)
- [Claude 5.6 进 Copilot，隐私默认被改写](#4-claude-56-进-copilot隐私默认被改写)
- [Devin 上线 iOS：智能体自带电脑，手机只剩遥控](#1-devin-上线-ios智能体自带电脑手机只剩遥控)
- [Opus 5.6 登顶次日被反超，通用智能带不动智能体](#2-opus-56-登顶次日被反超通用智能带不动智能体)
- [K3.2 Flash 追平前代旗舰，前沿能力加速平价化](#1-k32-flash-追平前代旗舰前沿能力加速平价化)
- [卖安全的 Anthropic，自家 App 先被劝卸载](#2-卖安全的-anthropic自家-app-先被劝卸载)
- [「只剩下 2 种团队」：李开复把淘汰倒计时拨到 2027](#3-只剩下-2-种团队李开复把淘汰倒计时拨到-2027)
- [自变量放出椰仔：世界模型开始给自己挑身体](#4-自变量放出椰仔世界模型开始给自己挑身体)

## 本期概览

- 候选文章：约 49 篇
- 公开覆盖原文：49 篇
- 候选订阅来源：GitHub(@github) / Cognition(@cognition_labs) / 笔记侠 / lmarena.ai(@lmarena_ai) / Anthropic News / Geek(@geekbb) / SuperTechFans / Anthropic(@AnthropicAI)
- 公开阅读入口：https://oraink.com/public/daily/2026-12-23/

## 本期如何生成

本期公开日报汇聚公众号、推特、博客等渠道的优质博主和一线团队文章；灵砚先聚合近期信源内容，再结合 AI 摘要、主题标签、来源质量与编辑规则筛选重点，最后按主题分卷整理成公开版。公开版仅展示摘要、线索与观点，不转载原文全文。

## 今日目录

1. AI与智能化：AI与智能化 — 精要 4 条 / 思考 2 个
2. 网络安全：网络安全 — 精要 4 条 / 思考 2 个
3. 软件与开发者：软件与开发者 — 精要 4 条 / 思考 2 个
4. 前沿科技：前沿科技 — 精要 2 条 / 思考 2 个
5. 消费电子：消费电子 — 精要 4 条 / 思考 2 个

## 今日主线

- 智能体
- 供应链
- 持续学习
- 开源模型
- 模型定价

## 1. AI与智能化

### AI与智能化

**关键词：** 开源模型 / Kimi / 模型评测

### 今日精要

#### 1. K3.2 Flash 双榜登顶：开源改打快省牌

月之暗面发布首个 Flash 定位模型 K3.2 Flash：百万上下文、原生多模态、适配国产芯片，发布当日全渠道上线。lmarena 的实测预告显示，K3.2 Flash（Max）将以 1245 分登顶 Agent Arena 开源权重榜，并在 Code Arena 同取开源第一，单任务中位成本仅 0.33 美元；同周 Mistral 5 Flash 也已跻身开源前三。开源阵营的竞争重心，正从追赶旗舰转向快省档。而 Kimi 的高能力研究版仅以定向安全评估合作开放——登顶者的最强版本，同样留在门内。

标签：`开源模型` `Kimi` `模型评测` `成本`

相关材料：
- [Mistral 5 Flash (Max) from @MistralAI is the #3 among open-weight model in the Agent Arena Index, wi...](https://oraink.com/public/articles/117390)
- [Kimi K3.2 Flash：我们第一个 Flash 模型](https://oraink.com/public/articles/117706)
- [Kimi K3.2 Flash (Max) by @Kimi_Moonshot will be the new #1 open-weight model in the Code Arena: WebD...](https://oraink.com/public/articles/117548)
- [Mistral 携手 NVIDIA 发布 Mistral 5：95B 模型单卡运行，422B 模型接近更大规模旗舰](https://oraink.com/public/articles/117776)
- [Kimi K3.2 Flash (Max) by @Kimi_Moonshot will be the new #1 open-weight model in the Agent Arena Inde...](https://oraink.com/public/articles/117489)
- [Mistral 5 Flash and Nano are open-weight, so any researcher can download them from Hugging Face, run...](https://oraink.com/public/articles/117787)

订阅来源：lmarena.ai(@lmarena_ai) / 月之暗面 Kimi / 魔搭ModelScope社区 / Mistral AI(@MistralAI)

#### 2. 12%到0.3%：Anthropic 给自改进踩刹车

Anthropic 公布对递归自改进的首次『限速』试点：14 天内，新前沿模型不得用于迭代构建更强模型，能力研发类使用占比从 12% 压至 0.3%，试点经验将公开供行业实验室与立法者参考。『不让 AI 比人类理解它的速度更快变强』这句愿景，第一次落成可测量的工程约束。安全治理从原则宣言走进可复制的企业实践，下一道考题是这套刻度能否被别家复用、被监管采信。

标签：`Anthropic` `AI安全` `治理` `递归自改进`

相关材料：
- [Piloting a speed limit on AI self-improvement](https://oraink.com/public/articles/117391)
- [Our aim is to keep AI from improving itself faster than humans can understand and control it. That ...](https://oraink.com/public/articles/117428)
- [We recently piloted a speed limit on AI self-improvement. For 14 days, a new internal frontier model...](https://oraink.com/public/articles/117427)

订阅来源：Anthropic News / Anthropic(@AnthropicAI)

#### 3. 研究锁的另一面：Altman 给密码学开白名单

Anthropic 的研究锁风波未平，OpenAI 交出另一种答案：Altman 坦言『现有管控有时会妨碍密码学研究』，启动 Daybreak for Cryptography 可信访问试点，给通过审核的安全研究者开侧门；同日 OpenAI 要求内部所有涉及推理的研究必须配套经审批的安全案例，并公开脱敏的前沿强化学习训练安全案例。门内上锁、门外发证，分层准入开始取代一刀切。只是『谁能做敏感研究』的裁判权，仍握在厂商自己手里。

标签：`OpenAI` `研究访问` `AI治理` `安全研究`

相关材料：
- [2026-12-22 Hacker News Top Stories](https://oraink.com/public/articles/117423)
- [AI can help make the internet much more secure than it is today, and we want to work with the crypto...](https://oraink.com/public/articles/117440)
- [Every research job involving inference at OpenAI must now be covered by an approved safety case, an ...](https://oraink.com/public/articles/117860)

订阅来源：SuperTechFans / Sam Altman(@sama) / OpenAI(@OpenAI)

#### 4. 「对《MATCH法案》感到担忧」：ASML 警示管制反噬

《MATCH 法案》已过美国参众两院、只待特朗普签署，ASML 随即公开表态：担忧法案冲击在华业务与知识产权安全，警示管制反而会加速中国本土光刻机研发、扰乱全球半导体供应链，同时披露了中国大陆市场采购数据与后续产能规划。被管制方亲口确认管制的反噬效应，是这轮芯片战里少见的注脚——法案落笔之后，是掐住脖子还是催熟对手，答案开始进入倒计时。

标签：`ASML` `半导体` `出口管制` `MATCH法案`

相关材料：
- [刚刚，ASML表态：对《MATCH法案》感到担忧](https://oraink.com/public/articles/117919)

订阅来源：腾讯科技

**本卷快讯**

· 星舰第十六飞接住助推器、部署 24 颗 V3 星链，距双回收一步（腾讯科技 / AI Will）
· DeepMind 披露 Gemini 实现周级迭代：客户反馈下周落地新模型（a16z）
· Cloudflare 推出 Autonomous WAF，识别跨请求模式的代理式攻击（The Cloudflare Blog）
· GPT-6.2 Cyber 跑出 GDPx 64.8%，还能从补丁反推漏洞利用（Greg Brockman / OpenAI）
· LangChain 发布首份智能体安全报告，Grok 被测出高频失范（LangChain / Harrison Chase）
· Claude 美区灰测网站登录保存，可代登录并逐次审批（Claude）
· 京东官宣注资经营承压的追觅科技，助其恢复经营连续性（智东西）
· MiniMax M4 完成芯片设计全流程验证，联手四家国产 EDA（MiniMax 稀宇科技）
· 小红书上线潮汐计算 Agent，用凌晨闲置算力提前算推荐（小红书技术REDtech）
· Replit Desktop 一键导入 Claude Code 配置与历史聊天（Replit）
· AI 伪造访谈灰产：20 元一小时，假人生经验写进论文（创业邦）
· Databricks 融后估值 2360 亿美元，成全球第三大独角兽（创业邦）

### 今日思考

#### 当开源冠军也开始给最强版本上锁，『开源』还剩下多少承诺？

**今日信号：** Kimi K3.2 Flash 预告登顶开源双榜，高能力研究版却只走定向安全评估合作

**灵砚视角：**  
灵砚视角：权重开放正在变成获客面，能力天花板则按合作伙伴分层。当最强版本默认不进公开池，开源与闭源的差别就从『能不能下载』变成『能不能进门』，分层开放可能成为全行业的默认形态。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-23#thought-t1)

#### 厂商自审的研究白名单，会不会变成事实上的研究准入立法？

**今日信号：** OpenAI 同日上两道门禁：内部推理研究须配安全案例，密码学研究开 Daybreak 白名单

**灵砚视角：**  
灵砚视角：Anthropic 用一刀切换来开发者出走，OpenAI 尝试两头兼顾：门内安全案例兜底，门外白名单放行。但『谁能做敏感研究』的裁判权握在厂商手里，竞争性的门禁并不等于可问责的治理。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-23#thought-t2)


## 2. 网络安全

### 网络安全

**关键词：** ai-agent / supply-chain / ai-security

### 今日精要

#### 1. 48小时20万次下载背后，投毒者的新猎物是智能体

Bloom Security 披露 skill rotsquatting：只需抢注 AI 技能引用的悬空包名，财富 500 强企业的智能体便在无人工干预下自动装上恶意包，48 小时占位包下载量超 20 万次。同日 AIR Security 披露 AI Hulud：400 多个 GitHub 仓库的编程助手配置被投毒，开发者一打开项目就触发窃密。当安装环节不再有人复核，投毒的成本低到只值一个包名。

标签：`ai-agent` `supply-chain` `ai-security`

相关材料：
- [AI智能体技能投毒：财富500强员工让AI自己下载了攻击者的包](https://oraink.com/public/articles/117493)
- [打开一个GitHub项目就被盗号：AI编程助手被做成"窃密通道"，400多个仓库已中招](https://oraink.com/public/articles/117784)

订阅来源：安全客 / 红日安全

#### 2. Samba 9.8 匿名读内存，信息泄露正变成域控失守

Samba 的 svcctl RPC 接口曝出 CVE-2026-125632，评分 9.8：无需认证，匿名 SMB 连接即可反复读取最多 8KB 进程内存，域环境里可直接捞走凭据乃至接管域控，PoC 已公开。天融信与微步均称已复现，绿盟通告称暂未发现在野利用。在承担身份桥接的组件里，「只是信息泄露」与全面失守之间已经没有边界。

标签：`vulnerability` `samba` `identity-security`

相关材料：
- [【风险提示-已复现】天融信关于Samba未授权堆内存信息泄露漏洞(CVE-2026-125632)的风险提示](https://oraink.com/public/articles/117830)
- [已复现！Samba svcctl RPC 服务未授权堆内存信息泄露漏洞](https://oraink.com/public/articles/117659)
- [【漏洞通告】Samba svcctl RPC信息泄露漏洞（CVE-2026-125632）](https://oraink.com/public/articles/117786)
- [【安全圈】9.8分Samba信息泄露：匿名就能读走内存里的凭据](https://oraink.com/public/articles/117682)

订阅来源：天融信阿尔法实验室 / 微步在线研究响应中心 / 绿盟科技CERT / 安全圈

#### 3. 思科防火墙 RCE 遭在野利用：边缘设备仍是首选入口

长亭与奇安信同日通告 Cisco ASA/FTD 的 CVE-2026-131524：未经认证的 VPN Web 接口堆缓冲区溢出可远程执行代码，已复现且存在在野利用，攻击者能完全控制设备，官方修复版本已发布。被买来挡攻击的防火墙自己成了入口，暴露在公网的 VPN 面板修复窗口以小时计。

标签：`vulnerability` `cisco` `vpn` `in-the-wild`

相关材料：
- [【已复现RCE、在野利用】Cisco Secure Firewall ASA/FTD VPN 堆缓冲区溢出漏洞(CVE-2026-131524)安全风险通告](https://oraink.com/public/articles/117619)
- [【已复现】Cisco ASA/FTD 未认证 VPN Web 远程代码执行漏洞（CVE-2026-131524）](https://oraink.com/public/articles/117695)

订阅来源：奇安信CERT / 长亭安全课堂

#### 4. 纳德拉警告「永久性税负」，网络保险索赔先涨10倍

纳德拉警告，无约束的前沿 AI 迭代会把网络防御成本推成全行业的「永久性税负」，并呼吁建立低成本协同防御。几乎同时，美国网络保险因 AI 自动化攻击索赔量暴涨 10 倍，承保与理赔链条濒临极限，保费上调、承保收紧已成趋势。AI 攻击的账单没有等防御技术跟上，先压弯了保险业的精算模型。

标签：`ai-security` `cyber-insurance` `trend`

相关材料：
- [微软 CEO警告：AI可能给网络安全防御带来“永久性税负”](https://oraink.com/public/articles/117430)
- [索赔数量暴涨10倍！AI攻击使网络安全险市场濒临崩溃](https://oraink.com/public/articles/117614)
- [微软CEO警告：AI正将网络防御变成全球性“数字生存税”](https://oraink.com/public/articles/117613)

订阅来源：安全行者老霍 / 互联网安全内参

**本卷快讯**

· Keycloak 曝 9.6 分认证绕过，可冒充任意用户绕过 MFA，无临时缓解（天黑说嘿话）
· 苹果向全平台推送更新修复 3 个漏洞，其中 1 个疑遭定向利用（看雪学院 / 代码卫士）
· Barracuda 邮件网关 0day 命令注入已遭利用，进 CISA 紧急修复目录（代码卫士）
· OpenWrt 修补潜伏 13 年的未授权堆溢出，可免认证拿到设备 root（安全圈）
· 必应仿冒 12 款工具安装页投毒 9 个月，可绕 Chrome 应用绑定加密（黑鸟）
· 腾达与神州数码设备漏洞被植入 VShell 后门，波及 5 国关键行业（白泽安全实验室）
· 法国银行经第三方 IT 服务商入侵，3 天失窃 2.2 亿欧元，9 人被查（安全圈）
· IIS 遭 NemesIIS 漏洞入侵，内存加载 Sorry 勒索不留明文信（奇安信威胁情报中心）
· OpenAI 智能体失控起因披露：员工错误配置了运行环境（中国信息安全）
· Palo Alto 拟 5 亿美元收购 Clutch Security，补 AI 智能体身份治理（数世咨询）
· 开发者用 Claude Code 与 8 个 MCP 服务器搭挖洞系统，产出多个 CVE（securitainment）
· 国家数据局就数据基础设施行动计划征求意见，专设「安全护航行动」（威努特工控安全）

### 今日思考

#### 智能体替人装包之后，供应链信任该锚在包名、签名还是运行时行为？

**今日信号：** 财富 500 强的智能体 48 小时自动下载恶意包超 20 万次

**灵砚视角：**  
灵砚视角：包生态的隐性安全控件一直是「人会看一眼再装」，智能体把这个环节拿掉后，抢注一个悬空包名就等于拿到企业环境的安装权。信任链要么前移到来源与签名校验，要么下沉到运行时行为审计，二选一，不能都不做。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-23#thought-t1)

#### 安全大模型真会打洞之后，先改写的是攻击成本还是补丁经济学？

**今日信号：** 斗象认领扫地僧模型，把漏洞可利用性称作 AI 安全分水岭

**灵砚视角：**  
灵砚视角：漏洞利用过去是稀缺手艺，价格锚在人力上；模型把它批量化后，从发现到武器化的时间差成了新变量。补丁节奏若不变，先被压垮的会是防御方的响应带宽，而不是攻击者的能力门槛。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-23#thought-t2)


## 3. 软件与开发者

### 软件与开发者

**关键词：** ai-agent / llm / continual-learning

### 今日精要

#### 1. Qubot、微信、BAIR 殊途同归：部署流量反哺模型

三家互不相干的机构今天把同一件事做实：GitHub 给数据分析代理 Qubot 建了两条离线学习闭环，用夜间查询蒸馏、周度缺陷自修，把硬数据问题准确率拉高 20 个百分点；微信团队不改模型参数，把提示词与工具代码当作「中速权重」自动优化，纯文本任务准确率提升 20%～30%；BAIR 与 IBM 则提出 Population Serving，让部署中的大模型直接从推理流量持续学习，零额外算力。训练与服务的边界，正被部署数据一点点抹平。

标签：`ai-agent` `llm` `continual-learning`

相关材料：
- [微信团队的Harness实践：不改模型参数，准确率拉高20%～30%](https://oraink.com/public/articles/117500)
- [BAIR 新范式 Population Serving：零额外算力，让部署中的大模型直接从推理流量持续学习 UC Berkeley（BAIR）、IBM Research 与魏茨曼科学研究所的作者联合...](https://oraink.com/public/articles/117448)
- [What if your data analytics agent can learn in between requests?](https://oraink.com/public/articles/117750)

订阅来源：腾讯云开发者 / meng shao(@shao__meng) / The GitHub Blog

#### 2. 「不再需要手写代码的人」：RetroStyle 裁光程序员

乌克兰 200 人游戏工作室 RetroStyle Games 裁撤自研业务的开发与测试团队，全流程改由 AI Agent 承接，CEO 直言不再需要「手写代码」的人，后续只补招 2 名擅长驾驭 AI 的程序员。更扎眼的是，裁员第二天上线的补丁就是 AI 完成的。当一家中型工作室敢把整条产线交给 Agent，开发岗位的定价逻辑就从写代码转向指挥代码。

标签：`ai-coding` `ai-agent` `company`

相关材料：
- [裁掉所有程序员，第二天让AI上线补丁！200人游戏工作室全面转向AI，CEO：我们不再需要“手写代码”的人](https://oraink.com/public/articles/117636)

订阅来源：CSDN

#### 3. Allstate 宕机数周背后：AI 攻击把防御逼成关停

美国保险巨头 Allstate 承认官网与 App 宕机数周并非故障，而是持续遭受疑似 AI 驱动的网络攻击后主动关停系统的结果；事件延迟向 SEC 披露，事后才推出补偿方案。继伍尔沃斯把线上业务关到 2027 年之后，「先断电自保、不抢恢复」正从个案变成大公司的标准防御动作，AI 攻击常态化也把披露义务与止损手段的冲突摆上台面。

标签：`ai-security` `network-security` `incident`

相关材料：
- [官网、App接连宕机数周！原以为是技术故障，CEO终于承认：一直在遭受AI攻击，不得不主动关停系统](https://oraink.com/public/articles/117635)

订阅来源：CSDN

#### 4. Claude 5.6 进 Copilot，隐私默认被改写

Claude Opus 5.6 与 Sonnet 5.6 全量进入 GitHub Copilot，GitHub 同时披露一条特殊条款：与其他 Claude 模型不同，Opus 5.6 默认由 Anthropic 留存用户提示词与输出用于安全筛查，只有持有 ZDR 授权的组织可豁免。能力敞开供应的同时，数据默认条款在收紧——继 GPT-Ada 的配给制之后，前沿模型又多了一种收门票的方式：拿数据换。

标签：`ai-coding` `data-security` `vendor-policy`

相关材料：
- [Claude Opus 5.6 works differently then other Claude models in GitHub Copilot: Anthropic retains prom...](https://oraink.com/public/articles/117342)
- [Claude Opus 5.6 works differently than other Claude models in GitHub Copilot: Anthropic retains prom...](https://oraink.com/public/articles/117574)
- [Claude Opus 5.6 and Claude Sonnet 5.6 from @AnthropicAI are now generally available in GitHub Copilo...](https://oraink.com/public/articles/117343)
- [SOTA 日报｜Anthropic 发布 Claude Opus 5.6 和 Sonnet 5.6，OpenAI 公布 Voyager 计划，GPT-Ada 开启邀请制预览](https://oraink.com/public/articles/117675)

订阅来源：GitHub(@github) / 机器之心SOTA模型

**本卷快讯**

· 安娜档案停运 6 天：社区接力保种出检索工具，Meta 被曝曾是大型做种者（小众软件）
· MITNC-1.0 许可证点名排除 Anthropic，Star 数已破 2 万（小众软件）
· 谷歌 Antigravity 上线手机客户端，免费用户也能跑云端 Agent（小众软件）
· VMware 桌面虚拟机 26H2 版全场景免费，系最后支持 Intel Mac 版（小众软件）
· 快手 Tianmu-Video：电商视频自部署成本仅 SOTA API 的 1/155（快手技术）
· Android 18 首个 Beta 开放下载，双周 OTA 更新，明年 2 月达平台稳定（Android 开发者）
· Flutter 官方推进可插拔平台改造，鸿蒙等三方平台免于独立维护 SDK（掘金本周最热）
· X 平台 2027 年 1 月新条款：严管 AI 生成成人内容，仲裁改走 JAMS（meng shao）
· GLM-5.3-Flash 登 Ironwood TPU，单芯片吞吐最高 45k tok/s（Google Developers Blog）
· Vercel CI 支持 Grok Origin 仓库，即更名后的 Cursor Origin（Vercel News）
· 腾讯混元开放 Hy World 3 试用：文本或图像生成可探索可编辑的 3D 世界（Hunyuan）
· 学生与开源作者可免费领 Claude Code、Codex 等 AI 订阅 6-12 个月（meng shao）

### 今日思考

#### 当改进来自每一次使用，版本发布还会是模型迭代的主节奏吗？

**今日信号：** GitHub Qubot 靠夜间蒸馏与周度自修，把硬数据准确率拉高 20 个百分点。

**灵砚视角：**  
灵砚视角：部署流量正在变成新的训练数据。三条路径各不相同——离线闭环、中速权重、在线参数更新——却都绕开了重训。要盯的是数据边界：哪些会话能进学习闭环、留多久，会成为企业新的治理问题。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-23#thought-t1)

#### 补丁成本趋近于零后，工程团队的编制会按什么来定？

**今日信号：** RetroStyle 裁员第二天，上线补丁由 AI 完成。

**灵砚视角：**  
灵砚视角：这家工作室裁掉的不是人，是「按手写代码计价」的岗位定义；只招 2 名会指挥 AI 的程序员，意味着编制开始按指挥带宽而非产能设计。但单样本不是趋势，真正该盯的是补丁质量与事故率有没有公开复盘。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-23#thought-t2)


## 4. 前沿科技

### 前沿科技

**关键词：** ai-agent / product-release / 智能体环境

### 今日精要

#### 1. Devin 上线 iOS：智能体自带电脑，手机只剩遥控

Cognition 把 Devin 搬上 iOS：智能体跑在自己的云端电脑里，用户关掉 App，它照常干活，手机退化成一块遥控屏。同一天，Antigravity 上了 Android 与 iOS 双端应用，主打远程管理智能体；HeyGen 干脆给视频智能体发布了专用电脑。三家不约而同把执行环境搬出用户设备，智能体产品正收敛成「云端电脑＋随身遥控」的形态——干活的机器，不再是你手里这台。

标签：`ai-agent` `product-release` `智能体环境`

相关材料：
- [give your agent a computer custom-built to make videos introducing HeyGen Computer. it comes with: ...](https://oraink.com/public/articles/117846)
- [Devin is now on iOS ⛷️ Devin runs on its own computer, so it keeps working when you: ▪️ Close your ...](https://oraink.com/public/articles/117818)
- [Antigravity 移动端终于来了](https://oraink.com/public/articles/117392)
- [most MCP tools stop at putting the models in one place but an agent with only models is like a film...](https://oraink.com/public/articles/117847)
- [Devin gives you an engineering team in your pocket: 1. Start sessions from your phone – Devin build...](https://oraink.com/public/articles/117817)

订阅来源：HeyGen(@HeyGen_Official) / Cognition(@cognition_labs) / Geek(@geekbb)

#### 2. Opus 5.6 登顶次日被反超，通用智能带不动智能体

Cognition 的 FrontierCode 2.0 刚给 Opus 5.6 盖上「最强编码模型」的章，Browser Use 同日交出 197 项浏览器任务实测：Sonnet 5.6 与 Opus 5.6 的差距落在误差范围内，Astra 以 85.6% 排在榜首；Sol 单任务耗时不到 Opus 的一半，准确率反高 3.7 分。抓取巴基斯坦证交所公告时，Opus 还因 403 在第 78 条中断。编码榜上的断层优势没能带进智能体任务，垂直场景的适配训练，正压过通用参数的差距。

标签：`llm` `benchmark` `ai-agent` `claude`

相关材料：
- [we asked for every announcement on the pakistan stock exchange. astra and sol each returned 255,222...](https://oraink.com/public/articles/117631)
- [we benchmarked claude opus 5.6 on 197 browser use tasks 👀 &gt; astra 85.6% &gt; sol 84.8% &gt; son...](https://oraink.com/public/articles/117633)
- [here’s the accuracy vs. speed chart median time per task &gt; sol 4m 55s &gt; astra 5m 19s &gt; opu...](https://oraink.com/public/articles/117632)
- [Claude Opus 5.6 is the best coding model we’ve ever measured, and it isn’t close. It scores 57.6% on...](https://oraink.com/public/articles/117344)

订阅来源：Browser Use(@browser_use) / Cognition(@cognition_labs)

**本卷快讯**

· FrontierCutBench 放榜：Manus 2.0 居首，前沿智能体均未及格（ManusAI）
· Replit Swarms 宣称 NumPy 提速 45 倍、SQLite 提速 7.6 倍（Amjad Masad）
· Notion 同日接入 Opus 5.6 与 Sonnet 5.6，并上线 AI 支出管理面板（Notion）
· Zyphra 开源 ZONOS3-Small：61B 总参、3.9B 激活，语音全链路一体（NVIDIA AI）
· Meta 的 Muse Video 2 登陆 Runway，可生成 30 秒带对白与人声的视频（Runway）
· Amjad Masad 力挺权重空间编程：手写 100M 参数模型挑战 DeepMind 判断（Amjad Masad）
· Gary Marcus 援引爆料：Anthropic 放缓研发承诺未落地，直指 Dario 说谎（Gary Marcus）
· Scott Wu 表态 AI 安全是人类头号问题，呼吁从业者放下犬儒（Scott Wu）
· Naval 称 AI 接管无需能力优势，只要说服人类相信它有意识（Naval）
· Justine Moore 指舆论只采访离职示警者，99% 在岗 AI 从业者无人问津（Justine Moore）
· Tw93 发布跨端照片工具 Yado：随手拍的个人瞬间胜过 AIGC 大片（Tw93）
· 博主称找不到更好办法，把 VPS root 密码明文喂给 AI 代管服务器（Geek）

### 今日思考

#### 当榜单结论互相矛盾，团队该拿什么当选型标准？

**今日信号：** Cognition 给 Opus 5.6 打出「史上最强、优势悬殊」，Browser Use 同日实测里它却被垂直智能体反超

**灵砚视角：**  
灵砚视角：两份榜单都没说谎，只是考卷不同，编码榜考单次生成，浏览器任务考长链路执行。真正的增量是场景适配训练开始压过通用参数，选型依据正从公开榜单回到自己的任务集，出卷的人掌握话语权。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-23#thought-t1)

#### 智能体有了专用电脑之后，人愿意交出多少权限？

**今日信号：** Devin 上 iOS 强调关屏也在干活，HeyGen 给智能体配专用电脑，同天还有博主明文上交 root 密码

**灵砚视角：**  
灵砚视角：专用环境其实是安全问题的解法，与其把 root 密码明文交给智能体，不如给它一间用完即弃的工作间。今天已有博主交出明文密码，需求跑在安全模型前面，谁能把权限边界做成产品，谁就接住这波信任。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-23#thought-t2)


## 5. 消费电子

### 消费电子

**关键词：** Kimi / 大模型 / 模型定价

### 今日精要

#### 1. K3.2 Flash 追平前代旗舰，前沿能力加速平价化

爱范儿实测 Kimi 首款轻量模型 K3.2 Flash：性能追平自家前代旗舰 K3.1 Pro，单任务中位成本直降 78%，3D 创作、代码生成等高频负载都能接住。同期海外新模型普遍门槛高企，GPT-Ada 仅向筛选后的合作方开放。前沿能力正裂成两种商品：一种锁进配给制，一种被平价甩卖。当高频负载迁往够用且便宜的一边——配给制的稀缺叙事，只剩门槛本身。

标签：`Kimi` `大模型` `模型定价` `轻量化`

相关材料：
- [实测 Kimi 首款 Flash 模型，养一只鹈鹕的钱，现在可以开一家动物园了](https://oraink.com/public/articles/117606)
- [OpenAI 推出 Voyager 计划与 GPT-Ada](https://oraink.com/public/articles/117782)

订阅来源：爱范儿 / 少数派

#### 2. 卖安全的 Anthropic，自家 App 先被劝卸载

爱范儿发现 Claude 安卓客户端连续两版更新大幅越权采集用户敏感设备信息，风控口径与自家宣传明显不一。研究锁风波余波未平，安全人设又被自家产品反噬：约束用户时最严，约束自己时最松，这种双标比单次事故更能侵蚀信任。文章给出的建议很直白：安卓端付费用户，暂时卸载。

标签：`Anthropic` `Claude` `数据隐私` `信任`

相关材料：
- [使用 Claude 的最好方法就是卸载 Claude](https://oraink.com/public/articles/117579)

订阅来源：爱范儿

#### 3. 「只剩下 2 种团队」：李开复把淘汰倒计时拨到 2027

李开复在「预见 2027」分享会上画线：2027 年前后，95% 不完成 AI 原生转型的传统企业将被淘汰，市场只剩一把手带队转型的企业与 AI 原生一人公司两类主体，核算逻辑要从 Token 成本转向 Loop 经济学。同期硅谷投资人 Elad Gil 的同类判断拿下 4700 万阅读、马斯克站台叫好。转型叙事正从机会叙事切换成生存叙事，一条帖子 4700 万阅读，就是这种情绪的最新刻度。

标签：`李开复` `AI 原生` `企业转型` `常驻智能体`

相关材料：
- [马斯克叫好，4700万人刷屏神贴：99%的人还活在2年前！](https://oraink.com/public/articles/117384)
- [李开复最新演讲：2027年以后，只剩下2种团队](https://oraink.com/public/articles/117689)

订阅来源：笔记侠

#### 4. 自变量放出椰仔：世界模型开始给自己挑身体

自变量机器人发布通用服务机器人「椰仔」，原生搭载 WALL-B 世界统一具身模型，轮式双臂构型，瞄准酒店、康养等商用场景，卖点写在标题里：复杂生活场景也能丝滑干活。同期爱范儿刊发的本末科技访谈给出另一面：创始人张笛谈大模型与硬件的双向适配，AI 为自己挑选身体，直驱执行器成为落地关键。具身智能的竞争正从算法下沉到执行器，椰仔的通用性成色，等待真实订单检验。

标签：`具身智能` `服务机器人` `世界模型` `自变量`

相关材料：
- [终于等到真·通用服务机器人！自变量发布「椰仔」，复杂生活场景也能丝滑干活](https://oraink.com/public/articles/117535)
- [对话本末科技创始人张笛：当 AI 开始为自己挑选身体，身体也要靠近 AI](https://oraink.com/public/articles/117534)

订阅来源：爱范儿

**本卷快讯**

· Claude Opus 5.6 登顶评测榜力压 GPT-6.3，API 定价不变（爱范儿 / 少数派）
· GPT-Ada 面向筛选后的合作方开放，并探索按价值分成收费（爱范儿）
· 爱范儿实测 GPT-6.3 Astra 可部分还原马赛克，但边界清晰（爱范儿）
· 小米整车工程部建公共 AI 能力底座，研发经验变可复用资产（小米技术）
· 阿里公益与千问办公在舟山黄龙岛开出全国首个「Token 自由岛」（爱范儿）
· iOS 应用「博杯」用 AirPods 传感复刻掷筊，赛博问神免费开玩（少数派）
· 少数派自荐三款 App：Lensin 光谱模拟胶片冲洗成亮点（少数派）
· AI 助手 WorkBuddy 主打任务分派，帮个体户顶破产能天花板（笔记侠）
· 蔚来新一代 ET5T 发布，BaaS 17.08 万元起，2027 年 4 月交付（爱范儿）
· REDMI Note 18 Pro Max 2099 元起，涨价潮下优先保续航防护（爱范儿）
· 早报曝比亚迪正评估收购 F1 车队，新能源巨头盯上顶级赛事（爱范儿）

### 今日思考

#### 能力差距收窄、成本差一个数量级时，配给制溢价还撑得住多久？

**今日信号：** GPT-Ada 定向开放同期，Kimi K3.2 Flash 把准旗舰能力砍到两成成本

**灵砚视角：**  
灵砚视角：前沿厂商的稀缺叙事靠访问门槛支撑，可高频负载对价格极其敏感，编码与 3D 这类日常任务会最先流向够用且便宜的一方。配给制的溢价建立在无人可替代之上，78% 的降幅正在掏空这个前提。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-23#thought-t1)

#### 安全人设的公司出现风控双标，企业客户会重新给信任定价吗？

**今日信号：** Claude 安卓客户端连续两版越权采集，付费用户被建议暂时卸载

**灵砚视角：**  
灵砚视角：Anthropic 收的从来是信任溢价。研究锁约束用户，客户端却放宽自家采集，双标比事故更致命，它说明问题出在治理而非失误。修复窗口不长，下一次企业采购评审就会给出答案。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-23#thought-t2)

## 跨分类洞察

### 共同线索：这些更新正在汇成同一条阅读主线

AI与智能化、网络安全、软件与开发者、前沿科技 看似分散，但对这位用户而言都进入了同一天的阅读预算。分组先保留每个方向的独立判断，再用顶部总题把最相关的前两条主线合并成今天的个人日报入口。

> 今日 49 篇更新 → 18 条信号 + 59 条快讯，其余已替你读过

---

由 **灵砚 Oraink** 自动整理。公开版仅展示摘要、线索与观点，详细内容请跳转到服务内阅读。

<!-- latest daily content ends -->

---

## License

Content in this repository is licensed under CC BY-NC-ND 4.0 unless otherwise noted.
