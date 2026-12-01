# VPH Dashboard — pass 3 result (the command-center action layer)

Built Dec 1, 2026, 11:05 AM–11:50 AM PT. Installed: **/Applications/VPH Dashboard.app (2026.12.01.1140)**, built by `./build.sh` (the bundle copies of `vph_auto.py` and the new `vph_actions.py` came from the build, nothing was hand-edited).

## Summary

| # | Item | Result |
|---|---|---|
| 1 | Action items: add, complete, re-bucket | **Done, verified in the real app window** |
| 2 | Replies: edit and Send from the app (text + email), send recorded | **Done.** Text send verified from the real window. Email send verified through the app's own helper. Both used self-addressed tests; nothing went to Trish. |
| 3 | Shoot card: expense, delivery draft, research, handoff page, current cut | **Done.** Current cut verified in the real window. The other four were verified through the app's helper. |
| 4 | Triggers: invoice hand-off now, re-run an automation, Box check for one shoot | **Done.** "Run now" verified in the real window. The invoice hand-off with real lines was only practice-run, because the real ledger has no uninvoiced lines. |

## How the action layer works

- **One route for every tap.** The page sends `{cmd:"action", name, args}` to the app. The app writes a request file into `~/Library/Application Support/VPH Dashboard/requests/`. A launchd job, `com.jonnyearlmedia.vphdashboard.actions`, watches that folder and runs `automation/vph_actions.py serve`. It writes the answer to `responses/<id>.json` and the app hands that back to the screen.
  - It runs under launchd for the same reason the collector and engine do: it gets this Mac's Messages-database, Box Drive and Messages-control standing.
  - Proven before building: a launchd Python job read chat.db and controlled Messages with no prompt.
- **Guarded writes, then a read-back.**
  - **Planner:** every write goes through `Planner.write` (expected_revision + request_id, re-read on conflict). Then a fresh `state.get` re-reads the item before the screen says "checked in the planner".
  - **Shoot profiles:** the file is re-read right before writing. If something else wrote it in between, the change is re-applied to the new text. Then it is read back.
  - **Suggested-replies note:** the engine and the app now share a lock. The engine merges its copy with what is on disk instead of overwriting it. Before this pass, a discard tapped in the middle of a run could be lost.
- **No private store.** After every successful action the app refreshes from the sources. The screen holds only what Jonny is typing (kept across refreshes so a refresh never wipes a half-typed box).
- **The send path is separate from the engine.** All send code lives in `vph_actions.py` and runs only on a tap. `vph_auto.py` (the 5-minute engine) never imports it, and its header still states it has no send path.
- **Every result shows on screen in plain words**: a toast at the bottom, plus the line under the button. A failure says why and what to do.

## 1. Action items — DONE

Actions view: quick-add card, "Drafts waiting to send", the calendar strip, and filters (All open · Intake — not sorted yet · Only Jonny · Agent does it · Schedule it · Waiting · No date · Done). Every item row has **Done ✓** (or **Reopen**) and the four bucket buttons.

