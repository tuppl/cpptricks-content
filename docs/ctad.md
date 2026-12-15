---
title: Class Template Argument Deduction
description: Compiler deduces class template arguments from the constructor.
language: cpp
difficulty: intermediate
tags: [template]
requires: [class-template]
example: |
  std::pair p(1, 2.5);        // std::pair<int, double>
  std::vector v = {1, 2, 3};  // std::vector<int>
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++17"}

Class template argument deduction (CTAD) lets the compiler deduce a class template's arguments from the constructor arguments:
```cpp
std::pair p(1, 2.5);        // std::pair<int, double>
std::tuple t(1, 'a', 2.5);  // std::tuple<int, char, double>
std::vector v = {1, 2, 3};  // std::vector<int>
std::array a = {1, 2, 3};   // std::array<int, 3>
```

CTAD doesn't work when only some of the template arguments are given:
```cpp
std::pair<int> p(1, 2.5);  // ERROR.
```

CTAD works with constructors of user-defined class templates:
```cpp
template <typename T>
struct Box {
  Box(T v) : value(v) {}
  T value;
};

Box b(5);  // Box<int>
```

A deduction guide tells the compiler which type to deduce for given constructor arguments:
```cpp
Box(const char*) -> Box<std::string>;

Box s("hello");  // Box<std::string> instead of Box<const char*>.
```

:::
:::version{std="C++20"}

CTAD also works for [aggregates](/collection/aggregate-class):
```cpp
template <typename T>
struct Point {
  T x;
  T y;
};

Point p{1, 2};  // Point<int>
```

:::

## References

- [cppreference: class template argument deduction](https://en.cppreference.com/cpp/language/class_template_argument_deduction)

## Related

- [class template](/collection/class-template)
- [aggregate class](/collection/aggregate-class)
- [function template](/collection/function-template)
- [pair](/collection/pair)
- [auto](/collection/auto)
