MY-BASIC allows meta operator overriding for a referenced usertype. Assuming we got a referenced usertype defined as follow:

~~~~~~~~~~c
typedef struct _foo_t {
	int test;
} _foo_t;
~~~~~~~~~~

And associated functions:

~~~~~~~~~~c
static void _dtor_func(struct mb_interpreter_t* s, void* f) {
	mb_assert(s);

	free(f);
}

static void* _clone_func(struct mb_interpreter_t* s, void* f) {
	_foo_t* ret = (_foo_t*)malloc(sizeof(_foo_t));
	_foo_t* foo = (_foo_t*)f;

	mb_assert(s);

	ret->test = foo->test;

	return ret;
}
~~~~~~~~~~

Now let's define an add operator (+) function which accepts a `_foo_t` and an integer then calculates a sum:

~~~~~~~~~~c
static int _add(struct mb_interpreter_t* s, void** l, mb_value_t* left, mb_value_t* right, mb_value_t* ret) {
	int result = MB_FUNC_OK;
	_foo_t* foo = 0;
	int_t i = 0;

	mb_check(mb_get_ref_value(s, l, *left, (void**)(&foo)));
	i = right->value.integer;

	mb_make_int(*ret, foo->test + i);

	return result;
}
~~~~~~~~~~

We also need a script interface to make it possible to create a `_foo_t` from script:

~~~~~~~~~~c
static int foo(struct mb_interpreter_t* s, void** l) {
	int result = MB_FUNC_OK;
	int_t i = 0;
	_foo_t* f = 0;
	mb_value_t out;

	mb_assert(s && l);

	mb_check(mb_attempt_open_bracket(s, l));

	mb_check(mb_pop_int(s, l, &i));

	mb_check(mb_attempt_close_bracket(s, l));

	f = (_foo_t*)malloc(sizeof(_foo_t));
	f->test = i;
	mb_make_nil(out);
	mb_check(mb_make_ref_value(s, f, &out, _dtor_func, _clone_func, 0, 0, 0)); /* Make a referenced usertype */
	mb_check(mb_override_value(s, l, out, MB_MF_ADD, _add));                   /* Override the + operator */

	mb_check(mb_push_value(s, l, out));

	return result;
}
~~~~~~~~~~

Don't forget to register it:

~~~~~~~~~~c
mb_reg_fun(bas, foo);
~~~~~~~~~~

After all these work done, it's able to apply the + operator to a `_foo_t` and an integer in MY-BASIC:

~~~~~~~~~~bas
f = foo(100)
t = f + 1
print t;
~~~~~~~~~~
