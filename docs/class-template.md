---
title: Class Template
description: Generic class that can work with many types.
language: cpp
difficulty: beginner
tags: [template, class]
requires: [template, class]
example: |
  template <typename T>
  struct Box { T value; };

  Box<int> a;
  Box<std::string> b;
authors:
  - name: Dan
    github: dennuguyen
---

> [!NOTE]
> See [template](/collection/template) for template parameters.

:::version{std="C++98"}

A class template is a pattern for a class where some types are left as parameters. The `template` line is written directly above or on the same line as the class declaration:
```cpp
template <typename T>
class Box {
public:
  Box(const T& v) : value(v) {}
  T get() const { return value; }
private:
  T value;
};

Box<int> a(5);
Box<std::string> b("hello");
a.get();  // 5
b.get();  // "hello"
```

The compiler generates a separate class for each set of template arguments it is used with. In the above example, there are two generated classes: `Box<int>` and `Box<std::string>`.

:::

### Member Functions

:::version{std="C++98"}

Methods defined outside the class need the template parameter list again, and the class name is written with its parameters:
```cpp
template <typename T>
class Box {
public:
  T get() const;
private:
  T value;
};

template <typename T>
T Box<T>::get() const {
  return value;
}
```

A method can have its own template parameters. Defined outside the class, it needs both template lines:
```cpp
template <typename T>
class Box {
public:
  Box(const T& v) : value(v) {}
  template <typename U>
  Box<U> convert() const;
private:
  T value;
};

template <typename T>
template <typename U>
Box<U> Box<T>::convert() const {
  return Box<U>(static_cast<U>(value));
}
```

:::

### Inheritance

:::version{std="C++98"}

Members inherited from a base class that depends on a template parameter, like `Base<T>`, need `this->` or the base class name:
```cpp
template <typename T>
struct Base {
  T x;
};

template <typename T>
struct Derived : Base<T> {
  T get() const { return x; }         // ERROR, x not found.
  T get2() const { return this->x; }  // OK.
};
```

:::

## References

- [cppreference: class template](https://en.cppreference.com/cpp/language/class_template)
- [cppreference: template parameters](https://en.cppreference.com/cpp/language/template_parameters)

## Related

- [template](/collection/template)
- [function template](/collection/function-template)
- [type alias](/collection/type-alias)
- [dependent name](/collection/dependent-name)
- [template specialisation](/collection/template-specialisation)
- [class template argument deduction](/collection/ctad)
