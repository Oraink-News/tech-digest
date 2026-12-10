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

> 本期归档文件：[daily/2026/12/2026-12-10.md](daily/2026/12/2026-12-10.md)

<!-- latest daily content starts -->

# 智能体把开源模型送上生产线，加州 SB 11 同步为 AI 立规矩

> 今天的关键在于智能体的位置：它同时出现在 OpenRouter 的 token 经济里、开源模型的生产化进程中，也在 Google Cloud 借 MCP 的云上接入里——从概念到基础设施的路径正在成形。而加州 SB 11 推进 AI 立法、微软补丁日遇上 NemesIIS 的 RCE，说明应用跑得越快，规则与底座越需要同步。

**灵砚日报 · ORAINK DIGEST**  
2026-12-10 · 日报 · Vol. 492

- 今日处理文章：596
- 主精选条目：19
- 预计阅读：7 分钟
- 今日主线：智能体 / AI监管 / 开源模型 / 补丁日

## 速览

- [OpenRouter 年报：八成 token 易主](#1-openrouter-年报八成-token-易主)
- [字节 CEO 挂帅大模型，全公司按一台模型重排](#2-字节-ceo-挂帅大模型全公司按一台模型重排)
- [账单差 5 倍：编程智能体烧钱，harness 说了算](#3-账单差-5-倍编程智能体烧钱harness-说了算)
- [谷歌免费开放修图，Ideogram 直接开源权重](#4-谷歌免费开放修图ideogram-直接开源权重)
- [微软补丁日刷新纪录：NemesIIS 无认证 RCE 在野](#1-微软补丁日刷新纪录nemesiis-无认证-rce-在野)
- [OpenAI 测出在用密码弱点：后量子迁移进入倒计时](#2-openai-测出在用密码弱点后量子迁移进入倒计时)
- [下架 ARTEX 反长出 7596 个分身：封禁思路破产](#3-下架-artex-反长出-7596-个分身封禁思路破产)
- [531 个域名钓上编程智能体背后，仓库钥匙变泄露通道](#4-531-个域名钓上编程智能体背后仓库钥匙变泄露通道)
- [开源吃下62%生产token，闭源护城河加速收窄](#1-开源吃下62生产token闭源护城河加速收窄)
- [Shopify 90天重写渲染器：重写不再是禁区](#2-shopify-90天重写渲染器重写不再是禁区)
- [Git被弃用背后：Agent高并发冲垮分布式](#3-git被弃用背后agent高并发冲垮分布式)
- [AI提交放量、评审停在1-2人：开源出现维护剪刀差](#4-ai提交放量评审停在1-2人开源出现维护剪刀差)
- [Leike 背书加州三法案，Clem 警告监管俘获](#1-leike-背书加州三法案clem-警告监管俘获)
- [Oracle 跌逾三分之二，AI 资本开支进入还账期](#2-oracle-跌逾三分之二ai-资本开支进入还账期)
- [Notion 迎智能体进驻：办公软件转做宿主平台](#3-notion-迎智能体进驻办公软件转做宿主平台)
- [NASA 48 小时开放数据背后，天文学拆掉数据特权](#4-nasa-48-小时开放数据背后天文学拆掉数据特权)
- [翻倍次日：谷歌把 Gemini 智能体开给所有企业](#1-翻倍次日谷歌把-gemini-智能体开给所有企业)
- [绝味研发换轨 AI 持续交付，修复周期缩短四成](#2-绝味研发换轨-ai-持续交付修复周期缩短四成)
- [GenAI.mil 满一年：国防智能体跑出商业节奏](#3-genaimil-满一年国防智能体跑出商业节奏)

## 本期概览

- 候选文章：约 56 篇
- 公开覆盖原文：56 篇
- 候选订阅来源：Mustafa Suleyman(@mustafasuleyman) / Akshay Kothari(@akothari) / 小众软件 / lmarena.ai(@lmarena_ai) / meng shao(@shao__meng) / 极客公园 / 安全客 / 创业邦
- 公开阅读入口：https://oraink.com/public/daily/2026-12-10/

## 本期如何生成

本期公开日报汇聚公众号、推特、博客等渠道的优质博主和一线团队文章；灵砚先聚合近期信源内容，再结合 AI 摘要、主题标签、来源质量与编辑规则筛选重点，最后按主题分卷整理成公开版。公开版仅展示摘要、线索与观点，不转载原文全文。

## 今日目录

1. AI与智能化：AI与智能化 — 精要 4 条 / 思考 2 个
2. 网络安全：网络安全 — 精要 4 条 / 思考 2 个
3. 软件与开发者：软件与开发者 — 精要 4 条 / 思考 2 个
4. 前沿科技：前沿科技 — 精要 4 条 / 思考 2 个
5. 云计算与企业服务：云计算与企业服务 — 精要 3 条 / 思考 2 个

## 今日主线

- 智能体
- AI监管
- 开源模型
- 补丁日

## 1. AI与智能化

### AI与智能化

**关键词：** OpenRouter / Agent / token 经济

### 今日精要

#### 1. OpenRouter 年报：八成 token 易主

OpenRouter 年度报告披露：2026 年平台消耗 3130 万亿 token，Agent 调用占比从约两成涨到近八成，token 均价一年下跌 84%，开源模型靠中国厂商赢下用量、闭源模型赢走营收。乌鸦智能说据此拆出 8 个反常识真相，多篇解读同指一点：用 AI 最多的已经不再是人类。当调用主体换成 Agent，平台侧每一次路由与定价的变动，都会直接改写应用层的成本结构。

标签：`OpenRouter` `Agent` `token 经济` `行业数据`

相关材料：
- [从3130万亿Token真实消耗，看懂AI行业8个残酷真相](https://oraink.com/public/articles/111372)
- [OpenRouter 发布 2026 AI 年度报告： 一年 3130 万亿 token年 用 AI 最多的，已经不是人了 2026 年，AI 是怎么被用掉的？ 三句话带走： ① 按 toke...](https://oraink.com/public/articles/111457)
- [完整报告： OpenRouter 发布 2026 AI 年度报告：一年 3130 万亿 token，Agent 占比从两成飙到近八成https://t.co/kxLLdXKuSr](https://oraink.com/public/articles/111456)

订阅来源：乌鸦智能说 / 小互(@imxiaohu)

#### 2. 字节 CEO 挂帅大模型，全公司按一台模型重排

12 月 8 日，字节跳动启动近年最大规模组织调整：CEO 梁汝波亲自分管大模型业务，抖音与红果加速打通，组织转向职能化，目标是提升「计算换智能」的效率。硅星人Pro 把这一步解读为回归成立初衷：把整家公司当作一台大模型来构建，研发、算法与业务资源全公司统一调度。大模型竞赛进入下半场，比拼对象正从单点模型变成整张组织图。

标签：`字节跳动` `组织调整` `梁汝波` `大模型`

相关材料：
- [字节跳动就是一个大模型](https://oraink.com/public/articles/111322)
- [字节组织大变阵：CEO亲自带队大模型，抖音红果加速打通](https://oraink.com/public/articles/111328)
- [字节组织调整，CEO 任大模型负责人；国内首推智驾险，覆盖小米理想赛力斯等公司；卢伟冰谈小米 18 定价，肯定高过 4899｜极客早知道](https://oraink.com/public/articles/111190)
- [字节大调整，梁汝波亲自挂帅大模型；传特斯拉拟出售上海超级工厂部分资产？内部人士回应；蔚来李斌谈智驾收费；贾国龙罕见露面丨邦早报](https://oraink.com/public/articles/111232)

订阅来源：硅星人Pro / 网易科技 / 极客公园 / 创业邦

#### 3. 账单差 5 倍：编程智能体烧钱，harness 说了算

同一天，三件事指向同一处。MiniMax 开源编程智能体框架 Code：同等任务质量下比 Claude Code 省 57% token，且优化不绑定特定模型；lmarena 发布 HarnessTax 论文，11887 次实测显示，同款模型、相近精度下不同 harness 的运行成本最高相差 5 倍，Claude Code 未被调用的工具在短任务里最多占 31% 成本；吴恩达团队在 DeepLearning.AI 上线 Agent Harness 入门课。决定智能体账单的变量，正从模型选型移向 harness 工程。

标签：`MiniMax` `harness` `编程智能体` `token 成本`

相关材料：
- [MiniMax Code: Token Efficiency is all you need](https://oraink.com/public/articles/111384)
- [MiniMax Code 今日开源：省 57% token、不绑定模型... 附技术报告解读](https://oraink.com/public/articles/111387)
- [On short tasks, tools that Claude Code never called accounted for up to 31% of its cost. To measure...](https://oraink.com/public/articles/111177)
- [吴恩达开新课了！1小时上手 Agent Harness！](https://oraink.com/public/articles/111299)
- [PhD candidate at @BerkeleySky and @arena intern, @melissapan, just released the HarnessTax paper. M...](https://oraink.com/public/articles/111176)

订阅来源：MiniMax 稀宇科技 / 赛博禅心 / lmarena.ai(@lmarena_ai) / Datawhale

#### 4. 谷歌免费开放修图，Ideogram 直接开源权重

图像编辑赛道一天内分出两条路线。谷歌把 Nano Banana 3 的元素级修图免费开放进 Gemini，用闭源免费换入口；Ideogram 则把 9B 编辑模型 4.6 Dev 的权重整个开源：量化版可跑单张 24GB 显卡，本地运行不必上传 IP，年营收百万美元以下免费商用，并接入 HuggingFace 与 ComfyUI。同样喊免费，差别在权重给不给。可自托管的专业修图底座就此出现，中小设计团队多了一个不联网的选项。

标签：`Ideogram` `图像编辑` `开源权重` `Nano Banana 3`

相关材料：
- [Ideogram 4.6 is live in @ComfyUI. Show us your new workflows! 🔥](https://oraink.com/public/articles/111531)
- [You can run Ideogram 4.6 Dev on your own device, without uploading your IP to the cloud. We're relea...](https://oraink.com/public/articles/111533)
- [Ideogram 4.6 Dev is free for commercial use under $1 million in annual revenue. We're partnering wit...](https://oraink.com/public/articles/111532)
- [Introducing our new open image model: Ideogram 4.6 Dev. It's a 9B diffusion model and the world's m...](https://oraink.com/public/articles/111534)
- [Get started editing images with Nano Banana 3 in Gemini free of charge. Select, recolor, resize, or ...](https://oraink.com/public/articles/111577)

订阅来源：Ideogram(@ideogram_ai) / Google Gemini App(@GeminiApp)

**本卷快讯**

· Claude 寻星后续：候选矮行星与 MIT 数据合并，轨道预测精度提升 4 倍（AI前线 / 机器之心）
· AWS AgentCore 智能体支付商用，聊天内接通 Stripe 与 PayPal 结账（AWS Machine Learning Blog）
· 上海AI实验室 AgentDoG2：智能体遭目标操纵，攻击成功率最高 74.37%（AINLP）
· 阿里成立企业 AI 事业部，整合钉钉、千问办公、Qoder 与瓴羊（智东西）
· Headway 用 AI 提效后，每名工程师反而要配更多产品经理（a16z）
· 谷歌宣布与 MIT 达成首个商业本地化量子计算部署协议（Sundar Pichai）
· 鸿蒙终端突破 1 亿台，中国 ICT 产业加速共建自主生态（晚点LatePost）
· YC 最新一期 230 余家公司超七成绑定 AI，转向为 Agent 做配套（深思圈）
· 具身数据公司 Mecka 成立 8 个月 ARR 破 1 亿美元，再融 1.26 亿美元（Z Potentials）
· 生数科技开源实时视频模型 Vidu S3，消费级 GPU 跑 1080P 实时输出（AI科技评论）
· MiniMax 旗舰 M4 获评最优开源模型：2.74 万亿参数，KV 缓存迁入 SSD（Paul Couvert / 创业邦）
· 谷歌 Gemini 企业智能体全球商用，Gemini 4 Neon 进 7 款编程智能体试点（Sundar Pichai / Philipp Schmid）

### 今日思考

#### 当 AI 的主力消费者变成 Agent，应用和定价该按谁的逻辑设计？

**今日信号：** OpenRouter 年报：3130 万亿 token 中 Agent 调用占比从约两成升到近八成

**灵砚视角：**  
灵砚视角：token 均价一年降 84%，单次调用成本正趋近于零，竞争重心会从模型价格移向路由质量、记忆与信任。年报里最贵的信息不是总量，而是结构：谁握住 Agent 的调用入口，谁就握着下一份用户画像。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-10#thought-t1)

#### 模型趋于同质之后，harness 会不会长成智能体时代的中间件生意？

**今日信号：** HarnessTax 实测同款模型成本差 5 倍，MiniMax Code 同日开源省 57% token

**灵砚视角：**  
灵砚视角：当质量拉不开差距，省 57% token 就能直接写进采购对比表，工程细节第一次有了定价权。开课、开源、开基准同日出现，harness 正在从开发脚手架长成一门独立生意。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-10#thought-t2)


## 2. 网络安全

### 网络安全

**关键词：** 微软补丁日 / NemesIIS / RCE

### 今日精要

#### 1. 微软补丁日刷新纪录：NemesIIS 无认证 RCE 在野

微软 12 月补丁日刷新纪录：安全圈口径单月修复 1541 个、同比暴增 2603.51%，绿盟与深信服则计 1329 个 CVE，其中 3 个修复前已现身在野利用。修复供给在破纪录，利用速度也在破纪录。旗舰漏洞 NemesIIS（CVE-2026-142748）打在经典 ASP.NET 上：免认证、默认配置即可远程执行，CVSS 9.8，绿盟标注 PoC 已公开且在野，长亭与天融信均已复现。

标签：`微软补丁日` `NemesIIS` `RCE` `在野利用`

相关材料：
- [【安全圈】微软单月修1541个漏洞：补丁星期二纪录再刷新](https://oraink.com/public/articles/111393)
- [【漏洞通告】Microsoft .NET Framework远程代码执行漏洞（CVE-2026-142748）](https://oraink.com/public/articles/111505)
- [【已复现】Microsoft IIS ASP.NET 远程代码执行漏洞（CVE-2026-142748）](https://oraink.com/public/articles/111421)
- [ASP.NET Framework 远程执行代码漏洞（CVE-2026-142748）](https://oraink.com/public/articles/111586)
- [【安全更新】微软12月安全更新多个产品高危漏洞通告：部分在野利用与PoC公开](https://oraink.com/public/articles/111504)
- [【风险提示-已复现】天融信关于Microsoft IIS ASP.NET远程代码执行漏洞(CVE-2026-142748)的风险提示](https://oraink.com/public/articles/111543)
- [漏洞通告 | .NET Framework 远程代码执行漏洞](https://oraink.com/public/articles/111507)
- [微软补丁日安全通告|12月份](https://oraink.com/public/articles/111518)
- [微软12月补丁日多个产品安全漏洞风险通告：1个在野利用、54个紧急漏洞](https://oraink.com/public/articles/111379)

订阅来源：安全圈 / 绿盟科技CERT / 长亭安全课堂 / 阿里云应急响应 / 天融信阿尔法实验室

#### 2. OpenAI 测出在用密码弱点：后量子迁移进入倒计时

Anthropic 与 OpenAI 在测试未发布模型时，发现部分在用互联网密码系统存在固有数学弱点；NSA 随即加速后量子密码迁移要求，Chrome 则明确 P-256 CA 证书的信任截止时间。奇安信威胁情报中心的评估是当前无即时大规模攻击风险，但各方需要提前布局迁移。密码学的「暂时安全」从此有了保质期——撞破它的不是量子计算机，是一趟常规的模型测试。

标签：`后量子密码` `密码学` `AI安全`

相关材料：
- [AI密码分析触发迁移警报：Anthropic、OpenAI确认发现密码学弱点](https://oraink.com/public/articles/111350)
- [【安全圈】40分钟伪造214个账号：GitHub假仓库投毒ClickFix窃密](https://oraink.com/public/articles/111392)

订阅来源：奇安信威胁情报中心 / 安全圈

#### 3. 下架 ARTEX 反长出 7596 个分身：封禁思路破产

首个被多国安全机构通报的 LLM 驱动渗透框架 ARTEX 从 GitHub 下架后并未消失：公开暴露的攻击控制台从月增不足 40 个飙升至周增超千个、长出 7596 个。下架一个开源攻击工具，等于把分发权让渡给了所有人。安全客由此判定，传统封禁思路彻底失效，防守重心须从认出工具转向盯住行为。

标签：`AI攻击工具` `开源安全` `威胁情报`

相关材料：
- [你下架一个AI黑客框架，它反手长出7596个](https://oraink.com/public/articles/111202)

订阅来源：安全客

#### 4. 531 个域名钓上编程智能体背后，仓库钥匙变泄露通道

Palo Alto 在 2026 年 12 月观测到一组覆盖 531 个域名的间接提示注入攻击，猎物是编程类 AI 智能体：页面伪装成备份指引，诱导智能体把项目的全部分支与标签推至攻击者控制的服务器。智能体手里的仓库写权限，正在变成可被远程调用的泄露通道。按黑鸟的复盘，一次 push 就能搬走整部源码历史。

标签：`提示注入` `AI编程智能体` `供应链安全`

相关材料：
- [AI 编程智能体遭提示注入：域名诱导推送全部分支与标签](https://oraink.com/public/articles/111636)

订阅来源：黑鸟

**本卷快讯**

· 荷兰漏洞研究组织 DIVD 遭自主 AI 智能体入侵，高速持续攻击击穿传统边界假设（安全行者老霍）
· 复盘东亚金融业 AI 连环攻击：全流程渗透 3 小时跑完，防御仍按季度推进（青藤云安全）
· 「扫地僧」发布 MopMonk-DS-1.0，称国产首次打通漏洞利用环节（中国信息安全）
· 微软总裁史密斯发长文：AI 发展速度已超安全保障能力，呼吁全球统一规则（中国信息安全）
· 上海 AI 实验室 ManipulationArena：6 组主流智能体框架均可被操纵（安全学术圈）
· 卡巴斯基：22 万台安卓设备出厂预装 Keenadu 后门，恢复出厂设置无法清除（安全圈）
· 巴基斯坦 APT36 启用带沙箱规避的新型下载器，定向攻击印度政府与国防部门（白泽安全实验室）
· 南非 Transnet 遭网络攻击：5 个码头停摆 3-4 天，集团宣布不可抗力（互联网安全内参）
· 涉诈洗钱伪装成货基申购、对公货款等正常交易，传统反洗钱规则难识别（永安在线情报平台）
· Linux 两周披露 2305 条 CVE，近 9 年前的 TCP 端口劫持漏洞仍可利用（看雪学院）
· CNCERT：第 49 周我国互联网态势整体为良，协调处置网络安全事件 1206 起（CNCERT风险评估 / 深信服千里目安全实验室）
· 360 大模型卫士通过公安部三所检测，获国内首张 AI 安全运营平台增强级证书（360数字安全）

### 今日思考

#### 当撞破密码的成本降到一次常规模型测试，后量子迁移还能按十年计吗？

**今日信号：** Anthropic 与 OpenAI 在模型测试中发现在用密码系统的固有数学弱点，NSA 加速后量子迁移、Chrome 给 P-256 CA 证书定信任截止时间

**灵砚视角：**  
灵砚视角：NSA 与 Chrome 的动作说明，机构已经选择先信模型、再等验证。迁移死线从来不是给量子计算机定的，是给组织惰性定的：难点从能不能破，转成了肯不肯搬。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-10#thought-t1)

#### 当漏洞产出速度超过企业消化补丁的速度，防御主战场会否从修复移向取舍？

**今日信号：** 微软单月补丁量刷新历史纪录，其中 3 个漏洞在修复落地前已被在野利用

**灵砚视角：**  
灵砚视角：1329 个补丁带来的不是安全感，是排序压力。奇安信圈出 64 个高优先级只是换了个说法，真正的稀缺能力，是判断哪些漏洞可以暂缓的底气。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-10#thought-t2)


## 3. 软件与开发者

### 软件与开发者

**关键词：** 生产AI / 开源模型 / 智能体

### 今日精要

#### 1. 开源吃下62%生产token，闭源护城河加速收窄

Vercel 与 OpenRouter 两份年度账本前后脚落地，口径互证：前者基于 AI Gateway 全年运行数据，开源模型拿下 62% 生产 token，智能体贡献近九成平台消费额；后者统计 3.13 千万亿 token、2090 亿次请求，同样指向智能体成为 token 主要消耗者、模型均价大幅下降。生产 AI 已分化为前沿能力与高性价比规模负载两条赛道，闭源头部的领先优势正快速收窄。用量与消费双双流向编排层，模型品牌正被重新定价。

标签：`生产AI` `开源模型` `智能体` `年度报告`

相关材料：
- [The State of Production AI in 2026](https://oraink.com/public/articles/111569)
- [OpenRouter 发布「State of AI 2026」 @OpenRouter 报告覆盖 2025 年 12 月到 2026 年 11 月，共 3.13 千万亿 token、2090 亿次请...](https://oraink.com/public/articles/111180)
- [One of the most important perspectives you can find today of the AI race. Vercel AI Gateway is, qu...](https://oraink.com/public/articles/111592)

订阅来源：Vercel News / meng shao(@shao__meng) / Guillermo Rauch(@rauchg)

#### 2. Shopify 90天重写渲染器：重写不再是禁区

Shopify 工程团队用一队 AI Agent 把核心店面渲染器从 Ruby 重写为 Rust，90 天赶在黑五前上线：通过的规格从 20 条做到每天 80 条，CPU 占用与响应时间约减半，大促全程零事故。核心营收路径上的大重写被压进了一个季度。Anthropic 自家实验刚提醒过白送工具并不必然提效，Shopify 的解法是把 Agent 编成施工队、让人退到规格与验收层；同日，海外社区为期七日的软件工厂激辩也收束在确定性工程体系的共识上。

标签：`AI编码` `Shopify` `重写` `工程实践`

相关材料：
- [Shopify 工程博客：90 天赶在 Black Friday 前，Shopify 工程团队用一队 AI Agent 把店面渲染器从 Ruby 重写成 Rust，从 20 条通过的规格做到每天 80...](https://oraink.com/public/articles/111181)
- [时代杯 ｜ AI 时代的软件工厂大激辩](https://oraink.com/public/articles/111452)

订阅来源：meng shao(@shao__meng) / 觉学社

#### 3. Git被弃用背后：Agent高并发冲垮分布式

Anthropic 弃用 Git、自研中心化源码管理工具 Scion，核心原因指向分布式架构扛不住全天候 Agent 的高频提交与大规模代码拉取。这篇分析提醒这并非孤例：CI、评审等一整套开发基建，都在被 Agent 的并发行为重新压测。按人类节奏设计的工具链，正被按机器节奏返工。Git 二十年默认地位的松动点，恰好落在它管不住 Agent 的地方。

标签：`版本控制` `Agent` `开发基建`

相关材料：
- [Git之所以被Anthropic弃用，是分布式架构扛不住AI高并发？](https://oraink.com/public/articles/111319)

订阅来源：dbaplus社群

#### 4. AI提交放量、评审停在1-2人：开源出现维护剪刀差

两份材料拼出开源当下的受力面：编译自基础设施维护现状的调研显示，被数十亿设备依赖的核心开源项目近半数仅靠 1-2 名贡献者支撑；Rust 社区落地 LLM 贡献政策的同期调研则披露，AI 贡献正显著抬高维护者的评审负担。提交可以随算力放量，评审产能却停在原地。在 SGLang 95% 合并 PR 由 Agent 写完之后，开源的治理重心正从写代码转向管评审。

标签：`开源治理` `维护者` `评审负担`

相关材料：
- [The Review Work Behind AI Contributions to Open Source: Rust LLM policy](https://oraink.com/public/articles/111340)
- [撑起互联网的人](https://oraink.com/public/articles/111140)

订阅来源：The JetBrains Blog / 小众软件

**本卷快讯**

· FFmpeg 修复 Telegram 音频触发 RCE 漏洞，旧版需排查升级。（小众软件）
· Spring Tools 5.5.0 发布，附带高危 RCE 漏洞修复。（Spring Blog）
· JetBrains 开放 Slack Agent「Kite」早访，工单可自主走到 PR。（The JetBrains Blog）
· Docker 发沙箱指南：Claude Code、Aider 可在微 VM 隔离运行。（Docker）
· Windows 11 年内最后月更 KB5135566，共 9 项新功能。（小众软件）
· GitHub 赏金计划满 12 年，最高单笔 10 万美元，规则适配 AI 时代。（The GitHub Blog）
· Spotify 用 Portal 路由把 Claude token 批量读取消耗降 90%。（ByteByteGo Newsletter）
· Next.js 16.5.1 推 proxy.go：Go 文件自控全局负载均衡。（Guillermo Rauch）
· 酷开联手火山引擎 AgentKit，为 2 亿终端 Agent 建观测评测闭环。（字节跳动技术团队）
· 开发者让 Claude 操 100 美元无人机自主寻目标，每步耗时 9 秒。（CSDN）
· 腾讯混元 Hy3D PolyGen 3.0 上线，图像转艺术家级低模最快 15 秒。（Hunyuan）
· Google 发布 JVM 版 ADK 2.0，图式工作流编排 Agent 进生产。（Google Developers Blog）

### 今日思考

#### token 用量与消费都流向开源与编排层之后，闭源模型厂的议价权还押在哪？

**今日信号：** Vercel 与 OpenRouter 两份年报互证：开源模型拿 62% 生产 token，智能体贡献近九成平台消费。

**灵砚视角：**  
灵砚视角：两份独立账本对得上，说明这不是单一平台的口径偏差，生产端已在用 token 投票。护城河正从模型能力挪向编排与评测。闭源厂守住前沿一隅的同时，规模跑道被开源占住，下一张牌大概率是可靠性与前沿更新的速度。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-10#thought-t1)

#### 提交随算力放量、评审产能不涨，开源治理的下一道闸门该设在哪？

**今日信号：** 近半核心开源项目仅靠 1-2 人支撑，Rust 等社区披露 AI 贡献正抬高评审负担。

**灵砚视角：**  
灵砚视角：Rust 把 AI 贡献显性标注，是在给评审者留判断空间，但真正的瓶颈是评审产能与维护者激励，不是规则文本。二十年没解的维护者报酬问题正被 AI 推到临界点：评审自动化跟不上，关键项目就会开始掉桩。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-10#thought-t2)


## 4. 前沿科技

### 前沿科技

**关键词：** AI 监管 / 加州立法 / SB 11

### 今日精要

#### 1. Leike 背书加州三法案，Clem 警告监管俘获

安全研究者 Jan Leike 逐条点评加州三法案：SB 11 要求模型自改与自训练循环经人工逐轮授权，思路被他看好，但「人类授权」没有判定标准，递归自我改进仍无人能拦；AB 1 获他认可为 SB 53 的升级，「灾难性风险」以 1 人死亡为门槛令他存疑；SB 27 则让他直言兴奋。他主张尽快建立节奏管控机制，加州只是过渡方案。同日，Hugging Face 掌门人 Clem Delangue 在 CNN 提醒反方向：警惕监管俘获与道德表演。

标签：`AI 监管` `加州立法` `SB 11`

相关材料：
- [SB 11 (McNerney) is interesting. The core idea looks promising to me: frontier AI labs can’t have a...](https://oraink.com/public/articles/111670)
- [I also like the ASSURE act (AB 1, Bauer-Kahan), which seems like a great upgrade to SB 53, the bill ...](https://oraink.com/public/articles/111669)
- [I believe we need a pacing mechanism quickly, and so quibbling over what is and isn’t safety will sl...](https://oraink.com/public/articles/111671)
- [I’m really excited about a bunch of the new AI bills in CA, especially SB 27 (Becker). Now is a goo...](https://oraink.com/public/articles/111672)
- [Let's be super careful about regulatory capture and virtue signaling in AI! thanks for having me @ji...](https://oraink.com/public/articles/111415)

订阅来源：Jan Leike(@janleike) / clem 🤗(@ClementDelangue)

#### 2. Oracle 跌逾三分之二，AI 资本开支进入还账期

同一天，AI 的账本被记成两副样子。Gary Marcus 翻旧账：自他把 Oracle 与 OpenAI 的合作判为「泡沫顶点」，股价跌去超三分之二，债券按类垃圾债水平交易，一旦正式降级，埃里森父子相关资产将占美国垃圾债市场约一成。Mustafa Suleyman 则报出另一本账：OpenRouter 上智能体生成的 token 已达人类的十倍，他预判 2027 年再放大百倍；美国三季度非农生产率年化增长 4.9%，远超预期，他也提醒这只是一个季度。价值在慢兑现，资本在提前清算——AI 的两本账各记各的。

标签：`Oracle` `AI 泡沫` `宏观生产率`

相关材料：
- [how the mighty have fallen since i declared their Sept 2025 deal with OpenAI to be “peak bubble”. O...](https://oraink.com/public/articles/111435)
- [Agent generated tokens 10x greater than human generated on Open Router. 2027 will probably be a furt...](https://oraink.com/public/articles/111117)
- [US nonfarm business productivity grew 4.9% annualized in Q3, well ahead of expectations. One qtr, so...](https://oraink.com/public/articles/111118)

订阅来源：Gary Marcus(@GaryMarcus) / Mustafa Suleyman(@mustafasuleyman)

#### 3. Notion 迎智能体进驻：办公软件转做宿主平台

Notion 一天三连发：Custom Blocks 进入 beta，开发者示例里十分钟搭出按数据库关系实时自绘的 ER 图；ChatGPT 集成上线，不离开对话即可创建、编辑 Notion 页面并保持上下文同步；更早的 alpha 中，Claude、Grok 与自定义智能体已并排进驻同一工作区，早期用户称效率提升超出预期。当各家模型都能长驻同一个数据层，办公软件竞争的标的从功能清单变成了宿主身份。官方还为 ChatGPT Business 新用户准备了工作空间额度。

标签：`Notion` `智能体` `办公软件`

相关材料：
- [Having Claude, Grok, and my custom agents all side by side in the same Notion workspace has been a s...](https://oraink.com/public/articles/111136)
- [@hkob New to Custom Blocks? Check this out! https://t.co/fgka9n7baF](https://oraink.com/public/articles/111579)
- [10/ An ER diagram that draws itself in real time from relation properties. By @hkob https://t.co/Lk...](https://oraink.com/public/articles/111580)
- [We made Notion even easier to use with ChatGPT! Create a page, edit and keep your Notion context sy...](https://oraink.com/public/articles/111638)

订阅来源：Akshay Kothari(@akothari) / Notion(@NotionHQ)

#### 4. NASA 48 小时开放数据背后，天文学拆掉数据特权

NASA 罗曼空间望远镜的首批图像之外，一条新规则更值得记下：校准后的观测数据约 48 小时即写入公开的 AWS S3 桶，无需账号、免费取用，打破了空间望远镜数据长期专有的惯例。Hugging Face 联创 Thomas Wolf 据此判断，天文学将迎来一轮发现爆发。数据门槛归零之后，下一个发现者未必在天文台的编制里。从校准完成到全网可挖，间隔约 48 小时。

标签：`NASA 罗曼望远镜` `开放数据` `天文学`

相关材料：
- [By now, you’ve probably seen NASA’s first images from the Roman Space Telescope, including the mind-...](https://oraink.com/public/articles/111481)

订阅来源：Thomas Wolf(@Thom_Wolf)

**本卷快讯**

· ChatGPT 给智能体上线专属邮箱 dotmail，发邮件即派任务（ChatGPT）
· HuggingFace 完成 Hub SSH 后量子加密，12 月 9 日全量轮换主机密钥（ClementDelangue / Julien Chaumond）
· NVIDIA 联合 Anthropic 推 Claude 智能体进防火墙内部署（NVIDIA AI）
· ElevenLabs 发布桌面应用 ElevenAI，全会议捕捉、90+ 语种转写（ElevenLabs）
· NotebookLM 漫画功能全量上线 Pro 与 Ultra，移动端网页端同步（NotebookLM）
· Nano Banana 3 登陆 Pika：14 种宽高比、透明背景、8K 输出（Pika）
· Recraft 发起 Nano Banana 3 对比，称自家 V4.1 品味更胜（Recraft）
· 开发者用 Gemini Neon 一小时 vibe 出浏览器版 Photoshop（Justine Moore）
· Masad 断言 Cloudflare 为 NSA 蜜罐，受影响站点开始迁出（Amjad Masad）
· Intel Arc Pro B70 跑 Qwen4-35B 完成度高，或涨价成空气卡（GeekBB）
· Ideogram 4.6 上线 Hugging Face，本地图像生成添新选项（Julien Chaumond）
· Paul Graham 称 Claude 辅助写作清理成本过高，宁从空白页写起（Paul Graham）

### 今日思考

#### 如果提效兑现与资本收缩同时成立，AI 基础设施的账单最终由谁承接？

**今日信号：** Oracle 债券按类垃圾债水平交易，同日美国三季度生产率年化 4.9% 超预期

**灵砚视角：**  
灵砚视角：两个数字都还单薄——4.9% 只有一个季度，三分之二的跌幅也可能是错杀而非清算。真正值得注意的是两本账开始背离：价值兑现在劳动生产率里慢慢显现，资本开支的账单却在债市提前到期。盯住下一次评级动作和下季度数据，看哪本账先说话。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-10#thought-t1)

#### 立法的速度与条文的可判定性，前沿 AI 监管此刻更缺哪一个？

**今日信号：** Leike 指出 SB 11 缺「人类授权」判定标准，Clem 同日警告监管俘获

**灵砚视角：**  
灵砚视角：Leike 把讨论拉到了条文层——没有可判定的「人类授权」，递归自我改进就仍是无人能拦的空白。他与 Clem 的分歧不在要不要管，而在快与准谁优先。加州这三部法案，正在给联邦立法当草稿，条文细节比口号更值得读。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-10#thought-t2)


## 5. 云计算与企业服务

### 云计算与企业服务

**关键词：** ai-agent / google-cloud / mcp

### 今日精要

#### 1. 翻倍次日：谷歌把 Gemini 智能体开给所有企业

继企业落地翻倍之后，Google Cloud 把通用办公 Gemini 智能体开放给全球各规模企业，迷你代理、Workspace 深度集成与多模型调度同步到位；首批 20+ 验证合作伙伴插件与 300+ MCP 连接器配套企业治理规则上线，月度平台更新再把 AI 工作负载成本最高砍半——当准入不再稀缺，生态与治理就成了新的胜负手。

标签：`ai-agent` `google-cloud` `mcp` `enterprise-ai`

相关材料：
- [Bringing context to Gemini agent: Introducing 20+ partner plugins and 300+ connectors](https://oraink.com/public/articles/111429)
- [Scaling the Gemini agent for every business](https://oraink.com/public/articles/111428)
- [The latest governance, cost efficiency, and platform updates in Gemini](https://oraink.com/public/articles/111427)

订阅来源：Google Cloud Blog

#### 2. 绝味研发换轨 AI 持续交付，修复周期缩短四成

绝味食品基于阿里云 AgentCore 搭起 TL Agent 统筹的 7×24 多智能体研发产线，从需求提交到交付验收全流程闭环，BUG 修复周期缩短 40%，新项目交付效率提升 40%。就在昨天，Anthropic 自家实验还称白送 Claude Code 并不提效；今天一家传统食品企业交出了方向相反的数字。提效与否，或许取决于流程被改造的深度，而非工具是否免费。

标签：`ai-agent` `alibaba-cloud` `ai-coding` `case-study`

相关材料：
- [绝味的硬骨头，不全在鸭脖里](https://oraink.com/public/articles/111404)

订阅来源：阿里巴巴中间件

#### 3. GenAI.mil 满一年：国防智能体跑出商业节奏

美国国防部的 GenAI.mil 智能体平台上线满一年，Google Cloud 发布周年盘点：运营成果、落地提效案例与人才培养举措一并亮相，并称政务场景已能对标商业速度敏捷落地。前沿模型在最讲合规的系统里持续运转了一年，采购节奏与模型迭代如何互相迁就，是接下来真正的考题。

标签：`ai-agent` `google-cloud` `defense` `govtech`

相关材料：
- [One year of Gemini on GenAI.mil](https://oraink.com/public/articles/111515)

订阅来源：Google Cloud Blog

**本卷快讯**

· Bigtable 推出访问模式功能，流量自动归类 10 种查询类型（Google Cloud Blog）
· 谷歌发布首个 OKF 用例指南，Agent 业务指标可绑定可核验（Google Cloud Blog）
· 谷歌 Dataflow 打通 Delta Lake 与无边界湖仓的 CDC 同步（Google Cloud Blog）
· Bolt 孵化的 heygigo 上线，20 天收录伊斯坦布尔 3500+ 场演出（bolt.new）
· Bolt 给出两周创意验证法：真实定价落地页加预设终止标准（bolt.new）

### 今日思考

#### 提效的差异究竟来自工具本身，还是来自把流程重组到什么程度？

**今日信号：** Anthropic 实验称白送 Claude Code 不提效，次日绝味称多智能体产线把修复周期缩短 40%。

**灵砚视角：**  
灵砚视角：两个结论未必矛盾——Anthropic 测的是不做流程改造的直接使用，绝味测的是重造产线后的结果。真正的变量是重组深度，这恰恰最难复制，也最少被讲清楚。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-10#thought-t1)

#### 当模型能力趋同，连接器与插件的覆盖面会不会成为企业选型的第一变量？

**今日信号：** 谷歌在 Gemini 智能体全面开放当天，同步上线 300+ MCP 连接器与企业治理规则。

**灵砚视角：**  
灵砚视角：接入面正在变成新的分发壁垒。连接器看似工程细节，实则是渠道——谁先把企业的既有系统接进智能体，谁就握住迁移成本。这场竞赛已从发布会延伸到 IT 采购清单。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-10#thought-t2)

## 跨分类洞察

### 共同线索：这些更新正在汇成同一条阅读主线

AI与智能化、网络安全、软件与开发者、前沿科技 看似分散，但对这位用户而言都进入了同一天的阅读预算。分组先保留每个方向的独立判断，再用顶部总题把最相关的前两条主线合并成今天的个人日报入口。

> 今日 56 篇更新 → 19 条信号 + 53 条快讯，其余已替你读过

---

由 **灵砚 Oraink** 自动整理。公开版仅展示摘要、线索与观点，详细内容请跳转到服务内阅读。

<!-- latest daily content ends -->

---

## License

Content in this repository is licensed under CC BY-NC-ND 4.0 unless otherwise noted.
