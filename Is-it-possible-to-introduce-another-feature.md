**Syntax**

*Q: Are you going to implement the `SELECT/CASE` statements?*

*A:* No. The `IF` statement does it very well on multiple condition. And it's also possible to put invokable objects in a `dict` to make a conditional executing table. Or use an alternative [`SELECT`](https://github.com/paladin-t/my_basic/wiki/Multiple-condition) routine.

*Q: Do you have any plan for concurrency?*

*A:* Yes. But I won't add it to this code base, I'm going to implement it in another extension library. Very possible including coroutine and asynchronous IO operations.

*Q: Is it possible to do error/exception handling elegantly?*

*A:* Yes. It supports SEH with a [`TRY` statement](https://github.com/paladin-t/my_basic/wiki/Structured-exception-handling) function.

**Scripting API**

*Q: Is it possible to add more BASIC API?*

*A:* Please read the [More scripting API](https://github.com/paladin-t/my_basic/wiki/More-scripting-API) page for details.

**Others**

Feel free to open an [issue](https://github.com/paladin-t/my_basic/issues) if you get any good idea.
