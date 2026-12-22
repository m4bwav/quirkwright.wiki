The plugin ships `hooks/hooks.json`, which Claude Code loads from an installed plugin. It turns two hooks on.

| Hook | Event | Does |
|---|---|---|
| `guards.py kill` | PreToolUse, Bash and PowerShell | Blocks a kill by image name and points to `qw.py pid` |
| `guards.py check` | PostToolUse, Write and Edit | Runs `qw.py check` on the written file and adds a warning; never blocks |

Both run `py -3`, so they need the Windows `py` launcher.

## Kill guard

It refuses `taskkill /IM`, `Stop-Process -Name`, and `pkill` or `killall` aimed at python or node. The tool call is blocked (exit 2) and the agent sees:

```text
quirkwright: refused a kill by image name; it ends other sessions' jobs and servers. Find the pid with qw.py pid "<full command>" and kill that pid.
```

`taskkill /F /PID 1234` passes with no output.

## Byte check

After a Write or Edit, a file with control bytes gets:

```text
{"hookSpecificOutput": {"hookEventName": "PostToolUse", "additionalContext": "quirkwright: esc.py has control-bytes; fix before relying on it."}}
```

and a file with a BOM:

```text
{"hookSpecificOutput": {"hookEventName": "PostToolUse", "additionalContext": "quirkwright: bom.md has bom; fix before relying on it."}}
```

A clean file gets nothing. The hook runs `check` without `--expect-eol`, so a file saved with CRLF passes silently; run `qw.py check FILE --expect-eol lf` yourself when line endings matter.

## Turning a hook off

Remove its entry from `hooks.json` in the installed plugin folder, or disable the plugin. An update of the plugin replaces that folder, so an edit there does not survive one.

## The heredoc warning is gone

Up to 0.4.4 the plugin carried a third hook, off by default, that warned about backslashes in a heredoc. Claude Code 2.1.340 fixed the cause, so 0.5.0 removed it. If you turned it on, delete its entry; an entry that stays gets no output. The same goes for a hook of your own that refuses or doubles backslashes: since 2.1.341 Bash refuses most commands whose backslashes a hook doubled.
