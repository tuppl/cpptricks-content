---
title: Template
description: Write code once and let the compiler generate it for many types.
language: cpp
difficulty: intermediate
tags: [template]
example: |
  template <typename T>
  T larger(T a, T b) { return a > b ? a : b; }

  template <typename T>
  struct Box { T value; };
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++98"}

A template is a pattern for a function or class where some types or values are left as parameters. The compiler generates a separate function or class for each set of template arguments it is used with. There are two kinds:
- [Function templates](/collection/function-template) generate functions.
- [Class templates](/collection/class-template) generate classes.

The `template` line lists the template parameters and is written directly above the declaration:
```cpp
template <typename T>
T larger(T a, T b) {
  return a > b ? a : b;
}

template <typename T>
struct Box {
  T value;
};
```

Compilation will fail if the type doesn't support the operations used in the template:
```cpp
struct Point { int x; int y; };

larger(Point(), Point());  // ERROR, Point has no operator>.
```

`typename` and `class` mean the same thing in a template parameter list:
```cpp
template <class T>
T larger(T a, T b);
```

:::

### Type Parameters

:::version{std="C++98"}

A template can have several type parameters:
```cpp
template <typename K, typename V>
void print(const K& key, const V& value) {
  std::cout << key << ": " << value << "\n";
}

template <typename U, typename V>
struct Pair {
  U x;
  V y;
};

print("age", 30);
Pair<std::string, int> p = {"age", 30};
```

:::

### Non-Type Parameters

:::version{std="C++98"}

A template can also take a value as a parameter, which must be known at compile time:
```cpp
template <int N>
int multiply(int x) {
  return x * N;
}

template <typename T, int N>
class FixedArray {
public:
  int size() const { return N; }
private:
  T data[N];
};

multiply<3>(5);  // 15

FixedArray<int, 3> arr;
arr.size();  // 3
```

:::
:::version{std="C++17"}

`auto` lets a non-type parameter take a value of any type:
```cpp
template <auto N>
struct Constant {
  static constexpr auto value = N;
};

Constant<5>::value;    // int 5
Constant<'a'>::value;  // char 'a'
```

:::
:::version{std="C++20"}

A non-type parameter can be a class type, as long as it is a simple struct with public members:
```cpp
struct Size {
  int w;
  int h;
};

template <Size S>
struct Grid {
  static constexpr int cells = S.w * S.h;
};

Grid<Size{2, 3}>::cells;  // 6
```

:::

### Default Arguments

:::version{std="C++98"}

Class template parameters can have default arguments:
```cpp
template <typename T = int>
struct Box {
  T value;
};

Box<> a;        // Box<int>.
Box<double> b;  // Box<double>.
```

:::
:::version{std="C++11"}

Function template parameters can also have default arguments. A default is only used when the argument can't be deduced and isn't given explicitly:
```cpp
template <typename T = int>
T zero() {
  return T();
}

zero();          // T is int, returns 0.
zero<double>();  // T is double, returns 0.0.
```

:::

### Dependent Names

:::version{std="C++98"}

Inside a template, a name that depends on a template parameter is assumed to be a value. `typename` marks it as a type, and `template` marks it as a template:
```cpp
template <typename C>
typename C::value_type first(const C& c) {
  return *c.begin();
}

template <typename T>
int get_first(const T& t) {
  return t.template get<0>();
}
```

:::

### Template Template Parameters

:::version{std="C++98"}

A template parameter can itself be a template:
```cpp
template <typename T, template <typename, typename> class Container>
struct Stack {
  Container<T, std::allocator<T> > items;
};

Stack<int, std::vector> a;
Stack<int, std::list> b;
```

:::

### Explicit Instantiation

:::version{std="C++98"}

Explicit instantiation generates a template's code for given arguments in one source file. The definition can then live in that file instead of a header, as long as only those arguments are used:
```cpp
template struct Box<int>;
template int larger<int>(int, int);
```

> [!NOTE]
> Templates are usually defined entirely in header files. The compiler needs the full definition wherever the template is used, so it can generate the code for each type.

:::
:::version{std="C++11"}

`extern template` tells the compiler that an instantiation exists in another source file, so it isn't generated again in every file using it, reducing compilation time:
```cpp
extern template struct Box<int>;
```

:::

### Variable Templates

:::version{std="C++14"}

A variable template is a family of variables, one for each set of template arguments:
```cpp
template <typename T>
constexpr T pi = T(3.14159265358979);

pi<double>;  // 3.14159265358979
pi<int>;     // 3
```

:::

## References

- [cppreference: templates](https://en.cppreference.com/cpp/language/templates)
- [cppreference: template parameters](https://en.cppreference.com/cpp/language/template_parameters)

## Related

- [function template](/collection/function-template)
- [class template](/collection/class-template)
- [type alias](/collection/type-alias)
