---
title: Non-Type Template Parameter
description: A template parameter that takes a value instead of a type.
language: cpp
difficulty: intermediate
tags: [template]
requires: [template]
example: |
  template <typename T, int N>
  struct FixedArray { T data[N]; };

  FixedArray<int, 3> arr;
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++98"}

A non-type template parameter takes a value instead of a type. The value must be known at compile time:
```cpp
template <typename T, int N>
class FixedArray {
public:
  int size() const { return N; }
private:
  T data[N];
};

const int length = 3;
FixedArray<int, length> arr;
arr.size();  // 3
```

The parameter's type can be an integral type, enum, pointer, or reference:
```cpp
enum Colour { Red, Green };

template <Colour C>
struct Paint {};

template <int* P>
struct Watch {};

int counter;

Paint<Red> p;
Watch<&counter> w;
```

:::
:::version{std="C++17"}

`auto` lets a non-type parameter take a value of any type. The type is deduced from the argument:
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

Floating-point values can be used too:
```cpp
template <double Scale>
double scale(double x) {
  return x * Scale;
}

scale<2.5>(4.0);  // 10.0
```

:::

## References

- [cppreference: template parameters](https://en.cppreference.com/cpp/language/template_parameters#Non-type_template_parameter)

## Related

- [template](/collection/template)
- [class template](/collection/class-template)
- [array](/collection/array)
