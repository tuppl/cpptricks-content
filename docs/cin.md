---
title: Character Input
description: Read from standard input using I/O streams.
language: cpp
difficulty: beginner
tags: [stream, io]
requires: [stream]
example: |
  #include <iostream>
  std::cin >> var;
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++98"}

`std::cin` reads user input from standard input. It is a type-safe alternative to C's `scanf` and is available from the `iostream` header. Values are read from `std::cin` with the extraction operator (`>>`):
```cpp
#include <iostream>

int var;
std::cin >> var;
```

Reads can be chained. `>>` skips leading whitespace and reads the next token, so values can be separated by spaces, tabs or newlines:
```cpp
int var1, var2, var3;
std::cin >> var1 >> var2 >> var3;
// Input: 1 2 3    (works)
// Input: 1\n2\n3  (also works)
```

`std::cin >> var` returns the stream, which converts to `false` when the read fails, such as at the end of input or when the input doesn't match the type. This makes it usable as a loop condition:
```cpp
int var;
while (std::cin >> var) {
  std::cout << var << "\n";
}
```

Values of different types are read in the order they appear in the input:
```cpp
int var;
char ch;
float num;

std::cin >> var >> ch >> num;
// Input: 10 a 3.14  (works)
// Input: 10a3.14    (also works)
```

> [!NOTE]
> `>>` doesn't need whitespace between values of different types. It stops at the first character that doesn't fit the target type, so in `10a3.14`, `10` stops at `a`, `a` fills the `char`, and `3.14` is read as a `float`.

`>>` stops at whitespace, reading into a `std::string` reads one word:
```cpp
std::string word;
std::cin >> word;              // hello world -> "hello"
```

[`std::getline`](/collection/getline) reads a whole line:
```cpp
std::string line;
std::getline(std::cin, line);  // hello world -> "hello world"
```

:::

## References

- [cppreference: std::cin](https://en.cppreference.com/cpp/io/cin)
- [cppreference: operator>>](https://en.cppreference.com/cpp/io/basic_istream/operator_gtgt2)

## Related

- [stream](/collection/stream)
- [getline](/collection/getline)
- [string stream](/collection/string-stream)
- [character output](/collection/cout)
