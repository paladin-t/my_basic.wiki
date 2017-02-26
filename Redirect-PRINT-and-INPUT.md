Include a header file to use variable argument list:

~~~~~~~~~~c
#include <stdarg.h>
~~~~~~~~~~

Customizable print handler:

~~~~~~~~~~c
int my_print(const char* fmt, ...) {
	char buf[1024];

	va_list argptr;

	va_start(argptr, fmt);

	vsnprintf(buf, sizeof(buf), fmt, argptr);

	va_end(argptr);

	printf(buf); /* Change me */

	return MB_FUNC_OK;
}
~~~~~~~~~~

Customizable input handler:

~~~~~~~~~~c
int my_input(char* buf, int s) {
	int result = 0;

	if(fgets(buf, s, stdin) == 0) { /* Change me */
		fprintf(stderr, "Error reading.\n");
		exit(1);
	}
	result = (int)strlen(buf);
	if(buf[result - 1] == '\n')
		buf[result - 1] = '\0';

	return result;
}
~~~~~~~~~~

Register handlers to an interpreter instance:

~~~~~~~~~~c
mb_set_printer(bas, my_print);
mb_set_inputer(bas, my_input);
~~~~~~~~~~

Now your customized printer and inputer handlers would be invoked instead of the standard ones. Note you still need to use `PRINT` and `INPUT` in script after redirecting them.
