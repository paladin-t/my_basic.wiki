MY-BASIC supports [prototype-based](https://en.wikipedia.org/wiki/Prototype-based_programming) programming paradigm which is a style of OOP (Object-Oriented Programming) paradigm. When we mention "class instance" or "prototype" in MY-BASIC, we mean the same thing. This programming paradigm can also be known as _prototypal_, _prototype-oriented_, _classless_, or _instance-based_ programming. Use a pair of `CLASS/ENDCLASS` statements to define a class (a prototype object). Use `VAR` to declare a member variable in a class. Use `NEW` to clone a new instance of a prototype See below for example to use a class in MY-BASIC:

	class foo
		var a = 1
		def fun(b)
			return a + b
		enddef
	endclass

	class bar(foo)  ' use foo as a meta class (inheriting)
		var a = 2
	endclass

	inst = new(bar) ' create a new clone of bar
	print inst.fun(3);

`Bar` will simply link `Foo` as a meta class. But `inst` will create a new clone of `Bar` and keep the `Foo` meta link.

The `GET` statement of the collection lib can be also applied to a class instance to get a member of it. It results the value of a field variable or the routine object of a sub routine:

	print get(foo, "A");   ' result the value of "A"
	print get(foo, "FUN"); ' result the routine object

Note the `GET` statement is only available when the `MB_ENABLE_COLLECTION_LIB` macro is defined. See [Customize macros](https://github.com/paladin-t/my_basic/wiki/Customize-macros) for details.
