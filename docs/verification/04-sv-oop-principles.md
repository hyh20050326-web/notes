# 04. 面向对象编程 (OOP) 核心指南与 Blueprint 模式

面向对象编程（Object-Oriented Programming, OOP）是 SystemVerilog 与传统 Verilog 最根本的分水岭，也是构建现代大型 UVM 验证平台的理论基石。本章深入剖析**类与句柄本质、封装/继承/多态、虚方法分派机制、深浅拷贝底层原理**以及设计模式雏形 **Blueprint 蓝图模式**。

---

## 1. 概念澄清：类、对象与句柄 (Class, Object, Handle)

很多初学者容易混淆三者的物理概念：

```system-verilog
Packet pkt;          // 1. 声明句柄 (Handle)，初始值为 null，未占用对象内存
pkt = new();         // 2. 调用构造函数，在堆内存中实例化出真实的“对象 (Object)”
                     // 3. 将堆内存的首地址赋给句柄 pkt
```

<div class="compare-grid">
  <div class="compare-col">
    <div class="compare-col-title">📌 栈空间 (Stack / 作用域)</div>
    <p><strong>句柄 (Handle) <code>Packet pkt;</code></strong></p>
    <ul>
      <li>初始值为 <code>null</code>，本质是一个 32/64 位的内存地址指针</li>
      <li>在执行 <code>pkt = new()</code> 之前，并不占用实际对象字段的内存空间</li>
    </ul>
  </div>
  <div class="compare-col highlight">
    <div class="compare-col-title">📦 堆空间 (Heap Memory)</div>
    <p><strong>对象实例 (Object) <code>0x1000</code></strong></p>
    <ul>
      <li>通过 <code>new()</code> 动态开辟的物理内存实体</li>
      <li>包含 <code>addr</code>、<code>data</code>、<code>crc</code> 等所有成员变量的具体值</li>
      <li>当无任何句柄指向它时，由仿真引擎自动垃圾回收 (GC)</li>
    </ul>
  </div>
</div>

- **类 (Class)**：蓝图/模板代码，定义了数据字段与操作方法。
- **对象 (Object)**：运行期由仿真器在堆（Heap）内存中开辟的具体数据实体。
- **句柄 (Handle)**：用于索引并操作对象的指针变量。
- **垃圾回收 (Garbage Collection)**：当一个对象没有任何句柄指向它时，SystemVerilog 仿真引擎会自动将其占用的内存回收释放，无需像 C/C++ 手动 `free()`。

---

## 2. 访问控制与封装 (Encapsulation)

为了保障数据安全性，防止外部代码任意篡改内部关键状态，SV 提供了三种访问修饰符：

| 修饰符 | 本类内部访问 | 派生子类 (Subclass) 访问 | 外部类/外部代码访问 | 典型应用 |
| :--- | :---: | :---: | :---: | :--- |
| **`public` (默认)** | ✅ | ✅ | ✅ | 事务数据字段、公开驱动方法 |
| **`protected`** | ✅ | ✅ | ❌ | 内部统计计数器、需要子类继承扩展的配置项 |
| **`local`** | ✅ | ❌ | ❌ | 核心私有敏感变量、防外部越权调用的内部校验函数 |

```system-verilog
class Transaction;
    bit [31:0] addr;        // 默认 public，外部随意访问
    protected int id;       // protected，仅本类及子类可访问
    local bit [7:0] secret; // local，仅本类内部可访问
endclass
```

---

## 2.5 静态成员、类外方法与作用域规则（绿皮书 5.9 / 5.11 / 5.12 / 5.13.2）

### 1. 静态变量与静态方法 (`static`，绿皮书 5.9)
普通成员变量属于**每一个对象实例**，彼此独立；而用 `static` 声明的成员变量属于**整个类本身**，被该类的所有实例共享，且无需创建对象即可通过**类作用域操作符 `::`** 直接访问（绿皮书例 5.9–5.12）：

