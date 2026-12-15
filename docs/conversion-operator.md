---
title: Conversion Operator
description: Member function that converts an object to another type.
language: cpp
difficulty: intermediate
tags: [class, operator, type]
requires: [operator-overload, implicit-type-conversion]
example: |
  struct Number {
    double value;
    operator int() const { return static_cast<int>(value); }
  };

  int i = Number{2.5};  // 2
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++98"}

A conversion operator converts an object to another type. It's declared as `operator` followed by the target type, with no return type and no parameters:
```cpp
class Fraction {
public:
  Fraction(int n, int d) : num(n), den(d) {}
  operator double() const { return static_cast<double>(num) / den; }

private:
  int num;
  int den;
};

Fraction half(1, 2);
double d = half;      // 0.5
double e = half + 1;  // 1.5
```

:::
:::version{std="C++11"}

`explicit` stops implicit conversions, so conversions needs a cast:
```cpp
class Fraction {
public:
  explicit operator double() const { return static_cast<double>(num) / den; }
  // ...
};

Fraction half(1, 2);
double a = half;                       // ERROR.
double b = static_cast<double>(half);  // 0.5
```

> [!NOTE]
> [`explicit operator bool`](/collection/operator-bool) is a special case that still works in conditions.

:::

## References

- [cppreference: user-defined conversion function](https://en.cppreference.com/cpp/language/cast_operator)

## Related

- [operator bool](/collection/operator-bool)
- [converting constructor](/collection/converting-constructor)
- [implicit type conversion](/collection/implicit-type-conversion)
- [static cast](/collection/static-cast)
- [operator overload](/collection/operator-overload)
