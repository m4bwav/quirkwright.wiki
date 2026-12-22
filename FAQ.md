## Why did my `taskkill /IM` call get refused?

The kill guard hook is on since 0.2.1. A kill by image name ends every process with that name, including other sessions' jobs and local servers. Find the pid with `qw.py pid "<full command>"` and kill that pid. See [Hooks](Hooks).

## The byte check did not warn about CRLF. Is it broken?

No. The hook runs `qw.py check` without `--expect-eol`, and CRLF alone is not an issue then. Run `qw.py check FILE --expect-eol lf` when the file must be LF.

## My wait loop ran to the deadline although the log says Traceback.

`qw.py wait --fail` counts only failure lines added after the wait started. An old failure in the log is set aside, so a re-run of a job that writes to the same log is not stopped by the last run's error. See [Commands](Commands#wait).

## Does it work on macOS or Linux?

The rules and `check` and `wait` are plain Python and not tied to Windows, but they were only tested on Windows. `pid` reads Windows process command lines. The hooks run `py -3`, which is the Windows launcher.

## Do I still need the backslash rule?

Not on Claude Code 2.1.349 or later. Run `python qw.py doctor`: `quirks_there` lists the fixed quirks that your version still has. The VS Code extension carries its own copy of Claude Code, so its version can differ from `claude --version`. The heredoc warning hook was removed in 0.5.0 for the same reason.

## The agent says auto mode blocked something. What can I do?

Allow it at the `Blocked by auto mode` prompt (Claude Code 2.1.347 or later), press `r` on it in `/permissions` under **Recently blocked** (terminal only), or name the action and its target in your next message. When the same kind of action is blocked again and again, run `/auto-mode-setup`, or look at the rules that `qw.py automode` can add for you ([Commands](Commands#automode)).

## Which version do I have?

`python qw.py doctor --plugin quirkwright` reads `installPath` from Claude Code's `installed_plugins.json`. The plugin cache keeps old versions next to the live one, so a glob of the cache folder can pick the wrong one.
