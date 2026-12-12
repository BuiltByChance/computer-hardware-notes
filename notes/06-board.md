# 06 · 主板搭配与接口核对

[返回目录](../README.md) · [复习自测](../review/quiz.md)

**P23–P24**　假设同学已经选好了 CPU，发来一张主板商品图。先查这块板能否带这颗 CPU 启动，再确认内存、硬盘、显卡和外设能否一起按预期工作。两个问题需要不同的证据。

## 1. 三张表，逐步缩小范围

| 查找顺序 | 找什么字段 | 这一步能做出的判断 |
|---|---|---|
| ① 处理器的规格页 | 完整型号、支持的插槽（Socket）、内存类型、核显 | 排除插槽或内存代际不符的方案，确定显示输出由谁提供 |
| ② 平台的兼容产品表 | 兼容的芯片组、各自的扩展能力 | 找到可继续查的主板系列 |
| ③ 具体主板的支持页 | 精确到后缀和硬件修订版的 CPU 支持列表、起始 BIOS 版本、说明书 | 验证该板对这款 CPU 的支持条件，逐项核对接口与限制 |

**插槽**规定处理器与主板如何连接。**芯片组**参与提供 USB、SATA、部分 PCIe 等扩展能力。厂商决定如何布线，有些插槽直接连到处理器。**BIOS / UEFI** 是开机时负责初始化硬件的固件。老库存主板即便插槽正确，也可能需要较新的固件才能识别后来上市的处理器。

### 课例 A · i9-14900KF 配什么板

