---
title: Const Cast
description: Add or remove const from a pointer or reference.
language: cpp
difficulty: intermediate
tags: [type]
requires: [static-cast, const-variable]
example: |
  const char* msg = "hello";
  legacy_print(const_cast<char*>(msg));
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++98"}

`const_cast` can add a `const` qualifier to a pointer or reference:
```cpp
int var = 123;
int& ref = var;
const int& const_ref = const_cast<const int&>(ref);  // Add const qualifier.
```

`const_cast` can remove a `const` qualifier from a pointer or reference:
```cpp
int var = 123;
const int& ref = var;
int& mut_ref = const_cast<int&>(ref);  // Remove const qualifier.
mut_ref = 42;                          // OK.
```

Modifying the object after removing `const` is undefined behaviour if the object was declared `const`:
```cpp
const int var = 123;  // Object is const.
const int& ref = var;
int& mut_ref = const_cast<int&>(ref);  // Remove const qualifier.
mut_ref = 42;                          // Undefined behaviour.
```

`const_cast` is often used with legacy APIs that are not const-correct:
```cpp
void legacy_print(char* s);  // Doesn't modify s.

const char* msg = "hello";
legacy_print(const_cast<char*>(msg));
```

`const_cast` cannot change the type itself:
```cpp
const_cast<double&>(ref);  // ERROR.
```

:::
:::version{std="C++17"}

`std::as_const` adds `const` without writing out the type:
```cpp
std::string str = "hello";
auto& ref = std::as_const(str);  // const std::string&
```

:::

## References

- [cppreference: const_cast](https://en.cppreference.com/cpp/language/const_cast)
- [cppreference: std::as_const](https://en.cppreference.com/cpp/utility/as_const)

## Related

- [static cast](/collection/static-cast)
- [reinterpret cast](/collection/reinterpret-cast)
- [dynamic cast](/collection/dynamic-cast)
- [const variable](/collection/const-variable)
- [const method](/collection/const-method)
- [mutable](/collection/mutable)
