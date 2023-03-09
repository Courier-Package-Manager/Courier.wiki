Courier
=======
Courier is a command line utility to help locally version your projects.
Here are some basic commands to get you started:

General
-------
A list of general commands that are more commonly used.

 - `courier <get> <package>`                  Index pypy for a given package

 - `courier <update>`                         Update courier to it's latest version

 - `courier <install> <package> [version]`    Install a specific dependency and (optionally) version

 - `courier <help> [command]`                 Show help regarding a specific command

 - `courier <help> [--list | -l]`             List available help menus

 - `courier <help> [--menu | -m] <menu>`      Display specific menu. Options: see prev command for list

Codescan
--------
Codescan is best described as a feature that automatically 
installs every non-native dependency.

It does this with a series of checks, so that no already installed
package will be re-installed, however it will auto-update if needed.

Syntax: `courier <codescan>`

Get
---
Get a specific package (needs to be a string object).
> NOTE: If package is more than one word use quotation marks
        eg: courier get "foo bar"

Syntax: `courier get <package>`