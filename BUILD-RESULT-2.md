# VPH Dashboard — pass 2 result (integration + automation)

Built Nov 30, 2026, 9:15–10:05 PM PT. Companion files: **WORKFLOWS.md** (each automation: trigger, inputs, outputs, failure behavior), **SCENARIOS.md** (99 scenarios with status), `n8n/` (import files), `screenshots/pass2/`.

## Summary

| # | Item | Result |
|---|---|---|
| 1 | Profile-first shoot creation (profile + Box skeleton at creation) | **Done, live.** Box write works through Box Drive from this Mac. |
| 2 | Automation workflows (intake, delivery, money watch, reply drafts) | **Done and live as a launchd engine on this Mac.** n8n part **blocked**: delivered as import files (n8n API unreachable from here). |
| 3 | Suggested replies in the app | **Done.** Verified with the real screen code on real data in a browser; **not checked on the real app window** (see below). |
| 4 | Clip Resolved picker + planner id + fallback | **Done on a branch, built, tests pass.** **Not merged / not installed** (blocked by another session's uncommitted edits). |
| 5 | SCENARIOS.md | **Done** — 99 scenarios. |
| — | App rebuilt + reinstalled; change log; vault docs | Done. |

---

## 1. Profile-first shoot creation — DONE (live)

One creation path (`ensure_profile` in `automation/vph_auto.py`) is used by every entry point: a `📸` planner item, a booking file in VPH/Projects, an intake booking, Clip Resolved's "new shoot" (`planner_id: pending`), and the dashboard's **+ New shoot** button. It produces, at that moment:
- the **profile** (vault `VPH/Projects/shoot-vph-<name>-<date>.md`: job block incl. type, date/time, location, deliverables owed, brief, sources, `profile_status: expected`, `show_on_vph_page: no` until Jonny/the booking says otherwise);
- the **planner shoot item** `📸 <name> — <day>` with one step per deliverable owed + "Invoice this shoot" (stable ids);
- the **Box folder skeleton**, named from the profile: Community Stories `<Name> - Pleasant Hill, CA/{<Name> Broll, … Community Stories Reel, … Stills}`; events `Pleasant Hill Events/<Event> <Year>/…`. Existing client/event folders are reused, never duplicated.
- `planner_id` (the shared key) + `box_place` / `box_folder_path` written into the profile; the profile linked on the planner item.

**Box write access: reachable.** Box Drive is signed in on this Mac and folder creation works both from the terminal and from the background job.

**How verified**
- Live, real data: Light Up the Night — the existing planner item got its 4 steps, the existing file got `planner_id` + Box fields, and `Pleasant Hill Events/Light Up the Night 2026/{B-Roll -, Reel -, Stills - Light Up the Night 2026}` was created (listed back from Box Drive). The real disagreement (file says Nov 21, planner says Dec 2 after the rain-out) filed an alert instead of a guess.
- Live self-test through the exact command the dashboard button runs: profile + planner item + steps + Box folder created and linked both ways (readback), then delivered (§2) and removed (planner archive is recoverable, trash id 48c1df38-99d1-4a14-8db1-11e1c355c55c; test file and empty Box test folder deleted).
- Dry-run on a booking-style text: model classified it as a booking → profile + `📸` item + Box skeleton + "Confirm the … shoot with Trish" item + a reply draft.
- The dashboard's Shoots board now joins cards by planner id: Light Up the Night shows **Dec 2, Planner ✓, Box folder ✓** (from the installed app's own collector run, 9:56 PM).

## 2. Automations — DONE as a Mac engine; n8n import BLOCKED

Engine: `automation/vph_auto.py`, run by `com.jonnyearlmedia.vphdashboard.automation` (installed by the app, every 5 min + at login). Five automations: profiles, intake, delivery, money, replies. Full spec in WORKFLOWS.md. All runs since go-live are OK (last checked 9:56 PM PT run: all five OK).

