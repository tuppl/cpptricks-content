---
title: Copy Constructor
description: Constructor that creates an object by copying another object's resources.
language: cpp
difficulty: beginner
tags: [class, constructor]
requires: [constructor, reference]
example: |
  Buffer a(10);
  Buffer b = a;
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++98"}

The copy constructor creates a new object by copying another object's resources. It takes a `const&` argument:
```cpp
class Buffer {
public:
  Buffer(int n) : size(n), data(new int[n]) {}
  Buffer(const Buffer& other) : size(other.size), data(new int[other.size]) {
    std::copy(other.data, other.data + size, data);
  }
  ~Buffer() { delete[] data; }
  int size;
  int* data;
};
```

The copy constructor is invoked when a new object is initialised from an lvalue:
```cpp
Buffer a(10);
Buffer b = a;  // Copies a to b.
```

:::
:::version{std="C++11"}

The copy constructor can be deleted to prevent usage:
```cpp
class Buffer {
public:
  Buffer(const Buffer&) = delete;
};

Buffer b = a;  // ERROR.
```

The copy constructor can be defaulted to let the compiler generate it:
```cpp
class Buffer {
public:
  Buffer(const Buffer&) = default;
};
```

> [!WARNING]
> The compiler-generated copy constructor performs shallow copying, so any deep copying must be done manually.

:::

## References

- [cppreference: copy constructors](https://en.cppreference.com/cpp/language/copy_constructor)

## Related

- [copy assignment](/collection/copy-assignment)
- [move constructor](/collection/move-constructor)
- [rule of three/five/zero](/collection/rule-of-three-five-zero)
- [constructor](/collection/constructor)
- [defaulted function](/collection/defaulted-function)
- [deleted function](/collection/deleted-function)
