---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

{% raw %}
> 从 44 条内容中筛选出 4 条重要资讯。

---

**科技新闻**
1. [Debian anacron 包被曝后门，Ubuntu 已发布更新](#item-tech-news-1) ⭐️ 8.0/10
2. [vLLM v0.36.0 发布：新增模型与多硬件支持](#item-tech-news-2) ⭐️ 7.0/10

**嵌入式与硬件**
1. [Egg Boy Color：缩至 GBA 卡带大小的 Game Boy Color 改装机](#item-embedded-hardware-1) ⭐️ 7.0/10

**数码与游戏**
1. [PC Gamer 2026 年度最佳游戏本：Razer Blade 16 连续两年夺冠](#item-digital-gaming-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Debian anacron 包被曝后门，Ubuntu 已发布更新](https://lwn.net/Articles/1116500/) ⭐️ 8.0/10

Charlie Schaezlein 报告称，Debian 的 anacron 包 2.3-46 至 2.3-53 版本中存在后门，该后门于 2025 年 12 月以“缺陷修复”的名义被引入。其公告包含后门细节以及一个用于检测 anacron 是否受影响的 Python 脚本。Ubuntu 已提供更新包，但截至报道时 Debian 尚未发布安全公告（DSA）或更新包。

rss · LWN.net · 12月25日 17:18

**「背景」** 据 oss-sec 披露，该后门是在审计 Debian 包时发现的，允许攻击者以 root 身份运行一个匹配特定 SHA-256 哈希的 4KB 载荷。相关报道称，受影响版本通过 Debian 的 unstable、testing 和 experimental 分支分发，并被追踪为 CVE-2026-159651。

**「影响与应对」** Ubuntu 于 2026 年 12 月 25 日发布公告，称已在 26.10（Stonking）的 2.3-50ubuntu1.1 中修复 CVE-2026-159651；Ubuntu 安全页面将该问题描述为本地代码执行后门，可由能够创建匹配特定 SHA-256 哈希的 /tmp 内容的用户利用。Tenable 的说明称 Debian stable 和 Ubuntu LTS 不受影响，受影响用户可运行公告中的检测脚本确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://seclists.org/oss-sec/2026/q4/1312">oss-sec: backdoor in upstream anacron since Dec 2025</a></li>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian , Ubuntu...</a></li>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package...</a></li>
<li><a href="https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor">CVE-2026-159651: anacron backdoor FAQ ( Debian , Kali, Ubuntu )</a></li>
<li><a href="https://ubuntu.com/security/CVE-2026-159651">CVE-2026-159651 | Ubuntu</a></li>

</ul>
</details>

**标签**: `#security`, `#debian`, `#ubuntu`, `#open-source`, `#supply-chain`

---

<a id="item-tech-news-2"></a>
### [vLLM v0.36.0 发布：新增模型与多硬件支持](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 7.0/10

vLLM 发布 v0.36.0，包含 1,055 个提交和 427 名贡献者（其中 107 名为新贡献者）。该版本在 NVIDIA、AMD ROCm 和 Intel XPU 上新增 Qwen4 MoE、Amazon-FMR Ergo、Molmo3 多模态、Cohere Transcribe 2.0 等模型支持，并加入 Hopper SM90 原生 FP8-KV 注意力、NVFP4 KV 缓存、\`--attention-backend CAKE\` 后端以及多种投机解码改进。发布说明还列出 Rust 前端新增 Anthropic \`/v1/messages\` 与 \`/v1/responses/render\` 接口、beam search 和 gRPC KV 缓存事件流，以及 CUDA 13.2、ROCm 10.1、CPU、XPU 的 wheel 与 Docker 镜像。上述性能数字（如 GLM-5.3-Flash 解码吞吐提升 11.8–12.0%）为发布说明中的厂商报告，并非独立测量结果。

github · khluu · 12月25日 10:21

**「背景」** vLLM 是面向大语言模型推理的服务框架，其发布说明按模型支持、注意力与 KV 缓存、投机解码、硬件后端和打包构建等类别组织变更。本次发布说明以亮点列表形式呈现，未提供各项改动的详细技术说明或基准测试方法。

**「影响」** 使用 Hopper SM90 或 AMD MI350X/MI355X 等硬件的部署方需要按平台选择对应的 wheel 或镜像：PyPI 默认包为 CUDA 13.2，ROCm 10.1 与 XPU 需通过额外索引安装。发布说明还指出，原生 gpt-oss Harmony 渲染器与统一解析器取代了 \`oss-harmony\`，同时 EPLB 与 LoRA 组合使用时会快速失败，相关配置需相应调整。

**标签**: `#vLLM`, `#LLM inference`, `#multimodal`, `#KV cache`, `#hardware acceleration`

---

## 嵌入式与硬件

<a id="item-embedded-hardware-1"></a>
### [Egg Boy Color：缩至 GBA 卡带大小的 Game Boy Color 改装机](https://hackaday.com/2026/12/25/egg-boy-color-was-designed-to-crack-a-smile-no-matter-the-size/) ⭐️ 7.0/10

Chris 打造的 Egg Boy Color 是一台约 Game Boy Advance 卡带大小的迷你 Game Boy Color 改装机，外壳为阳极氧化成紫色的 CNC 加工铝材，按键由黑色聚碳酸酯 CNC 加工并配以微型硅胶按键膜。它采用 1.54 英寸方形 LCD，分辨率 320×320，内置 200 mAh 锂电池，在背光屏幕下可提供至少数小时续航，并保留了原机的单声道音频。该机并非用现代芯片模拟，而是使用从 Game Boy Color 主板拆下的 CPU 和 RAM，由 RP2040 负责将原机视频信号转换为 SPI 驱动屏幕。

rss · Hackaday · 12月25日 15:00

**「技术细节」** 整机基于多层定制 PCB，将原机 CPU/RAM 与 RP2040 视频转换电路集成在极小空间内，并设有一个多功能按键同时控制 LCD 亮度与扬声器音量。由于 OEM 卡槽放不下，作者改用 M.2 连接器，并把游戏加载到他所称的“poor man's FPGA”上，使其运行方式与真实卡带一致。

**「背景」** 这是一次个人一次性改装项目，而非可量产的平台或公开发布的产品；作者此前还做过把 Game Boy Color 装进手表的尝试。

**「社区讨论」** 评论者普遍表示想要一台，但有人认为放大版本更实用，并指出放大比缩小更容易实现，因为 Game Boy Color 和 GBA 已有带 HDMI 输出的屏幕改装套件，剩下只需挑选合适的屏幕。

**标签**: `#retro-gaming`, `#RP2040`, `#custom-PCB`, `#hardware-mod`, `#miniaturization`

---

## 数码与游戏

<a id="item-digital-gaming-1"></a>
### [PC Gamer 2026 年度最佳游戏本：Razer Blade 16 连续两年夺冠](https://www.pcgamer.com/hardware/gaming-laptops/pc-gamer-hardware-awards-the-best-gaming-laptop-of-2026-is-the-razer-blade-16/) ⭐️ 7.0/10

PC Gamer 将 2026 款 Razer Blade 16 评为 2026 年度最佳游戏本，这是该机型连续第二年获得这一称号。2026 款换用 Intel Panther Lake 平台，搭载 Core Ultra 9 386H、RTX 5090、32GB LPDDR5x-9600 内存、2TB SSD 和 16 英寸 OLED 屏。编辑认为其屏幕素质、做工和 Balanced 模式下的安静游戏性能突出，但机身较薄限制了 RTX 5090 的完整发挥，生产力与续航表现相比上代 Ryzen AI 9 HX 370 版本有所下降。该机售价接近 5000 美元，比同等 2025 款贵 400 美元。

rss · PC Gamer · 12月25日 12:00

**「背景」** Razer 在 2025 年重新设计了 Blade 16 的机身，其 16 英寸 OLED 面板与 Asus Zephyrus G16 所用面板基本相同，但出厂调校略胜一筹。2026 款的主要更新是 CPU 平台从 AMD 移动端 Ryzen 芯片切回 Intel Panther Lake。

**「影响」** 对追求顶级做工和屏幕的买家来说，Blade 16 仍是高端游戏本中的标杆选择，但接近 5000 美元的定价和续航退步意味着它更适合预算充足、看重静音与质感的用户。PC Gamer 同时将 Framework 13 Pro 列为荣誉提名，并指出其价格同样偏高、屏幕不够出色。

**标签**: `#gaming laptops`, `#Razer Blade 16`, `#hardware awards`, `#RTX 5090`, `#Intel Panther Lake`

---
{% endraw %}
