---
title: Function Template
description: Generic function that can work with many types.
language: cpp
difficulty: beginner
tags: [template, function]
requires: [template]
example: |
  template <typename T>
  T larger(T a, T b) {
    return a > b ? a : b;
  }

  larger(1, 2);      // 2
  larger(1.5, 0.5);  // 1.5
authors:
  - name: Dan
    github: dennuguyen
---

> [!NOTE]
> See [template](/collection/template) for template parameters.

:::version{std="C++98"}

A function template is a pattern for a function where some types are left as parameters. The `template` line is written directly above or on the same line as the function declaration:
```cpp
template <typename T>
T larger(T a, T b) {
  return a > b ? a : b;
}

larger(1, 2);                                // T is int, returns 2.
larger(1.5, 0.5);                            // T is double, returns 1.5.
larger(std::string("a"), std::string("b"));  // T is std::string, returns "b".
```

The compiler generates a separate function for each set of template arguments it is used with. In the above example, there are three generated functions:
```cpp
int larger(int, int);
double larger(double, double);
std::string larger(std::string, std::string);
```

:::

### Deduction

:::version{std="C++98"}

The compiler deduces `T` from the arguments. Deduction fails if the arguments give different types:
```cpp
larger(1, 2.5);  // ERROR, T can't be both int and double.
```

The template argument can be given explicitly:
```cpp
larger<int>(1, 2.5);  // OK, 2.5 is converted to int.
```

Deduction adjusts the argument's type before matching it:
- A by-value parameter `T` drops top-level `const` and references, and arrays and functions decay to pointers.
- A reference parameter `T&` keeps `const` and doesn't decay arrays.

```cpp
template <typename T> void by_value(T x);
template <typename T> void by_ref(T& x);

const int c = 1;
int arr[3];

by_value(c);    // T is int.
by_ref(c);      // T is const int.
by_value(arr);  // T is int*.
by_ref(arr);    // T is int[3].
```

:::

### Overloading

:::version{std="C++98"}

When a normal function and a template match equally well, the normal function is chosen. Empty angle brackets call the template:
```cpp
int larger(int a, int b);

larger(1, 2);    // Calls the normal function.
larger<>(1, 2);  // Calls the template.
```

:::

### Return Type

:::version{std="C++11"}

A trailing return type can use the parameters to work out the return type:
```cpp
template <typename T, typename U>
auto add(T a, U b) -> decltype(a + b) {
  return a + b;
}

add(1, 2.5);  // 3.5, a double.
```

:::
:::version{std="C++14"}

The return type can be deduced from the `return` statement without the trailing return type:
```cpp
template <typename T, typename U>
auto add(T a, U b) {
  return a + b;
}
```

:::

### Abbreviated Templates

:::version{std="C++20"}

An abbreviated function template uses `auto` for its parameter types instead of a template parameter list. Each `auto` parameter gets its own type:
```cpp
auto add(auto a, auto b) {
  return a + b;
}

add(1, 2);    // 3
add(1, 2.5);  // 3.5
```

:::

## References

- [cppreference: function template](https://en.cppreference.com/cpp/language/function_template)
- [cppreference: template parameters](https://en.cppreference.com/cpp/language/template_parameters)

## Related

- [template](/collection/template)
- [class template](/collection/class-template)
- [function overloading](/collection/function-overloading)
- [auto](/collection/auto)
