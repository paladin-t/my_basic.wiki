**Get started**

The memory is limited in embedded systems which can run for years and cause a severe waste of memory due to fragmentation. Besides, it's efficient for MY-BASIC to customizing a memory allocator, even on systems with plenty memory.

MY-BASIC provides an interface that let you do this.

An allocator need to be in form of:

	typedef char* (* mb_memory_allocate_func_t)(unsigned s);

And a freer:

	typedef void (* mb_memory_free_func_t)(char* p);

Then you can tell MY-BASIC to use them globally by:

	MBAPI int mb_set_memory_manager(mb_memory_allocate_func_t a, mb_memory_free_func_t f);

Note the functors only affect things going inside `my_basic.c`.

**Tutorial**

There is already a tutorial memory pool implementation in `main.c`. You need to make sure the `_USE_MEM_POOL` macro is defined to enable this pool.

There are four functions as a tutorial: `_open_mem_pool` opens the pool when setting up an interpreter; `_close_mem_pool` closes the pool when terminating; `_memory_allocate` and `_memory_free` will be registered to MY-BASIC. Note `_memory_allocate` will call the standard `malloc` if an expected size is not a common size in MY-BASIC; and it will take `sizeof(union _pool_tag_t)` extra bytes to store meta data with each common size allocation.

A typical workflow may looks like:

	_open_mem_pool(); // Open it.

	mb_set_memory_manager(_memory_allocate, _memory_free); // Register them.
	
	{
		mb_init();

		mb_open(&bas);
		
		// Other deals with MY-BASIC.
		
		mb_close(&bas);

		mb_dispose();
	}

	_close_mem_pool(); // Finished.

Strictly speaking, the tutorial pool doesn't guarantee to allocate continuous memory, it is an object pool other than a memory pool, which pops a free chunk of memory with an expected size to user, and pushes it to the stack again when user frees it instead of freeing it to system. This could be a good start if you would like to implement your own memory pool algorithm optimized for a specific system.