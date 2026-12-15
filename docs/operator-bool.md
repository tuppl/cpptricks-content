---
title: Operator Bool
description: Convert an object to a boolean.
language: cpp
difficulty: intermediate
tags: [class, operator]
requires: [conversion-operator]
example: |
  MyClass obj;
  if (obj) {}
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++98"}

`operator bool` is a [conversion operator](/collection/conversion-operator) that converts an object to a boolean:
```cpp
class Handle {
public:
  explicit Handle(int fd) : fd(fd) {}
  operator bool() const { return fd >= 0; }

private:
  int fd;
};

Handle h(3);
if (h) {
  // h is valid.
}
```

However, `bool` converts to `int`, so nonsensical code like this compiles:
```cpp
Handle a(3);
Handle b(7);
int n = a + b;  // 2
```

:::
:::version{std="C++11"}

Add the `explicit` keyword so the conversion only happens where a condition is expected, such as `if`, `while`, `!`, `&&`, and `||`:
```cpp
class Handle {
public:
  explicit Handle(int fd) : fd(fd) {}
  explicit operator bool() const { return fd >= 0; }

private:
  int fd;
};

Handle h(3);
if (h) {}                       // OK.
if (!h) {}                      // OK.
int n = h + 1;                  // ERROR.
bool a = h;                     // ERROR.
bool b = static_cast<bool>(h);  // OK.
```

:::

## References

- [cppreference: user-defined conversion function](https://en.cppreference.com/cpp/language/cast_operator)
- [cppreference: contextual conversions](https://en.cppreference.com/cpp/language/implicit_conversion#Contextual_conversions)

## Related

- [conversion operator](/collection/conversion-operator)
- [operator overload](/collection/operator-overload)
- [implicit type conversion](/collection/implicit-type-conversion)
