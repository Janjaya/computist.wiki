Computist makes it easy for even the newest of Python developers to contribute. Each module is a subclass of the Module class, a customised `cmd` interpreter with built-in interfaces for common tasks such as standardising output and interfacing with the database. Building modules is simple and takes little more than a few minutes.

# Contents

* [Development notes](#development-notes)
* [Module template](#module-template)
* Web API
* Framework API
   * Output
   * Database Interface
   * Credential Management
   * Web Requests
   * Mixins

## Development notes

### Live reloading
During module development, developers may need to repeatedly reload modules to test code changes without restarting the framework. The `modules reload` sub-command within the global context reloads all modules, and the `reload` command within the module context reloads the current module, all while maintaining command history and the current context.

### Development environment
Developers can safely develop new modules alongside installed modules by creating a uniquely named module/directory underneath the installed modules directory, i.e. ".../computist/internals/modules/". Modules added to this directory are loaded into the framework at runtime and listed under a category matching the folder's and module's name.

## Module template

