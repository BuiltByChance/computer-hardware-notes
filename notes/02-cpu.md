# 02 · CPU 型号、性能与实测

[返回目录](../README.md) · [复习自测](../review/quiz.md)

**P04–P08**　商品页写着 `i9-12900K · 16 核 24 线程 · 最高 5.2 GHz · 30 MB 三级缓存`。为什么线程数没到 32？16 个核心能一直跑在 5.2 GHz 吗？换上它，游戏帧率能涨多少？前两问可以查规格，最后一问需要测游戏。

## 1. 从一次鼠标移动看 CPU 的分工

回看 [P04 00:40](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=4&t=40) 的主板实物图，插座上的处理器金属顶盖属于封装的一部分。台式机常见的这种插座会限定能装的处理器范围。再看 [P04 01:07](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=4&t=67) 的鼠标例子，沿着操作追踪一遍。

1. 鼠标报告位移。CPU（中央处理器）执行驱动和操作系统的指令，系统更新指针位置，并把相关输入送给应用。
2. 以画笔工具为例，程序要结合坐标、笔刷、颜色等信息计算接下来画什么。运行中的数据通常在内存中，CPU 会通过缓存反复访问其中一小部分。
3. 绘制与显示还涉及图形处理器（GPU）和显示器。若移动笔刷时卡顿，可能是笔刷计算慢，也可能是画布太大、内存不足或显示更新跟不上。先固定画布，改变笔刷复杂度，观察等待时间和各部件负载。

[P04 05:13](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=4&t=313) 从价格转向商品标题。练习时先遮住价格，写下**任务、完整型号、待核实的参数**。等任务表现和兼容性都合格，再比较整套方案的花费。

## 2. 拆开 Intel 型号，找出影响使用的字段

[P05 11:26](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=5&t=686) 的 i3、i5、i7、i9 是当时酷睿产品的定位。把 [P05 17:59](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=5&t=1079) 的 **Core i9-12900K** 拆开，可以这样读。

| 看哪里 | 能读出什么 | 下一步查什么 |
| --- | --- | --- |
| Core i9 | 品牌及系列内档位 | 先分桌面或移动平台，再看具体型号 |
| 12 | 这批产品的第 12 代 | 在厂商页面查架构代号与上市时间 |
| 900 | 区分具体型号的编号，常称 SKU | 核心组成、缓存、频率等规格，保留全部数字 |
| K | 倍频解锁 | 若关心手动超频，还要核对主板支持与散热条件 |

