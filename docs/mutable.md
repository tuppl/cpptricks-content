---
title: Mutable
description: A member variable that can be modified in a const method.
language: cpp
difficulty: intermediate
tags: [class]
requires: [const-method]
example: |
  struct Foo {
    void bar() const { calls++; }  // OK.
    mutable int calls;
  };
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++98"}

Member variables marked `mutable` can be modified in a [const method](/collection/const-method) or `const` object:
```cpp
class Circle {
public:
  explicit Circle(double r) : radius(r), cached(false), cached_area(0) {}

  double area() const {
    if (!cached) {
      cached_area = 3.14 * radius * radius;  // OK, cached_area is mutable.
      cached = true;
    }
    return cached_area;
  }

private:
  double radius;
  mutable bool cached;
  mutable double cached_area;
};

const Circle c(2);
c.area();  // 12.56, calculated.
c.area();  // 12.56, from the cache.
```

> [!NOTE]
> Use `mutable` for members that don't affect the object's observable state, e.g. a cache or mutex.

`mutable` can't be used on `const`, `static` or reference members:
```cpp
struct S {
  mutable const int a;   // ERROR.
  mutable static int b;  // ERROR.
  mutable int& c;        // ERROR.
};
```

:::

## References

- [cppreference: cv type qualifiers](https://en.cppreference.com/cpp/language/cv)

## Related

- [const method](/collection/const-method)
- [const variable](/collection/const-variable)
- [const cast](/collection/const-cast)
