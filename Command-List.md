<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `qw.py` 0.5.1, printed from the tool's own help.

| command | what it does |
|---|---|
| [`check`](#check) | byte damage in files: carriage returns, control bytes, BOM, trailing spaces |
| [`pid`](#pid) | real Windows process ids whose command line matches a pattern |
| [`wait`](#wait) | wait for a success line or a new failure line in a log, with a deadline |
| [`hidden-run`](#hidden-run) | run a command on a hidden desktop so windows never steal focus |
| [`doctor`](#doctor) | the running Claude Code and the quirks it still has, shell tools, paths, ssh config |
| [`automode`](#automode) | add, preview or remove Claude Code auto mode allow rules (run by the owner) |

## check

Byte damage in files: carriage returns, control bytes, BOM, trailing spaces

<details><summary>Usage and options</summary>

```text
usage: qw.py check [-h] [--expect-eol {lf,crlf}] files [files ...]

positional arguments:
  files

options:
  -h, --help            show this help message and exit
  --expect-eol {lf,crlf}
```

</details>

## pid

Real Windows process ids whose command line matches a pattern

<details><summary>Usage and options</summary>

```text
usage: qw.py pid [-h] [--all] pattern

positional arguments:
  pattern

options:
  -h, --help  show this help message and exit
  --all       include wait loops and monitors
```

</details>

## wait

Wait for a success line or a new failure line in a log, with a deadline

<details><summary>Usage and options</summary>

```text
usage: qw.py wait [-h] --done DONE --fail FAIL --deadline DEADLINE [--interval INTERVAL]
                  [--new-only]
                  log

positional arguments:
  log

options:
  -h, --help           show this help message and exit
  --done DONE
  --fail FAIL
  --deadline DEADLINE
  --interval INTERVAL
  --new-only           ignore done lines already in the log
```

</details>

## hidden-run

Run a command on a hidden desktop so windows never steal focus

<details><summary>Usage and options</summary>

```text
usage: qw.py hidden-run [-h] [--timeout TIMEOUT] [--log LOG] ...

positional arguments:
  command

options:
  -h, --help         show this help message and exit
  --timeout TIMEOUT  kill the command's process tree after S seconds
  --log LOG          append the command's stdout and stderr here (default: stderr)
```

</details>

## doctor

The running Claude Code and the quirks it still has, shell tools, paths, ssh config

<details><summary>Usage and options</summary>

```text
usage: qw.py doctor [-h] [--plugin PLUGIN] [--claude-code VERSION] [--ssh-config SSH_CONFIG]

options:
  -h, --help            show this help message and exit
  --plugin PLUGIN
  --claude-code VERSION
                        list the quirks of this version, not of the running one
  --ssh-config SSH_CONFIG
                        ssh config to check (default ~/.ssh/config)
```

</details>

## automode

Add, preview or remove Claude Code auto mode allow rules (run by the owner)

<details><summary>Usage and options</summary>

```text
usage: qw.py automode [-h] [--rule RULE] [--set SET] [--settings SETTINGS] [--apply]
                      {list,plan,apply,revert} [presets ...]

positional arguments:
  {list,plan,apply,revert}
  presets               preset names, or all (opt-in presets must be named)

options:
  -h, --help            show this help message and exit
  --rule RULE           an extra prose rule (repeatable)
  --set SET             value for a placeholder, key=value (repeatable)
  --settings SETTINGS
  --apply               write the change (apply and revert are dry runs without it)
```

</details>
