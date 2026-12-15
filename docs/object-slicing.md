---
title: Object Slicing
description: Copying a derived object into a base object loses the derived part.
language: cpp
difficulty: intermediate
tags: [class, polymorphism]
requires: [inheritance, copy-constructor]
example: |
  Derived d;
  Base b = d;   // Sliced.
  Base& r = d;  // Not sliced.
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++98"}

Consider these two `Base` and `Derived` classes:
```cpp
class Base {
public:
  virtual ~Base() {}
  virtual void print() const { std::cout << "base\n"; }
  int x;
};

class Derived : public Base {
public:
  virtual void print() const { std::cout << "derived\n"; }
  int y;
};
```

The memory layout of a derived object is its base part, then its derived part:
```mermaid
block-beta
  columns 3
  base["Base part"]:2 derived["Derived part"]
  vptr["vptr"] x["int x"] y["int y"]
  a0["0x1000"] a8["0x1008"] a12["0x100C"]
  classDef address fill:none,stroke:none
  class a0,a8,a12 address
```

Object slicing occurs when the derived part is cut off because the derived object is copied into a base object. `b` only gets the base part, `0x1000` to `0x100B`, so `y` is dropped. `b`'s vptr points to `Base`'s functions instead of `Derived`'s functions:
```cpp
Derived d;
Base b = d;  // Copies only x.
b.print();   // base
```

A reference or pointer to the base refers to the original object instead of copying it. The whole block of memory for the object is preserved. `r` and `p` both refer to `0x1000`:
```cpp
Base& r = d;
Base* p = &d;
r.print();   // derived
p->print();  // derived
```

> [!WARNING]
> Object slicing can occur when passing by value, returning by value, and storing the derived object in a container of base objects.

> [!NOTE]
> Object slicing can be prevented by making the base class's copy constructor and copy assignment `protected`. `Derived` can still be copied, but `Base b = d;` no longer compiles.

:::

## References

- [cppreference: derived classes](https://en.cppreference.com/cpp/language/derived_class)
- [C++ Core Guidelines C.67: A polymorphic class should suppress public copy/move](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#c67-a-polymorphic-class-should-suppress-public-copymove)

## Related

- [inheritance](/collection/inheritance)
- [virtual function](/collection/virtual-function)
- [reference](/collection/reference)
