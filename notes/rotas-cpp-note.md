# rotas 的 C++ 学习笔记

##  C++ 中的动态内存

用 `new` 关键字分配内存

```cpp
int *p = new int(10);
int *pa = new int[10];
```

## 模板/泛型

```cpp
// template <class T>
template <typename T>
void add(T a, T b)
{
    cout << a + b << endl;
}

int main()
{
    add(1, 2);
    add(1.1, 2.2);
    double a = 0.1, b = 0.2;
    add(a, b);
    return 0;
}
```

## 类与对象

### 构造函数和析构函数

构造函数在声明对象时会被自动调用

```cpp
#include "Clock.h"
#include <iostream>

Clock::Clock(int d, int h, int m)
{
    day = d;
    hour = h;
    minute = m;
}

int Clock::get_day() { return day; }

int main()
{
    Clock c1 = Clock(1, 2, 2); // 显式地使用构造函数
    Clock c2(1, 1, 1); // 隐式地使用构造函数
    Clock *pc = new Clock(2, 2, 2); // Clock 对象指针
    std::cout << c1.get_day() << std::endl;
    std::cout << c2.get_day() << std::endl;
    std::cout << (*pc).get_day() << std::endl;
    return 0;
}
```

#### 初始化列表

```cpp
class Clock 
{
    int day, hour, minute;
public:
    Clock();
    Clock(int d): day(d), hour(0), minute(0) {}
    Clock(int d, int h): day(d), hour(h), minute(0) {}
    Clock(int d, int h, int m): day(d), hour(h), minute(m) {}
    int get_day();
};
```

> [!note]
> 常成员变量只能且必须通过初始化列表初始化
> ```cpp
> class A
> {
> private:
>     const int m_x;
>     // int m_x;
> public:
>     // A(int x = 1) {}
>     A(int x = 1) : m_x(x) {}
> };
> ```

不写默认构造函数写新的会将默认构造覆盖，习惯性地将默认构造函数写上

**初始化列表中变量的初始化顺序取决于变量声明的顺序，而非初始化列表中写的变量的顺序**

如果不用初始化列表而直接在构造函数中定义变量，会浪费内存，如下

```cpp
#include <iostream>
using namespace std;

class B
{
public: 
    B() { cout << "B was called with " << endl; }
    B(int x) { cout << "B was called with " << x << "!" << endl; }
};

class A
{
public:
    B m_B; // 调用 B 的默认构造函数
    A(int x)
    {
        m_B = B(x); // 调用 B 的复制构造函数
    }
};

int main()
{
    A a(1);
    return 0;
}
```

#### 复制构造函数

用已有对象初始化新的对象

```cpp
class Clock 
{
private:
    int day, hour, minute;
public:
    Clock(int d, int h, int m): day(d), hour(h), minute(m) { }
    Clock(const Clock &c): day(c.day), hour(c.hour), minute(c.minute) { } // 复制 c 的值
};
```

几个触发复制构造的条件

- 使用现有对象初始化新对象
- 按值传递对象作为函数参数
- 按值返回对象

如果没有显式的定义拷贝构造函数，那么编译器会自动生成一个默认的复制构造函数，且这个构造函数会逐个拷贝所有非静态成员变量

> [!tip]
> 默认复制构造在处理指针变量时是浅拷贝，即值复制地址，而不是复制值，因此会存在多个对象指向同一块内存的情况，可能会导致**双重释放**

#### `explicit` 关键字

如果将构造函数用 `explicit` 修饰，这意味着这个类的对象只能被显式地构造，例如

```cpp
class A
{
public:
    int m_x;
    explicit A(int x) : m_x(x) {}
    A& operator=(const int &other) { m_x = other; }
};

int main()
{
    // A a = 1; // Error：不再被允许
    A a(1);
    return 0;
}
```

### 常成员变量

常成员变量无法被修改，但是可以在初始化列表中进行初始化

```cpp
class Test
{
public:
    const int a;
    Test() : a(1)
    {}
};

class Test
{
public:
    const int a;
    Test()
    {
        // a = 1; // Error
    }
};
```

> [!tip]
> 注意常量指针，下面的写法是正确的
>
> ```cpp
> class Test
> {
> public:
>     const int *a;
>     Test()
>     {
>         a = nullptr;
>     }
> };
> ```


### 常成员函数

常成员函数保证函数内部不会对成员变量进行修改，通常用于只读函数

```cpp
class Clock 
{
private:
    int hour, minute;
public:
    Clock(int hour, int minute)
    {
        this->hour = hour;
        this->minute = minute;
    }
    int get_hour() const
    {
        // hour = 1; // Error
        return hour;
    }
    int get_minute() const
    {
        return minute;
    }
};

```