```system-verilog
class Transaction;
    static int count = 0;       // 静态变量：所有实例共享同一份内存，记录已创建对象总数
    int        id;              // 非静态变量：每个对象独有，用作唯一 ID

    function new();
        id = count++;           // 每 new 一个对象，分配唯一 id 并递增 count
    endfunction

    // 静态方法：甚至在尚未 new 任何对象前就能通过 Transaction::display_statics() 调用
    static function void display_statics();
        $display("Total Transaction created = %0d", count);
        // $display("id = %0d", id); // ❌ 编译报错！静态方法严禁读写非静态变量
    endfunction
endclass

initial begin
    Transaction t1, t2;
    Transaction::display_statics(); // 无需句柄，直接用 类名::方法 访问（输出 0）
    t1 = new();                     // t1.id = 0, count = 1
    t2 = new();                     // t2.id = 1, count = 2
    $display("t2.id=%0d, total=%0d", t2.id, Transaction::count);
end
```

- **初始化铁律**：静态变量应在**声明时初始化**（如 `static int count = 0;`），**绝不能简单放在 `new()` 构造函数里初始化**，否则每次 `new` 新对象都会把它清零！
- **静态方法限制**：静态方法内部**只能访问静态成员**，严禁读写非静态成员（例如 `id`），因为在通过 `类名::静态方法()` 调用时可能还没有任何对象实例存在。

### 2. 类外定义方法 (`extern`，绿皮书 5.11)
为了保持类定义简洁可读（绿皮书建议控制在一屏内），可以在类内部只写 `extern` 方法原型，把具体实现移到类外部并通过 `类名::方法名` 绑定（例 5.14）：

```system-verilog
class Transaction;
    bit [31:0] addr, crc, data[8];
    extern function void display(string prefix = ""); // 类内只保留原型（默认值写在这里）
endclass

// 类外实现：必须加上 Transaction:: 作用域前缀，且签名与原型严格一致
function void Transaction::display(string prefix = "");
    $display("@%0t: %sTransaction addr=%h, crc=%h", $time, prefix, addr, crc);
endfunction
```

- **两大易错点**：① 外部定义**绝不能漏写 `Transaction::`**，否则会变成全局函数，访问类成员 `addr` 时编译报错（例 5.15）；② 某些仿真器（如 VCS）禁止在外部实现重复指定与类内不同的参数默认值，默认值应以类内原型为准。

### 3. 作用域规则、`this`、`super` 与 `package`（绿皮书 5.12）
- **就近查找陷阱与 `package` 隔离**：SV 按“当前块 → 类 → 外层 `program/module` → 全局”逐级查找变量。如果把 `class` 直接写在 `program` 里，方法内忘声明循环变量 `i` 时，编译器不会报错，而是默默改写外层 `program` 里的同名 `i`（例 5.17）！**工程铁律：始终把 `class` 定义在独立的 `package` 中**（例 5.18），彻底隔离外部变量污染。
- **`this` 关键字（5.12.1）**：当构造函数或方法的形参与类成员变量同名时，用 `this.addr` 明确指向**当前对象的类成员变量**，消除歧义。
- **`super` 关键字**：在派生子类中显式访问被子类覆盖的父类成员或方法（如构造函数首行 `super.new(addr)`、重写方法中调用 `super.display(prefix)`）。

### 4. 解决类编译顺序问题 (`typedef class`，绿皮书 5.13.2)
当类 `Transaction` 内部需要声明另一个尚未定义到的类 `Statistics` 的句柄（或两个类互相引用）时，编译器从上往下扫描会报未定义错误。此时在文件顶部用 **`typedef class`** 做前向声明即可（例 5.22）：

```system-verilog
typedef class Statistics; // 前向声明：先告诉编译器 Statistics 是一个类名

class Transaction;
    Statistics stats;     // 合法：此时编译器已认识 Statistics
endclass

class Statistics;
    // 完整类定义
endclass
```

---

## 3. 继承与多态：虚方法 (Virtual Method) 的秘密

### 3.1 继承 (Inheritance)
子类通过 `extends` 关键字继承父类的属性和方法，子类的构造函数必须首先调用 `super.new()` 完成父类部分的初始化：

```system-verilog
class BasePacket;
    bit [31:0] addr;
    function new(bit [31:0] addr = 0);
        this.addr = addr;
    endfunction
    
    // 普通方法 (非虚方法)
    function void print_type();
        $display("I am BasePacket");
    endfunction
endclass

class BadPacket extends BasePacket;
    bit inject_crc_error;
    function new(bit [31:0] addr = 0, bit err = 1);
        super.new(addr); // 先初始化父类
        this.inject_crc_error = err;
    endfunction
    
    // 重写方法
    function void print_type();
        $display("I am BadPacket with CRC Error!");
    endfunction
endclass
```

