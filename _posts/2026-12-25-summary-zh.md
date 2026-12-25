---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

{% raw %}
> 从 57 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [从 TLS 漏洞到完整零点击 AirDrop 攻击链](#item-tech-news-1) ⭐️ 8.0/10
2. [上游 anacron 自 2025 年 12 月起被植入后门](#item-tech-news-2) ⭐️ 8.0/10
3. [vLLM v0.36.0 发布：新增模型与多模态支持，改进 FP8/NVFP4 KV 缓存](#item-tech-news-3) ⭐️ 7.0/10
4. [ZeroTier 披露数据安全事件，建议重建网络并迁移设备](#item-tech-news-4) ⭐️ 7.0/10
5. [Arm Hackintosh 搭配 AMD RDNA3 的自定义 Metal 驱动](#item-tech-news-5) ⭐️ 7.0/10
6. [腾讯混元开源 Hy4.1 flash：220B 总参数、12B 激活、1M 上下文](#item-tech-news-6) ⭐️ 7.0/10

**数码与游戏**
1. [《流放之路 2》正式版评测：PC Gamer 称其为史上最佳动作角色扮演游戏](#item-digital-gaming-1) ⭐️ 8.0/10
2. [PC Gamer 2026 年度最佳游戏本：Razer Blade 16 连续两年获奖](#item-digital-gaming-2) ⭐️ 7.0/10
3. [荷兰法院禁止销售 Meta 智能眼镜，Meta 表示将上诉](#item-digital-gaming-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [从 TLS 漏洞到完整零点击 AirDrop 攻击链](https://calif.io/research/airdrop) ⭐️ 8.0/10

安全研究人员公开了一条完整的零点击 AirDrop 攻击链，其起点是一个 TLS 证书解析漏洞。研究指出，iOS 27.3.1 的补丁只把 i == 0 的情况改为致命错误，对 i &gt; 0 的畸形证书仍然静默跳过，因此修复并不完整。该研究属于漏洞分析与利用链演示，而非已确认在野利用的报告。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**「背景」** 零日漏洞指开发者尚不知晓、因而无法及时缓解的安全缺陷，在修复前可被用于零日攻击。据 The Hacker News 报道，研究人员在运行 iOS 27.3、AirDrop 设为“仅限联系人”的 iPhone 18 Pro 上演示了该攻击：一台冒充机主的笔记本电脑发送 PDF，手机接受并打开了它；该报道同时说明，所引用的严重性评级针对证书问题本身，而非建立在其上的 AirDrop 攻击。

**「社区讨论」** 有评论者对 27.3.1 补丁只让 i == 0 变为致命错误、却仍静默跳过 i &gt; 0 的畸形证书感到意外。另有评论者质疑 iOS 的 PDF 查看器为何反复成为此类漏洞的目标，认为它本应被放入沙箱；也有人推测，若此类零日被用于蠕虫式传播，感染速度可能极快。这些均为评论者观点，而非已证实的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Zero-day_vulnerability">Zero -day vulnerability - Wikipedia</a></li>
<li><a href="https://thehackernews.com/2026/12/researchers-exploit-ios-certificate.html">iOS Certificate Flaw Could Let Nearby Attackers Force iPhones to...</a></li>

</ul>
</details>

**标签**: `#security`, `#vulnerability-research`, `#iOS`, `#TLS`, `#exploit-chain`

---

<a id="item-tech-news-2"></a>
### [上游 anacron 自 2025 年 12 月起被植入后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

安全研究人员在审计 Debian 软件包时发现，上游 anacron 的 2.3-46 至 2.3-53 版本被植入了后门，攻击者可借此以 root 身份运行一个与特定 SHA-256 哈希匹配的 4KB 载荷。据社区讨论，Debian 稳定版未受影响（trixie 仍为 2.3-43），但 Ubuntu 26.10 和 Kali Linux 都曾发布过受影响的软件包。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「背景」** oss-security 的公告称，该后门是在审计 Debian 软件包时发现的，影响范围为 anacron 2.3-46 至 2.3-53，可让攻击者以 root 身份执行一个与特定 SHA-256 哈希匹配的 4KB 载荷。据外部报道，Debian 安全团队已撤销该改动，并在不稳定分支 Sid 发布了 anacron 2.3-53.1；Ubuntu 26.10 中的受影响构建为 2.3-50ubuntu1。

**「影响」** Debian 稳定版用户不受影响，但运行 Debian testing 或 sid、Ubuntu 26.10 以及 Kali Linux 的用户应检查所安装的 anacron 版本是否落在 2.3-46 至 2.3-53 区间，并升级到已修复的构建。

**「社区讨论」** 有评论者质疑这样一个老旧稳定软件包为何会合入如此大的改动，怀疑审核流于形式；也有人指出 anacron 的原始上游早已停止维护，Debian 自行接管了该分支，其他发行版（如 Fedora）依赖的是 cronie。另有评论者认为，由于载荷从 /tmp 读取，攻击者至少需要具备写入文件的能力，因此实际目标尚不明确。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss-security - backdoor in upstream anacron since Dec 2025</a></li>
<li><a href="https://tproger.ru/news/google-nawla-bekdor-v-anacron-zatronuta-ubuntu-26-10-no-ne-deb">Бэкдор в anacron : как проверить Ubuntu 26 . 10 и Debian</a></li>
<li><a href="https://citforum.ru/news/49810/">Debian выпустил исправление для anacron после обнаружения...</a></li>

</ul>
</details>

**标签**: `#supply-chain-security`, `#backdoor`, `#linux-packaging`, `#debian`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [vLLM v0.36.0 发布：新增模型与多模态支持，改进 FP8/NVFP4 KV 缓存](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 7.0/10

vLLM 发布 v0.36.0，包含 1,055 个提交和 427 名贡献者（其中 107 名新贡献者）。该版本新增 Qwen4 MoE（覆盖 NVIDIA、AMD ROCm 和 Intel XPU）、Amazon-FMR Ergo、Molmo3 多模态、Cohere Transcribe 2.0 等模型支持，并在 Hopper SM90 上通过 FlashAttention 4 提供原生 FP8-KV 注意力，同时支持全注意力层使用 NVFP4 KV 缓存、滑动窗口层使用 FP8。发布说明还列出 Rust 前端新增 Anthropic \`/v1/messages\` 与 \`/v1/responses/render\` 接口、beam search，以及 CUDA 13.2、ROCm 10.1、CPU 和 XPU 的 wheel 与 Docker 镜像。上述性能数字（如 GLM-5.3-Flash 解码吞吐提升 11.8–12.0%）均为发布说明中的厂商声明，未经独立验证。

github · khluu · 12月25日 10:21

**「背景」** vLLM 是面向大语言模型推理的服务框架，其 KV 缓存精度和注意力后端直接影响显存占用与吞吐，因此每个版本都会针对不同 GPU 架构调整这两部分。v0.36.0 延续了这一方向，把 FP8/NVFP4 KV 缓存和新的注意力后端扩展到更多硬件平台。

**「影响」** 使用 Hopper SM90 或支持 NVFP4 的硬件的部署方可以启用新的 KV 缓存精度选项，但发布说明同时指出，EPLB 与 LoRA 组合使用时会快速失败，且 \`oss-harmony\` 已被移除，依赖这些行为的现有配置需要相应调整。

**标签**: `#vllm`, `#llm-inference`, `#kv-cache`, `#multimodal`, `#gpu-acceleration`

---

<a id="item-tech-news-4"></a>
### [ZeroTier 披露数据安全事件，建议重建网络并迁移设备](https://status.zerotier.com/posts/details/PEAUZTB) ⭐️ 7.0/10

ZeroTier 在其状态页面披露了一起数据安全事件，并建议用户作为预防措施重建 ZeroTier 网络、将所有设备迁移到新网络。所给材料未包含事件的技术细节，因此尚不清楚受影响的数据范围或事件原因。

hackernews · deepspace · 12月25日 02:49 · [社区讨论](https://news.ycombinator.com/item?id=51045551)

**「背景」** ZeroTier 是一种 SD-WAN/VPN 组网服务，用户通过 ZeroTier 网络将设备连接在一起。社区评论指出，ZeroTier 的网络控制器可以自行托管，ZTNet 等项目提供了自托管控制器的 Web 管理界面。

**「影响」** 按 ZeroTier 的建议重建网络意味着现有网络配置和成员关系需要重新建立。评论者指出，免费套餐只允许一个网络，因此用户必须先删除现有网络才能创建新网络，这会让迁移过程更麻烦。

**「社区讨论」** 有评论者建议借此机会改用自托管的 ZeroTier 网络控制器，并称 ZeroTier 客户端无需修改控制器地址即可使用自托管控制器；另一位长期用户表示自己使用自托管的 ZTNet 控制器，并称 ZeroTier 是一款好用的 SD-WAN。也有评论者询问 ZeroTier 是否具备类似 Tailscale Tailnet Lock 的设备审批机制，即要求已在网络中的设备批准新设备加入。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ztnet.network/">ZTNet - Zerotier Web UI Documentation</a></li>

</ul>
</details>

**标签**: `#security`, `#networking`, `#ZeroTier`, `#self-hosting`, `#SD-WAN`

---

<a id="item-tech-news-5"></a>
### [Arm Hackintosh 搭配 AMD RDNA3 的自定义 Metal 驱动](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 7.0/10

Jeff Geerling 记录了一次 Arm Hackintosh 构建：在非 Apple 硬件上运行 macOS，并使用为 AMD RDNA3 GPU 编写的自定义 Metal 驱动。该驱动据称可支持 AMD Polaris、RDNA2 和 RDNA3 独立显卡，属于实验性、动手实践性质的图形驱动项目，而非已发布的通用产品。

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**「背景」** Metal 是 Apple 的图形 API，但并未向 GPU 驱动作者提供公开规范，因此为非 Apple 显卡实现 Metal 支持需要大量逆向工程工作。社区成员 steelbrain 的 metal2vulkan 项目可将 Metal 着色器翻译为 Vulkan 管线，并在 Vulkan 设备之上提供 Metal API，可作为此类驱动的对照与测试资源。

**「社区讨论」** 评论者 steelbrain 指出 Metal 缺少面向驱动作者的规范，并建议用其 metal2vulkan 一致性测试套件验证该驱动。另有评论者分享了在 Hackintosh 上开发 iOS 应用的经历，以及维护者曾因未发布的十核 Mac Pro 而误判 bug 报告的经验。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/steelbrain/metal2vulkan">GitHub - steelbrain / metal 2 vulkan : Translate Metal shaders to Vulkan...</a></li>

</ul>
</details>

**标签**: `#hackintosh`, `#gpu-drivers`, `#metal`, `#arm`, `#reverse-engineering`

---

<a id="item-tech-news-6"></a>
### [腾讯混元开源 Hy4.1 flash：220B 总参数、12B 激活、1M 上下文](https://aihot.news/daily/2026-12-25) ⭐️ 7.0/10

腾讯混元团队发布开源权重模型 Hy4.1 flash 及其 INT4 量化版，已上线 Hugging Face、ModelScope 和 AtomGit。模型总参数 220B（含 63.5B Engram 参数），每 token 激活约 12B，支持文本与图像输入、文本输出，上下文窗口达 1M tokens。

rss · AIHOT 日报 · 12月25日 00:00

**「背景」** Hy4.1 flash 延续了 Hy4 Flash 的 220B 总参数、约 12B 激活参数和 1M token 上下文窗口配置，官方模型卡称其为目前最具成本效益的 Hy 模型。

**「影响」** 对需要长上下文和多模态输入的开发者而言，该模型提供了可自托管的开源权重选项，但 220B 总参数意味着部署仍需较大显存，INT4 量化版可降低这一门槛。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/tencent/Hy4.1-flash">tencent / Hy 4 . 1 - flash · Hugging Face</a></li>
<li><a href="https://mmlong818.github.io/ai-pulse/articles/tencent-hy41-flash-open-weights.html">Tencent open -sources Hy 4 . 1 Flash for faster agent work — Uncle Cat...</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#LLM release`, `#mixture-of-experts`, `#long context`, `#AI supply-chain security`

---

## 数码与游戏

<a id="item-digital-gaming-1"></a>
### [《流放之路 2》正式版评测：PC Gamer 称其为史上最佳动作角色扮演游戏](https://www.pcgamer.com/games/rpg/path-of-exile-2-review/) ⭐️ 8.0/10

PC Gamer 对 Grinding Gear Games 开发的《流放之路 2》（Path of Exile 2）正式版给出高度评价，称其为“史上最伟大的动作角色扮演游戏”。评测指出，游戏采用免费游玩模式，于 2026 年 12 月 11 日发售，拥有超过 30 小时的六幕战役、超过 200 个技能以及深度的构筑自定义系统，并已通过 Steam Deck 验证。评测者认为其带有魂类风格的厚重战斗、精致的画面与丰富的战利品循环，使其区别于《暗黑破坏神》系列。

rss · PC Gamer · 12月24日 18:03

**「背景」** 《流放之路 2》由 Grinding Gear Games 开发并发行，是《流放之路》系列的续作，此前已处于抢先体验阶段约两年。评测者表示自己在抢先体验期间已累计游玩超过 900 小时，如今正式版发布后得以给出最终评价。

**「对玩家的意义」** 游戏采用免费游玩模式，降低了新玩家入门的门槛；同时其战役需要每个赛季重置后重复游玩，适合愿意长期投入的玩家。评测者还提到，前期系统会随等级逐步展开，即使不熟悉复杂构筑机制的玩家也能顺利体验战役。

**标签**: `#Path of Exile 2`, `#action RPG`, `#game review`, `#Grinding Gear Games`, `#free-to-play`

---

<a id="item-digital-gaming-2"></a>
### [PC Gamer 2026 年度最佳游戏本：Razer Blade 16 连续两年获奖](https://www.pcgamer.com/hardware/gaming-laptops/pc-gamer-hardware-awards-the-best-gaming-laptop-of-2026-is-the-razer-blade-16/) ⭐️ 7.0/10

PC Gamer 将 2026 款 Razer Blade 16 评为 2026 年度最佳游戏本，这是该机型连续第二年获得这一奖项。2026 款主要变化是处理器平台从 AMD 换回 Intel，搭载 Core Ultra 9 386H、RTX 5090、32GB LPDDR5x-9600 内存、2TB SSD 和 16 英寸 OLED 屏幕。评测认为其屏幕素质出色，在 Balanced 模式下安静运行时的游戏性能难有对手，但机身较薄限制了 RTX 5090 的完整发挥，生产力表现和续航相比 Ryzen AI 9 HX 370 版本有所下降。该机售价接近 5000 美元，比同等 2025 款贵 400 美元。

rss · PC Gamer · 12月25日 12:00

**「背景」** Razer 在 2025 年重新设计了 Blade 16 的机身，使其成为 PC Gamer 眼中极具吸引力的游戏本，并拿下当年的最佳游戏本奖项。2026 款基本沿用这一设计，核心更新是处理器平台从 AMD 移动 Ryzen 芯片切换回 Intel Panther Lake 平台。

**「对玩家的意义」** 对于追求顶级做工和屏幕体验的买家，2026 款 Blade 16 仍是高端选择，但需要接受接近 5000 美元的价格以及续航和生产力方面的取舍。PC Gamer 同时给出了其他奖项：最佳预算为 Lenovo LOQ 15 Gen 10，最佳 14 英寸为 Asus Zephyrus G14，最佳中端为 MSI Vector 16 HX AI，最佳高性能为 Lenovo Legion Pro 7i Gen 10，最佳 18 英寸为 Alienware 18 Area-51。

**标签**: `#gaming laptops`, `#Razer Blade 16`, `#hardware awards`, `#RTX 5090`, `#OLED displays`

---

<a id="item-digital-gaming-3"></a>
### [荷兰法院禁止销售 Meta 智能眼镜，Meta 表示将上诉](https://www.pcgamer.com/hardware/court-bans-sale-of-meta-smart-glasses-in-the-netherlands-over-large-scale-and-structural-privacy-concerns/) ⭐️ 7.0/10

荷兰一家法院裁定禁止在荷兰销售 Meta 智能眼镜，理由是这些眼镜可能造成“大规模且结构性”的隐私侵害。法院同时禁止 Meta 为训练 AI 模型而处理或使用荷兰居民的录音，违规将面临每日 10 万欧元、最高 1000 万欧元的罚款。Meta 表示将提起上诉，称该裁决基于对其产品和隐私保护措施的错误评估。

rss · PC Gamer · 12月24日 17:36

**「背景」** 据外媒报道，阿姆斯特丹地区法院于周四作出这一裁决，涉及 Ray-Ban Meta 和 Oakley Meta 等带摄像头的智能眼镜。Meta 在回应中强调，其眼镜内置的隐私保护措施“远超任何智能手机”，并符合包括 GDPR 在内的适用法规。

**「影响」** 对荷兰消费者而言，该裁决意味着 Meta 智能眼镜在当地暂时无法合法销售；对 Meta 来说，罚款上限相对其体量有限，但裁决本身反映出监管对智能眼镜隐私问题的压力正在上升。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/technology/2026/dec/24/netherlands-dutch-court-bans-meta-smart-glasses-sales-privacy-concerns">Dutch court bans sale of Meta smart glasses over personal privacy ...</a></li>
<li><a href="https://edition.cnn.com/2026/12/24/europe/dutch-court-meta-smart-glasses-intl">Dutch court orders Meta to stop selling smart glasses over privacy ...</a></li>
<li><a href="https://www.bbc.com/news/articles/cqdrrd642v36o">Sale of Meta smart glasses banned in Netherlands</a></li>

</ul>
</details>

**标签**: `#smart glasses`, `#Meta`, `#privacy`, `#regulation`, `#wearables`

---
{% endraw %}