- **Add:** title, note, bucket and an optional due date go to the VPH list.
  - Tagged `manual` + `bucket:<x>`, added by "Jonny (VPH Dashboard)", with a `manual:` source link.
  - "An agent does it" requires a **done-when** before it saves (Addendum 4's done-state test) and names the agent: jackie, Syd, Claude Code or Tomo.
  - "FYI" files the item and closes it, so it doesn't nag.
- **Complete:** same evidence rules as the engine.
  - Delivery steps (`<shoot>--broll/reel/stills`) first ask Box Drive. If Box confirms the upload, the step closes with Box as proof. If not, it refuses and offers **"Close on my word"**, which records Jonny's word and says the shoot still won't count as delivered until Box confirms.
  - Invoice steps look for ledger/profile proof. A reply item uses the sent message.
  - Everything else closes on Jonny's word, stamped "Jonny marked this done in the VPH Dashboard".
- **Re-bucket:** the four buckets are stored as tags `bucket:schedule|agent|jonny|fyi`, plus `agent:<name>`. No bucket convention existed in the planner or vault before, so this is the new one.
  - "Schedule it" can set a plan date (`tasks.plan`).
  - "Agent does it" appends DONE WHEN to the notes.
  - Moving an item out of FYI reopens it.
- **Intake queue:** open items the engine filed (tag `intake`) that nobody has bucketed yet.

**Verified**
- Through the helper on a test item: add; refuse "agent" without a done-when; agent with done-when; schedule with a date (read back as planned Dec 3); FYI (closed); back to Only Jonny (reopened); complete (it found the sent-email proof); reopen. Every one was confirmed by a fresh planner read.
- **In the real app window** (clicked in the background, screenshots taken): typed a title and pressed "Add to the planner", which showed "Added … — checked in the planner." Then "Agent does it" with a done-when and Save ("Moved to 'An agent does it' — checked"). Then Done ✓ ("Done — closed with your word as the proof, checked").
- The delivery-step rule refused Light Up the Night's B-roll step because Box has no files yet. That was a correct refusal, and nothing was written.

## 2. Replies in-app — DONE (the deliberate send path)

- **Suggested replies:** the Inbox reader card and the "Drafts waiting to send" grid are editable. **Send text / Send email** is the primary button. Open in Messages/Gmail, Copy and Discard are still there.
- **Messages with no draft:** any inbound text or email gets **Write a reply**, an empty card with the same Send.
- **Text:** sends through Messages on this Mac (AppleScript, run by the launchd helper). It only goes to Trish's number, or Jonny's own phone for tests.
  - Confirmed sent only when the chat.db row shows: sent by Jonny, to that number, same text, error 0. A red "not delivered" says so on screen.
- **Email:** the Gmail draft is updated to the edited text and sent with `drafts.send` (the current Gmail sign-in allows sending). If the Gmail draft is gone, a reply is made in the source thread.
  - Confirmed only when the sent message carries Gmail's SENT label.
- **Double-send guard:** the reply is claimed ("sending") before it goes, so a second tap is refused ("already sent … not sending it twice"). A tap older than 10 minutes (a sleeping Mac) is not sent.
- **Every send is recorded:**
  - the draft record gets sent, sentAt, sentText, whether it was edited, and the evidence;
  - its planner item is closed with the send as proof (or noted, if it was already done);
  - the shoot profile gets a `## Communications` line with the message id;
  - a delivery email also sets `handed_off: yes`, `handoff_sent_at` and `handoff_link` on the profile and notes it on the shoot's planner item.

**Verified (self-addressed, never Trish)**
- **Text via the helper:** sent, then checked separately in chat.db: from Jonny, error 0, sent and delivered, handle +17073198190. A second tap was refused.
- **Email via the helper:** the edited text was sent from the Gmail draft. Checked separately: the message carries the SENT label, to jonny@jonnyearl.com. It closed its planner item with the send as proof, and the profile log line was read back.
- **Text from the real app window:** pressing "Send text" on a test draft in "Drafts waiting to send" showed "Sent — confirmed in Messages (delivered, no error). Noted on its planner item; logged on the shoot profile."
- **The Inbox "Write a reply" card** renders on a real Trish text in the window. Nothing was sent to her.
- **Leftovers:** two test texts are on Jonny's own phone, and one test email ("VPH Dashboard send test (to yourself)") is in his inbox.

## 3. Per-shoot actions — DONE

Each Shoots card with a profile has **Manage shoot**, which opens a panel with:

- **Facts:** when, where, stage, rate, current cut, research, Box folder.
- **Open the handoff page:** uses the profile's `handoff_link`, then `handoff_slug`, then `pages.jonnyearl.com/<slug>`. It opens a page only after it answers and shows this shoot. Otherwise it says which addresses it tried.
- **Draft the delivery email:**
  - refuses if there's no working handoff page (never a plain Box link);
  - makes a real Gmail draft to Trish with the page link and puts it in "Drafts waiting to send" (warns if Box hasn't confirmed some deliverables);
  - won't make a second one while one is waiting;
  - Jonny's Send is the approval.
- **Re-run the research pass:** research is jackie's lane.
  - It files a planner item "🔎 Research pass — <shoot> (jackie)" (bucket agent, agent:jackie, high). Its notes say what, why and done-when: the profile's Brief / Brief script / Sources rewritten and `research_at` set.
  - It stamps `research_requested` on the profile. A second tap adds "asked again" instead of a duplicate.
- **Check Box now:** see §4.
- **Add an expense:** writes `- what | $amount | YYYY-MM-DD | receipt: …` into `## Expenses`, the engine's own line format. If the shoot is already delivered, the reimbursement line is written to the ledger at once and read back.
- **Set the current cut:** writes `current_revision`, `current_revision_note` and `revision_set_at` to the job block.

**Verified:** on a temporary test profile (`shoot-vph-zz-dashboard-test.md`, past date, not VPH, removed after):
- expense line written and read back; empty expense refused;
- current cut set to v2 through the helper, then **v3 from the real app window** ("current cut set to v3 — read back from the profile");
- handoff page resolved for the test profile and for Osaka Grand Opening (both answered);
- delivery draft made (a real Gmail draft to Trish), the repeat tap refused, then discarded through the app's Discard ("removed from Gmail drafts");
- research queued for jackie and read back in the planner, then removed;
- research and Box refused while the profile had no planner link.

**Not exercised live:** the expense-on-an-already-delivered-shoot ledger write. That would put a fake billable line on the real ledger. It reuses the engine's own `ledger_sync_profile`.

## 4. Automation triggers — DONE

- **Run now:** next to each of the six automations on Today's Automations card. It runs `vph_auto.py run --only <name> --wait`. The new `--wait` flag queues behind a run in progress for up to 5 minutes instead of skipping, then reports each automation's result.
- **Run the invoice hand-off now:** on Today and on Invoices.
  - It first brings the ledger up to date (the ledger automation).
  - Then, under the engine's own lock, it runs `ledger_handoff(force=True)`: same Syd planner item, same ledger "Runs" entry, any day of the month.
  - It refuses to hand off twice while today's item is open.
- **Check Box now:** for one shoot.
  - Makes the Box folder if the profile has none.
  - Runs the delivery check for just that shoot (`run_delivery(only_file=…)`). Closes owed steps that Box Drive confirms uploaded, and says per deliverable how many files Box found and confirmed.

**Verified**
- "Run now" money and replies through the helper and **from the real window** ("Ran it now — replies: OK.").
- Invoice hand-off on the real ledger: "The invoice ledger has no uninvoiced lines, so there is nothing to hand to Syd." That is correct, because the ledger is empty.
- With lines, practice-run on a copy of the ledger with no real writes: 2 lines, $134, item `vph-invoice-run-2026-12-01`.
- Box check on Light Up the Night: "B-roll: no files yet; reel: no files yet; stills: no files yet. Profile: expected." That is correct for a shoot happening tomorrow.

## Problems found and fixed during the pass

- **A tap that arrived as the helper was shutting down sat unhandled.** Seen in the real window with "Run now".
  - Fixed twice over: the helper now re-checks for waiting requests before it exits, and the app re-starts the helper if a request is still waiting after 3 seconds.
  - Rebuilt, then re-verified from the window.
- **The agent/schedule form stayed open after a successful save.** It now closes.
- **Right after each reinstall, one automation run (11:28) couldn't read Trish's texts or Box** ("needs Full Disk Access"). The next run (11:35) was clean on all six, and its two alert items closed themselves (checked: both done).
  - The same one-off happened in pass 2 during a rebuild.
  - Best explanation, not proven: macOS re-registers the app's background jobs after the app is replaced. It only hits a run in progress during a reinstall.

## Known limits (stated, not hidden)

- **Speed:** every planner action takes about 10–40 seconds, sometimes 2–3 minutes, because the planner itself takes that long to read and each action reads it twice (write, then read back). The button says "Working…" until the answer comes.
- **"completedBy" says `claude-code`** on items Jonny closes in the app. The planner stamps the identity of the key the dashboard uses (the claude-code agent key). The completion evidence says "Jonny marked this done in the VPH Dashboard". A Jonny-specific planner key would fix the stamp.
- **Messages control** works today without a prompt. If macOS ever withdraws it, Send says so on screen and sends nothing.
- **The handoff-page address is resolved by checking the page** (`pages.jonnyearl.com/<slug>` answers today). The renderer's own slug rule on lexamac wasn't readable from this Mac (SSH key refused), so a profile whose page lives elsewhere needs `handoff_link` set.
- **Addendum 5 (meetings) and Addendum 7 (outreach) were not built**, per the task.

## Files and systems touched

- **Repo:**
  - new `automation/vph_actions.py`;
  - changed `automation/vph_auto.py` (drafts lock + merge, `ledger_handoff(force)`, one-shoot `run_delivery`, `run --wait`, header), `app/main.swift` (actions job + request/answer route; old direct engine calls removed), `web/app.js`, `web/live.css`, `web/index.html` footer, `collector/collect.py` (item links/addedBy/evidence; profile expenses, rate, revision, research, handoff fields), `build.sh` (copies `vph_actions.py`);
  - pre-pass copies in `backups/`.
- **This Mac:**
  - `~/Library/LaunchAgents/com.jonnyearlmedia.vphdashboard.actions.plist` (new, written by the app);
  - `~/Library/Application Support/VPH Dashboard/{requests,responses}/`, `actions-agent.log`, `drafts.lock`.
- **Planner (VPH list):** test items created and deleted. Recoverable trash ids: 6d33c00e-3e37-4304-991e-6af5de23ef7a, 92ea270a-3e14-417a-81ca-0f7d94d3874c, 3a41006f-a3be-4e7d-9fd8-cf5810987694.
- **Vault:**
  - `VPH/Projects/shoot-vph-zz-dashboard-test.md`: created and removed;
  - `VPH/Communications/Suggested replies.md`: test drafts added and removed;
  - `system/Change log.md`: entry 2026-12-01 11:50 PT.
- **Gmail:** one self-addressed test email sent. One delivery draft to Trish was created and deleted, never sent.
- **Messages:** two self-addressed test texts sent to Jonny's own phone.
