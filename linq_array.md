# `array<_Ty>`

|||
|---:|:---|
|Namespace|[`linq::`](linq)|
|Header|`linq.h`|
|Parent|`std::vector<_Ty>`|

## Defined Types
|Type|Description|
|-:|:-|
|[`conversion<_Ret>`](#conversion)|Delegate used for transforming the provided data into a new state which is returned by the call.|
|[`conditional`](#conditional)|Delegate for applying conditions on the provided item and returning a bool result.|
|[`comparison<_Ty2>`](#comparison)|Delegate for comparing two items and returning a bool result.|
|[`merger<_Ty2,_Ret>`](#merger)|Delegate that is expected to merge two items into a new item which is then returned by the call.|

## Methods
|Method|Description|
|-:|:-|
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

### Conversion
Delegate used for transforming the provided data into a new state which is returned by the call.

|||
|-:|:-|
|Name|`array<_Ty>::conversion<_Ret>`|
|Type|`::std::function<_Ret(const _Ty&)>`|
|Form|`_Ret function(const _Ty &item)`|

[Back to defined types](#defined-types)

---
<br>

### Conditional
Delegate for applying conditions on the provided item and returning a bool result.

|||
|-:|:-|
|Name|`array<_Ty>::conditional`|
|Type|`::std::function<bool(const _Ty&)>`|
|Form|`bool function(const _Ty &item)`|

[Back to defined types](#defined-types)

---
<br>

### Comparison
Delegate for comparing two items and returning a bool result.

|||
|-:|:-|
|Name|`array<_Ty>::comparison<_Ty2>`|
|Type|`::std::function<bool(const _Ty&, const _Ty2&)>`|
|Form|`bool function(const _Ty &left, const _Ty2 &right)`|

[Back to defined types](#defined-types)

---
<br>

### Merger
Delegate that is expected to merge two items into a new item which is then returned by the call.

|||
|-:|:-|
|Name|`array<_Ty>::merger<_Ty2, _Ret>`|
|Type|`::std::function<_Ret(const _Ty&, const _Ty2&)>`|
|Form|`_Ret function(const _Ty &left, const _Ty2 &right)`|

[Back to defined types](#defined-types)

<br>

---
---

<br>

### Select
Performs an item selection which is expected to transform the data in some way and return a new array.
```c++
template<class _Ret>
inline linq::array<_Ret> select(const conversion<_Ret> &selector) const;

template<class _Ret>
void select(const conversion<_Ret> &selector, array<_Ret> &result) const;
```
**Returns** The new array of transformed items.

|Param|Type|Description|
|-:|:-:|-|
|`selector`|`array<_Ty>::conversion<_Ret>`|The predicate function to be used for transforming each element.|
|`result` (optional)|`array<_Ret>`|A reference to an array to be filled with the resulting elements.|
<br>

|See Also|
|:-|
|[`SELECT(1)`](macros#select)|

[Back to methods](#methods)

---
<br>

### Where
Performs a conditional for filtering the list and returns a new list containing those filtered items.
```c++
array<_Ty> where(const conditional &condition) const;
```
**Returns** The new list of filtered items.

|Param|Type|Description|
|-:|:-:|-|
|`condition`|`array<_Ty>::conditional`|The lambda which determines if an item is to be added to the new list.|
<br>

|See Also|
|:-|
|[`WHERE`](macros#where)|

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

|Param|Type|Description|
|-:|:-:|-|
|`pred`|`_Pr`|Predicate used to determine if the left element should go before the right.|
<br>

|See Also|
|:-|
|[`ORDERBY(1)`](macros#orderby)|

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
**Returns** New array of merged or paired items

|Param|Type|Description|
|-:|:-:|-|
|`arr`|`array<_Ret>`|Array to be joined with this one.|
|`merge` (optional)|`array<_Ty>::merger<_Ty2,_Ret>`|Lambda that performs the merge.|
|`on`|`array<_Ty>::comparison<_Ty2>`|Conditional lambda that determines if two elements should be paired.|
<br>

|See Also|
|:-|
|[`PAIR_JOIN(1)`](macros#pair-join)|
|[`MERGE_JOIN(1)`](macros#merge-join)|

[Back to methods](#methods)

---
<br>

### First
Searches the array for the first item which satisfies the provided condition.
```c++
_Ty first(const conditional &condition) const;
```
**Returns** The first item found which satisfies the condition; otherwise an error is thrown.

**Throws** `std::logic_error` if no items satisfy the condition.

|Param|Type|Description|
|-:|:-:|-|
|`condition`|`linq::conditional`|Conditional lambda to be satisfied.|
<br>

|See Also|
|:-|
|[`FIRST`](macros#first)|

[Back to methods](#methods)

---
<br>

### First or Default
Searches the array for the first item which satisfies the provided condition. Returns the provided `defaultValue` if the condition is never satisfied.
```c++
inline _Ty first_or_default(_Ty defaultValue, const conditional &condition) const;
```
**Returns** The first item found which satisfies the condition; otherwise the provided `defaultValue`.

|Param|Type|Description|
|-:|:-:|-|
|`defaultValue`|`_Ty`|Default value to be returned if no items satisfy the condition.|
|`condition`|`array<_Ty>::conditional`|Condition to be satisfied.|
<br>

|See Also|
|:-|
|[`FIRST_OR_DEFAULT`](macros#first-or-default)|

[Back to methods](#methods)

---
<br>

### Last
Searches the array for the last item which satisfies the provided condition.
```c++
_Ty last(const conditional &condition) const;
```
**Returns** The last item found which satisfies the condition; otherwise an error is thrown.

**Throws** `std::logic_error` if no items satisfy the condition.

|Param|Type|Description|
|-:|:-:|-|
|`condition`|`array<_Ty>::conditional`|Condition to be satisfied|
<br>

|See Also|
|:-|
|[`LAST`](macros#last)|

[Back to methods](#methods)

---
<br>

### Last or Default
Searches the array for the last item which satisfies the provided condition. Returns the provided `defaultValue` if the condition is never satisfied.
```c++
_Ty last_or_default(_Ty defaultValue, const conditional &condition) const;
```
**Returns** The last item found which satisfies the condition; otherwise the provided `defaultValue`.

|Param|Type|Description|
|-:|:-:|-|
|`defaultValue`|`_Ty`|Default value to be returned if no items satisfy the condition.|
|`condition`|`array<_Ty>::conditional`|Condition to be satisfied.|
<br>

|See Also|
|:-|
|[`LAST_OR_DEFAULT`](macros#last-or-default)|

[Back to methods](#methods)