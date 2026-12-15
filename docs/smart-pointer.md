---
title: Smart Pointer
description: Pointer that manages its own memory allocation and freeing.
language: cpp
difficulty: beginner
tags: [stl, memory]
requires: [raii]
example: |
  #include <memory>
  std::unique_ptr<int> u = std::make_unique<int>(5);
  std::shared_ptr<int> s = std::make_shared<int>(6);
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++11"}

Pointers let objects outlive the scope that created them, be shared without copying, and be used polymorphically. However, there are two common errors when using raw pointers:
- Dangling pointers point to memory that has already been freed:
  ```cpp
  int* ptr1 = new int{42};
  int* ptr2 = ptr1;
  delete ptr1;
  *ptr1;        // Undefined behaviour.
  delete ptr2;  // Undefined behaviour.
  ```
- Memory leaks occur when allocated memory is never freed:
  ```cpp
  while (true) {
    int* ptr = new int;
    // delete ptr;
  }
  ```

A smart pointer avoids these errors by using a class to manage the object's lifetime. The destructor frees the object, and the copy operations are deleted to prevent a double free. A minimal smart pointer looks like this:
```cpp
template <typename T>
class SmartPointer {
public:
  SmartPointer(T value) : data(new T{value}) {}
  SmartPointer(const SmartPointer&) = delete;
  SmartPointer& operator=(const SmartPointer&) = delete;
  ~SmartPointer() { delete data; }

private:
  T* data;
};
```

The standard library has three smart pointers, available from the `memory` header:
- [`std::unique_ptr`](/collection/unique-pointer): only one smart pointer can own an object.
- [`std::shared_ptr`](/collection/shared-pointer): multiple smart pointers can own an object.
- [`std::weak_ptr`](/collection/weak-pointer): refers to and does not own an object owned by a `std::shared_ptr`.

:::

## References

- [cppreference: Dynamic memory management](https://en.cppreference.com/cpp/memory)

## Related

- [pointer](/collection/pointer)
- [new and delete](/collection/new-delete)
- [unique pointer](/collection/unique-pointer)
- [shared pointer](/collection/shared-pointer)
- [weak pointer](/collection/weak-pointer)
- [rule of three/five/zero](/collection/rule-of-three-five-zero)
- [deleted function](/collection/deleted-function)
