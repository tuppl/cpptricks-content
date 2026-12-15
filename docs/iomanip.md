---
title: I/O Manipulators
description: Format stream output with width, fill, precision, base, and more.
language: cpp
difficulty: beginner
tags: [stream, io]
requires: [cout]
example: |
  #include <iomanip>
  std::cout << std::fixed << std::setprecision(2) << 3.14159;  // 3.14
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++98"}

I/O manipulators change how values are formatted when they are written to a stream. Manipulators that take an argument, such as `std::setw`, are available from the `iomanip` header. No-argument manipulators, such as `std::fixed` and `std::left`, come with `iostream`.

`std::setw()` sets the minimum width of the next value. By default, the value is padded with spaces on the left:
```cpp
std::cout << std::setw(5) << 42 << "|\n";  // "   42|"
```

> [!NOTE]
> `std::setw()` only applies to the next value. Every other manipulator stays in effect until it is changed.

`std::setfill()` changes the padding character:
```cpp
std::cout << std::setfill('0') << std::setw(3) << 7 << "\n";       // 007
std::cout << std::setfill('-') << std::setw(6) << "abc" << "|\n";  // ---abc|
```

`std::left` and `std::right` change which side the value is aligned to:
```cpp
std::cout << std::left << std::setw(5) << 42 << "|\n";   // "42   |"
std::cout << std::right << std::setw(5) << 42 << "|\n";  // "   42|"
```

`std::setprecision()` sets the number of significant digits. With `std::fixed`, it sets the number of decimal places instead:
```cpp
double pi = 3.14159;
std::cout << std::setprecision(3) << pi << "\n";                // 3.14
std::cout << std::fixed << std::setprecision(3) << pi << "\n";  // 3.142
```

`std::hex`, `std::oct` and `std::dec` change the base integers are printed in:
```cpp
std::cout << std::hex << 255 << "\n";  // ff
std::cout << std::oct << 255 << "\n";  // 377
std::cout << std::dec << 255 << "\n";  // 255
```

`std::boolalpha` prints `bool` values as `true` and `false` instead of `1` and `0`:
```cpp
std::cout << true << "\n";                    // 1
std::cout << std::boolalpha << true << "\n";  // true
```

Together, these can print aligned columns:
```cpp
std::cout << std::left << std::setw(8) << "Name" << std::right << std::setw(6) << "Score" << "\n";
std::cout << std::left << std::setw(8) << "Alice" << std::right << std::setw(6) << 30 << "\n";
std::cout << std::left << std::setw(8) << "Bob" << std::right << std::setw(6) << 25 << "\n";
```
```
Name     Score
Alice       30
Bob         25
```

:::

## References

- [cppreference: input/output manipulators](https://en.cppreference.com/cpp/io/manip)

## Related

- [boolalpha](/collection/boolalpha)
- [character input](/collection/cin)
- [character output](/collection/cout)
- [stream](/collection/stream)
