---
title: Move Assignment
description: Operator that moves another object's resources to an existing object.
language: cpp
difficulty: beginner
tags: [class, operator]
requires: [move-constructor, copy-assignment]
example: |
  Buffer a(10);
  Buffer b(20);
  b = std::move(a);
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++11"}

The move assignment operator lets an existing object take ownership of another object's external resources instead of copying them. By transferring ownership of the resource (e.g. heap memory, file handles, sockets), the underlying data is not reallocated thus cheaper to move. Built-in fields are instead copied.

The move assignment is declared as `operator=` and takes an rvalue reference (`&&`) argument:
```cpp
class Buffer {
public:
  Buffer(int n) : size(n), data(new int[n]) {}
  Buffer& operator=(Buffer&& other) noexcept {
    if (this != &other) {
      delete[] data;
      size = other.size;
      data = other.data;

      // Invalidate moved-from object's fields to prevent accidental free and side-effects.
      other.size = 0;
      other.data = nullptr;
    }
    return *this;
  }
  ~Buffer() { delete[] data; }
  int size;
  int* data;
};
```

> [!WARNING]
> Check `this != &other`, otherwise self-assignment deletes `data` before moving it.

> [!NOTE]
> Mark the move assignment `noexcept`. Code that guarantees no change on failure checks for `noexcept` to decide whether it can move safely.

> [!NOTE]
> The [copy-and-swap idiom](/collection/copy-and-swap) can be used to implement the move assignment.

The move assignment is invoked when the object already exists, and the right-hand side is an rvalue (temporary or cast with `std::move()`):
```cpp
Buffer a(10);
Buffer b(20);
b = std::move(a);  // b frees its array and takes a's.
b.size;            // 10
a.data;            // nullptr

b = Buffer(30);    // b frees a's old array and takes the temporary's.
b.size;            // 30
```

The move assignment operator can be deleted to prevent usage:
```cpp
class Buffer {
public:
  Buffer& operator=(Buffer&&) = delete;
};

b = std::move(a);  // ERROR.
```

The move assignment operator can be defaulted to let the compiler generate it:
```cpp
class Buffer {
public:
  Buffer& operator=(Buffer&&) = default;
};
```

> [!WARNING]
> The compiler-generated move assignment moves each field but does not invalidate the moved-from object's fields.

:::

## References

- [cppreference: move assignment operator](https://en.cppreference.com/cpp/language/move_assignment)
- [cppreference: std::move](https://en.cppreference.com/cpp/utility/move)

## Related

- [move constructor](/collection/move-constructor)
- [copy assignment](/collection/copy-assignment)
- [rule of three/five/zero](/collection/rule-of-three-five-zero)
- [copy-and-swap](/collection/copy-and-swap)
- [defaulted function](/collection/defaulted-function)
- [deleted function](/collection/deleted-function)