**Why the engine is on the Mac:** Trish's texts are only in this Mac's Messages database, Box is reached through Box Drive here, and the Gmail sign-in with draft permission lives here. n8n (jackie's VM) can't reach any of those.

**n8n — blocked, precisely:** `https://n8n.jonnyearl.com/api/v1/workflows` answers `401 {"message":"Unauthorized"}`; no n8n API key exists on this Mac or on the planner Mac (searched both); the n8n host is a Tailscale client that accepts no inbound connections, so its CLI import route isn't reachable from here. Delivered instead: five import-ready workflows in `n8n/` (one per automation) that act as the always-on **supervisor** — every 15 min they read the engine's run record from the vault and file a planner alert if that automation failed or went quiet (the one failure the Mac can't report itself: Mac off/asleep/job dead). Their check logic was run against the real run record: healthy → no alert; simulated failure → alert; unreadable record → alert. The request shapes are the same live calls the engine makes. A planner hand-off item for jackie to import them exists (`vph-handoff-n8n-supervisors`).

**Per automation**
- **Intake — live.** Watching from 9:51 PM PT (no backfill). Dry-run replay of 16 days of real traffic: real to-dos picked up, chit-chat skipped, an email another agent had filed recognized and skipped, the December brief email attached to the existing "Pick a December Zoom time" item instead of duplicating. No new Trish message has arrived since go-live, so no live intake item has been filed yet.
- **Delivery — live.** Self-test: a still dropped in the test shoot's Stills folder → planner step completed with `{source: box, …}` evidence (readback), profile delivered, invoice step marked next. Requires Box's own upload confirmation; a "yes" typed by hand or set by the older Box watcher isn't enough.
- **Money watch — live.** Payment watches created for invoices 4119 ($220, BILL-advanced), 4102, 4101; one review item for 13 older paid invoices with no record of Trish's share. The "paid → Trish's share owed" step is built but no invoice has been paid since go-live.
- **Reply drafts — live.** Gmail draft path proven for real: a draft created in the real December-brief thread (addressed to Trish, label DRAFT only), read back, then discarded through the app's Discard code — removed from Gmail (404 after). There is no send call in the engine.
- **Failure behavior:** each automation fails separately into a planner alert item that the engine closes itself on recovery; planner-down → macOS notification + vault run record + red Automations card. Verified: the no-Full-Disk-Access failure produced the "stopped working: intake" alert (dry-run).

## 3. Suggested replies in the app — DONE; real-window check NOT done

Inbox: messages with a draft show **✎ reply drafted**; a **Replies drafted** filter; the reader shows a **Suggested reply** card (editable) with **Open in Messages** (opens Messages to Trish with the text typed in, and copies it), **Open in Gmail** (opens the thread where the Gmail draft waits; edits are copied), **Copy**, **Discard**. Today has an **Automations** card (each automation's last run, red with the reason on failure, link to waiting drafts). Shoots has **+ New shoot** and profile chips. The Mac app gained the bridge for copy / discard / create-shoot and the Edit menu's Paste/Cut/Undo (for the text boxes).

**How verified:** the installed app's own data (collected by its background job) was rendered with the app's exact screen code in headless Chrome; no script errors; button clicks produce exactly the right requests to the app (`copy`, `open sms:+19258040978&body=…`, `draft discard`, `createShoot {…}`). Screenshots in `screenshots/pass2/`. The reply-card screenshot uses one **sample draft** added to a copy of the data for the preview only (file name says PREVIEW) because no real draft exists yet (no new message since go-live).

**Not checked:**
- **The real app window.** Jonny was working in DaVinci Resolve with a password prompt on screen; macOS doesn't paint a fully covered window, and I didn't pull the dashboard in front of him. The app is installed, running in the background, and its data is live.
- **Whether Messages pre-fills the text from the link** (would have opened Messages over his work). The text is always copied too, so pasting works regardless.

## 4. Clip Resolved — DONE on a branch; NOT merged or installed

Built by a helper in the Clip Resolved repo, following its AGENTS.md/CLAUDE.md/PRODUCT_LAW (active work lives in the `rebuild-2026-11` worktree). Commit **f06bc8f** on branch **`shoot-picker`** (worktree `.claude/worktrees/shoot-picker`, from rebuild-2026-11 @ 5be971b):
- Picker at the import confirmation step over the vault profiles (brief, date, location, deliverables; pre-selects only a single exact-day match).
- Pick stores `planner_id` + profile file + job_id on ShootGroup and ProjectRecord, in `.clip-resolved/vph_job.json`, and in the verified-offload manifest; Box delivery uses the profile's pre-made `box_folder_path`.
- After a verified offload: `media_verified`, `media_files`, `media_manifest`, `media_imported_at`, `profile_status: shot`; after a B-roll render passes checks: `export_ready`.
- "New shoot" fallback creates a profile with `planner_id: pending` (never overwrites; `-2` names), re-reads the real id later.
- Vault unreachable → imports as today + visible "Not linked to a shoot yet" queue.

**Tests (exact):** helper's run — `swift build` → Build complete; full pytest → **982 passed**; `swift test --filter ShootProfile` → **10 tests in 2 suites passed**; full `swift test` → 162 executed, 2 skipped, **2 failures** (`CardDeletionAndRunTests.testEveryShootChoiceRoundTripsAndMixesOnOneCard`, `testThePageSaysWhereEachShootGoesNotRowsOfSkipped` — already listed as failing at HEAD in Clip's STATUS.md). Re-checked by me in the same worktree: `swift build` → Build complete; `pytest tests/test_shoot_profiles.py` → **22 passed**; `swift test --filter ShootProfile` → **10 tests passed**.

**Blocked, precisely:** `rebuild-2026-11` has another session's uncommitted edits to the same files (AppModels.swift, AppStore.swift, BackendService.swift, ImportRun.swift, cli.py, STATUS.md…), so merging now would mix two sessions' half-finished work. Not installed, not tried on a real card. Planner hand-off item: `vph-handoff-clip-shoot-picker`.

**Contract note:** a Clip-made "new shoot" leaves `client` blank, which could be personal work. The engine therefore files a pending profile as VPH only when its client says Visit Pleasant Hill; otherwise it files one alert asking. (Clip could default the client to Visit Pleasant Hill in its VPH flow — not changed.)

## 5. SCENARIOS.md — DONE

99 scenarios across intake (texts, email, manual), shoot lifecycle, reschedule/cancel, Clip import, delivery evidence, money, replies, failure/offline/conflict — each with trigger, expected state in Planner / Cal-TickTick / Dashboard-profile / Clip, evidence, status. Tonight: 25 passed live, 18 passed on real data without writing, 12 passed in Clip's tests, 38 built and waiting for a real event, 4 gaps, 1 blocked, 1 not checked. **By INTEGRATION.md's bar the integration is not yet complete**; the stated gaps: calendar/TickTick blocks for shoots that don't come through Cal.com (this build writes neither), Box shared links (need the Box API sign-in, Box Drive gives none), invoice drafting (the invoice run's job), the "watch" automations (deadline early-warnings, quiet-thread follow-ups) — plus the n8n import and the Clip merge above.

## Files and systems touched

- Repo `~/Code/vph-dashboard`: new `automation/vph_auto.py`, `n8n/vph-{intake,profiles,delivery,money,replies}.json`, `WORKFLOWS.md`, `SCENARIOS.md`, this file, `screenshots/pass2/`; changed `collector/collect.py` (automation section, profile fields, join by planner id, rescheduled-event fix), `web/app.js`, `web/live.css`, `web/index.html`, `app/main.swift`, `build.sh`.
- `/Applications/VPH Dashboard.app` rebuilt + reinstalled (2026.11.30.2159); `~/Library/LaunchAgents/com.jonnyearlmedia.vphdashboard.automation.plist` (new, written by the app).
- `~/Library/Application Support/VPH Dashboard/`: `automation-state.json` (watermarks), `automation.log`, `automation-agent.log`, `model-work/` (empty working folder for model calls).
- Vault: `VPH/Projects/_Project file format.md`, `VPH/VPH.md`, new `VPH/System/VPH automations.md`, engine-written `VPH/System/Automation runs.md`, `VPH/Projects/shoot-vph-light-up-the-night-2026-11-21.md` (job-block fields only), `system/Change log.md` (entry 2026-11-30 22:03 PT). Not yet created: `VPH/Communications/Suggested replies.md` (appears with the first real draft).
- Planner (VPH list): steps under Light Up the Night; payment watches 4119/4102/4101; legacy share review; date-disagreement alert; two hand-off items.
- Box: `Community Engagement/Pleasant Hill Events/Light Up the Night 2026/` + 3 subfolders.
- `~/.claude/skills/vph-system/SKILL.md`: "not built yet" rule updated.
- Clip Resolved: branch `shoot-picker` (commit f06bc8f) only; `rebuild-2026-11` and main untouched.
