| Version | Date | Changes |
|---|---|---|
| 0.5.2 | 2026-12-23 | Program paths that cmd.exe does not take, programs in the current folder that Claude Code's shells do not find, Python time limits that leave the program running, and the CRs that `sed`, `awk` and `grep` of Git Bash drop. |
| 0.5.1 | 2026-12-22 | `--help` explains every command. |
| 0.5.0 | 2026-12-22 | Every rule names the Claude Code versions it applies to, after 2.1.339 to 2.1.349 fixed six quirks. `doctor` names the running version and reports the real stdout encoding. The heredoc warning hook is removed. |
| 0.4.4 | 2026-12-05 | Reference page for Python failures that the Windows host causes. |
| 0.4.3 | 2026-12-01 | `doctor` finds macOS-only options in the ssh config. |
| 0.4.2 | 2026-11-30 | Notes on checking whether a process is alive, and on locking a shared file. |
| 0.4.1 | 2026-11-28 | The `agent-tooling` auto mode preset covers log files written one per event. |
| 0.4.0 | 2026-11-23 | Rule 6 and `qw.py automode`. |
| 0.3.0 | 2026-11-23 | `qw.py hidden-run`. |
| 0.2.2 | 2026-11-21 | Rule 5: reload instead of restart. |
| 0.2.1 | 2026-11-15 | `hooks/hooks.json` ships the kill guard and the byte check on. The heredoc warning stays off in `hooks.example.json`. |
| 0.2.0 | 2026-11-15 | First public release. `qw.py pid` matches Git Bash's quoted exe command lines. Leak test covers every tracked file. All hooks shipped off. |
| 0.1.0 | 2026-11-15 | Created (private): the skill, six references, `qw.py` with check, pid, wait and doctor, hooks off. |

## Upgrading

```sh
claude plugin marketplace update quirkwright
claude plugin update quirkwright@quirkwright
```

Then type `/reload-plugins` in an open session, or start a new one.

- From 0.4.4 or older to 0.5.0: if you had turned on the heredoc warning, delete its entry from your hooks. `doctor` can show a cp1252 warning it did not show before; the encoding was the same, it was reported wrongly.
- From 0.2.0: a kill by image name is refused from now on, and Write and Edit results get a byte-check warning when something is wrong.

The update lines were not run for this wiki under the `quirkwright` marketplace name; the owner's install updated through a local marketplace.

Full history: [CHANGELOG](https://github.com/m4bwav/quirkwright/blob/main/skills/quirkwright/CHANGELOG.md).
