# 03. 接口、时钟块、虚接口与 SVA 断言

在将软件驱动（Testbench 类）与硬件电路（DUT 模块）相连的过程中，**信号竞争冒险（Race Condition）**与**接口端口繁琐维护**是经典 Verilog 平台的两大痛点。SystemVerilog 引入的 `interface`、`clocking block` 和 `virtual interface` 彻底化解了这一矛盾。

::: info 先看全局：本章第 1、2、3 节代码其实是在给同一根 `apb_if` 逐层“叠装备”
实际工程中，下面几节并不是几个分开的 `interface`，而是**写在同一个 `interface apb_if ... endinterface` 里的完整体**（为了由浅入深、避免一上来代码过长，本章才分节逐层往上加功能）：

1. **第 1 节（`interface` + `modport`）—— 造出总线、分清方向**：把 8 根 APB 信号打包成 `apb_if`，再用 `modport` 划清 Master / Slave / Monitor 谁读谁写，解决“连线繁琐 + 误驱动”。
2. **第 2 节（`clocking block`）—— 加上时序防冲突机制**：往**同一根 `apb_if` 里面**加入 `drv_cb` / `mon_cb`，规定采样（`#1step`）和驱动（`#2ns`）偏移，解决“时钟沿竞争冒险”。
3. **第 3 节（`virtual interface`）—— 打通硬件总线与软件类**：把上面已经装好 `drv_cb` 的实体 `u_apb_if` 传给软件类 `apb_driver` 里的 `virtual apb_if vif`，让 `class` 能通过 `vif.drv_cb` 直接驱动硬件引脚。
4. **第 4 节（SVA 断言）—— 装上自动巡检“协议警察”**：继续在 `apb_if` 中嵌入 `assert property`，边搬运信号边自动检查总线协议是否违例。
:::

---

## 1. 传统连接痛点与 Interface 的封装美学

### 1.1 为什么需要 `interface`？（用一根 Type-C 线代替散乱杜邦线）

在传统 Verilog 里，如果你要把一个 Master 模块和一个 Slave 模块用 APB 总线连起来，哪怕只有 8 根核心信号线，也必须重复做三遍体力活：
1. 在顶层模块声明 `paddr`、`psel`、`penable`、`pwrite`、`pwdata`、`prdata`、`pready`、`pslverr` 等 8 根 `wire`；
2. 在 Master 模块的端口列表里把这 8 个信号写一遍；
3. 在 Slave 模块的端口列表里再把这 8 个信号**反着方向**写一遍。

一旦后续协议演进需要增删哪怕 1 根控制线，顶层和所有相关子模块都得全量返工；而且信号名只要拼错一个字母，传统 Verilog 很容易默默当作隐式 1-bit `wire` 处理，埋下极其隐蔽的连线 Bug。

SystemVerilog 的 `interface` 就是把这组强相关的信号**打包捆成一束**（起名叫 `apb_if`），并把公共时钟 `pclk` 和复位 `prst_n` 引入接口端口。之后模块之间只需要传递这一整个 `apb_if`——就像**用一根 Type-C 线代替了一堆散乱的杜邦线**。

<div class="compare-grid">
  <div class="compare-col">
    <div class="compare-col-title">❌ 传统 Verilog 离散引脚连接</div>
    <ul>
      <li>成百上千根 <code>wire/reg</code> 逐一手动声明与连线，极易拼错漏接</li>
      <li>每增减一个控制信号，顶层例化与所有子模块端口全部返工</li>
      <li>无法在接口内部封装方向权限、时钟块与协议断言</li>
    </ul>
  </div>
  <div class="compare-col highlight">
    <div class="compare-col-title">✅ SystemVerilog Interface 接口封装</div>
    <ul>
      <li>将总线所有控制、地址、数据线打包为单一接口实例 (<code>apb_if</code>)</li>
      <li>增删信号只需改接口定义一处，顶层一行连线即可传递整束总线</li>
      <li>内置 <code>modport</code> 方向权限管理与 <code>clocking block</code> 消除竞争冒险</li>
    </ul>
  </div>
</div>

下面先看 `apb_if` 最基础的声明形式：

```system-verilog
interface apb_if(input logic pclk, input logic prst_n);
    // 注意：此处仅声明了信号线本身，尚未规定任何 input / output 方向
    logic [31:0] paddr;
    logic        psel;
    logic        penable;
    logic        pwrite;
    logic [31:0] pwdata;
    logic [31:0] prdata;
    logic        pready;
    logic        pslverr;
endinterface
```

---

### 1.2 为什么需要 `modport`？（按角色规定读写方向）

