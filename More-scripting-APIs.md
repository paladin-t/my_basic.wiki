I would like to introduce more facilities to MY-BASIC, such as file manipulations, bit operations, network, http, encryption, zip, database, graphics, gui, regex, thread, etc. My principle is to keep the interpreter kernel as thin as possible, thus I won't add extended function which is domain specific or platform dependent to this source code repository, but I've wrote some small ones on the Wiki pages instead, more or less as tutorials; and I'll make another extension library with some frequently required scripting interfaces in another repository.

There're already a few modules, some in C and some in MY-BASIC itself. They'd be good demonstration which you could start with writing your own modules. More small modules might be added here.

Feel free to make extensions to MY-BASIC. For more information about write your own script interface, see the "Customizing MY-BASIC/Write scripting APIs" section in the [MY-BASIC Quick Reference](https://github.com/paladin-t/my_basic/blob/master/MY-BASIC%20Quick%20Reference.pdf).

**Frequently met issues when writing an extension function**

*Q: Why I got "Invalid identifier usage" error message?*

*A:* This error occurs when the function is not or is not properly registered.