1. [P23 02:57](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=23&t=177) 找封装规格，记下 **FCLGA1700**。商品页常写 LGA1700。保留结尾 KF，后面检查显示输出要用到。
2. [P23 04:18](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=23&t=258) 切到兼容产品。按 [Intel 的 i9-14900KF 表](https://www.intel.com/content/www/us/en/products/sku/236787/intel-core-i9-processor-14900kf-36m-cache-up-to-6-00-ghz/compatible.html)，700 系列候选包括 **B760、H770、Z790**，部分 600 系列也在列。[P23 06:13](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=23&t=373) 又从 Z790 反查处理器。双向查询适合发现型号看错、代号抄错的问题。
3. **补做一次具体型号验证。** 打开 [华硕 PRIME Z790-P 的 CPU 支持表](https://www.asus.com/supportonly/prime%20z790-p/helpdesk_qvl_cpu/)，搜 `14900KF`。表中 `Validated since BIOS` 写的是 **1205**。这表示该板从这个版本起验证支持这颗 CPU。只知道卖家写着 Z790，仍要确认实物是哪一版、当前固件能否识别目标 CPU。
4. 若拿到的是更早固件，先查该型号说明书有没有无需已支持 CPU 就能更新的功能，或让商家确认能交付可启动的版本。换成同系列其他后缀时要重查，不能套用 1205。

**接线题。** 这套组合若仅买 CPU、主板、内存和硬盘，就算主板有 HDMI，常规配置也缺少图形输出来源。KF 型号需要另配显卡，先把显示器接在独显上。对照 [CPU 后缀](02-cpu.md)。

### 课例 B · 同是 AMD，为何主板差得很远

| 片中线索 | 支持的平台示例 | 不能跳过的检查 |
|---|---|---|
| [P23 09:21](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=23&t=561)、[P23 10:08](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=23&t=608)　[Ryzen 9 7950X3D](https://www.amd.com/zh-cn/products/processors/desktops/ryzen/7000-series/amd-ryzen-9-7950x3d.html) | AM5，可查 B650、B650E、X670E 等 | DDR5 UDIMM，具体板型的 CPU 支持与固件版本 |
| [P23 17:21](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=23&t=1041)　[Threadripper 7980X](https://www.amd.com/en/support/downloads/drivers.html/processors/ryzen-threadripper/ryzen-threadripper-7000-series/amd-ryzen-threadripper-7980x.html) | sTR5，对应 TRX50 | 这款使用 DDR5 RDIMM，普通 AM5 主板和台式机 UDIMM 均不能直接沿用 |

[P23 13:13](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=23&t=793) 的反例是给 7950X3D 买 Z790。按第一张表就能排除，Z790 所在的 LGA1700 平台与 AM5 不匹配。再看上表，**即使品牌一致、内存都写 DDR5，也可能连插槽和内存模组类型都不同**。UDIMM 是无缓冲内存模组，RDIMM 则带寄存器，采购时要查清模组类别。

### 课例 C · 能兼容的板，哪块值得买

[P23 19:19](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=23&t=1159) 至 [P23 20:07](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=23&t=1207) 把问题换成 i5-12400。即使 Z790 和某块 B660 都符合这颗处理器的要求，仍要问多花的钱具体买到什么。

例题设定为一张显卡、两块 NVMe SSD、沿用 DDR4 内存，需要有线网络。候选甲只支持 DDR5，候选乙支持 DDR4 但第二个 M.2 只走 SATA，候选丙可同时使用两块 NVMe 且支持 DDR4。假设其他条件合格，应选丙。甲增加了换内存的成本，乙无法按原计划接第二块盘。单看芯片组定位，无法得出这个答案。

## 2. 从主板照片走到说明书

[P24 00:19](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=24&t=19) 可以暂停认图。先找到 CPU 插槽及周围的内存槽，再找显卡长槽、M.2 位置和 SATA 接口。接着按表逐项读手册。

| 部位 | 在手册里搜 | 验证问题 |
|---|---|---|
| 内存槽 | DIMM、Memory、QVL | 几条、每条多大、插在哪一对？所需速率在什么配置下验证过？ |
| 显卡与扩展卡 | PCIe、Expansion Slots | 长槽实际接了几条通道？显卡过厚会挡住下一槽吗？ |
| 固态与机械盘 | Storage、M.2、SATA、Shared | 支持哪种协议、长度和代际？插入某块盘是否会让别的口停用或降速？ |
| 机箱 | Form Factor、Internal Connectors | 板型可否装入？机箱前置 USB-C 有没有对应接头？ |
| 风扇与外设 | Fan、Rear I/O | 接头数量、后置网络、音频和 USB 能否覆盖需求？ |

QVL 指厂商验证过的型号清单。找到匹配条目时要一起核对套装料号、容量和条数。没上榜的内存属于尚需核实的候选，不能仅据此判为不兼容。

## 3. 后置面板的三个常见误读

[P24 00:46](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=24&t=46) 画面出现一张带编号的背板图。[P24 01:02](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=24&t=62) 再看说明，能找到 HDMI、DisplayPort、USB 端口、2.5 Gb 以太网、Wi-Fi 和音频。试着解释下面三种情况。

- **有显示口，屏幕却没信号。** 查 CPU 的集成图形、主板说明书中的输出条件和线接在何处。有独显时，先确认显示器是否接到所需显卡的输出口。
- **接口很长，扩展卡却没跑满。** x16 可以描述插槽的物理长度，电气连接可能只有 x4。再看处理器型号、与其他槽位的共享规则。回到[显卡一章](05-graphics.md)复习课里的两个长槽。
- **有椭圆形口，扩展坞却带不动显示器。** [P24 01:25](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=24&t=85) 讨论创作者需要的雷电接口。照片只能帮你认出 USB-C 外形。若走 DisplayPort 交替模式，要核对主机视频输出功能、线材、扩展坞和显示器。若设备要求特定雷电版本，应按规格逐一核实。

## 章末检验

<details>
<summary>1. 只凭“第 14 代 + LGA1700”能承诺旧主板点亮吗？</summary>

仍缺板卡完整型号、硬件版本、CPU 支持名单和实物 BIOS 版本。还要核对供电、内存和显示路径。能点亮后，持续负载能力要另外验证。

</details>

<details>
<summary>2. 新板支持四根内存和三个 M.2，为什么仍要画一张占用表？</summary>

槽位数量描述了物理位置。实际速率、共享通道、可用接口与散热空间受安装组合影响。把计划安装的设备逐一填入对应位置，读完手册脚注再确定。

</details>

<details>
<summary>3. 同一颗 CPU 接两块报价差距很大的板，如何证明贵的值得？</summary>

写出价格差对应的具体收益，例如第二块盘能全速并用、必要的高速外接端口、满足长时间工作的供电与散热。若便宜的板也能满足全部条件，差价可以留给真正限制任务的部件。

</details>

---

[◀ 显卡与显示](05-graphics.md)　·　[视频索引](../review/videos.md)　·　[平台与升级 ▶](07-upgrades.md)
