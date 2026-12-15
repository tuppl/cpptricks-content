---
title: File Stream
description: Read from and write to files with streams.
language: cpp
difficulty: beginner
tags: [stream, io]
requires: [stream]
example: |
  #include <fstream>
  std::ofstream out("out.txt");
  out << "hello\n";
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++98"}

A file stream reads from and writes to a file. It is available from the `fstream` header. There are three different kinds of file streams:
- `std::ofstream` writes to a file.
- `std::ifstream` reads from a file.
- `std::fstream` does both.

`std::ofstream` writes to a file with `<<`, and `close()` closes the stream:
```cpp
#include <fstream>

std::ofstream out("scores.txt");
out << "Alice 30\n";
out << "Bob 25\n";
out.close();
```

> [!NOTE]
> The file is also closed automatically when the object goes out of scope.

`std::ifstream` parses values from an existing file with `>>`. Converting the stream to `bool` checks whether the file opened:
```cpp
std::ifstream in("scores.txt");

if (!in) {
  std::cerr << "Could not open scores.txt.\n";
}

std::string word;
while (in >> word) {
  std::cout << word << "\n";
}
```

### Flags

`std::ofstream` creates the file when it opens it, or empties it if it already exists. To keep the existing file content, pass `std::ios::app` to append to the file:
```cpp
std::ofstream log("log.txt", std::ios::app);
log << "Started.\n";
```

The flags that can be passed are:
- `std::ios::in`: open for reading.
- `std::ios::out`: open for writing.
- `std::ios::app`: append every write to the end.
- `std::ios::ate`: start at the end, but allow seeking.
- `std::ios::trunc`: empty the file on open.
- `std::ios::binary`: no newline translation.

Multiple flags can be combined with `|`:
```cpp
std::fstream file("data.bin", std::ios::in | std::ios::out | std::ios::binary);
```

:::
:::version{std="C++11"}

File streams can be opened with a `std::string`. Before C++11, the filename had to be a `const char*`, so `c_str()` was needed:
```cpp
std::string filename = "scores.txt";
std::ifstream a(filename);          // C++11.
std::ifstream b(filename.c_str());  // C++98.
```

:::

## References

- [cppreference: std::basic_fstream](https://en.cppreference.com/cpp/io/basic_fstream)
- [cppreference: std::basic_ifstream](https://en.cppreference.com/cpp/io/basic_ifstream)
- [cppreference: std::basic_ofstream](https://en.cppreference.com/cpp/io/basic_ofstream)

## Related

- [stream](/collection/stream)
- [getline](/collection/getline)
- [string stream](/collection/string-stream)
