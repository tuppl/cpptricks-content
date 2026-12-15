---
title: String Stream
description: Read from and write to strings with streams.
language: cpp
difficulty: beginner
tags: [stream, io]
requires: [stream, string]
example: |
  #include <sstream>
  std::ostringstream ss;
  ss << "x = " << 42;
  ss.str();  // "x = 42"
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++98"}

A string stream reads from and writes to a `std::string`. It is available from the `sstream` header. There are three different kinds of string streams:
- `std::ostringstream` writes to a string.
- `std::istringstream` reads from a string.
- `std::stringstream` does both.

`std::ostringstream` builds a string with `<<`, and `str()` returns the result as `std::string`:
```cpp
#include <sstream>

std::ostringstream ss;
ss << "x = " << 42 << ", y = " << 3.5;
ss.str();  // "x = 42, y = 3.5"
```

`std::istringstream` parses values from a string with `>>`:
```cpp
std::istringstream ss("the quick brown fox");
std::string word;
while (ss >> word) {
  std::cout << word << "\n";
}
```

A string stream can be reused by emptying its string with `str("")` and clearing its state with `clear()`, which resets flags such as end of input:
```cpp
ss.str("");
ss.clear();
```

> [!NOTE]
> From C++11 onwards, `std::to_string()`, `std::stoi()` and `std::stod()` convert between numbers and strings more directly than a string stream.

:::

## References

- [cppreference: std::basic_stringstream](https://en.cppreference.com/cpp/io/basic_stringstream)
- [cppreference: std::basic_istringstream](https://en.cppreference.com/cpp/io/basic_istringstream)
- [cppreference: std::basic_ostringstream](https://en.cppreference.com/cpp/io/basic_ostringstream)

## Related

- [stream](/collection/stream)
- [string](/collection/string)
- [getline](/collection/getline)
