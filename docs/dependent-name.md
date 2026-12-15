---
title: Dependent Name
description: Names inside a template whose meaning depends on a template parameter.
language: cpp
difficulty: intermediate
tags: [template]
requires: [class-template]
example: |
  template <typename T>
  void foo(T obj) {
    obj.value;  // value is a dependent name.
  }
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++98"}

Dependent names are names (types, values, functions) inside a template that depend on a template parameter to be resolved:
```cpp
template <typename T>
void foo() {
  std::vector<T> v;
  v.size();                                         // size() depends on T.
  typename std::vector<T>::size_type i = v.size();  // size_type depends on T.
}

foo<int>();
```

> [!NOTE]
> `typename` is required before a dependent qualified type to indicate the name is a type.

### Dependent Base

A plain name like `data` isn't dependent, so the lookup does not search `Base<T>`. The following example will not compile:
```cpp
template <typename T>
class Base {
protected:
  T data;
};

template <typename T>
class Derived : public Base<T> {
public:
  void foo() {
    std::cout << data << "\n";  // ERROR, data not found.
  }
};
```

The `using` declaration brings `data` into `Derived`'s scope:
```cpp
template <typename T>
class Derived : public Base<T> {
public:
  void foo() {
    std::cout << data << "\n";
  }

protected:
  using Base<T>::data;  // OK.
};
```

Qualifying `data` with `this->` or `Base<T>::` makes it dependent:
```cpp
template <typename T>
class Derived : public Base<T> {
public:
  void foo() {
    std::cout << this->data << "\n";     // OK.
    std::cout << Base<T>::data << "\n";  // OK.
  }
};
```

:::

## References

- [cppreference: dependent names](https://en.cppreference.com/cpp/language/dependent_name)

## Related

- [template](/collection/template)
- [class template](/collection/class-template)
