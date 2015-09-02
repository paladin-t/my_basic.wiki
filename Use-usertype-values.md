MY-BASIC build-in types are quite few. It’s easy to use usertype in MY-BASIC. It can accept whatever type you give it.

MY-BASIC doesn’t care what the usertype is; it just holds a usertype value at a variable or an array element. Note `MB_SIMPLE_ARRAY` macro must be disabled when you wish to store usertype in arrayes.

There are only two essential interfaces to get or set a usertype: `mb_pop_usertype` and `mb_push_usertype`. You can push a `void*` to an interpreter and pop a value as `void*` as well. For the usage, you might need to encapsulate and decapsulate data yourself.