观察上面那段代码可以发现：**`interface` 内部只用 `logic` 声明了信号，没有任何 `input` 或 `output` 方向**。如果直接把这束“没有方向的线”同时插给 Master、Slave 和 Monitor，立刻会暴露两个问题：
- **容易误写导致多驱动冲突**：比如 Slave 或 Monitor 代码里手滑给 `paddr` 赋了值，运行时总线出现冲突（`X` 态）；
- **工具无法判断归属**：综合工具或仿真器不知道每根线到底应该由哪个角色驱动。

`modport` 的作用就是在同一束信号线上，**按角色切出不同的方向视角**：
- **`modport master`（主机视角）**：地址、片选、写控制、写数据为 `output`，从机返回的 `prdata`、`pready`、`pslverr` 为 `input`；
- **`modport slave`（从机视角）**：方向正好与 Master 相反，接收地址和控制信号，输出 `prdata`、`pready`、`pslverr`；
- **`modport monitor`（监听视角，用于验证平台）**：所有信号统统设为 `input`（**纯只读**），只要 Monitor 里手滑给总线赋了值，编译器会直接报错拦下来。

```system-verilog
interface apb_if(input logic pclk, input logic prst_n);
    logic [31:0] paddr;
    logic        psel;
    logic        penable;
    logic        pwrite;
    logic [31:0] pwdata;
    logic [31:0] prdata;
    logic        pready;
    logic        pslverr;

    // 1. Master 角色视角：发起控制与写数据，接收从机响应
    modport master (
        input  pready, prdata, pslverr, pclk, prst_n,
        output paddr, psel, penable, pwrite, pwdata
    );

    // 2. Slave 角色视角：与 Master 方向完全互补
    modport slave (
        input  paddr, psel, penable, pwrite, pwdata, pclk, prst_n,
        output pready, prdata, pslverr
    );

    // 3. Monitor 角色视角：全只读监听，防手滑误驱动
    modport monitor (
        input paddr, psel, penable, pwrite, pwdata, pready, prdata, pslverr, pclk, prst_n
    );
endinterface
```

---

### 1.3 补全画面：模块间实际怎么连线使用？

光看上面的声明容易悬在半空，把 Master、Slave 和顶层 `tb_top` 串起来，整幅画面瞬间就通了：

```system-verilog
// 1. Master 模块：端口直接声明使用 master 视角，内部用“点号”访问信号（类似 C 结构体）
module apb_master (apb_if.master bus);
    always_ff @(posedge bus.pclk or negedge bus.prst_n) begin
        if (!bus.prst_n) bus.psel  <= 1'b0;
        else             bus.paddr <= 32'h0000_0004; // 合法：paddr 是 master 的 output
        // bus.pready <= 1'b1;                       // ❌ 编译报错：pready 是 master 的 input
    end
endmodule

// 2. Slave 模块：端口直接声明使用 slave 视角
module apb_slave (apb_if.slave bus);
    always_ff @(posedge bus.pclk) begin
        if (bus.psel && bus.penable)
            bus.prdata <= 32'h1234_5678;             // 合法：prdata 是 slave 的 output
    end
endmodule

// 3. 顶层连接：像实例化 module 一样实例化 interface，再分别插到各个模块上
module tb_top;
    logic clk, rst_n;

    // 实例化一根 APB 总线
    apb_if u_apb_if (.pclk(clk), .prst_n(rst_n));

    // 直接把这根总线接给 Master 和 Slave，一行搞定 8 根线！
    apb_master u_master (.bus(u_apb_if.master));
    apb_slave  u_slave  (.bus(u_apb_if.slave));
endmodule
```

> **一句话小结**：`interface` 负责把一捆信号打包，省去海量重复连线；`modport` 负责在包内按角色划分 `input / output` 权限，防止接错线或多驱动。在模块内部，通过 `接口名.信号名` 的形式读写里面的信号。



---

## 2. 时钟块 (Clocking Block) 与消除竞争冒险

### 2.1 仿真器竞争冒险 (Race Condition) 的本质
在数字仿真中，所有事件都发生在离散的时间点（如 100ns）。当时钟沿跳变时，如果硬件 DUT 在 100ns 采样输入并改变输出，而测试平台也在 100ns 尝试改变输入信号，**两者的执行先后顺序在 Verilog 调度器中是不确定的**。这就可能导致：
- 测试平台的新数据提前漏进寄存器（Hold 假违例）；
- 或者测试平台采到了还未来得及更新的旧数据。

### 2.2 SystemVerilog 事件调度模型 (Stratified Event Queue)
为了解决这一时序歧义，IEEE 1800 定义了严格的分层事件队列：

