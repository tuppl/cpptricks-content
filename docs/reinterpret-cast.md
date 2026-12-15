---
title: Reinterpret Cast
description: Convert a pointer to another pointer type.
language: cpp
difficulty: intermediate
tags: [type, memory]
requires: [static-cast, pointer]
example: |
  int x = 1;
  unsigned char* bytes = reinterpret_cast<unsigned char*>(&x);
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++98"}

`reinterpret_cast` converts between unrelated pointer types by letting the same address be treated as a different type:
```cpp
float f = 1.0f;
int* b = reinterpret_cast<int*>(&f);
```

The result is implementation-defined. The only guarantee is that casting back to the original type gives the original pointer. Dereferencing the reinterpreted pointer is undefined behaviour, unless the new type is `char*` or `unsigned char*`:
```cpp
*b;  // Undefined behaviour, b is float*.

unsigned char* c = reinterpret_cast<unsigned char*>(&f);
*c;  // OK, reads the first byte.
```

Prefer `static_cast` as it rejects unsafe conversions:
```cpp
float f = 1.0f;
int* a = static_cast<int*>(&f);  // ERROR.
```

`reinterpret_cast` can't remove `const`:
```cpp
const int c = 1;
reinterpret_cast<char*>(&c);  // ERROR, casts away const.
```

:::

## References

- [cppreference: reinterpret_cast](https://en.cppreference.com/cpp/language/reinterpret_cast)

## Related

- [static cast](/collection/static-cast)
- [const cast](/collection/const-cast)
- [dynamic cast](/collection/dynamic-cast)
- [pointer](/collection/pointer)
