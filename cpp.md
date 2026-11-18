# 4.C++



## 基础语法

### const

常量必须初始化，不能只声明。

```cpp
const int a;	// ❌
const int a = 10;	// ✅
```



**Q1：宏定义和const常量有什么区别？**

发生时机：宏定义在预处理时，const常量在编译时

类型检查：宏定义没有类型检查，只是做字符串替换，const有类型检查



**顶层const和底层const**

顶层 const：`const` 在 `*` 右边，指针本身是一个const，因此指针的指向不能改变，但是可以改变指针指向内存空间里的值

底层 const：`const` 在 `*` 左边，可以修改指针的指向，不能通过指针修改指针指向内存空间里的内容

```cpp
int a = 10;
const int *p1 = &a;		// pointer to const
int const *p2 = &a;		// pointer to const
int * const p3 = &a;	// const pointer
```



**当执行对象拷贝操作时，常量的顶层const不受什么影响，而底层const必须一致。**

```cpp
const int a = 10;
int b = a;

const int* const p = new int(100);
int *p1 = p; // ❌️报错，顶层底层const都没有
int *const p2 = p; // ❌️顶层const，缺少底层const，还是报错
const int *p3 = p; // ✅️有底层const，不报错
```



**非常量引用不可以接右值，但是常量引用可以接右值：**

```cpp
int &r1 = 10; // ❌️编译报错
const &r2 = 10;	// ✅️编译可以通过
```





### new/delete

```cpp
int *p = new int(1);
std::cout << "*p = " << *p << std::endl;
delete p;

int *arr = new int[10];
delete [] arr;
```





### 引用

**定义：**

引用就是给一个已经存在的变量起一个别名，不是新变量，它和原变量共用同一块内存。

```cpp
int a = 1, b = 2;
int &r = a;
r = b;   // ✔ 只是把 b 的值赋值给 a，不是让 r 变成 b 的别名
```

**引用必须在定义时初始化**，不能先声明再赋值

一旦绑定，就不能改绑到别的变量

**没有空引用**，不像指针可以存 `nullptr`

普通引用不能绑定临时值



**Q：引用和指针的区别是什么？**

- **指针**：是独立变量，存的是地址，可以为空、可以随时改指向，有自己内存
- **引用**：别名，本质编译器常底层用指针实现，但语法层面：不能为空、不可改指向





### 强制转换

#### `static_cast`

静态转换

**语义**：编译期完成的显式合理转换，是现代 C++ 中使用频率最高、最安全的转换方式。

**主要场景**：

- 具有隐式转换路径的相关类型转换（如 `double` 转 `int`）。
- 指针类型的隐式反向转换（如 `void*` 转 `T*`）。

```cpp
double d = 3.14;
int i = static_cast<int>(d);
```



#### `const_cast`

**语义**：增加或剥离对象的 `const` 或 `volatile` 限定符。

**主要场景**：对接不支持 `const` 参数的历史 C 语言 API。

**未定义行为警告（UB）**：如果原始对象本身声明为 `const`（可能存放在只读内存区），通过 `const_cast` 去去除 `const` 属性并修改其内容，会直接触发严重的未定义行为。

```cpp
void legacy_c_api(char* str);

const char* msg = "hello";
// 仅在确定 API 内部不会改变 str 的内存时使用
legacy_c_api(const_cast<char*>(msg));
```



#### `dynamic_cast`

**语义**：运行期的多态类型检查与转换。

**主要场景**：多态继承体系中，将基类指针或引用安全的下行转换（Downcasting）或交叉转换（Cross-casting）。**要求源类与目标类必须包含至少一个虚函数（具有 RTTI）**。



#### `reinterpret_cast`

重新解释转换。

**语义**：底层二进制比特位的无条件重解释（如指针与整数互转、不相关指针类型互转）。

**主要场景**：硬件驱动开发、网络协议解析、内存池底层地址计算。

**未定义行为警告（UB）**：直接通过 `reinterpret_cast` 进行类型转换（Type-Punning）几乎总是违反严格别名规则（Strict Aliasing Rule），导致编译器优化破坏代码逻辑。现代 C++ 推荐优先使用标准库工具代替。

```cpp
uintptr_t addr = reinterpret_cast<uintptr_t>(ptr); // 仅用于指针地址的数值运算
```



### extern

`extern` 是 C/C++ 中用于声明标识符具有外部链接性（External Linkage）的关键字。

它的核心作用是告知编译器：“该变量或函数的定义存在于当前翻译单元之外（如其他 `.cpp` 文件或 C 库中），请在链接阶段再去寻找它的具体实现”。



