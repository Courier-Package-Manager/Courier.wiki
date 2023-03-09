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

Install
-------


Install a specific package. Courier will search pip to see if 
the package already exists, if not it will automatically install. 
If a version is specified it will install that specific version.

If Courier has detected that a package is installed but not up-to-date then
it will automatically update without prompting the user.
If package is more than one word use quotation marks

courier install "foo bar"

with version:
courier install "foo bar" 3.4.5


Syntax: `courier install <package> [version]`

> Developer note: I'm planning to change force upgrade once future arguments are introduced.

Menus
-----
A list of menus that can be called with courier <help> <menu>

 - `general`                                  Default help menu | eg. courier <help>

 - `help`                                     A more detailed help menu

 - `development`                              Commands commonly used for management

 - `testing`                                  Commands being introduced or fixed (unstable)

 - `menus`                                    This help menu shown here

Syntax: `courier help --list`

Testing
-------
Commands that are currently under development or being introduced

courier `codescan [--config <file>]` Auto install unmet dependencies from files

Development
-----------
Commands used specifically for development purposes

`courier --do-nothing`                    Run courier executable without any commands