---
title: Shared Pointer
description: Smart pointer that can share ownership of its managed resource.
language: cpp
difficulty: beginner
tags: [stl, memory]
requires: [smart-pointer]
example: |
  #include <memory>
  std::shared_ptr<int> a = std::make_shared<int>(5);
  std::shared_ptr<int> b = a;
  a.use_count();  // 2
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++11"}

`std::shared_ptr` is a smart pointer that lets several pointers share ownership of its managed object. It keeps a count of how many `std::shared_ptr`s own the object and deletes the object when the count reaches zero. It is available from the `memory` header:
```cpp
#include <memory>

std::shared_ptr<int> a(new int(5));
```

It behaves like a raw pointer:
```cpp
std::shared_ptr<std::string> s(new std::string("hello"));
*s;            // "hello"
s->size();     // 5
s == nullptr;  // false
```

Copying a `std::shared_ptr` adds an owner, and destroying one removes an owner. `use_count()` returns the number of owners:
```cpp
std::shared_ptr<int> a(new int(5));
a.use_count();  // 1
{
  std::shared_ptr<int> b = a;
  a.use_count();  // 2
}
a.use_count();  // 1
```

Creating `std::shared_ptr` performs two heap allocations: one for the managed object (with `new`), and one for the control block (holds the reference count). `std::make_shared()` does both in a single allocation:
```cpp
std::shared_ptr<int> a(new int(5));                 // Two allocations.
std::shared_ptr<int> b = std::make_shared<int>(5);  // One allocation.
```

> [!NOTE]
> Prefer `std::make_shared()` unless the object is large and outlived by `std::weak_ptr`.

A `std::unique_ptr` can be moved into a `std::shared_ptr`, but not the other way around:
```cpp
std::unique_ptr<int> u(new int(5));
std::shared_ptr<int> s = std::move(u);
```

> [!WARNING]
> Two objects that hold a `std::shared_ptr` to each other cannot reach a count of zero, so neither is deleted. Break the cycle by using `std::weak_ptr`.

> [!NOTE]
> Prefer `std::unique_ptr` unless an object needs more than one owner.

:::

## References

- [cppreference: std::shared_ptr](https://en.cppreference.com/cpp/memory/shared_ptr)
- [cppreference: std::make_shared](https://en.cppreference.com/cpp/memory/shared_ptr/make_shared)

## Related

- [smart pointer](/collection/smart-pointer)
- [unique pointer](/collection/unique-pointer)
- [weak pointer](/collection/weak-pointer)
- [new and delete](/collection/new-delete)
