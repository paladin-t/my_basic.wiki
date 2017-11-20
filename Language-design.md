I initially created MY-BASIC for the purpose of an internal scripting using, my requirement was quite simple at the beginning. I implemented the first version following along retro BASIC with a compact subset of current syntax. Beyond my expectation, it grows more than just an internal tool since time passed. Sometimes people have asked me: hey, can you add this or that feature, sometimes I ask similar questions to myself. I'd been designing them inside my mind until summer 2015 from version 1.2 on when I began to implement most of the advanced features.

I'd write something about the established language design, and some candidate future plan, since it could give a good overview about this dialect for readers and users. Moreover, the topic about language design itself is full of fun. This page is a glance to the MY-BASIC language design, which could be a particular start point for you to get more details about the language.

There are several important consideration which depend on the language design when we were doing technology selection on programming languages for a kick-starting project: the writability and readability of code. We'd say a language is sufficiently writable if we could write code by intuition without redundant thinking; and if we won't take much time to remove ambiguity when reading code, then we'd say it's sufficiently readable. I've made a very compact syntax for MY-BASIC when I initially created it; after that I was always conservative of advanced features to try to keep the orthogonality of different parts in the language, as well as the monolithic harmony. In this language, I hope different programmer could code with a uniform set of underlying programming primitives in similar ways, thus it makes no ambiguity for readers. Sufficient writability and readability bring maintainability, that's important, particularly for a scripting language which often comes without static type checking nor writing assistance of an IDE.

**Data types**

This is almost the most important basis one over other topics such as programming paradigms which I'll talk about later. We use different data types as primitives of programming, which affects flexibility when finding modeling of solutions. Imagine or still remember the pain when programming with early BASIC with array as the only complex data structure? I wish I could do it better with MY-BASIC if I was born decades earlier.