#### 1. 跨文件声明

在 C++ 中，为了遵循**单一定义规则（ODR, One Definition Rule）**，全局变量和全局函数通常需要将“声明”与“定义”分离。

**全局变量的共享**

- **定义**：分配内存空间，只能存在在一个 `.cpp` 文件中。
- **声明**：不分配内存，告知编译器该变量的存在，可以在多个头文件或 `.cpp` 中被 `extern` 声明。

```cpp
// global.cpp (定义并分配内存)
int g_shared_counter = 42; 

// main.cpp (显式声明，引入符号)
extern int g_shared_counter; // 声明，通知编译器在链接时寻找定义

int main() {
    g_shared_counter++; // 正常使用
}
```



#### 2.`extern "C"`

C++ 支持函数重载（Overloading），因此编译器在编译 C++ 代码时会对函数名进行**名字修饰（Name Mangling）**（如 `void foo(int)` 会被修饰为类似 `_Z3fooi` 的符号）。

而 C 语言不支持重载，编译器保持原始函数名（如 `_foo`）。

`extern "C"` 的作用是让 C++ 编译器按照 C 语言的命名与调用规范来处理指定的函数或变量。



**举例，假设有一组代码：**

```cpp
void func(int a);
void func(double a);
```

- **C++ 编译器编译后**（在符号表中）：
  - `func(int)` 会被改成类似 `_Z4funci` 这样的怪异符号。
  - `func(double)` 会被改成类似 `_Z4funcd` 这样的怪异符号。
- **C 语言编译器编译后**（C 不支持重载）：
  - `func` 编译后在符号表中就叫 `func`（或者 `_func`）。

这就产生了一个根本性的**跨语言/跨库调用难题**。

假设你在用 C++ 写一个视频播放器，需要调用底层用 C 语言写的库（比如 `FFmpeg` 或 `SQLite`）。

- **没有 `extern "C"` 时发生的问题**： 在 C++ 中写下 `sqlite3_open(...)` 时，C++ 编译器去链接器里寻找的符号是 `_Z12sqlite3_open...`（C++修饰过的名字）。但 `libsqlite3.so` 是用 C 编译出来的，里面的符号叫 `sqlite3_open`。
  - **结果**：链接失败，报 `Undefined reference to sqlite3_open` 错误！
- **加上 `extern "C"` 的作用**： 告诉 C++ 编译器：“这个函数来自 C 库，你**找符号时不要加 C++ 的修饰**，直接去目标文件里找 `sqlite3_open`！”



**关键误区澄清**

1. **`extern "C"` 并不影响函数体内部的 C++ 语法**： 在 `extern "C"` 包裹的函数内部，你依然可以写 `new`/`delete`、用 `std::string`、抛出异常或创建类。它**仅仅决定**了这个函数在“链接阶段”暴露出去的名字和参数传递规约（ABI）。
2. **`extern "C"` 包裹的函数不能再重载**： 因为 C 语言不支持重载，如果你写了两个同名的 `extern "C"` 函数，编译器在生成 C 符号时就会直接报重名冲突。



### C++字符串

#### C与C++风格字符串



**C风格字符串转换为C++风格字符串：**

```cpp
std::string s = "hello";
```

右边的 `"hello"` 在 C++ 标准中的官方名称是**字符串字面量（String Literal）**，它的底层类型是 **`const char[6]`**——本质上是一个**C 风格字符串**（而不是 C++ 的 `std::string` 对象），并且**它本身一定自带 `'\0'` 结束符**。



**将C++风格字符串再转换为C风格字符串：**

```cpp
std::string s = "hello";

const char *ptr = s.c_str();
printf("ptr = %s\n",ptr);

char buff[100] = {0};
strcpy(buff,s.c_str());
printf("buff = %s\n",buff);
```



### C++内存布局

![image-20261112020518479](./assets/image-20261112020518479.png)





## 面向对象



### 构造&析构函数

C++中，对象的创建会调用一个特殊的成员函数 - 构造函数。

构造函数是用来初始化数据成员的。

```c++
class Computer{
public:
    Computer(std::string brand, float price)
        : brand_(brand)
        , price_(price)
    {
        
    }
    
    ~Computer(){}

private:
    // 数据成员初始化的顺序是由下方声明的顺序决定的
    std::string brand_;
    float price_;
};
```

如果类中没有显式地声明一个构造函数，编译器会提供一个**默认的无参构造函数**。

只要你在类里手写了**任意一种**构造函数，编译器就不会再提供默认的无参构造函数了。很多新手容易忽略：**拷贝构造函数和移动构造函数也是构造函数**。

