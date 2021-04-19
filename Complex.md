
Adds an alias for the standard library `std::complex` class, and integrates it with the glm library.
All the added functions follow the conventions established by `glm::quat` quaternion class.

Provides functions to compute dot products, calculate the length of complex numbers, normalize complex numbers, calculate the conjugate, the inverse, angle, exponential, square root, log and power.

---

```cpp
template<typename T> 
T glm::dot(const glm::tcomplex<T>& lh, const glm::tcomplex<T>& rh) noexcept
```
Computes the dot product between the two complex numbers, interpreting them as 2d vectors.

---

```cpp
template<typename T>
T glm::dot(const glm::tcomplex<T>& lh, const glm::vec<2, T>& rh) noexcept
```
Computes the dot product between a complex number and a 2d vector.

---

```cpp
template<typename T>
T glm::dot(const glm::vec<2, T>& lh, const glm::tcomplex<T>& rh) noexcept
```
Computes the dot product between a complex number and a 2d vector.

---

```cpp
template<typename T>
T glm::length(const glm::tcomplex<T>& value) noexcept
```
Computes the length of the complex number, interpreting it as a 2d vector.

---

```cpp
template<typename T>
T glm::length2(const glm::tcomplex<T>& value) noexcept
```
Computes the squared length of the complex number, interpreting it as a 2d vector.

---

```cpp
template<typename T>
glm::tcomplex<T> glm::normalize(const glm::tcomplex<T>& value) noexcept
```
Normalizes the length of the complex number.

---

```cpp
template<typename T>
glm::tvec2<T> vec2_cast(const glm::tcomplex<T>& value) noexcept
```
Casts the complex number into a 2d vector.

---

```cpp
template<typename T>
glm::tmat2x2<T> glm::mat2_cast(const glm::tcomplex<T>& value) noexcept
```
Casts the complex number into a 2x2 matrix, interpreting the complex number as a 2d rotation.

---

```cpp
template<typename T>
glm::tmat3x3<T> glm::mat3_cast(const glm::tcomplex<T>& value) noexcept
```

---