> [!note]
> 如果成员变量用 `mutable` 关键字修饰，那么在常成员函数中也能对其值进行修改
> 此外，在 `lambda` 表达式中，如果按值捕获，也无法修改外部变量传进来的值，这个可以将函数声明为 `mutable`，如下
>
> ```cpp
> int main()
> {
>     int x = 1;
>     auto func = [=]() mutable
>     {
>         x++;
>         cout << x << endl;
>     };
>     func(); // 2
>     cout << x << endl; // 1
>     return 0;
> }
> ```

### this 指针

`this` 指针指向当前对象，可以用该指针访问当前对象的成员函数和成员变量

利用 `this` 指针可以解决变量名称冲突的问题，同时还可以通过下面的方法实现 `obj.func1().func2()` 的操作


```cpp
class Clock 
{
private:
    int hour, minute;
public:
    Clock(int hour, int minute)
    {
        this->hour = hour;
        this->minute = minute;
    }
    int get_hour() const
    {
        return hour;
    }
    int get_minute() const
    {
        return minute;
    }
    Clock& set_hour(int hour)
    {
        this->hour = hour;
        return *this;
    }
    Clock& set_minute(int minute)
    {
        this->minute = minute;
        return *this;
    }
};
```
### 枚举类

传统的两个枚举中有相同的变量会报错

```cpp
enum MyEnum1 {A, B, C};
enum MyEnum2 {B, C, A}; // Error
```

使用枚举类可以解决这一问题

```cpp
enum class MyEnum1 {A, B, C};
enum class MyEnum2 : char {B, C, A};
```

默认的枚举类都是 `int` 类型，可以通过指定其类型以适应特定场景

但是枚举类无法隐式的转换类型，比如

```cpp
// int a = MyEnum1::A; // Error
MyEnum1 a = MyEnum1::A;
```

如果要将枚举类中的对象当特定类型使用，需要进行显式的类型转换

```cpp
MyEnum1 a = MyEnum1::A;
MyEnum2 aa = MyEnum2::A;
cout << (int)a << endl;
cout << static_cast<int>(aa) << endl;
```

### 友元

通过友元可以使得非类成员函数/类访问类私有和受保护的成员

```cpp
#include <iostream>
using namespace std;

class Point
{
private:
    int _x, _y;
public:
    Point(int x, int y): _x(x), _y(y) {};
    friend void get_point(const Point &p);
    friend class Line;
};

class Line
{
public:
    void get_point(const Point &p)
    {
        // 可访问 p 中的私有成员变量
        cout << p._x << ' ' << p._y << endl;
    }
};

void get_point(const Point &p)
{
    cout << p._x << ' ' << p._y << endl;
}

int main()
{
    Point p(1, 2);
    Line l;
    l.get_point(p);
    get_point(p);
    
    return 0;
}
```

#### `<<` 和 `>>` 运算符重载

C++ 编译器在看到 `cout << (Object)a` 语句时，会依次寻找两个函数

1. `cout.operator<<(Type of a)`，其中 `cout` 是 `ostream` 类的一个预定义对象
2. `operator<<(ostream&, Type)`

如果要实现自定义类型的输出，采用方法一必然不可取（这要求我们修改 `ostream` 类）

如果采用方法二，那么考虑到输出的数据需要调用 `a` 对象的成员，因此必须将该函数定义为 `a` 的友元

同时，要想实现链式调用，我们可以返回 `ostream&` 对象

```cpp
#include <iostream>
using namespace std;

class Clock
{
private:
    int day, hour, minute;

public:
    Clock(int d, int h, int m) : day(d), hour(h), minute(m) {}
    friend ostream& operator<<(ostream &os, Clock &c);
};

ostream& operator<<(ostream &os, Clock &c)
{
    os << c.day << ' ' << c.hour << ' ' << c.minute;
    return os;
}

int main()
{
    Clock c(1, 1, 1);
    cout << c << endl;
    return 0;
}
```

> [!note]
> 习惯上，我们会写 `cout << object` 而不是 `object << cout`，因此一般将 `ostream&` 对象作为第一个参数

### 继承

#### 继承方式

一个类 `Derived` 继承自 `Base` 有三种方式

以下展示子类以三种方式继承基类后不同权限的成员在子类中的权限

| 基类中的成员权限 | 公有继承 | 保护继承 | 私有继承 |
|:---:|:---:|:---:|:---:|
| `public` | `public` | `protected` | `private` |
| `protected` | `protected` | `protected` | `private` |
| `private` | 不可访问 | 不可访问 | 不可访问 |



#### 虚基类

有时会出现菱形继承关系，如下所示

[[/images/notes/rotas-cpp-note/菱形继承.png]]


```cpp
#include <iostream>
using namespace std;

class A
{
public:
    int x = 10;
};

class B : public A
{};

class C : public A
{};

class D : public B, public C
{};

int main()
{
    D d;
    // cout << d.x << endl; // Error: x 不明确
    // cout << d.A::x << endl; // Error: D 不直接继承自 A
    cout << d.B::x << endl;
    cout << d.C::x << endl;
    return 0;
}
```

