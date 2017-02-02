There are quite few buildin types in MY-BASIC. It’s easy to use usertype in MY-BASIC. It can accept data whatever the type is you give it.

MY-BASIC doesn’t care what the usertype is; it just holds a usertype value at a variable or an array element. Note `MB_SIMPLE_ARRAY` macro must be disabled when you wish to store usertype in arrayes.

**Simple usertype**

Simple usertype is a value type that means MY-BASIC simply copy a value to another, but don't take care about disposing of values. A simple usertype is tagged with `MB_DT_USERTYPE`.

There are only two essential interfaces to get or set a simple usertype: `mb_pop_usertype` and `mb_push_usertype`; and these interfaces CANNOT be used for referenced usertype. You can push a `void*` to an interpreter and pop a value as `void*` as well. For the usage, you might need to encapsulate and decapsulate data yourself.

If you'd like to assign a value bigger than `sizeof(void*)`, you need to do the follow steps:

1. Redefine `typedef unsigned char mb_val_bytes_t[...];` in `my_basic.h` to enlarge the type
2. Copy a value to `mb_value_t.value.bytes` to assign it

**Referenced usertype**

A referenced usertype is tagged with `MB_DT_USERTYPE_REF`. MY-BASIC uses Reference Counting and GC to manage a referenced usertype value. You can use `mb_make_ref_value` to pass any `void*` pointer to initialize a referenced usertype.

For instance I'll show how to use an integer pointer referenced usertype. It requires a few functions to get a referenced usertype work:

~~~~~~~~~~c
static void _unref(struct mb_interpreter_t* s, void* d) {
	int* p = (int*)d;

	mb_assert(s);

	free(p);
}

static void* _clone(struct mb_interpreter_t* s, void* d) {
	int* p = (int*)d;
	int* q = (int*)malloc(sizeof(int));

	mb_assert(s);

	*q = *p;

	return q;
}

static unsigned int _hash(struct mb_interpreter_t* s, void* d) {
	int* p = (int*)d;

	mb_assert(s);

	return (unsigned)*p;
}

static int _cmp(struct mb_interpreter_t* s, void* l, void* r) {
	int* p = (int*)l;
	int* q = (int*)r;

	mb_assert(s);

	return *p - *q;
}

static int _fmt(struct mb_interpreter_t* s, void* d, char* b, unsigned z) {
	int result = 0;
	int* p = (int*)d;

	mb_assert(s);

	result = snprintf(b, z, "%d", *p) + 1;

	return result;
}
~~~~~~~~~~

And a `_make_ref_int` function which returns a referenced integer:

~~~~~~~~~~c
static int _make_ref_int(struct mb_interpreter_t* s, void** l) {
	int result = MB_FUNC_OK;

	mb_assert(s && l);

	mb_check(mb_attempt_open_bracket(s, l));

	mb_check(mb_attempt_close_bracket(s, l));

	{
		mb_value_t ret;
		int* p = (int*)malloc(sizeof(int));
		*p = 123;
		mb_make_ref_value(s, p, &ret, _unref, _clone, _hash, _cmp, _fmt);
		mb_check(mb_push_value(s, l, ret));
	}

	return result;
}
~~~~~~~~~~

It uses the `_unref` to release the actual usertype, `_clone` to duplicate it when cloning to another collections, etc. `_hash`, `_cmp`, `_fmt` are optional to do hash and comparison for collections, to serialize in the `PRINT` statement, respectively.

Then here's a function that uses the integer pointer:

~~~~~~~~~~bas
static int _use_ref_int(struct mb_interpreter_t* s, void** l) {
	int result = MB_FUNC_OK;

	mb_assert(s && l);

	mb_check(mb_attempt_open_bracket(s, l));

	{
		int* p = 0;
		mb_value_t arg;
		mb_make_nil(arg);
		mb_check(mb_pop_value(s, l, &arg));
		mb_check(mb_get_ref_value(s, l, arg, (void**)&p));

		printf("%d\n", *p);

		mb_check(mb_unref_value(s, l, arg));
	}

	mb_check(mb_attempt_close_bracket(s, l));

	return result;
}
~~~~~~~~~~

Don't forget to call `mb_unref_value` to decrease the reference count after using a referenced usertype every time, because `mb_pop_value` increases the reference count.

You can test it in script:

~~~~~~~~~~bas
i = make_ref_int()
use_ref_int(i)
~~~~~~~~~~
