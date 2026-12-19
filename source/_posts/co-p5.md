---
title: "CO | p5"
date: 2026-12-19 00:00:00
categories:
  - 学习记录
tags:
  - 计算机组成原理
  - Verilog
  - MIPS
description: "从一条 lw 搭到五级流水线，手算转发和暂停，再拆解 LWNZ、LBSEL、LWDX、JODDAL 四道加指令题。附设计文档、手绘图与练习机器码。"
cover: /images/co-p5/cover.svg
---

P4 里，给寄存器堆的写地址接个 `rt`，给写入数据接个 DM 的输出，一条 `lw` 就差不多写完了。到了 P5，还是这两根线，我得先想一想，它俩现在说的是同一条指令吗？

这篇从一条 `lw` 开始，讲讲我是怎么接流水线、判断暂停，以及课上加指令的时候到底在改些什么的。仅记录我这版 CPU 的做法，供参考～

<!-- more -->

[在线阅读我的 P5 设计文档](/co-p5-design/) · [下载原文和两张手绘图](/downloads/co-p5-design.zip)

[五级流水线](#1-五级流水线) · [转发与暂停](#2-转发与暂停) · [分支与跳转](#3-分支与跳转) · [加指令例题](#4-加指令例题) · [CMP.v 加指令笔记](#5-cmpv-加指令笔记)

## 1. 五级流水线

### 1.1 各级功能

假设 `$21` 里存着 `0x0200`，内存地址 `0x0204` 处放着一个字 `0x12345678`。现在执行下面这条指令。

~~~mips
lw $17, 4($21)
~~~

翻译成人话就是找到 `$21` 指向的地址，往后走 4 个字节，把那里的一个字读出来，写给 `$17`。单周期里我们在一拍内把这些事全做完。现在每干完一段，就把下一段还要用的东西存进级间寄存器，下一拍接着干。

| 这一拍 | 这条 lw 在干什么 | 下一拍还得知道什么 |
| --- | --- | --- |
| F 取指 | 用 PC 去指令存储器 IM 取指令 | 指令、它自己的 PC |
| D 译码 | 读寄存器堆 GRF，拿到基址，扩展偏移量 | 基址 `0x0200`、偏移 4、目的编号 17 |
| E 执行 | 用 ALU 做加法 | 地址 `0x0204`、目的编号 17 |
| M 访存 | 去数据存储器 DM 读一个字 | 读数 `0x12345678`、目的编号 17 |
| W 写回 | 把读数写入 17 号寄存器 | 这条指令可以下班了 |

表里只列了这次要用的东西。我还把完整的指令和 PC 一路带下去了。D、E、M、W 各放一个 `Controller`，都译自己手里这条指令。这样加指令时，四份译码改同一个文件就好。

![我的五级流水线数据通路。蓝线是四组级间寄存器，彩色线是转发通路。](/co-p5-design/assets/p5-datapath.jpg)

图有点密，可以[点开原图](/co-p5-design/assets/p5-datapath.jpg)沿着白线从左往右看。四道蓝线依次是 `FDreg、DEreg、EMreg、MWreg`。图中画了两次 GRF，只是为了方便接线，代码里只有一个。

### 1.2 写回地址与数据

假设紧接着又取了四条互不相关的指令。到第 5 拍，五条指令同时在干活。

| F | D | E | M | W |
| --- | --- | --- | --- | --- |
| 第 5 条 | 第 4 条 | 第 3 条 | 第 2 条 | 第 1 条 lw |

此时 `D_rt` 已经是第 4 条指令的字段了。哪怕第 1 条的数算得完全正确，接上 `D_rt` 照样能写错人。

我在 D 级就给写入地址取了个名字 `A3`，即 GRF 的第三个地址端口。它只有 5 位，存的是寄存器**编号**。`WD` 才是准备写进去的 32 位**数据**。

~~~verilog
assign D_A3 = D_Write31 ? 5'd31 :
              D_RegDst  ? D_rd  : D_rt;

assign W_WD = W_PCtoReg  ? W_PCplus8 :
              W_MemtoReg ? W_Data_DM : W_outputA;
~~~

`D_A3` 经过 DE、EM、MW 三组寄存器，最终变成 `W_A3`。于是 GRF 读口接 D 级，写口接 `W_A3、W_WD、W_RegWrite`。顺便，打印寄存器写入用 `W_PC`，打印内存写入用 `M_PC`。你要是接了 `F_PC`，出错之后会对着一条完全无辜的指令看半天（）

## 2. 转发与暂停

### 2.1 ALU 结果转发

~~~mips
ori $8, $0, 5
add $9, $8, $8
~~~

假设复位后 `$8` 还是 0。第 3 拍，`ori` 在 E 算出 5，`add` 在 D 读到两个 0。看起来大事不妙，但 `add` 真正要做加法是在第 4 拍。

第 4 拍开头，5 已经越过 EM 寄存器，成了 `M_outputA`。给 ALU 的两个输入前各接一个选择器，发现要读的寄存器号都等于 `M_A3`，而且结果已经好了，就把两个 0 都换成 5。最后 `$9 = 10`，一拍都没停。这就是 **M → E 转发**。

我把选择器修正过的值叫作 `fixedRD`。看波形时，`E_RD1` 是 0 完全有可能，先看一眼最后进 ALU 的 `E_fixedRD1` 是多少。

### 2.2 访存指令的数据相关

这次换一组初值。`$21 = 0x0200`，地址 `0x0200` 处存着 `0x0240`。下面两组分开看。

~~~mips
# 第一组，$17 是要存的数
lw $17, 0($21)
sw $17, 4($21)

# 第二组，$17 是基址
lw $17, 0($21)
sw $8, 4($17)
~~~

第一组要把 `0x0240` 存到 `0x0204`。算地址只用 `$21`，至于 `$17` 里面是什么，等到 M 级真的要写内存的时候再告诉我就行了。

第二组要把 `$8` 存到 `0x0244`。这次 `$17` 在括号里，E 级算地址就得用。让我们假装两组都不停，看看第 4 拍会发生什么。

| 拍数 | lw | 第一组 sw | 第二组 sw |
| --- | --- | --- | --- |
| 3 | E 算出地址 `0x0200` | D 译码 | D 译码 |
| 4 | M 正在读内存 | E 用 `$21` 算地址 | E 现在就要 `$17`，来不及了 |
| 5 | W 可以提供 `0x0240` | M 正好拿到写入数据 | 如果之前等了一拍，现在才到 E，正好能用 |

第 4 拍的 `M_outputA` 倒是有个数，能直接转过去吗？它是 `0x0200`，我们要的是这个地址里面存的 `0x0240`。拿错的话，第二组也会写到 `0x0204`，巧不巧（）

所以第一组走 W → M，第二组在 D 等一拍，再走 W → E。把第二条换成 `beq $17, $0, target`，比较器就在 D，这回连 E 都等不到，要停两拍。

![每次只选一条指令紧跟 lw。D* 表示这一拍暂时不能离开 D 级，描边标出了第 5 拍的转发。](/images/co-p5/timing.svg)

这里约定转发从级间寄存器出发。要是直接把 DM 的组合读出送回 ALU，读内存、选操作数、做加法就得挤在同一拍里完成了。

### 2.3 T 模型

到这里再看 `Tuse` 和 `Tnew` 就简单多了。站在第 3 拍，后面的指令在 D，前面的 `lw` 在 E。

- `Tuse` 问后面那条指令，还能等几拍才用这个数？写内存的数据能等 2 拍，算地址的基址能等 1 拍，分支比较现在就要，填 0。
- `Tnew` 问前面那条指令，再过几拍才有这个数可以转发？`lw` 要走到 W，从 E 过去还差 2 拍。

所以三次比较分别是 `2 = 2`、`1 < 2`、`0 < 2`。每次停一拍，前面的 `lw` 都会往前走一级，后面这条还留在 D，重新比一次就行。

我的 `Controller` 里先给 D、E、M、W 编号 0、1、2、3。`t_rs` 和 `t_rt` 记在哪一级用，`t` 记在哪一级能取到结果。

| 指令 | t_rs | t_rt | t |
| --- | ---: | ---: | ---: |
| add、sub | 1 | 1 | 2 |
| ori | 1 | F | 2 |
| lui | F | F | 2 |
| lw | 1 | F | 3 |
| sw | 1 | 2 | F |
| beq | 0 | 0 | F |
| jr、bgtzl | 0 | F | F |
| jal | F | F | 0 |
| nop | F | F | F |

`F` 代表 `4'hf`，这一项用不上。比如 `lw` 要写 `rt`，不需要读它原来的值。`sw` 读两个寄存器，但不会给 GRF 写回结果。遇到 F 直接跳过这项，别拿它做减法。

当一条指令走到编号为 `k` 的级时，它的 `Tnew = max(t - k, 0)`。`lw` 的 `t` 固定为 3，经过 E、M、W 时 `Tnew` 就是 2、1、0。`add` 在 E 内算完，要到下一拍才从 M 转出来，所以表里填 2。`jal` 的 `PC+8` 在 D 就带着了，所以填 0。

**先看有没有读写同一个非零寄存器，再看数据赶不赶得上。** 以 D 的第一个读口等 E 的结果为例，下面是从 `D_stall` 里拆出来的一项。

~~~verilog
wire wait_rs_E;
assign wait_rs_E = (E_A3 != 0) && (D_rs == E_A3)
                && (D_t_rsuse != 4'hf) && (E_t_new != 4'hf)
                && (D_t_rsuse < E_t_new);
~~~

第二个读口同理，比较 `D_rt`，使用时间取 `D_t_rtuse`。再各写一份和 M 级比较的条件，最后把这些条件或起来。基础指令走到 W 时，能写的结果已经就绪，所以 W 仍要参与转发，但不用再等它一拍。

### 2.4 暂停控制

我这里的暂停信号只在 D 级产生。把几个选择器化简一下，大概就剩这三行。

~~~verilog
assign PC_en    = ~D_stall;
assign FD_en    = ~D_stall;
assign DE_clear =  D_stall;
~~~

PC 和 FD 保持，等数据的指令留在 D。原来 E 级的指令照常进 M，空出来的 E 级塞一个 `nop`。要是大家都停下来等 `lw`，那 `lw` 也在等大家，谁去把数取回来呢？

### 2.5 转发通路与优先级

我在设计草稿上给转发线涂了四种颜色。按起点数比盯着交叉的线数方便多了。

| 从哪里出发 | 送到哪里 | 条数 |
| --- | --- | ---: |
| W 级最终写回值 | D 两个读口、E 两个操作数、M 的存储写数据 | 5 |
| M 级存下来的 ALU 结果 | D、E 各两个 | 4 |
| M 级的 PC+8 | D、E 各两个 | 4 |
| E 级的 PC+8 | D 两个读口 | 2 |

按我这里把 `PC+8` 单独接出来的画法，一共 15 条。D 和 W 画的两个 GRF 其实是同一个。W 写、D 读撞在同一拍时，我把旁路接在了顶层的 `D_fixedRD1/2`。

再试试下面这三条。

~~~mips
ori $8, $0, 1
ori $8, $0, 2
add $9, $8, $0
~~~

`add` 在 E 级时，M 和 W 都很热心地要给它送 `$8`。M 送的是 2，W 送的是 1，当然要选离 `add` 更近的那次写入。**如果把第二条换成还没拿到结果的 `lw`，也不能因为 1 已经算好了就凑合用 1。** 该等还是得等。

还有一点很容易混。`Tuse >= Tnew` 说明到用的时候赶得上。至于**这一拍**选择器上出现的数能不能直接拿去算，还要看转发源是什么。前面第一组 `sw` 能放行，靠的是它最后有 W → M 这次机会。

## 3. 分支与跳转

### 3.1 分支地址与延迟槽

在 MARS 里打开 `Delayed branching`。假设从 `0x3000` 开始，下面这段跑完 `$8`、`$9`、`$10` 各是多少？

~~~mips
beq $0, $0, target    # 3000
ori $8, $0, 1         # 3004
ori $9, $0, 2         # 3008
target:
ori $10, $0, 3        # 300C
~~~

复位后答案是 1、0、3。`beq` 在 D 级比较时，F 级已经取到了 `0x3004` 那条 `ori`。比较结果决定下一次去哪里取指，已经取到的这条还会执行。这个位置就是延迟槽。普通 `beq` 即使不跳也照常执行它。

这里立即数是 2，因为目标地址和 `0x3004` 差了两个字。`F_PC` 已经等于 `D_PC + 4`，所以 NPC 里用 `F_PC` 加偏移就行。再加一次 4 就成功跳过目标指令了（）

往回跳时，偏移量是负数。我的写法是先在低位拼两个 0，再把这个 18 位数符号扩展到 32 位。

~~~verilog
assign sign_ext_left2 = {{14{imm16[15]}}, imm16, 2'b00};
assign NPC_IMM16 = F_PC + sign_ext_left2;
~~~

### 3.2 链接地址与返回

`jal` 存的则是它自己的 `PC+8`。这里特意让延迟槽马上读 `$31`，跳过去第一条又是 `jr $31`。只测最后能不能回来，很容易漏掉第一次读错的情况。

~~~mips
    jal jump_func
    add $23, $31, $0
jump_return:
    sw  $23, 12($20)
    sw  $24, 16($20)
    beq $0, $0, done
    nop
jump_func:
    jr  $31
    ori $24, $0, 1
done:
    nop
~~~

假设这条 `jal` 在 `0x3074`，那么 `$23` 应该是 `0x307C`。至于 `$24`，回来时应该已经被 `jr` 的延迟槽改成了 1。

### 3.3 延迟槽清除

普通 `beq` 跳不跳都执行延迟槽。换成我练习的 `bgtzl`，当有符号的 `rs` 小于等于 0 时，要把延迟槽取消。

假如前面恰好是给 `rs` 赋值的 `lw`，旧值为 0，新值为 1。暂停期间，比较器拿到的值还不能用。偏偏我的 `FDreg` 先判断清空，再判断使能，哪怕 `FD_en = 0`，只要 `FD_clear = 1`，D 级这条还在等数据的分支就没了。

所以多加一个条件，**等分支可以离开 D 级了，再决定清不清槽**。

~~~verilog
assign FD_clear = signal_clear_delay && !D_stall;
~~~

## 4. 加指令例题

四道题按《P5 指令扩展题单（按年份）》整理。每题单独从课下 CPU 开始改，代码里的 `LWNZ` 等是内部类型名。各工程的新指令都用了内部编号 `6'b001010`，合并时要分开编号。指令最高六位的操作码另见各题题干。

| 例题 | 关键问题 |
| --- | --- |
| [LWNZ](#41-lwnz-条件写回) | 读到 0 时，怎样保留寄存器的旧值？ |
| [LBSEL](#42-lbsel-字节选取与写回) | 什么时候写基址寄存器？ |
| [LWDX](#43-lwdx-目的编号计算) | 目的编号未知时，怎样缩小暂停范围？ |
| [JODDAL](#44-joddal-跳转与链接) | 哪条路径可以不用等 `rt`？ |

[下载四道题的九组机器码和逐条说明](/downloads/co-p5-examples.zip)。文中的自定义助记符方便看题，普通 MARS 不认识它们。想自己跟一遍，可以直接对照包里的 `listing.txt`。

### 4.1 LWNZ 条件写回

**题干**　题单第 66 题，P5-M07，第 50 页。格式为 `lwnz rt, offset(base)`，编码为 `110100 | base | rt | offset16`。

将旧的 `GRF[base]` 加上符号扩展后的 16 位字节偏移，从该地址读出一个 32 位字。读数非零就写进 `rt`，读数为零则保留 `rt` 的旧值。

**手算**　如果 `$14` 一开始就是 0，写入 0 和保留旧值看起来一模一样。所以先给它塞个显眼的数。

~~~mips
ori  $21, $0, 0x0200
ori  $14, $0, 0xBEEF
lwnz $14, 0($21)
add  $9, $14, $0
~~~

内存是 0 时，`$14` 和 `$9` 都应该是 `0xBEEF`。把内存改成 7，再跑一遍，两个都应该是 7。后面这条 `add` 专门用来抓“写回没错，转发错了”。

**实现**　在 `Controller` 里识别 `110100`，给它和 `lw` 一样的 `EXTop、ALUsrc、MemtoReg、RegWrite`，都置 1。`RegDst = 0` 先选 `rt`，`MemWrite = 0`。ALU 走加法，T 表填 `(1, F, 3)`。保留旧值只要这次别写就行，不用额外读一次旧的 `rt`。

D 级看不见内存里的数，等到 M 再决定。我的 GRF 不写 0 号寄存器，转发也排除了目的编号 0，于是可以直接借用这个判断。

~~~verilog
wire cancel_write;
wire [4:0] M_fixedA3;
assign cancel_write = (M_type == LWNZ) && (M_Data_DM == 0);
assign M_fixedA3 = cancel_write ? 5'd0 : M_A3;

// MWreg 实例中
// .M_A3(M_fixedA3), .M_data(M_Data_DM)
~~~

如果只写 `M_Data_DM == 0` 就把 `A3` 清掉，旁边正常路过的 `add` 也可能遭殃。记得限定本级指令类型。到了 W 级，用已经传过来的 `W_A3`，这时候的 `M_Data_DM` 已经属于下一条指令。

**易错点**　试试把上面最后一条换成 `sw $14, 4($21)`。假如 `lwnz` 读到 0，W 级的目的号已经被改成 0，自然不会再给 `sw` 补一次数据。如果前面误把 `M_outputA` 里的地址 `0x0200` 当成 `$14` 转过去，就会把本来正确的 `0xBEEF` 覆盖掉。

在这个例子里，`sw` 应该把旧值 `0xBEEF` 存到 `0x0204`。所以我把 `LWNZ` 从 M 级的 ALU 结果转发中排除，读到非零值时再从 W 转发。具体要改的四条线见[第 5.5 节](#55-转发与暂停)。

### 4.2 LBSEL 字节选取与写回

**题干**　题单第 67 题，P5-M08，第 51 页。格式为 `lbsel rt, offset(base)`，编码为 `110101 | base | rt | offset16`。

用旧基址加上符号扩展后的字节偏移，按小端顺序取出地址对应的一个字节。把它看成有符号数，负数就符号扩展后写入 `base`，非负数就零扩展后写入 `rt`。另一个寄存器保持原值。

**手算**　假设 `$21 = 0x0200`、`$14 = 0xBEEF`，从 `0x0200` 开始的一个字是 `0x0000807F`。下面两行各自从相同的初值出发。

| 指令 | 取出的字节 | 最后的 `$21` | 最后的 `$14` |
| --- | --- | --- | --- |
| `lbsel $14, 0($21)` | `7F` | `00000200` | `0000007F` |
| `lbsel $14, 1($21)` | `80` | `FFFFFF80` | `0000BEEF` |

第二行是拿原来的 `0x0200` 算地址，算完才改 `$21`。要是下一次还想用它当基址，记得重新赋值（）

**实现**　照着 `lw` 算地址，T 表填 `(1, F, 3)`。DM 里 `RAM[addr >> 2]` 已经把整个字取出来了，地址最低两位告诉我们要右移 0、8、16 还是 24 位。右移完用一根 8 位线接住，留下低八位。

~~~verilog
// DM.v
// output [7:0] data_byte
assign data_byte = Data_DM >> (addr[1:0] * 8);
~~~

把 `data_byte` 声明为 DM 的输出，在顶层接到 `M_data_byte`。非负数最高位是 0，复制它 24 次恰好就是零扩展，所以两种情况共用一条扩展表达式。

~~~verilog
wire [31:0] M_byte_ext, M_fixed_Data_DM;
wire [4:0] M_fixedA3;
assign M_byte_ext = {{24{M_data_byte[7]}}, M_data_byte};
assign M_fixed_Data_DM = (M_type == LBSEL) ? M_byte_ext : M_Data_DM;
assign M_fixedA3 = (M_type == LBSEL && M_data_byte[7]) ? M_rs : M_A3;
~~~

`MWreg` 的 `.M_A3` 接 `M_fixedA3`，`.M_data` 接 `M_fixed_Data_DM`。这两根线一起改。只改编号会给正确的人送去整个字，只改数据会把负数送给 `rt`。普通 `lw` 还得吃原来的整字。

**易错点**　假设紧跟着 `add $9, $21, $0`。当 `lbsel` 在 E 时，默认的 `E_A3` 还是 14。照搬原来的判断，拿 21 和 14 一比，不等，放行。等到 M 才发现那个字节是负的，应该写 21。这时候 `add` 已经在 E 里拿旧基址做加法了。

因此在最终编号出来之前，先问 `D_rs` 是不是两个候选之一。可以把原来很长的判断拆成两行。

~~~verilog
wire hit_E_rs, wait_E_rs;
assign hit_E_rs = (E_type == LBSEL)
                ? (D_rs == E_rs || D_rs == E_rt)
                : (D_rs == E_A3);
assign wait_E_rs = (D_rs != 0) && hit_E_rs
                 && (D_t_rsuse != 4'hf) && (E_t_new != 4'hf)
                 && (D_t_rsuse < E_t_new);
~~~

同样处理另一个读口和 M 级的候选。等 `lbsel` 到了 W，只有最终选中的寄存器能收到转发。比如第二行的 `0xFFFFFF80` 只给 `$21`，不能顺便送给 `$14`。

### 4.3 LWDX 目的编号计算

**题干**　题单第 63 题，第 33 页，属于重构练习。这里记作 `lwdx idx, offset(base)`。编码依次为 6 位操作码、5 位 `base`、5 位 `idx`、16 位 `offset`。题单没指定操作码，我这份工程用 `111110`。

1. 用旧的 `GRF[base]` 加符号扩展的字节偏移，保留低 32 位得到 `vAddr`。它可以不对齐。把低两位清零，读出对齐地址处的 32 位字 `word`。
2. 用 `vAddr[6:2]` 与 `word[4:0]` 异或，再把异或结果最低位清零，得到 `masked`。
3. 把 `idx` 这个五位编号与 `masked` 相加，对 32 取模，得到目标编号。把原来的整个 `word` 写到那里。编号为 0 时丢弃写入。

**手算**　假设 `$21 = 0x0200`，内存 `0x0200` 处的字为 6。执行 `lwdx $29, 3($21)`。

~~~text
vAddr       = 0x0203
对齐后地址   = 0x0200
vAddr[6:2]  = 00000
word[4:0]   = 00110
masked      = (00000 XOR 00110) AND 11110 = 00110
target      = (29 + 6) mod 32 = 3
~~~

所以最后 `$3 = 6`。`$29` 里面存多少都没关系，这里只用到了 29 这个编号。换成读出 7 再算一遍，最低位被清掉，目标仍是 3，但这次存进去的是 **7**。

**实现**　基址在 E 用，`idx` 不读寄存器，数据到 W 才能转发，还是 `(1, F, 3)`。原来 DM 用 `addr >> 2` 访问字数组，低两位已经去掉，不用再让 ALU 对地址做一遍处理。

~~~verilog
wire [4:0] masked, M_fixedA3;
wire [5:0] sum;
assign masked = (M_addr[6:2] ^ M_Data_DM[4:0]) & 5'h1e;
assign sum = {1'b0, M_rt} + {1'b0, masked};
assign M_fixedA3 = (M_type == LWDX) ? sum[4:0] : M_A3;
~~~

取低 5 位就完成了模 32。MW 里的目的端接修正值，数据端依旧接 `M_Data_DM`。

**易错点**　目的编号会回绕，不能只跟原来的 `idx` 比。再看一眼 `11110`。异或出来的东西再奇怪，最后也只能加上一个偶数，减掉 32 还是不改变奇偶性。于是 `idx = 29` 时，下一条指令如果读 `$8`，这条 `lwdx` 肯定管不着它。若读 `$3` 就有可能，接下来再比使用时间。

判断 D 级的 `rs` 会不会读到这条指令的结果时，比较编号最低位。命中后还要检查 `D_rs != 0` 和 `Tuse < Tnew`。

~~~verilog
assign hit_E_rs = (E_type == LWDX)
                ? (D_rs[0] == E_rt[0])
                : (D_rs == E_A3);
~~~

这里 `E_rt[0]` 是编号最低位。还有个很隐蔽的地方，应该排除的是**后续指令读 `$0`**，不能看见 `idx = 0` 就断定前面的指令什么都不写。`0 + 6` 也可以写 `$6` 啊。

### 4.4 JODDAL 跳转与链接

**题干**　题单第 47 题，P5-M06，第 45 页。格式为 `joddal rs, rt, offset`，编码为 `110011 | rs | rt | offset16`。两条路径都把本条指令的 `PC+8` 写进 `$31`，下面算目标时都用写入前的寄存器值。

| 条件 | 延迟槽 | 跳往哪里 |
| --- | --- | --- |
| `GRF[rs]` 是奇数 | 执行 | `PC + 4 + (sign_ext(offset) << 2)` |
| `GRF[rs]` 是偶数 | 取消 | `GRF[rt] + (GRF[rs] & 0xC)` |

这里看的是寄存器里的**值**。`$8` 里装个 3，照样走奇数路径。

**手算**　附件中 `joddal` 在 `0x3014`，前一条 `lw` 给 `$9` 读来 `0x3028`。延迟槽故意写了 `add $10, $31, $0`，初始 `$10 = 0`。

| `$8` 的值 | 目标地址怎么算 | `$10` 的结果 | 等前一条 lw |
| --- | --- | --- | --- |
| 3 | `0x3018 + 3 × 4 = 0x3024` | `0x301C` | 0 拍 |
| 10 | `0x3028 + (10 & 12) = 0x3030` | 0 | 2 拍 |

两次 `$31` 都是 `0x301C`。如果只看 `$31`，哪怕延迟槽两次都执行了，也发现不了。现在多看一个 `$10` 就知道了。

**实现**　链接跟 `jal` 一样，目标地址由 NPC 选，清不清延迟槽由 FD 控制。先照着 `jal` 把 `RegWrite、Write31、PCtoReg` 置 1，`t = 0`。再把这条指令加进 `E_isPCplus8` 和 `M_isPCplus8` 的判断里，否则虽然最后写对了 `$31`，延迟槽里读它的人可能等不到正确的链接值。

CMP 要看的是经过转发的 `D_fixedRD1`。另开一根 `zero_new` 表示“当前是 JODDAL 且走奇数路径”，别把原来 `beq` 的 `zero` 改坏了。

~~~verilog
assign zero_new = (D_type == JODDAL) && D_fixedRD1[0];
assign cancel_slot = (D_type == JODDAL) && !D_fixedRD1[0];
assign FD_clear = !D_stall && (cancel_slot || cancel_bgtzl);
~~~

这里为了方便看，把 CMP 的逻辑展开在顶层了。`cancel_bgtzl` 代表原来那条清槽条件。特别注意，偶数路径照样跳转，也照样链接，只是取消那一条槽指令。

原来四种地址用 2 位刚好装满。我的做法是把 Controller 的输出、顶层的 `D_NPC_sel` 和 NPC 的输入都扩到 3 位，给新选项分配 `3'b100`。漏改中间那根线，它就会非常贴心地帮你截成 `00`（）

~~~verilog
// NPC 内，GRF_rs、GRF_rt 接 D 级两个转发后的读口
assign NPC_NEW = zero_new ? NPC_IMM16
                         : GRF_rt + (GRF_rs & 32'h0000_000c);
~~~

`NPC_IMM16` 就是第 3 节算好的相对跳转地址。偶数路径保留第 3、2 位原来的权重，增量只可能是 0、4、8、12。直接取 `GRF_rs[3:2]` 去加就变成了 0、1、2、3。

**易错点**　奇数路径不读 `rt`，写死使用时间会多停两拍。`Controller` 先填 `(0, 0, 0)`。假如前一条是 `lw $9, 0($21)`，后一条是 `joddal $8, $9, 3`，当 `$8` 为奇数时，算目标完全用不到 `$9`。于是我在 `mips.v` 中加了这一句。

~~~verilog
assign D_t_rtuse = zero_new ? 4'hf : D_t_rt;
~~~

`rs` 本身还是要等的。尤其是 `rs` 还没就绪时，不能拿旧值决定清槽，这也是前面 `!D_stall` 不能省的原因。

## 5. CMP.v 加指令笔记

下面是我写在 `CMP.v` 的 `endmodule` 后面的注释。引用框里是当时给自己留的提醒，下面配上对应的代码。每道题都单独改了一份 CPU，所以不同题里的 `6'b001010` 都指各自的新指令。

### 5.1 计算型

> 修改ALU和controller即可

比如 `pcxor`，两个寄存器的值异或之后，数一数有多少个 1。和 `add` 一样，在 E 级用两个数，结果写到 `rd`。所以 `Controller.v` 里跟着 `add` 填，`(t_rs, t_rt, t)` 也是 `(1, 1, 2)`。

~~~verilog
// pcxor / Controller.v
wire pcxor;
assign pcxor = (Opcode == 6'b000000 && Func == 6'b111000) ? 1'b1 : 1'b0;
assign RegDst = (add || sub || pcxor) ? 1'b1 : 1'b0;
~~~

> 先wire再assign
> 计数器要在进入always块后置0

~~~verilog
// pcxor / ALU.v
wire [31:0] AxorB;
assign AxorB = inputA ^ inputB;

integer i;
reg [31:0] count;
always @(*) begin
    count = 0;
    for (i = 0; i < 32; i = i + 1) begin
        if (AxorB[i] == 1) count = count + 1;
    end
end
~~~

最后在 `outputA` 的选择里加一项 `(type == PCXOR) ? count :`。比如两个数分别是 `1010` 和 `0011`，异或得到 `1001`，写回的是 2。

### 5.2 清除延迟槽

> D级产生跳过延迟槽信号signal_clear_delay
> 在mips中若signal_clear_delay，FD_clear为1，清空延迟槽
> 但在D_stall为1时，signal_clear_delay不产生作用。具体修正参考fixedsignal
> 补全Controller

~~~verilog
// CMP.v
assign signal_clear_delay =
    (type == BGTZL && $signed(inputA) <= $signed(32'h00000000))
    ? 1'b1 : 1'b0;

// mips.v
wire fixedsignal;
assign fixedsignal = (signal_clear_delay && (~D_stall));
assign FD_clear = (fixedsignal) ? 1'b1 : 1'b0;
~~~

`bgtzl` 还停在 D 级时，FD 里存的是谁？就是这条 `bgtzl` 自己。所以 `~D_stall` 不能漏，不然想清延迟槽，结果把自己清掉了（）

> 好好读题理解！NPC里的sign_ext已经是左移两位后的……别直接当纯sign_ext复用

~~~verilog
// NPC.v
assign sign_ext_left2 = {{14{imm16[15]}}, imm16, 2'b00};
assign NPC_IMM16 = F_PC + sign_ext_left2;
~~~

看最后拼上的 `2'b00`。立即数填 3，这根线上的值已经是 12 了。

### 5.3 未定写使能

**D、E 级能决定写不写**

> 在能产生是否要写的级里产生signal，传入mips（signal为1代表不需要写【不会影响其他指令的写入】）
> 一旦signal为1，把这级的A3fixed为`$0`

`A3` 是要写的寄存器编号。我的 GRF 不写 `$0`，所以把编号改成 0 就能取消这次写入。比如 `blezalc` 在 D 级就能判断，`rs` 的值大于 0 时不链接。

~~~verilog
// blezalc / CMP.v
assign no_write = (type == BLEZALC && $signed(inputA) > 0) ? 1'b1 : 1'b0;

// blezalc / mips.v
wire no_write;
wire [4:0] D_fixedA3;
assign D_fixedA3 = (no_write) ? 5'b0 : D_A3;

// DEreg 的输入
.D_RD1(D_fixedRD1), .D_RD2(D_fixedRD2), .D_A3(D_fixedA3),
~~~

> 同步修改传入流水器寄存器的该A3和D_stall中的该A3

如果到 E 级才知道，就用我在注释里留的这两行。`EMreg` 的输入和 `D_stall` 里用来判相关的 `E_A3` 都要跟着换，能从 E 提前转发的也要一起看。

~~~verilog
wire [4:0] E_fixedA3;
assign E_fixedA3 = signal ? 5'b00000 : E_A3;
~~~

> 如果是决定是否链接的，别忘了mips里的E_isPCplus8、M_isPCplus8

`blezalc` 要链接时，延迟槽可能马上就要读 `$31`。原来只有 `jal` 走的两条 `PC+8` 通路，现在也要认得它。

~~~verilog
// blezalc / mips.v
assign E_isPCplus8 = (E_type == 6'b000111 || E_type == 6'b001010);
assign M_isPCplus8 = (M_type == 6'b000111 || M_type == 6'b001010);
~~~

**M 级才知道写不写**

> 在mips里修改的时候，一定要M_type是新指令才判断是不是要变成`$0`（D、E级的情况下他们传出的signal已经隐含确认为新指令这一步）

~~~verilog
// lwnz / mips.v
wire [4:0] M_fixedA3;
assign M_fixedA3 = (M_type == 6'b001010 && M_Data_DM == 32'h0)
                 ? 5'b00000 : M_A3;

// MWreg 的输入
.M_outputA(M_outputA), .M_A3(M_fixedA3), .M_data(M_Data_DM),
~~~

同样读到 0，`lwnz` 要保留旧值，普通 `lw` 要把 0 写进去。少写一个 `M_type == 6'b001010`，这两条指令就没区别了。这里还要改[从 M 级出来的四条转发](#55-转发与暂停)。

### 5.4 未定寄存器

> 在能确定的时候产生一个fixedA3
> 注意关注其他指令要落入后者M_A3，不要写反了影响其他指令！
> MW流水线里传入M_fixedA3
> 修改转发通路
> 修改阻塞赋值　见最后
> 补全ALU和Controller

这里的“阻塞”指 `D_stall` 的暂停判断。拿 [LBSEL](#42-lbsel-字节选取与写回) 来看，原来默认写 `rt`。读出来的字节是负数时，才改写 `rs`。

~~~verilog
// lbsel / mips.v
wire [4:0] M_fixedA3;
assign M_fixedA3 = (M_type == 6'b001010 && M_data_byte[7] == 1)
                 ? M_rs : M_A3;
~~~

这里保留 `: M_A3` 很重要。假如写成 `: M_rt`，单看这条 `lbsel` 没什么问题，路过的 `add` 就要把结果写到 `rt` 里去了（）

> 注意阻塞是不是有两种情况，比如：读数最高位为零时写到【读数最低四位】指定的寄存器，否则写到【rt】。

这是另一个例子。假设 `rt = 21`，读数最低四位能表示 0～15。后一条指令要读 `$8` 或 `$21`，都有可能相关。读 `$18` 就不用等。把这个条件写进 `D_stall` 时，先排除读 `$0` 的情况。

~~~verilog
// 以上面这道题为例，单看 D 的 rs 和 E 级新指令
wire hit_E_rs;
assign hit_E_rs = (D_rs != 5'b0) && (D_rs < 5'd16 || D_rs == E_rt);
~~~

### 5.5 转发与暂停

**从 M 级出来的四条转发**

> 针对M，还需：
> 停掉所有来自M的转发　见最后
> 对于在M级会产生M_fixedA3的，不管是未定写使能还是未定寄存器，都要按这个，如果是新指令就停掉

这里说的是上面这几道访存题。`M_outputA` 里装的是地址，拿它去转发会把旧值盖掉。看判断开头的 `M_type != 6'b001010`，只拦住这条新指令，其他指令照常转发。

~~~verilog
assign D_RD1_from_M =
    (M_type != 6'b001010 && ~M_isPCplus8 && M_A3 != 5'b0 && D_rs == M_A3 &&
     D_t_rsuse != 4'hf && M_t_new != 4'hf && D_t_rsuse >= M_t_new) ? 1'b1 : 1'b0;
~~~

剩下三处同样加这个条件。改完可以按这个表找一遍。

| 送到哪里 | 读 rs | 读 rt |
| --- | --- | --- |
| D 级 | `D_RD1_from_M` | `D_RD2_from_M` |
| E 级 | `E_RD1_from_M` | `E_RD2_from_M` |

**D_stall 里要比较谁**

> 以下均不需要使用fixed

这里指的是 `CMP.v` 末尾那份 M 级才定写入编号的模板。前面的指令还在 E、M 时，先把可能写的编号都考虑进去。等它到了 W，`M_fixedA3` 已经存进了 `MWreg`，直接比 `W_A3` 就行。

比如 `lbsel` 后面跟着 `add $9, $21, $0`。如果 `base = 21`、`rt = 14`，只比 `14` 会漏掉 `21`。所以我把注释模板里的 `【D_rs >= E_A3】` 换成了下面这两个判断。

~~~verilog
// lbsel / mips.v，D_stall 的第一项
(E_type == 6'b001010 && D_rs != 5'b0 && (D_rs == E_rt || D_rs == E_rs) &&
 D_t_rsuse != 4'hf && E_t_new != 4'hf && D_t_rsuse < E_t_new) ? 1'b1 :
~~~

> 转发的判断中一个名字会出现至少两次，记得都要改

从第一个读口改到第二个读口时，`D_rs` 换成 `D_rt`，两处 `D_t_rsuse` 也都要换成 `D_t_rtuse`。至于前一条 `lbsel` 的两个候选，还是 `E_rt` 和 `E_rs`。

<details>
<summary>展开看 LBSEL 完整的 D_stall</summary>

~~~verilog
assign D_stall =
    (E_type == 6'b001010 && D_rs != 5'b0 && (D_rs == E_rt||D_rs==E_rs) &&
     D_t_rsuse != 4'hf && E_t_new != 4'hf && D_t_rsuse < E_t_new) ? 1'b1 :
    (E_type == 6'b001010 && D_rt != 5'b0 && (D_rt == E_rt||D_rt==E_rs) &&
     D_t_rtuse != 4'hf && E_t_new != 4'hf && D_t_rtuse < E_t_new) ? 1'b1 :

    // E 级的普通指令
    (E_type != 6'b001010 && E_A3 != 5'b0 && D_rs == E_A3 &&
     D_t_rsuse != 4'hf && E_t_new != 4'hf && D_t_rsuse < E_t_new) ? 1'b1 :
    (E_type != 6'b001010 && E_A3 != 5'b0 && D_rt == E_A3 &&
     D_t_rtuse != 4'hf && E_t_new != 4'hf && D_t_rtuse < E_t_new) ? 1'b1 :

    // M 级的新指令，M_A3 仍保存原 rt
    (M_type == 6'b001010 && D_rs != 5'b0 && (D_rs == M_rt||D_rs==M_rs) &&
     D_t_rsuse != 4'hf && M_t_new != 4'hf && D_t_rsuse < M_t_new) ? 1'b1 :
    (M_type == 6'b001010 && D_rt != 5'b0 && (D_rt == M_rt||D_rt==M_rs) &&
     D_t_rtuse != 4'hf && M_t_new != 4'hf && D_t_rtuse < M_t_new) ? 1'b1 :

    // M 级的普通指令
    (M_type != 6'b001010 && M_A3 != 5'b0 && D_rs == M_A3 &&
     D_t_rsuse != 4'hf && M_t_new != 4'hf && D_t_rsuse < M_t_new) ? 1'b1 :
    (M_type != 6'b001010 && M_A3 != 5'b0 && D_rt == M_A3 &&
     D_t_rtuse != 4'hf && M_t_new != 4'hf && D_t_rtuse < M_t_new) ? 1'b1 :

    // W 级使用流水后的最终编号
    (W_A3 != 5'b0 && D_rs == W_A3 &&
     D_t_rsuse != 4'hf && W_t_new != 4'hf && D_t_rsuse < W_t_new) ? 1'b1 :
    (W_A3 != 5'b0 && D_rt == W_A3 &&
     D_t_rtuse != 4'hf && W_t_new != 4'hf && D_t_rtuse < W_t_new) ? 1'b1 : 1'b0;
~~~

</details>

**JODDAL 什么时候不用等 rt**

> 总是链接。rs 为奇数时执行槽并相对跳转。为偶数时清槽，跳到旧 rt 加 rs 的 bit3、bit2 对应地址增量。
> 因为控制器给 joddal 的 rt 固定设置了 Tuse = 0。这样即使 rs 为奇数、目标地址只由 PC 和偏移决定，`D_stall` 也会等 rt 就绪。

~~~verilog
// joddal / CMP.v
assign zero_new = (type == JODDAL && inputA[0] == 1) ? 1'b1 : 1'b0;

// CMP.v 注释里记的 mips.v 改法
assign D_t_rtuse = zero_new ? 4'hf : D_t_rt;
~~~

> zero_new 已经表示「当前是joddal，且转发后的 rs 为奇数」。为真时，`4'hf` 表示本条指令无需读取 rt。偶数路径仍用 D_t_rt = 0

### 5.6 未定写回数据

> 如果未定写的WD，在能确定时就确定，产生类似M_fixed_Data_DM的值，并且修正有关的所有M_Data_DM

`A3` 管写到哪儿，`WD` 管写进去什么。还是刚才的 `lbsel`，假设 DM 读到 `0x0000807F`，需要的是第 1 号字节 `0x80`。把 `A3` 改成 `rs` 只解决了写给谁的问题，还得把整个字换成 `0xFFFFFF80`。

> 可以在DM里算好最终数据（从Controller中传出is新指令，用于DM里判断）。如果只是简单的选择，可以把新指令结果和原始结果都传出来，在MWreg里的M_data接线那里用一个判断

~~~verilog
// lbsel / DM.v
output [7:0] data_byte
// ...
assign data_byte = Data_DM >> (addr[1:0] * 8);

// lbsel / mips.v
wire [31:0] M_data_byte_ext;
assign M_data_byte_ext = {{24{M_data_byte[7]}}, M_data_byte};

// MWreg 的端口
.M_A3(M_fixedA3),
.M_data((M_type == 6'b001010) ? M_data_byte_ext : M_Data_DM),
.W_A3(W_A3), .W_data(W_Data_DM)
~~~

> fix后的任何数据，都要关注他对其他部件端口、其他判断条件的影响，要同步连接修正值

这里直接在 `.M_data` 选好了。到了 W 级，`W_Data_DM` 已经是该写的数，GRF 写入和 W 级转发都拿 `W_WD`。

~~~verilog
assign W_WD = (W_PCtoReg)  ? W_PCplus8 :
              (W_MemtoReg) ? W_Data_DM :
                             W_outputA;
~~~

### 5.7 接线易错点

**加端口**

> 添加端口一定要注意输出端、接收端、mips里是否要wire声明
> CMP里的inputB只是grf[rt]，想要imm16需要自己加端口传进去

比如 `cjoc` 要用立即数的低三位决定从哪一位开始取数。`inputB` 还接着转发后的 `D_fixedRD2`，另外给 `imm16` 开个口。

~~~verilog
// cjoc / CMP.v 的端口
input [15:0] imm16,

// CMP.v 内部
wire [7:0] window;
assign window = inputA[imm16[2:0] +: 8];

// cjoc / mips.v
wire [15:0] D_imm16;
assign D_imm16 = D_Instr[15:0];
CMP CMP (.inputA(D_fixedRD1), .inputB(D_fixedRD2),
         .type(D_type), .zero(D_zero),
         .signal_clear_delay(signal_clear_delay), .imm16(D_imm16));
~~~

**看级数**

> 在草稿上写一下自己的命名，看好前面有没有级标识！
> 使用的信号要同级，不要产生在W级使用M级信号的问题
> D级和E级都要用的数据一定要流水过去或者重新算，不要在mips里链接同一个值（级数不对）

比如 `revclz` 在 D 级要看立即数最低位，决定哪个读口用不上。到了 E 级，ALU 也要看这一位。我的指令本身就跟着流水了，所以直接各取一次。

~~~verilog
// revclz / mips.v
assign D_imm16 = D_Instr[15:0];
assign E_imm16 = E_Instr[15:0];

assign D_t_rsuse = (D_type == 6'b001010 && D_imm16[0] == 1) ? 4'hf : D_t_rs;
assign D_t_rtuse = (D_type == 6'b001010 && D_imm16[0] == 0) ? 4'hf : D_t_rt;

ALU ALU (.inputA(E_inputA), .inputB(E_inputB), .type(E_type),
         .outputA(E_outputA), .imm16(E_imm16));
~~~

假设前一条的最低位是 0，后一条是 1。前一条刚到 E，本来要做按位翻转。要是给 ALU 接了 `D_imm16`，它一看，哦，1，去数前导零了（）

---

这次整理时参考了 Kamonto 的[《一本书教你通关计组实验（下）》第五章](https://kamonto.github.io/Kamonto_blog/2025/10/14/%E4%B8%80%E6%9C%AC%E4%B9%A6%E6%95%99%E4%BD%A0%E9%80%9A%E5%85%B3%E8%AE%A1%E7%BB%84%E5%AE%9E%E9%AA%8C%EF%BC%88%E4%B8%8B%EF%BC%89/)。想从单周期开始一步步搭到流水线，也可以去看看那篇。