析构函数，默认情况下，系统也会提供一个。

当对象被销毁时，会**自动调用**析构函数。





### 拷贝构造&拷贝赋值

**拷贝构造**：**从无到有**，用一个已存在的对象，克隆出一个**全新的对象**（需要分配新内存并初始化）。

```c++
// 1. 拷贝构造函数：参数必须是 const 引用（否则值传递会无限递归调用拷贝构造）
Computer(const Computer& other)
	: brand_(other.brand_)
    , price_(other.price_) 
    {
		std::cout << "触发【拷贝构造】\n";
	}    
```



**拷贝赋值**：**喜新厌旧**，两个对象**都已经存在**，把右边对象的数据覆盖到左边对象里（左边对象必须先清理掉自己原有的旧资源，再接收新数据）。

```c++
// 2. 拷贝赋值运算符：重载 = 号，返回自身引用以支持 a = b = c 链式赋值
Computer& operator=(const Computer& other) {
	std::cout << "触发【拷贝赋值】\n";
	if (this != &other) { // 必须防自赋值！
		brand_ = other.brand_;
		price_ = other.price_;
	}
	return *this;
}
```

在 `main` 函数中调用时，有一个新手极易踩中的“等号陷阱”：

```c++
void inspect(Computer pc) {} // 按值传参

int main() {
    Computer c1("Apple", 12999.0f); // 调用普通构造函数

    Computer c2(c1);   // 触发【拷贝构造】：明确用 c1 初始化新对象 c2
    Computer c3 = c1;  // 触发【拷贝构造】！⚠️注意：虽然有 = 号，但 c3 是刚诞生的，本质是初始化！

    c2 = c1;           // 触发【拷贝赋值】：c2 早就存在了，现在用 c1 覆盖 c2

    inspect(c1);       // 触发【拷贝构造】：函数按值传参时，会在栈上克隆出形参 pc
}
```





### static

在 C++ 中，`static` 关键字的核心作用是**控制变量或函数的生命周期（延长至整个程序运行期）以及作用域/链接属性（限制在当前文件或绑定到整个类）**。

根据使用场景的不同，它可以分为面向过程（沿用自 C 语言）和面向对象（C++ 类机制）两大类，共五种具体用法。



#### **面向过程（全局与局部）**

**1.局部静态变量**

在函数内部定义的局部变量前加上 `static`，会改变它的存储位置和生命周期：

**生命周期**：存储在全局/静态存储区（而非栈区），在程序第一次执行到该声明处时初始化，直到整个程序结束才销毁。

**作用域**：依然局限于该函数内部，外部无法直接访问。

**特性**：仅初始化一次，后续调用会保留上一次修改后的值；若未显式初始化，系统默认将其清零。**C++11 起，编译器保证局部静态变量的初始化是线程安全的**（常用于实现简洁的线程安全单例模式）。

```cpp
#include <iostream>

void counter() {
    static int count = 0; // 只在第一次调用时初始化
    count++;
    std::cout << count << " ";
}

int main() {
    counter(); // 输出: 1
    counter(); // 输出: 2
    counter(); // 输出: 3
    return 0;
}
```



**2.全局静态变量**

在全局变量前加上 `static`，会改变它的**链接属性（Linkage）**：

- **作用**：将默认的外部链接（External Linkage）改为**内部链接（Internal Linkage）**。该变量仅在定义它的当前 `.cpp` 源文件中可见，其他文件即使使用 `extern` 声明也无法访问。
- **意义**：避免大型项目多文件编译时出现全局变量命名冲突（注：现代 C++ 更推荐使用匿名命名空间 `namespace { ... }` 来实现相同效果）。



**3.静态普通函数**

在非成员函数的返回类型前加上 `static`，同样是将其限制为**内部链接**：

**作用**：该函数只能在定义它的当前源文件内被调用，对其他源文件隐藏。

**意义**：在编写仅供当前文件内部使用的辅助函数时，可以防止与其他文件中的同名函数在链接阶段发生“重定义（multiple definition）”错误。



#### 面向对象（类成员）

**4.类的静态成员变量**

在类的成员变量前加上 `static`，该变量将脱离具体的对象实例：

- **归属**：属于整个类，所有该类的对象共享同一份内存空间，且不计入单个对象的 `sizeof` 大小中。
- **初始化规则**：传统的静态成员变量必须在**类外**进行定义和初始化（类内仅作声明，类外定义时不加 `static`）。**C++17 起引入了 `inline static`，允许直接在类内定义并初始化**。
- **访问方式**：推荐通过 `类名::变量名` 直接访问，也可以通过对象访问（受 `public`/`private` 访问控制符限制）。

