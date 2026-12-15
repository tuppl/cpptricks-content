---
title: Resource Acquisition Is Initialisation
description: Scope-bound resource management.
language: cpp
difficulty: intermediate
tags: [class, memory, idiom, scope]
requires: [destructor, new-delete]
example: |
  void read() {
    File f("data.txt");
    parse(f.get());
  }  // ~File() is run and closes the file.
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++98"}

Consider this code, which may throw:
```cpp
{
  std::FILE* f = std::fopen("data.txt", "r");
  parse(f);        // If this throws, the file is never closed.
  std::fclose(f);
}
```

Resource acquisition is initialisation (RAII) is an idiom for scope-bound resource management. A class is used to encapsulate the resource, binding its lifetime to an object. When the object is created, the constructor acquires the resource, and when the object goes out of scope, the destructor releases it.

The following class uses RAII to encapsulate a `std::FILE` handle:
```cpp std="C++98"
class File {
public:
  explicit File(const char* path) : handle(std::fopen(path, "r")) {
    if (!handle) throw std::runtime_error("cannot open file");
  }
  ~File() { std::fclose(handle); }
  std::FILE* get() const { return handle; }

private:
  File(const File&);             // Non-copy-constructible.
  File& operator=(const File&);  // Non-copy-assignable.
  std::FILE* handle;
};
```
```cpp std="C++11"
class File {
public:
  explicit File(const char* path) : handle(std::fopen(path, "r")) {
    if (!handle) throw std::runtime_error("cannot open file");
  }
  File(const File&) = delete;
  File& operator=(const File&) = delete;
  ~File() { std::fclose(handle); }
  std::FILE* get() const { return handle; }

private:
  std::FILE* handle;
};
```

> [!NOTE]
> The copy constructor and assignment operator are disabled so that two copies won't close the same file.

A destructor runs whenever an object goes out of scope, including during stack unwinding after a thrown exception, which makes RAII exception-safe:
```cpp
{
  File f("data.txt");
  parse(f.get());
}  // ~File() runs, which closes the file, even if parse throws.
```

RAII extends to other resources as well such as locks, sockets, and heap allocation.

> [!NOTE]
> Most standard library types use RAII. `std::string` and `std::vector` free their memory, and `std::fstream` closes its file.

:::

## References

- [cppreference: RAII](https://en.cppreference.com/cpp/language/raii)

## Related

- [constructor](/collection/constructor)
- [destructor](/collection/destructor)
- [exception](/collection/exception)
- [smart pointer](/collection/smart-pointer)
- [file stream](/collection/file-stream)
- [deleted function](/collection/deleted-function)
- [rule of three/five/zero](/collection/rule-of-three-five-zero)
