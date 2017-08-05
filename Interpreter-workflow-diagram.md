For a general preview about passes in MY-BASIC, see the [passes](https://github.com/paladin-t/my_basic/wiki/Passes) Wiki page.

The diagram below shows states and transaction functions of MY-BASIC.

![](https://github.com/paladin-t/my_basic/wiki/img/workflow.png)

Blocks in deep blue are interpreter states, bold arrows indicate a typical transaction path. Of course it's able to open an interpreter, then close it without loading or running anything, but it doesn't make any sense, so I didn't link them. Transaction functions are shown in brilliant blue rectangles.

If you want to run a script again without context reset, just don't call `mb_reset` but call `mb_run` once more only.
