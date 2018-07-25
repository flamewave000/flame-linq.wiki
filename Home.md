# flame-linq
.Net style Language Integrated Query library for C++14

This library adds the `linq::array` type which extends from the `std::vector`. I know purests do not like people extending the standard library components. This was just the simplest way to do it without having to essentially "reinvent the wheel" for the low level data management. As a note, there may be some efficiency gain by redoing that low level memory work, but for now it was not necessary.

The array class contains various manipulation methods which may either mutate the current `linq::array`, or create a new array, copying any pertinent values into it. The use of `const` denotes which methods do not mutate the current `linq::array`, but rather create a new one as a result.

There are also a series of macros which have been created to partner with the `linq::array` functionality. These are optional and are turned off by default. Take a look at the Macro section for more information.

_Note: Because `linq::array` inherits `std::vector`, it naturally assumes those iterator features and can be subsequently used within the for-each loop:\
`for(auto elem : <linq::array>) { }`_

- [linq::](linq)
    - [linq::core::](linq_core)
        - [linq::core::less](linq_core_less)
        - [linq::core::more](linq_core_more)
        - [linq::core::merge_pair&lt;_Left,_Right&gt;](linq_core_merge_pair)
    - [linq::array&lt;_Ty&gt;](linq_array)
- [LINQ Macros](macros)
- [Examples](Examples)
- [Change Log](ChangeLog)