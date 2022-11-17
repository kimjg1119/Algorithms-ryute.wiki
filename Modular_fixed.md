- Location: `Numeric/Number_Theory/modular_fixed.hpp`

# Modular (Fixed)

## Definition

```cpp
template<uint _mod> struct modular_fixed_base
```

- `uint _mod`: The modulo.

## Constructor

```cpp
modular_fixed_base()
```

Time Complexity: $O(1)$

---

```cpp
modular_fixed_base(const double &x)
```

- `double x`: The initial value. Rounded.

Time Complexity: $O(1)$

---

```cpp
modular_fixed_base(const long double &x)
```

- `long double x`: The initial value. Rounded.

Time Complexity: $O(1)$

---

```cpp
modular_fixed_base(const T &x)
```

- `T x`: The initial value. Rounded.

Time Complexity: $O(1)$

## Methods

### Basic

```cpp
static constexpr uint mod()
```

Returns the modulo.

Time Complexity: $O(1)$

---

```cpp
template<class T>
static vector<modular_fixed_base> precalc_power(T base, int SZ)
```

- `T base`: The base.
- `int SZ`: The size of the vector.

Returns the vector of $base^i$.

Time Complexity: $O(SZ)$

---

### Number Theory

```cpp
static modular_fixed_base primitive_root()
```

Returns the primitive root.

Time Complexity: $O(\sqrt N)$ (Not sure)

---

```cpp

### Operator

Supports most of the operator used in the competitive programming.

### I/O

Supports `>>` and `<<`.

### Miscellaneous

If `LOCAL` and `_PRINT_AS_FRACTION` are defined, the value is printed as a fraction.
IDK Why this function exists.
```
