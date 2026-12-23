quirkwright is an agent plugin for coding agents that run on a Windows host. It holds one skill (six short rules, with references loaded only when a rule applies), a standard-library script `qw.py`, and two hooks that are on by default.

Agents are mostly trained on Linux transcripts. On Windows an argument such as `/rerun` turns into a folder path, and they save files with CRLF or a BOM without noticing, read `$!` as a Windows pid when it is not, kill every `python.exe` on the machine, and write wait loops that never see the job fail. quirkwright covers those cases.

## What is in it

| Part | What it does | Page |
|---|---|---|
| The skill | Rules on backslashes, killing processes, long paths, reloading plugins and auto mode denials, plus a line of basics | [Rules](Rules) |
| `qw.py check` | Reports CR bytes, control bytes, BOM and half-decoded escapes in files just written | [Commands](Commands) |
| `qw.py pid` | Finds the real Windows pids for a command line | [Commands](Commands) |
| `qw.py wait` | Waits on a log until a done line, a new failure line or a deadline | [Commands](Commands) |
| `qw.py hidden-run` | Runs a command on a hidden desktop, so its windows never take the focus | [Commands](Commands) |
| `qw.py automode` | Adds, previews or removes auto mode allow rules; the user runs it, not the agent | [Commands](Commands) |
| `qw.py doctor` | Names the Claude Code version and the fixed quirks it still has; reports shells, the `python3` Store stub, path headroom, stdout encoding, a plugin's installed version | [Commands](Commands) |
| Kill guard hook (on) | Refuses `taskkill /IM`, `Stop-Process -Name` and the like | [Hooks](Hooks) |
| Byte check hook (on) | Warns after a Write or Edit leaves control bytes, a BOM or a lost escape | [Hooks](Hooks) |

## Start here

- [Getting started](Getting-Started): install, then the first commands.
- [FAQ](FAQ): what the hooks catch and what they do not.
- [Versions and upgrading](Versions-and-Upgrading): what changed up to 0.5.2.
- [Command list](Command-List): every command of `qw.py` 0.5.2 with its options, from the tool's own help.
