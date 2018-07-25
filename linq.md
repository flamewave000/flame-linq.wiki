# Namespace linq::

|||
|---:|:---|
|Child Namespace|[`linq::core::`](linq_core)|
|Header|`linq.h`|

<br>

## Data Structures

|Type|Description|
|-:|:-|
|[`array<_Ty>`](linq_array)|Extension to the standard std::vector class. Provides specialized query methods for processing lists.|

<br>

## Functions

|Name|Description|
|-:|:-|
|[`from(3)`](#from-function)|Helper function for creating a `linq::array<_Ty>`.|

<br>

## Global Values

|Variable Name|Type|Description|
|-:|:-:|:-|
|`ascending`|`core::less<>`|predicate used for sorting objects in ascending order|
|`descending`|`core::more<>`|predicate used for sorting objects in descending order.|

---
---

<br><br><br><br>

## From Function
Helper function for creating a `linq::array<_Ty>`.

---

### From C-Array
Helper function for converting a `std::vector<_Ty>` to an `linq::array<_Ty>`.
```c++
template<class _Ty>
inline array<_Ty> from(const ::std::vector<_Ty> &vec);
```
**Returns** `array<_Ty>` containing a copy of the elements from the provided `vec`.

|Param|Type|Description|
|-:|:-:|-|
|`vec`|`::std::vector<_Ty>`|The `std::vector<_Ty>` to be converted to a `array<_Ty>`.|

---
<br>

### From Vector
Helper function for converting a C-style array pointer into an `linq::array<_Ty>`.
```c++
template<class _Ty>
inline array<_Ty> from(const _Ty *c_arr, const size_t &count);
```
**Returns** `array<_Ty>` containing a copy of the elements from the provided `c_arr`.

|Param|Type|Description|
|-:|:-:|-|
|`c_arr`|`_Ty*`|The pointer to a C-Style array to be converted to a `array<_Ty>`.|
|`count`|`::std::size_t`|The size of the C-Style array.|

---
<br>

### From Array (only available when `LINQ_USE_MACROS` is defined)
Pass-through function to make things uniform with the `FROM` macro
```c++
template<class _Ty>
inline array<_Ty> from(const array<_Ty> &arr);
```
**Returns** The same provided `arr`.

|Param|Type|Description|
|-:|:-:|-|
|`arr`|`array<_Ty>`|The array to be passed through as a result.|

---