---
title: Deleted Function
description: Make a function unusable.
language: cpp
difficulty: beginner
tags: [class, function]
requires: [copy-constructor]
example: |
  void foo();
  void foo(int) = delete;
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++11"}

Make a function unusable by appending `= delete` to a function declaration. Calling a deleted function is a compile error.

Function overloads can be deleted to prevent implicit conversion:
```cpp
void set_age(int age);
void set_age(double) = delete;

set_age(30);    // OK.
set_age(30.5);  // ERROR.
```

Special member functions can be deleted to restrict the class interface:
```cpp
class Foo {
public:
  Foo() = delete;
  Foo(const Foo&) = delete;
  Foo(Foo&&) = delete;
  Foo& operator=(const Foo&) = delete;
  Foo& operator=(Foo&&) = delete;
  ~Foo() = delete;
};

Foo f;  // ERROR.
```

:::

## References

- [cppreference: function definition](https://en.cppreference.com/cpp/language/function)

## Related

- [default constructor](/collection/default-constructor)
- [copy constructor](/collection/copy-constructor)
- [rule of three/five/zero](/collection/rule-of-three-five-zero)
- [operator overload](/collection/operator-overload)
