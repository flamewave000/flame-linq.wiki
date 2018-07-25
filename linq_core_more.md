# `more<_Ty>` | `more<>`

|||
|---:|:---|
|Namespace|[`linq::core::`](linq_core)|
|Header|`linq.h`|


## Methods
|Method|Description|
|-:|:-|
|[`operator()()`](#unspecialized-invoke-operator)|(Unspecialized `more<_Ty>`) Performs a comparison of the two objects to see if the left is lesser than the right.|
|[`operator<_Ty1,_Ty2>()()`](#specialized-invoke-operator)|(Specialized `more<>`) Performs a generic comparison of the two objects to see if the left is lesser than the right.|

<br>

---
---
<br><br><br><br>

### Unspecialized Invoke Operator
Performs a comparison of the two objects to see if the left is lesser than the right.
```c++
constexpr bool operator()(const _Ty& _Left, const _Ty& _Right) const;
```
**Returns** `true` if the `_Left` is lesser than the `_Right`; otherwise `false`.

|Param|Type|Description|
|-:|:-:|-|
|`_Left`|`_Ty`|Left of the lesser comparison.|
|`_Right`|`_Ty`|Right of the lesser comparison.|
<br>

[Back to methods](#methods)

---
<br>

### Specialized Invoke Operator
Performs a generic comparison of the two objects to see if the left is lesser than the right.
```c++
template<class _Ty1, class _Ty2>
constexpr bool operator()(_Ty1&& _Left, _Ty2&& _Right) const;
```
**Returns** `true` if the `_Left` is lesser than the `_Right`; otherwise `false`.

|Param|Type|Description|
|-:|:-:|-|
|`_Left`|`_Ty1`|Left of the lesser comparison.|
|`_Right`|`_Ty2`|Right of the lesser comparison.|
<br>

[Back to methods](#methods)

---