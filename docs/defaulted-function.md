---
title: Defaulted Function
description: Give function compiler-generated default version.
language: cpp
difficulty: beginner
tags: [class, function]
requires: [default-constructor]
example: |
  class Foo {
  public:
    Foo() = default;
    ~Foo() = default;
  };
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++11"}

Appending `= default` to a special member function tells the compiler to generate the default version, which works on each field in declaration order:
```cpp
class Circle {
public:
  // Default-initialise each field. Built-in types are left uninitialised unless given a default value.
  Circle() = default;

  // Copy-construct each field from the other object. Built-in types (including pointers) are copied.
  Circle(const Circle&) = default;

  // Move-construct each field from the other object. Built-in types (including pointers) are copied.
  Circle(Circle&&) = default;

  // Copy-assign each field from the other object.
  Circle& operator=(const Circle&) = default;

  // Move-assign each field from the other object.
  Circle& operator=(Circle&&) = default;

  // Destroy each field in reverse order. Raw pointers are not deleted.
  ~Circle() = default;
};
```

Suppressed special member functions can be restored:
```cpp
class Circle {
public:
  Circle(double r);
  Circle() = default;  // Suppressed by the constructor above.
  double radius;
};
```

Special member functions can change their accessibility:
```cpp
class Circle {
public:
  Circle(double r);
  double radius;
protected:
  Circle(const Circle&) = default;
  Circle& operator=(const Circle&) = default;
};
```

Special member functions can be explicitly virtual:
```cpp
class Circle {
public:
  virtual ~Circle() = default;
  virtual Circle& operator=(const Circle&) = default;
};
```

:::
:::version{std="C++20"}

Comparison operators can be defaulted to compare every field in declaration order:
```cpp
class Circle {
public:
  bool operator==(const Circle&) const = default;
  bool operator<(const Circle&) const = default;
  bool operator<=(const Circle&) const = default;
  bool operator>(const Circle&) const = default;
  bool operator>=(const Circle&) const = default;
  auto operator<=>(const Circle&) const = default;
  double radius;  // Compares radius first.
  double stroke;  // Then compares stroke.
};
```

:::

## References

- [cppreference: function definition](https://en.cppreference.com/cpp/language/function)
- [cppreference: default comparisons](https://en.cppreference.com/cpp/language/default_comparisons)

## Related

- [deleted function](/collection/deleted-function)
- [default constructor](/collection/default-constructor)
- [copy constructor](/collection/copy-constructor)
- [move constructor](/collection/move-constructor)
- [destructor](/collection/destructor)
- [virtual destructor](/collection/virtual-destructor)
- [rule of three/five/zero](/collection/rule-of-three-five-zero)
- [operator overload](/collection/operator-overload)
