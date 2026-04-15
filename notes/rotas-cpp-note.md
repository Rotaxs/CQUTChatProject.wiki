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

