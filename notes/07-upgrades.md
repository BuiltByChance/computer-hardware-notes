# 07 · 换平台、换显卡，还是先改设置？

[返回目录](../README.md) · [复习自测](../review/quiz.md)

**P25–P28**　给一台电脑升级，先写下希望改善的结果。剪辑师可能想缩短导出时间，玩家想减少长帧，录课的人还在意风扇会不会被麦克风收进去。即使都叫“升级”，三者的验收方法也不同。

## 1. 读 Mac 的产品图，先找对照组

[P25 04:33](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=25&t=273) 先按使用场所看产品。MacBook 可以随身带，iMac 把主机和显示器放在一起，Mac mini 和 Mac Studio 则要把外接屏及外设计入整套方案。[P25 07:06](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=25&t=426) 转向 M1 系列芯片。

### 芯片里各部分怎样协作

- **SoC（片上系统）**集成 CPU、GPU、媒体引擎等功能单元。CPU 处理应用逻辑，GPU 承担并行图形计算。能用专用硬件处理的编解码任务，还要看素材编码和应用支持。
- **统一内存**让不同单元访问同一块内存资源，有机会减少重复复制。选容量时要同时考虑系统、应用、素材和图形数据。16 GB 统一内存不能同时按独占的 16 GB 系统内存和 16 GB 显存来算。
- **持续表现**还受机身、电池与散热设计影响。[P25 11:06](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=25&t=666) 的续航、风扇声音来自讲师的使用体验。比较时要统一屏幕亮度、电源模式、工作时长和任务。

