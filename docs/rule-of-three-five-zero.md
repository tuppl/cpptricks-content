---
title: Rule of Three/Five/Zero
description: Guidelines for which special member functions a class should define.
language: cpp
difficulty: beginner
tags: [class, idiom]
example: |
  class Person {
  public:
    std::string name;
    std::vector<int> scores;
  };  // Rule of zero: no special members needed.
authors:
  - name: Dan
    github: dennuguyen
---


A class with a user-defined constructor does not have these special functions (the compiler will skip generating them):
- Destructor.
- Copy constructor.
- Copy assignment.
- Move constructor.
- Move assignment.

:::version{std="C++98"}

Rule of three: if you define any of destructor, copy constructor, or copy assignment; then you almost certainly should define all three.

:::
:::version{std="C++11"}

Rule of five: if you define any of the rule of three or move constructor, or move assignment; then you almost certainly should define all five.

Rule of zero: define none of the five where possible.

:::

## References

- [cppreference: the rule of three/five/zero](https://en.cppreference.com/cpp/language/rule_of_three)

## Related

- [copy constructor](/collection/copy-constructor)
- [copy assignment](/collection/copy-assignment)
- [move constructor](/collection/move-constructor)
- [move assignment](/collection/move-assignment)
- [destructor](/collection/destructor)
- [unique pointer](/collection/unique-pointer)
