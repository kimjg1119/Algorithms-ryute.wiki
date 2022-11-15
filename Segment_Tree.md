- Location: `Data_structure/Segment_Tree/segment_tree.hpp`

# Segment Tree

## Definition

```cpp
template<class T, class F> struct segment_tree
```

- `class T`: A type of element.
- `class F`: A type of monoid operation. It guarantees to call with adjacent elements.

_Note: Please use `decltype` to define a type of function. Refer to the example._

## Constructor

```cpp
segment_tree(int n, F TT, T T_id)
```

- `int n`: the size of the vector.
- `F TT`: A monoid operation.
- `T T_id`: The identity element of the monoid operation.

Time Complexity: $O(n)$

---

```cpp
segment_tree(int n, T init, F TT, T T_id)
```

- `int n`: the size of the vector.
- `T init`: The initial value of each element.
- `F TT`: A monoid operation.
- `T T_id`: The identity element of the monoid operation.

Time Complexity: $O(n)$

---

```cpp
segment_tree(const vector<T> &v, F TT, T T_id)
```

- `const vector<T> &v`: The initial vector.
- `F TT`: A monoid operation.
- `T T_id`: The identity element of the monoid operation.

Time Complexity: $O(n)$

## Methods

### Refresh

```cpp
void refresh(int i)
```

- `int i`: The index of the node to be updated.

Time Complexity: $O(1)$

_Note: Please do not call this function directly as possible._

### Update

```cpp
void set(int p, T x)
```

- `int p`: The index of the element to be set.
- `T x`: The value to be set.

Time Complexity: $O(\log n)$

---

```cpp
void update(int p, T x)
```

- `int p`: The index of the element to be updated.
- `T x`: The value to be updated. It applies the monoid operation with the original value and `x`.

Time Complexity: $O(\log n)$

### Query

```cpp
T query(int p) const
```

- `int p`: The index of the element to be queried.

Time Complexity: $O(1)$

---

```cpp
T query(int l, int r) const
```

- `int l`: The left index of the range to be queried.
- `int r`: The right index of the range to be queried.

Time Complexity: $O(\log n)$

Returns the result of the monoid operation applied to the range $[l, r)$. **Note that the right index is exclusive.**

---

```cpp
T query_all() const
```

Time Complexity: $O(1)$

Returns the value of the root node.

### Binary Search

```cpp
int max_pref(int l, auto pred) const
```

- `int l`: The left index.
- `auto pred`: A predicate function. It returns `true` if the value satisfies the condition.

Time Complexity: $O(\log n)$

Assume `pred(sum[l, r))` is monotonic as T, T, ... T, F, F, ..., F. This function returns the maximum r such that `pred(sum[l, r))` is true.

```cpp
int min_suff(int r, auto pred) const
```

- `int r`: The right index.
- `auto pred`: A predicate function. It returns `true` if the value satisfies the condition.

Time Complexity: $O(\log n)$

Assume `pred(sum[l, r))` is monotonic as F, F, ... F, T, T, ..., T. This function returns the minimum l such that `pred(sum[l, r))` is true.

## Debug

```cpp
output_stream &operator<<(output_stream &out, const segment_tree<T, F> &seg)
```

Print the segment tree.

## Example

[BOJ 2042](http://boj.kr/bbefe92b83404565b44f0186c5ec3634)
