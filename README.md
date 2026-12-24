# /nightshift: a Claude Code skill that works while you sleep

`/nightshift` turns a Claude Code session into an overnight shift for your project:

1. **Kickoff, while you're still awake:** it checks its own access, then asks you **once** for everything only you can
   give (logins, approvals, decisions) as one numbered list. You answer and go to bed.
2. **All night, in a fixed order:**
   - **finish plans** (`*PLAN*.md`, handoff next steps, approved proposals),
   - **fix bugs**: reported bugs from your trackers, then a bug hunt, security and functionality audits,
     backup/SSL/disk checks and dependency security updates,
   - **improve**: UI/UX, features, speed, tests, data quality, SEO, accessibility, docs.
   It never runs out of work: when the queue is empty, it audits again.
3. **Morning:** a 2-minute report covering what was deployed (each with its rollback command), which bugs were fixed,
   what needs you, proposals with screenshots, and what's next.

## Install

```bash
git clone https://github.com/abdelrahmanwesamgad/nightshift
mkdir -p ~/.claude/skills && cp -r nightshift/nightshift ~/.claude/skills/
```

Then copy `NIGHTSHIFT.example.md` to `NIGHTSHIFT.md` in your project and fill it in. If you skip this, the first run
drafts a config for you to check.

## Run

Start a new Claude Code session in your project, then:

```
/loop run the nightshift skill
```

At kickoff it asks how long to wait between cycles (1 minute to 1 hour) and uses your answer all night. On its own, `/nightshift` runs one cycle and stops.
In the terminal CLI `/loop /nightshift` also works. The desktop app won't accept a slash command inside another one,
so there you use plain words after `/loop`, as above.
Keep the machine awake and plugged in.

## Deploy modes: start with `none`

Set in `NIGHTSHIFT.md`:

| Mode | What goes live by itself |
|---|---|
| `none` | Nothing. Changes are built and tested, then left ready with deploy steps. |
| `bugfixes` | Bug fixes only. Features and UI changes wait as proposals. |
| `all` | Everything. |

Every live change goes through the same routine: snapshot what's actually running (tagged `live-before-…`) → diff
against it → tests → deploy one change → live smoke test → instant rollback if anything's off → logged with the rollback
command.

Unattended deploys can still break things while you sleep. Run a few nights on `none` or `bugfixes` and read the
reports before you switch to `all`.

## Hard limits, in every mode

It never messages your users or staff, never posts publicly, never spends money, never deletes real data, never reboots
machines, and never touches anything on your never-touch list. Anything that contacts people ships switched off.

## License

nightshift is free to use, change and share, but not to sell. The code is public. The exact terms are the MIT License plus the Commons Clause, in [LICENSE](LICENSE). Versions up to commit 57a3406 were under the plain MIT License and stay that way.