### 3.2 为什么必须加 `virtual`？（面试必考）
思考以下代码的输出结果：

```system-verilog
BasePacket p_base;
BadPacket  p_bad;

initial begin
    p_bad  = new();
    p_base = p_bad; // 父类句柄指向子类对象 (向上类型转换)
    
    p_base.print_type(); // 输出什么？
end
```

- **没有加 `virtual`**：输出 `"I am BasePacket"`！  
  **机理**：编译器在编译阶段根据**句柄的静态类型（BasePacket）**绑定了父类的函数地址。
- **加了 `virtual` 关键字**：输出 `"I am BadPacket with CRC Error!"`！  
  **机理**：方法被加入虚函数表（vtable）。在运行时刻，仿真器根据**句柄当前实际指向的动态对象类型（BadPacket）**进行动态分派（Dynamic Dispatching）。
  
::: tip 黄金定律
在编写验证平台的类时，**除非有极其特殊的理由，否则所有 class 的任务（task）和函数（function）都必须声明为 `virtual`！** 否则将来基于该类扩展出的子类将无法实现行为多态覆盖。
:::

### 3.3 向下类型转换 (`$cast`，绿皮书 8.3.1)
把子类句柄赋给父类句柄（**向上转换**，`tr = bad;`）永远安全合法，因为子类一定包含父类的全部成员（例 8.12）。但反过来，把父类句柄直接赋给子类句柄（**向下转换**，`bad = tr;`）会被编译器**静态报错拦截**——因为父类对象里未必存在子类独有的成员（如 `bad_crc`，例 8.13）。

如果确定父类句柄 `tr` **在运行期实际指向的就是一个子类对象**，必须使用系统子程序 **`$cast(dest, src)`** 在运行期检查对象真实类型后再完成赋值（例 8.14）：

```system-verilog
Transaction tr;
BadTr       bad, bad2;

initial begin
    bad = new();
    tr  = bad;            // ✅ 向上转换：父类句柄实际指向 BadTr 对象
    // bad2 = tr;         // ❌ 编译直接报错！

    // 用法 1：作为 task 调用 —— 类型不兼容时仿真器直接报错
    $cast(bad2, tr);

    // 用法 2：作为 function 调用（推荐）—— 不兼容时静默返回 0，兼容返回 1
    if (!$cast(bad2, tr)) begin
        $fatal(1, "Cannot downcast tr to bad2!");
    end
    $display("bad_crc = %0b", bad2.bad_crc); // ✅ 合法访问子类扩展成员
end
```

---

## 4. 对象的深拷贝 (Deep Copy) vs 浅拷贝 (Shallow Copy)

对象的复制在产生事务激励时极其高频。理解浅拷贝与深拷贝的区别是避免严重踩坑的关键：

<div class="compare-grid">
  <div class="compare-col" style="border-color:#e11d48;">
    <div class="compare-col-title" style="color:#e11d48;">⚠️ 浅拷贝 (p2 = new p1;) 隐患</div>
    <ul>
      <li>基本整数类型被直接复制，<strong>但内部嵌套的对象句柄只复制指针地址</strong></li>
      <li><code>p1</code> 与 <code>p2</code> 共享同一个底层子对象</li>
      <li>一旦修改 <code>p2.sub_obj</code>，<code>p1</code> 内部的数据也会被意外篡改！</li>
    </ul>
  </div>
  <div class="compare-col highlight" style="border-color:#10b981;">
    <div class="compare-col-title" style="color:#10b981;">✅ 深拷贝 (自定义 copy) 彻底隔离</div>
    <ul>
      <li>递归调用嵌套子对象的 <code>copy()</code> 方法分配全新独立实例</li>
      <li><code>p1</code> 与 <code>p2</code> 及其子成员在堆内存中完全独立解耦</li>
      <li>后续对任意副本的随机化和属性修改绝不产生副作用</li>
    </ul>
  </div>
</div>

### 4.1 浅拷贝的局限性
使用 SV 原生语法 `p2 = new p1;`：
- 它会把 `p1` 内部的基本数据类型（`bit, int` 等）完整复制给 `p2`；
- 但是如果 `p1` 内部还包含另一个对象句柄（例如 `Header header_obj`），**浅拷贝仅复制句柄指针地址，导致 `p1` 和 `p2` 指向同一个底层子对象！**
- 一旦后续代码修改了 `p2.header_obj.length`，`p1` 里的数据也会被意外篡改！