拿课里的 [Mac Studio 2022 技术规格](https://support.apple.com/zh-cn/111900) 做练习。M1 Max 和 M1 Ultra 配置的内存带宽分别为 400 和 800 GB/s，视频编码引擎分别为 2 个和 4 个。假如某个导出任务主要耗时在一个不支持并行的插件上，带宽和引擎数量翻倍也很难让总耗时减半。

### 看懂 13.4 倍与 2.9 倍

在 [P25 09:55](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=25&t=595) 暂停。画面用两张图比较 Final Cut Pro 渲染，M1 Max 左边写 **13.4 倍**，右边写 **2.9 倍**。为什么差这么多？

| 读图项目 | 左图 | 右图 |
|---|---|---|
| 工作负载 | 4K 渲染 | 8K 渲染 |
| 展示的机型 | 14 英寸 | 16 英寸 |
| 旧机参照 | Intel Iris Plus 集成图形 | Radeon Pro 5600M 独立图形 |

两个分母和两套工作负载都不同。用 13.4 除以 2.9，无法得到从 4K 切到 8K 的速度损失。把这张图用于自己的购买决策前，还要查必需的 macOS 软件、插件、字体、驱动和授权是否可用，再用同一份项目试导出。

[P25 15:17](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=25&t=917) 的 ProMotion 指自适应刷新率。以 [2021 年 14 英寸 MacBook Pro](https://support.apple.com/zh-cn/111902) 为例，最高 120 Hz。XDR 相关数据要区分 HDR 峰值与持续亮度。[P25 16:34](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=25&t=994) 的接口图还画出了 MagSafe 3、雷雳 4、HDMI 和 SDXC。买转接器前要看具体机型和目标显示模式。

## 2. 第一次升级，旧平台只换显卡

[P26 00:32](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=26&t=32) 回顾旧机，[P26 20:33](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=26&t=1233) 的 HWiNFO 画面能核对 **i9-9900KF、Z390 GAMING X、32 GB DDR4**。讲述中有时简写成 9900K，这里按软件显示保留 F。原卡为 RTX 2070 SUPER，电源额定 650 W，屏幕在课中称为“2K 144 Hz”。

| 备选行动 | 当时影响决定的因素 | 需要另查什么 |
|---|---|---|
| 暂缓升级 | [P26 04:51](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=26&t=291) 部分游戏在调整画质、使用支持的 DLSS 后仍可接受 | 目标场景的画质损失和低帧表现 |
| 改上 RTX 3080 | [P26 03:31](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=26&t=211) 参考显卡功耗约 320 W，讲师还考虑更换电源 | 具体显卡版本、系统电源建议、新电源成本 |
| 实际换 RTX 4070 | [P26 06:29](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=26&t=389) 至 [P26 07:05](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=26&t=425) 讨论约 200 W 的显卡功耗，保留原 650 W 电源与其他部件 | 核对板卡供电、机箱空间、旧电源状态和整机负载 |

[NVIDIA 的 RTX 4070 系列页面](https://www.nvidia.com/en-us/geforce/graphics-cards/40-series/rtx-4070-family/)可用来练习区分显卡功耗和整机电源建议。页面列了多款卡，读数要选对 **4070** 一列。对这台机器而言，保留电源是控制总成本的关键。搬到另一台主机上，要按新的 CPU、显卡具体版本和电源重新核算。

[P26 12:31](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=26&t=751) 用 3DMark 讨论成绩，[P26 13:34](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=26&t=814) 又说有些渲染工作会受旧 CPU 影响。这里可以提出两种预测。将游戏渲染分辨率调低，如果帧率大幅改善，显卡升级可能有收益。如果是纯 CPU 渲染任务，换卡后耗时很可能变化不大。用同一输入验证，再决定是否值得连主板一起换。

### 传感器读数也有上下文

[P26 14:24](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=26&t=864) 的 HWMonitor 按列显示当前值、最小值和最大值。先确认设备和行名，再看时间范围。

| 截图或讲述 | 能说明什么 | 不能推出什么 |
|---|---|---|
| [P26 15:28](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=26&t=928) 录屏中打开任务管理器 | 录屏本身就是负载，可能调用视频编码引擎 | 这台机器处于完全空闲状态 |
| [P26 16:40](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=26&t=1000) HWMonitor 中 GPU 温度约 49℃，风扇显示 0 RPM，GPU 功率约 12 W | 这次采样时，监控工具报告了较低功率 | 游戏满载功耗、整机插座功率或风扇故障 |
| [P26 19:39](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=26&t=1179) 讲师回忆游戏时约 180 W | 可以作为接下来要复测的线索 | 这是所有游戏的上限，或刚才录屏窗口已实测该峰值 |

HEVC 也叫 H.265。使用支持的应用和设置时，显卡可通过专门的 [NVENC 编码器](https://developer.nvidia.com/video-codec-sdk?lang=en)完成部分工作。录屏时看到 GPU 活动，不能按相同比例推算 3D 性能或整卡功耗。若要核对电费，应记录相同工作量下的整机输入电能。

## 3. 第二次升级，新电脑还要验收什么

[P27 07:42](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=27&t=462) 的 CPU-Z 显示 Ryzen 9 7950X3D，[P27 12:33](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=27&t=753) 的 Graphics 页显示技嘉 RTX 4090，显存约 24 GB。讲师还提到本地 AI 工作。这次已经更换多项部件，软件和环境也可能不同，不能把新旧整机的速度差全记到一颗 CPU 上。

### 现场读数题 · 6000、4800 和 2395.1，哪个对

1. **确认指标来源。** [P27 07:48](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=27&t=468) 附近讲师称所选内存为 6000 档。[P27 09:57](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=27&t=597) 的任务管理器显示安装 32.0 GB，占用 2 / 4 个插槽，速度栏为 4800，旧界面将单位标成 MHz。
2. **交叉验证当前值。** [P27 12:24](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=27&t=744) 的 CPU-Z → Memory 显示 `DRAM Frequency = 2395.1 MHz`。DDR 每周期两次传输，`2395.1 × 2 = 4790.2 MT/s`，和 4800 档吻合。显示的 `4 × 32-bit` 是 DDR5 [子通道](https://www.kingston.com/unitedkingdom/cn/blog/pc-performance/ddr5-overview)信息，这台 AM5 平台仍按双通道理解。
3. **区分观察与原因。** 画面支持“当时在约 4800 MT/s 运行”。片中没有展示固件里最终确认的原因。可能与默认档、预设或训练结果有关，无法据此断言内存故障。
4. **列出下一步。** 核对套装料号、SPD、主板推荐槽位和 BIOS 当前配置。查 [7950X3D 规格](https://www.amd.com/zh-cn/products/processors/desktops/ryzen/7000-series/amd-ryzen-9-7950x3d.html)可见双条与四条配置的官方速率有差异。6000 档还需检查[内存超频预设和兼容清单](https://www.amd.com/zh-cn/products/processors/ryzen-compatible-memory.html)。保留稳定配置的记录，任何调整后都要复测稳定性与实际应用，不必为凑标称数字牺牲可靠性。

[P27 10:53](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=27&t=653) 提到常见的第 2、4 槽。按所用主板说明书的槽名核对。若考虑从 32 GB 加到 64 GB，先跑平时最大的项目，记录可用内存与卡顿，再比较两条大容量和再加两条的方案。空闲桌面的占用量不能单独证明需要扩容。

### 三个值得保留的教训

- **数据恢复。** [P27 05:34](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=27&t=334) 至 [P27 06:39](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=27&t=399) 讲到旧盘故障和数小时恢复尝试。个人样本无法给品牌排出可靠性名次。给重要项目保留独立副本与历史版本，再从备份恢复一个文件并实际打开。
- **功率余量。** [P27 15:07](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=27&t=907) 选择 1300 W，考虑到安静和后续复用。把它记为个人方案。评估自己的机器时，重新检查负载、接口、尺寸、噪声和预算。
- **噪声。** [P27 16:30](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=27&t=990) 的不满来自高负载显卡能听到风扇声。若想验证换另一版卡是否更安静，应固定室温、机箱、负载、帧率与测量距离。片中没有对两版做同条件对照。

## 4. 下一代产品出来之后怎么办

[P28 01:21](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=28&t=81) 提到分享知识，[P28 02:45](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=28&t=165) 建议用过去的硬件理解变化，[P28 04:05](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=28&t=245) 鼓励独立找资料。最适合分享的成果是一份别人能复测的记录。填好[实操清单](../review/checklist.md)，写下输入文件、版本、指标、改变的条件和仍没查清的地方。

## 章末检验

<details>
<summary>1. 一次导出测得新机快了三倍，怎么知道是编码器的功劳？</summary>

先确认两边输出质量和编码格式一致。固定项目与特效，在同一台电脑分别测试可用的软件编码和硬件编码路径，记录耗时、输出质量和对应引擎负载。整机之间一次对比隔离不出编码器的贡献。

</details>

<details>
<summary>2. 刚打开监控软件时 Max 只有 27 W，能推翻昨天游戏跑到 180 W 的说法吗？</summary>

不能。两者的采样窗口与工作负载不同。重新在测试前开始记录，跑同一路线，保留设备名、功率行和时间范围，才能比较。

</details>

<details>
<summary>3. 现在有两条内存，直接插满四槽就能获得两倍带宽吗？</summary>

该平台仍是双通道。增加条数主要改变容量和内存控制器负载，稳定运行速率还可能下降。应根据真实容量压力、具体配置支持的速率与实测表现做决定。

</details>

---

[◀ 主板与接口](06-board.md)　·　[视频索引](../review/videos.md)　·　[综合自测 ▶](../review/quiz.md)