At the very beginning, MY-BASIC had only been implemented with simple value types, such as `int`, `real`, `string`, `usertype`, `array`; but until now it contains some more value types as `nil`, `type`, `unknown`, and some referenced types: [`list`, `dict`](https://github.com/paladin-t/my_basic/wiki/Collection-manipulation), [`prototype`](https://github.com/paladin-t/my_basic/wiki/Using-prototype-based-class), [`lambda`](https://github.com/paladin-t/my_basic/wiki/Lambda-abstraction), [`referenced usertype`](https://github.com/paladin-t/my_basic/wiki/Using-usertype-values), note that `list iterator` and `dict iterator` are implemented as value types too.

`int` and `real` are defined as `int` and `float` in C by default, and they are [redefinable](https://github.com/paladin-t/my_basic/wiki/Redefining-int_t-and-real_t). MY-BASIC will do essential implicit conversion between `int` and `real`, not only from `int` to `real`, but also `real` to `int` if an expression with `real` parts resulted a number without fractional part. So programmers can use number without paying attention to detail precisions. MY-BASIC use `int` instead of dedicated `bool` to represent `boolean`, by which `zero`, `nil` mean `false` and `non-zero`, etc. mean `true`.

Variables in MY-BASIC don't have types, but values do. Therefore a variable can hold any type of value. You could naturally assign a value to a variable without distinguishing among data types. The disadvantage is that it might be difficult to tell the type of a value in a long program, due to we could only guess the possibility according to the naming and context.

A chunk of code may deal with an exclusive count of data types very often, for this situation, the maintainability depends on well naming and necessary documentary, note the different data types refer to some difference among `prototype`, `referenced usertype`, etc. Different `prototypes` are differed by a dynamically distribution mechanism, as duck-typing. Moreover it's possible to process different referenced usertypes with same code in MY-BASIC, this functionality fits [operator overriding](https://github.com/paladin-t/my_basic/wiki/Overriding-operators) and [function overriding](https://github.com/paladin-t/my_basic/wiki/Overriding-functions). You may also apply `.` (dot accessor) to `referenced usertype`. MY-BASIC also supplies complete type distinguishment to differ with broad types including `prototype`, `referenced usertype` and other built-in types.

MY-BASIC also offers an ability to [use iterators](https://github.com/paladin-t/my_basic/wiki/Using-iterators) uniformly, for built-in `list`, `dict`, `class` and `referenced usertype`.

**Programming paradigms**

MY-BASIC is a hybrid dynamic language with a few different programming paradigms. [Prototype-based programming](https://github.com/paladin-t/my_basic/wiki/Using-prototype-based-class) OOP and [functional programming](https://github.com/paladin-t/my_basic/wiki/Lambda-abstraction) were introduced to MY-BASIC, besides retro procedural paradigm.

Unlike the fake prototype in early JavaScript, or the simulated prototype in Lua, a `prototype` in MY-BASIC is exactly a prototype. With supports of prototype chain, cloning and reflection. But it doesn't support mixin or extended prototype for the moment. It's possible to apply collection functions to `prototype` to use the language in a uniformity way.

There are quite some differences between functional programming and imperative programming. Some classic imperative languages evolved with functional ability during the early years of the 21st century. Functional programming could solve two problems elegantly comparing with imperative programming. The first is it's hard to write asynchronous and concurrent code, because of human brain works in a synchronous and linear way, it cannot turn into a multi-core processor when writing asynchronous and concurrent code. On the other hand, it's hard to debug concurrent code, because breaking is inconsistent with concurrency, and the execution order is unpredictable and hard to reproduce. Since functional programming could pend procedure for lazy execution, thus we are able to write asynchronous code with a synchronous mind flow. Functions in a pure functional programming language take no side effect. MY-BASIC doesn't support immutable constant, since it's not supposed to be a pure functional language; programmers could still borrow functional concepts to reduce or avoid side effect for functions. MY-BASIC provided guarantee for doing these things with the support of lambda and closure.

Whatever, I never thought I can't code without advanced features, I just use them when I do need them. A scripting language would be proper to be a declarative programming language, which is very far from as a complex language as C++. Procedural could solve most of the cases, and that's much plain and directly. Sometimes we do solving problems by writing code; sometimes we do this by finding properer ways to avoid writing code. In either case, it's important that the problem drives the solution and coding for solving, not the opposite way.

**Keywords**

The number of keywords has a great influence to both writability and readability. For instance Lua obsesses the orthogonality, and skimps for more keywords. The advantage is the syntax is quite simple, it's possible to make even a large scale of features with few concepts; but the lacking in keywords becomes a burden for reading, you could barely tell what does an `end` symbol match; it doesn't worth to pay readability for writability. Similarly, `table` is the only complex data type in Lua, which could be iterated with several different ways. Although the only one type reduced the number of keywords and the complexity of implementation, but it also reduced the writability. A programmer have to unnecessarily learn details about `table` implementation to write correct code. Oppositely, it's definitely not a good idea to make too many keywords, it would be a hell of writability and readability; who wants unmaintainable one-off code with that kind of language. MY-BASIC has a corresponding end notation for every chunk beginning, for example, `NEXT` matches `FOR`, `ENDDEF` matches `DEF`, `ENDCLASS` matches `CLASS`, etc. There's no risk of reading backward. The differences among `array`, `list`, `dict`, `prototype` in MY-BASIC are obvious, it won't be hard to choose one of them for a programmer. That is just the (MY-)BASIC style.

**Miscellaneous**

For addition, MY-BASIC offers some other grammar make convenience. For example multi-line comment comes as following:

~~~~~~~~~~bas
'[
...
']
~~~~~~~~~~

The code between `'[` and `']` won't be executed. The first line becomes `''[` if you add another `'`, which is a legal single line comment, and the last line `']` is a legal single line comment too. It is possible to quickly uncomment those lines. Which is neat for debugging.

It's possible to split arguments to multi-lines of a function or routine with brackets. And you don't need to add any symbol to concatenate lines. As following:

~~~~~~~~~~bas
func
(
	arg0,
	arg1,
	arg2
)
~~~~~~~~~~

**Future plan**

I plan to develop MY-BASIC following several aspects: syntax, monolithic dynamic, concurrency, error handling, extended libraries. I couldn't guarantee to make no changes to the plan; but I'll try to keep users focusing when writing and reading code in future versions.

Since Jan. 2017:

1. Making a stable release distribution of version 1.2 **WIP**
2. Rewriting a new kernel as version 2.0, keeping the API compatibility as possible at the same time. Changing the interpretation mode to a way of bytecode compiler plus VM runtime

Since Aug. 2016:

1. <u>Splitting a single statement into multi-lines</u> [**DONE**](https://github.com/paladin-t/my_basic/commit/4079cfd7d1c0897bd59aabcdc0285a378b934d78)
2. <u>Unifying accessing methods to `list`, `dict`, `class`, `referenced usertype`. Applying `.` (dot accessor) to `referenced usertype`</u> [**DONE**](https://github.com/paladin-t/my_basic/commit/1af1ecb5f1bfa92d523b773654c5b3b1be4d02c9)
3. Adding constructor and destructor to `class` **TBD**
4. Adding concurrency support at two levels, the first one is coroutine, the second is other concurrent paradigms, such as thread, working queue or actor, both will be done in an extended library [**WIP**](https://github.com/my-basic/basic8/)
5. <u>Adding structured exception handling</u> [**DONE**](https://github.com/paladin-t/my_basic/wiki/Structured-exception-handling)
6. <u>Adding a lightweight code editor</u> [**DONE**](https://github.com/my-basic/code_editor_unity/)
7. There are also a lot of extended library in plan, including without limitation the zip, file, network, text processing, database, encryption, date and time, pattern matching, GUI, threading; and some other enhancement for game development, including assets management, resource management, rendering, scene management, AI, behaviour patterns, etc. My goal is to make MY-BASIC an integrated application/game development kit, with an IDE [**WIP**](https://github.com/my-basic/basic8/)

Sometimes we need a lightweight and flexible language, sometimes we need a ready to hand language to solve problems immediately. MY-BASIC will keep the compaction and simplification of the kernel for the first purpose; for the second, an extension library should help users dedicating to specific domains conveniently, and inherit the simple style from the kernel.