```c++
class User {
public:
    static int total_users;           // 传统声明：需在类外初始化
    inline static int max_limit = 100; // C++17 起支持类内直接初始化

    User() { total_users++; }
};

int User::total_users = 0; // 类外定义与初始化

int main() {
    User u1, u2;
    std::cout << User::total_users; // 输出: 2
}
```



**5.类的静态成员函数**

在类的成员函数前加上 `static`，使其成为类级别的接口：

**无 `this` 指针**：静态成员函数不与任何具体对象绑定，因此**内部没有 `this` 指针**。

**访问限制**：由于没有 `this` 指针，它**只能访问类的静态成员变量和其他静态成员函数**，不能直接访问非静态成员（除非显式传入某个对象的指针或引用）。同时，它不能被声明为 `const` 或 `virtual`（虚函数）。

**调用方式**：无需创建对象即可通过 `类名::函数名()` 调用，常用于工厂方法、单例获取接口或操作静态成员。

```cpp
class MathTool {
private:
    static int call_count;
    int instance_val = 10;

public:
    static int add(int a, int b) {
        call_count++;        // 合法：访问静态成员
        // instance_val++;   // 编译错误：无法在静态函数中访问非静态成员
        return a + b;
    }
};
```



### const

在 C++ 中，`const` 关键字的核心作用是**建立编译期的“只读（Read-Only）”契约**。它不仅能防止数据被意外篡改、提升代码可读性，还能让编译器进行更激进的优化，也是实现常量正确性（Const-Correctness）的基石。



#### 1.`const` 成员函数

在类成员函数的参数列表后加上 `const`（如 `int getAge() const;`），承诺**该函数不会修改对象的任何非静态成员变量**。

- **底层原理**：普通成员函数隐含的 `this` 指针类型是 `ClassName* const`；加上 `const` 后，`this` 指针变成了 **`const ClassName\* const`**（既不能改指向，也不能改成员值）。
- **调用规则**：**`const` 对象（或 `const` 引用/指针）只能调用 `const` 成员函数**；非 `const` 对象两者都能调用。
- **支持重载**：同名成员函数可以同时存在 `const` 和非 `const` 两个版本（标准库中 `std::vector::operator[]` 就利用了这一特性，常用于实现读写分离）。

```cpp
class Buffer {
private:
    int data_ = 42;
    mutable int read_count_ = 0; // mutable 允许在 const 函数中被修改

public:
    // const 成员函数：保证只读
    int getData() const {
        // data_ = 100;   // 编译错误：不能在 const 成员函数中修改普通成员
        read_count_++;    // 合法：mutable 成员除外（常用于互斥锁 mutex 或统计缓存）
        return data_;
    }

    // 非 const 重载版本
    int& getData() { return data_; }
};

void inspect(const Buffer& buf) {
    buf.getData(); // 只能调用带 const 的版本；若 getData() 没加 const，此处直接编译报错
}
```



#### 2.`const` 成员变量

类中的 `const` 成员变量属于**单个对象实例**（每个对象的该常量值可以不同），因此不能在类声明中直接赋值（除非是 `static constexpr`），必须通过**构造函数的初始化列表**进行初始化：

```cpp
class Entity {
private:
    const int id_;
public:
    // 必须在初始化列表中初始化
    Entity(int id) : id_(id) {}
};
```



#### 3.`constexpr(C++11)`

C++11 引入了 `constexpr` 后，初学者常将两者混淆，二者的本质区别在于**求值时机**：

| **关键字**      | **核心语义**       | **初始化时机**                           | **典型应用场景**                                            |
| --------------- | ------------------ | ---------------------------------------- | ----------------------------------------------------------- |
| **`const`**     | **只读（不可变）** | 可在**运行期**初始化（如接收函数返回值） | 函数参数 `const T&`、只读成员函数、运行期确定后不再变的变量 |
| **`constexpr`** | **编译期常量**     | 必须在**编译期**就能计算出确定结果       | 数组长度、模板非类型参数、编译期数学计算、嵌入式查找表      |

```cpp
int getRuntimeValue() { return 10; }

const int a = getRuntimeValue();     // 合法：a 在运行期初始化，之后只读
// constexpr int b = getRuntimeValue(); // 编译错误：getRuntimeValue() 不是编译期常量
constexpr int c = 10 * 20;           // 合法：编译期直接算出 200
```

在日常工程中，遵循 **“能加 `const` 就加 `const`”** 的原则（例如局部变量若不需要修改直接写成 `const auto val = ...`），不仅能让编译器帮你拦截低级逻辑错误，还能让接口的读写意图一目了然；如果值在编译期就能确定，则优先升级为 `constexpr`。





