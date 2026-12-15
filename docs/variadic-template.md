---
title: Variadic Template
description: Template that takes any number of arguments.
language: cpp
difficulty: intermediate
tags: [template]
requires: [function-template]
example: |
  template <typename... Args>
  int count(Args... args) {
    return sizeof...(args);
  }

  count(1, 2.5, "three");  // 3
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++11"}

A variadic template takes zero or more template arguments by declaring a template parameter with a [parameter pack](/collection/parameter-pack) (`...`):
```cpp
template <typename... Args>
int count(Args... args) {
  return sizeof...(args);
}

count();                 // 0
count(1, 2.5, "three");  // 3
```

`Args` is a pack of types and `args` is a pack of values. `sizeof...` returns the number of elements in a pack.

### Pack Expansion

A pack can't be indexed (until C++26) or looped over directly, but can be unpacked with `...` into a comma-separated list:
```cpp
template <typename... Args>
void foo(Args... args) {
  bar(args...);        // bar(1, 2, 3)
  bar((args * 2)...);  // bar(1 * 2, 2 * 2, 3 * 2)
}

foo(1, 2, 3);
```

### Processing Each Argument

Each argument can be processed in turn:
```cpp std="C++11"
void print() {}  // Recursive base case.

template <typename T, typename... Rest>
void print(const T& first, const Rest&... rest) {
  std::cout << first << "\n";
  print(rest...);
}

print(1, 2.5, "three");
```
```cpp std="C++17"
template <typename... Args>
void print(const Args&... args) {
  ((std::cout << args << "\n"), ...);  // [Fold expression](/collection/fold-expression).
}

print(1, 2.5, "three");
```
```cpp std="C++26"
template <typename... Args>
void print(const Args&... args) {
  template for (const auto& arg : {args...}) {
    std::cout << arg << "\n";
  }
}

print(1, 2.5, "three");
```
```
1
2.5
three
```

### Variadic Class Templates

Class templates can be variadic too:
```cpp
template <typename... Ts>
struct Types {
  static const int size = sizeof...(Ts);
};

Types<int, char, double>::size;  // 3
Types<>::size;                   // 0
```

:::

## References

- [cppreference: pack](https://en.cppreference.com/cpp/language/pack)
- [cppreference: sizeof...](https://en.cppreference.com/cpp/language/sizeof...)
- [cppreference: template for expansion](https://en.cppreference.com/cpp/language/template_for)

## Related

- [template](/collection/template)
- [parameter pack](/collection/parameter-pack)
- [function template](/collection/function-template)
- [class template](/collection/class-template)
- [tuple](/collection/tuple)
