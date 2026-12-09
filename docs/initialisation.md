---
title: Initialisation
description: The different ways a variable can be created with a value.
language: cpp
difficulty: intermediate
tags: [type]
example: |
  int a;      // Default.
  int b = 5;  // Copy.
  int c(5);   // Direct.
  int d{5};   // List.
  int e{};    // Value.
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++98"}

Initialisation gives a variable its initial value upon creation. There are several forms of initialisation:

| Name | Syntax | Effect |
| --- | --- | --- |
| Default initialisation | `T x;` | Built-in types are left with an indeterminate value. Classes call the default constructor. |
| Value initialisation | `T x = T();` | Built-in types are zeroed. Classes without a user-provided constructor are zeroed, otherwise calls the default constructor. |
| Zero initialisation | `static T x;` | Static and global variables are zeroed without needing an initialiser. |
| Copy initialisation | `T x = value;` | Converts `value` to `T`. For classes, calls the matching constructor, except for `explicit` constructors. |
| Direct initialisation | `T x(value);` | Converts `value` to `T`. For classes, calls the matching constructor, including `explicit` constructors. |
| [Aggregate initialisation](/collection/aggregate-class) | `T x = {a, b};` | Initialises the elements of an array or the members of a plain struct in order. |

Writing empty parentheses to value-initialise an object declares a function instead of creating an object (this is the most vexing parse):
```cpp
std::string s();  // A function named s that returns std::string.
std::string t;    // An object.
```

A class without a user-provided constructor leaves its built-in members indeterminate under default initialisation. Value initialisation zeroes them:
```cpp
struct Point {
  int x;
  int y;
};

Point a;            // x and y are indeterminate.
Point b = Point();  // x and y are 0.
```

:::
:::version{std="C++11"}

| Name | Syntax | Effect |
| --- | --- | --- |
| Value initialisation | `T x{};` | Value initialisation with braces. |
| Direct-list initialisation | `T x{a, b};` | Direct initialisation with braces. |
| Copy-list initialisation | `T x = {a, b};` | Copy initialisation with braces. |

The most vexing parse is avoided with brace initialisation:
```cpp
std::string s{};  // An object.
```

Empty braces value-initialise, so built-in types are zeroed:
```cpp
int x{};  // 0
```

Braces disallow narrowing conversions that could lose data:
```cpp
int a = 2.5;  // OK, a is 2.
int b{2.5};   // ERROR, narrowing from double to int.
```

When a class has a `std::initializer_list` constructor, parentheses and braces call different constructors:
```cpp
std::vector<int> a(3, 1);  // {1, 1, 1}
std::vector<int> b{3, 1};  // {3, 1}
```

> [!NOTE]
> Prefer brace initialisation as it rejects narrowing and avoids the most vexing parse.

:::
:::version{std="C++20"}

| Name | Syntax | Effect |
| --- | --- | --- |
| [Designated initialisation](/collection/designated-initialiser) | `T x{.a = 1, .b = 2};` | Aggregate initialisation that names the members to initialise. |
| Parenthesised aggregate initialisation | `T x(a, b);` | Aggregate initialisation with parentheses and narrowing allowed. |

:::

## References

- [cppreference: initialization](https://en.cppreference.com/cpp/language/initialization)
- [cppreference: list initialization](https://en.cppreference.com/cpp/language/list_initialization)
- [cppreference: aggregate initialization](https://en.cppreference.com/cpp/language/aggregate_initialization)

## Related

- [constructor](/collection/constructor)
- [default constructor](/collection/default-constructor)
- [converting constructor](/collection/converting-constructor)
- [member initialiser list](/collection/member-initialiser-list)
- [designated initialiser](/collection/designated-initialiser)
- [aggregate class](/collection/aggregate-class)
