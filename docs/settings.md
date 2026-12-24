# Settings

## All settings

| Name | Value | Without it |
| --- | --- | --- |
| `program` | The program and its arguments, split at blanks and given one after another on the line | No default; a missing program is an error |
| `ready` | A text that shows the program is ready; the line may appear several times, and all its texts are kept | No default; a missing ready text is an error |
| `dialog` | `TEXT => ACTION`, where `TEXT` names a dialog and `ACTION` is `keys KEYS` or `choose LABEL`; the line may appear several times | No dialogs |
| `last-word` | The word that ends the answer, as written | `LUCITASKDONE` |
| `reminder` | The text pasted when the program has been quiet for too long; it may be empty | `Go on if something is missing. If nothing is, put your whole answer into the file that was named at the start, and end as it was asked there.` |
| `columns` | The screen's width in cells | `120` |
| `rows` | The screen's height in rows | `200` |
| `settle` | The seconds the last word must stay before the turn is over | `2` seconds (`2000` ms) |
| `quiet` | The seconds without work or a moving screen before the program is quiet | `90` seconds (`90000` ms) |
| `start-within` | The seconds allowed for the program to become ready after it starts | `600` seconds (`600000` ms) |
| `answer-within` | The seconds allowed for the answer after the first paste | `85000` seconds (`85000000` ms) |
| `paste-after` | The seconds after a paste before it is pasted again if it was not taken | `45` seconds (`45000` ms) |
| `pastes` | The most times the prompt may be pasted again | `2` |
| `reminders` | The most reminders sent after the prompt was taken | `3` |

An empty text after `ready` or `dialog` is refused, as is an empty label after `choose` and an empty `last-word`, each with its line number; an empty `reminder` is allowed. The settings lines are read in the order they appear, and for a setting that is given more than once the last line counts, but for `ready` and `dialog`, whose lines all count.

## Programs

The `program` line gives the command line. Each `ready` line gives text that is on the screen when the program is ready to take a prompt. Each `dialog` line gives dialog text that is on no other screen and the answer to it: `keys` types the keys after it (`\r` is Enter), and `choose` moves to and confirms the given label.

### Claude Code

```
program claude --permission-mode bypassPermissions
ready Claude Code
ready Try "
ready Welcome back
ready ⏵⏵
dialog trust this folder => choose Yes, I trust
dialog Bypass Permissions mode => choose Yes, I accept
dialog Detected a custom API key => keys 1\r
dialog Try the new fullscreen renderer? => choose Not now
```

`program` starts Claude Code without permission prompts. The four `ready` lines are the texts shown on its normal ready screens. The two `choose` dialogs accept trusting the folder and bypassing permissions, while the API key dialog is answered by typing `1` and Enter, and the fullscreen renderer dialog is declined with the chosen `Not now` label.

### Codex

```
program codex --dangerously-bypass-approvals-and-sandbox
ready OpenAI Codex
ready permissions:
dialog Skip until next version => keys 2\r
dialog trust the contents => keys \r
dialog Trust and continue => keys \r
```

`program` starts Codex with approvals and the sandbox bypassed. The two `ready` lines are its normal ready texts. The skip-until-next-version dialog is answered by typing `2` and Enter, and the two trust dialogs are answered with Enter alone.

### OpenCode

```
program opencode --auto
ready Ask anything
ready OpenCode Zen
```

`program` starts OpenCode in automatic mode. The two `ready` lines are its normal ready texts; this program has no dialog lines in these sessions.

## Notes

A dialog is named by a text that stands on no other screen of the program. "Press enter to continue" was on two dialogs of Codex. And Codex's "Update available!" stays on the normal screen as a notice: an answer to that would be typed into the prompt, and the program would never count as ready.

In luci.conf the line is `role executor 86400 PATH/pty_agent SETTINGS {prompt} {answer} {folder}`. The seconds there have to be more than start-within and answer-within together, by 60 or more, because luci-box kills a role whose time is up with the signal 9, and then nobody learns why.

With more than 120 columns OpenCode puts a side bar beside its text. The screen has 200 rows so that the end of an answer stays on it.

An answer may take nearly a day, because nothing is ended for want of time before that. A program that does nothing any more is found by `quiet`. One that isn't ready after ten minutes shows something that the settings don't name.
