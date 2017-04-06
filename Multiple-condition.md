The language itself only provides conditional execution by `IF` statement. Furthermore, it's possible to implement a `SELECT` routine for multiple condition.

~~~~~~~~~~bas
def select(...)
	l = len(...)
	for i = 0 to l - 1 step 2
		if ... then
			_ = ...
			_()
			return
		else
			_ = ...
		endif
	next
enddef
~~~~~~~~~~

This routine accepts variadic arguments, which come with a sequence of `condtion0`, `invokable0`, `condtion1`, `invokable1`...

~~~~~~~~~~bas
input i
select
(
	i = 1, lambda () (print "One";),
	i = 2, lambda () (print "Two";),
	i >= 3, lambda () (print "Many";)
)
~~~~~~~~~~
