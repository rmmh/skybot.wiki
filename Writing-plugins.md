# Writing Plugins

## Overview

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

## Explanation

This defines a command that replies with twice its input. It can be invoked by saying phrases in a channel the bot is in, notably ".echo", "skybot: echo", and "skybot, echo" (assuming the bot's nick is "skybot").

Skybot continually scans the plugins directory for new or changed .py files. When it finds one, it runs it and examines each function to see whether it is a plugin.

The decorators found in util/hook.py mark functions as plugins of various types. hook.command marks a function as a command, with the command name defaulting to the function name.

## Plugin Types

There are four types of plugins: commands, regexes, events, and sieves. 

Commands and regexes activate on normal lines of chat (PRIVMSGs).

Events activate on IRC commands (PRIVMSG, KICK, INVITE, ...).

Sieves can prevent commands, regexes, and events from running. Commands could be tagged as admin-only, and then a sieve would verify that the user invoking the command has the necessary privileges.