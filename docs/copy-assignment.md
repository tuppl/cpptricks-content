---
title: Copy Assignment
description: Operator that copies another object's resources to an existing object.
language: cpp
difficulty: beginner
tags: [class, operator]
requires: [copy-constructor, operator-overload]
example: |
  Buffer a(10);
  Buffer b(20);
  b = a;
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++98"}

The copy assignment operator replaces an existing object's resources with a copy of another object's resources. It is declared as `operator=` and accepts a `const&` argument:
```cpp
class Buffer {
public:
  Buffer(int n) : size(n), data(new int[n]) {}
  Buffer& operator=(const Buffer& other) {
    if (this != &other) {
      delete[] data;
      size = other.size;
      data = new int[size];
      std::copy(other.data, other.data + size, data);
    }
    return *this;
  }
  ~Buffer() { delete[] data; }
  int size;
  int* data;
};
```

> [!WARNING]
> Check `this != &other`, otherwise self-assignment deletes `data` before copying it.

> [!NOTE]
> If `new int[size]` throws after `delete[] data`, `data` becomes a dangling pointer. Use the [copy-and-swap idiom](/collection/copy-and-swap).

The copy assignment is invoked when the object already exists, and the right-hand side is an lvalue:
```cpp
Buffer a(10);
Buffer b(20);
b = a;  // Copies a to b.
```

:::
:::version{std="C++11"}

The copy assignment operator can be deleted to prevent usage:
```cpp
class Buffer {
public:
  Buffer& operator=(const Buffer&) = delete;
};

b = a;  // ERROR.
```

The copy assignment operator can be defaulted to let the compiler generate it:
```cpp
class Buffer {
public:
  Buffer& operator=(const Buffer&) = default;
};
```

> [!WARNING]
> The compiler-generated copy assignment performs shallow copying, so any deep copying must be done manually.

:::

## References

- [cppreference: copy assignment operator](https://en.cppreference.com/cpp/language/copy_assignment)

## Related

- [copy constructor](/collection/copy-constructor)
- [move assignment](/collection/move-assignment)
- [rule of three/five/zero](/collection/rule-of-three-five-zero)
- [operator overload](/collection/operator-overload)
- [this pointer](/collection/this-pointer)
- [copy-and-swap](/collection/copy-and-swap)
- [defaulted function](/collection/defaulted-function)
- [deleted function](/collection/deleted-function)
