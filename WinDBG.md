# Metdata

# Description

# Usage

## Commands
| Pool-Tag  | Desc |
| ------------- | ------------- |
| `dd <addr>` | Show Dwords at addr |
| `db <addr>` | Show Bytes at addr |
| `dt nt!\_<struc>` | Show info on structure (see [Windows-Kernel](Windows-Kernel)) |
| `dt [-b] nt!\_<struc> <addr>` | Populate structure with data from addr. `-b` walks the structure recursively. |
| `x nt!<string>` | Show symbol names for string-filter |
| `!process 0 0` | As pslist. The second 0 can be increased for deeper scanning (threats etc.) |
| `!process <addr>` | Shows detailed infos on process at addr. |
| `!dml_proc [<addr>]` | Also a pslist, more readable but less info. If addr is given, shows more details on the single process. |
| `.process /p /r <addr>` | Change to the context of process at addr. (eq to cc in volshell) |
| `lm f` | List modules |
| `!peb [<addr>]` | Show peb of current context or from addr if given. |
| `!address -map` | Show address-ranges. |