h1. Writing Plugins

h2/ Overview

plugins/echo.py:

```py
from util import hook

@hook.command
def echo(inp):
    return inp + inp
```
usage:
`<Scaevolus> .echo hots`
`<skybot> Scaevolus: hotshots`

h2. Explanation

This defines a command that replies with twice its input. It can be invoked by saying phrases in a channel the bot is in, notably "!echo", ".echo", "skybot: echo", "skybot, echo".

Skybot continually scans the plugins directory for Python files. When it finds a new or changed .py file, it runs it and examines each function to see whether it is a plugin.

The decorators found in util/hook.py mark functions as plugins of various types. hook.command marks a function as a command, with the command name defaulting to the function name.

h2. Plugin Types

There are three types of plugins: commands, regexes, and events. Commands and regexes both only activate on PRIVMSGs (normal lines of chat).