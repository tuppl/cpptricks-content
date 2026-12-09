---
title: Template
description: Write code once and let the compiler generate it for many types.
language: cpp
difficulty: intermediate
tags: [template]
example: |
  template <typename T>
  T larger(T a, T b) { return a > b ? a : b; }

  template <typename T>
  struct Box { T value; };
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++98"}

A template is a pattern for a function or class where some types or values are left as parameters. The compiler generates a separate function or class for each set of template arguments it is used with. There are two kinds:
- [Function templates](/collection/function-template) generate functions.
- [Class templates](/collection/class-template) generate classes.

The `template` line lists the template parameters and is written directly above the declaration:
```cpp
template <typename T>
T larger(T a, T b) {
  return a > b ? a : b;
}
```

Compilation will fail if the type doesn't support the operations used in the template:
```cpp
struct Point { int x; int y; };

larger(Point(), Point());  // ERROR, Point has no operator>.
```

`typename` and `class` mean the same thing in a template parameter list:
```cpp
template <class T>
T larger(T a, T b);
```

:::

### Type Parameters

:::version{std="C++98"}

A template can have several type parameters:
```cpp
template <typename U, typename V>
struct Pair {
  U x;
  V y;
};

Pair<std::string, int> p = {"age", 30};
```

:::

### Default Arguments

:::version{std="C++98"}

Class template parameters can have default arguments:
```cpp
template <typename T = int>
struct Box {
  T value;
};

Box<> a;        // Box<int>.
Box<double> b;  // Box<double>.
```

:::
:::version{std="C++11"}

Function template parameters can also have default arguments. A default is only used when the argument can't be deduced and isn't given explicitly:
```cpp
template <typename T = int>
T zero() {
  return T();
}

zero();          // T is int, returns 0.
zero<double>();  // T is double, returns 0.0.
```

:::

### Template Template Parameters

:::version{std="C++98"}

A template parameter can itself be a template:
```cpp
template <typename T, template <typename, typename> class Container>
struct Stack {
  Container<T, std::allocator<T> > items;
};

Stack<int, std::vector> a;
Stack<int, std::list> b;
```

:::

### Explicit Instantiation

:::version{std="C++98"}

Explicit instantiation generates a template's code for given arguments in one source file. The definition can then live in that file instead of a header, as long as only those arguments are used:
```cpp
template struct Box<int>;
```

> [!NOTE]
> Templates are usually defined entirely in header files. The compiler needs the full definition wherever the template is used, so it can generate the code for each type.

:::
:::version{std="C++11"}

`extern template` tells the compiler that an instantiation exists in another source file, so it isn't generated again in every file using it, reducing compilation time:
```cpp
extern template struct Box<int>;
```

:::

## References

- [cppreference: templates](https://en.cppreference.com/cpp/language/templates)
- [cppreference: template parameters](https://en.cppreference.com/cpp/language/template_parameters)

## Related

- [function template](/collection/function-template)
- [class template](/collection/class-template)
- [type alias](/collection/type-alias)
- [non-type template parameter](/collection/non-type-template-parameter)
- [dependent name](/collection/dependent-name)
- [variable template](/collection/variable-template)
- [template specialisation](/collection/template-specialisation)
- [class template argument deduction](/collection/ctad)