### 继承

```cpp
class SensorBase {
public:
    SensorBase() = default;
    // 铁律：只要一个类设计用来被继承，析构函数必须加 virtual！
    virtual ~SensorBase() = default; 
};

class LidarSensor : public SensorBase {
private:
    int* buffer_ = new int[1024];
public:
    ~LidarSensor() override {
        delete[] buffer_; // 若基类析构没加 virtual，这行永远不会执行！
    }
};

// 触发多态销毁：
std::unique_ptr<SensorBase> sensor = std::make_unique<LidarSensor>();
// 离开作用域时，因为 ~SensorBase() 是虚函数，会先安全调用 ~LidarSensor()，再调用 ~SensorBase()
```

当实例化一个子类对象时，它内部其实完整包含了一个基类子对象（Base Subobject）。

**构造顺序（由内向外）**：先调用**基类构造函数** $\rightarrow$ 再按声明顺序初始化子类成员变量 $\rightarrow$ 最后执行**子类构造函数体**。如果基类没有默认无参构造函数，子类必须在**初始化列表**中显式调用基类构造函数。

**析构顺序（由外向内，严格相反）**：先执行**子类析构函数** $\rightarrow$ 销毁子类成员变量 $\rightarrow$ 最后调用**基类析构函数**。



**铁律：基类必须声明虚析构函数（`virtual ~Base()`）**

这是 C++ 继承中最经典、危害最大的坑：当你通过**基类指针**去释放一个**子类对象**时，如果基类的析构函数没有加 `virtual`，编译器只会执行基类的析构函数，**子类的析构函数完全不会被调用**，直接导致子类持有的内存、文件句柄或硬件端口泄漏。



### 虚函数

虚函数：允许子类重新定义基类中的函数，以实现多态。在运行时，根据对象的实际类型调用相应的函数版本。

```cpp
#include <iostream>
#include <memory>

class Sensor
{
public:
    virtual ~Sensor() = default;
    virtual void Start() = 0; 
};

class LidarSensor : public Sensor
{
public:
    void Start() override
    {
        std::cout << "Lidar Sensor Started" << std::endl;
    }
};

class CameraSensor : public Sensor
{
public:
    void Start() override
    {
        std::cout << "Camera Sensor Started" << std::endl;
    }
};

int main(){
    auto cam_sensor = std::make_unique<CameraSensor>();
    cam_sensor->Start();

    std::unique_ptr<Sensor> lidar_sensor = std::make_unique<LidarSensor>();
    lidar_sensor->Start();
}
```

注意：如果父类这里的`Start()`不加上`virtual`关键字，那么通过父类指针调用的就是父类自己的函数，就无法实现多态。

`virtual`关键字只在函数声明时使用。



### 纯虚函数&抽象类

在 C++ 中，通过在虚函数声明的末尾加上 `= 0` 来将其指定为纯虚函数。

只要一个类中包含**至少一个**纯虚函数，它就是抽象类。

抽象类不能被直接实例化，专门用来作为其他类的基类（接口规范）。

```cpp
// 抽象类：包含纯虚函数
class Shape {
public:
    // 纯虚函数：只定义接口，不提供实现
    virtual double area() const = 0;

    // 抽象类通常需要虚析构函数，防止内存泄漏
    virtual ~Shape() = default;
};
```



### 多态原理 - 虚函数表

C++的多态是如何实现的？为什么通过基类指针调用的是派生类的函数？

```cpp
#include <iostream>

class Base{
public:
    virtual void print() = 0;
};

class Derived : public Base{
public:
    virtual void print(){
        std::cout << "Derived says hi" << std::endl;
    }
};

int main(){
    Base *pbase = new Derived();
    pbase->print();
}
```

1. 当Base类声明了一个虚函数之后，会给这个类生成一张虚函数表，这张表记录了虚函数的地址。
2. 这个带有虚函数的类的对象中会存一个**虚表指针vfptr**，这个指针指向了对应类的虚函数表。
3. 这里派生类对象同理，派生类也会有虚表，配生类对象里也会存一个自己的虚表指针。
4. 由于pbase指针指向的是派生类的对象，那么当pbase调用print()的时候，找到的是派生类对象的虚表指针，它指向的是派生类的虚函数表，里面存的是派生类的虚函数地址。因此实现了多态。

![image-20261116072616276](./assets/image-20261116072616276.png)





## STL





## 现代C++



### 移动语义(C++11)

