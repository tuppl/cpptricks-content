---
title: Designated Initialiser
description: Initialise an aggregate by naming its members.
language: cpp
difficulty: beginner
tags: [type]
requires: [aggregate-class]
example: |
  struct Point { int x; int y; };
  Point p{.x = 1, .y = 2};
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++20"}

A designated initialiser sets the members of an [aggregate](/collection/aggregate-class) by name instead of by position:
```cpp
struct Point {
  int x;
  int y;
};

Point p{.x = 1, .y = 2};
Point q = {.x = 1, .y = 2};
```

Members that aren't named use their default member initialiser, or are value-initialised if they don't have one:
```cpp
struct Config {
  int retries = 3;
  bool verbose;
};

Config c{.verbose = true};  // retries is 3.
Config d{.retries = 5};     // verbose is false.
```

The members must be named in the order they are declared:
```cpp
Point r{.y = 2, .x = 1};  // ERROR.
```

Designated and positional initialisers can't be mixed:
```cpp
Point s{.x = 1, 2};  // ERROR.
```

Nested aggregates are initialised with nested braces:
```cpp
struct Line {
  Point start;
  Point end;
};

Line l{.start = {.x = 0, .y = 0}, .end = {.x = 1, .y = 1}};
```

Designated initialisers only work on aggregate classes, which have no:
- user-declared constructors
- virtual functions
- private or protected non-static members
```cpp
class Circle {
public:
  Circle(double r) : radius(r) {}
  double radius;
};

Circle c{.radius = 2.0};  // ERROR, Circle has a constructor.
```

Unlike C, they can't be used on arrays:
```cpp
int arr[3] = {[1] = 5};  // ERROR.
```

> [!NOTE]
> Designated initialisers make it clear which value goes to which member, which is useful for structs with many members of the same type.

:::

## References

- [cppreference: aggregate initialization](https://en.cppreference.com/cpp/language/aggregate_initialization#Designated_initializers)

## Related

- [initialisation](/collection/initialisation)
- [aggregate class](/collection/aggregate-class)
