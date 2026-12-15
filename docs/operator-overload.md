---
title: Operator Overload
description: Define what operators do for a class.
language: cpp
difficulty: beginner
tags: [class, operator]
requires: [class]
example: |
  Point operator+(const Point& a, const Point& b) {
    return Point(a.x + b.x, a.y + b.y);
  }
  Point c = a + b;
authors:
  - name: Dan
    github: dennuguyen
---

:::version{std="C++98"}

Operator overloading defines what an operator does when used with a class. An overloaded operator is a function named `operator` followed by a symbol:
```cpp
class Point {
public:
  Point(double px, double py) : x(px), y(py) {}
  Point operator+(const Point& other) const {
    return Point(x + other.x, y + other.y);
  }
  double x;
  double y;
};

Point a(1, 2);
Point b(3, 4);
Point c = a + b;  // Calls a.operator+(b), so c is (4, 6).
```

An operator can be defined as a member, as a non-member function, or as a non-member `friend` declared inside the class so it can access private fields. The table shows each way an operator can be defined for a class `T`, where `@` is a placeholder for the operator in the operator column:

<table>
  <thead>
    <tr><th>Operator</th><th>Category</th><th>Arity</th><th>Usage</th><th>Possible Definitions</th></tr>
  </thead>
  <tbody>
    <tr><td><code>+</code>, <code>-</code>, <code>*</code>, <code>/</code>, <code>%</code></td><td>Arithmetic</td><td>Binary</td><td><code>a + b</code>, <code>a - b</code>, <code>a * b</code>, <code>a / b</code>, <code>a % b</code></td><td><code>T T::operator@(const T&amp; b) const</code><br><br><code>T operator@(const T&amp; a, const T&amp; b)</code><br><br><code>friend T operator@(const T&amp; a, const T&amp; b)</code></td></tr>
    <tr><td><code>+</code>, <code>-</code></td><td>Arithmetic</td><td>Unary</td><td><code>+a</code>, <code>-a</code></td><td><code>T T::operator@() const</code><br><br><code>T operator@(const T&amp; a)</code><br><br><code>friend T operator@(const T&amp; a)</code></td></tr>
    <tr><td><code>&amp;</code>, <code>|</code>, <code>^</code>, <code>&lt;&lt;</code>, <code>&gt;&gt;</code></td><td>Bitwise</td><td>Binary</td><td><code>a &amp; b</code>, <code>a | b</code>, <code>a ^ b</code>, <code>a &lt;&lt; b</code>, <code>a &gt;&gt; b</code></td><td><code>T T::operator@(const T&amp; b) const</code><br><br><code>T operator@(const T&amp; a, const T&amp; b)</code><br><br><code>friend T operator@(const T&amp; a, const T&amp; b)</code></td></tr>
    <tr><td><code>~</code></td><td>Bitwise</td><td>Unary</td><td><code>~a</code></td><td><code>T T::operator~() const</code><br><br><code>T operator~(const T&amp; a)</code><br><br><code>friend T operator~(const T&amp; a)</code></td></tr>
    <tr><td><code>==</code>, <code>!=</code>, <code>&lt;</code>, <code>&gt;</code>, <code>&lt;=</code>, <code>&gt;=</code></td><td>Comparison</td><td>Binary</td><td><code>a == b</code>, <code>a != b</code>, <code>a &lt; b</code>, <code>a &gt; b</code>, <code>a &lt;= b</code>, <code>a &gt;= b</code></td><td><code>bool T::operator@(const T&amp; b) const</code><br><br><code>bool operator@(const T&amp; a, const T&amp; b)</code><br><br><code>friend bool operator@(const T&amp; a, const T&amp; b)</code></td></tr>
    <tr><td><code>&amp;&amp;</code>, <code>||</code></td><td>Logical</td><td>Binary</td><td><code>a &amp;&amp; b</code>, <code>a || b</code></td><td><code>bool T::operator@(const T&amp; b) const</code><br><br><code>bool operator@(const T&amp; a, const T&amp; b)</code><br><br><code>friend bool operator@(const T&amp; a, const T&amp; b)</code></td></tr>
    <tr><td><code>!</code></td><td>Logical</td><td>Unary</td><td><code>!a</code></td><td><code>bool T::operator!() const</code><br><br><code>bool operator!(const T&amp; a)</code><br><br><code>friend bool operator!(const T&amp; a)</code></td></tr>
    <tr><td><code>&lt;&lt;</code></td><td>I/O</td><td>Binary</td><td><code>os &lt;&lt; a</code></td><td><code>std::ostream&amp; operator&lt;&lt;(std::ostream&amp; os, const T&amp; a)</code><br><br><code>friend std::ostream&amp; operator&lt;&lt;(std::ostream&amp; os, const T&amp; a)</code></td></tr>
    <tr><td><code>&gt;&gt;</code></td><td>I/O</td><td>Binary</td><td><code>is &gt;&gt; a</code></td><td><code>std::istream&amp; operator&gt;&gt;(std::istream&amp; is, T&amp; a)</code><br><br><code>friend std::istream&amp; operator&gt;&gt;(std::istream&amp; is, T&amp; a)</code></td></tr>
    <tr><td><code>=</code></td><td>Assignment</td><td>Binary</td><td><code>a = b</code></td><td><code>T&amp; T::operator=(const T&amp; b)</code></td></tr>
    <tr><td><code>+=</code>, <code>-=</code>, <code>*=</code>, <code>/=</code>, <code>%=</code>, <code>&amp;=</code>, <code>|=</code>, <code>^=</code>, <code>&lt;&lt;=</code>, <code>&gt;&gt;=</code></td><td>Compound assignment</td><td>Binary</td><td><code>a += b</code>, <code>a -= b</code>, <code>a *= b</code>, <code>a /= b</code>, <code>a %= b</code>, <code>a &amp;= b</code>, <code>a |= b</code>, <code>a ^= b</code>, <code>a &lt;&lt;= b</code>, <code>a &gt;&gt;= b</code></td><td><code>T&amp; T::operator@(const T&amp; b)</code><br><br><code>T&amp; operator@(T&amp; a, const T&amp; b)</code><br><br><code>friend T&amp; operator@(T&amp; a, const T&amp; b)</code></td></tr>
    <tr><td><code>++</code>, <code>--</code></td><td>Increment and decrement</td><td>Unary</td><td><code>++a</code>, <code>--a</code></td><td><code>T&amp; T::operator@()</code><br><br><code>T&amp; operator@(T&amp; a)</code><br><br><code>friend T&amp; operator@(T&amp; a)</code></td></tr>
    <tr><td><code>++</code>, <code>--</code></td><td>Increment and decrement</td><td>Unary</td><td><code>a++</code>, <code>a--</code></td><td><code>T T::operator@(int)</code><br><br><code>T operator@(T&amp; a, int)</code><br><br><code>friend T operator@(T&amp; a, int)</code></td></tr>
    <tr><td><code>[]</code></td><td>Subscript</td><td>Binary</td><td><code>a[i]</code></td><td><code>R&amp; T::operator[](std::size_t i)</code><br><br><code>const R&amp; T::operator[](std::size_t i) const</code></td></tr>
    <tr><td><code>()</code></td><td>Function call</td><td>Any</td><td><code>a(x, y)</code></td><td><code>R T::operator()(X x, Y y)</code></td></tr>
    <tr><td><code>-&gt;</code></td><td>Member access</td><td>Unary</td><td><code>a-&gt;m</code></td><td><code>R* T::operator-&gt;()</code></td></tr>
    <tr><td><code>*</code></td><td>Indirection</td><td>Unary</td><td><code>*a</code></td><td><code>R&amp; T::operator*() const</code><br><br><code>R&amp; operator*(const T&amp; a)</code><br><br><code>friend R&amp; operator*(const T&amp; a)</code></td></tr>
    <tr><td><code>-&gt;*</code></td><td>Member access</td><td>Binary</td><td><code>a-&gt;*m</code></td><td><code>R&amp; T::operator-&gt;*(M m)</code><br><br><code>R&amp; operator-&gt;*(const T&amp; a, M m)</code><br><br><code>friend R&amp; operator-&gt;*(const T&amp; a, M m)</code></td></tr>
    <tr><td><code>&amp;</code></td><td>Address-of</td><td>Unary</td><td><code>&amp;a</code></td><td><code>R* T::operator&amp;()</code><br><br><code>R* operator&amp;(T&amp; a)</code><br><br><code>friend R* operator&amp;(T&amp; a)</code></td></tr>
    <tr><td><code>,</code></td><td>Comma</td><td>Binary</td><td><code>a, b</code></td><td><code>R T::operator,(const T&amp; b)</code><br><br><code>R operator,(const T&amp; a, const T&amp; b)</code><br><br><code>friend R operator,(const T&amp; a, const T&amp; b)</code></td></tr>
    <tr><td><code>U</code></td><td>Conversion</td><td>Unary</td><td><code>U u = a</code>, <code>(U)a</code></td><td><code>T::operator U() const</code></td></tr>
    <tr><td><code>new</code>, <code>new[]</code></td><td>Allocation</td><td></td><td><code>new T</code>, <code>new T[n]</code></td><td><code>static void* T::operator new(std::size_t n)</code><br><br><code>static void* T::operator new[](std::size_t n)</code><br><br><code>void* operator new(std::size_t n)</code><br><br><code>void* operator new[](std::size_t n)</code></td></tr>
    <tr><td><code>delete</code>, <code>delete[]</code></td><td>Deallocation</td><td></td><td><code>delete p</code>, <code>delete[] p</code></td><td><code>static void T::operator delete(void* p)</code><br><br><code>static void T::operator delete[](void* p)</code><br><br><code>void operator delete(void* p)</code><br><br><code>void operator delete[](void* p)</code></td></tr>
  </tbody>
