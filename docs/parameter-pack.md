---
title: Parameter Pack
description: Template parameter holding any number of arguments.
language: cpp
difficulty: intermediate
tags: [template]
requires: [variadic-template]
example: |
  template <typename... Args>
  void foo(Args... args) {
    bar((args * 2)...);  // bar(1 * 2, 2 * 2, 3 * 2)
  }

  foo(1, 2, 3);
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++11"}

A parameter pack holds zero or more arguments, and is declared with `...` in a [variadic template](/collection/variadic-template). A pack can't be indexed (until C++26) or looped over directly. `...` expands the pack into a comma-separated list using the pattern before `...`.

A pack of values can be expanded:
```cpp
template <typename... Args>
void foo(Args... args) {
  bar(args...);          // pattern is "args", expands as "bar(1, 2, 3)"
  bar((args * 2)...);    // pattern is "(args * 2)", expands as "bar(1 * 2, 2 * 2, 3 * 2)"
  bar(square(args)...);  // pattern is "square(args)", expands as "bar(square(1), square(2), square(3))"
}

foo(1, 2, 3);
```

A pack of types can be expanded:
```cpp
template <typename... Ts>
void foo() {
  std::tuple<Ts...> a;               // pattern is "Ts", expands as "std::tuple<int, char>"
  std::tuple<Ts*...> b;              // pattern is "Ts*", expands as "std::tuple<int*, char*>"
  std::tuple<std::vector<Ts>...> c;  // pattern is "std::vector<Ts>", expands as "std::tuple<std::vector<int>, std::vector<char>>"
}

foo<int, char>();
```

:::

### Multiple Packs

:::version{std="C++11"}

Multiple packs can be expanded together if they are the same length:
```cpp
template <typename... Ts, typename... Args>
std::tuple<Ts...> convert(Args... args) {
  // pattern is "static_cast<Ts>(args)"
  // expands as "static_cast<int>(2.5), static_cast<char>(65)"
  return std::tuple<Ts...>(static_cast<Ts>(args)...);
}

convert<int, char>(2.5, 65);  // (2, 'A')
```

:::

### Nested Packs

:::version{std="C++11"}

Expansions can be nested. The inner `...` expands first, then the outer one repeats the rest of the pattern:
```cpp
template <typename... Args>
void foo(Args... args) {
  bar(sum(args...) + args...);  // bar(sum(1, 2, 3) + 1, sum(1, 2, 3) + 2, sum(1, 2, 3) + 3)
}

foo(1, 2, 3);  // bar(7, 8, 9)
```

:::

### Pack Indexing

:::version{std="C++26"}

A pack can be indexed with `...[N]`, where `N` is known at compile time:
```cpp
template <typename... Args>
auto first(const Args&... args) {
  return args...[0];
}

first(7, 'x');  // 7
```

Packs of types can be indexed the same way:
```cpp
template <typename... Ts>
using First = Ts...[0];

First<int, char> n = 3;  // n is an int.
```

:::

## References

- [cppreference: pack](https://en.cppreference.com/cpp/language/pack)
- [cppreference: pack indexing](https://en.cppreference.com/cpp/language/pack_indexing)

## Related

- [variadic template](/collection/variadic-template)
- [fold expression](/collection/fold-expression)
- [template](/collection/template)
- [tuple](/collection/tuple)
