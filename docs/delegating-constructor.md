---
title: Delegating Constructor
description: Reduce constructor boilerplate by delegating to another constructor in the same class.
language: cpp
difficulty: beginner
tags: [class, constructor]
requires: [member-initialiser-list]
example: |
  class Foo {
  public:
    Foo(int x) : Foo(x, 'y') {}
    Foo(int x, char y) : x(x), y(y) {}
  private:
    int x; char y;
  };
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++11"}

A constructor can call another constructor in the initialiser list, which reduces code repetition:
```cpp
class MyClass {
public:
  // Target constructor.
  MyClass(int x, char y) : x(x), y(y) {}

  // Delegates to the target constructor.
  MyClass(int x) : MyClass(x, 'y') {}

  // Delegates to the target constructor.
  MyClass(char y) : MyClass(1, y) {}

private:
  int x;
  char y;
};
```

Constructor delegation cannot be used together with member initialisation:
```cpp
MyClass(int x) : MyClass(x, 'a'), y('y') {}  // ERROR.
```

:::

## References

- [cppreference: delegating constructor](https://en.cppreference.com/cpp/language/constructor#Delegating_constructor)

## Related

- [constructor](/collection/constructor)
- [member initialiser list](/collection/member-initialiser-list)
- [default argument](/collection/default-argument)
