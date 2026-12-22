## Layout

| Path | Holds |
|---|---|
| `.claude-plugin/plugin.json`, `marketplace.json` | Plugin manifest and the one-plugin marketplace |
| `skills/quirkwright/SKILL.md` | The skill: Step 0 and the six rules |
| `skills/quirkwright/references/` | escapes, eol and encoding, processes, waits, paths, plugins and the panel, auto mode, Python on the host |
| `skills/quirkwright/scripts/qw.py` | check, pid, wait, hidden-run, automode, doctor |
| `skills/quirkwright/scripts/automode_presets.json` | The auto mode rules that `automode` can add |
| `skills/quirkwright/evals/evals.json`, `TESTS.md` | Eval cases with a no-skill baseline |
| `hooks/` | `guards.py`, `hooks.json` |
| `tests/` | Unit tests, including the hooks and the leak test |

## Tests

```sh
python -m unittest discover -s tests
```

34 tests pass at 0.5.0. There is no CI workflow; tests run locally before each merge. Set `QUIRKWRIGHT_HOME` to the folder with your `leak-terms.txt` so the leak test checks every tracked file against your private terms.

## Rules for changes

- Never put owner paths, hosts, ports or names in a tracked file; they go in `QUIRKWRIGHT_HOME/notes.md`.
- Python edits keep line endings: edit in binary mode.
- A quirk belongs to versions. When Claude Code fixes one, give its row the version, add it to `FIXED_IN` in `qw.py`, and drop any hook built on it.
- Each change gets a CHANGELOG entry with its reason, and the version in `plugin.json`.

## Keeping current

The skill is an evergreen unit that is researched again every week or two. Its claims in `evergreen.json` carry check dates and repros; a repro that stops failing is a learning and a refresh trigger.