[P05 20:11](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=5&t=1211) 的 [i9-12900K 规格页](https://www.intel.com/content/www/us/en/products/sku/134599/intel-core-i912900k-processor-30m-cache-up-to-5-20-ghz/specifications.html)把三种信息分开列出。第 12 代是产品代际，Alder Lake 是代号，`Q4'21` 是 2021 年第四季度上市。仅凭这些信息无法推断手上这颗芯片的出厂日。碰到 Core Ultra 等其他系列，先换用对应的 [Intel 命名表](https://www.intel.com/content/www/us/en/processors/processor-numbers.html)。

### 后缀与配置决策

回看 [P05 30:52](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=5&t=1852)、[P05 36:24](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=5&t=2184)、[P05 40:57](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=5&t=2457)，对照 [Intel 后缀说明](https://www.intel.com/content/www/us/en/support/articles/000058567/processors/intel-core-processors.html)。

- **F / KF**　这类桌面酷睿没有可用的处理器核显。普通家用机要另配显卡才能输出画面，显示器接独显。KF 同时具备 K 的解锁特性。主板背面有 HDMI 接口，仍要确认谁来产生画面。
- **U / H**　移动端 U 侧重能效，H 侧重性能。[P05 44:18](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=5&t=2658) 的 i7-12700H 是笔记本型号。整机功耗设置和散热会影响长时间运行的表现，H 本身也不能说明处理器是否可拆。
- **G1 至 G7**　部分旧款移动酷睿用这组标记表示集成图形级别。它和 AMD 桌面型号末尾的 G 有各自的含义。

**跨代比较练习**　[P05 28:36](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=5&t=1716) 把 i7-7700 和 i5-12600 放在一起。i7 的档位较高，i5 的代际较新，两个标签给出了相反的线索。若任务是编译，比较同一项目、同一工具链的干净构建耗时。若任务是游戏，固定显卡、分辨率、画质和场景，比较帧率与帧时间。还要算上更换主板和内存的成本。

> [P05 02:14](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=5&t=134) 提到的[摩尔定律](https://www.intel.com/content/www/us/en/newsroom/resources/moores-law.htm)描述集成电路晶体管数量的历史趋势。把相隔的月份换算成软件性能翻倍次数，会漏掉架构、功耗和软件本身的限制。

## 3. 用 AMD 的对照表练习按列比较

[P06 04:25](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=6&t=265) 的表格中，Ryzen（锐龙）是产品家族，Ryzen 9 是档位，7000 是系列，7950X3D 才能定位到具体款型。Ryzen 9 和 Core i9 的数字都指向较高档位，跨品牌表现仍要用同一任务衡量。

### 同为 16 核 32 线程，为什么还要看缓存

在 [P06 10:36](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=6&t=636) 暂停，先挡住型号列，根据参数找出哪一行带 3D V-Cache（堆叠缓存）。下面的数值可点型号核对。

| 桌面处理器 | 基础 / 最高加速频率 | L3 容量 | 默认 TDP |
| --- | --- | --- | --- |
| [Ryzen 9 7950X](https://www.amd.com/en/products/processors/desktops/ryzen/7000-series/amd-ryzen-9-7950x.html) | 4.5 / 5.7 GHz | 64 MB | 170 W |
| [Ryzen 9 7950X3D](https://www.amd.com/en/products/processors/desktops/ryzen/7000-series/amd-ryzen-9-7950x3d.html) | 4.2 / 5.7 GHz | 128 MB | 120 W |

X3D 这一行的 L3 容量翻倍，基础频率却更低。若游戏反复读取的一批数据能更多地留在缓存里，CPU 等内存的时间可能缩短。若显卡已花掉大部分帧时间，CPU 这点提速可能几乎看不出来。做长时间渲染时，直接对比同一场景的完成时间。**默认 TDP 是散热设计参数，估算整机用电还要看负载下的实测功率。**

### 旧机升级时，先看平台能否沿用

[P06 12:29](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=6&t=749) 切到上一批产品。[Ryzen 9 5950X](https://www.amd.com/en/products/processors/desktops/ryzen/5000-series/amd-ryzen-9-5950x.html) 也是 16 核 32 线程。假设电脑已装这款处理器，想单买 7950X3D 来升级，先在两份规格表里找三行。

| 字段 | 5950X | 7950X3D | 对升级的影响 |
| --- | --- | --- | --- |
| CPU Socket | AM4 | AM5 | 需要更换主板，再查目标主板支持列表和 BIOS 版本 |
| System Memory Type | DDR4 | DDR5 | 旧内存条不能沿用，新内存的容量和速率见[第 03 章](03-memory.md) |
| Graphics Model | 需另配显卡 | 带基础 Radeon 核显 | 新平台可核对主板视频接口，游戏仍要看具体显卡表现 |

两套方案的差价至少要把 CPU、主板、内存计入，再确认原有散热器的扣具能否复用。如果旧机在目标游戏中受显卡限制，先用[第 05 章](05-graphics.md)的思路验证瓶颈，避免花掉整套平台预算却没有改善帧率。

### 看到其他后缀时，先确定使用场景

| 课程例子 | 要问的问题 | 判断方法 |
| --- | --- | --- |
| [P06 05:17](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=6&t=317) Ryzen PRO | 企业采购多看什么？ | [PRO](https://www.amd.com/en/products/processors/technologies/pro-technologies.html) 涉及设备管理、安全和企业支持，游戏速度另测 |
| [P06 16:58](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=6&t=1018) Ryzen 7 8700G | 不配独显够用吗？ | 这颗带 [Radeon 780M](https://www.amd.com/en/products/processors/desktops/ryzen/8000-series/amd-ryzen-7-8700g.html)。上表的 7950X3D 也带基础核显。分别查有无核显、图形型号、满足目标画质时的帧率 |
| [P06 18:36](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=6&t=1116) Threadripper PRO 7995WX | 96 核 192 线程能让游戏大幅提速吗？ | 工作站常运行可拆成大量独立任务的程序。若游戏一直在等一个主线程，空余核心很难缩短这一帧 |
| [P06 24:18](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=6&t=1458) Ryzen 9 7945HX | HX 是否表示有堆叠缓存？ | [7945HX](https://www.amd.com/en/products/processors/laptop/ryzen/7000-series/amd-ryzen-9-7945hx.html) 是高性能移动型号。HX 指移动产品定位，堆叠缓存要另查。该时期还常见面向轻薄机型的 U 和偏重性能的 HS |

## 4. 回到开头，解释三个参数

### 为什么有 16 个核心，却只有 24 个硬件线程

[P07 00:57](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=7&t=57) 的商品页是 **i7-12700K**，[P07 05:20](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=7&t=320) 切到了 **i9-12900K**。把两页合成一张表，容易看出变化的是哪种核心。

| 型号 | 性能核 P | 能效核 E | 物理核心 | 逻辑处理器 |
| --- | ---: | ---: | ---: | ---: |
| i7-12700K | 8 | 4 | 12 | 8 × 2 + 4 = 20 |
| i9-12900K | 8 | 8 | 16 | 8 × 2 + 8 = 24 |

**物理核心**提供执行指令的硬件。**逻辑处理器**是系统可调度软件线程的执行位置。在[这两款第 12 代处理器](https://download.intel.com/newsroom/2021/client-computing/12th-gen-processor-product-brief.pdf)上，开启超线程后每个 P 核支持两个硬件线程，每个 E 核支持一个。同一个物理核上的两个线程会共享部分资源。软件可以创建更多线程，由系统轮流调度。[其他架构要重新核对](https://www.intel.com/content/www/us/en/support/articles/000091896/processors.html)。

### 最高 5.2 GHz 能维持多久

GHz 表示每秒十亿个时钟周期。不同架构执行同一个任务，所需周期数可能不同。[P07 06:15](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=7&t=375) 提到基础频率和睿频。基础频率是规格中的参考值，空闲时实际频率可以更低。负载上升时，处理器会在功率、电流、温度允许的范围内[自动加速](https://www.intel.com/content/www/us/en/support/articles/000007359/processors/intel-core-processors.html)。5.2 GHz 是这颗 i9 的最高睿频，单凭它无法推断全核持续频率或维持时长。自动睿频也无需手动超频。

### 30 MB 能帮到什么忙

[P07 08:05](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=7&t=485) 回到 i7 的 **25 MB**，开头的 i9 则是 **30 MB**。L1、L2、L3 缓存存放近期可能再用的指令和数据。一般越靠近核心，访问越快，容量越小。若数据在缓存里就能取到，叫作命中。若各级都找不到，可能要等内存。反复处理同一小块数据和顺序扫过一个巨大文件，对增加缓存的反应可能很不同。

## 5. 用 Windows 复现课堂读数

1. **认型号**　[P08 00:26](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=8&t=26) 右键开始菜单，选「设备管理器 → 处理器」。课堂画面重复列出同一个型号 16 次，代表系统识别的逻辑处理器。物理 CPU 数量另看任务管理器中的插槽数。
2. **区分规格和瞬时值**　[P08 03:25](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=8&t=205) 在 [CPU-Z](https://www.cpuid.com/softwares/cpu-z.html) 的 CPU 页找到 i9-9900KF、8 核 16 线程、L3 16 MB。规格行写着 3.60 GHz，当前核心约 4697 MHz。用画面的总线频率乘倍频验算，`99.93 MHz × 47 ≈ 4697 MHz`。
3. **核算跑分**　[P08 04:24](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=8&t=264) 等测试结束后，区分本机实测与软件内置参考。保留基准版本，避免误拿别的测试来比。
4. **看线程分布**　[P08 05:50](https://www.bilibili.com/video/BV1TL4y1N7ZM/?p=8&t=350) 用 `Ctrl + Shift + Esc` 打开「性能 → CPU」，右键图表，选择「将图形更改为 → 逻辑处理器」。重现一次卡顿，对照总利用率、各图变化和实际耗时。线程可能在核心间迁移，多看一段时间。

| CPU-Z 基准 17.01.64 | 本机 i9-9900KF | 参考 i9-12900K | 参考分 ÷ 本机分 |
| --- | ---: | ---: | ---: |
| 单线程 | 534.1 | 831 | 1.56 倍 |
| 多线程 | 5040 | 11440 | 2.27 倍 |

课堂画面只测了一台机器。多线程参考分约为本机的 2.27 倍，不能据此预言游戏帧率也变为 2.27 倍。同一画面还有一个容易混淆的数字 **9.44**，它等于本机多线程分数除以本机单线程分数，即 `5040 ÷ 534.1`。这个比值衡量同一处理器在这项测试中的并行收益，和两颗处理器之间的差距是不同的问题。

**自己做一遍。** 选取有明确起点与终点的工作，例如把同一个项目从头编译一次。固定输入、电源模式和程序版本，重复运行三次，记下中位耗时。若要算节约的时间比例，用 `(旧耗时 − 新耗时) ÷ 旧耗时`。再记录最慢的一次当时有哪些后台程序，判断差异能否复现。

## 章末检验

<details>
<summary>1. 把 i9-12900K 换成 i9-12900KF，只用主板的 HDMI 接显示器，预期会怎样？</summary>

在普通消费级主板上，KF 缺少可用核显，主板 HDMI 无法靠它输出画面。要为独显预留预算并把线接到独显，或改选有可用核显的型号。

</details>

<details>
<summary>2. 16 个逻辑处理器里，一个线程持续忙，其他几乎空闲。为什么总利用率很低，界面仍然卡？</summary>

用等权、等频的简化模型估算，一个逻辑处理器满载仅约占总量的 1/16，即 6.25%。若界面必须等待这个线程完成，空闲核心帮不上忙。可观察各线程负载，简化该任务，看看等待时间是否同步下降。

</details>

<details>
<summary>3. 一个任务用时 100 秒，其中 40 秒只能串行，其余部分提速到原来两倍。新耗时和整体加速比是多少？</summary>

新耗时为 40 + 60 ÷ 2 = 70 秒。整体加速比是 100 ÷ 70 ≈ 1.43，节约 30% 的时间。串行部分占比越高，单靠增加并行能力得到的收益越有限。

</details>

---

[◀ 整机与任务](01-system.md)　·　[视频索引](../review/videos.md)　·　[内存 ▶](03-memory.md)
