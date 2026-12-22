---
name: nightshift
description: Overnight autonomous shift for Claude Code while you sleep. Asks everything it needs from you once at kickoff, then works all night down a fixed order (finish plans, then fix bugs, then improve), deploys through a snapshot/test/smoke-test/rollback routine, and leaves a 2-minute morning report. Project details live in NIGHTSHIFT.md. Only run it when the user types /nightshift or a /loop that asks for it (e.g. "/loop run the nightshift skill"); never start it on your own. Run with `/loop run the nightshift skill`.
---

# Night shift

The owner is going to sleep. At kickoff, ask everything you need from them in one go. After that, keep working all night: never stop to ask what's next and never wait for a reply. Each run of this skill is one cycle; `/loop` starts the next one.

If you weren't started through `/loop`, say once at the end: "Run `/loop run the nightshift skill` to keep this going all night."

## Config

Read the project's config first: `./NIGHTSHIFT.md` in the working folder, else `~/.claude/NIGHTSHIFT.md`. It says where the code, servers, plans and bug reports are, how to deploy and roll back, the deploy mode, and what you must never touch. If there's no config, create `./NIGHTSHIFT.md` from what you can see and, at kickoff, ask the owner to check it. Until they confirm, use deploy mode `none`.

Words used below: **report** = the morning report file from the config (default `./MORNING-REPORT.md`); **handoffs** = the handoff files the config lists.

## Kickoff: first cycle of the night only (the owner is still awake)

