---
title: Stream
description: Read and write sequences of characters with a common interface.
language: cpp
difficulty: beginner
tags: [stream, io]
example: |
  void print(std::ostream& os, int x) {
    os << x << "\n";
  }
  print(std::cout, 1);
  print(std::cerr, 2);
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++98"}

A stream is a sequence of characters that can be read from (input) or written to (output). Output streams use the insertion (`<<`) operator and input streams use the extraction (`>>`) operator. A stream can be connected to the console, a file or a string:
- `std::ostream` is the base class for output streams.
- `std::istream` is the base class for input streams.
- `std::iostream` derives from both.

The stream classes form an inheritance tree:
```mermaid
flowchart TD
  ios_base["std::ios_base"] --> ios["std::ios"]
  ios --> istream["std::istream"]
  ios --> ostream["std::ostream"]
  istream --> ifstream["std::ifstream"]
  istream --> istringstream["std::istringstream"]
  istream --> iostream["std::iostream"]
  ostream --> iostream
  ostream --> ofstream["std::ofstream"]
  ostream --> ostringstream["std::ostringstream"]
  iostream --> fstream["std::fstream"]
  iostream --> stringstream["std::stringstream"]
```

A function that takes a base class reference, such as `std::ostream&`, accepts any stream derived from it:
```cpp
void print(std::ostream& os, int x) {
  os << "x = " << x << "\n";
}

std::ofstream file("out.txt");
std::ostringstream ss;

print(std::cout, 1);  // Prints to the console.
print(file, 2);       // Writes to out.txt.
print(ss, 3);         // Writes to ss.
```

A stream tracks whether an operation failed. When a read fails, the stream sets its fail flag and ignores further reads until the flag is cleared:
```cpp
int x;
std::cin >> x;    // input: abc
std::cin.fail();  // true
std::cin >> x;    // Does nothing.
std::cin.clear();  // Clears the fail flag.
std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');  // Discards the bad input.
```

The state can be checked with these methods:
- `good()` is true when no error has occurred.
- `fail()` is true when an operation failed, such as reading a letter into an `int`.
- `eof()` is true when the end of the input has been reached.
- `bad()` is true when an unrecoverable error occurred, such as a failed disk read.

A stream converts to `bool`, which is the same as `!fail()`, so a read can be used directly as a condition:
```cpp
int x;
if (std::cin >> x) {
  std::cout << "Read " << x << "\n";
}
```

## iostream

The `iostream` header provides four standard streams:
- `std::cout` writes to standard output.
- `std::cin` reads from standard input.
- `std::cerr` writes errors to standard error, without buffering, so messages appear immediately.
- `std::clog` writes logs to standard error, with buffering.

For example:
```cpp
std::cout << "Result: " << 42 << "\n";
std::cerr << "Error: file not found.\n";
```

:::

## References

- [cppreference: input/output library](https://en.cppreference.com/cpp/io)
- [cppreference: std::basic_ios](https://en.cppreference.com/cpp/io/basic_ios)

## Related

- [character output](/collection/cout)
- [character input](/collection/cin)
- [string stream](/collection/string-stream)
- [file stream](/collection/file-stream)
- [iomanip](/collection/iomanip)