</table>

> [!NOTE]
> Overloaded `&&`, `||` and `,` evaluate both operands, so they lose the short-circuiting and ordering of the built-in versions. Avoid overloading them.

:::
:::version{std="C++11"}

<table>
  <thead>
    <tr><th>Operator</th><th>Category</th><th>Arity</th><th>Usage</th><th>Definition</th></tr>
  </thead>
  <tbody>
    <tr><td><code>U</code></td><td>Conversion</td><td>Unary</td><td><code>if (a)</code>, <code>static_cast&lt;U&gt;(a)</code></td><td><code>explicit T::operator U() const</code></td></tr>
    <tr><td><code>""</code></td><td>User-defined literal</td><td></td><td><code>5_km</code></td><td><code>T operator"" _km(unsigned long long n)</code></td></tr>
    <tr><td><code>""</code></td><td>User-defined literal</td><td></td><td><code>1.5_km</code></td><td><code>T operator"" _km(long double n)</code></td></tr>
    <tr><td><code>""</code></td><td>User-defined literal</td><td></td><td><code>"abc"_s</code></td><td><code>T operator"" _s(const char* s, std::size_t n)</code></td></tr>
  </tbody>
</table>

:::
:::version{std="C++20"}

<table>
  <thead>
    <tr><th>Operator</th><th>Category</th><th>Arity</th><th>Usage</th><th>Definition</th></tr>
  </thead>
  <tbody>
    <tr><td><code>==</code>, <code>!=</code></td><td>Comparison</td><td>Binary</td><td><code>a == b</code>, <code>a != b</code></td><td><code>bool T::operator==(const T&amp; b) const = default</code><br><br><code>friend bool operator==(const T&amp; a, const T&amp; b) = default</code></td></tr>
    <tr><td><code>&lt;=&gt;</code>, <code>&lt;</code>, <code>&gt;</code>, <code>&lt;=</code>, <code>&gt;=</code></td><td>Three-way comparison</td><td>Binary</td><td><code>a &lt;=&gt; b</code>, <code>a &lt; b</code>, <code>a &gt; b</code>, <code>a &lt;= b</code>, <code>a &gt;= b</code></td><td><code>auto T::operator&lt;=&gt;(const T&amp; b) const = default</code><br><br><code>friend auto operator&lt;=&gt;(const T&amp; a, const T&amp; b) = default</code><br><br><code>std::strong_ordering T::operator&lt;=&gt;(const T&amp; b) const</code><br><br><code>std::strong_ordering operator&lt;=&gt;(const T&amp; a, const T&amp; b)</code><br><br><code>friend std::strong_ordering operator&lt;=&gt;(const T&amp; a, const T&amp; b)</code></td></tr>
    <tr><td><code>co_await</code></td><td>Coroutine</td><td>Unary</td><td><code>co_await a</code></td><td><code>R T::operator co_await()</code><br><br><code>R operator co_await(T&amp; a)</code><br><br><code>friend R operator co_await(T&amp; a)</code></td></tr>
  </tbody>
