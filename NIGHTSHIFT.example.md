# NIGHTSHIFT.md: project config for /nightshift

Copy this to `NIGHTSHIFT.md` in your project folder (or `~/.claude/NIGHTSHIFT.md`) and fill it in.
Write in plain words. Claude reads this every cycle. **Never put passwords, tokens or keys in this file:**
say where they live (a password manager, an env file on the server) instead.

## Project
- What it is: <one line, e.g. "Shop admin app + public website">
- Code: <folders / repos>
- Live: <servers, domains, how to reach them (e.g. `ssh deploy@server`)>
- Test copy: <staging URL or local copy, if any>

## Files
- Report: `./MORNING-REPORT.md`
- Handoffs: <files that describe the current state, e.g. `HANDOFF.md`>
- Plans: `*PLAN*.md` (default)
- Plan exceptions: <e.g. "billing module stays on staging until I say so">

## Bug sources
- <e.g. "Errors: `GET /api/admin/errors` (admin); mark fixed with `POST /api/admin/errors/fixed`">
- <e.g. "User reports: the `bug_reports` table where `fixed_at` is null">
- <e.g. "GitHub issues labelled `bug`">

## Deploy
- Mode: `none` | `bugfixes` | `all`   (start with `none`, see the README)
- Deploy steps: <exact commands>
- Smoke checks: <e.g. "home loads, login works, checkout works, no new errors in `journalctl -u app`">
- Rollback steps: <exact commands>
- Quiet hours: <e.g. 00:00-07:00, UTC+3>

## Never touch
- <services that must not be restarted, old apps, production data jobs, ...>

## Kickoff checks
- <e.g. "VPN up", "staging login works", "machine stays awake">

## Improvement ideas (tier 3, before the generic ones)
- <e.g. "follow-up reminders for leads with no reply in 2 days, built switched off">
