# VPH integration — scenario registry

Drafted Nov 30, 2026 (pass 2) per INTEGRATION.md. Each scenario: the trigger, the expected state in **every** surface, the evidence that proves it, and where it stands tonight.

Surfaces: **Planner** = Master Planner, VPH list. **Cal/TT** = Cal.com + TickTick blocks (the existing booking sync owns these; this build doesn't write them). **Dash** = VPH Dashboard + the shoot profile (vault `VPH/Projects/shoot-*.md`). **Clip** = Clip Resolved.

Status key:
- **PASS-live** — proven tonight against the real systems (planner, vault, Box, Gmail), with readback.
- **PASS-dry** — proven tonight on real data without writing (dry-run), or with the real screen code on real data in a browser.
- **PASS-test** — proven by automated tests (Clip Resolved test suite, temp folders).
- **BUILT** — code path exists and is exercised by a neighbouring passing scenario, not yet triggered by a real event.
- **GAP** — not built; stated precisely.
- **BLOCKED** — can't be done from here; reason stated.

IDs used below: `pid` = planner shoot item id (the shared key); `ref` = `imessage:<guid>` / `gmail:<id>`.

## A. Intake — Trish texts (iMessage)

| # | Trigger | Planner | Cal/TT | Dash / profile | Clip | Evidence | Status |
|---|---|---|---|---|---|---|---|
| A1 | Trish texts a to-do ("can you fix the pixelated start and upload to Box") | New item, title = the to-do, notes quote her text + time, link `imessage:<guid>`, tag intake | — | Inbox shows the text; item appears under "Planner items tied to this text" | — | Planner readback of `vph-intake-<guid>`; dry-run log on the real Nov 23 text | PASS-dry |
| A2 | Trish sends 3 texts within 10 min about one thing | ONE item, all three guids linked | — | Same | — | Burst grouping in intake; refs list | PASS-dry |
| A3 | Trish texts chit-chat / thanks / "you on your way?" | Nothing filed | — | Text shows in Inbox only | — | Dry-run classified 4 real texts fyi/none | PASS-dry |
| A4 | Trish texts a new booking ("Golden Hour Bakery, Thu Dec 10 2pm, reel + stills") | `📸 Golden Hour Bakery — Thu Dec 10` (due Dec 10 14:00) + steps (reel, stills, invoice) + "Confirm the Golden Hour Bakery shoot with Trish" item | No block (GAP, see G9) | New profile `shoot-vph-golden-hour-bakery-2026-12-10.md`, `planner_id` set, Box `Community Stories/Golden Hour Bakery - Pleasant Hill, CA/{…Reel, …Stills}`; Shoots board: Booked + Planner ✓ + Box folder ✓ | Appears in the import picker with brief | Dry-run on a booking text produced all of it; same creation path PASS-live in B1 | PASS-dry |
| A5 | Trish texts about a shoot that already has a profile ("can we move Golden Hour to 3pm?") | Added to the open shoot/confirm item (no new item); date not changed by a text | — | Profile unchanged until Jonny/the booking changes it | — | existing-item attach path (A9) | BUILT |
| A6 | Trish texts a question needing an answer | Item "Reply to Trish: …" | — | Inbox: "✎ reply drafted" badge; Suggested reply card with Open in Messages / Copy / Discard | — | Dry-run draft text; screen proven with sample draft | PASS-dry |
| A7 | Trish sends only a photo/attachment | Classified on "[attachment: name]" + thread; usually fyi | — | Text with ▣ attachment in Inbox | — | Code path | BUILT |
| A8 | The same text is seen again on the next run | No duplicate | — | — | — | Watermark + stable id `vph-intake-<guid>` + ref search | PASS-live (re-runs made no duplicates) |
| A9 | Text is about an item already open (e.g. December Zoom) | Message appended to that item's notes + link added, no new item | — | Inbox links it | — | Dry-run: Dec brief email attached to "Pick a December Zoom time with Trish" | PASS-dry |
| A10 | Another agent (Syd/jackie sweep) already filed it | Nothing new; intake sees its ref in notes/links | — | — | — | Dry-run: `gmail:1a1e518367c8bca1` skipped as already filed | PASS-dry |
| A11 | Messages database unreadable (Full Disk Access lost) | `⚠️ VPH automation stopped working: intake` | — | Automations card red with the reason; Texts section falls back to the vault log, marked NOT LIVE | — | Terminal run without FDA → intake failed with "needs Full Disk Access" + alert (dry) | PASS-dry |
| A12 | Mac asleep for 8 hours, 5 texts arrive | All 5 processed on wake, in order, nothing skipped | — | — | — | Watermark only advances after each is filed | BUILT |
| A13 | Intake starts for the first time | Nothing back-filed; watching from that moment | — | — | — | Live: "started watching Trish's texts after message #375155", 9:51 PM PT | PASS-live |

## B. Intake — email, manual, other channels

| # | Trigger | Planner | Cal/TT | Dash / profile | Clip | Evidence | Status |
|---|---|---|---|---|---|---|---|
| B1 | Jonny presses **+ New shoot** in the dashboard | `📸` item + steps per deliverable + invoice step | GAP (G9) | Profile created, Box skeleton, ids both ways; form says what was made | In picker | Live self-test through the same `create-shoot` path: profile + planner item + steps + Box folder, then cleaned up; form posts verified on screen | PASS-live |
| B2 | Trish emails a request | Item with `gmail:<id>` link | — | Inbox email + linked item | — | Same path as A1 | BUILT |
| B3 | Trish emails something needing a reply | Item + suggested reply | — | Reply card with **Open in Gmail**; a real Gmail draft sits in the thread | — | Live: a draft created in the real Dec-brief thread, addressed to Trish, label DRAFT only, then discarded (removed) | PASS-live |
| B4 | Brigitte (Paradise) emails a deadline | Item with `due` only if a date is stated | — | — | — | Model rule: never invent dates | BUILT |
| B5 | BILL / Cal.com email | Not intake (money watch / booking sync own them) | — | — | — | Excluded in the query | PASS-dry |
| B6 | Jonny's own sent email | Not intake | — | — | — | `-from:me` | PASS-dry |
| B7 | Gmail sign-in expired | `⚠️ … stopped working: intake` (and money, replies) | — | Automations card red | — | Failure path shared with A11 | BUILT |
| B8 | Model (Claude) can't run | Item still filed by keyword rules, labelled "classified by simple rules — check it"; no draft; one alert | — | — | — | `rules_classify` path | BUILT |
| B9 | A booking email with no date ("let's set up a shoot with X") | `📸 X` undated + steps | — | Profile with no date (file name without date), Box folder (stories) | In picker, marked undated | Undated path in ensure_profile | BUILT |
| B10 | Manual add with a name that already has a profile | No new profile; blanks filled; linked | — | — | — | match_profile requires every word of the shorter name; ties refuse | BUILT |

## C. Shoot lifecycle

| # | Trigger | Planner | Cal/TT | Dash / profile | Clip | Evidence | Status |
|---|---|---|---|---|---|---|---|
| C1 | Planner-born shoot (a `📸` item someone added by hand) | Steps added under it | — | Profile created from it (or the existing file linked), Box skeleton | In picker | Live: Light Up the Night (existing file linked, 4 steps, Box `Pleasant Hill Events/Light Up the Night 2026`) | PASS-live |
| C2 | Booking-page file appears (Trish books on vph.jonnyearl.com) | `📸` item + steps created and linked | Booking sync makes TickTick blocks (existing) | File gets `planner_id`, Box skeleton | In picker | Upcoming-unlinked branch of profiles | BUILT |
| C3 | Profile exists, planner item exists, names match but no link | Linked, not duplicated | — | `planner_id` written | — | Light Up the Night | PASS-live |
| C4 | Two `📸` items match one profile | Nothing linked; alert | — | — | — | ambiguous branch | BUILT |
| C5 | Profile shot (Clip imported) | Shoot item untouched (steps are deliverables) | — | `shot: yes`, `profile_status: shot`, `media_verified`, Media verified chip | Writes the fields | Clip tests (temp vault) | PASS-test |
| C6 | Shoot never happens (no-show) | Item stays open, past due → planner's own overdue nudge | — | `expected`, Booked column, past date | Still listed in picker (ranked low) | — | BUILT |
| C7 | Event rained out and rescheduled, planner updated, file not | Planner keeps Dec 2 | — | Card shows Dec 2 (open planner item outranks the old "cancelled" register line); alert says the file still says Nov 21 | — | Live: real Light Up the Night case; alert filed, card verified on Dec 2 | PASS-live |
| C8 | Off-book shoot via Clip "new shoot" with client Visit Pleasant Hill | Item + steps within 5 min | — | `pending` → real id; Box skeleton | Picks up the real id on next pass | Clip test (pending → real id) + engine pending branch | PASS-test / BUILT |
| C9 | Off-book personal shoot via Clip (no client) | Nothing filed as VPH; one alert asking | — | — | Profile exists (`planner_id: pending`) | Engine refuses to guess | BUILT |
| C10 | Linked planner item deleted by someone | Not re-created; alert | — | — | — | missing-item branch | BUILT |
| C11 | Shoot with `deliverables: stills` only | Only "Deliver stills to Box" + invoice steps | — | Only a Stills subfolder | — | Live self-test (stills only) | PASS-live |
| C12 | Event coverage shoot | Same steps | — | Box under `Pleasant Hill Events/<Event> <Year>`; existing year folder reused | — | Live (Light Up the Night 2026, next to the existing 2025 folder) | PASS-live |
| C13 | Client already has a Community Stories folder (repeat client) | — | — | Existing `<Client> - Pleasant Hill, CA` reused; missing subfolders added | Delivers into it | norm-match like Clip's | BUILT |
| C14 | Profile file name collides | New file gets `-2` | — | — | Same rule in Clip | Both sides | PASS-test |
| C15 | Two shoots same day | Each its own profile/item | — | — | Picker shows both for that day, pre-selects neither | Clip ranking test | PASS-test |

## D. Reschedule / cancel propagation

| # | Trigger | Planner | Cal/TT | Dash / profile | Clip | Evidence | Status |
|---|---|---|---|---|---|---|---|
| D1 | Trish moves a booking on her page | Shoot item due date follows the calendar | Booking sync moves the TickTick blocks (existing) | Page updates file date/time; card moves | Picker shows new date | Booked-date branch (cal_booking_uid present → planner follows) | BUILT |
| D2 | Trish cancels a booking | Item stays, alert "close or archive it" | Booking sync removes blocks (existing) | `profile_status: cancelled`, hidden from her page | Not offered as cancelled | cancel branch | BUILT |
| D3 | Jonny changes the planner date of an unbooked shoot | Planner date stands | — | Alert: planner vs file differ (no guess) | — | Light Up the Night alert | PASS-live |
| D4 | Jonny edits the file date of an unbooked shoot | Alert (no guess) | — | — | — | Same | PASS-live |
| D5 | Reschedule by text from Trish | Message added to the shoot item; nothing moved | — | — | — | Never moves dates from a text | BUILT |
| D6 | Cancel then re-book same business | New booking → same profile matched by name/date or a new one | — | — | — | — | BUILT |
| D7 | Booking moved to a day Jonny protected | Existing booking-sync rules (not this build) | — | — | — | — | GAP (out of scope) |

## E. Clip Resolved import attachment

| # | Trigger | Planner | Cal/TT | Dash / profile | Clip | Evidence | Status |
|---|---|---|---|---|---|---|---|
| E1 | Card import, one profile on the filming day | — | — | After import: `media_verified: yes`, files count, manifest path, Media verified chip | Picker pre-selects it; `planner_id` on ShootGroup, ProjectRecord, link file, offload manifest | Clip tests | PASS-test |
| E2 | Two profiles on the filming day | — | — | — | Picker lists both, pre-selects neither | Clip tests | PASS-test |
| E3 | No profile on that day | — | — | — | Nearest dates first; "New shoot" fallback | Clip tests | PASS-test |
| E4 | Vault unreachable at import | — | — | — | Imports as today; queue file + visible "Not linked to a shoot yet" line | Clip tests | PASS-test |
| E5 | Profile still `pending` at import | — | — | Real id arrives within 5 min | Re-reads the id from the file; manifest/records get the real id | Clip tests | PASS-test |
| E6 | Clips added to an existing project | — | — | — | Uses the project's existing link (no picker) | Clip agent report | PASS-test |
| E7 | Delivery to Box from Clip | Step closes (via F1) | — | — | Delivers into `box_folder_path`; stops with a plain reason if the folder isn't there | Clip tests | PASS-test |
| E8 | Export finished (B-roll render passes checks) | — | — | `export_ready` + time on the profile | Writes it | Clip tests | PASS-test |
| E9 | Picker in the real installed app on a real card | — | — | — | — | **Not done**: branch not merged or installed (see BUILD-RESULT-2 §4) | BLOCKED |
| E10 | A shoot created from a Trish message shows in Clip's picker before the shoot day | — | — | Profile exists (A4) | Lists `shoot-*.md` profiles | A4 + Clip listing test | PASS-dry / PASS-test |

## F. Upload / delivery evidence

| # | Trigger | Planner | Cal/TT | Dash / profile | Clip | Evidence | Status |
|---|---|---|---|---|---|---|---|
| F1 | Stills uploaded into the shoot's Stills folder, Box confirms upload | "Deliver stills to Box" **done**, evidence `{source: box, source_id: folder, at, note}`, completedBy stamped | — | `stills_exported: yes`; all owed in → `profile_status: delivered`, `delivered_at`, `delivery_evidence`, `invoice: not sent` | — | Live self-test, planner readback of completionEvidence | PASS-live |
| F2 | File still uploading | Step stays open | — | Nothing claimed | — | Only Box-confirmed files count | BUILT |
| F3 | Field set to yes by hand / older watcher, no Box confirmation | Step stays open; profile not "delivered" | — | — | — | Delivery requires Box's own confirmation | BUILT |
| F4 | Partial delivery (B-roll in, reel not) | B-roll step done, reel step open | — | Not delivered yet | — | per-kind | BUILT |
| F5 | All deliverables in | Invoice step marked next with a READY note | — | Delivered | — | Live self-test | PASS-live |
| F6 | Box Drive signed out | `⚠️ … stopped working: delivery` | — | Automations card red | Clip shows its own Box message | failure path | BUILT |
| F7 | Shoot's Box folder deleted/renamed | Alert "Box folder is gone" | — | — | — | branch | BUILT |
| F8 | Files dropped in the client folder root, not a kind subfolder | Not counted (kind unknown) | — | — | — | Only kind subfolders count | BUILT |
| F9 | Delivery email to Trish sent | — | — | Deliverables screen: "Delivered · proven" (pass-1 rule, unchanged) | — | pass 1 | PASS-live (pass 1) |
| F10 | Box shared link | — | — | — | — | Needs Box API sign-in (Box Drive gives no links) | GAP |

## G. Money

| # | Trigger | Planner | Cal/TT | Dash / profile | Clip | Evidence | Status |
|---|---|---|---|---|---|---|---|
| G1 | Jonny sends "Invoice 2026-#### - Visit Pleasant Hill" | `💵 Payment watch — Invoice #### ($)` waiting, linked to the email | — | Invoices screen: sent | — | Live: #4119, #4102, #4101 | PASS-live |
| G2 | BILL "received your invoice" | Watch stays open, notes current state | — | received | — | Live (#4119 state received) | PASS-live |
| G3 | BILL advances funds early (financing) | Watch stays open; notes "advanced, not the client's payment" | — | "advanced" chip, not paid | — | Live (#4119 $213.40 advanced) | PASS-live |
| G4 | "Visit Pleasant Hill paid you" / "Payment received in full" | Watch **done** with the BILL email as evidence; `💸 Trish's share of Invoice #### — owed` opened, high | — | paid | — | Code path; no invoice has been paid since go-live yet | BUILT |
| G5 | Jonny pays Trish her share and marks it done | Share item done (his note) | — | Invoices screen: "share paid out" | — | pass-1 rule reads done share items | BUILT |
| G6 | Invoices paid before go-live, no share record | ONE review item listing all 13 | — | — | — | Live | PASS-live |
| G7 | Invoice draft in Gmail | No watch yet | — | draft | — | Not sent | PASS-dry |
| G8 | Same invoice seen again | No duplicate (stable id) | — | — | — | Re-runs | PASS-live |
| G9 | New booking → calendar/TickTick block for non-Cal shoots | — | **Not made** | — | — | This build does not write TickTick or Cal; only Cal.com bookings get blocks from the existing sync | GAP |
| G10 | Shoot delivered → invoice line drafted | Invoice step marked next | — | `invoice: not sent` | — | Drafting the invoice itself is the invoice run's job | GAP (invoice run) |
| G11 | Share amount | Never guessed ("not recorded anywhere yet") | — | — | — | — | PASS-dry |

## H. Suggested replies

| # | Trigger | Planner | Cal/TT | Dash / profile | Clip | Evidence | Status |
|---|---|---|---|---|---|---|---|
| H1 | Draft for a text | Item notes say a reply is drafted | — | Card: editable text, Open in Messages (opens Messages to Trish with text, also copied), Copy, Discard | — | Screen verified (sample draft, real thread) | PASS-dry |
| H2 | Draft for an email | Same | — | Open in Gmail opens the thread with the real Gmail draft; edits copied | — | Live Gmail draft create + readback | PASS-live |
| H3 | Jonny edits then opens | — | — | Edited text is what's copied / typed in | — | Screen posts verified | PASS-dry |
| H4 | Jonny discards an untouched email draft | — | — | Marked discarded; Gmail draft deleted | — | Live: "Discarded, and removed from Gmail drafts", Gmail 404 after | PASS-live |
| H5 | Jonny discards after editing the Gmail draft in Gmail | — | — | Marked discarded; Gmail draft left (it's his now), message says so | — | Body-compare branch | BUILT |
| H6 | Jonny sends his reply in Messages | Item **done** with the chat.db message as evidence | — | Draft marked replied | — | replies automation | BUILT |
| H7 | Jonny sends from Gmail | Item done with the Sent message id | — | Draft replied | — | Same | BUILT |
| H8 | Nothing is ever auto-sent | — | — | — | — | No send call exists in `vph_auto.py` (grep: only drafts.create / drafts DELETE) | PASS-dry |
| H9 | Draft wouldn't promise what isn't established | — | — | — | — | Real dry-run drafts asked ("let me check my schedule… do you have the address?") | PASS-dry |
| H10 | Whether Messages pre-fills the text from the link | — | — | — | — | Not checked (would have opened Messages over Jonny's work); text is always copied too | NOT CHECKED |

## I. Failure, offline, conflicts

| # | Trigger | Planner | Cal/TT | Dash / profile | Clip | Evidence | Status |
|---|---|---|---|---|---|---|---|
| I1 | Planner unreachable | Nothing writable | — | macOS notification; run record marks all failed; Automations card red; Actions section NOT LIVE (pass 1) | Clip unaffected | ABORT path | BUILT |
| I2 | Planner revision changed mid-write (409) | Re-read and retry; no lost write | — | — | — | write() | BUILT |
| I3 | Planner write accepted but response lost | Same request id replays safely | — | — | — | request ids, stable record ids | BUILT |
| I4 | Vault file edited by Clip at the same moment | Re-read right before write; only job-block lines touched | — | — | — | update_profile | BUILT |
| I5 | Suggested-replies note damaged | Intake/replies fail loudly; note not overwritten | — | — | — | load_drafts raises | BUILT |
| I6 | Two engine runs overlap | Second skips (lock) | — | — | — | flock | PASS-live (app-triggered + scheduled runs) |
| I7 | An automation fails then recovers | Alert opened, then completed by the engine with "ran cleanly again" evidence | — | Card green again | — | close_recovered | BUILT |
| I8 | The MacBook is off for a day | n8n supervisor files "not running" alerts | — | Card shows last run time | — | n8n check logic tested against the real run record (healthy → nothing; failed/unreadable → alert) | PASS-dry (n8n not imported: BLOCKED) |
| I9 | Box Drive refuses folder creation | Profile + item made, `box_status: blocked — reason`, alert; retried each run | — | Card chip "Box: <reason>" | — | branch | BUILT |
| I10 | Conflicting date edits from two agents | Alert, no change | — | — | — | D3 | PASS-live |
| I11 | Dashboard data source fails | Section keeps last copy, labelled NOT LIVE with time + reason (pass 1) | — | — | — | pass 1 | PASS-live (pass 1) |
| I12 | Engine crashes with an unexpected error | That automation marked failed with the error; others still run; alert | — | — | — | per-automation try | BUILT |
| I13 | Test/fixture shoot left behind | — | — | — | — | Self-test archived (recoverable, trash id 48c1df38…), file + Box folder removed | PASS-live |

**Count:** 99 scenarios. PASS-live 25 · PASS-dry 18 · PASS-test 12 · BUILT 38 · GAP 4 · BLOCKED 1 · NOT CHECKED 1 (a row with two statuses is counted by its first).

The integration is **not yet "integrated" by INTEGRATION.md's bar**: the BUILT rows pass once a real event exercises them; the GAP rows (TickTick/Cal blocks for non-Cal shoots, Box shared links, invoice drafting, watch automations), E9 (Clip picker not merged/installed) and I8 (n8n supervisor not imported) are the stated blockers.
