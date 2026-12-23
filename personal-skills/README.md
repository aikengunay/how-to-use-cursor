# Personal skills (optional global install)

Not part of the default six OS skills. Install when you want a separate slash command.

| Skill | Slash | Install |
| --- | --- | --- |
| `ui-anti-slop` | `/ui-anti-slop` | `./install-global.sh --personal` |
| `app-store-audit` | `/app-store-audit` | `./install-global.sh --personal` |

`ui-anti-slop` is for UI anti-template tells. Do not duplicate the vendored prose skill in `skills/no-ai-slop/`.

`app-store-audit` is a thin wrapper. It runs the playbook checkout at `$HOME/Developer/Projects/tools/app-store-compliance`. It does not vendor that repo, and it does not install the submit hook. Use it to review an iOS or Android app before TestFlight or store upload. Refresh the playbook with `git pull` in that checkout.

Source lives here so collaborators get the same skill name and `SKILL.md` `name:`.