### 4.2 工业级深拷贝的标准实现模版
为了实现真正彻底的克隆，标准做法是在类内部编写 `copy()` 方法递归深挖：

```system-verilog
class Header;
    bit [7:0] len;
    virtual function Header copy();
        copy = new();
        copy.len = this.len;
    endfunction
endclass

class Transaction;
    bit [31:0] data;
    Header     hdr; // 嵌套对象

    function new();
        hdr = new();
    endfunction

    // 标准深拷贝函数
    virtual function Transaction copy();
        copy = new();
        copy.data = this.data;
        // 关键点：递归调用子对象的 copy() 创建全新独立实例！
        copy.hdr  = this.hdr.copy(); 
    endfunction
endclass
```

---

## 5. Blueprint 蓝图模式：UVM Factory 的原型哲学

在大型验证平台中，Generator 负责产生大量数据包并发给 Driver。如果在 Generator 内部硬编码 `pkt = new();`，那么当我们需要测试注入坏包 `BadPacket` 时，就不得不进入 Generator 修改其内部源码。

**蓝图模式（Blueprint Pattern）通过“预留原型对象句柄”解决了这一解耦难题**：

```system-verilog
class Generator;
    // blueprint 句柄：作为制造新对象的模具原型
    Transaction blueprint;
    mailbox     gen2drv;

    function new(mailbox gen2drv);
        this.gen2drv = gen2drv;
        this.blueprint = new(); // 默认是正常基础包
    endfunction

    task run();
        Transaction tr;
        repeat (10) begin
            // 关键：不直接 new 具体类，而是通过蓝图的 copy 克隆！
            tr = blueprint.copy();
            assert(tr.randomize());
            gen2drv.put(tr);
        end
    endtask
endclass
```

### 测试层灵活替换蓝图
```system-verilog
initial begin
    Generator gen = new(mbx);
    BadPacket bad = new(); // 准备注入错误的派生类
    
    // 动态将生成器的原型替换为 BadPacket
    // 后续 Generator 就会源源不断克隆生成 BadPacket，完全无需修改 Generator 代码！
    gen.blueprint = bad;
    gen.run();
end
```

> **设计启示**：这种“不修改已编译代码、仅通过外部配置替换生产类型”的设计理念，正是后续 **UVM Factory 工厂重载机制 (`set_type_override`) 的前身与灵魂**！

---

## 6. 抽象类与纯虚方法（绿皮书 8.6）

为了在多个项目之间统一基础事务类的接口规范（强制所有子类都必须实现 `compare`、`copy`、`display` 等通用方法），SystemVerilog 提供了 **抽象类（`virtual class`）** 和 **纯虚方法（`pure virtual`）**：

- **抽象类 (`virtual class`)**：可以被子类 `extends` 扩展，也可以声明它的句柄用于多态引用，但**严禁直接调用 `new()` 实例化**；
- **纯虚方法 (`pure virtual`)**：只有方法原型、没有方法体的“强制合同”，**只能在抽象类中声明**；派生子类必须把所有纯虚方法全部实现后，才能被实例化（否则子类依然是抽象类）。

```system-verilog
// 1. 抽象基类 BaseTr（绿皮书例 8.26）
virtual class BaseTr;
    static int count = 0;
    int        id;

    function new();
        id = count++;
    endfunction

    // 纯虚方法：只定规范，强制每个具体子类必须实现
    pure virtual function bit    compare(input BaseTr to);
    pure virtual function BaseTr copy(input BaseTr to = null);
    pure virtual function void   display(input string prefix = "");
endclass

// 2. 具体派生类实现全部纯虚方法后即可实例化（绿皮书例 8.27 / 8.28）
class Transaction extends BaseTr;
    rand bit [31:0] src, dst, crc, data[8];

    virtual function bit compare(input BaseTr to);
        Transaction tr;
        assert($cast(tr, to)); // 配合 $cast 向下转换后逐字段比对
        return ((this.src == tr.src) && (this.dst == tr.dst) &&
                (this.crc == tr.crc) && (this.data == tr.data));
    endfunction

    virtual function BaseTr copy(input BaseTr to = null);
        Transaction cp;
        if (to == null) cp = new();
        else            assert($cast(cp, to));
        cp.src = src; cp.dst = dst; cp.crc = crc; cp.data = data;
        return cp;
    endfunction

    virtual function void display(input string prefix = "");
        $display("%sTransaction[%0d] src=%h, dst=%h, crc=%h", prefix, id, src, dst, crc);
    endfunction
endclass
```

