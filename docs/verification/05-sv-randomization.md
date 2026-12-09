# 05. 受约束的随机激励 (CRV) 实战与陷阱

在芯片验证中，仅仅产生无序的纯随机数是没有意义的，必须让随机激励在**符合协议物理规范（合法解）**的前提下，精准冲撞设计的**极端边界场景（Corner Cases）**。这就是受约束的随机激励技术（Constrained-Random Verification, CRV）。

---

## 1. 随机变量声明：`rand` vs `randc`

SystemVerilog 在类内提供两个随机修饰关键字：

```system-verilog
class BusTransaction;
    rand  bit [7:0] data; // 普通随机：每一次 randomize() 均独立均匀分布
    randc bit [2:0] ch_id;// 周期循环随机：解空间完全遍历一遍后才重新洗牌
endclass
```

| 关键字 | 物理机制 | 解空间耗尽行为 | 适用场景 |
| :--- | :--- | :--- | :--- |
| **`rand`** | 类似标准掷骰子，前后两次随机独立可能重复 | 始终从全解空间抽取 | 数据包负载数据、地址、延迟拍数 |
| **`randc`** | 类似从一副牌中摸牌，摸出一张弃一张 | 空间所有可能值完全出现一次后，重新打乱洗牌 | 少量有限状态枚举、无重复通道号选择 |

::: warning 性能注意
`randc` 在底层需要维护一个状态历史列表来跟踪哪些值已被选取，当变量位宽较大（如大于 16 位）时，会消耗大量内存导致求解器速度急剧变慢！因此 `randc` 仅适用于小位宽变量。
:::

---

## 2. 核心约束语法全解

### 2.1 范围约束与集合操作 (`inside`)
```system-verilog
class Packet;
    rand bit [31:0] addr;
    
    constraint c_addr_range {
        // 地址落在 [0x1000:0x2000] 闭区间，或者等于 0x5000，或落在 [0x8000:0x9000]
        addr inside { [32'h1000 : 32'h2000], 32'h5000, [32'h8000 : 32'h9000] };
        
        // 取反约束：addr 绝不能在 0x0 ~ 0xFF 之间
        !(addr inside { [32'h0 : 32'hFF] });
    }
endclass
```

### 2.2 权重分布约束 (`dist`)：`:=` vs `:/`（经典易考点）
在总线测试中，我们希望读操作占 $80\%$，写操作占 $20\%$，或者某些特定区间有更高的命中概率：

```system-verilog
class Command;
    rand bit [1:0] op;
    rand bit [7:0] len;

    constraint c_weight {
        // 1. 单值权重 :=
        op dist { 2'b00 := 80, 2'b01 := 20 }; // 00 出现概率 80/100，01 概率 20/100

        // 2. 区间权重 := vs :/
        // := 每个单独值的权重都是 40
        // len 在 [1:4] 内有 4 个数，每个数的权重都是 40，区间总权重 160
        len dist { 0 := 60, [1:4] := 40 };

        // :/ 区间内所有可能值平分权重
        // [1:4] 的总权重是 40，每个单独值的权重是 40 / 4 = 10
        // len dist { 0 := 60, [1:4] :/ 40 };
    }
endclass
```

### 2.3 条件约束：`->` (蕴含) 与 `if...else`
```system-verilog
class Frame;
    rand bit       is_broadcast;
    rand bit [7:0] dest_id;

    constraint c_broadcast {
        // 蕴含操作符：如果 is_broadcast 为 1，则 dest_id 强制为 8'hFF
        is_broadcast -> (dest_id == 8'hFF);
        
        // 等价的 if-else 风格
        if (!is_broadcast) {
            dest_id inside { [8'h01 : 8'hFE] };
        }
    }
endclass
```

---

## 3. 双向约束与 `solve...before` 概率引导

### 3.1 什么是双向约束 (Bidirectional Constraint)？
在 SystemVerilog 中，**所有约束是同时被联立求解的**，约束书写的先后顺序对结果没有任何影响。例如：