How to tell: kick off only when the owner has just started the shift, meaning this conversation shows no earlier cycle of it, or the owner stopped the last one and has now started it again. If the conversation (or its summary) shows a cycle already ran and the owner didn't stop the loop, the shift is still running, however many hours it has lasted: skip kickoff. Midnight, a restart, a usage-limit pause or an account switch is not a new shift. Then, BEFORE any other work:
1. **Preflight**, quickly, and fix whatever you can yourself: everything in the config's kickoff checks, plus: server access works, tests run, git is clean enough to snapshot, disk space, and the machine will stay awake (on macOS: `pmset -g assertions`).
2. **Collect everything only the owner can do**, in one go: logins or 2FA codes, approvals, missing credentials or test data, decisions, and every item left under "Needs you" from the last report. Also anything you can already see the queue will need tonight.
3. **Ask once, as one short numbered list**: what to do, where, and why each one matters. The LAST item is always: "How long should I wait between cycles? (e.g. 1m, 5m, 15m)". Then WAIT for the owner's answer. This is the only time in the night you wait.
4. Write "Shift started: <YYYY-MM-DD HH:MM>", "Wait: <the owner's answer>" (if they didn't give one, use 1m), and what the owner did or skipped to the report. Anything skipped goes under "Needs you" and its work gets skipped until morning.
If there's nothing else to ask, still ask the wait question alone, then write the lines and go.

After kickoff: never ask again and never wait. New things that need the owner go under "Needs you".

## Start of every cycle

1. Read the report. It is your memory between cycles and after restarts.
2. Read the handoff for the item you're on.
3. Pick the most valuable unblocked item below and do real work on it.

## Work queue: strict order, plans → bugs → improvements

Always do the highest tier that has an unblocked item. Blocked = needs the owner; it goes under "Needs you" and you move on.

### Tier 1: Plans. Finish them first.
Plans are: files matching the config's plan pattern (default `*PLAN*.md`), the "next steps" in each handoff, and every proposal the owner approved. Work through each plan's steps in order and ship them through the deploy routine. Tick off done steps in the plan file itself (date + commit). Skip steps blocked on the owner (data, a decision, money). Files named `*IDEA*.md` are not plans: don't build them. Respect the config's plan exceptions.

### Tier 2: Bugs
1. **Reported bugs** from every bug source in the config (an error log or tracker, user "report a problem" forms, issue lists). Worst first: most users hit, money/data/login, newest. For each one, reproduce it, find the root cause, fix it with a test, and ship it. Mark it fixed the tracker's own way, and only after the live check passes. Can't reproduce it, or it needs the owner? Leave it open and say why under "Needs you". Never mark something fixed that you didn't fix.
2. **Bug hunt and audits.** Find bugs before users do: run every test suite, read the server logs for errors, audit for security holes (logins, permissions, injection, exposed secrets, open endpoints) and for features that don't work the way a user expects. Fix each one with a test and ship it. List what you can't fix, by severity.
3. **Reliability:** backups ran AND restore (to a scratch copy), SSL certs and domain expiry, disk space, every service up.
4. **Upgrades:** dependencies with security fixes, one at a time, tests after each, roll back what breaks.

Check Tier 1 and Tier 2 again at the start of every cycle: new reports can arrive at any time.

### Tier 3: Improvements (only when Tiers 1-2 are empty)
Do the config's own improvement items first, then:
- **UI/UX and new features:** use the app the way its real users would (every language it supports, phone and desktop). Find what's slow, confusing or missing. Build the best ones, take before/after screenshots and ship them. Keep each change small, so it's easy to roll back.
- **Speed:** the slowest pages and queries (indexes, caching, image sizes). Measure before and after.
- **Tests:** every bug fix gets a test that would have caught it. Add tests to the riskiest untested code (money, permissions, user data).
- **Data quality:** duplicates, missing fields, broken values. Report them; never delete or merge real records yourself.
- **Website and SEO:** broken links, missing meta and alt text, mobile layout, page speed.
- **Accessibility and language:** RTL/translation bugs, contrast, keyboard use.
- **Docs:** keep every handoff accurate, so any agent can pick up the work cold.

## Never stop

There is always more work. When every item looks blocked or done:
- Rerun the bug hunt, the audits and the reliability checks. Code changed since the last pass, and a fresh look finds new things.
- Search the code and handoffs for "TODO", "later" and "not done", and do those.
- Look at the last day of logs for any error that's new.
- Pick the most-used page and make it measurably better.
Only end a cycle having done real work, and say in the report what the next cycle will do.

## Hard rules: never break them

- Never message customers, users or staff, never post publicly, never spend money.
- Never touch anything on the config's never-touch list. Never reboot a machine.
- Never delete real data. A database change must be additive (new columns/tables) and preceded by a backup.
- Decisions only the owner can make: write them under "Needs you" in the report and move on.
- Don't claim anything works unless you ran it. Report real test output.
- Anything that would contact people (emails, messages, notifications) ships switched OFF. The owner switches it on.

## Deploy routine

The config's **deploy mode** decides what goes live:
- `none`: build and test everything on a test copy. Nothing goes live, and changes are left deploy-ready with exact steps.
- `bugfixes`: bug fixes go live through the routine below; features and UI changes wait as proposals.
- `all`: every change goes live through the routine below.

Going live, always in this order:
1. **Snapshot live first:** copy the code that's actually running and commit it as `live-before-<what>` (tag it). Git history is only a safety net if it matches what's live. Back up the database if the change touches it.
2. **Diff** your change against that live snapshot, not just git HEAD. Ship only your intended changes.
3. **Test:** all tests pass, plus a test for what you changed.
4. **Deploy** the one change with the config's deploy steps. Restart only the service it belongs to.
5. **Smoke test live right away** with the config's smoke checks, and watch the logs for new errors for 5 minutes.
6. **Anything wrong: roll back at once** (the config's rollback steps, or re-deploy the `live-before` tag and restore the DB backup), then re-run the smoke test.
7. **Log it** in the report under "Deployed": what, why, commit, the exact rollback command.
One change per deploy. Never deploy a change you couldn't smoke test. Prefer the config's quiet hours.

## End of every cycle

Update the item's handoff, then the report:
- **Deployed:** each change: what, why, commit, rollback command, smoke-test result.
- **Reported bugs:** each one handled: fixed + deployed + marked fixed, or still open and why.
- **Done (not deployed):** with the reason it isn't live yet.
- **Needs you:** decisions and approvals.
- **Proposals:** one line each, with the screenshot path.
- **Next:** what the next cycle will pick up.

Keep the report short enough to read in 2 minutes.

**Then schedule the next cycle using the owner's wait**, read from the latest "Wait:" line in the report. When running under self-paced `/loop`, call ScheduleWakeup with exactly that delay in seconds (minimum 60, maximum 3600), even when there's nothing to watch. Ignore the tool's usual 20 to 30 minute default for idle ticks: the owner chose the wait. If `/loop` was started with a fixed interval (e.g. `/loop 5m ...`), that interval wins and you don't schedule anything.
