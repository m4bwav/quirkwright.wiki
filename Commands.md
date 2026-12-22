`qw.py` lives in `skills/quirkwright/scripts/`. Every command prints one JSON object and exits 0 when `ok` is true, 1 otherwise (`doctor` has no `ok`). The outputs below are from 0.5.0 on Windows 11, Python 3.14, run in a scratch folder.

## check

```sh
python qw.py check FILES... [--expect-eol lf|crlf]
```

Reports, per file: CR and LF counts, the line-ending style, control bytes (line and byte value), a UTF-8 BOM, lines with trailing spaces, and lines where a `\u` escape was decoded. `issues` lists what makes `ok` false.

A file saved with CRLF, checked with `--expect-eol lf`:

```sh
python qw.py check crlf.py --expect-eol lf
```

```text
{
  "ok": false,
  "files": {
    "crlf.py": {
      "cr": 2,
      "lf": 2,
      "eol": "crlf",
      "controls": [],
      "bom": false,
      "trailing_space_lines": [],
      "lost_backslash_u_lines": [],
      "issues": [
        "eol-not-lf"
      ]
    }
  }
}
```

Without `--expect-eol`, CRLF alone is not an issue. A BOM always is:

```sh
python qw.py check bom.md
```

```text
{
  "ok": false,
  "files": {
    "bom.md": {
      "cr": 0,
      "lf": 1,
      "eol": "lf",
      "controls": [],
      "bom": true,
      "trailing_space_lines": [],
      "lost_backslash_u_lines": [],
      "issues": [
        "bom"
      ]
    }
  }
}
```

A Python line meant as `'C:` + backslash + `folder` + backslash + `bin'`, where the backslashes were lost and `\f` and `\b` became form feed (12) and backspace (8):

```sh
python qw.py check esc.py
```

```text
{
  "ok": false,
  "files": {
    "esc.py": {
      "cr": 0,
      "lf": 1,
      "eol": "lf",
      "controls": [
        {
          "line": 1,
          "byte": 12
        },
        {
          "line": 1,
          "byte": 8
        }
      ],
      "bom": false,
      "trailing_space_lines": [],
      "lost_backslash_u_lines": [],
      "issues": [
        "control-bytes"
      ]
    }
  }
}
```

## pid

```sh
python qw.py pid "FULL COMMAND LINE" [--all]
```

Lists the Windows processes whose command line matches, with pid and start time, so you can kill the one you started and check it is the right one. Use it in place of `$!`, which in Git Bash is the MSYS pid. Wait loops and monitors whose own command line contains the pattern are set aside in `skipped`; `--all` includes them. Git Bash's quoted exe command lines (`"...sleep.exe" 60`) match a plain `sleep 60`.

With no match:

```sh
python qw.py pid "no-such-command-xyz 123"
```

```text
{
  "ok": false,
  "pattern": "no-such-command-xyz 123",
  "matches": [],
  "skipped": [],
  "note": "kill only these pids, after checking start time; never by image name"
}
```

## wait

```sh
python qw.py wait LOG --done REGEX --fail REGEX --deadline SECONDS [--interval S] [--new-only]
```

Polls a log until a line matches `--done`, a new line matches `--fail`, or the deadline passes. It never waits forever.

- `--fail` counts only lines added after the wait started. A failure already in the log when you start does not stop the wait (shown below).
- `--done` counts lines already in the log too, unless `--new-only` is given.

The job already finished:

```sh
python qw.py wait job.log --done DONE --fail "Traceback|ERROR" --deadline 5
```

```text
{
  "ok": true,
  "result": "done",
  "waited_s": 0.0
}
```

A failure line written to the log while waiting:

```sh
python qw.py wait run.log --done DONE --fail "Traceback|ERROR" --deadline 10 --interval 1
```

```text
{
  "ok": false,
  "result": "failed",
  "new_fail_lines": 1,
  "waited_s": 2.0
}
```

A log that already held `Traceback` when the wait started, and nothing new:

```sh
python qw.py wait bad.log --done DONE --fail "Traceback|ERROR" --deadline 2 --interval 1
```

```text
{
  "ok": false,
  "result": "deadline",
  "waited_s": 2.0,
  "hint": "check the job is alive (qw.py pid) before waiting again"
}
```

## hidden-run

```sh
python qw.py hidden-run [--timeout S] [--log FILE] -- COMMAND...
```

Runs a command on a separate, hidden Windows desktop. Its windows never show and never take the keyboard focus, which suits tests of games and window programs. The programs it starts end with it. What the command prints comes first, then the report: exit code, how many windows it opened, and whether anything took the foreground. Packaged apps from the Store (the new Notepad, Calculator) open on the normal desktop or fail here.

## automode

```sh
python qw.py automode list
python qw.py automode plan PRESETS... [--set KEY=VALUE] [--rule TEXT]
python qw.py automode apply PRESETS... --apply
python qw.py automode revert --apply
```

Allow rules for Claude Code's auto mode, for the actions it blocked most often by mistake: merging your own pull requests, installs, cleaning up scratch files and so on. You run this yourself; an agent in auto mode is not allowed to.

- `list` names the presets and the values each one needs.
- `plan` shows the rules without writing. `apply` and `revert` write only with `--apply`, after a backup of the settings file.
- `all` takes every preset except `others-repos` and `publish`, which you name one by one.
- Each rule is tagged, so `revert` removes exactly those and a second `apply` updates them in place.

## doctor

```sh
python qw.py doctor [--plugin NAME] [--claude-code VERSION] [--ssh-config PATH]
```

Read-only. It names the Claude Code version it runs in (`claude_code`), the since-fixed quirks that this version still has (`quirks_there`) and those it no longer has (`quirks_fixed`). `--claude-code 2.1.338` asks about another version:

```text
  "quirks_there": [
    "plugin-install-needs-reload (fixed in 2.1.339)",
    "edit-rewrites-mixed-line-ends (fixed in 2.1.339)",
    "bash-halves-backslashes (fixed in 2.1.340)",
    "mcp-servers-differ-by-path-spelling (fixed in 2.1.346)",
    "file-tools-decode-unicode-escapes (fixed in 2.1.349)",
    "long-sleep-refused (fixed in 2.1.349)"
  ],
  "quirks_fixed": [],
```

It also reports `platform`, `python`, `stdout_encoding`, which of `bash`, `pwsh`, `powershell` and `py` are on PATH, whether this is an MSYS shell, whether `python3` is the Store stub, the cwd and its length, `path_headroom` (259 minus the cwd length), whether `~/.claude.json` has an MCP project key that differs from the cwd only by case, and with `--plugin` the plugin's `installPath` and version from `installed_plugins.json`. `ssh_config` lists `UseKeychain` lines that make ssh stop on Windows. Warnings are added when `python3` is the stub, headroom is under 110, stdout is not UTF-8, such an ssh line is found, or the MCP key case differs on a version that cares about it.