```system-verilog
rand bit       x;
rand bit [1:0] y;

constraint c_bidir {
    (x == 0) -> (y == 0);
}
```
此时求解器并不是“先算 x 再算 y”，而是从 `(x, y)` 构成的笛卡尔积所有合法组合集合中均匀选取：
- 当 $x=0$ 时，满足条件的 $y$ 只有 `0`，组合为 `(0, 0)`（1 种可能）；
- 当 $x=1$ 时，$y$ 可以为 `0, 1, 2, 3`，组合为 `(1, 0), (1, 1), (1, 2), (1, 3)`（4 种可能）；
- 合法总状态空间一共有 $1 + 4 = 5$ 种，因此 $x=0$ 被选中的概率只有 **$1/5 = 20\%$**！这可能违背了“$x$ 默认应各占 $50\%$”的初衷！

### 3.2 使用 `solve ... before ...` 引导概率分布
为了让 $x$ 保持 50/50 的均匀分布，可以显式引导求解器的选择优先级：

```system-verilog
constraint c_bidir_fixed {
    solve x before y; // 先决定 x 的值，再在确定的 x 下求解 y
    (x == 0) -> (y == 0);
}
```
- **核心澄清**：`solve x before y` **不改变任何解空间范围**（合法解依旧是那 5 种），**它只改变最终解在统计上的概率权重分布**！此时 $x=0$ 的选中概率被纠正为 $50\%$。

---

## 4. 动态内嵌约束与软约束 (`soft`)

### 4.1 内嵌约束 (`randomize() with`)
无需修改类定义，在调用 `randomize()` 的瞬时动态叠加临时约束：

```system-verilog
Packet pkt = new();

initial begin
    // 强制本次随机的 addr 为 0，且 data 必须在特定区间
    assert(pkt.randomize() with {
        addr == 32'h0000;
        data inside { [10 : 50] };
    });
end
```

### 4.2 软约束 (`soft`) 避免冲突报错
在类中定义的默认约束如果被外部 `with` 条件抵触，求解器会报 **Constraint Conflict（约束冲突）** 并返回 0。使用 `soft` 可以将约束设为默认预设值，允许外部轻易覆盖：

```system-verilog
class Config;
    rand bit [15:0] size;
    // 软约束：默认情况下 size < 1024，但允许外部任意覆盖而不报错
    constraint c_size_soft { soft size < 1024; }
endclass

initial begin
    Config cfg = new();
    // 外部需要大包测试，直接覆盖，不会报约束冲突！
    assert(cfg.randomize() with { size == 2048; });
end
```

---

## 5. 随机控制回调钩子与工程规范

### 5.1 `pre_randomize()` 与 `post_randomize()`
在调用 `randomize()` 的前后，仿真器会自动执行两个回调函数：

<div class="flow-steps">
  <div class="flow-step-box">1. 外部调用 <code>obj.randomize()</code></div>
  <span class="flow-arrow">➔</span>
  <div class="flow-step-box">2. 自动钩子 <code>pre_randomize()</code><br><small style="color:var(--vp-c-text-2);">动态开启/关闭约束或调整位宽</small></div>
  <span class="flow-arrow">➔</span>
  <div class="flow-step-box" style="border-color:var(--vp-c-brand-1);">3. 约束求解器联立方程求解<br><small style="color:var(--vp-c-brand-1);">计算符合范围与分布的合法解</small></div>
  <span class="flow-arrow">➔</span>
  <div class="flow-step-box">4. 自动钩子 <code>post_randomize()</code><br><small style="color:var(--vp-c-text-2);">根据解立即计算 CRC / 状态映射</small></div>
  <span class="flow-arrow">➔</span>
  <div class="flow-step-box">5. 返回状态 (1 成功 / 0 冲突失败)</div>
</div>

```system-verilog
class EthFrame;
    rand bit [47:0] src_mac;
    rand bit [47:0] dst_mac;
    rand bit [7:0]  payload[];
    bit [31:0]      fcs_crc; // 校验码

    // 在随机前可以根据外部模式开关打开或关闭部分约束
    function void pre_randomize();
        // 设置动态数组大小
        payload = new[64];
    endfunction

    // 在随机完成后立即计算校验和
    function void post_randomize();
        this.fcs_crc = calculate_crc(payload);
    endfunction
endclass
```