</table>

A defaulted `==` compares every field in order, and generates `!=`.

A defaulted `<=>` compares every field field in order and generates `<`, `<=`, `>` and `>=`.

:::
:::version{std="C++23"}

<table>
  <thead>
    <tr><th>Operator</th><th>Category</th><th>Arity</th><th>Usage</th><th>Definition</th></tr>
  </thead>
  <tbody>
    <tr><td><code>[]</code></td><td>Subscript</td><td>Any</td><td><code>a[i, j]</code></td><td><code>R&amp; T::operator[](std::size_t i, std::size_t j)</code></td></tr>
    <tr><td><code>[]</code></td><td>Subscript</td><td>Any</td><td><code>a[i]</code></td><td><code>static R&amp; operator[](std::size_t i)</code></td></tr>
    <tr><td><code>[]</code></td><td>Subscript</td><td>Binary</td><td><code>a[i]</code></td><td><code>template &lt;typename Self&gt; auto&amp; T::operator[](this Self&amp;&amp; self, std::size_t i)</code></td></tr>
    <tr><td><code>()</code></td><td>Function call</td><td>Any</td><td><code>a(x, y)</code></td><td><code>static R operator()(X x, Y y)</code></td></tr>
  </tbody>
</table>

:::

## References

- [cppreference: operator overloading](https://en.cppreference.com/cpp/language/operators)
- [cppreference: default comparisons](https://en.cppreference.com/cpp/language/default_comparisons)

## Related

- [copy assignment](/collection/copy-assignment)
- [move assignment](/collection/move-assignment)
- [functor](/collection/functor)
- [friend](/collection/friend)
- [character output](/collection/cout)
