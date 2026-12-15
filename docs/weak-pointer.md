---
title: Weak Pointer
description: Non-owning reference to an object managed by a shared pointer.
language: cpp
difficulty: beginner
tags: [stl, memory]
requires: [shared-pointer]
example: |
  #include <memory>
  auto s = std::make_shared<int>(5);
  std::weak_ptr<int> w = s;
  if (auto p = w.lock()) {
    *p;  // 5
  }
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++11"}

`std::weak_ptr` refers to an object owned by a `std::shared_ptr` without owning it, so it doesn't keep the object alive. It is available from the `memory` header:
```cpp
#include <memory>

std::shared_ptr<int> s = std::make_shared<int>(5);
std::weak_ptr<int> w = s;
s.use_count();  // 1, w is not an owner.
```

A `std::weak_ptr` can't be used directly. `lock()` returns a `std::shared_ptr` to the object, or an empty one if the object has already been deleted:
```cpp
if (std::shared_ptr<int> p = w.lock()) {
  *p;  // 5
}

s.reset();  // Deletes the int, since s was the only owner.
w.lock();   // Empty std::shared_ptr.
```

`expired()` checks whether the object has been deleted:
```cpp
w.expired();  // true
```

The main use of `std::weak_ptr` is breaking reference cycles. A parent owns its children with `std::shared_ptr`, and each child refers back to its parent with `std::weak_ptr`:
```cpp
struct Node {
  std::vector<std::shared_ptr<Node>> children;
  std::weak_ptr<Node> parent;
};

auto root = std::make_shared<Node>();
auto child = std::make_shared<Node>();
root->children.push_back(child);
child->parent = root;
```

If `parent` were a `std::shared_ptr`, the root and child would keep each other alive and never be deleted.

> [!NOTE]
> `std::weak_ptr` is also useful for caches and observers, which need to check whether an object still exists without keeping it alive.

:::

## References

- [cppreference: std::weak_ptr](https://en.cppreference.com/cpp/memory/weak_ptr)

## Related

- [smart pointer](/collection/smart-pointer)
- [shared pointer](/collection/shared-pointer)
- [unique pointer](/collection/unique-pointer)
