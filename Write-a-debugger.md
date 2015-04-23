MY-BASIC supplies three simple debugging APIs.

 * `MBAPI int mb_debug_get(struct mb_interpreter_t* s, const char* n, mb_value_t* val);`
Retrieves the value of a variable with a variable identifier
 * `MBAPI int mb_debug_set(struct mb_interpreter_t* s, const char* n, mb_value_t val);`
Sets the value of a variable with a variable identifier
 * `MBAPI int mb_debug_set_stepped_handler(struct mb_interpreter_t* s, mb_debug_stepped_handler_t h);`
Sets a single step handler to an interpreter

The `void (* mb_debug_stepped_handler_t)(struct mb_interpreter_t*, int, unsigned short, unsigned short);` signatured step by step handler will be called each time after execution of a statement. The get/set pair function would be useful for variable watching features.

You can simply write a script interface to implement the break point functionality, for more information about write your own script interface, see the "Customizing MY-BASIC/Write scripting APIs" section in the [MY-BASIC Quick Reference](https://github.com/paladin-t/my_basic/blob/master/MY-BASIC%20Quick%20Reference.pdf).