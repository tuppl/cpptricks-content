---
title: Type Alias
description: Provide an alternative name for a type.
language: cpp
difficulty: beginner
tags: [type, template]
example: |
  using Point = std::pair<int, int>;
  Point p(1, -2);
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++98"}

Types can be given an alias to be more descriptive and reduce verbosity for especially long types. Type aliasing does not create a new type:
```cpp
typedef std::pair<int, int> Point;

Point p(1, -2);
```

With a function pointer:
```cpp
typedef void (*Callback)(int);
void foo(Callback cb) {
  cb(12);
}
```

:::
:::version{std="C++11"}

`using` is another way to declare a type alias:
```cpp
using Point = std::pair<int, int>;
```

With a function pointer:
```cpp
using Callback = void (*)(int);
```

A `using` alias can be a template:
```cpp
template <typename T>
using Point = std::pair<T, T>;

Point<double> p(1.23, 4.56);
```

> [!NOTE]
> Prefer `using` over `typedef` since it can be templated.

:::

## References

- [cppreference: typedef specifier](https://en.cppreference.com/cpp/language/typedef)
- [cppreference: type alias, alias template](https://en.cppreference.com/cpp/language/type_alias)

## Related

<!-- - [class template](/collection/template-class) -->
- [auto](/collection/auto)
