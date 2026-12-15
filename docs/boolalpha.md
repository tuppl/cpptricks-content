---
title: Boolalpha
description: Print booleans as "true"/"false" strings instead of the default 1/0.
language: cpp
difficulty: beginner
tags: [stream, io]
requires: [iomanip]
example: |
  std::cout << std::boolalpha
    << true << "\n"
    << false << "\n";
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++98"}

`std::boolalpha` is an I/O manipulator that prints `bool` values as `true` and `false` strings instead of the usual `1` and `0`. `std::noboolalpha` turns it off:
```cpp
std::cout << std::boolalpha;
std::cout << true << "\n";
std::cout << false << "\n";
std::cout << std::noboolalpha;
std::cout << true << "\n";
```
```
true
false
1
```

:::

## References

- [cppreference: boolalpha](https://en.cppreference.com/cpp/io/manip/boolalpha)

## Related

- [I/O manipulators](/collection/iomanip)
- [character output](/collection/cout)
- [character input](/collection/cin)
- [stream](/collection/stream)
