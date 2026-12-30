---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

{% raw %}
> 从 93 条内容中筛选出 14 条重要资讯。

---

**科技新闻**
1. [26 年历史的 glibc 漏洞可无密码获取 root 权限](#item-tech-news-1) ⭐️ 8.0/10
2. [ConfusedTCP：Linux 默认配置下的远程内核内存破坏漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [谷歌披露测试环境遭未授权数据外泄](#item-tech-news-3) ⭐️ 8.0/10
4. [Windows 3.1 移植到 WebAssembly，无需模拟器或虚拟机](#item-tech-news-4) ⭐️ 7.0/10
5. [机密虚拟机内存页的原地私有/共享转换](#item-tech-news-5) ⭐️ 7.0/10

**嵌入式与硬件**
1. [Near Field Supply 推出 $99 开源 16 通道 USB 3.0 逻辑分析仪 Logic Boole 16，支持 MCP 接入 AI 代理](#item-embedded-hardware-1) ⭐️ 8.0/10
2. [安全研究者演示 Starlink 用户终端全链路远程漏洞利用](#item-embedded-hardware-2) ⭐️ 8.0/10
3. [NoModem 开源软件让 ESP32-S3 通过 WiFi 射频实现 4G 连接](#item-embedded-hardware-3) ⭐️ 8.0/10
4. [用双 SiPM 符合探测的 μ 子铃铛装饰](#item-embedded-hardware-4) ⭐️ 7.0/10
5. [开源 Wi-Fi HaLow 路由器固件支持 Heltec RC32-68 与 XIAO ESP32S3](#item-embedded-hardware-5) ⭐️ 7.0/10

**数码与游戏**
1. [索尼更新 PlayStation 隐私政策，允许用个人数据训练 AI](#item-digital-gaming-1) ⭐️ 8.0/10
2. [SteelSeries Aeon Pro 手柄评测：259.99 美元的高端之选](#item-digital-gaming-2) ⭐️ 7.0/10
3. [PC Gamer 上手 Framework 13 Pro：模块化与 Panther Lake 效率获赞，价格与屏幕成短板](#item-digital-gaming-3) ⭐️ 7.0/10
4. [PC Gamer 2026 硬件奖：Steam Frame 获评年度最佳 VR 头显](#item-digital-gaming-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [26 年历史的 glibc 漏洞可无密码获取 root 权限](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

一份研究披露了 glibc 中一个存在 26 年的本地提权漏洞：在安全执行模式下，glibc 未能过滤 OUTPUT\_CHARSET 环境变量，攻击者可借助字符集名称中可编程的替换规则、被忽略的未知选项以及 NUL 分隔列表，将恶意字节夹带进处理流程。该缺陷源于 strlen 等长度计算与实际字节处理之间的不一致，例如 NUL 在 UTF-7 编码下会变成+AA，从而改变长度判断。攻击者需要能够影响目标程序的运行环境，并执行一个标准的 setuid 程序，才能以文件所有者的权限运行代码。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** glibc 在安全执行模式下会屏蔽一组特权环境变量，以防止 setuid 程序被环境变量注入影响，但该黑名单遗漏了 OUTPUT\_CHARSET。相关报道称该漏洞编号为 CVE-2026-136270，并称 Ubuntu 和 Debian 已提供修复。

**「影响」** 受影响系统上的本地用户若能在 setuid 程序运行前控制其环境变量，就可能借此提升至 root 权限；系统管理员应关注发行版针对该漏洞发布的 glibc 更新。

**「社区讨论」** 有评论者将问题归因于过多不必要的字符串操作，包括特权环境变量黑名单遗漏、字符集名称接受可编程替换规则、未知选项被忽略以及 NUL 分隔列表等设计。另有读者表示文章未提供 exploit.py，因此无法自行验证漏洞是否在其环境中生效。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://cybersecuritynews.com/26-year-old-linux-glibc-security-flaws/">26-Year-Old Linux glibc Security Flaws Let Attackers Escalate ...</a></li>

</ul>
</details>

**标签**: `#security`, `#glibc`, `#linux`, `#vulnerability-research`, `#privilege-escalation`

---

<a id="item-tech-news-2"></a>
### [ConfusedTCP：Linux 默认配置下的远程内核内存破坏漏洞](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

oss-security 邮件列表发布公告，披露名为 ConfusedTCP 的 Linux 内核远程内存破坏漏洞，称其影响默认配置。公告给出了具体技术细节和一项临时缓解措施，但未提供严重性评级或受影响版本范围。该条目来自邮件列表公告而非完整技术分析，因此目前只能确认漏洞的存在与缓解思路，尚无法据此判断具体受影响的内核版本。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** 该公告在 oss-security 邮件列表中编号为 2026/12/29 \#9，对应 CVE-2026-157840，标题称受影响范围从 v3.6（2012-09-30）起。由于公告本身未给出完整版本区间，具体受影响版本仍需以官方公告和发行版更新为准。

**「影响与应对」** 由于漏洞被描述为影响默认配置的远程内核内存破坏问题，运行受影响内核的系统管理员应关注发行版的内核更新，并在补丁可用后尽快升级。公告提供的临时缓解措施依赖 iptables 规则，但邮件列表归档中该命令被转义破坏，社区评论给出了修正后的完整命令，使用前应以原始公告或作者说明为准。

**「社区讨论」** 有评论者认为代码规模超过一定阈值的项目难以保证安全，补丁本身可能引入新的缺陷；也有人以 OpenBSD 移除 IPv6 套接字上的 IPv4 支持为例，主张减少内核中不必要的复杂性。另有评论者质疑此类漏洞为何常在补丁发布后才公开，并指出“影响所有版本”的说法不准确，因为公告后文说明 7.4 不受影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/">oss-security mailing list - Openwall</a></li>

</ul>
</details>

**标签**: `#linux-kernel`, `#security-vulnerability`, `#networking`, `#tcp-ip`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [谷歌披露测试环境遭未授权数据外泄](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

谷歌披露其独立云测试环境发生未授权数据外泄，攻击者利用涉及员工凭据的漏洞，获取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两个广泛可用 AI 模型版本的代码副本。谷歌称安全团队已阻断攻击者对测试环境的访问，且未发现其他模型被访问的迹象。由于原始博客正文未随条目提供，事件细节与影响尚无法完全核实。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** 据谷歌博客，入侵发生在 2026 年 12 月 24 日至 25 日，目标是托管 Gemini 模型的独立云测试环境，攻击者通过涉及员工凭据的漏洞取得代码副本。谷歌表示安全团队已阻断其访问，并称未发现其他模型被访问。

**「影响」** 谷歌表示正以自动检测、反蒸馏采样和快速账号处置等手段应对此类攻击，并将其纳入 Secure AI Framework（SAIF）的安全控制。对依赖 Gemini 的开发者而言，目前披露的信息未显示用户数据或服务可用性受到影响，但专有模型代码外泄可能加剧对模型蒸馏与访问控制的关注。

**「社区讨论」** 有评论者认为谷歌安全团队过往记录良好，此次未涉及用户数据泄露，但专有模型代码损失仍是重大打击，并质疑零信任等流程为何未能阻止未授权访问。另有评论者主张，基于另一模型输出进行训练（蒸馏）本身并不违法，与入侵行为应区别看待；也有人指出谷歌的表述在“代码”与“模型”之间含糊，难以判断实际被获取的是推理引擎还是模型权重。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/google-confirms-hackers-stole-gemini-4-ai-model-code-in-breach/">Google confirms hackers stole Gemini 4 AI model code in breach</a></li>
<li><a href="https://thehackernews.com/2026/12/google-confirms-hackers-stole-gemini-4.html">Google Confirms Hackers Stole Gemini 4 AI Model Code in ...</a></li>
<li>Unauthorized exfiltration from a testing environment</li>
<li>Google Confirms Gemini Code Theft And Anti-Distillation Sampling</li>
<li>Google confirms hackers stole Gemini 4 AI model code in breach</li>

</ul>
</details>

**标签**: `#AI security`, `#model theft`, `#distillation`, `#Google`, `#incident disclosure`

---

<a id="item-tech-news-4"></a>
### [Windows 3.1 移植到 WebAssembly，无需模拟器或虚拟机](https://john-leitch.github.io/win31.html) ⭐️ 7.0/10

开发者 John Leitch 将 Windows 3.1 移植到了 WebAssembly，并明确表示没有使用模拟器或虚拟机（除了 WASM 虚拟机本身）。据其描述，这是一个相当完整的移植，使用 Opus 5.6 完成，应用、声音、打印、串口通信等功能大多可用，但仍较粗糙，不适合生产环境，适合玩一局纸牌。

hackernews · JohnLeitch · 12月29日 15:16 · [社区讨论](https://news.ycombinator.com/item?id=51104864)

**「背景」** 在浏览器中运行旧版 Windows 通常依赖 DOSBox 等模拟器或虚拟机，而该项目选择将系统直接编译为 WebAssembly，从而绕开这一层。

**「影响」** 对想体验旧系统的用户而言，这是一个可直接在浏览器中运行的演示，但作者明确提醒不要用于生产环境；评论者还指出，移动端输入和 CPU 速度模拟的保真度仍有明显问题。

**「社区讨论」** 有评论者建议移动端采用类似微软远程桌面客户端的相对光标移动和长按右键，以提升可用性；另有评论者认为 286/386/486 速度档位不真实，似乎只是逐步暂停处理，导致输入卡顿，而全速模式下纸牌获胜动画又过快。

**标签**: `#WebAssembly`, `#retrocomputing`, `#Windows 3.1`, `#porting`, `#browser`

---

<a id="item-tech-news-5"></a>
### [机密虚拟机内存页的原地私有/共享转换](https://lwn.net/Articles/1113887/) ⭐️ 7.0/10

LWN 报道了 KVM Forum 2026 上两场连续演讲，主题是机密虚拟机（confidential VM）内存页在私有（private）与共享（shared）状态之间的原地转换。文章介绍了用于跟踪页面状态的机制，并指出内核与 QEMU 侧仍有工作待完成。报道未给出具体版本号、性能数据或完成时间表。

rss · LWN.net · 12月29日 14:20

**「背景」** 机密计算利用硬件使虚拟机内存对宿主机保持私有，而虚拟机与宿主机之间共享数据时，相关内存页需要处于共享状态。因此，在私有与共享之间转换页面状态是机密虚拟机内存管理的基本环节，本次演讲讨论的正是如何在不搬移页面的情况下完成这种转换。

**「影响」** 由于内核与 QEMU 的相关工作尚未完成，依赖机密虚拟机的系统与虚拟化工程师目前还不能把原地转换当作已可用的能力，需要关注后续补丁与版本支持情况。

**标签**: `#confidential computing`, `#virtualization`, `#KVM`, `#QEMU`, `#memory management`

---

## 嵌入式与硬件

<a id="item-embedded-hardware-1"></a>
### [Near Field Supply 推出 $99 开源 16 通道 USB 3.0 逻辑分析仪 Logic Boole 16，支持 MCP 接入 AI 代理](https://www.cnx-software.com/2026/12/29/99-16-channel-usb-3-0-open-source-hardware-logic-analyzer-can-work-with-ai-agents-through-an-mcp-server/) ⭐️ 8.0/10

Near Field Supply 发布了 Logic Boole 16，一款 16 通道 USB 3.0 逻辑分析仪，采用 Xilinx/AMD Spartan-6 XC6SLX9 FPGA 与 Infineon EZ-USB FX3 USB 控制器，支持 200 MS/s 采样、±25 V 输入和 FPGA 内硬件触发。该产品以完全开源硬件形式发布，并提供 MCP 服务器与 skill 文件，使 Claude Code 等 MCP 客户端可自行设置阈值、触发采集并解码 I2C、SPI 和 UART。目前促销价为 $99（裸板，不含外壳和探头线），12 月 31 日后恢复 $114 常规价。

rss · CNX Software · 12月29日 08:00

**「技术细节」** 采样数据直接流式传输到主机而非板载缓冲，官方称已测试的最长采集为 6 亿个采样点；FPGA 内触发支持边沿、电平、脉冲宽度以及最多四级顺序触发，并带触发输入与触发输出。每个通道均配有 1 MΩ 输入和比较器，按 pod 设置 0.3 V 至 6 V 阈值，因此一次采集可同时容纳两种逻辑电平，另提供每通道毛刺滤波和最高 50 MHz 的外部时钟采样。第二套 FPGA 设计可切换为 8 通道 375 MS/s 或 4 通道 750 MS/s（仅流式传输，无触发），板载 USB 3.2 5 Gbps Type-C 接口供电与传输数据，功耗约 1 W，并带 40 针 GPIO 排针以支持 Raspberry Pi 4/5。

**「背景」** 该产品定位为 Sipeed SLogic16U3 和 WeAct V2 等 USB 3.0 逻辑分析仪的替代方案，价格更高但增加了硬件触发、±25 V 输入、按 pod 设置阈值和 Raspberry Pi 模式。与 $69 且附带外壳和探头线的 Sipeed SLogic16U3 相比，Logic Boole 16 的硬件设计是开源的：KiCad 工程、制造文件和 Verilog gateware 采用 CERN-OHL-S v2，Python 软件采用 GPL-3.0-or-later，FX3 固件采用 MIT 许可。

**标签**: `#logic analyzer`, `#open-source hardware`, `#FPGA`, `#USB 3.0`, `#MCP`

---

<a id="item-embedded-hardware-2"></a>
### [安全研究者演示 Starlink 用户终端全链路远程漏洞利用](https://blog.adafruit.com/2026/12/29/a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

一支安全研究团队在第 40 届 Chaos Communication Congress 上展示了针对 Starlink 用户终端（连接用户与卫星网络的碟形天线）的全链路远程漏洞利用，攻击通过终端本地网络发起。研究者拆解终端并从 eMMC 存储中导出固件，搭建了分析与仿真环境，在固件中发现远程代码执行漏洞，并利用 musl mallocng 内存分配器的新技术将其转化为可靠的代码执行。团队还绕过了 ASLR、通过内存加载器运行任意二进制文件，并改造已有内核漏洞逃逸 AppArmor 沙箱，最终获得设备上不受限制的 root 权限。相关漏洞已向 SpaceX 披露，缓解措施已部署。

rss · Adafruit Blog · 12月29日 22:30

**「技术细节」** 该终端原本依靠 Secure Boot 以及使用硬件支持客户端凭据的 mTLS 进行防护，研究者通过 eMMC 固件导出与仿真环境分析绕开了这些前提。攻击链的关键环节包括针对 musl mallocng 分配器的利用技术、ASLR 绕过、内存加载器执行任意二进制，以及改造现有内核漏洞以逃逸 AppArmor 沙箱。

**「背景」** 该演讲题为“A SpaceX Odyssey: Hacking the Starlink User Terminal”，内容涵盖 SpaceX 在终端上实现的防护措施以及研究团队如何通过全链路利用将其逐一击破。

<details><summary>参考链接</summary>
<ul>
<li>[40c3] A SpaceX Odyssey: Hacking the Starlink User Terminal</li>
<li>A SpaceX Odyssey: Hacking the Starlink User Terminal - media.ccc.de</li>

</ul>
</details>

**标签**: `#embedded-security`, `#firmware-analysis`, `#exploit-development`, `#starlink`, `#linux-embedded`

---

<a id="item-embedded-hardware-3"></a>
### [NoModem 开源软件让 ESP32-S3 通过 WiFi 射频实现 4G 连接](https://blog.adafruit.com/2026/12/29/new-nomodem-software-lets-you-run-4g-on-an-esp32-s3-chip/) ⭐️ 8.0/10

HardStuckWare 发布了开源软件 NoModem，可在 ESP32-S3 上利用芯片自带的 WiFi 射频建立 4G 连接。该软件基于 esp-sdr，将 ESP32-S3 变为软件定义无线电，在软件中计算发射波形并调谐到 4G 频段发送，同时用存放在 RAM 中的 SoftSIM 配置替代实体 SIM 卡，但仍需移动数据订阅。测试中 24 次运行全部成功登录、获取运营商 IP 地址，并通过与开发板有线连接的实验室测试基站交换 DNS、UDP 和 TCP 流量，消息较小，MTU 为 80 字节；默认固件是仅接收的基站扫描器，可列出板子收到的 4G 基站。

rss · Adafruit Blog · 12月29日 15:19

**「技术细节」** 在基站授权发射后，开发板会在恰好 4 毫秒后发出回复；无线电任务运行在 core 1，应用任务运行在 core 0。NoModem 还会先监听基站，并以基站信号为参考校正开发板的晶振误差。

**「背景」** NoModem 由 Jonathan Muller 开发，定位为可加入 ESP-IDF 项目的开源方案，据其 GitHub 页面称只需三次调用即可让 socket 正常工作，并宣称同一颗约 5 美元的芯片可双向支持 3G、4G 和 5G（tool-2-1）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/jonathanmuller/NoModem">NoModem: 4G and 5G on a $5 ESP32-S3 - GitHub</a></li>

</ul>
</details>

**标签**: `#ESP32-S3`, `#SDR`, `#4G/LTE`, `#open-source`, `#embedded-radio`

---

<a id="item-embedded-hardware-4"></a>
### [用双 SiPM 符合探测的 μ 子铃铛装饰](https://hackaday.com/2026/12/29/a-muon-was-detected-to-ring-this-bell/) ⭐️ 7.0/10

Sean Hodgins 制作了一个可挂在圣诞树上的 μ 子探测装饰：两块 6×6 mm 的 onsemi MicroFC-60035 SiPM 与闪烁体组成符合探测结构，检测到 μ 子时由 ESP32-S3 驱动舵机敲铃并点亮青色 LED，背景辐射则触发红色 LED 和轻微咔哒声。电路板为自制，KiCad 原理图已开源，整机由 18650 锂离子电池供电。

rss · Hackaday · 12月29日 12:00

**「技术细节」** 两块 SiPM 偏置在 29 V，比击穿电压高几伏，闪烁体切成小块后用铝箔包裹、黑色电工胶带遮光，再装入 3D 打印外壳，并用泡沫把闪烁体压紧在 SiPM 上，中间涂光学凝胶，外壳包住传感器四周以尽量减少漏光。SiPM 输出只有约 100 ns 的脉冲，经 BAT54 肖特基二极管及相关无源器件组成的脉冲展宽电路拉长到 20 μs，便于 MCU 捕获；两块闪烁体上下叠放、间距 15 mm，只有两者几乎同时被触发才判定为 μ 子。

**「项目背景」** 该项目基于 Spencer Axani 团队的 Cosmic Watch 设计，在其基础上加入了铃铛、LED 和 ESP32-S3 网页仪表盘等装饰与交互元素。

**「社区反馈」** 有读者反映文中“clever circuitry”链接下载到的是 HTML 页面而非 PDF，作者回复称该链接应指向 v2.0 原理图 PDF，并给出了包含原始 KiCad 原理图的 GitHub 目录，同时说明所谓巧妙电路指的是 BAT54 肖特基二极管及其相关无源器件。

**标签**: `#SiPM`, `#radiation-detection`, `#ESP32-S3`, `#analog-front-end`, `#open-hardware`

---

<a id="item-embedded-hardware-5"></a>
### [开源 Wi-Fi HaLow 路由器固件支持 Heltec RC32-68 与 XIAO ESP32S3](https://www.cnx-software.com/2026/12/30/open-source-wi-fi-halow-router-firmware-targets-heltec-rc32-68-and-xiao-esp32s3-platforms/) ⭐️ 7.0/10

Oshri Almig 发布了开源 Wi-Fi HaLow 路由器固件 HaLowRouter，面向 Heltec RC32-68（ESP32-S3 + MM6108）以及搭配兼容 Wi-Fi HaLow 模块的 Seeed Studio XIAO ESP32S3。两台 RC32 可组成远距离 802.11ah IP 链路，一台接入宽带路由器，另一台部署在需要扩展网络的位置，其后方设备可通过 HaLow 获得 DHCP、DNS 和互联网连接。固件以 Arduino 源码形式开源，并附带文档与 KiCad 硬件设计文件，同时提供浏览器端 Web 烧录器和在线固件更新。

rss · CNX Software · 12月30日 04:02

**「技术细节」** 每台设备可在 HaLow、2.4 GHz Wi-Fi、以太网和 USB 之间路由，用户通过 Web UI 为各接口指定角色，任意接口均可作为上行链路，最多支持 4 条上行链路并具备自动故障切换。HaLow 侧支持接入点、客户端以及 802.11s 网格网关或网格节点模式，多个网格网关可服务同一网格，远端设备可列出多个基站并在当前基站失效时切换。USB 网络适配器模式采用 CDC-NCM，使 PC、Raspberry Pi 或 Android 手机通过 USB-C 线缆获得路由网络，也可反向将手机作为设备的上行连接；XIAO ESP32S3 版本使用自带驱动后端，无需按芯片授权。可选扩展包括 LoRa 备用电台（LR2021 或 SX1262）、Heltec GPS 扩展板、电池状态显示，以及带链路信号和 ping 时间的全网设备列表与地图。

**「背景」** 该项目是继 OpenMANET 的 Wi-Fi HaLow 版 Meshtastic 替代方案之后，报道中提到的至少第二个开源 Wi-Fi HaLow 项目。Heltec 自身也提供基于 MediaTek MT7628AN SoC 与 Morse Micro MM6108 的 HT-HD01 V2 等 Wi-Fi HaLow 网关，而 OpenMANET 已支持这类 Heltec Wi-Fi HaLow 设备（tool-2-3）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openmanet.github.io/docs/hardware/heltec">Heltec HT-HD01 V2 hardware support, specifications, and...</a></li>

</ul>
</details>

**标签**: `#Wi-Fi HaLow`, `#ESP32-S3`, `#open-source firmware`, `#mesh networking`, `#embedded networking`

---

## 数码与游戏

<a id="item-digital-gaming-1"></a>
### [索尼更新 PlayStation 隐私政策，允许用个人数据训练 AI](https://www.theverge.com/games/1063188/sony-playstation-policy-update-ai-training) ⭐️ 8.0/10

索尼更新了 PlayStation 隐私政策，允许其使用个人数据来开发和训练“人工智能与机器学习模型”。据 The Verge 报道，该政策自 2026 年 9 月 29 日起生效，但用户直到 12 月下旬才收到通知，且目前没有明确的退出选项。索尼表示，此次更新将各地区版本合并为一份全球政策，并进一步说明其如何使用个人信息来运营服务、开发 AI 驱动的工具与功能。索尼尚未回应媒体关于是否允许用户退出 AI 训练的询问。

rss · The Verge · 12月29日 13:57

**「背景」** 索尼在发给 PlayStation 账户持有者的邮件中称，新政策旨在让隐私条款“更一致、更易于理解和浏览”，并明确“无需用户采取任何操作”即可生效。报道指出，政策存档快照显示与 AI 训练相关的条款在 9 月就已悄然加入，而通知直到 12 月才发出。

**「影响」** 对玩家而言，这意味着账户中的姓名、用户名、邮箱、账单信息，以及 IP 地址、设备信息、游戏数据、语音和文字消息内容、客服通话录音、游戏录像等都可能被用于 AI 训练。由于目前找不到明确的退出途径，用户若在意数据用途，只能自行联系索尼客服询问。

**标签**: `#PlayStation`, `#Sony`, `#privacy policy`, `#AI training`, `#consumer data`

---

<a id="item-digital-gaming-2"></a>
### [SteelSeries Aeon Pro 手柄评测：259.99 美元的高端之选](https://www.theverge.com/tech/1059344/steelseries-aeon-pro-xbox-pc-controller-review) ⭐️ 7.0/10

The Verge 对 SteelSeries 的 Aeon Pro 手柄进行了上手评测，该手柄售价 259.99 美元，支持 Xbox 与 PC。评测认为其摇杆、按键和扳机手感出色，配备霍尔效应摇杆、机械开关、可更换摇杆帽、可换电池以及内置 OLED 屏幕，实测续航约 12 小时（官方标称 11 至 14 小时）。不过评测也指出，背部按键容易误触，OLED 屏幕和可换电池等附加功能未必能支撑其高价。

rss · The Verge · 12月29日 14:00

**「背景」** SteelSeries 近年来主要专注于高端游戏音频产品，Aeon Pro 于今年 9 月发布，是该公司时隔一段时间后重新推出的手柄产品。

**「对玩家的意义」** 对于已经拥有高端电视和旗舰耳机的玩家，Aeon Pro 可以补全整套装备；但评测认为，若更看重性价比，其附加功能带来的重量、续航和价格代价可能并不划算。

**标签**: `#gaming controllers`, `#SteelSeries`, `#hardware review`, `#Xbox`, `#PC gaming`

---

<a id="item-digital-gaming-3"></a>
### [PC Gamer 上手 Framework 13 Pro：模块化与 Panther Lake 效率获赞，价格与屏幕成短板](https://www.pcgamer.com/hardware/gaming-laptops/ive-loved-a-few-painfully-expensive-laptops-this-year-but-the-utterly-endearing-framework-13-pro-still-has-hold-of-my-heart/) ⭐️ 7.0/10

PC Gamer 的 Dave James 发表了对 Framework 13 Pro 的长期使用体验，称其 CNC 铝合金机身、改进的键盘与触觉触控板带来了真正的高端质感，并赞赏 Intel Panther Lake Core Ultra X7 358H 与 Arc B390 的能效表现。该机配备 13 英寸 2880×1920 120Hz 屏幕，支持 LPCAMM2 内存，作者实测闲置数周后开机仍有约 35% 电量，两小时后降至 25%。他批评的主要是价格（尤其是内存涨价背景下的 LPCAMM2 成本）以及屏幕响应时间与运动清晰度，认为同价位竞品的 OLED 面板更出色。

rss · PC Gamer · 12月29日 16:00

**「背景」** Framework 13 系列以可更换主板、屏幕等模块著称，作者早在 2022 年就体验过其 Intel 12 代主板升级，并称更换屏幕可在五分钟内完成。据外部报道，Framework 13 Pro 搭载 Core Ultra X7 358H 与 LPCAMM2 内存，而社区讨论也提到可升级内存可能带来性能折损（tool-2-2）。

**「对用户的意义」** 作者称 13 Pro 除更厚更大的电池外，其余部件均与初代 Framework 13 兼容，意味着老用户可沿用原有机身进行升级。不过 LPCAMM2 内存的价格与供应情况，可能成为买家需要权衡的成本因素。

<details><summary>参考链接</summary>
<ul>
<li>Framework 13 Pro (Core Ultra 3): up to ~22% performance penalty for upgradeable LPCAMM2? - Reddit</li>

</ul>
</details>

**标签**: `#Framework 13 Pro`, `#laptop review`, `#Intel Panther Lake`, `#repairable hardware`, `#battery life`

---

<a id="item-digital-gaming-4"></a>
### [PC Gamer 2026 硬件奖：Steam Frame 获评年度最佳 VR 头显](https://www.pcgamer.com/hardware/vr-hardware/pc-gamer-hardware-awards-the-best-vr-headset-of-2026-is-the-steam-frame/) ⭐️ 7.0/10

PC Gamer 将 Valve 的 Steam Frame 评为 2026 年度最佳 VR 头显，称其最大成就是让虚拟现实变得省心易用。该头显采用 2160 x 2160 分辨率、Pancake 镜片和 Snapdragon SoC，提供 256 GB 与 1 TB 两种存储版本，并以无线、即插即用的设计和可靠的由内向外追踪取胜。评测者表示，其追踪在黑暗中依然出色，轻量无线设计免去了繁琐的布置，尽管光学表现并非纪录级，仍比包括售价 2,300 美元的 Pimax Dream Air 在内的高端头显更常被拿起使用。

rss · PC Gamer · 12月29日 14:00

**「背景」** Steam Frame 是 Valve 广受欢迎的 Valve Index 的继任者，但定位有所变化：它放弃了 lighthouse 追踪，转而采用更便捷的由内向外追踪，目标是日常易用而非尖端技术。PC Gamer 指出，其 2026 年发售受到内存危机的影响，但评测者认为这属于行业普遍现象，不应归咎于设备本身。

**「影响」** 对于不常使用 VR、也没有空间长期布置设备的玩家来说，Steam Frame 的无线即用体验降低了入门门槛。PC Gamer 同时将其列为最佳整体选择，而 Meta Quest 3S、Meta Quest 3 和 Pimax Dream Air 分别获得最佳预算、最佳独立和最佳高分辨率奖项。

**标签**: `#VR`, `#Steam Frame`, `#Valve`, `#hardware review`, `#PC gaming`

---
{% endraw %}
