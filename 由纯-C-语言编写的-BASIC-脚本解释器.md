## 简介

MY-BASIC 是个由不到两万行纯 C 代码编写而成的轻量级、跨平台、易扩展的 BASIC 解释器。MY-BASIC 是一个动态类型语言。支持结构化语法，并实现了被称为 [原型编程](https://en.wikipedia.org/wiki/Prototype-based_programming) 的面向对象编程范式，甚至提供了一套基于 [Lambda 表达式](https://en.wikipedia.org/wiki/Anonymous_function) 的函数式编程范式。其致力于成为嵌入式脚本语言或可独立运行的解释器。它的核心相当精简，只由一个 C 文件和与其关联的头文件组成，简单的源码构成和极少的外部依赖给人以可靠的感觉。任何人，即使是 C 语言编程新手也可以在五分钟之内掌握如何添加新的脚本接口。可以轻松的把 MY-BASIC 和已有的 C, C++, Java, Objective-C, Swift, C# 等项目绑定到一起。脚本驱动将使你的项目更加强大、优雅和高效。当然也可以基于 MY-BASIC 学习如何从零构建一个解释器，或者打造属于你自己的方言。

名字中的 "MY-" 意指字面意义的 "My" 亦或 "Make Your"，如何理解取决于您。

## 关键特性

MY-BASIC 是一门动态类型的 BASIC 方言，兼具 BASIC 简单易学的语法和动态语言的天性；造就了其灵活简洁的优点。MY-BASIC 具有一系列特性，包括但不限于：

* 遵从 MIT 协议不论商用与否使用 MY-BASIC 完全 **免费**
* 使用 **ANSI C** 编写，源代码可广泛移植到大量其他平台
* **轻量级** (内存占用低于 128KB)、高效、可裁剪
* 兼顾大多数传统和现代 BASIC 语法
* 保留传统大小写不敏感等大量 BASIC 范儿
* [Unicode 支持](https://github.com/paladin-t/my_basic/wiki/Support-for-Unicode)
* 基于 **[原型编程](https://en.wikipedia.org/wiki/Prototype-based_programming)** 的(面向对象)编程范式，支持反射
* 基于 **[Lambda 表达式](https://en.wikipedia.org/wiki/Anonymous_function)** 的函数式编程
* 可自定义引用类型支持
* 用于集合 **`LIST`** 和 **`DICT`** 的构造及相关操作函数
* 基于 **引用记数** 和 **垃圾回收** 的(原型、lambda、自定义引用、列表、字典 等)引用类型内存自动释放机制
* 整型、浮点、字符串、布尔、自定义、以及他高级类型等 **动态** 数据类型及数组支持
* 常见 BASIC 数学和标准字符串库函数
* 使用 `IMPORT` 语句导入多文件
* 使用 **`DEF/ENDDEF`** 语句进行结构化自定义 **子函数/子过程** 定义，并支持尾递归优化
* 结构化 `IF/THEN/ELSEIF/ELSE/ENDIF` 支持
* 结构化 `FOR/TO/STEP/NEXT`, `FOR/IN/NEXT`, `WHILE/WEND`, `DO/UNTIL` 支持
* 保留老式 `GOTO`, `GOSUB/RETURN` 支持
* 调试 API
* 可定制内存池
* 高度可扩展性，具易用性的 API，易于编写自定义脚本接口
* 强大的从本地代码操作脚本对象的能力；易于在脚本中调用本地功能，反之亦然
* 更多特性，敬请期待

## 其他

如你所见，本页面并不是 README 的完全翻译，我相信原文页面没那么难理解。除此之外另有一个 [开发日志](http://blog.sina.com.cn/s/articlelist_1584387113_12_1.html)，作为中文补充说明。详细信息可阅读 [MY-BASIC Quick Reference](https://paladin-t.github.io/my_basic/MY-BASIC%20Quick%20Reference.pdf) 或 [Wiki](https://github.com/paladin-t/my_basic/wiki)。任何疑问和建议可以通过邮件与我沟通。

## 捐款

本项目完全由我在空余时间开发，MY-BASIC 仅有的经济支持来自用户自愿捐赠。你可以在 MIT 协议允许的范围内免费使用 MY-BASIC，无论商用与否。你仍可以选择通过自愿捐款支持本项目的开发，对于中国用户不便使用 PayPal 的情况，现在支持通过扫码用微信捐款：

<img src="https://github.com/paladin-t/my_basic/wiki/img/wepay_qrcode.png" width="256">

你的名字将同样被列在 [List of Donors](http://paladin-t.github.io/my_basic/donate.html) 中，请在捐款时留言注明你希望呈现在那个列表中的名字。

衷心感谢你对开源软件的支持！