<div class="flow-steps">
  <div class="flow-step-box">1. Preponed 区域<br><small style="color:var(--vp-c-text-2);">采样稳态前值 (#1step)</small></div>
  <span class="flow-arrow">➔</span>
  <div class="flow-step-box">2. Active / NBA 区域<br><small style="color:var(--vp-c-text-2);">硬件 DUT 寄存器 &lt;= 翻转</small></div>
  <span class="flow-arrow">➔</span>
  <div class="flow-step-box">3. Observed 区域<br><small style="color:var(--vp-c-text-2);">SVA 硬件属性断言执行</small></div>
  <span class="flow-arrow">➔</span>
  <div class="flow-step-box" style="border-color:var(--vp-c-brand-1);">4. Reactive 区域<br><small style="color:var(--vp-c-brand-1);">测试平台 Driver / Monitor 响应</small></div>
  <span class="flow-arrow">➔</span>
  <div class="flow-step-box">5. Postponed 区域<br><small style="color:var(--vp-c-text-2);">$strobe 记录稳态落盘</small></div>
</div>

### 2.3 Clocking Block 的精妙之处
通过在 `interface` 中声明 `clocking block`，可以明确定义驱动与采样的相位偏移量（Skew）：

```system-verilog
// 沿用第 1 节的 apb_if（此处省略前面已写过的 modport，重点展示新增的 clocking block）
interface apb_if(input logic pclk, input logic prst_n);
    logic [31:0] paddr;
    logic        psel;
    logic        penable;
    logic        pwrite;
    logic [31:0] pwdata;
    logic [31:0] prdata;
    logic        pready;

    // 声明驱动时钟块（站在 Driver / APB Master 视角）
    clocking drv_cb @(posedge pclk);
        // 输入信号默认在时钟沿前 #1step 处采样（无时序竞争稳定前值）
        default input #1step output #2ns;//input #1step（利用 1 区）：强制规定 drv_cb 和 mon_cb 读取信号时，一律去 第 1 区（Preponed） 拿数据。此时 100ns 的硬件翻转还没开始，保证采到的 100% 是上一周期稳定下来的真实值，绝不会采到毛刺或翻转一半的数据。   output #2ns（直接往后错开时间）：连 100ns 这个时刻都不凑热闹了，干脆把 Driver 的赋值推迟到 102ns 再放到引脚上。这样在 100ns 时，DUT 安安心心采完旧数据 A；过了 2ns 总线才变成新数据 B（正好模拟真实芯片里触发器的输出延时），彻底杜绝上面说的“Hold 假违例”。
        
        output paddr, psel, penable, pwrite, pwdata;
        input  pready, prdata;
    endclocking

    // 声明监听时钟块（站在 Monitor 视角：只读旁观，全部为 input）
    clocking mon_cb @(posedge pclk);
        default input #1step;
        input paddr, psel, penable, pwrite, pwdata, pready, prdata;
    endclocking
endinterface
```

- **`#1step` 采样**：指定在当前时钟上升沿之前的一个微小时间步采样，确保采样到的是**上一周期结束时稳定无毛刺的真实值**。
- **`#2ns` 驱动**：测试平台的数据将在时钟沿过后 2ns 输出到引脚上，完美模拟了现实中物理芯片的建立与传输延时，彻底杜绝了 Hold 违例。
- **语法提示**：驱动时钟块信号必须使用 `<=` 非阻塞赋值语法，如 `vif.drv_cb.paddr <= 32'h1000;`；且 `output` 信号只能写不能读，`input` 信号只能读不能写。

::: tip 怎么看 `drv_cb` 和 `mon_cb` 里的 `input / output`？
**核心口诀：谁用这个时钟块，就站在“谁”的视角看方向（不是站在 DUT 视角）。**
在芯片外设验证中，待测芯片（DUT）最常见的是挂载在 APB 总线上的 **APB Slave**（如 UART、SPI、寄存器模块），因此验证平台的 Driver 扮演对手方 **APB Master**：

| 信号组 | DUT（`apb_slave`）视角 | `drv_cb`（Driver / Master）视角 | `mon_cb`（Monitor）视角 |
| :--- | :--- | :--- | :--- |
| `paddr, psel, penable, pwrite, pwdata` | `input`（接收激励） | **`output`**（发激励） | **`input`**（采样） |
| `pready, prdata` | `output`（返回响应） | **`input`**（采响应 / 等握手） | **`input`**（采样） |

> 如果待测 DUT 本身是 APB Master（如 AXI-to-APB 桥），Driver 就会改演 APB Slave，此时 `drv_cb` 的 `input / output` 互换；但 **`mon_cb` 永远全为 `input`**（纯旁观、不驱动）。
:::

---

## 3. 虚接口 (Virtual Interface, vif)：动静世界的神奇桥梁

这是 SystemVerilog 验证体系中最关键的概念之一，也是面试常考考点：

<div class="arch-tree">
  <div class="arch-root">
    <div class="arch-badge">动静桥梁</div>
    <div class="arch-title">Virtual Interface 解决静态硬件与动态类的连接矛盾</div>
  </div>
  <div class="arch-branches">
    <div class="arch-card">
      <div class="arch-card-header">🏛️ 静态硬件世界 (Static World)</div>
      <div class="arch-card-body">
        <ul>
          <li><strong>DUT 硬件模块与物理 Interface</strong></li>
          <li>在编译阶段 (Elaboration) 静态分配硬件物理内存</li>
          <li>无法由动态类的 <code>new()</code> 直接声明引用</li>
        </ul>
      </div>
    </div>
    <div class="arch-card" style="border-color: var(--vp-c-brand-1);">
      <div class="arch-card-header">🌉 核心桥梁：Virtual Interface</div>
      <div class="arch-card-body">
        <ul>
          <li>本质是<strong>指向物理 Interface 实例的指针句柄</strong></li>
          <li>类只需持有 <code>virtual apb_if vif;</code> 句柄</li>
          <li>在顶层测试入口处动态传递物理接口实例绑定</li>
        </ul>
      </div>
    </div>
    <div class="arch-card">
      <div class="arch-card-header">⚡ 动态软件世界 (Dynamic OOP)</div>
      <div class="arch-card-body">
        <ul>
          <li><strong>Driver 与 Monitor 面向对象类</strong></li>
          <li>在运行期 (Run-time) 根据测试需要动态创建和销毁</li>
          <li>通过虚接口句柄无缝读写物理硬件总线</li>
        </ul>
      </div>
    </div>
  </div>
</div>

### 3.1 为什么必须用 Virtual Interface？
- **根本矛盾**：
  - `module` 和 `interface` 属于**静态硬件作用域**，在仿真编译时刻（Elaboration Phase）就已经分配固定物理内存；
  - 面向对象中的 `class` 属于**动态软件作用域**，是在仿真运行期（Run-time）通过 `new()` 动态创建和销毁的。
- **规则限制**：SystemVerilog 语法禁止在 `class` 内部直接例化一个物理的 `interface`。
- **破局方案**：`virtual interface` 本质上是一个**指向物理 interface 实例的指针句柄**。类内部只需定义一个虚接口变量，并在仿真开始时将顶层的物理接口句柄传递给它，类就能自由读写物理总线了！

### 3.2 工业级代码标准范式（串联第 1、2 节）

对比第 1 节的 `tb_top`，这里发生了一次**关键的角色切换**：
- 第 1 节是纯硬件互联：硬件 `apb_master` ↔ `u_apb_if` ↔ 硬件 `apb_slave`；
- 现在进入验证平台：把硬件 `apb_master` 拆掉，换成面向对象软件类 **`class apb_driver`**（通过第 2 节的 `drv_cb` 发起激励）；而被测芯片 DUT 就是第 1 节的 **`apb_slave`**（继续通过第 1 节的 `modport slave` 接入同一根 `u_apb_if`）。

```system-verilog
// 前提：apb_if 同时包含第 1 节的 modport slave 和第 2 节的 drv_cb / mon_cb

// 第一步：在软件 Driver 类中声明虚接口句柄（替代第 1 节的硬件 apb_master）
class apb_driver;
    virtual apb_if vif;      // 加上 virtual 关键字，预留指向物理总线的“指针插槽”

    // 通过构造函数接收外部传进来的实体接口
    function new(virtual apb_if vif);
        this.vif = vif;
    endfunction

    task drive_write(bit [31:0] addr, bit [31:0] data);
        @(vif.drv_cb);       // 通过虚接口 + 第 2 节的驱动时钟块安全驱动（时钟沿后 #2ns）
        vif.drv_cb.psel   <= 1'b1;
        vif.drv_cb.paddr  <= addr;
        vif.drv_cb.pwrite <= 1'b1;
        vif.drv_cb.pwdata <= data;
    endtask
endclass

// 第二步 & 第三步：在顶层 tb_top 中搭好硬件电路，并把实体总线绑给 Driver 里的 vif
module tb_top;
    logic pclk = 0, prst_n = 1;
    always #5 pclk = ~pclk;                         // 产生时钟，驱动 drv_cb 运转

    apb_if    u_apb_if(.pclk(pclk), .prst_n(prst_n)); // 例化真正的物理总线
    apb_slave u_dut(.bus(u_apb_if.slave));            // 第 1 节的 apb_slave 作为被测 DUT，用 modport slave 接入

    apb_driver drv;                                   // 声明软件 Driver 句柄

    initial begin
        drv = new(u_apb_if);                          // 关键一步：把物理总线赋给虚接口句柄，打通动静世界
        drv.drive_write(32'h0004, 32'h1234);          // 软件发激励 -> u_apb_if -> u_dut
    end
endmodule
```

> **三节合体的数据通路一览**：
> ```text
> [ 软件类 apb_driver ] ──(第 3 节: virtual apb_if vif)──▶ [ 物理总线 u_apb_if ] ──(第 1 节: modport slave)──▶ [ 硬件 u_dut (apb_slave) ]
>         │                                                        │
>         └────────────── 通过 (第 2 节: drv_cb) 防竞争驱动 ─────────┘
> ```

### 3.3 逐行拆解：看懂“软件图纸”与“硬件连线”的桥接

这段代码之所以一开始看着绕，是因为它把**软件思维（`class` 面向对象）**和**硬件思维（`module` 连线）**混在一起写了。把它拆成**上半段（画图纸）**和**下半段（搭电路并运行）**，按时间顺序逐行看就能彻底理顺：

#### 上半段：`class apb_driver`（画一张 Driver 的设计图纸）

这部分代码定义了一个叫 `apb_driver` 的类。注意：**写完这几行时，内存里还没有任何 Driver 存在，它只是一张图纸。**

```system-verilog
class apb_driver;
    virtual apb_if vif;   // 【第 1 句】
```
- **含义**：在 Driver 内部预留一个叫 `vif` 的“插槽”（指针），规定它以后只能用来插 `apb_if` 这种类型的接口。
- 此时 `vif` 是空的（`null`），还没连到任何真实的硬件电线上。

```system-verilog
    function new(virtual apb_if vif);   // 【第 2 句】
        this.vif = vif;
    endfunction
```
- **什么是 `new`？** 它是类的**构造函数（Constructor）**。以后外面每次创建这个 Driver 对象时，仿真器都会自动先执行一遍 `new()` 里的代码做初始化。
- **为什么括号里要写 `virtual apb_if vif`？** 这是要求外面在创建 Driver 时，**必须顺手传一个真实的接口进来**。
- **`this.vif = vif;` 是什么意思？** 因为类内部的变量叫 `vif`，函数括号里传进来的参数也叫 `vif`，重名了：
  - **`this.vif`**：指**类自己内部**的那个插槽（第 1 句声明的那个）；
  - **右边的 `vif`**：指刚刚从括号外面**传进来的**那个接口。
  - 合起来就是：“把外面传进来的真实接口，插到我自己内部的插槽里保存好。”（如果怕晕，把参数改名写成 `function new(virtual apb_if in_vif); vif = in_vif; endfunction`，效果完全一样。）

```system-verilog
    task drive_write(bit [31:0] addr, bit [31:0] data);   // 【第 3 句】
        @(vif.drv_cb);
        vif.drv_cb.psel   <= 1'b1;
        vif.drv_cb.paddr  <= addr;
        vif.drv_cb.pwrite <= 1'b1;
        vif.drv_cb.pwdata <= data;
    endtask
endclass
```
- **含义**：这是 Driver 的干活方法。只要前面 `new()` 把插槽插好了，这里操作第 2 节定义好的 `vif.drv_cb.psel`，就等于在 `pclk` 上升沿后 `#2ns` 安全拉高真实硬件上的 `psel` 信号。

#### 下半段：`module tb_top`（焊好硬件 + 启动软件）

这里回到熟悉的 Verilog 顶层测试平台（Testbench）世界：

```system-verilog
module tb_top;
    logic pclk = 0, prst_n = 1;
    always #5 pclk = ~pclk;

    apb_if    u_apb_if(.pclk(pclk), .prst_n(prst_n));  // 【第 4 句】
    apb_slave u_dut(.bus(u_apb_if.slave));             // 【第 5 句】
```
- **硬件连线（仿真开始前就焊死了）**：
  - 第 4 句：例化出一条**真实存在的** APB 接口总线 `u_apb_if`，把时钟和复位接进去；
  - 第 5 句：例化第 1 节写好的 `apb_slave` 作为被测芯片 `u_dut`，用第 1 节的 `modport slave` 把总线焊到 DUT 端口上。
  - 到这里，**只要谁能动 `u_apb_if` 里的信号，DUT 就能收到。**

```system-verilog
    apb_driver drv;                     // 【第 6 句】
```
- **声明一个遥控器（句柄）**：这行代码**并没有创建出 Driver**，只是声明了一个叫 `drv` 的变量准备存放 `apb_driver` 对象，此时 `drv` 也是空的（`null`）。

```system-verilog
    initial begin
        drv = new(u_apb_if);                  // 【第 7 句】
        drv.drive_write(32'h0004, 32'h1234);  // 【第 8 句】
    end
endmodule
```
- **第 7 句 `drv = new(u_apb_if);`（最核心的一步）**：仿真在 0 时刻跑到这一行，同时干了两件事：
  1. 按照 `apb_driver` 图纸，在内存里真正造出一个 Driver 对象，交给 `drv` 管着；
  2. 自动触发上面的 `function new(...)`，把真实硬件 `u_apb_if` 传进去，执行 `this.vif = u_apb_if;`。
  - **至此，软件里的 `drv.vif` 和硬件里的 `u_apb_if` 彻底打通。**
- **第 8 句 `drv.drive_write(32'h0004, 32'h1234);`**：命令 `drv` 执行写操作。Driver 内部执行 `vif.drv_cb.paddr <= 32'h0004`，信号顺着 `vif -> u_apb_if -> u_dut` 一路送进芯片。

::: tip 一句话串联整个数据流：装空调与配对遥控器
1. `apb_if u_apb_if` 和 `apb_slave u_dut` 是墙上装好的**空调和电线**；
2. `class apb_driver` 是**万能遥控器的设计图**，里面留了个红外发射头（`virtual apb_if vif`）；
3. `drv = new(u_apb_if)` 是**拿出一个真遥控器，并按配对键把它和墙上那台 `u_apb_if` 绑定**；
4. `drv.drive_write(...)` 就是**按下遥控器上的按钮**，墙上的空调（DUT）随之动作。
:::

### 3.4 完整可运行示例：第 1、2、3 节全栈合体

下面把前面三节拆开讲的 **Interface + `modport` + `drv_cb / mon_cb` + `virtual interface` + `apb_slave`（DUT）+ `apb_driver` + `apb_monitor` + `tb_top`** 拼成一份完整单文件代码（可直接放入 VCS / Questa / Xcelium / EDA Playground 运行）：

```system-verilog
`timescale 1ns/1ps

// =========================================================================
// 1. 总线接口（第 1 节 modport + 第 2 节 drv_cb / mon_cb 合体）
// =========================================================================
interface apb_if (input logic pclk, input logic prst_n);
    logic [31:0] paddr;
    logic        psel;
    logic        penable;
    logic        pwrite;
    logic [31:0] pwdata;
    logic [31:0] prdata;
    logic        pready;

    // 给硬件 DUT (APB Slave) 使用的方向视图
    modport slave (
        input  paddr, psel, penable, pwrite, pwdata, pclk, prst_n,
        output pready, prdata
    );

    // 给软件 Driver (扮演 APB Master) 使用的驱动时钟块
    clocking drv_cb @(posedge pclk);
        default input #1step output #2ns;
        output paddr, psel, penable, pwrite, pwdata;
        input  pready, prdata;
    endclocking

    // 给软件 Monitor (只读旁观) 使用的监听时钟块
    clocking mon_cb @(posedge pclk);
        default input #1step;
        input paddr, psel, penable, pwrite, pwdata, pready, prdata;
    endclocking
endinterface

// =========================================================================
// 2. 硬件 DUT：极简 APB Slave（内置 1 个 32-bit 寄存器，零等待响应）
// =========================================================================
module apb_slave (apb_if.slave bus);
    logic [31:0] reg_data;

    assign bus.pready = 1'b1; // 始终就绪

    always_ff @(posedge bus.pclk or negedge bus.prst_n) begin
        if (!bus.prst_n) begin
            reg_data   <= 32'h0;
            bus.prdata <= 32'h0;
        end else if (bus.psel && !bus.penable && !bus.pwrite) begin
            // Setup 拍预取读数据，确保下一拍 Access 采样时 prdata 已稳定
            bus.prdata <= reg_data;
        end else if (bus.psel && bus.penable && bus.pwrite) begin
            // Access 拍完成写操作
            reg_data   <= bus.pwdata;
        end
    end
endmodule

// =========================================================================
// 3. 软件 Driver：通过 virtual apb_if + drv_cb 按标准两拍 APB 时序发激励
// =========================================================================
class apb_driver;
    virtual apb_if vif;

    function new(virtual apb_if vif);
        this.vif = vif;
    endfunction

    // 总线回到空闲态
    task drive_idle();
        @(vif.drv_cb);
        vif.drv_cb.psel    <= 1'b0;
        vif.drv_cb.penable <= 1'b0;
        vif.drv_cb.pwrite  <= 1'b0;
        vif.drv_cb.paddr   <= 32'h0;
        vif.drv_cb.pwdata  <= 32'h0;
    endtask

    // 标准 APB 写事务：Setup 拍 -> Access 拍 -> 等 pready -> Idle
    task drive_write(bit [31:0] addr, bit [31:0] data);
        // 第 1 拍：Setup Phase
        @(vif.drv_cb);
        vif.drv_cb.psel    <= 1'b1;
        vif.drv_cb.penable <= 1'b0;
        vif.drv_cb.pwrite  <= 1'b1;
        vif.drv_cb.paddr   <= addr;
        vif.drv_cb.pwdata  <= data;

        // 第 2 拍：Access Phase
        @(vif.drv_cb);
        vif.drv_cb.penable <= 1'b1;

        // 等待从机握手 pready == 1（利用 drv_cb 的 #1step 采样）
        do @(vif.drv_cb); while (!vif.drv_cb.pready);

        // 结束本次传输，拉低选通
        vif.drv_cb.psel    <= 1'b0;
        vif.drv_cb.penable <= 1'b0;
    endtask

    // 标准 APB 读事务：通过 output 参数把读回的数据交给调用方
    task drive_read(bit [31:0] addr, output bit [31:0] data);
        // 第 1 拍：Setup Phase
        @(vif.drv_cb);
        vif.drv_cb.psel    <= 1'b1;
        vif.drv_cb.penable <= 1'b0;
        vif.drv_cb.pwrite  <= 1'b0;
        vif.drv_cb.paddr   <= addr;

        // 第 2 拍：Access Phase
        @(vif.drv_cb);
        vif.drv_cb.penable <= 1'b1;

        // 等待 pready == 1，并在该拍安全采样 prdata
        do @(vif.drv_cb); while (!vif.drv_cb.pready);
        data = vif.drv_cb.prdata;

        vif.drv_cb.psel    <= 1'b0;
        vif.drv_cb.penable <= 1'b0;
    endtask
endclass

// =========================================================================
// 4. 软件 Monitor：通过 virtual apb_if + mon_cb 在后台纯只读监听总线
// =========================================================================
class apb_monitor;
    virtual apb_if vif;

    function new(virtual apb_if vif);
        this.vif = vif;
    endfunction

    task run();
        wait (vif.prst_n === 1'b1);
        forever begin
            @(vif.mon_cb);
            if (vif.mon_cb.psel && vif.mon_cb.penable && vif.mon_cb.pready) begin
                if (vif.mon_cb.pwrite)
                    $display("[%0t ns] [MON] WRITE addr=0x%08h data=0x%08h",
                             $time, vif.mon_cb.paddr, vif.mon_cb.pwdata);
                else
                    $display("[%0t ns] [MON] READ  addr=0x%08h data=0x%08h",
                             $time, vif.mon_cb.paddr, vif.mon_cb.prdata);
            end
        end
    endtask
endclass

// =========================================================================
// 5. 顶层 tb_top：焊好静态硬件 + 创建动态软件对象 + 绑定 vif 并跑通读写闭环
// =========================================================================
module tb_top;
    logic pclk   = 1'b0;
    logic prst_n = 1'b0;
    always #5 pclk = ~pclk;                           // 100 MHz 时钟（周期 10ns）

    apb_if    u_apb_if (.pclk(pclk), .prst_n(prst_n)); // 物理总线实例
    apb_slave u_dut    (.bus(u_apb_if.slave));         // 硬件 DUT 通过 modport slave 接入

    apb_driver  drv;
    apb_monitor mon;
    bit [31:0]  rdata;

    initial begin
        // 1. 实例化软件对象，并把同一根物理总线 u_apb_if 绑给 Driver 和 Monitor
        drv = new(u_apb_if);
        mon = new(u_apb_if);

        // 2. 后台启动 Monitor（持续监听，不阻塞主流程）
        fork
            mon.run();
        join_none

        // 3. 初始化总线并释放复位
        drv.drive_idle();
        repeat (2) @(posedge pclk);
        prst_n = 1'b1;

        // 4. 先写后读，验证数据闭环
        drv.drive_write(32'h0000_0004, 32'h1234_5678);
        drv.drive_read (32'h0000_0004, rdata);
        $display("[%0t ns] [TB ] Read back = 0x%08h (expected 0x12345678)", $time, rdata);

        repeat (2) @(posedge pclk);
        $finish;
    end
endmodule
```

**预期仿真输出**：

```text
[55 ns] [MON] WRITE addr=0x00000004 data=0x12345678
[85 ns] [MON] READ  addr=0x00000004 data=0x12345678
[85 ns] [TB ] Read back = 0x12345678 (expected 0x12345678)
```

---

## 4. SystemVerilog 断言 (SVA)（绿皮书 4.8）

在接口中除了打包信号和封装时钟块，还可以直接嵌入 **SystemVerilog 断言（SVA, SystemVerilog Assertions）**。这样 `interface` 就不仅负责搬运信号，还能在整个仿真过程中充当**自动巡检的协议警察**——一旦总线时序违例立刻精准报错，同时仿真器还会自动统计哪些断言被激活，用于收集断言覆盖率。

SVA 分为两大类：**立即断言（Immediate Assertion）**和**并发断言（Concurrent Assertion）**。

<div class="compare-grid">
  <div class="compare-col">
    <div class="compare-col-title">⚡ 立即断言 (Immediate Assertion)</div>
    <ul>
      <li><strong>本质</strong>：写在 <code>initial / always / task / function</code> 等过程块里的非时序检查</li>
      <li><strong>执行时机</strong>：跟随代码执行流走到这一行时<strong>当场立刻求值</strong>（类似高级版 <code>if</code>）</li>
      <li><strong>典型场景</strong>：检查 <code>randomize()</code> 是否成功、检查某拍采样值是否符合预期</li>
    </ul>
  </div>
  <div class="compare-col highlight">
    <div class="compare-col-title">⏱️ 并发断言 (Concurrent Assertion)</div>
    <ul>
      <li><strong>本质</strong>：写在 <code>module / interface</code> 里的独立并行硬件检查块（<code>assert property</code>）</li>
      <li><strong>执行时机</strong>：绑定采样时钟，<strong>贯穿整个仿真全程</strong>，在 Preponed 采样、Observed 区域评估</li>
      <li><strong>典型场景</strong>：跨多个时钟周期的总线协议检查、握手时序约束、非复位期 X/Z 态监控</li>
    </ul>
  </div>
</div>

### 4.1 立即断言与定制行为（绿皮书 4.8.1 ~ 4.8.2）

假设测试平台发起总线请求 `request` 后，期望在 2 个时钟周期后收到应答 `grant == 2'b01`。对比传统 `if` 写法与立即断言：

```system-verilog
// 方式 1：传统 if 语句检查（绿皮书例 4.33）
bus.cb.request <= 1'b1;
repeat (2) @(bus.cb);
if (bus.cb.grant != 2'b01)
    $display("Error, grant != 1");

// 方式 2：立即断言（绿皮书例 4.34）—— 更紧凑，且报错自动附带精准上下文
bus.cb.request <= 1'b1;
repeat (2) @(bus.cb);
a1: assert (bus.cb.grant == 2'b01);
```

> **注意条件方向相反**：`if` 括号里写的是**“出错条件”**（`!=`），而 `assert` 括号里写的是**“期望成立的正确条件”**（`==`）——表达式为真时静默放行，为假（`0`、`X`、`Z`）时仿真器会自动打印类似下面的定位信息：
> ```text
> "test.sv", 7: top.t1.a1: started at 55ns failed at 55ns
> offending '(bus.cb.grant == 2'b01)'
> ```

立即断言支持可选的 **成功分支（then 子句）** 与 **失败分支（else 子句）**，用于统计命中次数或自定义告警等级（绿皮书例 4.36、4.38）：

```system-verilog
a1: assert (bus.cb.grant == 2'b01)
    grants_received++;                // 断言成功时执行（then 分句）
else
    $error("Grant not asserted");     // 断言失败时执行（else 分句）
```

SystemVerilog 内置了 4 个由轻到重的**严重级别消息函数**，常配合断言的 `else` 分句使用：

| 系统任务 | 严重级别 | 典型行为与用途 |
| :--- | :--- | :--- |
| **`$info`** | 提示信息 | 普通运行日志，不影响仿真通过状态 |
| **`$warning`** | 警告 | 运行期潜在风险提示，仿真继续执行 |
| **`$error`** | 错误（默认） | 标记本次仿真 Fail，但继续运行以暴露后续更多 Bug |
| **`$fatal`** | 致命错误 | 打印错误并**立即终止仿真**（如 `randomize()` 求解失败、关键配置非法） |

*(注：绿皮书初版基于早期标准提到这四个函数仅限断言内部使用；在现行 IEEE 1800-2012/2017 标准中，它们已在普通过程代码中全面放开使用。)*

---

### 4.2 并发断言：将协议检查直接封装进 `interface`（绿皮书 4.8.3 ~ 4.8.4）

立即断言只能在代码“刚好走到那一行”时查一次；而**并发断言**就像一个始终通电的硬件监视器，**只要时钟一跳就自动检查**，不需要在测试平台里到处插 `if` 语句。

下面看绿皮书例 4.39：在仲裁器接口 `arb_if` 中直接嵌入并发断言，检查**除了复位期间之外，任何时钟上升沿 `request` 信号都不能出现未知态 `X` 或高阻态 `Z`**：

```system-verilog
interface arb_if(input bit clk);
    logic [1:0] grant, request;
    logic       rst;

    // 1. 定义属性 (property)：描述“在什么时钟、什么条件下、什么规则必须成立”
    property request_2state;
        @(posedge clk) disable iff (rst)    // 时钟上升沿触发；复位期间 (rst==1) 屏蔽检查
        $isunknown(request) == 0;           // 确保 request 中不含 X 或 Z
    endproperty

    // 2. 实例化并发断言：全程自动运行
    assert_request_2state: assert property (request_2state);
endinterface
```

**关键语法逐行拆解**：
- **`@(posedge clk)`**：并发断言必须有采样时钟。它会在第 2.2 节提到的 **Preponed 区域**采样时钟沿前的稳态值，在 **Observed 区域**评估真假，天生免疫仿真竞争冒险。
- **`disable iff (rst)`**：异步复位屏蔽开关——芯片刚上电复位时寄存器还没初始化，信号出现 `X` 是正常的，用 `disable iff` 防止复位期间刷屏误报。
- **`$isunknown(sig)`**：内建系统函数，只要信号任意一位是 `X` 或 `Z` 就返回 `1`，全为二态 `0/1` 时返回 `0`。
- **`assert property (...)`**：把 `property` 实例化为一条全程生效的断言（前面的 `assert_request_2state:` 是断言标签名，方便在波形和日志中定位）。

---