移动语义（Move Semantics）是现代 C++（自 C++11 引入）的核心特性，它允许将资源（如动态分配的堆内存、文件句柄、网络套接字等）的所有权从一个对象直接“转移”给另一个对象，从而避免昂贵的深拷贝（Deep Copy）操作。



**核心概念**

左值(lvalue)：有明确身份、可以取地址的持久对象（如具名变量 `a`）。

纯右值 (prvalue)：字面量、表达式临时结果，比如 `10`、`a+5`、`std::string("hi")`

将亡值 (xvalue)：快要死掉、可以被移动的对象（`std::move` 转出来的就是将亡值，也是右值）

右值引用（`&&`）：写作 `T&&`，专门用于绑定右值。编译器通过函数重载，让右值参数自动匹配接收 `T&&` 的移动版本，而左值匹配接收 `const T&` 的拷贝版本。

`std::move`：`std::move` 本身**不移动任何数据**，它在底层只是一个无条件的类型转换（等价于`static_cast<T&&>`）。它的作用是把一个左值显式转换为右值引用，向编译器声明：“这个对象我不再需要了，你可以把它的资源移走”。



**代码示例：拷贝 vs 移动**

```cpp
#include <iostream>
#include <utility>
#include <cstring>

class Buffer{
public:
    // 普通构造函数
    Buffer(size_t s)
        : size(s)
        , data(new int[s])
    {
        std::cout << "构造分配内存\n";
    }

    // 1. 拷贝构造函数（深拷贝：重新申请内存并复制数据）
    Buffer(const Buffer& other)
        : size(other.size)
        , data(new int[other.size])
    {
        std::memcpy(data, other.data, size * sizeof(int));
        std::cout << "执行深拷贝\n";
    }

    // 2. 移动构造函数（浅拷贝指针 + 置空源对象）
    Buffer(Buffer&& other) noexcept
        : size(other.size)
        , data(other.data)
    {
        other.data = nullptr;   // 关键：防止 other 析构时释放已转移的内存
        other.size = 0;
        std::cout << "执行移动构造\n";
    }

    // 析构函数
    ~Buffer() 
    {
        delete[] data; // 对 nullptr 执行 delete[] 是安全的
    }

private:
    int *data;
    size_t size;
};

int main()
{
    Buffer b1(100);               // 输出：构造分配内存
    Buffer b2 = b1;               // b1 是左值 -> 输出：执行深拷贝
    Buffer b3 = std::move(b1);    // 显式转为右值 -> 输出：执行移动构造
    return 0;
}
```

**右值引用的真正目的：移动语义（不是为了引用而引用）**

`T&&` 允许你写移动构造 / 移动赋值，把临时对象里堆上的内存、句柄直接接管过来，**不用深拷贝**。



### 自动类型推导(C++11)

自动类型推导体现在代码中就是`auto`关键字

```cpp
#include <iostream>

int main(){
    auto x = 1;
    auto y = 3.14;
    auto z = 'a';
    
    std::cout << x << std::endl;
    std::cout << y << std::endl;
    std::cout << z << std::endl;
}
```





### 智能指针(C++11)

#### `shared_ptr`(共享指针)

通过共享指针，如果我们在同一个程序中将某个资源使用智能指针进行管理，那么该数据无论在多少个函数内进行传递，都不会发生资源的复制，运行效率会大大提高。

当所有的程序使用完毕后，还会自动回收，不会造成内存泄漏。

```cpp
#include <iostream>
#include <memory>

int main(){
    auto p1 = std::make_shared<std::string>("this is a str.");
    std::cout << "p1's reference count = " << p1.use_count() << ", points to addr: " << p1.get() << std::endl;  // count = 1, addr = 0x60cb0eab42c0

    auto p2 = p1;
    std::cout << "p2's reference count = " << p2.use_count() << ", points to addr: " << p2.get() << std::endl;  // count = 2, addr = 0x60cb0eab42c0

    p1.reset();
    std::cout << "p1's reference count = " << p1.use_count() << ", points to addr: " << p1.get() << std::endl;  // count = 0, addr : 0
}
```



#### `unique_ptr`

**`std::unique_ptr`**（定义在 `<memory>` 头文件中）是 C++11 引入的智能指针，它基于 **RAII**（资源获取即初始化）机制实现了**独占所有权（Exclusive Ownership）**。

它的核心规则非常纯粹：**同一时刻，只能有一个 `unique_ptr` 拥有某个堆内存对象的控制权；当这个 `unique_ptr` 离开作用域被销毁时，它管理的对象会自动被 `delete`。**



**核心特性**

