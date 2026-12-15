---
title: Aggregate Class
description: A simple class whose members can be initialised directly with braces.
language: cpp
difficulty: beginner
tags: [class]
requires: [class, initialisation]
example: |
  struct Point {
    int x;
    int y;
  };

  Point p = {1, 2};
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++98"}

An aggregate class is a class with no:
- user-declared constructors
- private or protected non-static members
- base classes
- virtual functions

Its members can be initialised in declaration order with braces, which is called aggregate initialisation:
```cpp
struct Point {
  int x;
  int y;
};

Point p = {1, 2};  // x is 1, y is 2.
```

Members without an initialiser are value-initialised:
```cpp
Point q = {1};  // x is 1, y is 0.
```

Nested aggregates are initialised with nested braces:
```cpp
struct Line {
  Point start;
  Point end;
};

Line l = {{0, 0}, {1, 1}};
```

:::
:::version{std="C++11"}

Aggregates can be direct initialised (without the `=`), disallowing narrowing conversions:
```cpp
Point p{1, 2};
Point q{1.5, 2};  // ERROR, narrowing from double to int.
```

:::
:::version{std="C++17"}

Aggregates can have public base classes:
```cpp
struct Point3 : public Point {
  int z;
};

Point3 d{1, 2, 3};
```

:::
:::version{std="C++20"}

Aggregates can be initialised with parentheses, which allows narrowing:
```cpp
Point p(1.5, 2);  // x is 1.
```

:::

## References

- [cppreference: aggregate initialization](https://en.cppreference.com/cpp/language/aggregate_initialization)

## Related

- [initialisation](/collection/initialisation)
- [designated initialiser](/collection/designated-initialiser)
- [class](/collection/class)
- [constructor](/collection/constructor)
- [structured binding](/collection/structured-binding)
