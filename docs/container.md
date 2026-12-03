---
title: Container
description: Standard library class templates that store collections of elements.
language: cpp
difficulty: beginner
tags: [stl, data structure]
example: |
  std::vector<int> v = {1, 2, 3};
  std::set<int> s = {1, 2, 3};
  std::map<char, int> m = {{'a', 42}};
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++98"}

A container is an object that stores a collection of elements, manages their memory, and provides methods for interacting with the collection. Standard library containers are class templates, so the element type is given as a template argument:
```cpp
std::vector<int> v;
std::set<std::string> s;
std::map<std::string, int> m;
```

Containers can be categorised depending on how the elements are stored:
- **Sequence container**: element order is preserved in the order they are inserted.
- **Associative container**: elements are sorted by a key in a balanced binary tree.
- **Container adapter**: wraps another container to restrict the interface.

| Name | Description | Category | Example |
| --- | --- | --- | --- |
| `std::vector` | Dynamically sized array | Sequence | `std::vector<int> v(3, 0);` |
| `std::deque` | Double-ended queue | Sequence | `std::deque<int> d(3, 0);` |
| `std::list` | Doubly linked list | Sequence | `std::list<int> l(3, 0);` |
| `std::string` | Dynamically sized array of characters | Sequence | `std::string s("abc");` |
| `std::set` | Sorted collection of unique element | Associative | `std::set<int> s;` |
| `std::multiset` | Sorted collection that allows duplicate elements | Associative | `std::multiset<int> s;` |
| `std::map` | Sorted key-value pairs with unique keys | Associative | `std::map<std::string, int> m;` |
| `std::multimap` | Sorted key-value pairs that allows duplicate keys | Associative | `std::multimap<std::string, int> m;` |
| `std::stack` | Last in, first out | Adapter | `std::stack<int> s;` |
| `std::queue` | First in, first out | Adapter | `std::queue<int> q;` |
| `std::priority_queue` | Largest (or prioritised) element first | Adapter | `std::priority_queue<int> q;` |

:::
:::version{std="C++11"}

| Name | Description | Category | Example |
| --- | --- | --- | --- |
| `std::array` | Fixed-size array | Sequence | `std::array<int, 3> a = {1, 2, 3};` |
| `std::forward_list` | Singly linked list | Sequence | `std::forward_list<int> l = {1, 2, 3};` |
| `std::unordered_set` | Hashed collection of unique elements | Unordered associative | `std::unordered_set<int> s = {1, 2, 3};` |
| `std::unordered_multiset` | Hashed collection that allows duplicate keys | Unordered associative | `std::unordered_multiset<int> s = {1, 1, 2};` |
| `std::unordered_map` | Hashed key-value pairs with unique keys | Unordered associative | `std::unordered_map<std::string, int> m = {{"a", 1}};` |
| `std::unordered_multimap` | Hashed key-value pairs that allows duplicate keys | Unordered associative | `std::unordered_multimap<std::string, int> m = {{"a", 1}, {"a", 2}};` |

> [!NOTE]
> Unordered associative containers store their elements in a hash table instead of a tree. Each key is hashed to pick a bucket, so finding, inserting and erasing take O(1) time on average, compared to O(log n) for the tree-based containers.

:::
:::version{std="C++20"}

Views refer to elements owned by another container instead of storing their own:

| Name | Description | Category | Example |
| --- | --- | --- | --- |
| `std::span` | Contiguous sequence of elements | View | `std::span<int> s(v);` |

:::
:::version{std="C++23"}

| Name | Description | Category | Example |
| --- | --- | --- | --- |
| `std::flat_set` | Sorted set of unique keys stored in a sequence container | Adapter | `std::flat_set<int> s = {3, 1, 2};` |
| `std::flat_multiset` | Sorted set that allows duplicate keys, stored in a sequence container | Adapter | `std::flat_multiset<int> s = {1, 1, 2};` |
| `std::flat_map` | Sorted map with unique keys stored in sequence containers | Adapter | `std::flat_map<std::string, int> m = {{"a", 1}};` |
| `std::flat_multimap` | Sorted map that allows duplicate keys, stored in sequence containers | Adapter | `std::flat_multimap<std::string, int> m = {{"a", 1}, {"a", 2}};` |
| `std::mdspan` | Multidimensional view of contiguous elements | View | `std::mdspan m(v.data(), 2, 3);` |

> [!NOTE]
> Flat containers store their elements in a sorted sequence container (`std::vector` by default) instead of a tree. Lookups use binary search, and iterating is faster since the elements are contiguous in memory. Inserting and erasing are slower, since later elements have to shift.

:::
:::version{std="C++26"}

| Name | Description | Category | Example |
| --- | --- | --- | --- |
| `std::inplace_vector` | Dynamically sized array with a fixed capacity, stored inside the object | Sequence | `std::inplace_vector<int, 8> v = {1, 2, 3};` |
| `std::hive` | Unordered collection that reuses the memory of erased elements | Sequence | `std::hive<int> h = {1, 2, 3};` |

:::

### Methods

The tables below show what methods are available on the STL containers.

:::version{std="C++98"}

