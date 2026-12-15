---
title: Map
description: Sorted collection of key-value pairs with unique keys.
language: cpp
difficulty: beginner
tags: [stl, data structure]
requires: [container, pair]
example: |
  #include <map>
  std::map<std::string, int> ages;
  ages["Alice"] = 30;
  ages["Alice"];  // 30
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++98"}

`std::map` stores key-value pairs sorted by key, where each key is unique. The elements are stored in a balanced binary search tree (usually a red-black tree), so inserting, finding and removing a key have O(log n) time complexity. The key and value types are given as template arguments. It is available from the `map` header:
```cpp
#include <map>

std::map<std::string, int> ages;
```

`[]` accesses the value for a key. If the key doesn't exist, it is inserted with a value-initialised value:
```cpp
ages["Alice"] = 30;
ages["Bob"] = 25;
ages["Carol"];  // Inserts "Carol" with 0.
ages.size();    // 3
```

`find()` returns an iterator to a pair of key and value, or `end()` if the key doesn't exist:
```cpp std="C++98"
std::map<std::string, int>::iterator it = ages.find("Alice");
if (it != ages.end()) {
  it->first;   // "Alice"
  it->second;  // 30
}
```
```cpp std="C++11"
auto it = ages.find("Alice");
if (it != ages.end()) {
  it->first;   // "Alice"
  it->second;  // 30
}
```

The key can't be modified through an iterator, since changing the key can break the sorted order:
```cpp
it->first = "Alicia";  // ERROR.
it->second = 31;       // OK.
```

`count()` returns 1 if the key exists and 0 otherwise:
```cpp
ages.count("Alice");  // 1
ages.count("Dave");   // 0
```

:::
:::version{std="C++20"}

`contains()` is a clearer way to check whether a key exists:
```cpp
ages.contains("Alice");  // true
ages.contains("Dave");   // false
```

:::
:::version{std="C++98"}

`insert()` adds a pair but does not overwrite an existing key:
```cpp std="C++98"
ages.insert(std::make_pair("Dave", 40));
ages.insert(std::make_pair("Alice", 99));  // Ignored.
ages["Alice"];                             // 30
```
```cpp std="C++11"
ages.insert({"Dave", 40});
ages.insert({"Alice", 99});  // Ignored.
ages["Alice"];               // 30
```

Keys are removed with `erase()`:
```cpp
ages.erase("Bob");
ages.count("Bob");  // 0
```

:::
:::version{std="C++11"}

A map can be initialised with a list of key-value pairs:
```cpp
std::map<std::string, int> ages = {{"Alice", 30}, {"Bob", 25}};
```

`at()` accesses the value for a key but throws an exception instead of inserting when the key doesn't exist:
```cpp
ages.at("Alice");  // 30
ages.at("Dave");   // Throws std::out_of_range.
```

Maps work with range-based for loops and are always iterated in key order:
```cpp std="C++11"
for (const auto& p : ages) {
  std::cout << p.first << ": " << p.second << "\n";
}
```
```cpp std="C++17"
for (const auto& [name, age] : ages) {
  std::cout << name << ": " << age << "\n";
}
```

:::
:::version{std="C++98"}

### Multimap

`std::multimap` is a sorted map that allows duplicate keys. It is also available from the `map` header. It has no `[]`, since a key can have several values, so key-value pairs are added with `insert()`:
```cpp std="C++98"
std::multimap<std::string, int> scores;
scores.insert(std::make_pair("Alice", 90));
scores.insert(std::make_pair("Alice", 85));
scores.insert(std::make_pair("Bob", 70));
scores.count("Alice");  // 2
```
```cpp std="C++11"
std::multimap<std::string, int> scores = {
  {"Alice", 90},
  {"Alice", 85},
  {"Bob", 70}
};
scores.count("Alice");  // 2
```

`equal_range()` returns a pair of iterators covering every value for a key:
```cpp std="C++98"
typedef std::multimap<std::string, int>::iterator Iter;
std::pair<Iter, Iter> range = scores.equal_range("Alice");
for (Iter it = range.first; it != range.second; ++it) {
  std::cout << it->second << "\n";  // 90, then 85
}
```
```cpp std="C++17"
auto [first, last] = scores.equal_range("Alice");
for (auto it = first; it != last; ++it) {
  std::cout << it->second << "\n";  // 90, then 85
}
```
```cpp std="C++20"
auto [first, last] = scores.equal_range("Alice");
for (const auto& [name, score] : std::ranges::subrange(first, last)) {
  std::cout << score << "\n";  // 90, then 85
}
```

:::
:::version{std="C++11"}

### Unordered Map

`std::unordered_map` stores key-value pairs with unique keys in a hash table. Finding, inserting and removing take O(1) time on average, but the key-value pairs are in no particular order. It is available from the `unordered_map` header:
```cpp
#include <unordered_map>

std::unordered_map<std::string, int> ages = {{"Alice", 30}, {"Bob", 25}};
ages["Carol"] = 35;
ages.count("Alice");  // 1
```

It has the same `[]`, `at()`, `insert()`, `find()`, `count()` and `erase()` methods as `std::map`.

> [!NOTE]
> Use an unordered map when lookups need to be fast and order does not matter. The key type needs a hash function, which built-in types and `std::string` already have through `std::hash`.

### Unordered Multimap

`std::unordered_multimap` is an unordered map that allows duplicate keys. It is also available from the `unordered_map` header:
```cpp
std::unordered_multimap<std::string, int> scores = {{"Alice", 90}, {"Alice", 85}};
scores.count("Alice");  // 2
```

:::
:::version{std="C++23"}

### Flat Map

`std::flat_map` stores key-value pairs with unique keys in two sequence containers (`std::vector` by default), one for keys kept in sorted order and one for values. It is available from the `flat_map` header:
```cpp
#include <flat_map>

std::flat_map<std::string, int> ages = {{"Bob", 25}, {"Alice", 30}};
ages["Carol"] = 35;
ages.contains("Alice");  // true
```

Finding a key uses binary search, which takes O(log n) time. Iterating is faster than `std::map` because the keys and values are contiguous in memory, but inserting and erasing take O(n) time since later elements have to shift.

> [!NOTE]
> Use a flat map when keys are rarely inserted or erased but often looked up, when keys need to be sorted, or use less memory than `std::map`.

### Flat Multimap

`std::flat_multimap` is a flat map that allows duplicate keys. It is also available from the `flat_map` header:
```cpp
std::flat_multimap<std::string, int> scores = {{"Alice", 90}, {"Alice", 85}};
scores.count("Alice");  // 2
```

:::

## References

- [cppreference: std::map](https://en.cppreference.com/cpp/container/map)
- [cppreference: std::multimap](https://en.cppreference.com/cpp/container/multimap)
- [cppreference: std::unordered_map](https://en.cppreference.com/cpp/container/unordered_map)
- [cppreference: std::unordered_multimap](https://en.cppreference.com/cpp/container/unordered_multimap)
- [cppreference: std::flat_map](https://en.cppreference.com/cpp/container/flat_map)
- [cppreference: std::flat_multimap](https://en.cppreference.com/cpp/container/flat_multimap)

## Related

- [container](/collection/container)
- [set](/collection/set)
- [pair](/collection/pair)
- [structured binding](/collection/structured-binding)
- [range-based for loop](/collection/range-based-for-loop)
