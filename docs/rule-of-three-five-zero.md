---
title: Rule of Three/Five/Zero
description: Guidelines for which special member functions a class should define.
language: cpp
difficulty: beginner
tags: [class, idiom]
requires: [destructor, copy-assignment, move-assignment]
example: |
  class Person {
  public:
    std::string name;
    std::vector<int> scores;
  };  // Rule of zero: no special members needed.
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++11"}

### Constructor Suppression Rules

When a special member function is declared (including `= default` and `= delete`), it can suppress the implicit generation of the other special member functions. &check; means the special member function was compiler-generated, and &times; means it was not or deleted:

| Declared | Default constructor | Destructor | Copy constructor | Copy assignment | Move constructor | Move assignment |
| --- | :-: | :-: | :-: | :-: | :-: | :-: |
| Nothing | &check; | &check; | &check; | &check; | &check; | &check; |
| Any constructor | &times; | &check; | &check; | &check; | &check; | &check; |
| Default constructor | - | &check; | &check; | &check; | &check; | &check; |
| Destructor | &check; | - | &check; | &check; | &times; | &times; |
| Copy constructor | &times; | &check; | - | &check; | &times; | &times; |
| Copy assignment | &check; | &check; | &check; | - | &times; | &times; |
| Move constructor | &times; | &check; | &times; | &times; | - | &times; |
| Move assignment | &check; | &check; | &times; | &times; | &times; | - |

:::
:::version{std="C++98"}

### Rule of Three

If a class defines any of the destructor, copy constructor, or copy assignment - it almost certainly needs all three.

A class that needs a destructor usually owns a resource, so it also needs a copy constructor and copy assignment to deep copy the resource:
```cpp
class Buffer {
public:
  Buffer(int n) : size(n), data(new int[n]) {}
  Buffer(const Buffer& other) : size(other.size), data(new int[other.size]) {
    std::copy(other.data, other.data + size, data);
  }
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

:::
:::version{std="C++11"}

### Rule of Five

If a class defines any of the destructor, copy constructor, copy assignment, move constructor, or move assignment - it almost certainly needs all five.

A class that needs deep copying usually wants move semantics:
```cpp
class Buffer {
public:
  // Constructor, destructor and copy operations as above.
  Buffer(Buffer&& other) noexcept : size(other.size), data(other.data) {
    other.size = 0;
    other.data = nullptr;
  }
  Buffer& operator=(Buffer&& other) noexcept {
    if (this != &other) {
      delete[] data;
      size = other.size;
      data = other.data;
      other.size = 0;
      other.data = nullptr;
    }
    return *this;
  }
  int size;
  int* data;
};

Buffer a(10);
Buffer b = std::move(a);  // Takes a's array.
```

### Rule of Zero

Define none of the five where possible.

A class whose members manage their own resources will already copy and move correctly:
```cpp
class Buffer {
public:
  Buffer(int n) : data(n) {}
  std::vector<int> data;
};

Buffer a(10);
Buffer b = a;             // Copies the vector.
Buffer c = std::move(a);  // Moves the vector.
```

:::

## References

- [cppreference: the rule of three/five/zero](https://en.cppreference.com/cpp/language/rule_of_three)

## Related

- [copy constructor](/collection/copy-constructor)
- [copy assignment](/collection/copy-assignment)
- [move constructor](/collection/move-constructor)
- [move assignment](/collection/move-assignment)
- [destructor](/collection/destructor)
- [unique pointer](/collection/unique-pointer)
