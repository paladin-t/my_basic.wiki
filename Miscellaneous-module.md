This is a demonstration about how to implement miscellaneous module with MY-BASIC.

Add implementation functions. A `IIF` statement as below:

	static int _iif(struct mb_interpreter_t* s, void** l) {
		int result = MB_FUNC_OK;
		mb_value_t arg;
		mb_value_t st;
		mb_value_t sf;
		bool_t cond = false;

		mb_assert(s && l);

		mb_check(mb_attempt_open_bracket(s, l));

		mb_check(mb_pop_value(s, l, &arg));
		mb_check(mb_pop_value(s, l, &st));
		mb_check(mb_pop_value(s, l, &sf));

		mb_check(mb_attempt_close_bracket(s, l));

		switch(arg.type) {
		case MB_DT_NIL:
			break;
		case MB_DT_INT:
			cond = !!arg.value.integer;
			break;
		default:
			cond = true;
			break;
		}

		if(cond) {
			mb_check(mb_push_value(s, l, st));
		} else {
			mb_check(mb_push_value(s, l, sf));
		}

		return result;
	}

Register it:

	mb_register_func(bas, "IIF", _iif);

See the script usage below.

`IIF` statement:

    print iif(true, "succeed", "fail");
    print iif(false, "fail", "succeed");
    print iif(nil, "fail", "succeed");
    print iif(0, "fail", "succeed");
    print iif(1, "succeed", "fail");
    print iif(0.1, "succeed", "fail");
    print iif("", "succeed", "fail");