### 5.2 黄金工程纪律：永远使用 `assert(obj.randomize())`
在实际芯片工程中，**严禁裸写 `obj.randomize();`**！如果产生约束冲突，求解器将默默返回 `0` 并且保持对象原值不变，导致测试环境以为激励正常驱动，掩盖了严重的测试缺陷。

```system-verilog
// ❌ 危险写法：静默失败无法察觉
pkt.randomize();

//  标准工业级写法：失败立即阻断仿真并打印关键日志
if (!pkt.randomize()) begin
    $error("Fatal: Packet randomization failed at time %0t!", $time);
    $finish;
end

// 极简断言风格
assert(pkt.randomize()) else $fatal("Randomization failed!");
```

---

## 6. 动态控制约束与随机变量：`constraint_mode` / `rand_mode`（绿皮书 6.6 / 6.11）

在实际测试中，经常需要临时关闭某条约束、把某个随机变量“锁死”成固定常量，或者仅检查手动赋值后的对象是否合法：

```system-verilog
// 1. constraint_mode(0/1)：动态开关约束块（绿皮书例 6.28）
class Packet;
    rand bit [7:0] length, payload[];
    constraint c_short { length inside { [1:32] }; }
    constraint c_long  { length inside { [200:250] }; }
    constraint c_size  { payload.size() == length; }
endclass

initial begin
    Packet p = new();

    // 仅关闭 c_short，保留 c_long 和 c_size -> 产生长包
    p.c_short.constraint_mode(0);
    assert(p.randomize());

    // 先一键关闭对象的所有约束，再单独打开 c_short 与 c_size -> 产生短包
    p.constraint_mode(0);
    p.c_short.constraint_mode(1);
    p.c_size.constraint_mode(1);
    assert(p.randomize());

    // 2. rand_mode(0/1)：将随机变量转为非随机状态变量（绿皮书例 6.35）
    p.length.rand_mode(0); // 禁止 length 参与随机化
    p.length = 42;         // 固定包长为 42
    p.c_short.constraint_mode(0);
    assert(p.randomize()); // 仅随机化 payload，其长度自动满足 payload.size() == 42
end
```

- **两个实用补充技巧（6.11.3 / 6.11.4）**：
  - `p.randomize(null);`：把所有变量当作非随机状态变量，**不改任何值，仅检查当前值是否满足全部有效约束**；
  - `r.randomize(med);`：仅随机化参数列表里指定的个别变量（甚至允许临时传入未加 `rand` 修饰的普通变量，例 6.36）。

---

## 7. 迭代与数组约束：`size()` / `sum()` / `foreach`（绿皮书 6.13）

对动态数组和队列进行约束时，有三大核心写法和两个极易踩中的“溢出/性能”大坑：

```system-verilog
// 1. 约束动态数组大小（例 6.44）—— 务必设置上限，避免求解器生成海量元素拖垮仿真
class DynSize;
    rand logic [31:0] d[];
    constraint c_size { d.size() inside { [1:10] }; }
endclass

// 2. 约束数组元素之和与逐元素范围（例 6.45 / 例 6.55）
class GoodSum;
    rand int unsigned len[]; // ⚠️ 务必用无符号且足够宽的类型，避开 byte 负数或高位溢出截断
    constraint c_len {
        len.size() inside { [1:8] };
        foreach (len[i]) len[i] inside { [1:255] };
        len.sum() < 1024;
    }
endclass

// 3. 用 foreach 约束相邻元素递增（例 6.57）—— 注意边界 i > 0 防数组越界
class Ascend;
    rand int unsigned d[10];
    constraint c_ascend {
        foreach (d[i])
            if (i > 0) d[i] > d[i-1];
    }
endclass
```

