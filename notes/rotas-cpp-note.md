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

初始化列表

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

如果成员变量用 `mutable` 关键字修饰，那么在常成员函数中也能对其值进行修改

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

如果要实现自定义类型的输出，采用方法一必然不可取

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

[[/images/notes/rotas-cpp-note/菱形继承.svg]]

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
    // cout << d.A::x << endl; // Error: C 不直接继承自 A
    cout << d.B::x << endl;
    cout << d.C::x << endl;
    return 0;
}
```

除了指定变量作用域，还可以使用**虚继承**

```cpp
#include <iostream>
#include <cassert>
#include <vector>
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

