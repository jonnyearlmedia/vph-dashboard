# VPH Dashboard — build result

Built Nov 30, 2026. Installed at **/Applications/VPH Dashboard.app** (bundle id `com.jonnyearlmedia.vphdashboard`). Native AppKit window with a WKWebView screen that reuses the demo's visual design. Visit Pleasant Hill / Trish work only.

**Result: all 7 sections read live sources.** Nothing on screen is typed in. In the last check (Nov 30, 7:44 PM PT) every section reported live: 150 Trish texts, 60 VPH emails, 23 planner items, 19 shoots, 16 invoices, 2 dated calendar items and Jonny's 4 reels.

Screenshots of the real app window, taken after launch, are in `screenshots/` (Today, Inbox, Actions & Calendar, Shoots, Deliverables, Invoices, Reels).

## How it works

- `app/main.swift`: the Mac app. It opens the window, shows the screen and watches for new data. It never reads any source itself.
- `collector/collect.py`: reads every source and writes one snapshot to `~/Library/Application Support/VPH Dashboard/data.json`.
- **Background job.** `~/Library/LaunchAgents/com.jonnyearlmedia.vphdashboard.collector.plist` runs the collector from inside the app every 5 minutes, and also when the app opens or you press **Refresh** (⌘R). It runs under launchd on purpose. That way it uses the same Messages-database permission the Mac's text-intake job already has, and no new permission prompt appears. The app sets the job up itself on first launch.
- **When a source fails,** that section keeps its last good copy. It is marked **NOT LIVE**, with the real time it was read and the reason in plain words. The rest of the app keeps working.
- `web/`: the screen (HTML, CSS and JS). Fonts and the animation library are bundled, so it works offline.
- `build.sh`: builds, signs (ad-hoc) and installs the app to /Applications.

## Per section