- **零额外开销（Zero Overhead）**：在默认删除器下，`std::unique_ptr` 的内存占用与原生裸指针完全相同（64 位系统下为 8 字节），解引用速度也与裸指针一致，没有任何运行时引用计数开销。
- **禁止拷贝，仅支持移动**：为了严格保证“独占”，它的拷贝构造函数和拷贝赋值运算符被显式删除（`= delete`）。如果需要交出所有权，必须配合移动语义使用 `std::move`。
- **异常安全**：无论函数正常结束，还是中途触发 `return` 或抛出异常，栈上的 `unique_ptr` 在销毁时都会自动释放堆内存，从根本上避免内存泄漏。



```cpp
std::unique_ptr<Task> p1 = std::make_unique<Task>(1);	// C++14 引入

// 转移所有权：不能直接赋值（p2 = p1 会编译报错），必须用 std::move
std::unique_ptr<Task> p2 = std::move(p1);

// 主动释放或替换资源：reset()
p2.reset(new Task(2)); // 销毁原有的 Task 1，转而接管新的 Task 2
p2.reset();            // 立即销毁 Task 2，并将 p2 置为 nullptr

// 放弃所有权（不销毁对象）：release()
auto p3 = std::make_unique<Task>(3);
Task* raw_ptr = p3.release(); // p3 交出裸指针并置空，不再负责释放内存
delete raw_ptr;               // 此时必须由调用者手动 delete
```

















### Lambda表达式(C++11)

**先回顾一下C语言中的函数指针和回调函数：**

**1.函数指针**

函数本身在内存里有一块入口地址。**函数指针就是用来存这个入口地址的指针**。

```cpp
// 普通函数
int add(int a, int b) {
    return a + b;
}
```

函数指针语法：

```cpp
// 声明：pf 是指针，指向 接收两个int、返回int 的函数
int (*pf)(int,int);
```

赋值，调用：

```cpp
int add(int a, int b) { return a+b; }

int main(){
    int(*pf)(int,int) = add; // 函数名天然退化为函数指针，等价于&add
    int res = pf(1,2);         // 调用，等价于 add(1,2)
}
```

typedef /using 简化（工程里必用）：

```cpp
// C语言风格typedef
typedef int (*OpFunc)(int, int);

// C++11 using（更推荐，可读性好）
using OpFunc = int (*)(int, int);

OpFunc pf = add;
```



**2.回调函数**

定义：**你把一个函数指针传给另一个函数，由这个函数在内部、在某个时机去调用你传进来的函数，这个被传进去的函数就叫回调函数。**

```cpp
// 底层定时器库（库代码，写完就不动了）
using TimerCallback = void (*)(void* ctx);
void set_timer(int ms, TimerCallback cb, void* ctx);

// ========= 用户代码（后面写、可以随便新增）========
void read_sensor_cb(void* ) { /* 读IMU */ }
void send_can_cb(void* )   { /* 发CAN报文 */ }

int main() {
    set_timer(10, read_sensor_cb, nullptr);
    set_timer(50, send_can_cb, nullptr);
}
```

注：很多时候回调**需要额外携带一些外部变量**。函数指针本身只有入口地址，**默认不能捕获外部变量**！

传统 C 里怎么解决？**增加一个 void\* 万能上下文参数**，这就是 C 标准库、pthread、很多驱动回调的经典写法。



上述的回调函数，貌似可以实现功能，那么为什么还需要lambda表达式呢？

缺点很明显：

1. 强制强转 `void*`，类型不安全，很容易崩；
2. 写起来啰嗦，每次回调都要包装、解包；
3. 不能方便捕获多个不同类型变量。



**3.Lambda表达式**

Lambda 表达式的本质是**编译器自动生成的一个重载了 `operator()` 的匿名类（仿函数）**。每个 Lambda 表达式都有自己独一无二的匿名类型。



**基本语法**

```cpp
[捕获列表](参数列表) mutable noexcept -> 返回值类型 {
    函数体
}
```

**捕获列表 `[]`**：决定 Lambda 可以访问外部作用域中的哪些变量以及访问方式（这是普通函数不具备的核心能力）。

- `[]`：不捕获任何外部变量。
- `[=]`：以**值拷贝**方式捕获所有外部变量（默认只读，需加 `mutable` 关键字才能在内部修改拷贝的值）。
- `[&]`：以**引用**方式捕获所有外部变量（可直接修改外部变量，但需注意悬空引用风险）。
- `[x, &y]`：值捕获 `x`，引用捕获 `y`。
- `[this]`：捕获当前类的 `this` 指针，从而访问成员变量和函数。

**参数列表 `()`**：与普通函数一致。C++14 起支持使用 `auto` 实现泛型 Lambda（如 `[](auto a, auto b) { return a + b; }`）。

