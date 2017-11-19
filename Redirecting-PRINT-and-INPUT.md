Include a header file to use variable argument list:

~~~~~~~~~~c
#include <stdarg.h>
~~~~~~~~~~

Customizable print handler:

~~~~~~~~~~c
int my_print(const char* fmt, ...) {
	char buf[64];
	char* ptr = buf;
	size_t len = sizeof(buf);
	int result = 0;
	va_list argptr;

	va_start(argptr, fmt);
	result = vsnprintf(ptr, len, fmt, argptr);
	if(result < 0) {
		fprintf(stderr, "Encoding error.\n");
	} else if(result > (int)len) {
		len = result + 1;
		ptr = (char*)malloc(result + 1);
		result = vsnprintf(ptr, len, fmt, argptr);
	}
	va_end(argptr);
	if(result >= 0)
		printf(ptr); /* Change me */
	if(ptr != buf)
		free(ptr);

	return result;
}
~~~~~~~~~~

Customizable input handler:

~~~~~~~~~~c
int my_input(const char* pmt, char* buf, int s) {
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
