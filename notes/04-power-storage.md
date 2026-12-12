# 04 · 电源与存储怎么选

[返回目录](../README.md) · [复习自测](../review/quiz.md)

**P12–P15**　换显卡前，要知道整机需要多大的电源。给电脑加硬盘前，要分清数据能否保存、硬盘能否接入、实际读写有多快。两件事都可以从厂商规格表查起。

## 1. 电源上的 1000 W 到底说明什么

台式机电源（PSU）把交流电转换成主板、CPU、显卡和硬盘需要的直流电。笔记本通常由外置适配器供电，还能靠电池工作。课上先看一台标称 750 W 的电源，再根据 RTX 3090 和 3090 Ti 搜索整机供电建议，最后看了 1000 W 电源。回看 [P12 03:34](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=12&t=214)、[P12 05:02](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=12&t=302)、[P12 06:40](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=12&t=400)。

| 规格或读数 | 它回答的问题 | 怎么用 |
| --- | --- | --- |
| 显卡功耗 | 这张卡用多少电？ | 估算整机负载的一部分，还要考虑 CPU 等部件 |
| 建议系统电源功率 | 厂商建议整机配多大电源？ | 看测试平台和显卡具体版本。已按整机给出的值，无需再加一次显卡功耗 |
| 额定输出功率 | 在规定条件下，电源能持续输出多少功率？ | 确认总额定输出、+12 V 输出能力和所需接口均满足要求 |
| 插座输入功率 | 此刻主机从电网取了多少功率？ | 随负载和转换效率变化。显示器若独立供电，另算 |

