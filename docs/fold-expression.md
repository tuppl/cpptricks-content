---
title: Fold Expression
description: Apply an operator to every element of a parameter pack.
language: cpp
difficulty: intermediate
tags: [template]
requires: [parameter-pack]
example: |
  template <typename... Args>
  auto sum(Args... args) {
    return (args + ...);
  }

  sum(1, 2, 3);  // 6
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++17"}

A fold expression applies a binary operator to every element of a parameter pack. It is written in parentheses with `...` on one side of the operator:
```cpp
template <typename... Args>
auto sum(Args... args) {
  return (args + ...);
}

sum(1, 2, 3);  // 6, from 1 + (2 + 3).
```

A fold can use any of these 32 binary operators:

| Category | Operators |
| --- | --- |
| Arithmetic | `+` `-` `*` `/` `%` |
| Bitwise | `&` `\|` `^` `<<` `>>` |
| Comparison | `==` `!=` `<` `>` `<=` `>=` |
| Logical | `&&` `\|\|` |
| Assignment | `=` `+=` `-=` `*=` `/=` `%=` `&=` `\|=` `^=` `<<=` `>>=` |
| Other | `,` `.*` `->*` |

> [!WARNING]
> Only `&&`, `||`, and `,` operator can be used on folds without an initial value and empty pack.

There are four kinds of folds. Left and right folds decide the order the elements are grouped in. Binary folds have an initial value whereas unary folds do not. In the following examples, `0` is the initial value and `args` is `1, 2, 3`:

| Fold | Syntax | Expands to |
| --- | --- | --- |
| Unary right | `(args + ...)` | `1 + (2 + 3)` |
| Unary left | `(... + args)` | `(1 + 2) + 3` |
| Binary right | `(args + ... + 0)` | `1 + (2 + (3 + 0))` |
| Binary left | `(0 + ... + args)` | `((0 + 1) + 2) + 3` |

> [!NOTE]
> In binary folds, both operators must be the same.

:::

## References

- [cppreference: fold expressions](https://en.cppreference.com/cpp/language/fold)

## Related

- [variadic template](/collection/variadic-template)
- [parameter pack](/collection/parameter-pack)
- [function template](/collection/function-template)
