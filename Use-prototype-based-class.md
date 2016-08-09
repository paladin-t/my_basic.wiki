MY-BASIC supports [prototype-based](https://en.wikipedia.org/wiki/Prototype-based_programming) programming paradigm which is a kind of OOP (Object-Oriented Programming) paradigm. When we mention "class instance" or "prototype" in MY-BASIC, we mean the same thing. This programming paradigm can also be known as _prototypal_, _prototype-oriented_, _classless_, or _instance-based_ programming. Use a pair of `CLASS/ENDCLASS` statements to define a class (a prototype object). Use `VAR` to declare a member variable in a class. It's able to define member function (a.k.a. method) in a prototype with the `DEF/ENDDEF` statements as well. Write another prototype surrounding with a pair of parentheses after a declaration statement to inherit from it (use it as a meta class). Use `NEW` to clone a new instance of a prototype.

See below for example to use a prototype in MY-BASIC:

~~~~~~~~~~bas
class foo
	var a = 1
	def fun(b)
		return a + b
	enddef
endclass

class bar(foo)  ' Use foo as a meta class (inheriting)
	var a = 2
endclass

inst = new(bar) ' Create a new clone of bar
print inst.fun(3);
~~~~~~~~~~

`bar` will simply link `foo` as a meta class. But `inst` will create a new clone of `bar` and keep the meta link from `foo`.

The `GET` statement can be also applied to a class instance to get a member of it. It results the value of a field variable or the routine object of a sub routine:

~~~~~~~~~~bas
print get(foo, "A");   ' Result the value of "A"
print get(foo, "FUN"); ' Result the routine object
~~~~~~~~~~

The `SET` statement can be applied to a class instance to set the value of a member variable:

~~~~~~~~~~bas
set(foo, "A", 42)
print get(foo, "A"); ' Result 42
~~~~~~~~~~
