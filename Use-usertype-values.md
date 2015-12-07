MY-BASIC build-in types are quite few. It’s easy to use usertype in MY-BASIC. It can accept whatever type you give it.

MY-BASIC doesn’t care what the usertype is; it just holds a usertype value at a variable or an array element. Note `MB_SIMPLE_ARRAY` macro must be disabled when you wish to store usertype in arrayes.

**Simple usertype**

Simple usertype is a value type that means MY-BASIC simply copy a value to another, but don't take care about disposing of values. A simple usertype is tagged with `MB_DT_USERTYPE`.

There are only two essential interfaces to get or set a simple usertype: `mb_pop_usertype` and `mb_push_usertype`. You can push a `void*` to an interpreter and pop a value as `void*` as well. For the usage, you might need to encapsulate and decapsulate data yourself.

If you'd like to assign a value bigger than `sizeof(void*)`, you need to do the follow steps:

1. Redefine `typedef unsigned char mb_val_bytes_t[sizeof(void*)];` in `my_basic.h` to enlarge the type
2. Copy a value to `mb_value_t.value.bytes`

**Referenced usertype**

A referenced usertype is tagged with `MB_DT_USERTYPE_REF`. MY-BASIC uses Reference Counting and GC to manage a referenced usertype value. You can use `mb_make_ref_value` to pass a `void*` pointer to initialize a referenced usertype.
