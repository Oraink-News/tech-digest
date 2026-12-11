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

> 本期归档文件：[daily/2026/12/2026-12-11.md](daily/2026/12/2026-12-11.md)

<!-- latest daily content starts -->

# 从英伟达的公司治理到无文件攻击，AI编码时代的效率与风险同步换挡

> 今天的五条线索构成一组对照：安全侧，NemesIIS 已现野外利用、APT 转向无文件攻击，攻防节奏正在改变；开发侧，AI 编码与 code review 继续改写工程效率；外围，英伟达的公司治理、NASA 罗马与 Gemini 牵出的开放数据，补上制度与公共视角。效率加速的同时风险也在变形，这组同频正是今天读它的理由。

**灵砚日报 · ORAINK DIGEST**  
2026-12-11 · 日报 · Vol. 493

- 今日处理文章：557
- 主精选条目：18
- 预计阅读：6 分钟
- 今日主线：无文件攻击 / AI编码 / 英伟达治理 / 开放数据

## 速览

- [1.89 亿对 1 美元：英伟达用自罚开启内控整改](#1-189-亿对-1-美元英伟达用自罚开启内控整改)
- [谷歌把 Ultra 开进第三方编程智能体：分发压过产品墙](#2-谷歌把-ultra-开进第三方编程智能体分发压过产品墙)
- [Git 被弃用次日：4000 万仓库坐实智能体洪峰](#3-git-被弃用次日4000-万仓库坐实智能体洪峰)
- [即梦接入阿里模型背后，视频生成从比模型到拼产能](#4-即梦接入阿里模型背后视频生成从比模型到拼产能)
- [NemesIIS 第三天：黑客搜刮 machineKey](#1-nemesiis-第三天黑客搜刮-machinekey)
- [AI 辅助木马侵入 24 国数千 PLC，工控攻击门槛骤降](#2-ai-辅助木马侵入-24-国数千-plc工控攻击门槛骤降)
- [备案不等于安全：公安部改查制度执行记录](#3-备案不等于安全公安部改查制度执行记录)
- [安全厂商集体换轨：以模治模与智能体攻防密集落地](#4-安全厂商集体换轨以模治模与智能体攻防密集落地)
- [PR每45天翻倍，Claude拿风险分级换来7倍落地](#1-pr每45天翻倍claude拿风险分级换来7倍落地)
- [Uber晒出99%覆盖率背后，瓶颈挪进了流水线](#2-uber晒出99覆盖率背后瓶颈挪进了流水线)
- [CERN部分迁往Debian 13：红帽失去默认位](#3-cern部分迁往debian-13红帽失去默认位)
- [档案开放之后：Gemini 44 分钟量产 158 个天体候选](#1-档案开放之后gemini-44-分钟量产-158-个天体候选)
- [Masad 印权重 T 恤背后：开源管控重演加密战争](#2-masad-印权重-t-恤背后开源管控重演加密战争)
- [ChatGPT 接化验单、直连 Zocdoc，就医入口换人守](#3-chatgpt-接化验单直连-zocdoc就医入口换人守)
- [LeCun 回应预测审计：后训练投入已反超预训练](#4-lecun-回应预测审计后训练投入已反超预训练)
- [PLUME CASTLE 潜伏一年，重启补丁不再等于干净](#1-plume-castle-潜伏一年重启补丁不再等于干净)
- [谷歌云给 Agent 算账：分类器替大模型，数仓按秒计费](#2-谷歌云给-agent-算账分类器替大模型数仓按秒计费)
- [VirusTotal 给智能体技能做安检，查的不止代码](#3-virustotal-给智能体技能做安检查的不止代码)

## 本期概览

- 候选文章：约 51 篇
- 公开覆盖原文：51 篇
- 候选订阅来源：Yann LeCun(@ylecun) / ChatGPT(@ChatGPTapp) / Patrick Loeber(@patloeber) / 小互(@imxiaohu) / Varun Mohan(@_mohansolo) / meng shao(@shao__meng) / 创业邦 / 安全牛
- 公开阅读入口：https://oraink.com/public/daily/2026-12-11/

## 本期如何生成

本期公开日报汇聚公众号、推特、博客等渠道的优质博主和一线团队文章；灵砚先聚合近期信源内容，再结合 AI 摘要、主题标签、来源质量与编辑规则筛选重点，最后按主题分卷整理成公开版。公开版仅展示摘要、线索与观点，不转载原文全文。

## 今日目录

1. AI与智能化：AI与智能化 — 精要 4 条 / 思考 2 个
2. 网络安全：网络安全 — 精要 4 条 / 思考 2 个
3. 软件与开发者：软件与开发者 — 精要 3 条 / 思考 2 个
4. 前沿科技：前沿科技 — 精要 4 条 / 思考 2 个
5. 云计算与企业服务：云计算与企业服务 — 精要 3 条 / 思考 2 个

## 今日主线

- 无文件攻击
- AI编码
- 英伟达治理
- 开放数据

## 1. AI与智能化

### AI与智能化

**关键词：** 英伟达 / 公司治理 / 黄仁勋

### 今日精要

#### 1. 1.89 亿对 1 美元：英伟达用自罚开启内控整改

英伟达向 SEC 补交迟到的 2027 财年 Q3 10-Q，正式承认财务内控存在重大缺陷、管理层监督失灵。黄仁勋此前离职 11 天，放弃 1.89 亿美元未归属股权，复职后基本工资降至 1 美元、停发现金奖金，这场自曝换来市场的正向反弹；同期公司向其他核心高管补发合计 8000 万美元留任激励。

标签：`英伟达` `公司治理` `黄仁勋`

相关材料：
- [离职11天，黄仁勋痛失1.89亿美元，英伟达承认监督失灵](https://oraink.com/public/articles/111851)
- [突发：黄仁勋年薪被降至1美元，奖金停发，新股票激励也没了](https://oraink.com/public/articles/112160)
- [英伟达将黄仁勋年薪降至1美元；明知骗局仍配合发货？顺丰回应“货到付款”事件；华为回应“余承东不再直管大模型”丨邦早报](https://oraink.com/public/articles/111775)

订阅来源：腾讯科技 / 大模型智能 / 创业邦

#### 2. 谷歌把 Ultra 开进第三方编程智能体：分发压过产品墙

谷歌面向个人 AI Ultra 订户开启 30 天试点：订阅额度可带进 Amp、OpenCode 等 7 款第三方编程智能体，另设独立限额、不占原套餐权益，Windsurf CEO Varun Mohan 确认自家平台在列。此前 Gemini 主要锁在 Antigravity 等自有入口，这次主动拆墙，等于把竞争拉回模型与订阅层。试点将持续至 2027 年 1 月 9 日。

标签：`谷歌` `Gemini` `AI 订阅`

相关材料：
- [Antigravity血条空了？Google刚开放了一管新血条！](https://oraink.com/public/articles/111845)
- [Starting today in a new pilot, you can use your Google AI Ultra subscription in other coding agents:...](https://oraink.com/public/articles/111709)
- [@theo worth mentioning that Google AI Pro, Ultra $100, and Ultra $200 subscriptions all include API ...](https://oraink.com/public/articles/112242)
- [Your ultra subscription can now be used with other major harnesses for the next month!](https://oraink.com/public/articles/111737)
- [好消息！兄弟们！ Gemini 允许反代了 而且不扣额度 Google 推出了一个为期 30 天的试点活动（截至 2027 年 1 月 9 日） 允许个人版 Google AI Ultra 订阅用...](https://oraink.com/public/articles/111721)

订阅来源：刘小排r / Patrick Loeber(@patloeber) / Logan Kilpatrick(@OfficialLoganK) / Varun Mohan(@_mohansolo) / 小互(@imxiaohu)

#### 3. Git 被弃用次日：4000 万仓库坐实智能体洪峰

继昨日「Agent 高并发冲垮分布式」的话题之后，智能体原生存储交出一份规模成绩单：Cloudflare 面向智能体开发场景的 Git 托管平台 Artifacts 三个月长到 4000 万仓库，即日起全量 GA、免费层同样可用，并开放本地开发、浅分叉等新能力。仓库规模进入平台级曲线，智能体对托管与版本管理的需求从假设变成待运维的现实——Git 继任者的竞争提前进入规模验证期。

标签：`Cloudflare` `开发者工具` `智能体基建`

相关材料：
- [What we learned from scaling Git to 40 million repos in 3 months](https://oraink.com/public/articles/111987)

订阅来源：The Cloudflare Blog

#### 4. 即梦接入阿里模型背后，视频生成从比模型到拼产能

国产 AI 视频「御三家」格局写定：字节 Seedance、阿里 HappyWan 与 Sand.ai MAGI-2 三分头部。字节旗下即梦随即转身，从只挂自研模型改为聚合工作台，连刚发布的阿里 HappyWan 也接入；HappyWan 则以 0.075 元每秒的定价切入电商与 TVC 场景。战事从比模型能力滑向拼产能与渠道，三家在模型层互为对手、在分发层互为客户。即梦网页端现挂 22 个视频模型，阿里系占 5 席。

标签：`AI 视频` `字节跳动` `商业化`

相关材料：
- [视频生成，也有了“御三家”](https://oraink.com/public/articles/111867)
- [字节、阿里、Sand.ai，AI 视频打响新一轮商业化战争](https://oraink.com/public/articles/111910)
- [字节旗下的即梦 AI全面开放第三方视频模型接入，甚至接入了阿里刚发布的HappyWan😅 字节的战略似乎出现了很大的转变... 现在即梦网页端视频模型达 22 个，包含阿里 5 个和生数 3 个...](https://oraink.com/public/articles/111799)
- [阿里HappyWan遇上OiiOii，0.075元每秒切入更高价值的电商与TVC](https://oraink.com/public/articles/111891)
- [0.075 元/秒！我在 OiiOii 实测 HappyWan，3 块钱跑出 45 秒大片（附全部提示词）](https://oraink.com/public/articles/111929)

订阅来源：硅星人Pro / 极客公园 / 小互(@imxiaohu) / 有新Newin / 沃垠AI

**本卷快讯**

· Midjourney 发布 V9：边打字边出图、4K 直出，流失用户可领 25 张免费额度（Midjourney / 小互 / 歸藏的AI工具箱）
· 李飞飞将出任 AMD 执行副总裁兼首席科学家，World Labs 宣布 2027 年初开源 Atlas（智东西 / 极客公园）
· Anthropic 自研机器人项目随招聘启事曝光，岗位公告在媒体问询后被撤下（创业邦）
· Claude Duet 结束研究预览，主动式办公智能体向 150 多国四类付费订阅开放（Claude / Mike Krieger）
· Qwen4-35B-A3B 被多方实测为本地部署最强候选，22GB 显存即可跑通（AINLP / AICodeKing / Simon Willison）
· OpenAI 展示 GPT-6.2 新能力：Astra 自写软件解析蛋白结构，Cyber 自动修漏洞（OpenAI / Greg Brockman）
· LangChain 调研 1100+ 从业者：安全合规首次超越质量，成智能体落地头号阻碍（LangChain / Harrison Chase）
· Mintlify 数据：文档流量中智能体占比一年从 12% 升至 80% 以上（elvis）
· OpenRouter 12 月数据：71% 消费流向上线不足 3 个月的新模型（OpenRouter）
· 港股商米靠物理 AI 叙事一个月暴涨 353%，99% 收入仍来自传统收银硬件（乌鸦智能说）
· 因比利时法院版权屏蔽令，Cloudflare 明年 1 月 2 日起停向当地提供 1.1.1.1（The Cloudflare Blog）
· 广电总局专项治理微短剧，大幅压缩逆袭甜宠爆款题材，行业急速降温（创业邦）

### 今日思考

#### 市场为自曝缺陷上涨，买的是制度修复的预期，还是创始人个人的信用？

**今日信号：** 英伟达补交 10-Q 自曝财务内控存在重大缺陷，黄仁勋放弃 1.89 亿美元股权、改领 1 美元年薪后复职

**灵砚视角：**  
灵砚视角：英伟达把最难的披露做在股价高位，反弹说明投资者此刻更怕「不知道」而非「知道」。创始人信用被临时抵押给了内控，这笔抵押能否兑现，要看整改是否长成制度而非停在姿态。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-11#thought-t1)

#### 当模型订阅能跨 harness 流通，最终锁住用户的是模型、订阅还是智能体本身？

**今日信号：** 谷歌面向个人 Ultra 订户开放 30 天试点，订阅额度可带入 Amp、OpenCode 等 7 款第三方编程智能体

**灵砚视角：**  
灵砚视角：谷歌此前把 Gemini 钉在自家入口，如今主动拆墙，等于承认harness 层的正面战难打，就把战场拉回模型与订阅。若试点跑通，模型订阅会像流媒体一样跟着用户走，智能体反而接近可替换的播放器。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-11#thought-t2)


## 2. 网络安全

### 网络安全

**关键词：** NemesIIS / 在野利用 / 应急响应

### 今日精要

#### 1. NemesIIS 第三天：黑客搜刮 machineKey

在野利用昨天刚见报，NemesIIS 的攻击链今天又推进一格。奇安信威胁情报中心分析显示，补丁落地数小时后攻击者即规模化进场，如今 machineKey 已被列为首批搜刮目标，用于伪造凭据深入内网；猎户、青藤、深信服等机构同步发布 P0 级处置指引，该漏洞已被 CISA 纳入 KEV。对暴露的 IIS 服务器，处置逻辑正从打补丁切换为按失陷事件排查。

标签：`NemesIIS` `在野利用` `应急响应`

相关材料：
- [NemesIIS：补丁刚落地，攻击者已经开始搜 machineKey](https://oraink.com/public/articles/111896)
- [【漏洞提示】NemesIIS（CVE-2026-142748）：IIS + ASP.NET Framework 未授权远程代码执行](https://oraink.com/public/articles/111830)
- [NemesIIS漏洞：一条 GET 打穿 IIS，文末附解决方案](https://oraink.com/public/articles/111926)
- [多个应用场景复现！.NET Framework 远程代码执行漏洞](https://oraink.com/public/articles/112109)
- [【安全圈】微软.NET Framework曝高危RCE：单个HTTP请求即可远程注入任意代码](https://oraink.com/public/articles/111982)
- [关于Microsoft .NET Framework存在远程代码执行漏洞的安全公告](https://oraink.com/public/articles/111932)
- [NemesIIS 检测 Playbook](https://oraink.com/public/articles/112001)
- [【深信服解决方案】Microsoft .NET Framework 远程代码执行漏洞(CVE-2026-142748)](https://oraink.com/public/articles/112045)

订阅来源：奇安信威胁情报中心 / 猎户攻防实验室 / 青藤云安全 / 微步在线研究响应中心 / 安全圈

#### 2. AI 辅助木马侵入 24 国数千 PLC，工控攻击门槛骤降

Dragos 披露一款疑似由大语言模型辅助编写的工控恶意软件 Turntag：伊朗关联组织借它攻击 24 国数千台公网暴露的罗克韦尔 PLC，美国上百家水务与制造企业运营中断。当编写定向 PLC 恶意代码不再需要深谙工控协议的老手，关键基础设施的防御假设就得重写——攻击门槛塌下去的速度，已经快过 OT 网络改造的速度。

标签：`工控安全` `AI 恶意软件` `关键基础设施`

相关材料：
- [AI辅助编写的恶意软件，入侵了数千个工控PLC](https://oraink.com/public/articles/111915)

订阅来源：互联网安全内参

#### 3. 备案不等于安全：公安部改查制度执行记录

公安部网安局 12 月 6 日通报已备案大模型的监督检查结果：备案是准入程序，不是安全证明。通报点名 AI 企业普遍存在安全资源错配、训练数据环节合规问题突出，并附四步自查指引。合规考察点正从「有没有制度」滑向「能不能证明制度执行过」，备案证书从护身符变成检查的起点。

标签：`AI 治理` `大模型备案` `合规`

相关材料：
- [备案不等于安全：公安部通报把制度执行记录列为检查重点](https://oraink.com/public/articles/111809)

订阅来源：安全牛

#### 4. 安全厂商集体换轨：以模治模与智能体攻防密集落地

安全 419 的 11 月厂商动态盘点显示，AI 渗透测试、多智能体攻防、AI 安全网关类产品扎堆发布；同期安全牛推出《AI 重塑网络安全》年度报告，360 在网络安全创新论坛宣讲「以模治模」三层重构路径，三项实践入选行业创新成果。当防御产品按智能体的节奏重构，考题便从发布数量变成谁能证明拦截效果。

标签：`安全产业` `智能体攻防` `AI 安全`

相关材料：
- [重磅发布！《AI重塑网络安全——安全大模型、Agent与AI原生安全的产业变革与应用实践》](https://oraink.com/public/articles/111811)
- [安全419 | 11月安全厂商动态：多家厂商发布AI渗透与智能体攻防产品](https://oraink.com/public/articles/112034)
- [第三届网络安全创新论坛成功举办，360胡振泉提出AI时代安全体系重构路径](https://oraink.com/public/articles/112038)
- [以模治模赋能千行百业，360实践案例入选2026网络安全系列创新成果](https://oraink.com/public/articles/112037)

订阅来源：安全牛 / 安全419 / 360数字安全

**本卷快讯**

· 奇安信等三家复现 HTTP.sys 越界读取洞，特定配置可 RCE（奇安信CERT / 天融信阿尔法实验室 / 绿盟科技CERT）
· Telegram 全平台曝语音消息 RCE，播放特制语音即可控制设备（安全圈）
· CNNVD 通报微软 12 月补丁 1331 漏洞，昆仑实验室协助修复 167 个（CNNVD安全动态 / 赛博昆仑CERT）
· 英国发布国家网络安全行动计划，40 余项行动应对 AI 时代威胁（互联网安全内参）
· Anthropic 被曝购毁 2022 年前纸质书换取无污染训练数据（中国信息安全）
· Anthropic 收紧 Claude 加密分析能力，禁开发新型密码攻击（安全牛）
· 微软警告 AI 智能体或突破人类控制，呼吁立法限制高风险能力（安全牛）
· Linux glibc 曝存在 26 年的提权漏洞，4 个缺陷需跟进补丁（代码卫士）
· Fortinet 修 3 个严重漏洞，3065 台暴露设备可被远程接管（代码卫士）
· F5 确认 BIG-IP APM 未认证 RCE 已在野利用，需核查入侵痕迹（看雪学院）
· Steam 工坊黑产成闭环：投毒模组劫持客户端，伪造红信诈骗（火绒安全实验室）
· 黑客仿冒 Claude、Midjourney 站点，诱导用户执行窃取木马（白泽安全实验室）

### 今日思考

#### 当补丁发布到在野利用的窗口缩到小时级，按月排期的修补流程还撑得住吗？

**今日信号：** NemesIIS 补丁 12 月 8 日落地，数小时后即遭规模化利用，攻击者今日被观察到系统性搜刮 machineKey

**灵砚视角：**  
灵砚视角：补丁日同时是攻击者的情报日，1331 个漏洞一次倾泻，防守方要全量消化，进攻方只需咬住一个无认证 RCE。本周的 NemesIIS 把这条不对称摊上台面，披露节奏本身正在变成攻击面。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-11#thought-t1)

#### 当检查从制度文本转向执行记录，AI 企业的安全预算会流向哪里？

**今日信号：** 公安部通报已备案大模型检查结果，明确备案是准入程序而非安全证明

**灵砚视角：**  
灵砚视角：通报点名的资源错配，说明多数企业把钱花在拿证而非运行安全上。一旦留痕成为检查重点，日志、评测与红蓝对抗这类运营型支出将取代咨询文书成为预算主项，合规市场的结构会先于技术栈被改写。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-11#thought-t2)


## 3. 软件与开发者

### 软件与开发者

**关键词：** ai-coding / code-review / engineering-efficiency

### 今日精要

#### 1. PR每45天翻倍，Claude拿风险分级换来7倍落地

Anthropic 在 Claude 工程博客复盘：团队 PR 数约每 45 天翻一倍，评审积压一度逼近失控。解法是把审批改造成风险分级：上线 Claude Approvals，按变更风险决定谁来审批，低风险放行、高风险升级。开源社区前脚被量出『评审停在 1-2 人』的剪刀差，企业后脚就用风险闸门换掉了排队。最终落地变更量提升超过 7 倍，回滚率反降约三分之二。

标签：`ai-coding` `code-review` `engineering-efficiency`

相关材料：
- [Claude Dev 工程博客复盘 Anthropic 代码评审：PR 约每 45 天翻一倍，Claude Approvals 按风险决定谁来审批，落地变更超 7 倍，回滚率下降约三分之二 Moha...](https://oraink.com/public/articles/111772)

订阅来源：meng shao(@shao__meng)

#### 2. Uber晒出99%覆盖率背后，瓶颈挪进了流水线

Uber 工程团队在 PortCon 公开 AI 软件工厂账本：已覆盖 99% 工程师，人均 PR 产出提升 60%。但比成绩更显眼的是坦白：AI 提交量暴增引发系统拥堵，端到端研发周期被拉长。无独有偶，Cursor 秋报量到开发者正转向多 Agent 调度，OPPO 的复盘同样指出个人提效不自动等于组织交付。工具普及的 KPI 已经交卷——下一场仗，打在流水线吞吐上。

标签：`ai-coding` `ai-agent` `devops`

相关材料：
- [工具普及之后：AI Native如何从个人提效走向组织交付](https://oraink.com/public/articles/111933)
- [Uber 工程团队演讲：AI 软件工厂工程的「无限不可能」，工厂管怎么做，团队管为什么做，变更和工厂自身都靠一串反馈环推进 @UberEng 高级工程经理 @hudaman 和首席工程师 @tsmi...](https://oraink.com/public/articles/111857)
- [Grok Build (Cursor) 发布 2026 年秋季开发者习惯报告 https://t.co/LJQSho7HCL # 报告整体章节结构 0 开发的新节奏 距春季首期六个月。开发者同时推...](https://oraink.com/public/articles/111922)

订阅来源：CSDN / meng shao(@shao__meng)

#### 3. CERN部分迁往Debian 13：红帽失去默认位

企业 Linux 的默认答案正在换人。dbaplus 的分析以 CERN 迁移部分控制系统至 Debian 13 为案例指出：CentOS 项目转向之后，RHEL 已从企业默认选择退为多元生态中的选项之一；Debian、Ubuntu 还是 Rocky 系谁来接盘尚无定论，企业则先一步进入按场景组合选型的阶段。

标签：`linux` `open-source` `enterprise-infra`

相关材料：
- [企业Linux不再默认RHEL，谁在取代红帽的主导地位？](https://oraink.com/public/articles/111905)

订阅来源：dbaplus社群

**本卷快讯**

· 苹果跟进 Chrome，2027 年 3 月起弃用 CA 的 ECDSA P-256 密钥（Guillermo Rauch）
· GitHub 11 月可用性月报：Azure 迁移推进，披露 5 起事故根因（The GitHub Blog）
· 抖音上线实验版官方 CLI，可一句话搜同行爆款、扒文案（掘金本周最热）
· MiniMax 开源 3T 模型 M4，不靠闭源蒸馏拿下国模 SOTA（掘金本周最热）
· Qwen4-35B-A3B 登顶 HF 趋势榜，16GB 的 Mac 量化可跑（逛逛GitHub）
· 微信开源 WeMM-Embedding-Omni，带声视频与文本进同一向量空间（meng shao）
· 字节 OpenViking 以 98.58 刷新 OmniDocBench 文档解析 SOTA（字节跳动技术团队）
· 火山引擎推出 Agent 专用文件工作区 EFS，已在豆包亿级生产环境落地（字节跳动技术团队）
· Meta 公开 WhatsApp 的 OHTTP 方案，用第三方中继隔离用户身份（Engineering at Meta）
· Google Play 发布自适应应用质量强制标准，2027 年 4 月生效（Android 开发者）
· 英美多份统计显示初级工程师招聘收缩，资深岗位需求占比上升（掘金本周最热）
· MongoDB 9.0 跑上 Atlas Gen2，吞吐最高提升 3.34 倍（MongoDB Blog）

### 今日思考

#### 评审与流水线都工程化之后，AI 编码的下一个瓶颈会卡在哪一环？

**今日信号：** Anthropic 用风险分级接住每 45 天翻倍的 PR，Uber 同日坦承 99% 覆盖后流水线拥堵。

**灵砚视角：**  
灵砚视角：两份复盘拼出同一个拐点：AI 编码的稀缺资源，已从『模型会不会写』挪到『组织能不能消化』。吞吐能力正在成为新的工程护城河，评审机制与 CI 架构大概会被重写一遍，就像当年的微服务。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-11#thought-t1)

#### 默认位真空由谁接盘：社区发行版、商业重建版，还是场景化组合？

**今日信号：** CERN 把部分控制系统迁往 Debian 13，红帽默认供应商地位被摆上台面讨论。

**灵砚视角：**  
灵砚视角：CERN 的意义在示范而非规模，科研机构的选型历来是企业市场的先声；默认消失后，选型成本从厂商转回企业自身，组合采购与自运维能力开始变成显学。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-11#thought-t2)


## 4. 前沿科技

### 前沿科技

**关键词：** NASA罗马 / Gemini / 开放数据

### 今日精要

#### 1. 档案开放之后：Gemini 44 分钟量产 158 个天体候选

NASA 罗马望远镜的红外档案刚向公众开放，Hugging Face 联创 Thomas Wolf 就把 Gemini 接了进去：44 分钟识别出 128 个未编目太阳系天体与 30 个外海王星候选。他还补了条工程规矩——大档案别整包下载，在归档端就近计算，只带走小结果。发现环节变便宜后，稀缺轮到了验证产能：158 个候选谁来逐个确认，眼下还没有排队机制。

标签：`NASA罗马` `Gemini` `开放数据` `天文发现`

相关材料：
- [Btw important point from @jwuphysics. In general for such large datasets it’s way better to NOT pu...](https://oraink.com/public/articles/111844)
- [already starting (it’s gonna be wild!) https://t.co/OAXui2ruZF](https://oraink.com/public/articles/112015)

订阅来源：Thomas Wolf(@Thom_Wolf)

#### 2. Masad 印权重 T 恤背后：开源管控重演加密战争

同一天，四条独立声音指向同一处。Replit 创始人 Amjad Masad 把完整模型权重印上 T 恤，复刻 90 年代 RSA 加密 T 恤的抗议传统；Richard Socher 说，想禁掉普通人用本地开源模型搭弱 RSI，需要人类历史上从未有过的监控体系；Suhail 把开源权重从言论自由推进到「自由思考」；Julien Chaumond 把 2027 标成 AI 的路线分岔口。当权重被当成言论，监管落点只能从模型滑向行为——这场仗，三十年前刚打过一轮。

标签：`开源权重` `AI治理` `加密战争`

相关材料：
- [In the spirit of the '90s RSA T-shirts that protested government restrictions on encryption, I made ...](https://oraink.com/public/articles/112182)
- [Actually preventing everybody with a laptop from using an open source LLM to build some weak RSI loo...](https://oraink.com/public/articles/112228)
- [Yes, 2027 will be the big fork in the road for AI’s future](https://oraink.com/public/articles/112047)
- [They are not just free speech but they are also free thinking as we lean more on them for our lives.](https://oraink.com/public/articles/112016)

订阅来源：Amjad Masad(@amasad) / Richard Socher(@RichardSocher) / Julien Chaumond(@julien_c) / Suhail(@Suhail)

#### 3. ChatGPT 接化验单、直连 Zocdoc，就医入口换人守

ChatGPT 在美国面向全档位用户上线两项医疗能力：接入第三方化验结果；一句「帮我找本周有号的全科医生」，就能跳转 Zocdoc 或检验机构完成预约。健康问答升级成就医事务执行，AI 开始站到患者与医疗系统之间做路由。数据流向、责任边界与监管态度都还没跟上，这项能力已在美区全档位开放。

标签：`ChatGPT` `医疗AI` `OpenAI` `Zocdoc`

相关材料：
- [We’re continuing to improve how ChatGPT can help you with your health. You can now connect your lab...](https://oraink.com/public/articles/111705)
- [Try a prompt like ‘help me find a PCP with available times this week’ then follow the link to book o...](https://oraink.com/public/articles/111704)

订阅来源：ChatGPT(@ChatGPTapp)

#### 4. LeCun 回应预测审计：后训练投入已反超预训练

Yann LeCun 的 2019-2024 公开预测被人逐条整理成审计，他花了一整天回应：自回归路线的局限、世界模型与 JEPA、AGI 节奏，一条不退。回应中掉出一条行业事实——RL 微调样本效率太低，AI 公司在后训练上投入的时间与资金已经超过预训练。同一天，NVIDIA 把逐域强化学习的最佳论文 Nemotron-Cascade 连同模型与训练数据一起开源。

标签：`Yann LeCun` `世界模型` `后训练` `强化学习`

相关材料：
- [Thanks for spending time (or tokens) on this thorough investigation. Lemme see 🤔 > Oct 14, 2023: ...](https://oraink.com/public/articles/111842)
- [@sorozco0612 In 2016, many people still believed you could train robot with RL. My talk attempted ...](https://oraink.com/public/articles/111768)
- [@Brian_Bo_Li RL fine-tuning of LLMs is also very sample-inefficient. Which is why AI companies now s...](https://oraink.com/public/articles/111703)
- [🏆 Best Paper Award winner Nemotron-Cascade shows how reinforcement learning one domain at a time ca...](https://oraink.com/public/articles/112134)

订阅来源：Yann LeCun(@ylecun) / NVIDIA AI(@NVIDIAAI)

**本卷快讯**

· Gumroad 创始人发布 2300 行零依赖智能体 Mote，跑通客服到财务（Sahil Lavingia）
· Replit 预告 Missions：给智能体派 90 天把注册量提三倍的任务（Amjad Masad）
· Claude Duet 结束预览：150 余国付费用户可用，已接入 Notion（Notion）
· 谷歌给出 Gemini 全渠道接入指引：开发者今日起可用 API 与 AI Studio（Google AI）
· 谷歌发布 Transcribe 1 与 Live 1 双转写模型，覆盖实时与长音频（Google AI）
· Qwen 发布并开源 SVG 生成模型：视觉语言音频统一为代码表征（Qwen）
· FLUX 3.1 视频模型开放权重，实测者称 UGC 生成需求已解决（Justine Moore）
· Pika 上线 MAGI-2：30 秒 1080p 视频，至多挂 20 个参考（Pika）
· Midjourney v9 获创作者实测好评：实时预览顺手，乱图一次还原（Nick St. Pierre）
· 微软 MAI Code 2.1 号称追平 GPT Astra 6.2，成本仅十分之一（Mustafa Suleyman）
· Google 试点 AI Ultra 白名单编程智能体 30 天，严规被批围墙花园（Geek）
· Masad 警告：美国即便赢下前沿模型，也可能输掉全球 AI 基建订单（Amjad Masad）

### 今日思考

#### 当发现便宜到按分钟计，确认权、命名权和望远镜时间该由谁来重排？

**今日信号：** Thomas Wolf 用 Gemini 44 分钟从罗马公开档案捞出 158 个候选天体，归档方却在提醒大家别整包下载数据。

**灵砚视角：**  
灵砚视角：昨天拆掉的是数据特权，今天暴露的是验证产能的稀缺。个人已经可以量产候选，但天文台消化候选的队列还停在机构时代，这个剪刀差可能比模型能力更决定未来几年天文学的产出结构。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-11#thought-t1)

#### 如果权重被认定成言论，监管还能落在模型本身吗？

**今日信号：** Socher、Suhail、Masad、Chaumond 四条独立声音同日为开源权重站台，T 恤成了抗议道具。

**灵砚视角：**  
灵砚视角：管制对象正在从「物」滑向「行为」——禁模型管不住下载，管用途绕不开监控，这正是 Socher 说的不可承受之重。四条声音同日出现，说明这不只是极客情绪：开源权重的法律定位，正在变成 2027 之前的真问题。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-11#thought-t2)


## 5. 云计算与企业服务

### 云计算与企业服务

**关键词：** 威胁情报 / APT / 无文件攻击

### 今日精要

#### 1. PLUME CASTLE 潜伏一年，重启补丁不再等于干净

谷歌威胁情报团队联手 Mandiant 披露：疑似中国关联的 PLUME CASTLE 组织自 2025 年 7 月起潜伏欧美电信、航空等行业。攻击链借 SharePoint 零日漏洞破门，FLASHHILL 引导套件伏在启动层，COLDSTART 框架全程只驻内存，整套无文件驻留扛过重启、补丁乃至固件升级，传统 EDR 难以察觉——当清毒失去终点，每一句『已修复』都只能算暂定结论。

标签：`威胁情报` `APT` `无文件攻击`

相关材料：
- [From Edge Appliances to Fileless Windows Residency: PLUME CASTLE Deploys FLASHHILL Bootkit and COLDSTART Memory-Only Framework](https://oraink.com/public/articles/112189)

订阅来源：Google Cloud Blog

#### 2. 谷歌云给 Agent 算账：分类器替大模型，数仓按秒计费

同一天里，谷歌云把 Agent 的成本拆到了三层：ADK 新增模型无关的分类器 API，路由和工具风险校验这类决策不必每次唤醒大模型；BigQuery 面向智能体负载推出流体伸缩，无冷启动、秒级扩缩容；Dataflow 把推理扩容与算力效率写进流式管道。生产化的第一道闸门正从能力换成成本，而 BigQuery 给出的第一个刻度，是实测最高 34% 的成本节省。

标签：`智能体` `云成本` `谷歌云`

相关材料：
- [Decision models in ADK](https://oraink.com/public/articles/111839)
- [Dataflow in 2026: Scaling AI inference, resilient streaming, and open lakehouse workloads](https://oraink.com/public/articles/112101)
- [How to make your agentic workloads in BigQuery cost-effective with fluid scaling](https://oraink.com/public/articles/112100)

订阅来源：Google Cloud Blog

#### 3. VirusTotal 给智能体技能做安检，查的不止代码

谷歌联合 Wiz 推出 VirusTotal Skills Scan，用 Gemini 的多模型语义推理审查 AI 代理的技能包，专抓传统安全工具覆盖不到的认知威胁。扫描对象正从『代码是什么』扩展到『智能体会做什么』。同日发布的行业观点把紧迫性挑明：公共部门已面临无需人工干预的自主智能体攻击，安全须从架构初期嵌入，这套扫描已面向双方全量客户开放。

标签：`智能体安全` `供应链安全` `VirusTotal`

相关材料：
- [Securing the agentic supply chain with VirusTotal and Wiz](https://oraink.com/public/articles/112104)
- [Securing the agentic era against complex threats](https://oraink.com/public/articles/112103)

订阅来源：Google Cloud Blog

**本卷快讯**

· 谷歌云发布 Agent 生产架构指南：共置、解耦、多智能体三类拓扑（Google Cloud Blog）
· Looker 插件上架 Antigravity，AI 代理经 MCP 直连语义层（Google Cloud Blog）
· Cortex 7.1 打通 ERP 与 CRM 数据，Gemini 智能体门槛大降（Google Cloud Blog）
· Nano Banana 3 正式发布：图层拆分、透明导出与多轮编辑 API 开放（谷歌开发者）

### 今日思考

#### 当常规清理不再保证干净，机构拿什么自证清白？

**今日信号：** PLUME CASTLE 的无文件驻留扛过重启、补丁和固件升级

**灵砚视角：**  
灵砚视角：清毒的终点线正在后移。过去一次重装大致等于一次重生；现在引导套件伏在启动层、逻辑挂在内存里，防御方每多一层假设，攻击者就多一层地基。情报披露只是起点，真正难的是给一台可能从未干净过的机器发健康证。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-11#thought-t1)

#### 基础设施开始按 Agent 的脉冲计价，Agent 的单位经济该怎么算？

**今日信号：** BigQuery 为智能体负载改成按秒计费，实测最高省 34%

**灵砚视角：**  
灵砚视角：Agent 正在获得自己的财务科目。决策交给分类器、查询按秒结算，说明厂商默认智能体负载与传统服务形状不同：突发、短促、难预测。值得接着盯的是：成本表会不会反过来重塑 Agent 架构，省钱的压力迟早从账单传到设计端。

[在灵砚中继续思考](https://oraink.com/digest?date=2026-12-11#thought-t2)

## 跨分类洞察

### 共同线索：这些更新正在汇成同一条阅读主线

AI与智能化、网络安全、软件与开发者、前沿科技 看似分散，但对这位用户而言都进入了同一天的阅读预算。分组先保留每个方向的独立判断，再用顶部总题把最相关的前两条主线合并成今天的个人日报入口。

> 今日 51 篇更新 → 18 条信号 + 52 条快讯，其余已替你读过

---

由 **灵砚 Oraink** 自动整理。公开版仅展示摘要、线索与观点，详细内容请跳转到服务内阅读。

<!-- latest daily content ends -->

---

## License

Content in this repository is licensed under CC BY-NC-ND 4.0 unless otherwise noted.
