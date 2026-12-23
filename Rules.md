The skill has six rules. The first three failed for a model without the skill on a clean run (2026-11-15 baseline). Rule 4 collects what models mostly get right by themselves. Rules 5 and 6 come from real sessions that went wrong.

Claude Code fixes these quirks one by one, so each rule says which versions it applies to. `qw.py doctor` names your version and the fixed quirks it still has (see [Commands](Commands#doctor)).

| Rule | Why | Reference in the repository |
|---|---|---|
| 1. Backslashes: the version decides | Before Claude Code 2.1.340 the Bash tool turned a doubled backslash into one, even in a quoted heredoc. Before 2.1.349, Write, Edit and Bash turned a written unicode escape into the character. On those versions write files with the Write tool and build a backslash in code with `chr(92)`. On any version use forward slashes in Windows paths and raw strings for regex. The exception is the path of a program that cmd.exe starts: write it with backslashes or in full. | `escapes.md` |
| 2. Kill by pid only | `taskkill /IM python.exe` ends every Python on the machine, including other sessions' jobs and local servers. `$!` in Git Bash is the MSYS pid, not the Windows one. Use `qw.py pid`. A Bash call has no stdin: a program that asks a question gets end of file at once. A time limit in Python ends the shell and not the program it started. Tests that open a window run under `qw.py hidden-run`, so they never take the focus. | `processes.md` |
| 3. Short clone and build paths | Windows paths stop at 260 characters; keep clone paths under about 150. A shell left in a folder deeper than 260 makes every later call fail until you restart ([claude-code#111681](https://github.com/anthropics/claude-code/issues/111681)). | `paths.md` |
| 4. Basics | `qw.py check` after writing, byte-mode Python edits, UTF-8 stdout, `MSYS_NO_PATHCONV=1`, `qw.py wait` with a failure match and deadline, absolute paths for `[IO.File]`, `127.0.0.1` over `localhost`, a plugin's version from `installPath`. One that models miss: Git Bash's `sed -i` strips every CR of a CRLF file; `sed -b -i` keeps them. | `eol-encoding.md`, `waits.md`, `plugins-and-panel.md` |
| 5. Reload, do not restart | Skill edits load live, and since 2.1.339 a newly installed plugin does too. After a plugin update you type `/reload-plugins`; an agent cannot type slash commands. Over Remote Control that command reloads nothing, so start a fresh session there. | `plugins-and-panel.md` |
| 6. An auto mode denial covers the outcome | `Not run` or `no verdict` is not a denial: the agent retries once. After a real denial it does not look for another way. It finishes the rest and tells you what was blocked. You can allow it at the prompt that follows, in `/permissions` under **Recently blocked**, or by naming it in your next message. An agent never loosens auto mode itself. | `auto-mode.md` |

A further page, `python-host.md`, lists Python failures that the Windows host causes: shell quoting, cp1252 output, the `python3` stub, and which `python` wins on PATH.

Every reference page names the version it was checked on, and most rows carry a repro. When a quirk has not shown itself in the session, run its repro before relying on it.

## Neighbours

- Git worktrees and the shared session log: chainwright.
- Installing Git Bash, pwsh or Python: evergreen-setup.
- MCP config and persistent shells: desktop-commander.