| Container | `size()` | `empty()` | `clear()` | `begin()`, `end()` | `[]` | `at()` | `front()` | `back()` | `push_back()` | `pop_back()` | `push_front()`, `pop_front()` | `insert()`, `erase()` | `find()` | `count()` | `push()`, `pop()` | `top()` |
| --- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| `std::vector` | &check; | &check; | &check; | &check; | &check; | &check; | &check; | &check; | &check; | &check; | | &check; | | | | |
| `std::deque` | &check; | &check; | &check; | &check; | &check; | &check; | &check; | &check; | &check; | &check; | &check; | &check; | | | | |
| `std::list` | &check; | &check; | &check; | &check; | | | &check; | &check; | &check; | &check; | &check; | &check; | | | | |
| `std::string` | &check; | &check; | &check; | &check; | &check; | &check; | | | &check; | | | &check; | &check; | | | |
| `std::set`, `std::multiset` | &check; | &check; | &check; | &check; | | | | | | | | &check; | &check; | &check; | | |
| `std::map` | &check; | &check; | &check; | &check; | &check; | | | | | | | &check; | &check; | &check; | | |
| `std::multimap` | &check; | &check; | &check; | &check; | | | | | | | | &check; | &check; | &check; | | |
| `std::stack`, `std::priority_queue` | &check; | &check; | | | | | | | | | | | | | &check; | &check; |
| `std::queue` | &check; | &check; | | | | | &check; | &check; | | | | | | | &check; | |

:::
:::version{std="C++11"}

| Container | `size()` | `empty()` | `clear()` | `begin()`, `end()` | `[]` | `at()` | `front()` | `back()` | `push_front()`, `pop_front()` | `insert()`, `erase()` | `insert_after()`, `erase_after()` | `find()` | `count()` |
| --- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| `std::array` | &check; | &check; | | &check; | &check; | &check; | &check; | &check; | | | | | |
| `std::forward_list` | | &check; | &check; | &check; | | | &check; | | &check; | | &check; | | |
| `std::unordered_set`, `std::unordered_multiset` | &check; | &check; | &check; | &check; | | | | | | &check; | | &check; | &check; |
| `std::unordered_map` | &check; | &check; | &check; | &check; | &check; | &check; | | | | &check; | | &check; | &check; |
| `std::unordered_multimap` | &check; | &check; | &check; | &check; | | | | | | &check; | | &check; | &check; |

:::
:::version{std="C++20"}

| Container | `size()` | `empty()` | `begin()`, `end()` | `[]` | `front()` | `back()` |
| --- | :-: | :-: | :-: | :-: | :-: | :-: |
| `std::span` | &check; | &check; | &check; | &check; | &check; | &check; |

:::
:::version{std="C++23"}

| Container | `size()` | `empty()` | `clear()` | `begin()`, `end()` | `[]` | `at()` | `insert()`, `erase()` | `find()` | `count()` |
| --- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| `std::flat_set`, `std::flat_multiset` | &check; | &check; | &check; | &check; | | | &check; | &check; | &check; |
| `std::flat_map` | &check; | &check; | &check; | &check; | &check; | &check; | &check; | &check; | &check; |
| `std::flat_multimap` | &check; | &check; | &check; | &check; | | | &check; | &check; | &check; |
| `std::mdspan` | &check; | &check; | | | &check; | | | | |

:::
:::version{std="C++26"}

| Container | `size()` | `empty()` | `clear()` | `begin()`, `end()` | `[]` | `at()` | `front()` | `back()` | `push_back()` | `pop_back()` | `insert()`, `erase()` |
| --- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| `std::inplace_vector` | &check; | &check; | &check; | &check; | &check; | &check; | &check; | &check; | &check; | &check; | &check; |
| `std::hive` | &check; | &check; | &check; | &check; | | | | | | | &check; |

:::

### Time Complexity

The tables below show the time complexity of container operations.

:::version{std="C++98"}

| Container | Random access | Find | Insert/remove at front | Insert/remove at back | Insert/remove elsewhere |
| --- | :-: | :-: | :-: | :-: | :-: |
| `std::vector` | O(1) | O(n) | O(n) | O(1) amortised | O(n) |
| `std::deque` | O(1) | O(n) | O(1) | O(1) | O(n) |
| `std::list` | | O(n) | O(1) | O(1) | O(1) |
| `std::string` | O(1) | O(n) | O(n) | O(1) amortised | O(n) |
| `std::set`, `std::map`, `std::multiset`, `std::multimap` | | O(log n) | | | O(log n) |
| `std::stack` | | | | O(1) | |
| `std::queue` | | | O(1) | O(1) | |
| `std::priority_queue` | | | | | O(log n) |

:::
:::version{std="C++11"}

| Container | Random access | Find | Insert/remove at front | Insert/remove elsewhere |
| --- | :-: | :-: | :-: | :-: |
| `std::array` | O(1) | O(n) | | |
| `std::forward_list` | | O(n) | O(1) | O(1) |
| `std::unordered_set`, `std::unordered_map`, `std::unordered_multiset`, `std::unordered_multimap` | | O(1) average | | O(1) average |

:::
:::version{std="C++20"}

| Container | Random access | Find |
| --- | :-: | :-: |
| `std::span` | O(1) | O(n) |

:::
:::version{std="C++23"}

| Container | Random access | Find | Insert/remove |
| --- | :-: | :-: | :-: |
| `std::flat_set`, `std::flat_map`, `std::flat_multiset`, `std::flat_multimap` | | O(log n) | O(n) |
| `std::mdspan` | O(1) | | |

:::
:::version{std="C++26"}

| Container | Random access | Find | Insert/remove at back | Insert/remove elsewhere |
| --- | :-: | :-: | :-: | :-: |
| `std::inplace_vector` | O(1) | O(n) | O(1) | O(n) |
| `std::hive` | | O(n) | | O(1) |

:::

## References

- [cppreference: containers library](https://en.cppreference.com/cpp/container)

## Related

- [vector](/collection/vector)
- [array](/collection/array)
- [set](/collection/set)
- [map](/collection/map)
- [iterator](/collection/iterator)
- [algorithm](/collection/algorithm)
