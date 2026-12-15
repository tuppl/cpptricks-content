---
title: Set
description: Sorted collection of unique elements.
language: cpp
difficulty: beginner
tags: [stl, data structure]
requires: [container]
example: |
  #include <set>
  std::set<int> s = {3, 1, 2, 1};  // {1, 2, 3}
  s.count(2);  // 1
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++98"}

`std::set` is a sorted collection of unique elements. The elements are kept in a balanced binary search tree (usually a red-black tree), so inserting, finding and removing an element takes O(log n) time. It is available from the `set` header:
```cpp
#include <set>

std::set<int> s;
```

Elements are added with `insert()`. Duplicates are ignored:
```cpp
s.insert(3);
s.insert(1);
s.insert(3);  // Ignored.
s.size();     // 2
```

`count()` returns 1 if the element exists and 0 otherwise:
```cpp
s.count(1);  // 1
s.count(2);  // 0
```

`find()` returns an iterator to the element, or `end()` if it doesn't exist:
```cpp
s.find(2) == s.end();  // true
```

:::
:::version{std="C++20"}

`contains()` is a clearer way to check whether an element exists:
```cpp
s.contains(3);  // true
s.contains(5);  // false
```

:::
:::version{std="C++98"}

Elements are removed by value with `erase()`:
```cpp
s.erase(1);
s.count(1);  // 0
```

Elements can't be modified through an iterator, since changing the element can break the sorted order. Erase the old value and insert the new one instead:
```cpp
*s.find(3) = 5;  // ERROR.
s.erase(3);
s.insert(5);
```

:::
:::version{std="C++11"}

A set can be initialised with a list of values. Duplicates are removed and the elements are sorted:
```cpp
std::set<int> s = {3, 1, 2, 1};  // {1, 2, 3}
```

Sets work with range-based for loops and are always iterated in sorted order:
```cpp
for (const auto& x : s) {
  std::cout << x << "\n";  // 1, 2, 3
}
```

:::
:::version{std="C++98"}

### Multiset

`std::multiset` is a sorted collection that allows duplicate elements. It is also available from the `set` header:
```cpp
std::multiset<int> ms;
ms.insert(3);
ms.insert(1);
ms.insert(3);
ms.size();    // 3
ms.count(3);  // 2
```

`erase()` with a value removes every copy. To remove one copy, erase through an iterator:
```cpp
ms.erase(ms.find(3));  // Removes one 3.
ms.erase(3);           // Removes the rest.
```

:::
:::version{std="C++11"}

### Unordered Set

`std::unordered_set` is a collection of unique elements stored in a hash table. Finding, inserting and removing take O(1) time on average, but the elements are in no particular order. It is available from the `unordered_set` header:
```cpp
#include <unordered_set>

std::unordered_set<int> us = {3, 1, 2, 1};  // Holds 1, 2 and 3 in any order.
us.insert(4);
us.count(1);  // 1
```

It has the same `insert()`, `count()`, `find()` and `erase()` methods as `std::set`.

> [!NOTE]
> Use unordered sets when lookups need to be fast and order does not matter. The element type needs a hash function, which built-in types and `std::string` already have through `std::hash`.

### Unordered Multiset

`std::unordered_multiset` is an unordered collection that allows duplicate elements. It is also available from the `unordered_set` header:
```cpp
std::unordered_multiset<int> ums = {3, 1, 3};
ums.count(3);  // 2
```

:::
:::version{std="C++23"}

### Flat Set

`std::flat_set` is a sorted collection of unique elements stored in a sorted `std::vector` instead of a tree. It is available from the `flat_set` header:
```cpp
#include <flat_set>

std::flat_set<int> fs = {3, 1, 2, 1};  // {1, 2, 3}
fs.insert(0);                          // {0, 1, 2, 3}
fs.contains(2);                        // true
```

Finding an element uses binary search, which takes O(log n) time. Iterating is faster than `std::set` because the elements are contiguous in memory, but inserting and erasing take O(n) time since later elements have to shift.

> [!NOTE]
> Use flat sets when elements are rarely inserted or erased but often searched, when elements need to be sorted, or need less memory than `std::set`.

### Flat Multiset

`std::flat_multiset` is a sorted, contiguous collection that allows duplicate elements. It is also available from the `flat_set` header:
```cpp
std::flat_multiset<int> fms = {3, 1, 3};  // {1, 3, 3}
fms.count(3);                             // 2
```

:::

## References

- [cppreference: std::set](https://en.cppreference.com/cpp/container/set)
- [cppreference: std::multiset](https://en.cppreference.com/cpp/container/multiset)
- [cppreference: std::unordered_set](https://en.cppreference.com/cpp/container/unordered_set)
- [cppreference: std::unordered_multiset](https://en.cppreference.com/cpp/container/unordered_multiset)
- [cppreference: std::flat_set](https://en.cppreference.com/cpp/container/flat_set)
- [cppreference: std::flat_multiset](https://en.cppreference.com/cpp/container/flat_multiset)

## Related

- [container](/collection/container)
- [map](/collection/map)
- [vector](/collection/vector)
- [range-based for loop](/collection/range-based-for-loop)
