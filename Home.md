# Welcome to the debug wiki!

The main for the module is `node.js` for Node and `browser.js` for browsers.

## Exposed debug.js APIs
The exposed APIs to debug are:

* `debug(namespace)` - returns a debug object that associated debug messages with the given namespace.
* `disable()` - disable debug output.  This is the same as called `enable('')`.
* `enable()`
* `enabled(name)` - Return `true` if the name debugging is enabled otherwise `false`.
* `humanize()`
* `coerce()`

## Internal debug.js APIs
* `selectColor()` - Return the next available color from our color palette.  If we have reached the end of our
palette, start again from the beginning.
* `formatArgs` - Format the arguments.
* `log` - Log the message to the output stream.
* `save` - Save the namespaces to the DEBUG environment variable.
* `load` - Retrieve the namespaces from the DEBUG environment variable.

## Exposed node.js APIs
* `log`
* `formatArgs`
* `save`
* `load`
* `useColors`

## Environment Variables
* `DEBUG_FD` - a numeric value indicating the file descriptor to use for output.  If 1 then we write to the process stdout stream, if 2 then we write to the process stderr stream if otherwise, we create a new output stream.
* `DEBUG` - A comma separated list of namespaces to include in the output.  If the environment variable is not defined or empty then no debug is written.  If the variable contains "*" then all namespaces are included except those that are then listed with `-<namespace>` which removes them.  If the variables contains a named "namespace" then that named namespace is included.

