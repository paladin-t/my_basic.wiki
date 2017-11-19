It is also possible to link with MY-BASIC as a library, instead of copying the kernel files to target projects. This page shows how to expose MY-BASIC functions to make a library.

# Public functions

All functions tagged with `MBAPI` in `my_basic.h` are public functions. Although public means functions which exposed to user for further development, they were not declared as exposing by default in MY-BASIC.

Different compilers recognize different compilation attributes specified by compiler vendors for symbol storage information. Consider chose proper attributes for your working compiler.

**VS**: uses `__declspec(dllexport)` inside a shared library to export symbols, uses `__declspec(dllimport)` when reference symbols in a shared library. In case of static linking no `declspec` is required.

**GCC**: refers to "[Visibility](https://gcc.gnu.org/wiki/Visibility)".

**Xcode**: refers to "[Controlling Symbol Visibility](https://developer.apple.com/library/mac/documentation/DeveloperTools/Conceptual/CppRuntimeEnv/Articles/SymbolVisibility.html)".

**Other compilers**: refers to guide document provided by compiler vendors.

A much portable `MBAPI` declaration as follow, use this instead, to expose all `MBAPI` functions:

~~~~~~~~~~c
#if !defined MBAPI
#	if defined _MSC_VER
#		if defined INTE_COMPILE /* Define INTE_COMPILE as export when build a DLL */
#			define MBAPI __declspec(dllexport)
#		else /* Otherwise import for referring */
#			define MBAPI __declspec(dllimport)
#		endif
#	else
#		define MBAPI __attribute__ ((visibility("default")))
#	endif
#endif
~~~~~~~~~~

# Private functions

Private refers to functions which are only visible in a single C compilation unit (a *.c file), and cannot be called outside that source file. There's no need to care about these functions for most cases.

Although, you can expose these static function by changing the symbol visibility if you really wish to. Follow these steps to make it:

1. Remove the `static` keyword
2. Add an `MBAPI` attribute
3. Make sure your project referencing the MY-BASIC library could include the declaration of exposed functions, you can simply add them to `my_basic.h` or declare them in your projects
