# `array<_Ty>`
|||
|---:|:---|
|Namespace|`linq`|
|Header|`linq.h`|
|Parent|`std::vector<_Ty>`|

## Data Types
|Type|Description|
|---|:---|
|||

## Methods
|Method|Description|
|---|:---|
|[`select(2)`](#select)|Performs an item selection which is expected to transform the data in some way and return a new array.|
|[`where(1)`](#where)|Performs a conditional for filtering the list and returns a new list containing those filtered items.|
|[`orderby(1)`](#orderby)|Performs a sort on this list.|
|[`join(2)`](#join)|Performs a join on the current list and the provided list and performs a merge of the paired items.|
|[`first(1)`](#first)|Searches the array for the first item which satisfies the provided condition.|
|[`first_or_default(1)`](#first-or-default)|Searches the array for the first item which satisfies the provided condition. Returns the provided `defaultValue` if the condition is never satisfied.|
|[`last(1)`](#last)|Searches the array for the last item which satisfies the provided condition.|
|[`last_or_default(1)`](#last-or-default)|Searches the array for the last item which satisfies the provided condition. Returns the provided `defaultValue` if the condition is never satisfied.|

---
---

<br><br><br><br>

### Select
Performs an item selection which is expected to transform the data in some way and return a new array.
```c++
template<class _Ret>
inline linq::array<_Ret> select(const conversion<_Ret> &selector) const;

template<class _Ret>
void select(const conversion<_Ret> &selector, array<_Ret> &result) const;
```
**Returns** The new array of transformed items.
|Param|Desscription|
|:---:|:---|
|`selector`|The predicate function to be used for transforming each element.|
|`result` (optional)|A reference to an array to be filled with the resulting elements.|
<br>

|See Also|
|:-|
|[`SELECT(1)`]()|

[Back to methods](#methods)
---
<br>

### Where
Performs a conditional for filtering the list and returns a new list containing those filtered items.
```c++
array<_Ty> where(const conditional &condition) const;
```
**Returns** The new list of filtered items.
|Param|Description|
|:-:|-|
|`condition`|The lambda which determines if an item is to be added to the new list.|
<br>

|See Also|
|:-|
|[`WHERE`]()|

[Back to methods](#methods)

---
<br>

### OrderBy
Performs a sort on this list.
```c++
template<class _Pr>
inline array<_Ty>& orderby(const _Pr &pred);
```
**Returns** A reference to this list (used for chaining calls).
|Param|Description|
|:-:|-|
|`pred`|Predicate used to determine if the left element should go before the right.|
<br>

|See Also|
|:-|
|[`ORDERBY(1)`]()|

[Back to methods](#methods)

---
<br>

### Join
Performs a join on the current list and the provided list and performs a merge of the paired items.

If a merge predicate is not provided, an array of `linq::core::merge_pair` will be returned.
```c++
template<class _Ty2>
inline array<core::merge_pair<_Ty, _Ty2>> join(const array<_Ty2> &arr, const comparison<_Ty2> &on) const;

template<class _Ty2, class _Ret>
array<_Ret> join(const array<_Ty2> &arr, const merger<_Ty2, _Ret> &merge, const comparison<_Ty2> &on) const;
```
**Returns** 
|Param|Description|
|:-:|-|
|`arr`||
|`merge` (optional)||
|`comparison`||
<br>

|See Also|
|:-|
|[`()`]()|

[Back to methods](#methods)

---
<br>

### First
Description
```c++
```
**Returns**
|Param|Description|
|:-:|-|
|||
<br>

|See Also|
|:-|
|[`()`]()|

[Back to methods](#methods)

---
<br>

### First or Default
Description
```c++
```
**Returns**
|Param|Description|
|:-:|-|
|||
<br>

|See Also|
|:-|
|[`()`]()|

[Back to methods](#methods)

---
<br>

### Last
Description
```c++
```
**Returns**
|Param|Description|
|:-:|-|
|||
<br>

|See Also|
|:-|
|[`()`]()|

[Back to methods](#methods)

---
<br>

### Last or Default
Description
```c++
```
**Returns**
|Param|Description|
|:-:|-|
|||
<br>

|See Also|
|:-|
|[`()`]()|

[Back to methods](#methods)