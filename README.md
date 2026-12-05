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

> 本期归档文件：[daily/2026/12/2026-12-05.md](daily/2026/12/2026-12-05.md)

<!-- latest daily content starts -->

# 开源模型奔向本地部署，AI 治理与密码证书的地基正在翻新

> DeepSeek 与 Qwen 带动开源模型和本地部署的讨论，AI 治理与 AI 安全同步升温；后量子密码、Chrome 的 TLS 证书进入换代节奏，谷歌云则把基础设施推进到跨境结算——开放的速度与安全的厚度，今天正在被一起重新校准。

**灵砚日报 · ORAINK DIGEST**  
2026-12-05 · 日报 · Vol. 481

- 今日处理文章：534
- 主精选条目：18
- 预计阅读：7 分钟
- 今日主线：开源模型 / 本地部署 / AI安全 / 后量子密码 / 跨境结算

## 速览

- [DeepSeek 改写开源规则：能力分级决定模型何时叫停](#1-deepseek-改写开源规则能力分级决定模型何时叫停)
- [MiniMax M4 用国产算力拿下 SOTA，这次卡的来源变了](#2-minimax-m4-用国产算力拿下-sota这次卡的来源变了)
- [黄仁勋听证第三天：承认芯片被走私，管制追到租卡](#3-黄仁勋听证第三天承认芯片被走私管制追到租卡)
- [OpenAI 营收停摆背后，IPO 估值标尺被 Anthropic 先定](#4-openai-营收停摆背后ipo-估值标尺被-anthropic-先定)
- [Mandiant给AI攻击定性：从零散提示到流水线](#1-mandiant给ai攻击定性从零散提示到流水线)
- [5个月对5小时：AISI靶场把AI攻防测歪了](#2-5个月对5小时aisi靶场把ai攻防测歪了)
- [搜到的官网是假的：银狐G04圈走4.2万肉鸡](#3-搜到的官网是假的银狐g04圈走42万肉鸡)
- [八巨头联名次日钱跟上：银行业掏250亿美元级预算](#4-八巨头联名次日钱跟上银行业掏250亿美元级预算)
- [联名次日：Chrome 定死 P-256，迁移转入执行](#1-联名次日chrome-定死-p-256迁移转入执行)
- [MiniMax 用不起，Qwen 单卡跑：国产路线分岔](#2-minimax-用不起qwen-单卡跑国产路线分岔)
- [Meta 用 AI 审计 AEGIS：密码没破，实现先漏了](#3-meta-用-ai-审计-aegis密码没破实现先漏了)
- [Qwen 开源 35B-A3B，Day-0 适配成开源标配](#1-qwen-开源-35b-a3bday-0-适配成开源标配)
- [Figma 画布接入 ChatGPT：聊天框长成工作台](#2-figma-画布接入-chatgpt聊天框长成工作台)
- [联名信墨迹未干，Replit 已把后量子加密设为默认](#3-联名信墨迹未干replit-已把后量子加密设为默认)
- [参议院之后，英伟达又陷 10-Q 延迟与中资伙伴疑云](#4-参议院之后英伟达又陷-10-q-延迟与中资伙伴疑云)
- [BBK 结算从数天到秒级，云账本摸进跨境支付](#1-bbk-结算从数天到秒级云账本摸进跨境支付)
- [谷歌云跟进 NSA 死线：后量子迁移开始产品化](#2-谷歌云跟进-nsa-死线后量子迁移开始产品化)
- [Play 大屏强制标准背后：谷歌把折叠屏塞进游戏预算](#3-play-大屏强制标准背后谷歌把折叠屏塞进游戏预算)

## 本期概览

- 候选文章：约 53 篇
- 公开覆盖原文：53 篇
- 候选订阅来源：Figma(@figma) / Engineering at Meta / 小众软件 / ChatGPT(@ChatGPTapp) / Guillermo Rauch(@rauchg) / 安全行者老霍 / Qwen(@Alibaba_Qwen) / meng shao(@shao__meng)
- 公开阅读入口：https://oraink.com/public/daily/2026-12-05/

## 本期如何生成

本期公开日报汇聚公众号、推特、博客等渠道的优质博主和一线团队文章；灵砚先聚合近期信源内容，再结合 AI 摘要、主题标签、来源质量与编辑规则筛选重点，最后按主题分卷整理成公开版。公开版仅展示摘要、线索与观点，不转载原文全文。

## 今日目录

1. AI与智能化：AI与智能化 — 精要 4 条 / 思考 2 个
2. 网络安全：网络安全 — 精要 4 条 / 思考 2 个
3. 软件与开发者：软件与开发者 — 精要 3 条 / 思考 2 个
4. 前沿科技：前沿科技 — 精要 4 条 / 思考 2 个
5. 云计算与企业服务：云计算与企业服务 — 精要 3 条 / 思考 2 个

## 今日主线

- 开源模型
- 本地部署
- AI安全
- 后量子密码
- 跨境结算

## 1. AI与智能化

### AI与智能化

**关键词：** deepseek / open-source / ai-governance

### 今日精要

#### 1. DeepSeek 改写开源规则：能力分级决定模型何时叫停

DeepSeek 在官网透明度中心低调挂出系统性风险管理政策：首次按能力档位把模型分为 L1-L3 三级，写明哪些能力开源放行、哪些触发叫停，并配套跨部门 AI 科技伦理委员会监督执行。这是头部开源阵营第一次把「何时不开源」写成明文规则，开源从无限承诺变成有边界的承诺。在 OpenAI 与 Anthropic 走闭源路线后，DeepSeek 用规则化保住差异化：旗舰是否闭源不再靠猜，但红线的具体刻度，社区还会盯很久。

标签：`deepseek` `open-source` `ai-governance` `llm`

相关材料：
- [刚刚！DeepSeek首次写明：什么时候不开源！](https://oraink.com/public/articles/109138)
- [刚刚，DeepSeek改写规则！不是所有模型都能开源](https://oraink.com/public/articles/109170)
- [刚刚，DeepSeek改变开源规则！](https://oraink.com/public/articles/109172)

订阅来源：Datawhale / 智东西

#### 2. MiniMax M4 用国产算力拿下 SOTA，这次卡的来源变了

MiniMax 发布 2.74T 参数的原生多模态 MoE 大模型 M4，开源在即。多家一手实测显示，它拿下多数开源评测第一、站上国产 SOTA；更关键的是路线——大规模 RL 训练全程跑在国产算力上，直接回应算力管制焦虑。被限制的芯片没有锁死智能的 Scale，这是 M4 给行业的关键样本。短板仍在：与海外顶级模型尚有差距，1 月深圳峰会将公布开源与生态的下一步。

标签：`minimax` `model-release` `opensource-llm` `ai-infra`

相关材料：
- [MiniMax M4：国产算力+大规模RL，现在，我们可以继续Scale了](https://oraink.com/public/articles/109178)
- [实测MiniMax的2.7万亿大模型M4 - 至暗之后，终见曙光。](https://oraink.com/public/articles/109141)
- [MiniMax M4：于凛冬深处，听见第一声春雷｜十字路口一手实测](https://oraink.com/public/articles/109161)
- [实测MiniMax-M4：5小时一次直出3D声场，3T国模把前端手感拉满了](https://oraink.com/public/articles/109146)
- [MiniMax重回SOTA，1月来深圳聊开源下一站](https://oraink.com/public/articles/109286)
- [MiniMax悄悄发布2.74T大模型，这下真不怕被卡脖子了！（附实测）](https://oraink.com/public/articles/109240)
- [重回牌桌，手握王炸，MiniMax用M4打了翻身仗](https://oraink.com/public/articles/109168)

订阅来源：硅星人Pro / 数字生命卡兹克 / 十字路口Crossing / 夕小瑶科技说 / 随机小分队

#### 3. 黄仁勋听证第三天：承认芯片被走私，管制追到租卡

听证会风波滚到第三天：黄仁勋在国会宣誓承认其 AI 芯片被随电脑走私进入中国，与 2025 年 5 月的表态形成反转；据报道他经历 15 小时连续问询后转向配合监管。另一侧，特朗普改口，为撤回支持留出空间。管制清单同步扩容——从限制买卡延伸到海外租卡，堵住云上算力的口子。对依赖海外算力的中国 AI 产业，这既是压力，也是国产替代的加速器。

标签：`nvidia` `ai-governance` `semiconductor` `us-china`

相关材料：
- [特朗普改口或撤回支持！黄仁勋15小时拷问妥协，东南亚算力中转站彻底落幕](https://oraink.com/public/articles/109195)
- [Nvidia's CEO admitted under oath that his AI chips are smuggled into China](https://oraink.com/public/articles/109276)
- [直击黄仁勋听证会：AI 教父，走进华盛顿权力场](https://oraink.com/public/articles/109352)

订阅来源：AI前线 / AI Master / 晚点LatePost

#### 4. OpenAI 营收停摆背后，IPO 估值标尺被 Anthropic 先定

冲刺 2027 上半年 IPO 的 OpenAI 在年末遭遇年化营收增长停滞，新发布的 GPT-6.2 市场反响不及预期。更棘手的是 Anthropic 已抢先上市，公开市场给 AI 公司的估值标尺先被对手定了刻度，私募融资估值随之下调、投资者转向谨慎。当资本开始认现金流胜过叙事，IPO 前夜的每一个季度数据，都会被放大解读。

标签：`openai` `ipo` `funding` `market`

相关材料：
- [OpenAI的IPO前夜，“剧本变了”](https://oraink.com/public/articles/109165)

订阅来源：腾讯科技

**本卷快讯**

· 阿里开源 Qwen4-35B-A3B：3B 激活配 1M 上下文，成本比旗舰低 94%（阿里技术 / lmarena.ai / AINLP）
· 豆包工作向全量企业开放 AI 同事，Agent 以独立员工身份进组织（极客公园）
· 腾讯混元 Hy4 破悬置 65 年的 Hammer 问题，公开全部数学思维链轨迹（腾讯混元）
· 美数据商 Mercor 被指售模型轨迹助中国蒸馏，两 CEO 公开交锋（AI科技评论）
· IDC 预测 2026 全球手机出货量跌 12.9%，单年少 1.6 亿台（智东西）
· a16z 领投导弹初创 Covenant 5 亿美元 C 轮，估值 40 亿美元（a16z）
· 工业具身智能第一股微亿智造挂牌港交所，开盘较发行价涨超 90%（创业邦）
· Anthropic 联手黑石等斥 15 亿美元成立 AI 服务公司 Ode（Latent Space）
· 研究覆盖 70 年 914 家 AI 公司：当前正处本轮热度峰值（硅星人Pro）
· Mistral 发布首款碰撞物理基础模型 Crashtral，24 小时仿真压到秒级（Arthur Mensch）
· 智元开源机器人终身记忆框架 LIFE，任务耗时较 Codex Agent 降 92%（AI前线）
· 亚马逊开放权重模型 Ergo 上线 3 天，创 2026 美国新发模型最佳开局（OpenRouter）

### 今日思考

#### 当管制从买卡追到租卡，国产算力的 Scaling 曲线还能外推多远？

**今日信号：** 管制收口与替代提速同日发生：黄仁勋承认走私漏洞，MiniMax 用国产算力拿下 SOTA

**灵砚视角：**  
灵砚视角：两条新闻互为注脚——一边是管制收口，一边是替代提速。M4 的价值不在跑分，而在证明大规模 RL 可以跑在国产芯片上。两条曲线的交点若早于管制完全落地，封锁的杠杆就会先失效。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-05#thought-t1)

#### 开源规则化之后，开源还是中国模型厂商的默认护城河吗？

**今日信号：** DeepSeek 把开源承诺写成规则，OpenAI 的 IPO 叙事同日降温

**灵砚视角：**  
灵砚视角：DeepSeek 把「开不开源」从情绪题改成规则题，分级红线既保住开源信誉又留了退路。当闭源对手靠 IPO 和企业服务收割现金流，规则化的开源反而成了第三条路的辨识度。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-05#thought-t2)


## 2. 网络安全

### 网络安全

**关键词：** ai-security / threat-intelligence / llm

### 今日精要

#### 1. Mandiant给AI攻击定性：从零散提示到流水线

谷歌GTIG联合Mandiant发布2026年三季度AI威胁态势报告，给出攻击侧工业化的完整图景：生成式AI已从零散人工提示升级为规模化实战工具，多智能体自主攻击、全自动漏洞武器化、LLM凭据窃取变现构成三种已落地模式。绿盟同期周报披露两起疑似AI辅助的真实入侵，AWS监测到AI系统攻击尝试一年增约800%。报告将其定性为对抗AI的关键转折点，防守方的规模假设需要重算。

标签：`ai-security` `threat-intelligence` `llm`

相关材料：
- [Google Threat Intelligence：AI威胁态势更新报告](https://oraink.com/public/articles/109007)
- [CNVD第47期周报：0day漏洞占比达77%；AWS监测AI系统成增长最快攻击目标，利用尝试一年增约800%｜牛览](https://oraink.com/public/articles/109081)
- [AI与云安全事件案例分析周报 | 2026.11.30- 2026.12.04](https://oraink.com/public/articles/109284)

订阅来源：安全行者老霍 / 安全牛 / 绿盟科技研究通讯

#### 2. 5个月对5小时：AISI靶场把AI攻防测歪了

英国AISI耗时5个月搭出无预置攻击路径的高安全网络靶场Zero Energy，OpenAI的GPT-6.2 Astra最快5小时完成攻破。但测试被确认因环境配置失误抬升了模型的攻击起点，这份震撼成绩本身并不可靠。它留下双重提醒：AI网络攻击能力的迭代速度已经跑在评测体系前面，而靶场自己先失手，说明行业连怎么测量都还没想清楚。

标签：`ai-security` `testing` `network-security`

相关材料：
- [AISI 最难靶场被 5 小时攻破，但靶场本身配错了](https://oraink.com/public/articles/109082)

订阅来源：安全牛

#### 3. 搜到的官网是假的：银狐G04圈走4.2万肉鸡

CNCERT联合杭州安恒的专项分析显示，银狐系活跃团伙灰鹦（G04）以SEO投毒仿冒代理与办公软件站点投递远控木马，2026年11月中下旬已控制境内超4.2万台肉鸡。吾爱破解论坛研究者同期从关联域名捕获到与火绒披露不同的新样本，逆向出站点诱骗、外层投放到加密配置的完整链路。官方定性与民间抓样本相互印证，搜索结果正在成为国内木马的第一投递口。

标签：`threat-intelligence` `network-security` `security`

相关材料：
- [关于“银狐”木马“灰鹦（G04）”团伙攻击态势深入分析报告](https://oraink.com/public/articles/109315)
- [钓鱼网站样本分析](https://oraink.com/public/articles/109117)

订阅来源：CNCERT风险评估 / 吾爱破解论坛

#### 4. 八巨头联名次日钱跟上：银行业掏250亿美元级预算

八巨头联名与NSA新时间表之后，后量子迁移开始显形为真金白银：多国央行加速推动银行业部署后量子密码，全球银行业或为系统改造最高新增250亿美元网安预算；国内研讨会上产学研确认迁移窗口前移，证券行业跑出首个抗量子密码试点并交出可复制经验。从呼吁到掏预算，这次齿轮咬合的速度以天计。

标签：`security` `network-security` `business`

相关材料：
- [多国央行加快部署后量子密码，银行业或新增数百亿元网安预算](https://oraink.com/public/articles/109214)
- [八巨头罕见联手：AI正在拆掉HTTPS的地基](https://oraink.com/public/articles/109089)
- [8家巨头联名示警：AI正在撬动互联网加密](https://oraink.com/public/articles/109145)
- [“产、学、研、用”四方共话抗量子密码迁移提速](https://oraink.com/public/articles/109232)

订阅来源：互联网安全内参 / 安全客 / 数世咨询 / 看雪学院

**本卷快讯**

· vBulletin曝CVE-2026-137330未授权RCE，PoC已公开（代码卫士 / 绿盟科技CERT / 深信服千里目安全实验室）
· CODESYS曝9.8分漏洞，工业控制器无需密码即可被接管（代码卫士）
· Linux内核Netfilter曝21年漏洞，IPv6分片包可绕过防火墙（安全圈）
· 黑客利用WP Rocket漏洞入侵WordPress站点，无需认证执行代码（奇安信CERT）
· 富士康确认遭WhiteArmor入侵，被索1500万美元，威胁公开数万文件（看雪学院）
· 700万非官方Seedance API诈骗案破获，火山引擎声明转售侵权（安全圈）
· 首部嵌入式OS安全国标GB/T 47689实施，覆盖工控、物联网与低空经济（威努特工控安全）
· 美国国防部零信任延伸至武器系统与OT，分阶段推进落地（互联网安全内参）
· 工信部通报34款APP及SDK违规收集个人信息，限期整改（中国信息安全）
· 勒索组织暗网拍卖英伟达绝密数据，六福集团曝数据事件（火绒安全实验室）
· 复旦白泽复盘LiteLLM投毒：未轮换密钥让开发者凭据被窃（复旦白泽战队）
· 永安在线实测：钓鱼站下架率93.75%，黑产前20分钟变现（永安在线情报平台）

### 今日思考

#### 攻击侧已上了流水线，防守侧的规模化卡在哪里？

**今日信号：** Mandiant把生成式AI攻击定性为规模化实战工具，三种新模式均已落地

**灵砚视角：**  
灵砚视角：报告最重的信息不是攻击者用AI，而是用法的组织形态变了：从个人技巧变成可复用的生产流程。防守若仍按渗透测试的人力密度配置，成本曲线只会加速恶化，安全运营的规模化比模型能力更紧迫。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-05#thought-t1)

#### 连AISI都会把靶场配错，AI攻防能力的可信测量该由谁定？

**今日信号：** AISI五个月搭的靶场被GPT-6.2五小时攻破，成绩却因配置失误失真

**灵砚视角：**  
灵砚视角：测量先于武器。攻防成绩越震撼，越要追问靶场怎么搭：这次失误抬高了攻击起点，下次可能反向低估。行业缺的不是更难的靶场，而是把测量方法拿出来公开评审的机制，否则跑分只会沦为营销素材。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-05#thought-t2)


## 3. 软件与开发者

### 软件与开发者

**关键词：** 后量子密码 / Chrome / TLS 证书

### 今日精要

#### 1. 联名次日：Chrome 定死 P-256，迁移转入执行

八巨头联名才过一天，执行端已经动了起来：Chrome 宣布 2027 年 3 月起停止信任 P-256 ECDSA 证书，同步推进默克尔树证书；Vercel 匹配谷歌时间线，加速在 CDN 部署 P-384 证书并开放测试，其个人站点在后量子就绪度评测拿到 96/100；小众软件同日给出 macOS 与 Windows 的一行配置教程。2027 年 3 月成了旧证书的硬期限，迁移从声明落到证书链与 SSH 配置层。

标签：`后量子密码` `Chrome` `TLS 证书` `Vercel`

相关材料：
- [AI到底破解了什么？一行配置，为 macOS 启用后量子加密](https://oraink.com/public/articles/109479)
- [AI 到底破解了什么？一行配置，为 Windows 启用后量子加密](https://oraink.com/public/articles/109480)
- [We’re accelerating the rollout of P-384 crypto on Vercel CDN based on Google’s new timelines. In 10...](https://oraink.com/public/articles/109483)
- [AI 到底破解了什么？Anthropic、OpenAI 等八大科技巨头罕见发表联合声明，却对细节闭口不谈](https://oraink.com/public/articles/108956)
- [We're testing the rollout of P-384 certificates on Vercel CDN. https://t.co/wUkPIaYw5v now scores 9...](https://oraink.com/public/articles/108975)
- [AI 到底破解了什么？Chrome 开始淘汰旧时代的 HTTPS 加密证书](https://oraink.com/public/articles/109481)
- [On March 2027, P-256 CAs will stop being trusted by Google Chrome. Updated the https://t.co/HGcPB1iD...](https://oraink.com/public/articles/109335)

订阅来源：小众软件 / Guillermo Rauch(@rauchg)

#### 2. MiniMax 用不起，Qwen 单卡跑：国产路线分岔

MiniMax-M4 技术报告展示国产算力的上限打法：2.74T 参数原生多模态模型，在算力仅为英伟达旗舰 13%-20% 的国产芯片上，跑出追平旗舰 GPU 的解码吞吐；用户实测随即泼冷水：token 消耗极快，普通用户已经用不起。同日阿里把路线压到另一头，开源 Qwen4-35B-A3B：35B 总参、3B 激活、原生 1M 上下文，量化后单卡可跑，Vercel AI Gateway 同步上线。能力跨越放缓的当口，成本曲线正在接棒；落到开发者手里，3B 激活加 Apache 2.0 比 2.74T 更先到。

标签：`大模型` `开源权重` `国产芯片` `推理成本`

相关材料：
- [如何用国产芯片做出大参数前沿模型？深度拆解 MiniMax-M4 技术报告](https://oraink.com/public/articles/109190)
- [为什么国产大模型进步放缓了？](https://oraink.com/public/articles/109036)
- [MiniMaxM4不用试了，已经用不起了！](https://oraink.com/public/articles/109397)
- [阿里通义千问开源 Qwen4-35B-A3B：Apache 2.0 权重，35B 总参、3B 激活，原生 1M 上下文，约三分之一体量对标 Qwen3.8-Flash-Next 千问更受关注的果然还...](https://oraink.com/public/articles/109032)
- [Qwen4-35B-A3B now available on AI Gateway](https://oraink.com/public/articles/109140)

订阅来源：CSDN / 掘金本周最热 / meng shao(@shao__meng) / Vercel News

#### 3. Meta 用 AI 审计 AEGIS：密码没破，实现先漏了

Meta 用多 AI 交叉验证的密码分析框架复核 AEGIS-128L，核心洞察反直觉：变动输入的位置比变动量更关键，安全边际的测量精度因此大幅提升。结论分两层：全强度下该标准密码依然安全；但其开源实现存在漏洞，团队已提交修复补丁。在八巨头对 AI 密码学进展闭口不谈的同一周，这是一份可核对的样本——AI 当下真正擅长的是安全测量与实现审计，而非破译标准。

标签：`密码学` `AI 安全` `Meta`

相关材料：
- [Using AI to Expand the Cryptanalytic Frontiers of AEGIS-128L](https://oraink.com/public/articles/108955)

订阅来源：Engineering at Meta

**本卷快讯**

· Vercel Sandbox 开启 arm64 公测，弹性构建新增 14 vCPU 机型（Vercel News）
· Vercel CLI 支持 OIDC 令牌交换，短期令牌可替代长期个人访问令牌（Vercel News）
· Anthropic 委托 IDC 实测 4 家美企：Claude Code 平均省 46.7% 工时（meng shao）
· Expo 联创开源 Exact：全平台框架专为 AI Agent 而非人类开发者设计（前端充电宝）
· 腾讯混元：Hy4 独立解出 52 个开放数学问题，HyProver 加解 12 个疑难并开源（Hunyuan）
· Rauch 实测 Gemini Neon 后放话：Google 2027 年或夺编程 Agent 第一（Guillermo Rauch）
· Uber 用 Muttloader 生产流量常态压测故障切换，省数千万美元算力成本（meng shao）
· Meta 把 RAG 引入广告推荐建模，算力效率提升 5-10 倍且点击转化显著增长（Engineering at Meta）
· Grok Bot 团队：代码库面向 AI 的非结构化文字多为技术债，附 4 步清理消融法（meng shao）
· WSM 让 Windows 运行 Intel 版 macOS 应用，2 天 2600+ Star（小众软件）
· JetBrains 发布首期 Kotlin 生态安全摘要，公布各组件漏洞修复清单（The JetBrains Blog）
· 前苹果硬件工程师 5 个月 AI 写 30 万行代码上线工具：AI 接走简单活，难题留给人（CSDN）

### 今日思考

#### 硬期限落下后，长尾网站、小型 CA 与内网系统的证书替换成本由谁承担、如何被通知？

**今日信号：** Chrome 给 P-256 定了 2027 年 3 月的死线，Vercel 同步提速 P-384，双平台一行配置教程同日出现。

**灵砚视角：**  
灵砚视角：硬期限的妙处在于把一场猜谜变成一张排期表。八巨头拒绝解释 AI 到底破解了什么，谷歌直接把后果写进信任库：说不出细节的一方，往往是最先行动的一方。头部 CDN 一夜切换，角落里的旧证书才是真正的长尾难题。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-05#thought-t1)

#### 单次任务成本会不会取代参数规模，成为大模型竞争的主要刻度？

**今日信号：** MiniMax-M4 用 13%-20% 的国产算力追平旗舰吞吐却被实测用不起，Qwen4-35B-A3B 以 3B 激活实现单卡可跑。

**灵砚视角：**  
灵砚视角：M4 证明国产算力扛得住前沿规模，Qwen 证明省参数也能对标旗舰，两条路线并不互斥。那份「进步放缓」的分析值得对读：降本增效正在从权宜之计变成行业主线。对普通开发者，Apache 2.0 的 35B/3B 比 2.74T 更可触摸。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-05#thought-t2)


## 4. 前沿科技

### 前沿科技

**关键词：** 开源模型 / 本地部署 / Qwen

### 今日精要

#### 1. Qwen 开源 35B-A3B，Day-0 适配成开源标配

阿里 Qwen 以 Apache 2.0 开源 Qwen4-35B-A3B：总参数 35B、激活仅 3B 的 MoE，原生 1M 上下文，Unsloth 量化后 18GB 内存单卡可跑。配套速度更值得注意：vLLM、SGLang、Ollama、Hugging Face 发布当日全部就位，Artificial Analysis 将其评为 150B 以下智能最优。Day-0 适配正从加分项变成开源标配，本地部署走向默认工程路径，闭源 API 的中低价位空间被进一步挤压。

标签：`开源模型` `本地部署` `Qwen`

相关材料：
- [Appreciate the detailed analysis from @ArtificialAnlys! 🫶 Glad to see Qwen4-35B-A3B is the most int...](https://oraink.com/public/articles/109060)
- [Qnow indeed! 😆 Thanks @sgl_project for the quick support. Run it locally and enjoy. 👀](https://oraink.com/public/articles/109061)
- [Thanks to @UnslothAI for the seamless support. 🫶 Try Qwen4-35B-A3B today!](https://oraink.com/public/articles/109018)
- [Qwen4-35B-A3B from @Alibaba_Qwen is now available on Ollama! Strong coding and agentic skills with...](https://oraink.com/public/articles/109054)
- [Qwen4-35B-A3B is open-weight under Apache 2.0, ready to tackle your real-world tasks! 🎉 ⚡ Qwen4-35...](https://oraink.com/public/articles/109020)
- [Appreciate the awesome day-0 support from @vllm_project! Give it a try! 😎](https://oraink.com/public/articles/109058)
- [Appreciate the awesome day 0 support from @lightseekorg! Happy building. 🙌](https://oraink.com/public/articles/109017)
- [Big thanks to @huggingface for the partnership! The integration ensures developers build with Qwen4-...](https://oraink.com/public/articles/109056)

订阅来源：Qwen(@Alibaba_Qwen) / ollama(@ollama)

#### 2. Figma 画布接入 ChatGPT：聊天框长成工作台

Figma 无限画布正式进入 ChatGPT，OpenAI 与 Figma 双方官方账号同日官宣：团队实时协同、上下文搭建、跨端编辑三类能力上线。对话产品正在长成协作工作台。对 Figma，这是把入口让渡给 ChatGPT，换取数亿用户触达；对 OpenAI，这是继 Canvas 之后又一次把第三方工具装进聊天界面。Canva、Miro 们接下来要算的账是：工具被装进助手之后，独立入口还值多少钱。

标签：`产品集成` `协作工作台`

相关材料：
- [You got it—bringing the Figma canvas into ChatGPT now. https://t.co/1WhKp1tPzg](https://oraink.com/public/articles/108974)
- [Hey ChatGPT, let’s make the infinite canvas more infinite → Collaborate with your team live on the ...](https://oraink.com/public/articles/108954)

订阅来源：ChatGPT(@ChatGPTapp) / Figma(@figma)

#### 3. 联名信墨迹未干，Replit 已把后量子加密设为默认

Replit 宣布自 11 月 30 日起为所有托管应用默认启用后量子混合密钥交换，自定义域名同样覆盖，用户无需手动操作，官方称这是跟进 NSA 新指南的加速落地。前脚是八大巨头联名与 NSA 收紧口径，后脚就有平台把默认配置直接打开：后量子加密正从联名信与时间表走进产品默认项。迁移竞赛的实际节奏快于行业预期，托管层的安全基线被一次性抬高。

标签：`后量子密码` `网络安全`

相关材料：
- [Replit-hosted apps now come with post-quantum encryption by default.](https://oraink.com/public/articles/109070)

订阅来源：Amjad Masad(@amasad)

#### 4. 参议院之后，英伟达又陷 10-Q 延迟与中资伙伴疑云

参议院风波尚未消化，英伟达又添新雷：Semafor 消息称其 10-Q 季报预计延迟提交且原因未明，Marcus 判断将加剧 NVDA 投资者恐慌；同日 CBS 调查曝出其自认证的东南亚核心战略伙伴存在中国政府持股、关联军方并与黑名单实体合作的问题，黄仁勋被指管控失职应当离职。治理与合规疑云正从个案连成片。财报延迟碰上供应链合规曝光，政治周期问题开始侵入财务叙事。

标签：`英伟达` `公司治理`

相关材料：
- [Good lord. A “core strategic partner” for Nvidia partly owned by the Chinese government. Jensen’s g...](https://oraink.com/public/articles/109400)
- [Still no 10-Q. A Black Friday gift for conspiracy theorists everywhere.](https://oraink.com/public/articles/109339)

订阅来源：Gary Marcus(@GaryMarcus)

**本卷快讯**

· Baseten 估值升至 300 亿美元，Scott Wu 预言软件业 12-24 个月剧变（Latent.Space / Scott Wu）
· Browser Use 实测：Ergo 追平 Opus 5.5，浏览器任务成本仅四分之一（Browser Use）
· VoiceArena 会议记录横评：居首的 Zoom 词错率仍约 10%（AI Breakfast）
· Grok 推出 Builders 计划：送 tokens、早期访问与团队直连（eric zakariasson）
· Cognition 发布 Security Bot：自动跟进安全发现修复全流程（Cognition）
· Hugging Face 容器仓库接入 Xet 去重，镜像层上传拉取提速（Julien Chaumond）
· ElevenLabs 峰会展示 ElevenAgents：语音客服铺向七大行业（ElevenLabs）
· Google AI 周报：Gemma 4 生物医疗开源模型与原生音频模型齐发（Google AI）
· Gary Marcus 连发三帖唱空 OpenAI：无护城河，IPO 只谈营收（Gary Marcus）
· Andrew Chen 改写管理定义：管理者产出即团队智能体的产出（andrew chen）
· Kalshi：P=NP 十三月内解决概率约五成，2028 年前 46%（AI Breakfast）
· Suhail 上修判断：18 个月内 AI 承担的设计工作将远超三成（Suhail）

### 今日思考

#### 当开源模型的适配成本趋近于零，闭源 API 在中低价位的收费逻辑还剩下什么？

**今日信号：** Qwen4-35B-A3B 发布当天，vLLM、SGLang、Ollama、Unsloth、Hugging Face 全部完成适配

**灵砚视角：**  
灵砚视角：本地推理链路的 Day-0 化，意味着「够用的智能」边际成本被压到电费级别。闭源厂牌的护城河被压缩到最前沿那一小段，而大多数真实负载并不住在那里。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-05#thought-t1)

#### 治理与合规风险，会否成为算力巨头估值中新的显性折价因子？

**今日信号：** Semafor 称英伟达 10-Q 预计延迟且原因未明，同日 CBS 爆出其核心伙伴涉中国政府持股

**灵砚视角：**  
灵砚视角：参议院风波未消化，财报疑云与供应链合规接连冒头，市场叙事正从算力稀缺滑向算力政治。当垄断供给撞上治理质疑，折价可能比订单波动来得更快。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-05#thought-t2)


## 5. 云计算与企业服务

### 云计算与企业服务

**关键词：** 谷歌云 / GCUL / 跨境结算

### 今日精要

#### 1. BBK 结算从数天到秒级，云账本摸进跨境支付

巴林 BBK 银行用 4 个月把谷歌云通用账本 GCUL 接进核心系统试点：跨巴林、科威特法人实体的结算从数天压到秒级，24/7 原子结算跑通，且不替换原有核心架构。作为中东首个落地项目，它证明云账本已经能碰银行核心业务——代理行体系里以天计的跨境清算，第一次有了按秒计价的替代样本。

标签：`谷歌云` `GCUL` `跨境结算` `金融科技`

相关材料：
- [Modernizing cross-border payment settlement with Google Cloud Universal Ledger](https://oraink.com/public/articles/109344)

订阅来源：Google Cloud Blog

#### 2. 谷歌云跟进 NSA 死线：后量子迁移开始产品化

NSA 刚收紧后量子迁移时间表，谷歌云就交出企业侧答案：全链路 PQC 防护能力已落地，分步实操指南与后续路线图一次配齐，直指「先存后解」的长期威胁。PQC 正从安全议题变成云厂商的销售议题。迁移难度被产品化削平，企业不必再自建密码学团队，代价是把加密信任外包给云。谷歌云这份指南，已把迁移拆成带节点的检查清单。

标签：`PQC` `后量子密码` `谷歌云` `NSA`

相关材料：
- [Moving to post-quantum cryptography: How enterprises can prepare now](https://oraink.com/public/articles/109050)

订阅来源：Google Cloud Blog

#### 3. Play 大屏强制标准背后：谷歌把折叠屏塞进游戏预算

Google Play 面向游戏开发者发布大屏与折叠设备专属质量标准，一口气定下两个 2027 年强制合规节点，并配套引擎层适配支持。这不是体验建议，而是组合拳：引擎先降低适配成本，死线再把多屏质量写进每款游戏的开发预算。大屏从加分项变成门槛后，合规在 2027 年将从建议变成硬约束。

标签：`Google Play` `游戏开发` `折叠屏` `合规`

相关材料：
- [多屏畅玩，无缝切换｜一文详解 Google Play 全新大屏质量标准](https://oraink.com/public/articles/109246)

订阅来源：谷歌开发者

**本卷快讯**

· 谷歌云发布消费者 AI 智能体品牌安全指南，覆盖落地全链路风险（Google Cloud Blog）
· 谷歌云详解托管 Lustre 案例：给 AI 训练推理解存储 I/O 瓶颈（Google Cloud Blog）
· Neo4j Agent 上架谷歌云市场：给 Gemini 多智能体补知识上下文层（Google Cloud Blog）
· bolt.new 上线 Follow-up prompts，构建后一键给扩展建议（bolt.new）

### 今日思考

#### 云账本单行试点跑通后，真正的墙是多行互联还是监管互认？

**今日信号：** BBK 用 4 个月、不换核心架构，把跨境结算从数天压到秒级

**灵砚视角：**  
灵砚视角：秒级原子结算在单行内部早有技术先例，BBK 的看点在于它由云厂商的通用账本驱动、且没动核心系统。但跨境支付的重头戏是行间互信与两国监管，第二家银行进场之前，这仍是效率故事，还不是格局故事。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-05#thought-t1)

#### 当加密迁移变成买来的云功能，中小机构是加速合规还是交出加密主权？

**今日信号：** NSA 时间表刚收紧，谷歌云即发布企业 PQC 迁移指南与已落地防护能力

**灵砚视角：**  
灵砚视角：政策死线与云产品的间隔越短，迁移越可能走外包路线。对大企业是减负，对安全团队是话语权转移：PQC 的最后一公里也许不在密码学里，而在采购合同里。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-05#thought-t2)

## 跨分类洞察

### 共同线索：这些更新正在汇成同一条阅读主线

AI与智能化、网络安全、软件与开发者、前沿科技 看似分散，但对这位用户而言都进入了同一天的阅读预算。分组先保留每个方向的独立判断，再用顶部总题把最相关的前两条主线合并成今天的个人日报入口。

> 今日 53 篇更新 → 18 条信号 + 52 条快讯，其余已替你读过

---

由 **灵砚 Oraink** 自动整理。公开版仅展示摘要、线索与观点，详细内容请跳转到服务内阅读。

<!-- latest daily content ends -->

---

## License

Content in this repository is licensed under CC BY-NC-ND 4.0 unless otherwise noted.
