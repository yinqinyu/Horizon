---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

{% raw %}
> 从 56 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [TLS 证书解析漏洞串起完整零点击 AirDrop 攻击链](#item-tech-news-1) ⭐️ 8.0/10
2. [上游 anacron 自 2025 年 12 月起被植入后门](#item-tech-news-2) ⭐️ 8.0/10
3. [Arm 版 Hackintosh 实现 AMD RDNA3 显卡 Metal 驱动](#item-tech-news-3) ⭐️ 8.0/10
4. [vLLM v0.36.0 发布：新增模型、FP8-KV 注意力与多硬件支持](#item-tech-news-4) ⭐️ 7.0/10

**数码与游戏**
1. [《流放之路 2》正式版评测：PC Gamer 称其为史上最佳动作角色扮演游戏](#item-digital-gaming-1) ⭐️ 8.0/10
2. [PC Gamer 2026 年度最佳游戏本：Razer Blade 16 连续两年夺冠](#item-digital-gaming-2) ⭐️ 7.0/10
3. [Saber CEO 谈《星球大战：旧共和国武士》重制版：原开发商 Aspyr 难以驾驭，项目转交后重新亮相](#item-digital-gaming-3) ⭐️ 7.0/10
4. [荷兰法院禁止销售 Meta 智能眼镜，指其存在“大规模且结构性”隐私风险](#item-digital-gaming-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [TLS 证书解析漏洞串起完整零点击 AirDrop 攻击链](https://calif.io/research/airdrop) ⭐️ 8.0/10

安全研究人员 Calif 公开了一条完整的零点击 AirDrop 攻击链，起点是 TLS 证书解析缺陷：攻击者笔记本可冒充机主，使 AirDrop 在“仅限联系人”设置下接受并打开 PDF，随后再串联多个漏洞实现内核代码执行。研究人员在运行 iOS 27.3 的 iPhone 18 Pro 上演示了该攻击。苹果已在 iOS 27.3.1 中修复证书校验问题（CVE-2026-114015），但研究指出该补丁只把 i == 0 的畸形证书改为致命错误，对 i &gt; 0 的畸形证书仍会静默跳过。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**「背景」** AirDrop 依赖 TLS 证书校验来确认发送方身份，因此证书解析中的缺陷可能被用来绕过“仅限联系人”这一限制。据外部报道，该证书漏洞本身的严重性评级并不涵盖基于它构建的 AirDrop 攻击，而 Calif 的演示显示，冒充机主后手机接受了 PDF 并打开，后续还需三个额外漏洞才能取得设备控制权。

**「影响」** 对仍运行 iOS 27.3 及更早版本的用户而言，攻击者可在“仅限联系人”设置下静默投递文件，因此应尽快升级到 iOS 27.3.1；但研究者的分析表明，该版本对 i &gt; 0 的畸形证书仍会静默跳过，相关校验逻辑可能仍需进一步加固。

**「社区讨论」** 有评论者对 27.3.1 补丁只把 i == 0 设为致命错误、却仍静默跳过 i &gt; 0 的畸形证书表示意外。另有评论者推测，若此类零点击漏洞被用于蠕虫式传播，感染速度可能极快，但这是假设性讨论，并非已观察到的结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/researchers-exploit-ios-certificate.html">iOS Certificate Flaw Could Let Nearby Attackers Force iPhones to...</a></li>
<li><a href="https://gbhackers.com/apple-airdrop-flaw/">Apple AirDrop Flaw Lets Hackers Take Control of iPhones Without...</a></li>

</ul>
</details>

**标签**: `#security`, `#vulnerability-research`, `#Apple`, `#AirDrop`, `#TLS`

---

<a id="item-tech-news-2"></a>
### [上游 anacron 自 2025 年 12 月起被植入后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

据 oss-security 邮件列表披露，上游 anacron 自 2025 年 12 月起被植入后门，受影响版本为 2.3-46 至 2.3-53。据社区评论，Ubuntu 26.10 和 Kali Linux 均发布了受影响版本，而 Debian 稳定版（trixie 为 2.3-43）不受影响。外部报道称该后门属于本地代码执行漏洞，攻击者需能在 /tmp 写入内容并匹配特定 SHA-256 哈希才能触发。目前证据部分来自二手转述，具体细节仍待核实。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「背景」** anacron 是 cron 的补充工具，用于处理机器休眠或关机期间错过的定时任务，常见于桌面和笔记本环境。据社区评论，anacron 原始上游项目被放弃后，Debian 自行维护了分支，其他发行版（如 Fedora）也依赖这一分支。外部报道将该问题描述为本地代码执行后门，触发条件包括在 /tmp 中放置匹配特定 SHA-256 哈希的文件。

**「影响」** 使用 anacron 2.3-46 至 2.3-53 的发行版用户（据评论包括 Ubuntu 26.10 和 Kali Linux）应视为受影响，需检查并升级或移除该包；Debian 稳定版用户不受影响。由于触发需要本地写入 /tmp 的能力，风险主要限于本地攻击者或已获得低权限访问的账户。

**「社区讨论」** 有评论者质疑为何一个庞大且无实际价值的改动会被合并进这个老旧稳定的软件包，怀疑审核流于形式；也有人指出后门由多个环节组成、载荷从 /tmp 读取，因此攻击目标尚不明确。另有评论者提到，可通过邮件地址关联的 IP 日志进一步追查。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package...</a></li>
<li><a href="https://planet.debian.org/">Planet Debian</a></li>

</ul>
</details>

**标签**: `#supply-chain-security`, `#linux`, `#open-source`, `#package-management`, `#vulnerability`

---

<a id="item-tech-news-3"></a>
### [Arm 版 Hackintosh 实现 AMD RDNA3 显卡 Metal 驱动](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

Jeff Geerling 记录了一台基于 Arm 的 Hackintosh 构建，其中包含一个可用的 Metal 驱动，使 AMD RDNA3 显卡能够在 macOS 下工作。该构建运行在 System76 Thelio Astra 工作站上，并搭配 AMD RX 6700 XT 显卡。这是个人动手实践的技术记录，而非苹果或 AMD 官方支持的产品。

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**「背景」** Hackintosh 指在非苹果硬件上运行 macOS，而 Arm 架构加上独立 AMD 显卡的组合需要自行解决 GPU 驱动问题。据 AppleInsider 报道，Geerling 的 Metal 驱动还曾在 AMD Polaris、RDNA2 和 RDNA3 显卡上工作。

**「影响」** 对尝试在 Arm 工作站上运行 macOS 的开发者而言，这一构建表明独立 AMD 显卡的 Metal 支持在非官方路径上可行，但仍属于实验性方案，不能视为受支持的配置。

**「社区讨论」** 评论者 steelbrain 指出 Metal 并未为 GPU 驱动作者提供规范，并建议用其 metal2vulkan 项目中的一致性测试套件验证该驱动。另有评论者回顾了 Hackintosh 在预算有限时用于 iOS 开发的经历，也有人认为苹果硬件本身优秀、问题在操作系统。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://appleinsider.com/articles/26/12/24/arm-hackintosh-with-128-cores-hints-at-what-mac-pro-could-have-been">ARM Hackintosh with 128 cores shows Mac Pro&#x27;s lost potential</a></li>

</ul>
</details>

**标签**: `#hackintosh`, `#GPU drivers`, `#Metal`, `#Arm`, `#macOS`

---

<a id="item-tech-news-4"></a>
### [vLLM v0.36.0 发布：新增模型、FP8-KV 注意力与多硬件支持](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 7.0/10

vLLM 发布 v0.36.0，包含 1,055 个提交和 427 名贡献者（其中 107 名为新贡献者）。该版本新增 Qwen4 MoE（覆盖 NVIDIA、AMD ROCm 和 Intel XPU）、Amazon-FMR Ergo、Molmo3 多模态、Cohere Transcribe 2.0 等模型支持，并在 Hopper SM90 上通过 FlashAttention 4 提供原生 FP8-KV 注意力，同时加入全注意力 NVFP4 KV 缓存与滑动窗口层 FP8 的组合方案。发布说明还列出 NVIDIA 上的多项性能改进（如 GLM-5.3-Flash 专用解码提升 11.8–12.0% 端到端吞吐）、ROCm 10.1 镜像升级至 PyTorch 2.14，以及 Rust 前端对 Anthropic \`/v1/messages\` 和 \`/v1/responses/render\` 的支持。上述性能数字为发布说明中的厂商报告，并非独立测量结果。

github · khluu · 12月25日 10:21

**「背景」** vLLM 是面向大语言模型推理的服务框架，其 KV 缓存精度和注意力后端直接影响显存占用与吞吐，因此每个版本对 FP8、NVFP4 等低精度 KV 缓存以及 FlashAttention、FlashInfer 等后端的支持变化，是部署方评估升级的主要依据。

**「影响」** 使用 Hopper SM90 GPU 的部署方可以启用原生 FP8-KV 注意力，并可将全注意力层的 NVFP4 KV 缓存与滑动窗口层的 FP8 缓存搭配使用，以降低 KV 缓存显存占用。升级时需注意：Rust 前端已移除 \`oss-harmony\`，改用原生 gpt-oss Harmony 渲染器与统一解析器；ROCm 镜像已升级到 PyTorch 2.14 和 ROCm 10.1，依赖版本需同步调整。

**标签**: `#vllm`, `#llm-inference`, `#kv-cache`, `#multimodal`, `#gpu`

---

## 数码与游戏

<a id="item-digital-gaming-1"></a>
### [《流放之路 2》正式版评测：PC Gamer 称其为史上最佳动作角色扮演游戏](https://www.pcgamer.com/games/rpg/path-of-exile-2-review/) ⭐️ 8.0/10

PC Gamer 对 Grinding Gear Games 开发的《流放之路 2》（Path of Exile 2）正式版给出高度评价，称其为“史上最伟大的动作角色扮演游戏”。评测指出，游戏于 2026 年 12 月 11 日发售，采用免费游玩模式，拥有厚重感十足的类魂战斗、六幕战役以及超过 200 个技能带来的深度构筑自定义。评测在 RTX 5090、Intel Core i9 12900K 和 32GB 内存的配置上进行，并确认游戏已通过 Steam Deck Verified 认证。

rss · PC Gamer · 12月24日 18:03

**「背景」** 《流放之路 2》由 Grinding Gear Games 开发并发行，是《流放之路》系列的续作，此前已处于抢先体验阶段约两年。评测者表示自己在抢先体验期间已累计游玩超过 900 小时，如今正式版到来后给出了最终评价。

**「对玩家的意义」** 作为免费游玩作品，玩家无需付费即可体验完整的六幕战役，且游戏已获 Steam Deck Verified 认证，掌机玩家可直接游玩。评测认为其战役节奏与构筑深度足以吸引新玩家尝试，即使不深入研究复杂系统也能顺利通关战役。

**标签**: `#Path of Exile 2`, `#action RPG`, `#game review`, `#Grinding Gear Games`, `#free-to-play`

---

<a id="item-digital-gaming-2"></a>
### [PC Gamer 2026 年度最佳游戏本：Razer Blade 16 连续两年夺冠](https://www.pcgamer.com/hardware/gaming-laptops/pc-gamer-hardware-awards-the-best-gaming-laptop-of-2026-is-the-razer-blade-16/) ⭐️ 7.0/10

PC Gamer 将 2026 款 Razer Blade 16 评为 2026 年度最佳游戏笔记本，这是该机型连续第二年获得这一奖项。2026 款主要变化是处理器平台从 AMD 移动 Ryzen 芯片切回 Intel Panther Lake 的 Core Ultra 9 386H，搭配 RTX 5090、32GB LPDDR5x-9600 内存、2TB SSD 和 16 英寸 OLED 屏幕。编辑认为其 OLED 屏幕素质出色，在 Balanced 模式下安静运行时的游戏表现难有对手，但机身较薄可能限制 RTX 5090 的完整发挥，且价格接近 5000 美元、比 2025 款贵 400 美元，电池续航和部分生产力表现也有所下降。

rss · PC Gamer · 12月25日 12:00

**「背景」** Razer 在 2025 年重新设计了 Blade 16 的机身，使其成为 PC Gamer 眼中极具吸引力的游戏本，并已连续两年拿下年度最佳游戏本称号。2026 款基本沿用这一设计，核心更新是换用 Intel Core Ultra Series 3 平台。

**「对玩家的意义」** 对于追求顶级做工和 OLED 屏幕的买家，2026 款 Blade 16 仍是高端选择，但接近 5000 美元的售价和较弱的续航意味着它更适合预算充足、看重质感与静音游戏体验的用户。

**标签**: `#gaming laptops`, `#Razer Blade 16`, `#hardware awards`, `#RTX 5090`, `#OLED`

---

<a id="item-digital-gaming-3"></a>
### [Saber CEO 谈《星球大战：旧共和国武士》重制版：原开发商 Aspyr 难以驾驭，项目转交后重新亮相](https://www.pcgamer.com/games/rpg/knights-of-the-old-republic-remake-took-5-years-to-resurface-because-it-was-too-big-for-its-original-devs-saber-ceo-says/) ⭐️ 7.0/10

《星球大战：旧共和国武士》重制版在沉寂五年后于本月重新亮相，并放出新预告片。Saber Interactive CEO Matt Karch 在接受 Game File 采访时表示，该项目最初由 Aspyr 负责，但“对 Aspyr 的内部能力来说太大了”，团队“撞上了墙”，因此后来转交给 Mad Head Studios（现 Saber Serbia）。Karch 称这是“史上最大的重制”，也是 Saber 制作过的最昂贵的游戏；从预告片和导演的说法看，重制版将让主角开口说话、保留原版配音演员、不再逐字复述剧情，战斗也不再遵循 D&amp;D 规则。游戏目前仍无确定发售日期，Saber 首席商务官 Steve Allison 表示“希望”能在 2028 年推出。

rss · PC Gamer · 12月24日 21:55

**「背景」** 据维基百科，重制版制作最初于 2021 年在 Aspyr 启动，该工作室此前以移植和重制《星球大战》老游戏闻名，并组建了包含原版 BioWare 开发者的团队（tool-2-1）。2022 年彭博社曾报道，Aspyr 高层对演示版本不满意，决定无限期推迟项目，数月后 Saber 将其转交给 Mad Head Studios。

**「对玩家的意义」** 对期待这款经典 RPG 重制的玩家来说，新预告片和开发者的公开表态是项目仍在推进的积极信号，但 2028 年只是“希望”而非承诺，在出现带确定日期的预告片之前，发售时间仍存在较大不确定性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Star_Wars:_Knights_of_the_Old_Republic_Remake">Star Wars: Knights of the Old Republic Remake - Wikipedia</a></li>

</ul>
</details>

**标签**: `#Star Wars`, `#KOTOR Remake`, `#RPG`, `#game development`, `#Saber Interactive`

---

<a id="item-digital-gaming-4"></a>
### [荷兰法院禁止销售 Meta 智能眼镜，指其存在“大规模且结构性”隐私风险](https://www.pcgamer.com/hardware/court-bans-sale-of-meta-smart-glasses-in-the-netherlands-over-large-scale-and-structural-privacy-concerns/) ⭐️ 7.0/10

荷兰一家法院裁定禁止在荷兰销售 Meta 智能眼镜，理由是这些眼镜可能被用于在他人不知情的情况下进行拍摄，从而造成“大规模且结构性”的隐私侵害。法院同时命令 Meta 不得处理或使用荷兰居民的录音来训练 AI 模型，违反者将面临每日 10 万欧元、最高 1000 万欧元的罚款。Meta 表示将提起上诉，并称该裁决基于对其产品和隐私保护机制的错误评估。

rss · PC Gamer · 12月24日 17:36

**「背景」** Meta 自 2021 年起与 Ray-Ban 合作推出智能眼镜，并与 Oakley 合作生产相关产品，据美联社报道，其 AI 智能眼镜去年销量超过 700 万副。本案由荷兰独立在线安全组织 Offlimits、技术监督机构 Firewall 以及荷兰消费者协会共同提起。

**「对用户的影响」** 该裁决意味着荷兰消费者短期内将无法购买 Meta 智能眼镜，且 Meta 不得将荷兰居民的录音用于 AI 训练；不过 Meta 已表示上诉，裁决的最终执行仍存在不确定性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://edition.cnn.com/2026/12/24/europe/dutch-court-meta-smart-glasses-intl">Dutch court orders Meta to stop selling smart glasses over privacy ...</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/24/netherlands-dutch-court-bans-meta-smart-glasses-sales-privacy-concerns">Dutch court bans sale of Meta smart glasses over personal privacy ...</a></li>
<li><a href="https://www.aljazeera.com/news/2026/12/24/dutch-court-orders-meta-to-halt-sales-of-smart-glasses-over-privacy-fears">Dutch court orders Meta to halt sales of smart glasses over privacy ...</a></li>

</ul>
</details>

**标签**: `#smart glasses`, `#Meta`, `#privacy`, `#legal`, `#AI training`

---
{% endraw %}
