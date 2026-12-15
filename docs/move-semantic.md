---
title: Move Semantics
description: Transfer an object's resources to another object instead of copying them.
language: cpp
difficulty: intermediate
tags: [memory]
requires: [reference]
example: |
  std::vector<int> a = {1, 2, 3};
  std::vector<int> b = std::move(a);
  // b owns the array and a is empty.
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++11"}

Move semantics lets an object take another object's resources instead of copying them. A move copies a pointer without reallocating the resource, so it is cheap no matter how large the data is:
```cpp
std::vector<int> a(1000000);
std::vector<int> b = std::move(a);
b.size();  // 1000000
a.size();  // 0
```

### Lvalues and Rvalues

An lvalue is an expression that refers to an object whose address can be taken (e.g. a variable). An rvalue is a temporary value or literal whose address cannot be taken:
```cpp
std::vector<int> make() { return std::vector<int>(1000000); }

int x = 5;  // x is an lvalue, 5 is an rvalue.
make();     // Result is an rvalue.
```

An rvalue reference (`&&`) only binds to rvalues. Since an rvalue is about to be destroyed, a function taking `T&&` can safely take its resources:
```cpp
void take(std::vector<int>& v);   // Binds to lvalues.
void take(std::vector<int>&& v);  // Binds to rvalues.

std::vector<int> v;
take(v);       // Calls the lvalue overload.
take(make());  // Calls the rvalue overload.
```

### std::move

`std::move()` casts an lvalue to an rvalue, allowing the object to be moved. It is available from the `utility` header:
```cpp
#include <utility>

std::vector<int> v = {1, 2, 3};
take(std::move(v));  // Calls the rvalue overload.
```

After a move, the moved-from object is in a valid but unspecified state. It can be destroyed or assigned a new value, but its contents shouldn't be relied on:
```cpp
std::vector<int> a = {1, 2, 3};
std::vector<int> b = std::move(a);
a = {4, 5};  // OK, a is usable again.
```

> [!NOTE]
> Don't `std::move()` a function's return value as it disables named return value optimisation (NRVO).

### Move Operations

A class supports moving by defining a [move constructor](/collection/move-constructor) and a [move assignment operator](/collection/move-assignment), which take a `T&&`. Both should leave the moved-from object empty and be marked `noexcept`:
```cpp
class Buffer {
public:
  Buffer(Buffer&& other) noexcept;             // Move constructor.
  Buffer& operator=(Buffer&& other) noexcept;  // Move assignment.
};
```

If a class has no move operations, rvalues fall back to the copy constructor and copy assignment. Standard library types such as `std::string`, `std::vector` and `std::unique_ptr` already support moving, and `std::unique_ptr` can only be moved.

:::

## References

- [cppreference: std::move](https://en.cppreference.com/cpp/utility/move)
- [cppreference: Reference declaration](https://en.cppreference.com/cpp/language/reference)
- [cppreference: Value categories](https://en.cppreference.com/cpp/language/value_category)

## Related

- [move constructor](/collection/move-constructor)
- [move assignment](/collection/move-assignment)
- [copy constructor](/collection/copy-constructor)
- [copy assignment](/collection/copy-assignment)
- [rule of three/five/zero](/collection/rule-of-three-five-zero)
- [unique pointer](/collection/unique-pointer)
