---
title: Volatile
description: Declare a variable whose value can change outside the normal program flow.
language: cpp
difficulty: intermediate
tags: [type]
requires: [const-variable]
example: |
  volatile int reg;
  int a = reg;
  int b = reg;  // b may differ from a.
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++98"}

A variable declared with the `volatile` qualifier is not optimised by the compiler, such that every read and write to a `volatile` variable is kept:
```cpp
volatile int reg;
reg = 1;      // Write kept.
reg = 2;      // Write kept.
int a = reg;  // Read kept.
int b = reg;  // Read kept, b may differ from a.
```

Without `volatile`, the compiler may remove the first assignment and reuse the first read:
```cpp
int reg;
reg = 2;      // reg = 1 removed.
int a = reg;
int b = a;    // reg is not read again.
```

`volatile` is useful when a value can change outside the normal program flow, e.g. in a signal handler or memory-mapped hardware register, so every read must fetch the current value. `volatile` does not make variables thread-safe - use `std::atomic` to share a variable between threads.

:::
:::version{std="C++20"}

`++` and `--` on a `volatile` variable are deprecated, since each does a separate read and write:
```cpp
volatile int count = 0;
++count;            // Deprecated.
count = count + 1;  // OK.
```

:::
:::version{std="C++98"}

### Removing the Volatile Qualifier

[`const_cast`](/collection/const-cast) can remove a `volatile` qualifier from a pointer or reference:
```cpp
int x = 1;
volatile int* p = &x;          // OK, adds volatile.
*p = 2;                        // x is 2.

int* q = p;                    // ERROR.
int* r = const_cast<int*>(p);  // OK, removes volatile.
*r = 3;                        // x is 3.
```

Accessing the object after removing `volatile` is undefined behaviour if the object was declared `volatile`:
```cpp
volatile int v = 1;
int* p = const_cast<int*>(&v);  // OK.
int y = *p;                     // Undefined behaviour.
```

### Volatile Methods

Methods can be marked `volatile`, which makes the member variables `volatile` inside the method. Only `volatile` methods can be called on `volatile` objects:
```cpp
class Device {
public:
  int read() volatile { return value; }
  int peek() { return value; }

private:
  int value;
};

volatile Device d;
d.read();  // OK.
d.peek();  // ERROR.
```

:::

## References

- [cppreference: cv type qualifiers](https://en.cppreference.com/cpp/language/cv)

## Related

- [const variable](/collection/const-variable)
- [const cast](/collection/const-cast)
- [mutable](/collection/mutable)
