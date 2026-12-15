---
title: Character Output
description: Write to standard output using I/O streams.
language: cpp
difficulty: beginner
tags: [stream, io]
requires: [stream]
example: |
  #include <iostream>
  std::cout << var << "\n";
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++98"}

`std::cout` writes to standard output. It is a type-safe alternative to C's `printf` and is available from the `iostream` header. Variables and literals can be printed to `std::cout` using the stream insertion operator (`<<`):
```cpp
#include <iostream>

int var = 123;
std::cout << var;
std::cout << 456;  // 123456
```

Printing can also be chained:
```cpp
std::cout << "nums: " << var << ", " << 456 << "\n";  // nums: 123, 456
```

Classes can be printed if the stream insertion operator has been implemented:
```cpp
class Foo {
public:
  Foo() : var(24) {}
  int var;

  friend std::ostream& operator<<(std::ostream& os, const Foo& obj) {
    os << obj.var;
    return os;
  }
};

Foo obj;
std::cout << obj;
```

`std::endl` prints a new line and flushes the buffer:
```cpp
std::cout << var << std::endl;
```

> [!NOTE]
> Prefer `"\n"` over `std::endl` unless the output must appear immediately. Flushing on every line is slow.

:::

## References

- [cppreference: std::cout](https://en.cppreference.com/cpp/io/cout)
- [cppreference: operator<<](https://en.cppreference.com/cpp/io/basic_ostream/operator_ltlt2)

## Related

- [stream](/collection/stream)
- [character input](/collection/cin)
- [string stream](/collection/string-stream)
- [operator overload](/collection/operator-overload)