---

## 7. 回调机制 (Callback)（绿皮书 8.7）

验证平台的核心追求是**“不改 Driver/Monitor 源码，就能应对各种新测试需求”**（如注入错误、随机丢包、插入延迟、将数据送往 Scoreboard 或收集覆盖率）。**回调（Callback）**的本质是在 Driver 内部预先埋好**空钩子（`pre_tx` / `post_tx`）**，测试层只需把自定义回调对象塞进 Driver 的回调队列即可动态插拔行为（绿皮书例 8.29–8.31）：

```system-verilog
// 1. 抽象回调基类（例 8.29）
virtual class Driver_cbs;
    // 注意：这里用普通 virtual（空实现）而非 pure virtual！
    // 原因：大多数测试只需重写其中一个钩子；若写成 pure virtual，每个子类都得被迫实现两个
    virtual task pre_tx(ref Transaction tr, ref bit drop);
    endtask

    virtual task post_tx(ref Transaction tr);
    endtask
endclass

// 2. 预埋钩子的 Driver（例 8.30）
class Driver;
    Driver_cbs cbs[$]; // 回调队列：支持挂接多个回调（用 push_back / push_front 控制执行顺序）
    mailbox #(Transaction) agt2drv;

    task run();
        bit         drop;
        Transaction tr;
        forever begin
            drop = 0;
            agt2drv.get(tr);
            foreach (cbs[i]) cbs[i].pre_tx(tr, drop); // 发送前钩子：可篡改/延迟/丢弃
            if (drop) continue;                       // 若回调置位 drop，则跳过本次发送
            transmit(tr);
            foreach (cbs[i]) cbs[i].post_tx(tr);      // 发送后钩子：可送入记分板或采覆盖率
        end
    endtask
endclass

// 3. 测试层动态注入“每 100 包随机丢弃 1 包”的干扰（例 8.31）
class Driver_cbs_drop extends Driver_cbs;
    virtual task pre_tx(ref Transaction tr, ref bit drop);
        drop = ($urandom_range(0, 99) == 0);
    endtask
endclass

initial begin
    Driver_cbs_drop dcd = new();
    env.drv.cbs.push_back(dcd); // 零改动 Driver 源码，即插即用！
    env.run();
end
```

---

## 8. 参数化类 (Parameterized Class)（绿皮书 8.8）

当数据结构（如堆栈 `Stack`）或验证组件（如 `Generator`）的逻辑完全相同、仅仅是处理的数据类型不同时，可以像 C++ 模板一样使用**参数化类**（`#(type T = 默认类型)`），彻底杜绝代码复制粘贴（绿皮书例 8.35–8.38）：

```system-verilog
// 1. 参数化堆栈类（例 8.35 / 8.36）
class Stack #(type T = int);
    local T   stack[100];
    local int top = 0;

    function void push(input T i);
        stack[top++] = i;
    endfunction

    function T pop();
        return stack[--top];
    endfunction
endclass

initial begin
    Stack #(real) rStack = new(); // 特化为 real 类型的堆栈
    for (int i = 0; i < 5; i++) rStack.push(i * 2.0);
    for (int i = 0; i < 5; i++) $display("%f", rStack.pop());
end

// 2. 与 Blueprint 结合的参数化通用发生器（例 8.37）
class Generator #(type T = BaseTr);
    mailbox #(T) gen2drv;
    T            blueprint;

    function new(input mailbox #(T) gen2drv);
        this.gen2drv = gen2drv;
        blueprint    = new();
    endfunction

    task run();
        T tr;
        forever begin
            assert(blueprint.randomize());
            assert($cast(tr, blueprint.copy()));
            gen2drv.put(tr);
        end
    endtask
endclass
// 实例化：Generator #(Transaction) gen = new(gen2drv);
```

> **绿皮书工程建议（8.8.2）**：编写参数化类时，应**先写一个普通非参数化类并彻底调通**，然后再把具体类型抽离成 `#(type T)` 参数——比一开始直接写模板或用宏替代更容易调试。
