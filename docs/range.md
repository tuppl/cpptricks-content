---
title: Range
description: Work with whole containers and compose lazy views.
language: cpp
difficulty: intermediate
tags: [stl]
requires: [algorithm]
example: |
  #include <ranges>
  std::vector<int> v = {1, 2, 3};
  auto odds = v | std::views::filter(is_odd);
  // odds is {1, 3}.
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++20"}

A range is anything with a `begin()` and an `end()`, such as a container. The ranges library builds on this with:
- Range algorithms: take the whole range instead of two iterators.
- Views: change how a range is seen without copying it.

Range algorithms are in the `std::ranges` namespace and the `algorithm` header:
```cpp
#include <algorithm>

std::vector<int> v = {3, 1, 4, 1, 5};
std::ranges::sort(v);      // {1, 1, 3, 4, 5}
std::ranges::count(v, 1);  // 2
std::ranges::find(v, 4);   // Points to 4.
```

Range algorithms also take a projection, which is applied to each element before it is compared. This sorts by a field without writing a comparison lambda:
```cpp
struct Person {
  std::string name;
  int age;
};

std::vector<Person> people = {{"Alice", 30}, {"Bob", 25}};

// {} keeps the default comparison.
std::ranges::sort(people, {}, &Person::age);  // Bob, then Alice.
```

A view is a lightweight range that refers to another range and changes how its elements are seen. Views are in the `std::views` namespace and the `ranges` header:
```cpp
#include <ranges>

std::vector<int> v = {1, 2, 3, 4, 5};
auto is_even = [](int x) { return x % 2 == 0; };
auto evens = v | std::views::filter(is_even);  // 2, 4
```

Views are chained with `|`, and each step is applied in order:
```cpp
auto result = v
  | std::views::filter([](int x) { return x % 2 == 1; })  // 1, 3, 5
  | std::views::transform([](int x) { return x * x; })    // 1, 9, 25
  | std::views::take(2);                                  // 1, 9
```

Other common views:
```cpp
v | std::views::reverse;  // 5, 4, 3, 2, 1
v | std::views::drop(2);  // 3, 4, 5
std::views::iota(1, 4);   // 1, 2, 3
```

> [!NOTE]
> Views are lazy-evaluated. Each element is only computed when the view is iterated.

> [!WARNING]
> Using a view after its range has been destroyed is undefined behaviour.

:::
:::version{std="C++23"}

`std::ranges::to` collects a view into a new container:
```cpp
auto squares = v
  | std::views::transform([](int x) { return x * x; })
  | std::ranges::to<std::vector>();  // std::vector<int> {1, 4, 9, 16, 25}
```

`std::views::enumerate` pairs each element with its index, and `std::views::zip` pairs up elements from several ranges:
```cpp
std::vector<std::string> names = {"Alice", "Bob"};
std::vector<int> ages = {30, 25};

for (const auto& [i, name] : std::views::enumerate(names)) {
  std::cout << i << ": " << name << "\n";  // 0: Alice, 1: Bob
}

for (const auto& [name, age] : std::views::zip(names, ages)) {
  std::cout << name << " is " << age << "\n";  // Alice is 30, Bob is 25
}
```

:::

## References

- [cppreference: ranges library](https://en.cppreference.com/cpp/ranges)
- [cppreference: constrained algorithms](https://en.cppreference.com/cpp/algorithm/ranges)

## Related

- [algorithm](/collection/algorithm)
- [iterator](/collection/iterator)
- [container](/collection/container)
- [lambda](/collection/lambda)