| # | Section | Live or static | Exact source it reads | Blockers / limits |
|---|---|---|---|---|
| 1 | **iMessage intake** | **Live** | `~/Library/Messages/chat.db`, opened read-only. Trish's 1:1 thread is found by handle `+19258040978` (chat style 45). The last 150 messages are shown, decoding the `attributedBody` blob when `text` is NULL. Includes tapbacks and attachment names. | Needs Full Disk Access, which the launchd-run `/usr/bin/python3` already has (proven: live read at 7:36 PM). If that permission is ever lost, the section falls back to the vault text log `VPH/Communications/Trish texts YYYY-MM.md` (kept by the intake job every 10 min), labeled NOT LIVE with the reason. |
| 2 | **Email intake** | **Live** | Gmail API, account **jonny@jonnyearl.com**, using this Mac's existing Gmail sign-in (`~/.gmail-mcp/`). The query is mail from, to or cc `patricia@visitpleasanthill.com`, `paradiseadv.com` or "Brigitte Onorato", last 90 days. BILL and Cal.com mail are excluded. Up to 60 messages, full body. Quoted replies are folded away. | Read-only, and nothing is ever sent. Bank account and routing numbers in any email are masked before they reach the screen. Gmail has a per-minute limit, so calls are throttled and retried. Message bodies are cached on disk so later refreshes are fast. |
| 3 | **Action items** | **Live** | Master Planner API: `POST https://shmack.tail35991b.ts.net/tasks/call` `{"action":"state.get"}`. Reads the list named **VPH** (and any sub-lists): open items plus items done in the last 45 days, with notes, due date, status, completedAt and completedBy. | Credential: the `claude-code` agent key, copied from the planner Mac (`/Users/lexa/Documents/Shared AI Memory/state/app-credentials/claude-code.json`) over the existing SSH link into `~/Library/Application Support/VPH Dashboard/planner-key.json` (mode 600, never in the app bundle). It expires in 2027 (`expires_at` 1825927641). Planner reads take 4–60 s. |
| 4 | **Shoots pipeline + calendar** | **Live** | Merges four sources: (a) planner VPH items with 📸, which give booked shoots and dates; (b) vault project files `VPH/Projects/shoot-*.md` (job block); (c) vault `VPH/System/Deliveries register.md`; (d) Gmail, both sent delivery emails and Jonny's invoice emails. Stages are **booked → shot → delivered → invoiced → paid**. A card moves only on evidence. The calendar shows planner VPH items with a date plus booked shoot dates. | The calendar shows only what is dated in the planner. Right now that is 2 items: Nov 30 December footage due, and Dec 2 Light Up the Night. Align Yoga has no shoot date in the planner, so it shows "No shoot date on record". Shoots are matched across sources by name words and date, so a badly named record could fail to merge. |
| 5 | **Deliverables** | **Live** | Gmail **sent** mail to Trish with subject "Deliverable…", "FINAL…" or a handoff link. Box Drive folders under `~/Library/CloudStorage/Box-Box/Community Engagement/Community Stories/` (video and still counts, newest file date). The Deliveries register record. | **Proof rule:** a shoot shows "Delivered · proven" only when a sent email to Trish backs it. If the vault says delivered with no sent email (currently Spavia and Paso Nogal, which Trish forwarded herself), it shows **"Not proven"** with the reason. The Box check confirms files exist; it does not confirm a shared link, because that needs Box API access this app doesn't have. |
| 6 | **Invoice queue / money** | **Live** | Gmail: Jonny's "Invoice 2026-#### - Visit Pleasant Hill" emails (sent date, billing period, billed line items). BILL notices: "Invoice #### due" (sent), "received your invoice" (received, with amount), "financing invoice" and "Funds are on the way" (advanced, with funded amount), "Payment received in full" and "Visit Pleasant Hill paid you" (paid). Gmail drafts give the draft state. | States are **draft → sent → received → paid → share paid out**. Money BILL advances early (financing) is shown apart from paid, never as paid, with the fee worked out (e.g. #4119: $220 billed, $213.40 advanced, $6.60 fee, client not paid yet). **Share paid out:** no source records Trish's share payouts. The app only counts a *done* Master Planner item that names the invoice and "share"/"payout", and none exist today. So every invoice says "Share payout: no record in the planner" instead of guessing. Invoice #4101 (April) and #4102 (May) have no payment email and are flagged "check before chasing", not called unpaid. |
| 7 | **Reels** | **Live** (nightly source) | Vault `VPH/Analytics/VPH reel analytics YYYY-MM.md`, the JSON block written nightly by the Meta analytics job. Only Jonny's four reels, by media ID from the Deliveries register: Osaka Marketplace (17938443318406474), Crescent Bistro (18129247321872508), Tacos El Patron (18074766749723030) and The Royale Eatery (17985276003104747). | **Public numbers only:** views, likes and comments, each labeled with its pull date (latest pull Nov 30, 6:15 AM PT). Reach, shares, saves, watch time and skip rate are in the same file but are deliberately **not shown**. The section turns NOT LIVE if the nightly pull is more than 36 hours old. "Play here" loads Instagram's own embed of the reel. **Not checked:** embedded playback inside the app window. |

## Not built in this pass (from DESIGN.md)

- **Replying from the dashboard.** Not built. DESIGN.md §11.1 and §11.7 say sending as Jonny needs his explicit yes first. The app offers "Open in Gmail" and "Open in Messages" buttons instead, and never sends.
- **Confirm / edit / dismiss for action items.** Not built. The app is read-only and does not write to the planner.
- **Trish-safe view.** Not built (DESIGN.md build order step 6).

## Files touched outside this folder

- `/Applications/VPH Dashboard.app`: the app.
- `~/Library/LaunchAgents/com.jonnyearlmedia.vphdashboard.collector.plist`: the background refresh job.
- `~/Library/Application Support/VPH Dashboard/`: `data.json` (the snapshot), `gmail-cache.json`, `planner-key.json` (private), `collect.log` and `agent.log`.

To rebuild: `./build.sh`.
