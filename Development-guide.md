Computist makes it easy for even the newest of Python developers to contribute. Each module is a subclass of the Module class, a customised `cmd` interpreter with built-in interfaces for common tasks such as standardising output and interfacing with the database. Building modules is simple and takes little more than a few minutes.

## Contents

* [Development notes](#development-notes)
* [Module template](#module-template)
* [Framework API](#framework-api)
   * [Output](#output)
   * [Database Interface](#database-interface)
   * [Credential Management](#credential-management)
   * [Web Requests](#web-requests)
   * [Mixins](#mixins)

## Development notes

### Live reloading
During module development, developers may need to repeatedly reload modules to test code changes without restarting the framework. The `modules reload` sub-command within the global context reloads all modules, and the `reload` command within the module context reloads the current module, all while maintaining command history and the current context.

### Development environment
Developers can safely develop new modules alongside installed modules by creating a uniquely named module/directory underneath the installed modules directory, i.e. ".../computist/internals/modules/". Modules added to this directory are loaded into the framework at runtime and listed under a category matching the folder's and module's name.

## Module template

```
# module required for framework integration
from computist.core.module import BaseModule
# mixins for desired functionality
from computist.mixins.threads import ThreadingMixin
from computist.mixins.processes import ProcessingMixin
# module specific imports
import os

class Module(BaseModule, ThreadingMixin, ProcessingMixin):

    # modules are defined and configured by the "meta" class variable
    # "meta" is a dictionary that contains information about the module, ranging from basic information, to input that affects how the module functions
    # below is an example "meta" declaration that contains all of the possible definitions

    meta = {
        "name": "Printing strings",
        "author": "Jan William Johnsen (@frozenbeer)",
        "version": "1.0",
        "description": "Print strings while demonstrating all the basic module functions.",
        "dependencies": [],
        "comments": (
            "Note: Strings can be of any form and shape.",
            "\te.g. 'Example string!'",
        ),
        "query": "SELECT DISTINCT string FROM strings WHERE string IS NOT NULL",
        "options": (
            ("print", "hello world", "yes", "string to print"),
        ),
    }

    # "name", "author", "version", and "description" are required entries
    # "dependencies" is required if the module requires the installation of a third party library (list of PyPI install names)
    # "query" is optional and determines the "default" source of input
    # the "SOURCE" option is only available if "query" is defined
    # "options" expects a tuple of tuples containing 4 elements:
    #   1. the name of the option
    #   2. the default value of the option (strings, integers and boolean values are allowed)
    #   3. a boolean value (True or False) for whether or not the option is mandatory
    #   4. a description of the option
    # "comments" are completely optional

    # optional method
    def module_pre(self):
        # override this method to execute code prior to calling the "module_run" method
        # returned values are passed to the "module_run" method and must be captured in a parameter
        return value

    # mandatory method
    # the second parameter is required to capture the result of the "SOURCE" option, which means that it is only required if "query" is defined within "meta"
    # the third parameter is required if a value is returned from the "module_pre" method
    def module_run(self, strings, value):
        # do something leveraging the api methods discussed below
        # local option values can be accessed via self.options["name"] or self.options.get("name")
        # use the "self.workspace" class property to access the workspace location
        # threading
        #   threading can be used anywhere with the module through the usage of the "self.thread" api call
        #   the "self.thread" api call requires a "module_thread" method which acts as the worker for each item in a queue
        #   "self.thread" takes at least one argument
        #   the first argument must be an iterable that contains all of the items to fill the queue
        #   all other arguments get blindly passed to the "module_thread" method where they can be accessed at the thread level
        # multiprocessing
        #   multiprocessing can be used anywhere with the module through the usage of the "self.processes" api call
        #   the "self.processes" api call requires a separate method (e.g. "module_name_mp.py") which acts as the worker for each process
        #   "self.processes" takes at least one argument
        #   the first argument must be an iterable that contains all of the items to process
        #   all other arguments gets blindly passed to the separate method where they can be accessed in a different process
        self.thread(strings, parameters)
        self.processes(strings, parameters)

    # optional method
    # the first received parameter is required to capture an item from the queue
    # all other parameters passed in to "self.thread" must be accounted for
    def module_thread(self, strings, parameters):
        # never catch KeyboardInterrupt exceptions in the "module_thread" method as threads don't see them
        # do something leveraging the api methods discussed below
```

## Framework API

### Output

### Database Interface

### Credential Management

### Web Requests

### Mixins