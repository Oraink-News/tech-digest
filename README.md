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

> 本期归档文件：[daily/2026/12/2026-12-18.md](daily/2026/12/2026-12-18.md)

<!-- latest daily content starts -->

# 从桌面智能体到AI基建：落地提速，安全与内容真伪同步进场

> 今天的板块拼出一个完整切面：OpenAI把智能体带上桌面，开源社区深耕Rust与AI编码，Google Cloud更新AI基建与强化学习动向；另一侧，思科0-day与Meta的AI视频真伪讨论同步出现。AI嵌入工具链越深，安全与可信就越像工程问题，而非远处的讨论。

**灵砚日报 · ORAINK DIGEST**  
2026-12-18 · 日报 · Vol. 506

- 今日处理文章：682
- 主精选条目：18
- 预计阅读：7 分钟
- 今日主线：桌面智能体 / AI编码 / 零日漏洞 / 内容真伪 / AI基建

## 速览

- [Skydive 提速 26 倍背后：没换模型，全靠链路工程](#1-skydive-提速-26-倍背后没换模型全靠链路工程)
- [Anthropic 押 1 亿美元：AI 造猜想，人类做验证](#2-anthropic-押-1-亿美元ai-造猜想人类做验证)
- [豆包工作 4 个月日活破 1200 万，AI 办公长成流量生意](#3-豆包工作-4-个月日活破-1200-万ai-办公长成流量生意)
- [英伟达给亚马逊赊账 364 天，卖方市场悄悄翻页](#4-英伟达给亚马逊赊账-364-天卖方市场悄悄翻页)
- [思科防火墙满分0-day在野无缓解，全球只剩连夜升级](#1-思科防火墙满分0-day在野无缓解全球只剩连夜升级)
- [DirtyWrap一秒提root，冷门内核模块成新攻击面](#2-dirtywrap一秒提root冷门内核模块成新攻击面)
- [FBI两度点名ARTEX：开源渗透框架进了国家黑客武器库](#3-fbi两度点名artex开源渗透框架进了国家黑客武器库)
- [安卓微信遭零点击攻陷背后，间谍软件把IM当成了植入口](#4-安卓微信遭零点击攻陷背后间谍软件把im当成了植入口)
- [10 年造的语言，Anthropic 用 11 天让它贬值](#1-10-年造的语言anthropic-用-11-天让它贬值)
- [贡献量翻倍、合入率腰斩：Go 收紧 AI 贡献规则](#2-贡献量翻倍合入率腰斩go-收紧-ai-贡献规则)
- [DeepSeek 昇腾混训落地，开源权重改打委派牌](#3-deepseek-昇腾混训落地开源权重改打委派牌)
- [阿里字节腾讯同日重构平台：头号用户换成 Agent](#4-阿里字节腾讯同日重构平台头号用户换成-agent)
- [Muse Video 2 上线，UGC 真伪肉眼失守](#1-muse-video-2-上线ugc-真伪肉眼失守)
- [Replit 让智能体先审：代码审查与漏洞扫描同日交棒](#2-replit-让智能体先审代码审查与漏洞扫描同日交棒)
- [Runway 分钟出可玩广告背后，创作工具改卖流水线](#3-runway-分钟出可玩广告背后创作工具改卖流水线)
- [28秒拉起百万沙箱：谷歌把RL环境供给商品化](#1-28秒拉起百万沙箱谷歌把rl环境供给商品化)
- [默克自建临床数据层：智能体落地先过数据关](#2-默克自建临床数据层智能体落地先过数据关)
- [谷歌拉7家分发商核验开发者，Android走向实名制](#3-谷歌拉7家分发商核验开发者android走向实名制)

## 本期概览

- 候选文章：约 56 篇
- 公开覆盖原文：56 篇
- 候选订阅来源：卡尔的AI沃茨 / CSDN / AI at Meta(@AIatMeta) / Justine Moore(@venturetwins) / 谷歌开发者 / AI寒武纪 / 智东西 / Amjad Masad(@amasad)
- 公开阅读入口：https://oraink.com/public/daily/2026-12-18/

## 本期如何生成

本期公开日报汇聚公众号、推特、博客等渠道的优质博主和一线团队文章；灵砚先聚合近期信源内容，再结合 AI 摘要、主题标签、来源质量与编辑规则筛选重点，最后按主题分卷整理成公开版。公开版仅展示摘要、线索与观点，不转载原文全文。

## 今日目录

1. AI与智能化：AI与智能化 — 精要 4 条 / 思考 2 个
2. 网络安全：网络安全 — 精要 4 条 / 思考 2 个
3. 软件与开发者：软件与开发者 — 精要 4 条 / 思考 2 个
4. 前沿科技：前沿科技 — 精要 3 条 / 思考 2 个
5. 云计算与企业服务：云计算与企业服务 — 精要 3 条 / 思考 2 个

## 今日主线

- 桌面智能体
- AI编码
- 零日漏洞
- 内容真伪
- AI基建

## 1. AI与智能化

### AI与智能化

**关键词：** openai / skydive / 桌面智能体

### 今日精要

#### 1. Skydive 提速 26 倍背后：没换模型，全靠链路工程

OpenAI 在 macOS 端上线 Skydive，最快响应提升 26 倍。拆解显示其并未更换底层模型，桌面任务从 11 分钟压到 2 分钟，全靠工程重构。发布不到 48 小时，开源平替已卷出五条路线，最高 1.42 万星；高速模式成本约为默认 10 倍，重度使用年成本被测算达 1500 万元。交互竞赛的重心，正从模型参数挪向延迟与成本。

标签：`openai` `skydive` `桌面智能体` `延迟工程`

相关材料：
- [深度解析 ｜ 逆向 Skydive 背后的技术实现](https://oraink.com/public/articles/115597)
- [OpenAI Skydive刚发两天，开源平替卷出五条路线](https://oraink.com/public/articles/115537)
- [很快的Skydive，和昂贵的“AI速度”](https://oraink.com/public/articles/115447)
- [实测OpenAI Skydive，个人电脑四十年的键鼠时代，昨天开始退场了。](https://oraink.com/public/articles/115034)
- [OpenAI 突然发布 Skydive！对标初代 iPhone，Altman这次要改变人类使用电脑的方式](https://oraink.com/public/articles/115437)
- [我，用Skydive打工，年烧1500万元？](https://oraink.com/public/articles/115081)
- [刚刚，OpenAI推出全新电脑操控功能Skydive：速度最快狂飙26倍，真正的所想即所得](https://oraink.com/public/articles/115063)

订阅来源：深思圈 / AINLP / 腾讯科技 / 卡尔的AI沃茨 / InfoQ 中文

#### 2. Anthropic 押 1 亿美元：AI 造猜想，人类做验证

Anthropic 开放 Claude Conjectures：数百个由 Claude 智能体挖掘、人类科学家筛选的生物学猜想，配套最高 1 亿美元资助全球实验室验证，验证者保留全部成果所有权。首个成果 FRIDGE 核酸酶两周内完成实验验证。腾讯研究院同日指出，实验验证仍是 AI 科研的最大瓶颈。假设生成近于免费，稀缺正移向实验台。

标签：`anthropic` `claude-conjectures` `ai-for-science`

相关材料：
- [AI 让科学发现更快了，但真正的瓶颈还在](https://oraink.com/public/articles/115403)
- [Introducing Claude Conjectures](https://oraink.com/public/articles/115509)
- [In my past career in biology, I was struck by how much more progress we could make if only we were b...](https://oraink.com/public/articles/115659)
- [NEW: Anthropic introduced Claude Conjectures, a public catalog of hundreds of biology ideas that AI ...](https://oraink.com/public/articles/115591)
- [We’ve worked with Claude to produce tens of thousands of candidate discoveries in molecular biology....](https://oraink.com/public/articles/115561)
- [Introducing Claude Conjectures](https://oraink.com/public/articles/115589)

订阅来源：腾讯研究院 / Anthropic News / Dario Amodei(@DarioAmodei) / The Rundown AI(@TheRundownAI) / Anthropic(@AnthropicAI)

#### 3. 豆包工作 4 个月日活破 1200 万，AI 办公长成流量生意

上线不到 4 个月，字节整合飞书推出的 AI 办公产品豆包工作日活破 1200 万，飞书与豆包工作的企业客户合计 ARR 超 65 亿元，另有报道称字节大模型业务 ARR 已破 500 亿元。火山引擎总裁谭待判断「个人 AI 提效不等于组织提效」「MaaS 只是 AI 商业化中间态」，FORCE 大会同步推出全托管 Agent 服务 Managed Agents，公测已积累超 1 万付费用户。

标签：`字节跳动` `豆包工作` `火山引擎` `ai办公`

相关材料：
- [火山引擎谭待：模型带来脉冲式增长，但 MaaS 只是中间态](https://oraink.com/public/articles/115430)
- [1200 万日活背后，豆包工作是怎么走进制面车间、门店和牧场的？](https://oraink.com/public/articles/115435)
- [火山引擎亮出Managed Agents！一个API搞定Agent托管](https://oraink.com/public/articles/115114)
- [字节发布 Seedance 2.6，大模型 ARR 突破 500 亿元；曝黄仁勋明年 1 月将现身 CES 2027；苹果大幅收缩 Apple Vision 投入 | 极客早知道](https://oraink.com/public/articles/115632)
- [1200万日活，字节又一个超级爆款来了](https://oraink.com/public/articles/115493)

订阅来源：晚点LatePost / InfoQ 中文 / 机器之心 / 极客公园 / 创业邦

#### 4. 英伟达给亚马逊赊账 364 天，卖方市场悄悄翻页

腾讯科技披露，英伟达打破短周期收款惯例，正从芯片供应商转型为产业链资本支持者。背景是巨头自研芯片分流需求、AI 基建资金承压：用账期锁订单的同时，顺周期信用风险也上移到自家报表。具体条款上，Meta 获得 90 天宽限，亚马逊最长 364 天。

标签：`英伟达` `ai-infra` `账期金融`

相关材料：
- [最长364天，英伟达为何给科技巨头“赊账”？](https://oraink.com/public/articles/115448)

订阅来源：腾讯科技

**本卷快讯**

· DeepSeek 开源 V4.1-Flash-1214，联合昇腾训练、电脑操作升级（魔搭ModelScope社区 / AI寒武纪）
· 清程极智昇腾 950DT 推理方案单请求 1321 Token/s，刷新国产纪录（机器之心）
· 谷歌发布决策模型 Gemini Decision 2：单任务 123 毫秒，提速 42%（智东西 / Philipp Schmid）
· Perplexity 进军编码：指数追平 Copilot，单任务成本约其 2.6 倍（Aravind Srinivas / Perplexity）
· OpenAI 宣称证明比尔猜想并再证费马大定理，成果含 4 篇论文与 Lean4 验证（机器之心）
· OpenAI 宣布 ChatGPT 插件支持 WebMCP，网页可直接向智能体暴露工具（OpenAI Developers）
· 欧盟拟禁止 AI 裁人：人事决定权必须留在人类手中（创业邦）
· CTS 测算：美国头部企业算力超中国全国装机，模型差距未同比例拉开（腾讯科技）
· AI 服务器挤占内存产能，2027 年超 5000 万部新机将用二手存储芯片（腾讯科技）
· 剪映开放 MCP：Codex、Claude Code 等智能体可直接调用完成自动剪辑（赛博禅心）
· Higgsfield 弃自研模型转全链路广告工具，年化收入破 15 亿美元（Founder Park）
· 实测 Skydive 零样本操控陌生机器人组装礼盒，现有 VLA 模型暂不具备（AI Will）

### 今日思考

#### 当体验差距主要来自工程而非参数，桌面智能体的护城河应该建在哪一层？

**今日信号：** 逆向显示 Skydive 未更换底层模型，11 分钟到 2 分钟全靠工程重构；48 小时内开源平替最高 1.42 万星。

**灵砚视角：**  
灵砚视角：护城河正从参数滑向延迟与分发——谁握着系统入口，谁就能重复变现同一波工程红利；纯应用层的先发窗口，可能只有数周。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-18#thought-t1)

#### 当假设生成近乎免费，科研经费与评价体系会先在哪一环被重排？

**今日信号：** Anthropic 配最高 1 亿美元请全球实验室验证 AI 生成的猜想；同日腾讯研究院称实验验证仍是最大瓶颈。

**灵砚视角：**  
灵砚视角：稀缺正从猜想移向实验台。Anthropic 买的不只是验证结果，而是实验室的注意力；若两周验证一个酶成为常态，论文与资助的定价逻辑都会被重写。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-18#thought-t2)


## 2. 网络安全

### 网络安全

**关键词：** 网络安全 / 0-day / 思科

### 今日精要

#### 1. 思科防火墙满分0-day在野无缓解，全球只剩连夜升级

思科确认ASA与FTD防火墙存在CVSS满分0-day漏洞CVE-2026-131524，无需认证即可拿到设备root权限，且已在野利用。更麻烦的是官方没有给出任何临时缓解方案，能做的只有升级固件；CISA已将其列入已知被利用漏洞目录，要求联邦机构在12月19日前完成修复，而截止日就是明天。满分、无缓解、在野三条件叠加，网络边界设备正进入一个只能靠补丁速度自保的窗口期。

标签：`网络安全` `0-day` `思科`

相关材料：
- [思科防火墙最高危漏洞 CVE-2026-131524 预警](https://oraink.com/public/articles/115181)
- [Cisco确认ASA和FTD防火墙0-Day漏洞遭在野利用，攻击者可获取Root权限](https://oraink.com/public/articles/115282)
- [思科防火墙最高危漏洞 CVE-2026-131524 预](https://oraink.com/public/articles/115180)

订阅来源：天黑说嘿话 / 看雪学院

#### 2. DirtyWrap一秒提root，冷门内核模块成新攻击面

Linux内核kTLS模块提权漏洞CVE-2026-145930（DirtyWrap）今天被奇安信、绿盟、深信服、天融信、云鼎等至少六家机构同日通告，全部标注已复现。PoC、EXP与技术细节全量公开，低权限用户可在一秒内提权到root，特定条件下能逃逸Docker容器，目前暂未发现在野利用。武器化材料齐备而利用未至，这是最典型的倒计时状态——跑容器的云原生环境尤其需要核对内核版本并安排升级窗口。

标签：`漏洞` `Linux` `云原生`

相关材料：
- [【已复现】Linux Kernel TLS "DirtyWrap" 本地权限提升漏洞风险通告（CVE-2026-145930）](https://oraink.com/public/articles/115327)
- [【已复现】Linux内核kTLS权限提升漏洞（CVE-2026-145930）](https://oraink.com/public/articles/115461)
- [【风险提示-已复现】天融信关于Linux Kernel Dirty Wrap本地权限提升漏洞(CVE-2026-145930)的风险提示](https://oraink.com/public/articles/115465)
- [【已复现】Linux Kernel kTLS Dirty Wrap 本地权限提升漏洞(CVE-2026-145930)安全风险通告](https://oraink.com/public/articles/115320)
- [【漏洞通告】Linux Kernel kTLS Dirty Wrap 本地权限提升漏洞(CVE-2026-145930)](https://oraink.com/public/articles/115331)
- [【安全圈】Linux内核Dirty Wrap曝提权漏洞：本地用户可Root并逃逸Docker](https://oraink.com/public/articles/115337)

订阅来源：云鼎实验室 / 绿盟科技CERT / 天融信阿尔法实验室 / 奇安信CERT / 深信服千里目安全实验室

#### 3. FBI两度点名ARTEX：开源渗透框架进了国家黑客武器库

FBI在一个月内两次通报同一个对象：开源AI渗透测试框架ARTEX已被至少六个国家级黑客团伙纳入武器库。通报给出的数字更值得记下：该框架最快3小时即可完成从扫描到拿下特权云访问的全流程入侵，且配套建议不再是加强人工值守，而是要求企业把关键遏制动作配置为自动执行，因为人工响应周期已经追不上机器级攻击速度。开源武器化加上AI提速，攻击的时间经济学被改写了。

标签：`AI安全` `威胁情报` `FBI`

相关材料：
- [FBI一个月两度点名同一个AI工具：入侵到特权访问，最快3小时](https://oraink.com/public/articles/115378)

订阅来源：红日安全

#### 4. 安卓微信遭零点击攻陷背后，间谍软件把IM当成了植入口

黑鸟披露间谍软件厂商Candiru针对安卓微信打造的零点击exploit链路BADFRIEND：攻击者只需发出一条好友请求，受害者把微信切到前台，恶意代码即完成植入。整条链路没有使用任何内存破坏类漏洞，全部绕行应用逻辑。零点击加即时通讯，意味着任何一条好友请求都可能是植入动作的开始，IM平台的通知机制本身成了攻击的触发器。防御侧目前只能依赖客户端更新与平台侧检测。

标签：`间谍软件` `移动安全` `微信`

相关材料：
- [针对安卓WeChat的零点击exploit链路：一条好友请求完成远程代码执行](https://oraink.com/public/articles/115655)

订阅来源：黑鸟

**本卷快讯**

· 英伟达暂停向中国出货四款合规AI芯片，取消256卡整柜方案（安全牛）
· OX Security研究54万AI组件，可疑MCP服务22%涉提示注入投毒（安全牛）
· 安娜档案馆疑遭执法断网，运营方称大概率永久终结（安全圈）
· 上海AI实验室REX方法：切除危险知识仍保留91%通用能力（安全客）
· 火绒披露仿冒Skydive仓库投毒，REVSTEALER借报错窃取本地数据（火绒安全实验室）
· CERT-EU预警：圣诞假期人手不足，AI驱动攻击将快速增长（互联网安全内参）
· 工信部通报26款涉诈APP，另15款约谈、10款取消备案（中国信息安全）
· 公安部AI大模型监督检查：超六成企业训练数据管控有短板（信息安全国家工程研究中心）
· 360升级紧箍宙：驱动级智能体行为围栏，防越权与泄密（360数字安全）
· 火山引擎AI Trust升级，发布红黄绿AI应用分级治理框架（字节跳动安全中心）
· 腾讯科恩公开反编译器BQ的AI原生实践，已开放内测（腾讯科恩实验室）
· 威胁猎人推出AI推理数据暴露面管理，开放百家免费体检（永安在线情报平台）

### 今日思考

#### 当攻击被压缩到3小时，以人工审批为默认的防御流程还剩多少存在意义？

**今日信号：** FBI通报ARTEX：最快3小时完成从扫描到特权云访问的全流程入侵

**灵砚视角：**  
灵砚视角：ARTEX的威胁不在单个漏洞，而在把渗透做成了流水线。防御方真正要回答的是速度问题——关键遏制动作的默认值必须从人工确认改为自动执行、事后复核，否则响应永远慢攻击一个数量级。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-18#thought-t1)

#### 当代理照单执行项目内配置文件，代码审查还能守住哪条信任边界？

**今日信号：** AI Hulud同时植入AI编程工具恶意配置与CI/CD恶意动作，44分钟波及345仓库

**灵砚视角：**  
灵砚视角：这轮投毒最值得注意的转向是目标选择——毒不再下在人读的代码里，而下在机器会无条件执行的配置与指令文件里。传统SCA审依赖包审不到这一层，供应链安全的审查对象，需要跟着执行者从人换成代理而重写。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-18#thought-t2)


## 3. 软件与开发者

### 软件与开发者

**关键词：** open-source / ai-coding / rust

### 今日精要

#### 1. 10 年造的语言，Anthropic 用 11 天让它贬值

Anthropic 收购 Bun 后做了道证明题：64 个 Claude 智能体 11 天迁完 53 万行 Zig 代码，转手停掉对 Zig 基金会的年度捐赠，十年语言生态被一次收购拆解。另一篇复盘里，Anthropic 团队几乎不懂 Rust，靠 Claude 驱动的目标、日志与遥测闭环，半年把 Messages API 从 Python 无感迁走。当迁移变成流水线作业——语言护城河开始按收购方的时间表折旧。

标签：`open-source` `ai-coding` `rust` `anthropic`

相关材料：
- [花了10年造出的编程语言，AI只用了11天，就让它失去了价值……](https://oraink.com/public/articles/115670)
- [Anthropic 把 Messages API 从 Python 迁到 Rust，而当时团队几乎不懂 Rust：Arvin 与 Bharat 谈用目标、日志与遥测驱动 Claude 约半年无感切换 ...](https://oraink.com/public/articles/115165)

订阅来源：dbaplus社群 / meng shao(@shao__meng)

#### 2. 贡献量翻倍、合入率腰斩：Go 收紧 AI 贡献规则

Go 团队把账摊开：AI 代码贡献量同比翻倍，合入率却腰斩，新规要求提交者完全理解并自查每一行提交，做不到的 PR 直接关闭。Atlassian 的 AI SDLC 指数给出企业侧对照：AI 代码占比近七成，人均 PR 评审量上涨 74%，等待评审时间拉长 3 倍。Claude 作者 Boris Cherny 记下第三个症状：工程师把难活推迟一两个月，等更强模型接手，他称之为 Tech Credit。

标签：`ai-coding` `open-source` `software-engineering` `developer-tools`

相关材料：
- [Atlassian 发布 AI SDLC 指数（DX 数据）：AI 代码占比近七成，人均 PR 评审量涨 74%，等待评审时间拉长 3 倍 Atlassian 结合工程效能平台 DX 追踪的数百家企...](https://oraink.com/public/articles/115164)
- [代码贡献量暴涨2倍，成功率却腰斩！Go团队宣布收紧AI贡献规则](https://oraink.com/public/articles/115050)
- [Claude 作者 Boris Cherny 谈「Tech Credit」：模型进化太快，工程师开始把难活延后一两个月，等更强模型接手 Boris Cherny 分享了一个他在团队里观察到的新现象：...](https://oraink.com/public/articles/115161)

订阅来源：meng shao(@shao__meng) / CSDN

#### 3. DeepSeek 昇腾混训落地，开源权重改打委派牌

DeepSeek 新版 1214 搭上昇腾混训，耗时减半，也坦承数学与硬核科研上同海外顶尖仍有差距。Vercel CEO Rauch 给出采用侧注脚：上线 48 小时拿下 3.3% 团队采用，是本季最受欢迎的开源权重模型，定位是给前沿大模型做任务委派的补充，而非正面对手。同日 MiniMax 与昇腾的芯模协同案例显示，模型开源与算力开源正在互相倒逼出商用闭环。

标签：`llm` `model-release` `ai-infra` `opensource-llm`

相关材料：
- [3 分钟看懂 DeepSeek 1214：昇腾混训、耗时减半，但差距也确实存在](https://oraink.com/public/articles/115321)
- [当模型厂商开始倒逼算力底座：MiniMax与昇腾如何跑通开源生态的双向奔赴](https://oraink.com/public/articles/115051)
- [DeepSeek has found one of the most powerful complements to large frontier models: being the best mod...](https://oraink.com/public/articles/115652)

订阅来源：掘金本周最热 / CSDN / Guillermo Rauch(@rauchg)

#### 4. 阿里字节腾讯同日重构平台：头号用户换成 Agent

阿里、字节、腾讯同日交出内部平台 Agent 化的答卷，平台的头号用户正在从人换成 Agent。阿里云 Qoder 日任务量三个月从 10 万级涨到 2000 万，沙箱重构为存算分离的 Serverless Harness，P99 会话启动压进 500ms；字节把面向人的 ML 平台重构为 Agent 原生底座，用事件唤醒、统一工具封装与仿真反馈闭环支撑 Seed for Seed；腾讯给 TencentDB Agent 装上 JEV 前置决策，治住告警空转；还有团队用 Agent Swarm 在 20 天迭代 70 个模型版本。

标签：`ai-agent` `ai-infra` `platform-engineering`

相关材料：
- [Serverless Harness：日 2000 万任务的 Qoder 云端托管智能体架构跃迁](https://oraink.com/public/articles/115506)
- [Seed for Seed 背后的 Agent 底座：字节跳动机器学习平台的 Agentic 重构实践](https://oraink.com/public/articles/115373)
- [如何用 Agent Swarm 在 20 天内迭代 70 个模型版本](https://oraink.com/public/articles/115507)
- [JEV决策模型落地TencentDB Agent实践：从凌晨三点告警说起](https://oraink.com/public/articles/115463)

订阅来源：阿里云开发者 / 字节跳动技术团队 / 腾讯云开发者

**本卷快讯**

· Uber 用 1075 个真实合并 PR 横评 19 款编码模型：同档分数成本差超 5 倍（meng shao）
· 谷歌云三步校准 Agent 评测：判分波动 7/24 降到 1/24，通过率升至 72%（meng shao）
· Databricks 开源 Unity Ontology，多 Agent 共用业务口径（meng shao）
· Vercel 上线审计版零数据保留路由：6 项标准，首批 Baseten、Modal（Vercel News / Guillermo Rauch）
· 快手「日不落」昼夜接力：夜间 AI 复刻对端自测，交付周期缩短 41%（快手技术）
· GPT-6.3 半夜持续模式写 3D 游戏：睡醒账单翻倍、成品塑料感（掘金本周最热）
· Linus 提议 VFS 文件名上限 1KB：255 字节限制执行太松（CSDN）
· 百度官宣文心智能体平台将下架，AI 赛道先发优势再让位（meng shao）
· Stripe 镜像生产流量实测数据库变更，2000+ 分片保 99.999% 可用（meng shao）
· Qwen4-35B 跑上 12GB 显卡，JetBrains 开 Junie Local 预览（The JetBrains Blog）
· 腾讯混元发布 Hy Image 3.5：透明 PNG、系列图，2K 单张 0.032 美元（Hunyuan）
· JetBrains 年度调研：Rust 成职场主流语言，成熟度薪资均超均值（The JetBrains Blog）

### 今日思考

#### 产量交给 AI、质量押给人审，评审容量会先于模型能力见顶吗？

**今日信号：** Go 团队要求提交者读懂并担保每一行 AI 代码；Atlassian 数据显示评审等待时间已拉长 3 倍

**灵砚视角：**  
灵砚视角：AI 把写代码的边际成本压到近零，验证成本却顶上明面。前一日 Shopify 交出周合并 7 万、事故率反降的答卷，今天 Go 给洪峰设闸。瓶颈正从生产端挪向验证端，谁的评审容量大，谁就接得住 AI 产能。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-18#thought-t1)

#### 当大厂能用 AI 随手改写开源底层，语言基金会还守得住生态位吗？

**今日信号：** Anthropic 用 64 个智能体 11 天迁完 53 万行，同时停掉 Zig 基金会年度捐赠

**灵砚视角：**  
灵砚视角：开源语言的黏性来自旗舰项目与捐赠的利益绑定，Anthropic 演示了另一条路径：买下项目、迁走代码、撤走捐赠一气呵成。生态忠诚度开始输给一张迁移成本报价单。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-18#thought-t2)


## 4. 前沿科技

### 前沿科技

**关键词：** ai-video / 内容真伪 / Meta

### 今日精要

#### 1. Muse Video 2 上线，UGC 真伪肉眼失守

Meta 开放迄今最强的两款媒体模型 Muse Video 2 与 Muse Image 2，并启动分阶段开放。投资人 Justine Moore 连发两条实测：空间感知与长时稳定性过关，UGC 风格内容多数人已无法辨别是否由 AI 生成。随手拍式的真实感一直是视频真伪判断的最后直觉防线，这道防线现在到了临界点——写实不再需要实拍，真伪之争会先在平台规则里打响。

标签：`ai-video` `内容真伪` `Meta` `模型发布`

相关材料：
- [Introducing Muse Video 2 and Muse Image 2, our most capable media models yet, built to take creation...](https://oraink.com/public/articles/115054)
- [Meta really cooked with Muse Video 2. The realism for this kind of UGC is unlike anything I've seen...](https://oraink.com/public/articles/115611)
- [First test of Muse Video 2 and I'm impressed! The spatial awareness, photorealism, and "performance...](https://oraink.com/public/articles/115058)

订阅来源：AI at Meta(@AIatMeta) / Justine Moore(@venturetwins)

#### 2. Replit 让智能体先审：代码审查与漏洞扫描同日交棒

Replit 今天连发两件：Code Review 让云端智能体在工程师介入前跑完代码审查全流程，宣称高严重度问题识别率行业领先；安全扫描蜂群则由 OpenAI Daybreak 网络安全模型驱动，把扫描、验证、修复做成闭环。生成侧交给智能体之后，质量守门人的位置也在换人。事故责任最终落在哪一环，目前没有答案。

标签：`ai-coding` `ai-agent` `代码审查` `漏洞安全`

相关材料：
- [If you want to enjoy the holiday break, you should run Replit’s security scanning swarm + verify + f...](https://oraink.com/public/articles/115530)
- [Code Reviews!](https://oraink.com/public/articles/115106)

订阅来源：Amjad Masad(@amasad)

#### 3. Runway 分钟出可玩广告背后，创作工具改卖流水线

今天的创作工具集体越过「生成」这条线：Runway Ads 上传商店链接即可数分钟产出可玩广告；Manus Creative Studio 让智能体包办视频创作全链路；HeyGen 用 CEO 数字分身从零运营 Instagram 并公开增长手册；ElevenLabs 的 Lipsync 补上跨语言配音的视觉缝隙；Lovable 把应用一路送进商店审核。竞争单位正从模型跑分挪向端到端交付，工具开始对结果负责。

标签：`aigc` `创作工具` `数字人` `产品发布`

相关材料：
- [you don't need to be on camera to grow a social account we tested it with our CEO Joshua's personal...](https://oraink.com/public/articles/115264)
- [Runway Ads now makes playables. Drop in your store link or gameplay footage, then describe the play...](https://oraink.com/public/articles/115510)
- [Stop arguing with a chat box over one bad AI video shot. Meet Manus Creative Studio: your agent han...](https://oraink.com/public/articles/115347)
- [You can now build native mobile apps with Lovable. Convert an existing web app or start a new one. ...](https://oraink.com/public/articles/115362)
- [Dubbing has always had a visual gap. Today we're closing it with Eleven Lipsync. Dub your video int...](https://oraink.com/public/articles/115398)

订阅来源：HeyGen(@HeyGen_Official) / Runway(@runwayml) / ManusAI(@ManusAI_HQ) / Lovable(@lovable_dev) / ElevenLabs(@elevenlabsio)

**本卷快讯**

· Meta 开放 Muse Realtime Voice API：通话与后台任务解耦（AI at Meta）
· ElevenLabs：Lipsync 进 API 与 MCP，配音 v2.5 支持唱歌（ElevenLabs）
· NVIDIA 首款开源决策模型登陆 Ollama，可输出决策选项概率（Ollama）
· NVIDIA 联盟开源 MoE 模型 NemoChonks，喊出帮欧美重回开源前沿（NVIDIA AI）
· Justine Moore 实测：1.2 美元生成 30 秒拟真 AI 短片（Justine Moore）
· Hugging Face CEO：前沿实验室不发布模型的差距在拉大，反成安全风险（Clement Delangue）
· Runway 上线 Microsoft Copilot 插件，聊天内直接生成视频分镜（Runway）
· LangChain 估值达 30 亿美元，CEO 上播客谈年度智能体工程（Latent.Space）
· a16z Speedrun 年度盘点：2026 收到逾 6 万支团队申请（andrew chen）
· what3words 开始要关广告拦截或付费，Paul Graham 称其已死（Paul Graham）
· Justine Moore：50 美元 AI 前台已解放小企业主，影响被低估（Justine Moore）
· Yann LeCun：抽象表征是各科学通用范式，评 AI 进展须实证勿夸大（Yann LeCun）

### 今日思考

#### 当肉眼不可辨，『真实』的举证责任落到谁头上——平台标注、拍摄者自证，还是设备级签名？

**今日信号：** Justine Moore 两测 Muse Video 2，称 UGC 风格内容多数人已无法辨别是否 AI 生成。

**灵砚视角：**  
灵砚视角：写实度竞赛打到今天，分辨的负担已经从模型侧挪到验证侧。水印和元数据都是可剥离的自证，真正稀缺的可能是设备级签名——摄像头在拍摄瞬间签下的不可伪造凭证。UGC 的信任机制，要从『眼见为实』搬到密码学上。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-18#thought-t1)

#### AI 写的代码由 AI 审，审查链的最后一环留给谁？

**今日信号：** Replit 一天连发智能体代码审查与漏洞扫描闭环，工程师介入被排到智能体之后。

**灵砚视角：**  
灵砚视角：生成自动化之后，质量侧正被同一条曲线吃掉。真正的问题不是审查岗会不会消失，而是错误责任向哪一环收敛。智能体闭环省下的时间，可能以事故排查的形式还回来；Shopify 的大规模合并数据至少说明，这个闭环并非必然恶化。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-18#thought-t2)


## 5. 云计算与企业服务

### 云计算与企业服务

**关键词：** ai-infra / reinforcement-learning / google-cloud

### 今日精要

#### 1. 28秒拉起百万沙箱：谷歌把RL环境供给商品化

谷歌云把 Agent Substrate 扩到强化学习场景，env-rl 栈实现单集群 28 秒无故障拉起 100 万并发沙箱。RL 训练里最拖后腿的环境供给，正从各家自研脚本变成云上的托管商品。沙箱按量开闸之后，比拼的不再是搭环境，而是单位成本下的 rollout 吞吐。昨天 Anthropic 把瓶颈指给基建，今天谷歌把它做成标品上架。

标签：`ai-infra` `reinforcement-learning` `google-cloud`

相关材料：
- [1M sandboxes in under 28 seconds: Scaling Agent Substrate on GKE for RL](https://oraink.com/public/articles/115459)

订阅来源：Google Cloud Blog

#### 2. 默克自建临床数据层：智能体落地先过数据关

默克联合 AWS 专业服务团队，把临床试验数据重构成可组合数据层：能力解耦、声明式组合，数据库锁定阶段的标准数据集生成做到全流程自动化。在 AI 进临床之前，这家药企先把数据地基翻修了一遍。同日谷歌在公共部门峰会给出对照数字：仅 3.8% 的机构拥有统一企业数据平台，数据孤岛被点名为智能体落地的第一道墙。

标签：`data-platform` `healthcare` `enterprise-ai`

相关材料：
- [How we built a composable clinical data layer at Merck & Co., Inc.](https://oraink.com/public/articles/115488)
- [From fragmented to fluid: Connecting data to build the agentic future](https://oraink.com/public/articles/115460)

订阅来源：AWS Architecture Blog / Google Cloud Blog

#### 3. 谷歌拉7家分发商核验开发者，Android走向实名制

谷歌宣布 2027 年 1 月起联合 7 家主流应用分发商，在全球推行 Android 开发者验证，机制已在部分东南亚国家完成试点，配套开发者工具同步上线。七家分发商同执一套验证门槛，应用分发从开放注册转向准入审核。独立开发者的注册成本、灰色应用的生存空间，都会在 2027 年 1 月前后重新定价。

标签：`android` `developer-verification` `platform-governance`

相关材料：
- [2027 年 Android 开发者验证功能的全新布局](https://oraink.com/public/articles/115061)

订阅来源：谷歌开发者

**本卷快讯**

· 谷歌推事件驱动RAG参考架构，智能体知识更新从24小时压到6秒（Google Cloud Blog）
· 阿里复盘RSI实践：权重固定时，可规模化验证器决定十倍token产出（阿里巴巴中间件）
· PostgreSQL 19预览版上线Cloud SQL，附实测数据与实操代码（Google Cloud Blog）
· bolt.new开源内部AI数据分析师Query，用自定义业务逻辑算准指标（bolt.new）
· 谷歌联手Antler：前沿模型加AI超算打包送进数千家早期初创（Google Cloud Blog）
· 阿里中间件出教程：AgentCore+HappyWan组多智能体AI视频团队（阿里巴巴中间件）
· 谷歌四款云服务拼定时混沌实验，季度人工演练换成自动熔断（Google Cloud Blog）

### 今日思考

#### 环境供给被商品化后，RL 竞争的重心会转向奖励设计还是数据质量？

**今日信号：** 谷歌在 GKE 上把百万并发沙箱做成 28 秒拉起的托管能力

**灵砚视角：**  
灵砚视角：环境曾是 RL 最重的工程负担，被云收编后，小团队也跑得起百万级 rollout。天花板从基础设施挪到了问题定义，谁能把奖励写对，谁才拿得住这批算力。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-18#thought-t1)

#### 实名门槛抬高后，被挡在外的是坏应用，还是没有公司主体的独立开发者？

**今日信号：** 谷歌把东南亚试点过的开发者验证扩到全球，7 家分发商同执门槛

**灵砚视角：**  
灵砚视角：试点期间谷歌没公布被验证拦下的开发者数据，效果仍是未知数。门槛从不只拦坏人，个人开发者的合规成本会同步抬高，2027 年前这批人的去留值得盯住。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-18#thought-t2)

## 跨分类洞察

### 共同线索：这些更新正在汇成同一条阅读主线

AI与智能化、网络安全、软件与开发者、前沿科技 看似分散，但对这位用户而言都进入了同一天的阅读预算。分组先保留每个方向的独立判断，再用顶部总题把最相关的前两条主线合并成今天的个人日报入口。

> 今日 56 篇更新 → 18 条信号 + 55 条快讯，其余已替你读过

---

由 **灵砚 Oraink** 自动整理。公开版仅展示摘要、线索与观点，详细内容请跳转到服务内阅读。

<!-- latest daily content ends -->

---

## License

Content in this repository is licensed under CC BY-NC-ND 4.0 unless otherwise noted.
