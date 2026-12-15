---
title: Copy-and-Swap Idiom
description: Safe implementation of copy and move assignment.
language: cpp
difficulty: beginner
tags: [class, operator, idiom]
requires: [rule-of-three-five-zero]
example: |
  Buffer& operator=(Buffer other) {
    std::swap(size, other.size);
    std::swap(data, other.data);
    return *this;
  }
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++98"}

The copy-and-swap idiom is a safe implementation of the copy and move assignment (`operator=`). It is safe because:
- If the copy throws, `*this` is unmodified giving strong exception guarantee.
- Self-assignment works without `this != &other` check.
- The old data is freed by `other`'s destructor, so there is no risk of double free.

`operator=` argument `other` is passed by value (which is a copy):
```cpp
Buffer& operator=(Buffer other) {
  std::swap(size, other.size);
  std::swap(data, other.data);
  return *this;
}
```

The `other` argument is copy-constructed or move-constructed depending on lvalue or rvalue:
```cpp
Buffer b1(10);
Buffer b2(20);
b2 = b1;             // other is copy-constructed from b1.
b2 = std::move(b1);  // other is move-constructed from b1.
```

:::

## References

- [cppreference: copy assignment operator](https://en.cppreference.com/cpp/language/copy_assignment)
- [cppreference: std::swap](https://en.cppreference.com/cpp/algorithm/swap)

## Related

- [copy assignment](/collection/copy-assignment)
- [move assignment](/collection/move-assignment)
- [copy constructor](/collection/copy-constructor)
- [rule of three/five/zero](/collection/rule-of-three-five-zero)
- [exception](/collection/exception)
