---
title: Variable Template
description: A family of variables with different template arguments.
language: cpp
difficulty: intermediate
tags: [template]
requires: [template]
example: |
  template <typename T>
  constexpr T pi = T(3.14159265358979);

  pi<double>;  // 3.14159265358979
  pi<float>;   // 3.14159f
  pi<int>;     // 3
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++14"}

A variable template is a family of variables, which can be instantiated with different template arguments, each holding its own value:
```cpp std="C++11"
template <typename T>
struct Pi {
  static constexpr T value = T(3.14159265358979);
};

Pi<double>::value;  // 3.14159265358979
Pi<float>::value;   // 3.14159f
Pi<int>::value;     // 3
```
```cpp std="C++14"
template <typename T>
constexpr T pi = T(3.14159265358979);

pi<double>;  // 3.14159265358979
pi<float>;   // 3.14159f
pi<int>;     // 3
```

Variable templates don't have to be `constexpr`, so each instantiation can be modified:
```cpp
template <char C>
char hold = C;

hold<'a'> = 'z';
hold<'a'>;  // 'z'
hold<'b'>;  // 'b'
```

Static member variables can be variable templates:
```cpp
struct Limits {
  template <typename T>
  static constexpr T zero = T();
};

Limits::zero<int>;  // 0
```

A variable template can be specialised for specific arguments:
```cpp
template <typename T>
constexpr bool is_number = false;

template <>
constexpr bool is_number<int> = true;

template <>
constexpr bool is_number<double> = true;

is_number<int>;          // true
is_number<std::string>;  // false
```

:::

## References

- [cppreference: variable template](https://en.cppreference.com/cpp/language/variable_template)

## Related

- [template](/collection/template)
- [template specialisation](/collection/template-specialisation)