**返回值类型 `-> type`**：通常可省略，由编译器自动推导。

```cpp
// 示例

int factor = 10;
// 编译器会生成一个包含 int factor 成员的匿名类实例
auto multiply = [factor](int x) -> int {
    return x * factor;
};
int res = multiply(5); // res = 50
```





### `std::function`

函数包装器是C++11引入的一种通用函数包装器。

在 C++ 中，普通函数指针、仿函数、成员函数指针以及不同的 Lambda 表达式，即使参数和返回值完全一致，它们的**类型也各不相同**。

`std::function` 通过类型擦除（Type Erasure）技术，将所有签名相同的可调用对象统一封装成同一种类型。



**基本语法与支持的对象**

```cpp
#include <functional>
#include <iostream>

int add(int a, int b) { return a + b; }

struct Sub {
    int operator()(int a, int b) const { return a - b; }
};

int main(){
    // 统一声明为接收两个 int 返回 int 的可调用对象类型
    std::function<int(int, int)> op;
    op = add;								// 1. 包装普通函数
    op = Sub{};								// 2. 包装仿函数对象
    op = [](int a, int b){ return a + b; };	// 3. 包装 Lambda 表达式
    
    if (op) { // 支持判空，若未绑定任何对象直接调用会抛出 std::bad_function_call
        std::cout << op(3, 4) << '\n'; // 输出 12
    }

}
```





### 多线程与回调函数



```cpp
#include <iostream>
#include <thread>
#include <chrono>
#include <functional>
#include <cpp-httplib/httplib.h>

class Download{
public:
    void download(const std::string &host, 
                  const std::string &path,
                  const std::function<void(const std::string &, const std::string &)> &callback
                 )
    {
        std::cout << "线程ID: " << std::this_thread::get_id() << std::endl;
        httplib::Client client(host);
        auto response = client.Get(path);
        if(response && response->status == 200)
        	callback(path, response->body);
    }
    
    void start_download(const std::string &host, 
                        const std::string &path,
                       	const std::function<void(const std::string &, const std::string &)> &callback)
    {
        auto download_fun = std::bind(&Download::download,
                                      this,
                                      std::placeholders::_1,
                                      std::placeholders::_2,
                                      std::placeholders::_3);
        std::thread download_thread(download_fun, host, path, callback);
        download_thread.detach();	// 将线程与当前进程分离，使得线程可以在后台运行
    }
};

int main()
{
	Download download;
    auto download_finish_callback = [](const std::string &path, const std::string &result) -> void
    {
        std::cout << "下载完成:" << path << " 共: " << result.length() << "字， 内容为:" << result.substr(0,16) << std::endl;
    };
    
    download.start_download("http://localhost:8000", "/novel1.txt", download_finish_callback)
    download.start_download("http://localhost:8000", "/novel2.txt", download_finish_callback)
    download.start_download("http://localhost:8000", "/novel3.txt", download_finish_callback)
    
    std::this_thread::sleep_for(std::chrono::miliseconds(1000 * 10));
}
```





## 设计模式



### 单例模式

```cpp
#include <iostream>
#include <string>

class Logger {
public:
    // 1. 获取唯一实例：返回引用而非指针，避免外部误 delete 或判空
    static Logger& getInstance() {
        // C++11 起，编译器保证局部静态变量的初始化是线程安全的（Magic Statics）
        // 且仅在第一次调用 getInstance() 时构造（懒汉式加载）
        static Logger instance;
        return instance;
    }

    // 2. 禁用拷贝和移动操作，彻底杜绝产生第二个实例的可能
    Logger(const Logger&) = delete;
    Logger& operator=(const Logger&) = delete;
    Logger(Logger&&) = delete;
    Logger& operator=(Logger&&) = delete;

    // 业务接口
    void log(const std::string& msg) {
        std::cout << "[LOG]: " << msg << '\n';
    }

private:
    // 3. 构造与析构函数私有化，防止外部直接创建或销毁对象
    Logger() { std::cout << "Logger 初始化\n"; }
    ~Logger() { std::cout << "Logger 销毁\n"; }
};

int main() {
    // 正确用法
    Logger::getInstance().log("系统启动");
    
    // 用引用接收
    auto& logger = Logger::getInstance();
    logger.log("执行任务");

    // 以下写法均会在编译期直接报错：
    // Logger l1;                       // 错误：构造函数是私有的
    // Logger l2 = Logger::getInstance(); // 错误：拷贝构造函数已删除
    // Logger l3 = std::move(logger);   // 错误：移动构造函数已删除

    return 0;
}
```



























































































































































































































