# `less<_Ty>` | `less<>`

|||
|---:|:---|
|Namespace|[`linq::core::`](linq_core)|
|Header|`linq.h`|


## Methods
|Method|Description|
|-:|:-|
|[`operator()()`](#unspecialized-invoke-operator)|(Unspecialized `less<_Ty>`) Performs a comparison of the two objects to see if the left is greater than the right.|
|[`operator<_Ty1,_Ty2>()()`](#specialized-invoke-operator)|(Specialized `less<>`) Performs a generic comparison of the two objects to see if the left is greater than the right.|

<br>

---
---
<br><br><br><br>

### Unspecialized Invoke Operator
Performs a comparison of the two objects to see if the left is greater than the right.
```c++
constexpr bool operator()(const _Ty& _Left, const _Ty& _Right) const;
```
**Returns** `true` if the `_Left` is greater than the `_Right`; otherwise `false`.

|Param|Type|Description|
|-:|:-:|-|
|`_Left`|`_Ty`|Left of the greater comparison.|
|`_Right`|`_Ty`|Right of the greater comparison.|
<br>

[Back to methods](#methods)

---
<br>

### Specialized Invoke Operator
Performs a generic comparison of the two objects to see if the left is greater than the right.
```c++
template<class _Ty1, class _Ty2>
constexpr bool operator()(_Ty1&& _Left, _Ty2&& _Right) const;
```
**Returns** `true` if the `_Left` is greater than the `_Right`; otherwise `false`.

|Param|Type|Description|
|-:|:-:|-|
|`_Left`|`_Ty1`|Left of the greater comparison.|
|`_Right`|`_Ty2`|Right of the greater comparison.|
<br>

[Back to methods](#methods)

---