**课例核对。** 讲师倾向给 RTX 3090 Ti 预留到 1000 W。[NVIDIA 的 RTX 3090 Ti 用户指南第 4 页](https://www.nvidia.com/content/geforce-gtx/GEFORCE_RTX_3090_Ti_USER_GUIDE.pdf#page=4)列出 850 W 系统电源及供电线要求，并注明要结合配置。换成其他厂商的显卡、功率更高的 CPU 或不同功耗设置时，应重新核对。还要看机箱是否放得下电源，线材和接头能否满足显卡要求。

**算一笔电费前先分清 W 和 kWh。** 假设配件此刻需要 360 W 直流输出，电源在该负载下的效率为 90%，则插座输入约为 `360 ÷ 0.90 = 400 W`。连续维持 2 小时用电 `0.4 kW × 2 h = 0.8 kWh`，即 0.8 度。即使电源额定 1000 W，计算也从实际负载出发。[80 PLUS](https://www.clearesult.com/80plus/) 金牌等认证衡量规定条件下的转换效率，无法单独判断噪声、做工或寿命。

## 2. 从保存文件分清内存、硬盘和盘符

[P13 03:12](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=13&t=192) 讲运行时数据，[P13 05:26](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=13&t=326) 切到「此电脑」。把这两个画面连成一个实验。

1. 从 C 盘打开一张图片。文件仍在硬盘上，程序把当前处理所需的数据读入 RAM。
2. 修改图片。若改动还只在内存中，突然断电可能丢失未保存内容。正常保存并写入硬盘后，断电仍能保留文件。
3. 打开「此电脑」看卷的剩余容量。课上 C 盘共约 119 GB，可用 76.3 GB。这和任务管理器显示的 8 GB RAM 是不同资源。
4. 在 Windows 搜索「磁盘管理」，查看下方的「磁盘 0」「磁盘 1」及其分区。C、D 两个盘符可能对应同一块物理盘上的两个卷，把文件从 C 复制到这样的 D，依然防不住整块盘损坏。

## 3. 容量、介质和速度分别看

[P14 01:54](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=14&t=114) 画面列出一块机械硬盘的规格。试着读完这行，再判断适合存什么。

| 字段 | 含义 | 容易误读的地方 |
| --- | --- | --- |
| 2 TB | 厂商按十进制标容量，约 2 万亿字节 | 用二进制单位算为 `2 × 10¹² ÷ 2³⁰ ≈ 1863 GiB`。分区和文件系统还会占用部分空间 |
| 256 MB | 盘上缓存容量 | 不计入用户可存文件的标称容量 |
| 7200 RPM | 盘片每分钟旋转 7200 圈 | 影响旋转等待，无法单独推断实际读写速度 |
| SATA | 连接硬盘的一种接口 | 台式机内的普通 SATA 盘通常用数据线连主板，另接电源供电线，见 [P14 03:03](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=14&t=183) |

容量换算可对照[希捷的存储容量度量说明](https://www.seagate.com/cn/zh/support/kb/storage-capacity-measurement-standards-194563en/)。

**机械硬盘（HDD）** 依靠旋转盘片和磁头读写。随机访问分散的数据时，磁头寻道和等待盘片旋转都要时间。按单位容量成本比较后，它仍可用于大批照片、视频归档和备份。

**固态硬盘（SSD）** 常用闪存保存数据，没有机械寻道过程。系统启动、频繁打开工程、加载大量小文件时，低访问延迟尤其有价值。课上在 [P14 08:06](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=14&t=486) 把解压也列入例子，遇到解压慢还要看 CPU 负载，以及源文件和目标目录是否在同一块盘。

## 4. 读懂 M.2 2280、PCIe 4.0 ×4 和 NVMe

看到一条细长的固态硬盘，先提出三个问题。形状合适只是第一步。

| 层次 | 规格实例 | 查主板或整机手册时要找什么 |
| --- | --- | --- |
| 外形与安装 | M.2 2280 | 宽 22 mm，长 80 mm。查固定孔位、插槽缺口和可用高度 |
| 连接方式和带宽 | SATA 或 PCIe 4.0 ×4 | M.2 存储槽可能只支持其中一种，也可能兼容两种。4.0 指 PCIe 代际，×4 指四条通道 |
| 存储协议 | NVMe | 这里的 NVMe SSD 通过 PCIe 通信，查该槽是否支持。要作系统盘，还要确认固件支持启动 |

课上还展示了旧式 mSATA、PCIe 插卡式 SSD 和 U.2。mSATA 和 M.2 物理接口不同。插卡式 SSD 直接占用 PCIe 扩展槽。见 [P14 13:18](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=14&t=798)、[P14 15:51](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=14&t=951)、[P14 18:00](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=14&t=1080) 及[金士顿的接口对照](https://www.kingston.com/cn/ssd/ssd-faq)。

**把课上两张图连起来读。** [P14 20:37](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=14&t=1237) 的三星 980 PRO 2 TB 标着 PCIe 4.0 ×4，最高顺序读约 7000 MB/s，写约 5100 MB/s。其他容量版本的写入速度可能不同，可查[三星规格表第 2 页](https://download.semiconductor.samsung.com/resources/brochure/980_Series_Brochure.pdf#page=2)。[P14 29:22](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=14&t=1762) 的主板图把最下方的 M.2 槽单独标成可切换 NVMe / SATA。买盘前要找**准备插入的那个槽**，逐项核对。

- 如果插槽支持 NVMe、尺寸匹配，但只提供 PCIe 3.0 ×4，这款盘可以向下兼容，带宽受限，达不到标称的 7000 MB/s。
- 如果插槽只接了 SATA 信号，这款 NVMe 盘无法通过该槽通信。此时问题属于接口不兼容，降速也解决不了。
- 同一块板的各槽还可能有不同的空间、散热或通道共享限制。拿上章的[技嘉 Z390 GAMING X rev. 1.0](https://www.gigabyte.com/Motherboard/Z390-GAMING-X-rev-10/sp)练习，两个 M.2 槽都支持 2280，长度为 110 mm 的 22110 则只列在 M2A 下。

## 5. 传一份 100 GB 的素材要多久

[P15 00:42](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=15&t=42) 回顾软盘、光盘和对应的驱动器。[P15 02:11](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=15&t=131) 转到 U 盘，适合离线带走少量资料或制作安装介质。[P15 04:02](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=15&t=242) 提出了更具体的需求，笔记本内部插槽已满，出差还要带走上百 GB 视频。

选移动 HDD 还是移动 SSD，要看容量成本、搬运频率和能接受的等待时间。实际拷贝速度受**源盘读取、传输链路、目标盘写入**中最慢的一环限制。课中 SATA 盘的资料就分别列出读 540、写 405 MB/s，见 [P14 12:18](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=14&t=738)。要往盘里存素材，应优先查持续写入表现。

假设源盘持续读 500 MB/s，连接能传 800 MB/s，目标盘持续写 200 MB/s。按十进制计算，100 GB 至少需要 `100 000 ÷ 200 = 500 秒`，约 8 分 20 秒。大量小文件、缓存用尽或温度升高会让用时增加。课里提到的三星 T7 还要检查 USB 端口和线缆，参见[T7 中文手册第 6 页](https://download.semiconductor.samsung.com/resources/user-manual/Samsung_Portable_SSD_T7_User_Manual_Chinese_1.1.pdf#page=6)。

**能恢复才算备份。** 网盘方便异地访问，但[同步删除也可能传到云端和其他设备](https://support.microsoft.com/zh-cn/sharepoint/sync/work-with-synced-files-in-file-explorer)。重要项目另存独立副本，保留历史版本，定期试着恢复一个文件。

## 章末检验

<details>
<summary>1. 电源额定 850 W，配件需要 270 W，假设效率为 90%。开一小时用几度电？</summary>

插座输入约 300 W，持续一小时约 0.3 度。额定 850 W 描述输出能力，电费按实际输入电能算。

</details>

<details>
<summary>2. 两块 SSD 都写 M.2 2280，一块 SATA，一块 NVMe，能互换吗？</summary>

还不能确定。尺寸相同，只解决长宽问题。查具体插槽的缺口、信号与协议支持，再确认安装空间和通道共享条件。

</details>

<details>
<summary>3. 把素材从旧 HDD 复制到新 SSD，速度一直只有 120 MB/s，先换哪一块？</summary>

先测旧盘持续读取、新盘持续写入，再查连接链路和文件类型。若旧盘只能读到约 120 MB/s，继续提高目标盘的写入速度对这次复制帮助很小。

</details>

---

[◀ 内存](03-memory.md)　·　[视频索引](../review/videos.md)　·　[显卡与显示 ▶](05-graphics.md)
