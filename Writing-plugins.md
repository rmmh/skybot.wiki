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

## Commands 

```@hook.command```

Commands run when the beginning of a normal chat line matches one of ```.command```, ```botnick: command```, or ```botnick, command```, where ```command``` is the command name, and ```botnick``` is the bot's nick on the server.

Commands respond to abbreviated forms: a command named ```dictionary``` will be invoked on both ```.dictionary``` and ```.dict```. If an abbreviated command is ambiguous, the bot will return with a list of possibilities: given commands ```dictionary``` and ```dice```, attempting to run a command ```.di``` will make the bot return ```did you mean dictionary or dice?```

When ```@hook.command``` is used without arguments, the command name is set to the function name. When given an argument, it is used as the command name. This allows one function to respond to multiple commands:

```py
from util import hook

@hook.command('hi')
@hook.command
def hello(inp):
    return "Hey there!"
```

Users can invoke this function with either ```.hello``` or ```.hi```.
