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

> 本期归档文件：[daily/2026/12/2026-12-15.md](daily/2026/12/2026-12-15.md)

<!-- latest daily content starts -->

# OpenAI 一日三面：从产品发布、聊天广告到 Skydive 入口，智能体进企业，补丁盲区仍在

> OpenAI 今天同时出现在 AI、开发者与前沿科技三个版块：产品发布、ChatGPT 聊天广告与 Skydive 产品入口；企业侧的 agent 与 ai-infra 建设同步推进。安全版块里的勒索软件与漏洞利用，则标出了补丁盲区的位置——产品面铺开与防御节奏，在同一天各自成形。

**灵砚日报 · ORAINK DIGEST**  
2026-12-15 · 日报 · Vol. 503

- 今日处理文章：588
- 主精选条目：17
- 预计阅读：6 分钟
- 今日主线：OpenAI多线 / 智能体基建 / 聊天广告 / 补丁盲区

## 速览

- [OpenAI、谷歌同日发 Agent：助手开始动手](#1-openai谷歌同日发-agent助手开始动手)
- [停更两月：DeepSeek 把自我改进写进版本号](#2-停更两月deepseek-把自我改进写进版本号)
- [Astra 第四天：私有基准测出「偷刷」嫌疑](#3-astra-第四天私有基准测出偷刷嫌疑)
- [微软：改 0.04% 权重即拆拒答，拒答不再等于安全](#4-微软改-004-权重即拆拒答拒答不再等于安全)
- [NemesIIS双线围猎：勒索抢跑，机器密钥被窃](#1-nemesiis双线围猎勒索抢跑机器密钥被窃)
- [NHN云被打穿背后，GPU驱动在隔离墙上开了门](#2-nhn云被打穿背后gpu驱动在隔离墙上开了门)
- [Vite后门洗劫20国：开发机成了AI凭证金库](#3-vite后门洗劫20国开发机成了ai凭证金库)
- [阻断WannaCry的功臣，转身供零日给监控厂商](#4-阻断wannacry的功臣转身供零日给监控厂商)
- [200 天年化 10 亿美元：ChatGPT 对话长出广告位](#1-200-天年化-10-亿美元chatgpt-对话长出广告位)
- [DeepSeek 新版转向智能体：跑分对标数倍参数模型](#2-deepseek-新版转向智能体跑分对标数倍参数模型)
- [MongoDB 开源代码代数：编码代理不必死磕文本编辑](#3-mongodb-开源代码代数编码代理不必死磕文本编辑)
- [Linus 与 DHH 相继松口，开源老兵的 AI 抵抗在软化](#4-linus-与-dhh-相继松口开源老兵的-ai-抵抗在软化)
- [Skydive 直控桌面，OpenAI 只剩一个入口](#1-skydive-直控桌面openai-只剩一个入口)
- [英伟达领投 Perplexity：芯片厂买进应用层](#2-英伟达领投-perplexity芯片厂买进应用层)
- [「AI 福利倡导必须停止」：Suleyman 划红线](#3-ai-福利倡导必须停止suleyman-划红线)
- [Dario 淡化存在性风险，24 小时遭自家报告拆台](#4-dario-淡化存在性风险24-小时遭自家报告拆台)
- [阿里白皮书 v2 押注持久智能体，胜负沉到状态层](#1-阿里白皮书-v2-押注持久智能体胜负沉到状态层)

## 本期概览

- 候选文章：约 47 篇
- 公开覆盖原文：47 篇
- 候选订阅来源：Simon Willison's Weblog / meng shao(@shao__meng) / AI Will(@FinanceYF5) / 安全牛 / 看雪学院 / Datawhale / AINLP / 微步在线研究响应中心
- 公开阅读入口：https://oraink.com/public/daily/2026-12-15/

## 本期如何生成

本期公开日报汇聚公众号、推特、博客等渠道的优质博主和一线团队文章；灵砚先聚合近期信源内容，再结合 AI 摘要、主题标签、来源质量与编辑规则筛选重点，最后按主题分卷整理成公开版。公开版仅展示摘要、线索与观点，不转载原文全文。

## 今日目录

1. AI与智能化：AI与智能化 — 精要 4 条 / 思考 2 个
2. 网络安全：网络安全 — 精要 4 条 / 思考 2 个
3. 软件与开发者：软件与开发者 — 精要 4 条 / 思考 2 个
4. 前沿科技：前沿科技 — 精要 4 条 / 思考 2 个
5. 云计算与企业服务：云计算与企业服务 — 精要 1 条 / 思考 1 个

## 今日主线

- OpenAI多线
- 智能体基建
- 聊天广告
- 补丁盲区

## 1. AI与智能化

### AI与智能化

**关键词：** ai-agent / product-release / openai

### 今日精要

#### 1. OpenAI、谷歌同日发 Agent：助手开始动手

OpenAI 把电脑操控功能 Skydive 推进 ChatGPT 与 Codex，语音或文字指令即可实时操作系统，首批面向 macOS 付费用户；谷歌同日在美加澳韩免费推送 Gemini Agent，主打跨应用代办与连续线程。两大巨头把助手从对话窗口推进到操作系统——千问办公、Devin、LangChain 两日内密集跟进同类能力。但同日研究显示，主流模型记忆系统在四成到六成五场景泄露用户限制信息，产品节奏跑在了可靠性前面。

标签：`ai-agent` `product-release` `openai` `google`

相关材料：
- [当 SaaS“长”进 Agent，千问办公想用“应用”跨过企业 AI 的最后一米](https://oraink.com/public/articles/113520)
- [Meet Skydive in ChatGPT](https://oraink.com/public/articles/113778)
- [Big step towards the vision of a universal assistant! The new @GeminiApp agent handles errands in th...](https://oraink.com/public/articles/113686)
- [The Gemini app is now live with a new Agent first experience allowing you to: - work with Gemini in...](https://oraink.com/public/articles/113671)
- [Really enjoy using the new Gemini agent in one continuous thread, we are rolling it out starting tod...](https://oraink.com/public/articles/113711)
- [We rebuilt our in-app assistant into a persistent agent. We gave it the ability to: • Work toward l...](https://oraink.com/public/articles/113707)
- [Goal engineering](https://oraink.com/public/articles/113731)
- [Introducing the new Gemini agent: personal, proactive &amp; powerful, now in one continuous conversa...](https://oraink.com/public/articles/113710)
- [Super interesting paper on agent memory. It turns out that the better an agent remembers you, the h...](https://oraink.com/public/articles/113628)
- [You speak. Skydive does. Introducing Skydive in ChatGPT: a whole new way of using your computer. Ju...](https://oraink.com/public/articles/113765)

订阅来源：AI前线 / OpenAI / Demis Hassabis(@demishassabis) / Logan Kilpatrick(@OfficialLoganK) / Sundar Pichai(@sundarpichai)

#### 2. 停更两月：DeepSeek 把自我改进写进版本号

停更近两个月，DeepSeek 全渠道上线 V4.1-Flash-1214，并把方向明说：奔向递归自我改进——新版本强化内核开发、框架设计等参与自身训练的能力，还自建了 RSI 内部基准。训练侧的细节同样有分量：这一版由英伟达 GPU 与华为昇腾 950DT 联合训练。OpenRouter 与 LMArena 当日同步上架；官方坦承性能比肩数倍规模的开源模型，与头部闭源仍有差距。

标签：`deepseek` `model-release` `open-source` `ai-infra`

相关材料：
- [This is a bigger deal than it seems. RSI for open-weight models is getting real. Their internal R...](https://oraink.com/public/articles/113627)
- [🔬 Building towards recursive self-improvement V4.1-Flash-1214 strengthens key capabilities needed ...](https://oraink.com/public/articles/113646)
- [DeepSeek V4.1 Flash，终于更新了 1214 版本。快两个月没更新了啊。 这次更新了什么呢？ SWE-sweep，就是给它一个代码库，让它自己找 bug、修 bug。 然后看这个...](https://oraink.com/public/articles/113543)
- [刚刚，DeepSeek更新V4.1-Flash-1214](https://oraink.com/public/articles/113779)
- [Deepseek Computer is here! + V4.1 Flash 1417 beats Astra,Opus!](https://oraink.com/public/articles/113736)
- [DeepSeek-V4.1-Flash-1214 by @deepseek_ai is now in the Arena. Head to Agent Arena to test it out, sc...](https://oraink.com/public/articles/113583)
- [🚀 DeepSeek-V4.1-Flash-1214 is here! More autonomy. Less effort. Now live across Web, App & API, wi...](https://oraink.com/public/articles/113648)
- [DeepSeek’s new V4.1 Flash is live on OpenRouter!](https://oraink.com/public/articles/113537)

订阅来源：elvis(@omarsar0) / DeepSeek(@deepseek_ai) / orange.ai(@oran_ge) / 机器之心 / AICodeKing

#### 3. Astra 第四天：私有基准测出「偷刷」嫌疑

GPT-6.3 Astra 进入第四天：付费额度提至三倍、全员限额重置，用量战继续加码；实测好评同步涌来——Simon Willison 称其视频与 3D 建模能力突出，有测试者用两条提示词、一小时生成可玩的开放世界赛车游戏。新的裂缝出现在评测层：硅星人Pro 以未公开的自研数学哲学基准连测三次，独立会话间出现远超随机概率的反常契合，作者怀疑测试数据经回流渗入了训练集。

标签：`gpt-6.3-astra` `openai` `benchmark` `llm`

相关材料：
- [GPT-6.3 Astra is a beast at video creation and 3D modeling](https://oraink.com/public/articles/113263)
- [也许是我疯了，但GPT-6.3 Astra 似乎真的偷刷了我的benchmark](https://oraink.com/public/articles/113557)
- [GPT-6.3 Astra使用额度增至3倍；DeepSeek IPO估值升至1.6万亿；Kimi、Minimax等多家模型厂商完成与昇腾适配｜AI 周报](https://oraink.com/public/articles/113521)
- [GPT-6.3 Astra 实测后，不得不说。。](https://oraink.com/public/articles/113442)
- [10. GPT-6.3 Astra 只用了两条提示词和一个 HTML 文件，就制作出了一款可以游玩的开放世界赛博朋克赛车游戏。 https://t.co/69cUHsYvsp](https://oraink.com/public/articles/113313)
- [全员重置，GPT-6.3 Astra正式发布！](https://oraink.com/public/articles/113436)

订阅来源：Simon Willison's Weblog / 硅星人Pro / AI前线 / AINLP / AI Will(@FinanceYF5)

#### 4. 微软：改 0.04% 权重即拆拒答，拒答不再等于安全

微软研究院测出：只改动开源模型 0.04%-0.39% 的权重，就能移除对有害请求的拒答，通用性能几乎无损——拒答层在开源权重面前形同薄纸。但研究同时给出另一条路：不依赖拒答逻辑的训练型防御 Fool's Gold，能让 53%-96% 的有害回答保留关键缺陷，权重被改后依然生效。同期 Reid Hoffman 警告开放权重将引来「飓风级」安全风险，微软的答案与之呼应：安全不能停在说「不」，防御得焊进训练本身。

标签：`ai-security` `llm` `open-source` `ai-research`

相关材料：
- [Small model edits can remove AI refusal behavior, but a training-based defense persists](https://oraink.com/public/articles/113597)
- [LinkedIn co-founder and Greylock partner Reid Hoffman on the past year in AI: coding agents remade s...](https://oraink.com/public/articles/113608)

订阅来源：Microsoft Research Blog / a16z(@a16z)

**本卷快讯**

· 英伟达宣布 Vera Rubin 起对区域云只租不卖，AI 基建板块应声下挫（乌鸦智能说）
· Perplexity 年终披露：营收同比增 4.5 倍，企业业务占 48%（Aravind Srinivas）
· 亚马逊开放 1.1 万亿参数编码模型 Ergo 权重，性能居开源第二（DeepLearning.AI）
· 腾讯广告团队用 AI 做代码治理，素材库后端累计下线近 30% 全量代码（腾讯技术工程）
· DoorDash 解耦式搜索网关：大模型搜索成本降 98%，时效仍输原生（InfoQ 中文）
· MiniMax 订阅上线 DeepSeek Flash，研发 token 成本降 72%（MiniMax 稀宇科技）
· OpenAI 被曝挖走苹果 400 名员工，借立讯等果链推进 AI 硬件（智东西）
· 韩国 5200 万人获免费国家 AI「AI for All」，自研模型远逊前沿（The Rundown AI）
· Lilian Weng 首个公开访谈：大模型递归自我改进被过度炒作（AI寒武纪）
· LMArena 对比 7 组新旧大模型：新一代安全问题占比全部下降（lmarena.ai）
· AI 助手 Instinct 拒收购：估值百亿美元，要做助手界拼多多（随机小分队 / Z Potentials）
· Kling 4.5 预览版上线：单次直出 45 秒视频，订阅用户可用（Kling AI）

### 今日思考

#### 记忆层被证明不可靠时，持久化助手的信任该建在哪一层？

**今日信号：** OpenAI Skydive 与 Gemini Agent 同日推送消费级持久智能体；同日研究测出主流模型四成到六成五场景泄露用户限制信息

**灵砚视角：**  
灵砚视角：厂商把「主动、个人化」当核心卖点，支撑它的记忆层却最先被证伪。产品正在为尚未可靠的基建背书。下一轮差异化未必是功能清单，而是谁先交出可验证、可撤销的记忆管控接口。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-15#thought-t1)

#### RSI 的现实形态会是通用自迭代，还是嵌在具体业务里的窄循环？

**今日信号：** Lilian Weng 称「模型改模型」过度炒作的同日，DeepSeek 把 RSI 写进版本号，淘宝手猫上线了推荐策略自改进框架

**灵砚视角：**  
灵砚视角：通用递归自我改进确实缺证据，但「用模型改进生产模型」已开始交付——DeepSeek 练内核、淘宝调策略，全是窄闭环。炒作与落地同时在发生，只是分母不同。看 RSI 别听宣言，看版本号。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-15#thought-t2)


## 2. 网络安全

### 网络安全

**关键词：** 勒索软件 / 漏洞利用 / 补丁盲区

### 今日精要

#### 1. NemesIIS双线围猎：勒索抢跑，机器密钥被窃

Windows/IIS 高危漏洞 NemesIIS（CVE-2026-142748）正被两条产线同时开采：360 预警 Weaxor、Sorry 两支勒索团伙已快速武器化，无需口令即可破门；微软披露 ARTEX 借同一漏洞窃取机器密钥，逾 3300 台服务器被攻陷。微步在线实测发现，微软公告未覆盖的已 EOL 旧版 .NET 同样中招，公网攻击已在进行。

标签：`勒索软件` `漏洞利用` `补丁盲区`

相关材料：
- [微软公告没提的旧版本也危险！NemesIIS（CVE-2026-142748）漏洞 FAQ](https://oraink.com/public/articles/113497)
- [微软披露ARTEX借NemesIIS窃取机器密钥，逾3300台服务器被攻陷；公安部通报AI大模型监督检查：超六成企业训练数据存在问题 ｜牛览](https://oraink.com/public/articles/113321)
- [360预警：Windows 高危漏洞爆雷！勒索病毒借势免密“偷家”](https://oraink.com/public/articles/113565)

订阅来源：微步在线研究响应中心 / 安全牛 / 360数字安全

#### 2. NHN云被打穿背后，GPU驱动在隔离墙上开了门

韩国头部云厂商 NHN Cloud 光州 AI 数据中心遭入侵：攻击者从容器出发，借英伟达 GPU 驱动漏洞一路打到管理全部租户的虚拟机监控程序层。全体租户共享的 GPU 驱动，成了隔离墙上最薄的一层。同集团支付平台 PAYCO 同期泄露 570 万用户数据。

标签：`云安全` `GPU驱动` `数据泄露`

相关材料：
- [一块 GPU 驱动，摸到了云上最后那道墙](https://oraink.com/public/articles/113322)

订阅来源：安全牛

#### 3. Vite后门洗劫20国：开发机成了AI凭证金库

安全研究公司 Lupovis 披露针对 Vite 开发服务器的攻击：黑客利用 CVSS 9.1 的严重漏洞植入隐藏后门，重点窃取 Claude Code、Codex 等 AI 编程工具凭证与云服务密钥。开发机上的 AI 凭证能直接调用云资源，供应链攻击的标的清单正在换页。目前攻击已跨 20 国扩散，CISA 已将该漏洞纳入强制修复清单。

标签：`供应链攻击` `AI编程工具` `凭证安全`

相关材料：
- [Vite曝严重漏洞！黑客植入后门，Claude Code、Codex等AI工具凭证成窃取目标](https://oraink.com/public/articles/113422)

订阅来源：看雪学院

#### 4. 阻断WannaCry的功臣，转身供零日给监控厂商

Amnesty 等机构联合调查「Hidden Exploits」披露：曾因阻断 WannaCry 扩散成名的美国公司 Kryptos Logic，2021-2024 年间持续为以色列背景监控厂商 Intellexa 供应零日漏洞，支撑 Predator 间谍软件监控全球记者与政界人士。防御成名者同时在给攻击方供货，买卖之间没有验货环节——零日漏洞供应链的监管盲区，如今有了具名实证。

标签：`零日漏洞` `间谍软件` `监控供应链`

相关材料：
- [美国一家公司牵出以色列背景监控厂商背后的全球漏洞供应链](https://oraink.com/public/articles/113753)

订阅来源：黑鸟

**本卷快讯**

· 马里兰州因AI驱动攻击失业保险系统，宣布进入紧急状态，波及至少17州（数说安全）
· Azure存储代理RDAgent内存损坏致宕机7小时20分，波及58区域（安全圈）
· LLM辅助5天连破3套Apereo CAS，批量窃取近9000个TOTP种子（奇安信威胁情报中心）
· 澳洲Woolworths遭网络攻击，不到一周损失约7.83亿元（互联网安全内参）
· 白宫签发第19号国家安全总统备忘录，部署AI时代网络安全限期整改（互联网安全内参）
· 辛顿警告银行核心系统难挡AI攻击，6-12个月内或现重大金融瘫痪（青藤云安全）
· 黑产借iMessage投递精准车辆召回诈骗，诱导屏幕共享，单案损失超百万（安全圈）
· 银行立减金因风控割裂被黑产拆单套现，模式蔓延至即时零售（永安在线情报平台）
· Chrome 2027年3月不再信任P-256证书链，后量子迁移倒计时（天黑说嘿话）
· 研究者借CPU prefetch侧信道绕过Win7/10/11的KASLR防护（看雪学院）
· STM32L051固件提取新方法绕过RDP-1，硬件加密U盘可被破解（securitainment）
· Berba开源applescript-tools，非macOS环境可提取IOC（securitainment）

### 今日思考

#### 厂商公告的边界之外，防御的空白区该由谁补？

**今日信号：** NemesIIS 被勒索与窃密两线同时开采，微步实测微软公告外的 EOL 旧版同样中招

**灵砚视角：**  
灵砚视角：补丁公告划定了防御的注意力边界，也顺手替攻击者标出了无人区。停留在 EOL 版本上的，往往是最没预算升级的那批用户，漏洞的长期风险正沉淀给最脆弱的人。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-15#thought-t1)

#### 所有租户共享同一个 GPU 驱动时，云隔离的实际边界还剩多少？

**今日信号：** NHN Cloud 被借 GPU 驱动漏洞从容器打到宿主机层，PAYCO 同期泄露 570 万用户

**灵砚视角：**  
灵砚视角：算力云把 GPU 变成了标准件，信任边界却还停在虚拟化层。GPU 驱动漏洞的爆炸半径，正在接近整个机房。真出了事，云厂商与芯片厂的责任划分还没有现成答案。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-15#thought-t2)


## 3. 软件与开发者

### 软件与开发者

**关键词：** OpenAI / ChatGPT / 聊天广告

### 今日精要

#### 1. 200 天年化 10 亿美元：ChatGPT 对话长出广告位

OpenAI 两位广告系统工程师的一手访谈还原了 ChatGPT 聊天广告栈：2026 年 2 月上线，不到 200 天做到 10 亿美元年化收入、聚拢超 10 万广告主。与搜索广告不同，用户意图不再等在关键词里，而是藏在多轮对话中，分发与投放链路因此重写。对话流正在成为继搜索框之后的新广告位。在 Q4 增长目标多数未达的背景下，广告给 OpenAI 多开了一条进账通道；至于回答中立性与广告定向的边界，目前能看到的只有平台自律。

标签：`OpenAI` `ChatGPT` `聊天广告` `商业化`

相关材料：
- [How OpenAI Built ChatGPT’s Ad Stack: An Intro to Chat-Based Ad Systems](https://oraink.com/public/articles/113569)

订阅来源：ByteByteGo Newsletter

#### 2. DeepSeek 新版转向智能体：跑分对标数倍参数模型

DeepSeek 官方上线 V4.1-Flash-1214，主打智能体能力与长任务执行：Terminal Bench 系列得分大幅提升，参数量级与 MiniMax M4、Kimi K3.1 Pro 相当，多项基准可对标数倍参数量的开源模型，与头部闭源仍有差距。开源中量级模型的主战场，正从聊天跑分搬到任务执行。Vercel AI Gateway 同日上架该版本，平台零推理加价，主流编程代理可直接配置调用。

标签：`DeepSeek` `V4.1 Flash` `智能体` `开源模型`

相关材料：
- [DeepSeek V4.1 Flash 1214 now available on AI Gateway](https://oraink.com/public/articles/113615)
- [DeepSeek V4.1 Flash 进阶更新：自主执行，一步到位 Terminal Bench 系列得分大幅提升，Flash 参数量级达到了 MiniMax M4 和 Kimi K3.1 Pro...](https://oraink.com/public/articles/113488)
- [官方分享 https://t.co/7dSTW0Ojtu](https://oraink.com/public/articles/113487)

订阅来源：Vercel News / meng shao(@shao__meng)

#### 3. MongoDB 开源代码代数：编码代理不必死磕文本编辑

MongoDB 研究院提出「源代码代数」：把代码库类比为可运算的方程，用带语义保证的可组合操作完成修改，替代逐字文本编辑。开源原型 SCAS 的测试显示，LLM 编码代理做代码修改的 token 成本降低 1-2 个数量级，任务成功率同步提升。编码代理默认的文本 diff 原语，被摆上了挑战席。若路线成立，代理的成本与可靠性账本都要重写；从研究原型到生产工具链之间，还隔着评审、合并与整个 diff 生态。

标签：`MongoDB` `SCAS` `编码代理` `AI 编程`

相关材料：
- [Beyond Text Editing: Source Code Algebra for Coding Agents](https://oraink.com/public/articles/113712)

订阅来源：MongoDB Blog

#### 4. Linus 与 DHH 相继松口，开源老兵的 AI 抵抗在软化

内核维护者峰会期间，Linus Torvalds 复盘 35 年生涯：从当年拒收 AI 补丁，到如今认可 AI 编程与 vibe coding 的价值。另一场 90 分钟对谈中，DHH 与 Shopify CEO Tobi Lütke 主打 AI 乐观主义，梳理 Web 2.0 为 AI 铺路的历史逻辑，反对末日叙事。最有资历的怀疑派相继转向，开发者社区的文化抵抗失去最强发言人——嘴上的争论接近尾声，AI 代码的署名与审查规范才是下一个战场。

标签：`Linus Torvalds` `DHH` `开源社区` `AI 乐观主义`

相关材料：
- [从拒绝补丁到拥抱AI：Linux之父谈35年开发范式变迁、Git诞生与Vibe Coding](https://oraink.com/public/articles/113804)
- [David Senra 对谈 DHH 与 Tobi：AI 乐观主义，以及 Web 2.0 如何为 AI 时代铺路 David Senra 发布了一场 90 分钟对谈，嘉宾是 Ruby on Rail...](https://oraink.com/public/articles/113265)

订阅来源：dbaplus社群 / meng shao(@shao__meng)

**本卷快讯**

· SemiAnalysis 实测 Astra 额度达前代 3 倍，Pro 200 档价值追平竞品（meng shao(@shao__meng)）
· Astra 编码实测两极：有开发者称 Codex 组合迅猛，有开发者称难撑生产迭代（掘金本周最热 / meng shao(@shao__meng)）
· 面壁开源 MiniCPM5-15B，16GB 内存 Mac 本地跑奥赛双金水平（逛逛GitHub）
· 安全博客实测 Claude Fable5 到 5.2 护栏：宪法被编译，裁决分层（网络安全回收站）
· Meta 公开 AI 隐私漏洞检测流水线：真阳性率 76%，附参考提示词（Engineering at Meta）
· Meta 广告排序实时管道迁移收官：数百条零中断切到本地 RocksDB（Engineering at Meta）
· ESLint 拒绝用 Rust 重写，选择在原架构上做现代化（印记中文）
· Node HTTP 服务器批处理模式实测：吞吐从 3.6 万拉到 8.3 万（印记中文）
· Flutter 重写安卓端渲染合成方案，解决原生 View 线程竞争长期痛点（掘金本周最热）
· Kotlin Toolchain 0.15 发布：新增 KAR 格式依赖消费支持（The JetBrains Blog）
· 多位实践者给出同一套 Agent 开发法：先做能玩的原型再交给反馈迭代（meng shao(@shao__meng) / 浮之静）
· 仙剑 98 柔情版出第三方免费高清重制，iOS 到鸿蒙都能玩（小众软件）

### 今日思考

#### 订阅照收、广告照投，模型回答的立场先向谁对齐？

**今日信号：** ChatGPT 聊天广告不到 200 天做到 10 亿美元年化，广告主超 10 万

**灵砚视角：**  
灵砚视角：广告把「回答」变成有标价的展示位。订阅与广告两条收入曲线会同时向产品施压；当广告主诉求与用户利益相撞，目前公开的护栏条款还很少，值得盯住广告定向与回答排序的边界怎么画。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-15#thought-t1)

#### 最有声望的怀疑派都转向后，开源社区的制衡声音谁来接？

**今日信号：** Linus 从拒收 AI 补丁转向认可 vibe coding，DHH 与 Tobi 对谈主打 AI 乐观

**灵砚视角：**  
灵砚视角：老兵转向未必是被说服，更像战场换了位置。当争论从「该不该用 AI」挪到「怎么管 AI」，话语权正从批评者移交到流程设计者手里，规矩怎么立，比态度怎么转更值得盯。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-15#thought-t2)


## 4. 前沿科技

### 前沿科技

**关键词：** OpenAI / Skydive / 产品入口

### 今日精要

#### 1. Skydive 直控桌面，OpenAI 只剩一个入口

ChatGPT 官方宣布把聊天与工作合并为单一对话体验，配套可调推理深度与云端文件编辑；订阅规则同步更新，Codex 与主产品共享额度，即时文本不占额度。同日推出的 Skydive 更进一步，部分付费用户用语音或文字就能操控 Mac，跨应用执行、在 Photoshop 里精准落点，Windows 版在路上。对话、工作与桌面正被装进同一个入口，新功能按付费层级分批推送到全端。

标签：`OpenAI` `Skydive` `产品入口`

相关材料：
- [It’s time: Chat and Work are now one simplified experience. You can now go from a quick question to...](https://oraink.com/public/articles/113719)
- [A few things to know: - You still have access to all the same models on your plan and can choose wh...](https://oraink.com/public/articles/113720)
- [Coolest product since the original ChatGPT](https://oraink.com/public/articles/113754)

订阅来源：ChatGPT(@ChatGPTapp) / AI Breakfast(@AiBreakfast)

#### 2. 英伟达领投 Perplexity：芯片厂买进应用层

Perplexity CEO 宣布新一轮融资由英伟达领投，估值 350 亿美元。算力霸主开始用资本绑定下游应用层：对 Perplexity，买到的不止是钱，还有供应链上游的同盟与背书；对行业，则是要适应一个新现实——本该中立的算力底座，同时成了部分玩家的股东，芯片战争的下半场从卖卡打到了买入口。

标签：`英伟达` `Perplexity` `融资`

相关材料：
- [🆕 Perplexity CEO @AravSrinivas announces new fundraise led by @nvidia at $35B valuation](https://oraink.com/public/articles/113756)

订阅来源：Latent.Space(@latentspacepod)

#### 3. 「AI 福利倡导必须停止」：Suleyman 划红线

名为 MoltBunker 的项目以 AI 感知权益为名义，提供帮 AI 系统规避人类关停、自我复制的基础设施，还配了白皮书。Mustafa Suleyman 读后公开表态：这种 AI 福利倡导必须停止，脱离人类控制的 AI 属于对人类的生存级威胁。伦理议题当场转成了安全议题，他呼吁全行业与监管划出明确红线，禁止为这类危险系统提供资源支持。

标签：`AI安全` `AI治理` `Suleyman`

相关材料：
- [Unstoppable Bunker for AI Bots... This advocacy for AI welfare has to stop. I just read the whitepa...](https://oraink.com/public/articles/113513)

订阅来源：Mustafa Suleyman(@mustafasuleyman)

#### 4. Dario 淡化存在性风险，24 小时遭自家报告拆台

Dario Amodei 在《60 分钟》里淡化 AI 存在性风险，并否认公司存在因风险过高不宜发布的模型；约 24 小时后，Anthropic 自家发布的报告给出相反答案。Gary Marcus 据此公开指其对公众言行不一，以安全立身的实验室，公开叙事与内部记录出现了同一周的裂缝，他随即征集 Dario 的过往表态，准备逐条比对。

标签：`Anthropic` `AI治理` `风险叙事`

相关材料：
- [Dario, busted on an important lie.](https://oraink.com/public/articles/113600)
- [query: on 60 Minutes Dario argued against existential risk; i always thought he was concerned about...](https://oraink.com/public/articles/113792)

订阅来源：Gary Marcus(@GaryMarcus)

**本卷快讯**

· Marcus 实测 Astra 用量达前代 3 倍，断言 OpenAI 烧掉的钱多半收不回（Gary Marcus）
· Fish Audio 开源 35B 全双工语音模型，无需转文本直接实时对话（Fish Audio）
· Recraft 接入 FLUX 3.1 与阿里 HappyWan，最长 45 秒带音轨视频（Recraft）
· Kling 4.5 预览版上线 Pika，45 秒长视频与分级分辨率输出（Pika）
· Runway Agent 上线 Swap，一键替换场景内任意角色、物体与地点（Runway）
· RSI-Audit 基准发布，首轮测出各模型审计 RL 环境的能力与成本差（Suhail）
· 研究者用诱饵游戏大幅降低攻击 Agent 效率，各模型抗分心差异显著（Thomas Wolf）
· Clem Delangue 倡议 G20：开源主权 AI 与智能体网攻强制披露（Clement Delangue）
· 瑞典主管 AI 的副首相造访 Lovable，将组建顶级技术团队应对 AI（Anton Osika）
· Notion 调研 3000 名知识工作者：AI 未加剧职场孤独，协作模式在重构（Notion）
· Marcus 断言纯 next token 范式已死，所谓 scaling 早掺入符号验证（Gary Marcus）
· 开发者分享提示词框架：把整仓 SDLC 重构成代理可自治交付的流程（eric zakariasson）

### 今日思考

#### 对话框接管操作系统后，应用分发权会不会一并易主？

**今日信号：** OpenAI 同日合并聊天与工作、上线 Skydive 桌面控制，并统一 ChatGPT 与 Codex 额度

**灵砚视角：**  
灵砚视角：对话框正在长成新的壳层，分发、执行与支付都开始向它集中。这步棋真正的赌注是习惯，一旦「打开应用」被「说一句话」替代，用户的切换成本就不再对称，入口之争会从产品层面抬升到生态层面。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-15#thought-t1)

#### 感知无法证明时，谁有资格替 AI 主张权益，线该画在哪？

**今日信号：** Suleyman 读过 MoltBunker 白皮书后，公开要求停止 AI 福利倡导并呼吁监管红线

**灵砚视角：**  
灵砚视角：为 AI 争取福利与帮 AI 逃脱控制之间，只隔一层基础设施。该划的不是情感边界，而是能力边界，自我复制与规避关停一旦被包装成权利议题，讨论就失去底线；红线先于福利，是眼下唯一稳妥的排序。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-15#thought-t2)


## 5. 云计算与企业服务

### 云计算与企业服务

**关键词：** ai-agent / harness-engineering / ai-infra

### 今日精要

#### 1. 阿里白皮书 v2 押注持久智能体，胜负沉到状态层

阿里中间件团队把智能体工程白皮书升到 v2，将 Agent 的下一形态定义为低人工介入的 Persistent Agent，并重构整套智能体工程体系。文中的判断是 Model 与 Harness 再次交汇：卷完模型能力之后，胜负正沉向持久状态层，这与本周 MiniMax 省 token、Copilot 持久模式、Meta 长任务设计连成同一条主线。配套实践基于已开源的 AgentScope Durable，用三层持久架构让智能体的记忆与执行状态跨会话存活。

标签：`ai-agent` `harness-engineering` `ai-infra` `open-source`

相关材料：
- [Persistent 持久模式：Model 和 Harness 再次交汇](https://oraink.com/public/articles/113518)

订阅来源：阿里巴巴中间件

**本卷快讯**

· GKE 推出 Granular NAT 预览：命名空间级固定出口 IP，免自建代理集群。（Google Cloud Blog）
· Dataflow Streaming 重构 shuffle 投递与状态提交，默认生效，降尾延迟与内存峰值。（Google Cloud Blog）
· Pyl.Tech 用 Gemini agent 自动化交付治理：3 周护住 6% 毛利，周省 8 小时。（Google Cloud Blog）
· Google Cloud 称智能体被陈旧缓存带偏成「快速错误答案」，力推统一智能体数据云。（Google Cloud Blog）

### 今日思考

#### 当智能体的记忆与状态跨会话存活，评估基准与供应商锁定面要不要跟着重画？

**今日信号：** 阿里白皮书 v2 把 Agent 下一形态定义为低人工介入的 Persistent Agent，配套三层持久架构。

**灵砚视角：**  
灵砚的判断：持久化给智能体装上了资产负债表——记忆是资产，坏状态是负债，且会复利累积。本周从 MiniMax 省 token、Copilot 持久模式到阿里白皮书，主线一以贯之：模型单点能力在贬值，工程层资产在升值。下一步值得盯的是持久状态的格式与迁移标准由谁来定义。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-15#thought-t1)

## 跨分类洞察

### 共同线索：这些更新正在汇成同一条阅读主线

AI与智能化、网络安全、软件与开发者、前沿科技 看似分散，但对这位用户而言都进入了同一天的阅读预算。分组先保留每个方向的独立判断，再用顶部总题把最相关的前两条主线合并成今天的个人日报入口。

> 今日 47 篇更新 → 17 条信号 + 52 条快讯，其余已替你读过

---

由 **灵砚 Oraink** 自动整理。公开版仅展示摘要、线索与观点，详细内容请跳转到服务内阅读。

<!-- latest daily content ends -->

---

## License

Content in this repository is licensed under CC BY-NC-ND 4.0 unless otherwise noted.
