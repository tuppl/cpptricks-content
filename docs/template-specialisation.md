---
title: Template Specialisation
description: Give a template a different implementation for specific template arguments.
language: cpp
difficulty: intermediate
tags: [template]
requires: [class-template, function-template]
example: |
  template <typename T>
  const char* name(T) { return "unknown"; }

  template <>
  const char* name<int>(int) { return "int"; }
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++98"}

Template specialisation gives a template an alternative implementation for specific template arguments. It can be either:
- full: specifying all the template arguments.
- partial: narrowing the template arguments to a pattern.

> [!NOTE]
> The unspecialised template is called the primary template.

A full specialisation has an empty template parameter list (`template <>`):
```cpp
// Primary template.
template <typename T>
const char* name(T) { return "unknown"; }

// Full specialisation for int.
template <>
const char* name<int>(int) { return "int"; }

name(1.0);  // "unknown"
name(1);    // "int"
```

Class templates can be fully specialised (and can even have different members):
```cpp
// Primary template.
template <typename T>
struct FullBox {
  T value;
};

// Full specialisation for bool.
template <>
struct FullBox<bool> {
  bool is_set() const { return value; }
  bool value;
};

FullBox<bool> b = {true};
b.is_set();  // true
```

A partial specialisation has a non-empty template parameter list (`template <...>`):
```cpp
// Primary template.
template <typename T>
struct PartialBox {
  bool is_pointer() const { return false; }
};

// Partial specialisation for T*.
template <typename T>
struct PartialBox<T*> {
  bool is_pointer() const { return true; }
};

PartialBox<int>().is_pointer();   // false
PartialBox<int*>().is_pointer();  // true
```

> [!NOTE]
> Function templates cannot be partially specialised. Function overloading gives the same effect.

If there are multiple specialisations, the most specialised version is used:
```cpp
// Primary template.
template <typename T>
struct Check {
  static const char* kind() { return "any"; }
};

// Partial specialisation for T*.
template <typename T>
struct Check<T*> {
  static const char* kind() { return "pointer"; }
};

// Full specialisation for int*.
template <>
struct Check<int*> {
  static const char* kind() { return "int pointer"; }
};

Check<int>::kind();    // "any"
Check<char*>::kind();  // "pointer"
Check<int*>::kind();   // "int pointer"
```

:::

## References

- [cppreference: explicit (full) template specialization](https://en.cppreference.com/cpp/language/template_specialization)
- [cppreference: partial template specialization](https://en.cppreference.com/cpp/language/partial_specialization)

## Related

- [template](/collection/template)
- [function template](/collection/function-template)
- [class template](/collection/class-template)
- [function overloading](/collection/function-overloading)
- [variable template](/collection/variable-template)