除了指定变量作用域，还可以使用**虚继承**

```cpp
#include <iostream>
using namespace std;

class A
{
public:
    int x = 10;
};

class B : virtual public A
{};

class C : virtual public A
{};

class D : public B, public C
{};

int main()
{
    D d;
    cout << d.x << endl;
    return 0;
}
```

由于 B 和 C 虚继承自 A，因此 D 在继承自 B、C 时只会复制一份 A 中变量的空间

如果要在 D 中实现构造函数，需要先实现 A 的初始化，再实现 B、C 的初始化，最后实现 D 的初始化

```cpp
class D : public B, public C
{
private:
    int val;
public:
    D(...) : A(...), B(...), C(...), val(...) {};
};
```

### 多态

#### 对象切片

前面我们知道，使用子类可以创建父类的对象，如下

```cpp
#include <iostream>
using namespace std;

class A
{
public:
    void display() const
    {
        cout << "A" << endl;
    }
};

class B : public A 
{
public:
    void display() const
    {
        cout << "B" << endl;
    }
};

int main()
{
    A a = B();
    a.display(); // 输出 A
    return 0;
}
```

显然，B 应该包含比 A 更多的信息，当将一个 B 类的对象赋值给 A 类的对象后，B 类对象中的信息无法全部传递给 A，因此，这里的 a 实际上获取到了 B 类的对象切片

> [!note]
> 一个 B 的对象中，其内存的前部分是父类 A 中成员变量的内存，后面才是 B 自身成员变量的内存。又普通成员函数调用是在编译期确定的，当编译器发现当前对象是父类 A 时，其调用的还是 A 的成员函数。因此在赋值时 B 比 A 多出来的部分全部被“切掉”了

#### 虚函数

既然直接赋值会在运行期发生对象切片，那么直接用指针是否可行？答案依然是否定的（无法直接触发多态）。

在编译期，编译器看到一个 `A*` 类型的指针访问普通成员函数 `display()` 时，采用的是静态绑定——它只看指针的声明类型，直接在编译期把 A::display() 的地址写死在调用处，而根本不会理会内存中是否完整保留了 B 的数据。

要想解决这个问题，需要使用关键字 `virtual`。

然而，由于指针已经被声明为 `A*` 类型，编译器在编译阶段根本无法预知运行期它到底指向 A 还是 B，因此无法直接写死正确的函数地址。

为了破局，C++ 引入了**虚表**（vtable）和**虚指针**（vptr）机制：

编译器发现类中有虚函数时，会在常量区为该类生成一张虚表，里面记录着该类所有虚函数的真实地址。

同时，在实例化对象时，会在对象内存的最前面强制塞入一个虚指针 `vptr`，指向对应的虚表。

如此一来，当指针访问虚函数时，编译器不再写死地址，而是生成一段动态指令。当程序在运行期执行到这里时，CPU 会顺着指针摸到对象的头部，通过 `vptr` 找到对应的虚表，从而精准捞出子类或父类函数的真实地址。

```cpp
#include <iostream>
using namespace std;

class A
{
public:
    virtual void display() const
    {
        cout << "A" << endl;
    }
};

class B : public A 
{
public:
    virtual void display() const override
    {
        cout << "B" << endl;
    }
};


int main()
{
    B b;
    A *ptr = &b;
    ptr->display();
    return 0;
}
```

在重写父类的虚函数时，有时会因为函数名错误或参数列表错误（甚至是常函数不匹配）导致虚函数重写失败，因此 C++ 引入 `override` 关键字，当函数不匹配时，C++ 编译器就会报错

#### 虚析构函数

同样的可以解释虚析构函数

```cpp
#include <iostream>
using namespace std;

class A
{
public:
    virtual ~A()
    {
        cout << "A deconstruct" << endl;
    }
};

class B : public A 
{
public:
    virtual ~B()
    {
        cout << "B deconstruct" << endl;
    }
};

int main()
{
    A *ptr = new B();
    delete ptr;
    return 0;
}

// output : 
// B deconstruct
// A deconstruct
```

> [!important]
> 需要说明的是，**析构函数一般都应该被声明为虚函数**



## 作用域和命名空间

### 静态变量

静态变量具有程序生命周期（**程序启动时就分配空间**），局部作用域

C 语言中的静态变量在编译期初始化，因此是个常量；但是 C++ 中可以用任意表达式进行初始化

```cpp
void test()
{
    static int a = 1;
    int b = 1;
    a++; b++;
    cout << "a = " << a << endl;
    cout << "b = " << b << endl;
}

int main()
{
    test(); // a = 2 b = 2
    test(); // a = 3 b = 2
    return 0;
}
```