::: warning 数组约束两大经典坑（绿皮书 6.13.3 / 6.13.5）
1. **`sum()` 位宽截断与有符号陷阱**：单 bit 数组 `bit strobe[10]` 直接求和默认只有 1-bit 精度，必须与足够位宽的常量比较（如 `strobe.sum() == 4'h4`，例 6.45）；若数组元素是 `byte`（有符号），`sum()` 可能凑出负数；若元素为 32 位且未限范围，两个大数相加会高位溢出变成小数！
2. **避免嵌套 `foreach` 造唯一数组**：用两层 `foreach (ua[i]) foreach (ua[j]) if (i != j) ua[i] != ua[j]` 约束 64 个元素会产生约 4000 条独立约束，拖慢求解器（例 6.58）。现代 IEEE 1800-2012 起推荐使用原生 **`unique { ua };`** 约束（或在早期工具中借助 `randc` 辅助类填充）。
:::

---

## 8. 系统随机函数与过程随机控制（绿皮书 6.10 / 6.14.2 / 6.15）

当只是在 `initial` 或 `task` 里偶尔需要几个随机数或按权重挑一条执行分支，不必大费周章定义一个类：

### 8.1 常用随机函数（6.10）
| 函数 | 返回类型与分布 | 说明与示例 |
| :--- | :--- | :--- |
| **`$random()`** | 32 位**有符号**均匀分布 | 旧 Verilog 遗留，全局共享单一 PRNG，**新代码不推荐** |
| **`$urandom()`** | 32 位**无符号**均匀分布 | SV 线程独立 PRNG，具备随机稳定性 |
| **`$urandom_range(max, min)`** | 指定闭区间无符号均匀分布 | 参数顺序可互换：`$urandom_range(3, 10)` 与 `(10, 3)` 均返回 `3~10`；单参数 `(5)` 默认返回 `0~5`（例 6.32） |
| **`std::randomize(x) with {...}`** | 作用域内带约束随机 | 无需建类，直接对普通局部变量施加复杂约束 |

### 8.2 `randcase` 与 `randsequence`（6.14.2 / 6.15）
- **`randcase`**：按左侧权重随机挑选一个分支执行，适合快速搭建多级随机决策树（例 6.65、6.67）：
  ```system-verilog
  int len;
  randcase
      1: len = $urandom_range(0, 2); // 10% 概率
      8: len = $urandom_range(3, 5); // 80% 概率
      1: len = $urandom_range(6, 7); // 10% 概率
  endcase
  ```
- **`randsequence`**：类似 BNF 巴科斯范式语法，按权重和递归规则生成随机任务调用序列（例 6.64）：
  ```system-verilog
  randsequence (stream)
      stream   : cfg_read := 1 | io_read := 2 | mem_read := 5;
      cfg_read : { cfg_read_task(); } | { cfg_read_task(); } cfg_read;
      io_read  : { io_read_task();  };
      mem_read : { mem_read_task(); };
  endsequence
  ```
- **局限提示**：`randcase` 和 `randsequence` 属于过程式代码，优点是方便单步调试，但缺点是**无法通过面向对象继承重载扩展**，且 `randcase` 不会自动留下状态变量给 Scoreboard 参考，因此大型平台的主干激励仍应优先使用类 + 约束。

---

## 9. 随机稳定性与层次化种子 (RNG)（绿皮书 6.16）

芯片验证既要求激励足够随机，又要求**“只要给同一个种子（Seed），发现的 Bug 就必须能 100% 复现”**——哪怕为了调试给别的模块加了一点代码。

- **旧 Verilog 的痛点（单 PRNG 共享）**：整个仿真只有 1 个全局伪随机数发生器（PRNG）。只要 `Gen1` 多取了一个随机数，`Gen2` 拿到的后续全部随机数都会整体错位，导致原有 Bug 无法复现！
- **SystemVerilog 的解法（独立 PRNG + 层次化种子）**：
  - SV 为**每一个对象和每一个线程分配独立的 PRNG 与种子**；
  - 创建新对象或派生新线程时，其子 PRNG 的初始种子由父 PRNG 派生，因此顶层只需传入一个仿真总 Seed，就能裂变出互不干扰的多条独立随机流。
- **调试复现的黄金习惯（例 6.69 / 6.70）**：
  - 在 `build()` 或 `fork` 中新增调试对象/新发生器线程时，**一定要追加在原有对象和线程之后创建**（不要插队到前面），这样原有对象的层次化种子顺序保持不变，原有 Bug 激励就能稳定复现。
