MY-BASIC implements two kinds of advanced collections: `LIST` and `DICT`. It's simple to implement another frequently used `STACK` collection with the prototype-based class support in MY-BASIC.

Create a file named `stack.bas` with following code:

~~~~~~~~~~bas
class node
	var dt = nil
	var link = nil
endclass

class stack
	var top = nil

	def empty()
		return top = nil
	enddef

	def push(d)
		n = new(node)
		n.dt = d

		if top = nil then
			top = n
		else
			n.link = top
			top = n
		endif
	enddef

	def pop()
		if top = nil then
			return nil
		endif

		n = top
		top = top.link

		return n.dt
	enddef
endclass
~~~~~~~~~~

Then write in another file `stack_test.bas`:

~~~~~~~~~~bas
import "stack.bas"

s = new(stack)
s.push(1)
s.push(2)
s.push(3)
while not s.empty()
	print s.pop();
wend
~~~~~~~~~~

Or another way to implement it:

~~~~~~~~~~bas
class node
	var dt = nil
	var link = nil
endclass

class stack
	var top = nil
	var count = 0

	def _len()
		return count
	enddef

	def _push(d)
		n = new(node)
		n.dt = d

		if top = nil then
			top = n
		else
			n.link = top
			top = n
		endif

		count = count + 1
	enddef

	def _pop()
		if top = nil then
			return nil
		endif

		n = top
		top = top.link

		count = count - 1

		return n.dt
	enddef
endclass
~~~~~~~~~~

With the second version, it's possible to apply some built-in functions to these [overridden methods](https://github.com/paladin-t/my_basic/wiki/Overriding-functions) as:

~~~~~~~~~~bas
import "stack.bas"

s = new(stack)
push(s, 1)
push(s, 2)
push(s, 3)
while len(s) <> 0
	print pop(s);
wend
~~~~~~~~~~

Now it's able to reuse the `STACK` utility expediently.

Read the [Using prototype based class](https://github.com/paladin-t/my_basic/wiki/Using-prototype-based-class) page to get information about how to write a class in MY-BASIC.
