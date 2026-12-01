# VPH automations — WORKFLOWS

Built Nov 30, 2026 (pass 2). Every automation below is **live** on Jonny's MacBook unless marked otherwise.

## Where they run, and why not all in n8n

| Layer | What | Where |
|---|---|---|
| **Executor** | `automation/vph_auto.py` — the five automations below | Jonny's MacBook, launchd job `com.jonnyearlmedia.vphdashboard.automation`, every 5 min + at login. Installed and kept installed by VPH Dashboard.app. |
| **Supervisor** | Five n8n workflows (`n8n/vph-*.json`) — one per automation | n8n (n8n.jonnyearl.com) — **delivered as import files, not imported** (see below). |

The work itself has to run on the MacBook: Trish's texts are only in this Mac's Messages database (needs this Mac's Full Disk Access), Box is reached through Box Drive on this Mac, and the Gmail sign-in with draft permission lives here. n8n runs on jackie's VM, which can reach none of those. So n8n is the always-on **supervisor**: it reads the engine's run record from the vault every 15 minutes and files a planner alert if an automation failed or went quiet — which is the case the Mac itself can't report (Mac off/asleep/job dead). This is the "named service where n8n genuinely doesn't fit" case from INTEGRATION.md.

**n8n import status: blocked.** n8n's API at n8n.jonnyearl.com answers `401 Unauthorized` without an API key, no n8n key exists on this Mac or the planner Mac, and n8n's server (jackie's VM) accepts no inbound connections, so its CLI import route (the one jackie uses) can't be reached from here. To turn them on: in n8n, create one **Header Auth** credential named `Shared AI Memory API (Bearer)` (header `Authorization`, value `Bearer <a Shared AI Memory API key with planner + vault read>`), import the five files, pick that credential on the three HTTP nodes in each, and activate. jackie can do this with `n8n import:workflow --input=vph-*.json` + `publish:workflow` the same way as the tranche workflows. The JSON's request shapes were checked live against the real API from this Mac (`/workspace/call vault.read` of the run record returns it; `/tasks/call state.get` and `records.create` are the same calls the engine makes).

## Shared rules (all six)

- **One home per fact.** Work state → Master Planner (VPH list). Shoot profile → vault `Knowledge/VPH/Projects/shoot-*.md` job block. Files → Box. Drafts → vault `Knowledge/VPH/Communications/Suggested replies.md` (+ real Gmail drafts). Run health → vault `Knowledge/VPH/System/Automation runs.md`. Only watermarks are machine-local (`~/Library/Application Support/VPH Dashboard/automation-state.json`).
- **The shared key is the planner id.** Profile `planner_id` ↔ planner shoot item id ↔ Clip Resolved link/manifest ↔ Box folder (`box_folder_path` on the profile).
- **Idempotent.** Every planner record the engine makes has a stable id (`vph-shoot-…`, `<shoot id>--broll`, `vph-intake-<message id>`, `vph-inv-<n>-payment-watch`, `vph-auto-alert-…`), and intake de-duplicates on the source reference (`imessage:<guid>`, `gmail:<id>`, in the item's links *and* notes, so other agents' sweeps see it too). Re-running never makes a second copy.
- **Writes are guarded.** Planner writes carry `expected_revision` + `request_id`; a 409 re-reads and retries. Profile edits re-read the file right before writing and only change lines inside the job block (Clip Resolved, the booking page and the older Box watcher write these files too).
- **Never sends.** There is no send call anywhere in the engine. Email replies become Gmail *drafts*; text replies are stored text the app opens in Messages for Jonny to send himself.
- **Fails loudly.** Each automation runs separately; one failing doesn't stop the others. A failure files a planner alert item `⚠️ VPH automation stopped working: <name>` (one per automation, updated not duplicated) and closes it itself, with evidence, when the automation works again. Conflicts it won't guess about (two matching shoots, a date disagreement, a no-client hand-made shoot) file `⚠️ VPH automation: …` items once per problem. **If the planner itself is unreachable** no item can be filed there, so the engine shows a macOS notification, marks every run failed in the vault run record, and the dashboard's Automations card turns red; the n8n supervisor (once imported) also alerts.
- **Model use.** Classification and drafts use Claude through this Mac's own Claude Code sign-in (`claude -p`, Sonnet, no tools, no hooks, no MCP, nothing saved). It is called only for a *new* message from Trish/VPH email — a handful a day. If the model can't run, intake still files the item by simple keyword rules, labels it "classified by simple rules — check it", makes no draft, and files an alert.

---

## 1. Profiles — profile-first shoot creation

| | |
|---|---|
| **Trigger** | Every 5 min; also immediately from the dashboard's **+ New shoot** button, and from intake when a message is a booking. |
| **Inputs** | (a) open `📸` items in the planner's VPH list with no profile; (b) profile files with `planner_id: pending` (Clip Resolved's "new shoot"), or upcoming files with no planner link (booking page files); (c) intake bookings; (d) the dashboard form. |
| **Outputs** | One profile file `VPH/Projects/shoot-vph-<name>-<date>.md` (job block + `## Brief` + `## Sources`, `show_on_vph_page: no` until Jonny/the booking says otherwise); one planner shoot item `📸 <name> — <day>` with a **step per deliverable owed** (`Deliver B-roll to Box`, `Deliver the reel to Box`, `Deliver stills to Box`) plus `Invoice this shoot`; one **Box folder skeleton** named from the profile — Community Stories: `<Name> - Pleasant Hill, CA/{<Name> Broll, <Name> Community Stories Reel, <Name> Stills}`; events: `Pleasant Hill Events/<Event> <Year>/{B-Roll -, Reel -, Stills - …}`. An existing folder for that client/event is reused, never duplicated. New profile fields: `planner_id`, `profile_status` (expected/shot/delivered/cancelled), `box_place`, `box_folder_path`, `box_status`, `source`. |
| **Propagation** | A booked shoot's calendar is the truth: if the profile (updated by the booking page) has a different date than the planner item, the planner due date moves. A cancelled booking marks the profile `cancelled` and files an alert to close the planner item (never deleted). |
| **Failure behavior** | Box Drive missing/not signed in/refuses → profile and planner item still made, `box_status: blocked — <reason>`, alert filed, folder made on the next run once Box is back. Two candidate files for one shoot, or a date disagreement on an unbooked shoot → alert, nothing changed. A Clip-made profile with no client → alert ("set client: Visit Pleasant Hill if it's VPH"), nothing filed as VPH. Planner item deleted under a linked profile → alert, no silent re-create. |
| **Verified** | Live: Light Up the Night's planner item got its 4 steps + Box folder `Pleasant Hill Events/Light Up the Night 2026` (3 subfolders), ids written both ways; the real Nov 21 vs Dec 2 disagreement filed an alert instead of a guess. Live self-test shoot via the same path as the dashboard button: profile + planner item + steps + Box folder created and linked (then removed). Dry-run: a booking text produced profile + `📸` item + Box skeleton + "Confirm the shoot" item + draft. |

## 2. Intake — texts & email → planner

| | |
|---|---|
| **Trigger** | Every 5 min. |
| **Inputs** | New messages from Trish in her 1:1 iMessage thread (chat.db, read-only; a burst of texts within 10 minutes is one intake) and new inbound VPH email (Gmail: from/to/cc Trish, Paradise Advertising, Brigitte; BILL and Cal.com mail excluded). Starts from the moment it went live (Nov 30, 9:51 PM PT) — no backfill. |
| **Outputs** | Model classifies: booking / action / reply needed / fyi / none. Action, booking and reply-needed → a planner item in the VPH list with the source attached (`links` entry + `REF: imessage:<guid>` / `gmail:<id>` in notes, the quoted message, time). If the message is about an item that's already open, it's **added to that item** instead of making a second one. Booking → the profile path (§1). Reply needed → a suggested reply (§5). Chit-chat/thanks/fyi → nothing filed. |
| **Failure behavior** | chat.db unreadable (Full Disk Access lost) or Gmail sign-in expired → intake marked failed, planner alert, retried every 5 min; watermarks only advance after each message is filed, so nothing is skipped. Model down → rules fallback (above). |
| **Verified** | Live first run initialized the watermarks. Dry-run replay of the last 16 days of real traffic: 6 Trish texts → 2 real to-dos ("Fix pixelated start of reel and upload to Box", "Send Trish a draft of the Osaka Marketplace reel"), 4 chit-chat skipped; an email another agent had already filed was recognized and skipped; the December brief email was attached to the existing "Pick a December Zoom time with Trish" item instead of duplicating it. |

## 3. Delivery — Box upload → delivered

| | |
|---|---|
| **Trigger** | Every 5 min. |
| **Inputs** | Each linked profile's `box_folder_path`; media files in its B-roll / reel / stills subfolders; Box Drive's own "uploaded" flag per file (the same answer Finder's cloud badge gives). |
| **Outputs** | For each deliverable kind with ≥1 file Box confirms uploaded: the profile field (`broll_exported` / `stills_exported` / `edited` for the reel) set to yes, and the planner step `Deliver … to Box` **completed with evidence** `{source: box, source_id: <folder>, at: <newest file time>, note: "N files confirmed uploaded…"}` (completedBy is stamped by the planner). When every owed kind is confirmed: profile `profile_status: delivered`, `delivered_at`, `delivery_evidence`, `invoice: not sent`, and the `Invoice this shoot` step is marked as the next step. Files still uploading are not counted. A "yes" typed in the file or set by the older folder-listing watcher is not enough to call a shoot delivered. |
| **Failure behavior** | Box Drive not signed in → failed + alert. A profile's Box folder disappeared → alert. |
| **Verified** | Live self-test: a test still dropped into the test shoot's Stills folder → step closed with Box evidence, profile marked delivered, invoice step became next. (Test removed afterwards.) |
| **Coexists with** | `com.jonny.vph-box-watcher` (older command-center job, every 30 min): it only ticks shoot-file fields from folder listings under Community Stories. Both only move forward; no conflict. |

## 4. Money watch — invoice, then payment (NO share step: Jonny ruling 2026-12-01 — the flow is invoice via BILL, Trish accepts, Jonny gets paid; no share arrangement exists and the engine must never create one)

| | |
|---|---|
| **Trigger** | Every 5 min. |
| **Inputs** | Gmail: Jonny's sent "Invoice 2026-#### - Visit Pleasant Hill" emails and BILL notices (received, financed/advanced, "Visit Pleasant Hill paid you", "Payment received in full") — the same parser the dashboard's Invoices screen uses. |
| **Outputs** | Sent and not yet paid: a payment watch item (status waiting, linked to the invoice email). Paid: that item completed with the BILL email as evidence. That is the whole flow. The old share step was removed 2026-12-01; the collector legacy share-paid-out state is now unreachable and treated as paid. |
| **Failure behavior** | Gmail sign-in expired / rate limited → failed + alert, retried. |
| **Verified** | Live: watches opened for #4119 ($220, BILL-advanced), #4102 and #4101; one review item for the 13 older paid invoices. |

## 5. Reply drafts

| | |
|---|---|
| **Trigger** | Made during intake; the close-the-loop check runs every 5 min. |
| **Inputs** | Intake that needs an answer; the thread; Jonny's own recent messages/emails to Trish as style samples. |
| **Outputs** | A draft in `VPH/Communications/Suggested replies.md` (JSON block) linked to its planner item. Email: also a real **Gmail draft** in the same thread (threaded headers, never sent). In the app (Inbox → the message): the draft in an editable box with **Open in Messages** (opens Messages to Trish with the text typed in, also copied), **Open in Gmail** (opens the thread where the draft sits; edits are copied), **Copy**, **Discard** (marks it discarded; deletes our Gmail draft only if it still holds our text — an edited one is Jonny's and stays). When Jonny's own reply appears (chat.db / Gmail Sent in the thread), the draft is marked replied and its planner item completed with that message as evidence. |
| **Never** | sent automatically. The engine has no send path. (Separately, the older command-center outbox job `com.jonny.vph-text-sender` sends only texts Jonny approved in `VPH/System/Outbox - texts.md`; this build doesn't touch it.) |
| **Failure behavior** | Gmail refuses the draft → the draft still shows in the app with the reason; alert filed. Drafts note damaged → intake/replies fail loudly instead of overwriting it. |
| **Verified** | Dry-run on real traffic produced drafts in Jonny's voice that ask instead of promising. App buttons verified on screen (see BUILD-RESULT-2.md). |

## 6. Ledger — delivered → billable line → Syd's invoice run

| | |
|---|---|
| **Trigger** | Every 5 min (catch-up sweep); also immediately when the delivery automation flips a profile to delivered. The hand-off fires on the last day of the month. |
| **Inputs** | Profiles with `profile_status` delivered / invoiced / paid; the profile's `rate` job field (default $110 when absent); the profile's `## Expenses` lines (`- what \| $amount \| YYYY-MM-DD \| receipt: ...`). |
| **Outputs** | One line per shoot in `VPH/Money/Invoice ledger.md`: date delivered, item (shoot + deliverables), title, planner_id, amount, status — the planner id is the dedup key, so a shoot never gets two lines. One reimbursement line per expense (same key + the expense text). New profiles are born with `rate: 110` in the job block. On the last day of the month, if uninvoiced lines exist: a Runs entry in the ledger plus one planner item `vph-invoice-run-<date>` handing Syd the lines and the total. Syd bills from the ledger (BILL + branded PDF + email, one pass) and flips each billed line to `invoiced <number>` herself — the ledger is the billing truth and there is no approval step. A shoot that was invoiced or paid before the ledger existed gets its catch-up line in that status, never as uninvoiced, so nothing is billed twice. |
| **Failure behavior** | Ledger file unreadable or unwritable → failed + alert, retried every 5 min. Lines are only ever appended and dedup is re-checked against the file on every run, so a retry can't duplicate. A profile with no planner id (or `pending`) is skipped — the profiles automation links it first. |
| **Verified** | Live self-test 2026-12-01: a throwaway delivered profile (rate $135, expenses $24 + $10.50, one malformed expense line) produced exactly 3 ledger lines at the profile's own rate, the malformed line was skipped, a second run added nothing, and the Dec 1 hand-off created the planner item with the $169.50 total plus the Runs entry. All test artifacts were then removed (profile deleted, lines stripped, item archived, hand-off state key cleared); the ledger itself stays in place, empty, as the billing truth. |

## Not built in this pass

- **Watch automations** from INTEGRATION.md (deadline early-warnings inside shoots, quiet-thread follow-up drafts). The planner's own overdue nudges still apply.
- **Clip Resolved `import.completed` / `export.ready` → planner.** Clip writes them into the profile's job block (`media_verified`, `media_files`, `media_manifest`, `export_ready`); the dashboard shows them on the shoot card. No planner step is closed from them (delivery is closed by the Box upload, per the contract).
