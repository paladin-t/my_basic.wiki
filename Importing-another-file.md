It's possible to import another BASIC source file, using an `IMPORT` statement as follow:

~~~~~~~~~~bas
import "some_file.bas"
~~~~~~~~~~

Assuming there's a "some_file.bas" file at the working directory on disk, this statement will load it at the loading pass, just as if the content of "some_file.bas" was written at where the importing statement is.

Read the [Customizing an importer](https://github.com/paladin-t/my_basic/wiki/Customizing-an-importer) page to get information about how to customize an importer.

Read the [Module (namespace)](https://github.com/paladin-t/my_basic/wiki/Module-(namespace)) page to get information about importing a module (using a namespace) with the `IMPORT` statement.
