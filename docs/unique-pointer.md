---
title: Unique Pointer
description: Smart pointer that is the sole owner of its managed resource.
language: cpp
difficulty: beginner
tags: [stl, memory]
requires: [smart-pointer, move-semantic]
example: |
  #include <memory>
  std::unique_ptr<int> p = std::make_unique<int>(5);
  *p;  // 5
  // Deleted when p goes out of scope.
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++11"}

`std::unique_ptr` is a smart pointer with sole ownership of its managed object. It is available from the `memory` header:
```cpp
#include <memory>

{
  int* raw = new int(5);
  std::unique_ptr<int> p(raw);  // Give p ownership of raw.
  *p;                           // 5
}
// p is destroyed and deletes the raw pointer.
```

It behaves like a raw pointer:
```cpp
std::unique_ptr<std::string> s(new std::string("hello"));
*s;            // "hello"
s->size();     // 5
s == nullptr;  // false
```

`std::unique_ptr` cannot be copied but it can be moved:
```cpp
std::unique_ptr<int> a(new int(5));
std::unique_ptr<int> b = a;             // ERROR.
std::unique_ptr<int> c = std::move(a);  // OK, c owns the int and a is empty.
```

Other common methods:
```cpp
p.get();      // Returns the raw pointer without giving up ownership.
p.reset();    // Deletes the object and makes p empty.
p.release();  // Gives up ownership and returns the raw pointer, which the caller must delete.
```

`std::unique_ptr` can own an array and calls `delete[]` on it:
```cpp
std::unique_ptr<int[]> arr(new int[10]);
arr[0] = 1;
```

> [!NOTE]
> A `std::unique_ptr` (with the default deleter) is the same size as a raw pointer and has no runtime overhead. Prefer `std::unique_ptr` over a raw pointer.

:::
:::version{std="C++14"}

`std::make_unique()` creates the object and the `std::unique_ptr` in one call, without writing `new`:
```cpp
auto p = std::make_unique<int>(5);
auto s = std::make_unique<std::string>("hello");
auto arr = std::make_unique<int[]>(10);
```

> [!NOTE]
> Prefer `std::make_unique()` over `new`, so nothing can leak.

:::

## References

- [cppreference: std::unique_ptr](https://en.cppreference.com/cpp/memory/unique_ptr)
- [cppreference: std::make_unique](https://en.cppreference.com/cpp/memory/unique_ptr/make_unique)

## Related

- [smart pointer](/collection/smart-pointer)
- [shared pointer](/collection/shared-pointer)
- [weak pointer](/collection/weak-pointer)
- [new and delete](/collection/new-delete)
- [move semantic](/collection/move-semantic)
- [move constructor](/collection/move-constructor)
