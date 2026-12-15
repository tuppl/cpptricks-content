---
title: Remove-Erase Idiom
description: Remove elements from a container that match a value or condition.
language: cpp
difficulty: beginner
tags: [stl, idiom]
requires: [algorithm, vector]
example: |
  std::vector<int> v = {1, 2, 1, 3};
  v.erase(std::remove(v.begin(), v.end(), 1), v.end());
  v;  // [2, 3]
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++98"}

`std::remove()` does not delete elements from a container but shifts the kept elements forward and leaves the rest with unspecified values (`?`). It returns an iterator to the new logical end:
```cpp std="C++98"
std::vector<int> v;  // [1, 2, 1, 3]
std::vector<int>::iterator end = std::remove(v.begin(), v.end(), 1);
v;         // [2, 3, ?, ?]
v.size();  // 4
end;       // Points to the element after 3.
```
```cpp std="C++11"
std::vector<int> v = {1, 2, 1, 3};
auto end = std::remove(v.begin(), v.end(), 1);
v;         // [2, 3, ?, ?]
v.size();  // 4
end;       // Points to the element after 3.
```

The new logical end iterator can be used with `v.end()` to discard the range of leftover elements:
```cpp
v.erase(end, v.end());
v;         // [2, 3]
v.size();  // 2
```

`std::remove_if()` removes the elements matching a predicate instead of a value:
```cpp
bool is_even(int x) {
  return x % 2 == 0;
}

std::vector<int> v;  // [1, 2, 1, 3]
v.erase(std::remove_if(v.begin(), v.end(), is_even), v.end());
v;  // [1, 1, 3]
```

:::
:::version{std="C++20"}

`std::erase()` and `std::erase_if()` perform the remove-erase idiom in one call and return the number of elements removed:
```cpp
std::vector<int> v = {1, 2, 1, 3};
std::erase(v, 1);                                    // 2
std::erase_if(v, [](int x) { return x % 2 == 0; });  // 1
v;         // [3]
v.size();  // 1
```

:::

## References

- [cppreference: std::remove, std::remove_if](https://en.cppreference.com/cpp/algorithm/remove)
- [cppreference: std::vector::erase](https://en.cppreference.com/cpp/container/vector/erase)
- [cppreference: std::erase](https://en.cppreference.com/cpp/container/vector/erase2)

## Related

- [algorithm](/collection/algorithm)
- [vector](/collection/vector)
- [lambda](/collection/lambda)