全局变量也具有程序生命周期，但是可以通过 `extern` 在外部访问这个变量

#### 类的静态成员

类的静态成员变量不属于某个对象，而是属于这个类

同时，静态成员变量不会占用对象内存

```cpp
#include <iostream>
using namespace std;

class Point
{
private:
    static int cnt;
public:
    Point() { cnt++; }
    ~Point() { cnt--; }
    static int get_count()
    {
        // x = 100; // Error: 静态成员函数无 this 指针，只能访问静态成员
        return cnt;
    }
};

int Point::cnt = 0; // 类静态成员变量需要在全局初始化

int main()
{
    Point p1;
    // 可以通过对象访问公有静态成员函数
    cout << p1.get_count() << endl; // 1
    
    Point *p2 = new Point();
    // 通过类名访问静态成员函数
    cout << Point::get_count() << endl; // 2
    delete p2; // 析构
    // 通过对象指针访问静态成员函数
    cout << p2->get_count() << endl; // 1
    
    Point p3;
    cout << Point::get_count() << endl; // 2
    
    return 0;
}
```

> [!note]
> 与类相似，结构体中的静态成员也是所有对象公有的，因此不能像下面这样初始化
> 
> ```cpp
> struct Entity
> {
>     int a;
>     static int b;
> }
> int main()
> {
>     Entity e = {1, 2};
>     return 0;
> }
> ```
>
> 这是因为 $b$ 不是对象 $e$ 的成员
> 但是，像下面这样对静态变量赋值仍然是可以的
>
> ```cpp
> int Entity::b;
> int main()
> {
>     Entity e;
>     e.b = 1;
>     return 0;
> }
> ```

## 智能指针

智能指针可以避免手动管理内存，例如智能指针指向地空间在作用域结束后会被自动释放，而不用手动 `delete`

如下实现一个简单的智能指针

```cpp
template <typename T>
class ScopedPtr
{
private:
    T* m_ptr;
public:
    ScopedPtr(T* ptr) : m_ptr(ptr)
    {
        cout << "Created Scoped Ptr" << endl;
    }
    ~ScopedPtr()
    {
        cout << "Destroyed Scoped Ptr" << endl;
        delete m_ptr;
    }
};

int main()
{
    {
        // 隐式地调用构造函数
        ScopedPtr<int> ptr1 = new int(5); // 出作用域时被销毁
        int *ptr2 = new int(1); // 不会被自动销毁
    }
    return 0;
}
```

### unique_ptr

`unique_ptr` 实现了对独占式拥有概念的独占，这意味着在同一时刻，只能有一个 `unique_ptr` 指向某一块内存，因此其具有下面的性质

- 不能拷贝：不能把一个 `unique_ptr` 赋值给另一个
- 可以移动：只能只用 `std::move()` 转移所有权

```cpp
#include <iostream>
#include <memory>
using namespace std;

class Entity
{
public:
    Entity()
    {
        cout << "Create Entity" << endl;
    }
    ~Entity()
    {
        cout << "Destroy Entity" << endl;
    }

    void print() {}
};

int main()
{
    {
        // unique_ptr<Entity> ptr = new Entity(); // Error: 不支持隐式转换
        unique_ptr<Entity> ptr(new Entity());
        unique_ptr<Entity> ptr = make_unique<Entity>(); // 更加安全
        ptr->print();

        // unique_ptr<Entity> e = ptr // Error: unique_ptr 无法赋值
    }
    return 0;
}
```

这里推荐使用 `make_unique` 创建 `unique_ptr`，因为这样可以避免异常

### shared_ptr

与 `unique_ptr` 不同，`shared_ptr` 允许多个指针指向同一块内存，但是会有一个引用计数机制，`shared_ptr` 会用一块额外的空间存储指向这块内存的指针数量

如此，只有当计数器为 0 时，这块内存才会被释放，不会存在野指针的情况

同样的，也简易使用 `make_shared` 创建 `shared_ptr` 指针，因为这样可以避免多次复制内存

## 需要注意的一些规范

### 函数中不会修改的参数，使用 const 修饰的引用类型

使用引用显然能节约内存，而 `const` 不仅是防止函数内失误操作改变不可修改的值那么简单

```cpp
void print_test_1(const int &a) { cout << a << endl; }
void print_test_2(int &a) { cout << a << endl; }

int main()
{
    int a = 1;
    print_test_1(a + 1);
    // print_test_2(a + 1); // Error
    cout << a << endl;
    return 0;
}
```

输出如下

```bash
2
1
```

一般来说，如果函数参数是引用类型，那么传递的实参必须是左值，因此 `print_test_2` 中传递 `a + 1` 是不合法的

然而，如果用 `const` 修饰形参，当传入的实参与形参的类型不匹配时，就会创建一个类型为形参类型的临时变量，从而减少函数调用者的错误的影响

