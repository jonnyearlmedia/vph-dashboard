# Jonny's dashboard — design

Written Nov 17, 2026. Design only. Nothing in this file is built yet, and nothing here authorises building, connecting, spending, or sending anything. It is the full design for Jonny's Visit Pleasant Hill dashboard — so Claude Code (or anyone Jonny picks) can build it later from this one file plus the data brief.

## What this is, and what it is not

This is Jonny's Visit Pleasant Hill dashboard: one place where he sees his VPH messages and emails, his VPH action items, his shoots and projects, his deliverables, his VPH invoice queue, and his VPH reels — all connected, all reading from the same place. Nothing in it is not VPH.

It is NOT Syd's vision brief. Syd's brief (`VPH/System/VPH dashboard - feature vision and build brief.md`) is a feature wish-list for a VPH-only dashboard plus a separate Trish version. Jonny's dashboard is VPH-only too — his own VPH operation, not a second app for Trish. What is different here is the build: a connected state machine (every item has a source, and sources trigger the next step until it is done), a reply path, and a proof rule for deliverables. Where Syd's brief is useful, this design says so and reuses it. Where it is wrong or misses the ask, this design says so plainly (section 10).

It is also NOT Trish's version. Trish gets a view of this dashboard (a Trish-safe projection — section 1.8), not a second app.

## The one rule

The shared Obsidian vault is the source of truth. The dashboard reads the vault live and keeps no copy of its own. Take the dashboard away and nothing else stops. If it needs to be fast it may keep a rebuilt index (section 8), but an index is disposable — the vault files are the record. Every view shows its freshness date instead of implying it is complete.

The data brief for the VPH side is `VPH/System/Dashboard build brief.md` — where every dataset lives, how fresh it is, what is missing. This design file is the feature and behaviour brief. If the two disagree about what exists, the data brief wins.

## What Jonny asked for, in plain words

- "I want my messages and emails to be seen there. If I click an email, the action items are beside it."
- All action items collected in one action items / to-do list that also matches a calendar.
- Trish's booking link is a tiny sample of what this should grow into.
- Reply through it if possible — plus points, he knows it is a reach.
- The source of truth for deliverables is checking Box, or emails, or Clip Resolved updating (even if Clip Resolved needs updated code).
- New assignments made automatically from intake (messages and emails become action items, then tasks).
- Project states: in progress, open projects, an invoice queue that is automated and updates itself before delivery and after delivery.
- Reels embedded, with analytics from scrapers (Apify and other connectors).
- Everything connected: every action item, shoot, and task has a source, and sources trigger the next phase or step until completion.
- Everything updates on the Obsidian backend.
- More useful ideas, designed ahead, not just what he named.

## The demo tomorrow (Nov 18) — what Trish will see

Jonny is showing Trish his dashboard tomorrow, Nov 18, at what is literally an AI automations meeting — he already mentioned a dashboard possibility to her. His dashboard is the demo: an example of what is technically possible. The point of the meeting is the automations. The dashboard is the visual layer over them. She sees what the machine does by looking at the screen.

**The one sentence:** the dashboard is not the product. The automations are the product. The dashboard is how a human watches them work.

**What she sees, in order (the demo script):**

1. **Today** — his operation on one screen: what is shooting next, what needs editing, what is waiting on someone, what money is outstanding. The story: "this is my day, and the machine keeps it true."
2. **A message with its action items beside it.** Click a Trish text, the to-dos it created sit beside it. The story: "nothing I am asked for disappears into a thread."
3. **The pipeline board** — a shoot moving booked → shot → edited → handed off. The story: "every job has a state, and the state moves on evidence."
4. **A deliverable with its proof** — the Box file, the sent email, the handoff record. The story: "I can prove it went out."
5. **The invoice queue updating itself** — a handoff flips a job into "to send", payment flips it to "paid", financing shows separately. The story: "the money follows the work, nobody retypes it."
6. **A reel with its numbers** — frames, transcript, views, likes, comments. The story: "the work and its results live together."

**HIS stuff first.** The demo is his dashboard and his operation. Trish's needs come after, as discovery: what she uses day to day, what she last had trouble tracking, what must stay human-approved, one measurable improvement worth a pilot. The demo does not present a Trish version. Her side is a view of his dashboard (section 1.8), shown only as "this is what your view of the same thing would look like" if it comes up.

**Every screen maps to an automation underneath.** The demo names the automation behind each screen, so Trish sees the machine, not just a picture:

- Today and the action list ← the intake script + triage checks + TickTick sync.
- Messages and email ← the Mac intake script (texts) and the email log.
- The pipeline and deliverables ← Clip Resolved writes + Box checks + the email log.
- The invoice queue ← the handoff rule (a handoff triggers the invoice).
- Reels and analytics ← scheduled scraper runs for the VPH page's public numbers.

If an automation is not built yet, the screen says so. Nothing unbuilt is presented as working.

**Real vs sample, labelled on screen.** Real data where it exists: his VPH messages (current through Nov 13), his VPH emails (Nov 2–16), his VPH ledger, his VPH reels. Sample data where a flow has no real example yet — clearly labelled SAMPLE on the element itself. Never show live private texts beyond the demo thread, never show billing, never show other clients' work, never claim an unbuilt automation works. The text log ends Nov 13 and Follow-ups has its lags — show the freshness dates.

**What the demo is not.** It is not a promise to build Trish her own app. It is not a finished product. It is a working example of what his automations make visible, so the conversation can be about what she would want automated in her work.

## 1. The screens

### 1.1 Today — the decision screen

One screen answering: what am I shooting next, what needs editing, what is waiting on someone else, what VPH money is outstanding. Nothing else on it.

- **Where the data comes from:** the VPH action ledger (`VPH/System/Action items ledger.md`), filtered to status open or waiting, sorted by due date; the VPH project files for shoots today/tomorrow; the VPH invoice queue for money outstanding.
- **What it shows:** due today, due this week, overdue (past due and still open), waiting on others (with who, and since when). Each row shows its source — the message, email, or shoot it came from — and one tap opens that source beside it.
- **What it does not show:** anything marked done or dropped. Done items stay in the ledger with their evidence; they do not clutter Today.
- **Freshness:** the screen says when each feed was last updated (intake, email, TickTick, Box). A stale feed says so on screen.

### 1.2 Messages and email — the inbox

Every VPH message and every VPH email in one chronological feed. Trish's texts and VPH email — that is the feed. The intake script tracks Trish's thread only, and the email log is VPH mail.

- **Where the data comes from:** the monthly text logs (`VPH/Communications/Trish texts YYYY-MM.md`) — the prose for reading, the fenced JSON block at the end of each file for full text, message IDs, timestamps, attachments, reactions, and replies. The email log (`VPH/Communications/VPH email 2026-11.md`) — one entry per email with date, from, to, subject, the text that matters, attachment names.
- **What it shows:** the full text of each message and email, oldest first within a day, newest day at the bottom (the log's own order). Attachments noted by name. Reactions shown. A message that started an action item carries a marker linking to that item.
- **Click a message or email:** it opens beside the action items that came from it (section 1.3). The link runs both ways: from the item back to the exact source message, and from the message to its items.
- **What it does not show:** nothing is hidden or summarised away. If a message is long, the feed shows it whole (the JSON block has the full text; the prose log cuts long messages at the first line break — the dashboard reads the JSON for display).
- **Gap to close before this screen is built:** the email log has no message IDs and no JSON block. Replying to an email and linking an action item to the exact email both need the Gmail message ID. Future email intake must record it; the November log can be backfilled from Gmail by matching subject and date. Until then, email items link by date and subject, and the dashboard says so.

### 1.3 Action items — one list, matched to a calendar

Every action item from every source, in one list. This is the list Jonny actually works from.

- **Where the data comes from:** the VPH ledger, read live. One item, one home: an item lives in the VPH ledger and is referenced everywhere else by its ID — never copied.
- **What it shows:** each item's title, status, owner, due date, source (with a link to the exact message or email), and whether a TickTick task exists. Items with a real deadline and no TickTick task show "no task yet" as a gap, not as done.
- **Matched to a calendar:** every item with a due date appears on the calendar view at that date. The calendar is TickTick's calendar — TickTick is the execution system, the ledger is the record. When a ledger item becomes a TickTick task with a date, the two stay linked by the task ID in the ledger. The calendar view shows the same items as the list, not a second set.
- **States:** suggested (from intake, waiting in the pending-review file) → confirmed (in a ledger) → scheduled (TickTick task with a date) → in progress → waiting (blocked on someone) → done (with evidence) / dropped (Jonny said no, with the reason). The full lifecycle with triggers is section 5.
- **What it does not do:** it never invents a deadline. An item with no real deadline shows none. It never deletes a done item.

### 1.4 Projects and shoots — the pipeline

One card per project, moving across stages. The board Jonny runs his VPH work from.

- **Where the data comes from:** the VPH project files (`VPH/Projects/`, one file per shoot, job block with `title`, `shoot_date`, `shoot_time`, `show_on_vph_page`, `shot`, `edited`, `broll_exported`, `stills_exported`, `handed_off`, `deliverables`, Box links, `page_order`).
- **Stages:** booked → prepped → shot → edited → handed off → invoiced → paid. A card holds the research brief, contacts, interview questions, source messages and links, and the deliverables with their proof (section 6).
- **What moves a card:** evidence, not a tap. A card moves to "shot" when footage exists (Clip Resolved writes it, or Jonny confirms it with the Box folder as evidence). It moves to "handed off" when the delivery is sent and recorded. It moves to "invoiced" when the invoice exists. It moves to "paid" when payment is confirmed — financing proceeds are not payment (the invoice 4118 lesson). Section 5 spells out every trigger.
- **Edit queue with aging:** everything shot-not-edited and edited-not-delivered, sorted by days since the shoot. Age is visible and cannot be ignored.

### 1.5 Deliverables and proof — how the dashboard knows

This is the screen that answers "did it actually go out?" for every shoot.

- **Where the data comes from:** the Deliveries register (`VPH/System/Deliveries register.md`) — the reconciled record of every shoot and delivery, each entry citing its evidence — backed by the project file's job block, the Box folder for the shoot, the email log (delivery emails), and Clip Resolved's writes. The dashboard reads the register for this screen; it does not re-derive delivery state from the raw sources.
- **The proof rule:** a deliverable counts as delivered only when the project file says `handed_off` AND there is a record of where it went — a Box shared link, or a sent email with the link, in the email log. A filename alone is not proof. A "we talked about sending it" is not proof.
- **How the dashboard checks Box:** Box has a real API (api.box.com/2.0): list a folder's items, get a file's details, search by name, read a file's shared link. The dashboard checks the shoot's Box folder for the expected files (cut, b-roll, stills), their dates, and whether a shared link exists. If the files are not there, the deliverable shows as missing — not as delivered.
- **Clip Resolved's job (and what it needs):** Clip Resolved already writes shot / b-roll / stills status and Box links into the project files. That is the contract the dashboard relies on. If Clip Resolved needs updated code to write a field the dashboard needs (for example, the exact Box file ID, or a per-version record), that is a defined code change to Clip Resolved — not a dashboard workaround. The dashboard never guesses what Clip Resolved meant.

### 1.6 Invoice queue — automated, before and after delivery

The money screen for VPH work. It updates itself from the project and delivery state — nobody retypes an invoice into a list.

- **Where the data comes from:** the project files (stage), the invoice items for VPH work, and the email log (invoice emails, payment notes).
- **How it works:** a shoot becomes invoiceable when the handoff is sent — that is Jonny's standing rule, and the dashboard enforces it. When a project card moves to "handed off", its invoice entry appears in the queue automatically, in the "to send" state. When the invoice is sent, it moves to "sent". When the client receives it, "received". When money lands, "paid" — and only then. Financing (money advanced against an invoice, like the $426.80 on invoice 4118) is its own state: "financed", shown separately from "paid", with the net-versus-gross gap visible ($440 billed, $426.80 landed after a $13.20 fee).
- **Before delivery:** the queue also shows what is coming — shoots handed off soon, invoices that will be due — so Jonny sees the money before it exists.
- **After delivery:** the queue keeps the record: sent date, received date, paid date, and the evidence for each. Nothing is deleted when paid.
- **What it does not do:** it never marks an invoice paid on financing, on a promise, or on a sent email. Payment is confirmed money, recorded with its source.

### 1.7 Reels and analytics — embedded, with numbers

The VPH reels, embedded in the dashboard, with real performance numbers from scrapers — not links out to Instagram.

- **Where the data comes from:** the VPH page's reels (@visitpleasanthill), pulled by scheduled scraper runs (see below); and the project files, which record which reel belongs to which shoot.
- **What it shows:** each VPH reel with its frames (stills first), caption, and its analytics beside it: plays, likes, comments, and engagement over time. The reel plays or shows its frames inside the dashboard; the Instagram link is small and last.
- **The Apify note — found:** Jonny was right, the teaching is saved. Two places:
  - `VPH/System/Whole-system build - shared working brief.md` — the Nov 7 scraper section: a public business Instagram profile returned 12 recent posts with per-post like, comment, and play counts, timestamps, captions, and links, through the already-connected scraping service (ScrapeCreators via Composio, $0.000994 per call). It also records that Jonny's Apify account exists but hit "Platform usage exceeded" on Sept 18, and that the legacy design explicitly names Apify for social and Yelp scraping.
  - `VPH/System/Legacy brief references/Restaurant brief - historical original.md` — his old skill, in its own words: "Use Apify for socials and Yelp when available. Use web_search and web_fetch for everything else." Its research procedure scrapes a business's Instagram and TikTok for top posts by engagement, and writes the results into the shoot brief.
  - A third mention: the saved TikTok note in `Saved.md` (Nov 8, @of1ai) describing Apify as a crawler for business intelligence — social profiles, customer tracking, geolocation, contact enrichment — plus DataForSEO and treg.to.
- **The old workflow, recovered:** Jonny's old Notion setup did deep research before a shoot: connected scrapers, looked at a business's best-performing posts, and wrote it into a shoot handout. That is the standard the dashboard's analytics has to meet. A few web searches or a business biography are not a replacement.
- **Current best Apify actors for Instagram reel analytics (checked fresh, Nov 17 2026). These actors work with public access only — no login, which matches what Jonny has:**
  - Apify's own Instagram Scraper — takes profile, post, reel, hashtag, or place URLs; returns posts, reels, comments, mentions. Reel rows include `videoViewCount` and `videoPlayCount`. About 450,000 users, 4.7 rating. $2.70 per 1,000 results on the free plan, down to $1.50 on Business. Free plan includes $5 of usage credit a month.
  - API Dojo's Instagram Scraper (`apidojo/instagram-scraper`) — posts and reels from profiles, hashtags, locations, and audio URLs, no login; $0.50 per 1,000 posts.
  - NanoScrape Instagram Scraper — one profile row plus up to 12 recent posts with like and comment counts and media type; about $0.005 per profile.
  - ScrapeCreators via the existing Composio connection — already proven working Nov 7 (12-post sample, $0.000994 per call). This is the cheapest verified route already in hand.
- **What Jonny can actually see — the access he has, stated plainly.** Jonny does NOT have login access to the VPH Instagram. He HAS Meta Business Suite access and public viewing access. The dashboard is designed to exactly that, and nothing in it depends on a VPH Instagram login he does not have.
  - **The VPH Instagram is public numbers only.** Its posts are public, so scrapers can read their plays, likes, and comments like anyone else's. Its insights — reach, shares, saves, follower data — belong to Trish's login. That is HERS and it is out of scope for his dashboard right now. If Trish ever grants access, that is a later decision, not something version one depends on.
  - **The dashboard labels which number came from where.** A scraper number says so, with its pull date. A scraper number is never presented as an official insights number.
- **What scrapers can and cannot get:** scrapers only see public data. They can get views, likes, comments, captions, and post dates for public accounts. They cannot get private accounts, direct messages, or — for other people's reels — shares and saves.
- **Apify account status — open item:** the account hit "Platform usage exceeded" on Sept 18. Before the dashboard runs paid Apify calls, the account's current status and remaining credit must be checked, and a monthly spend cap set. The ScrapeCreators route through the existing connection is the fallback that already works.
- **How analytics update:** scheduled scraper runs (nightly is enough for Jonny's use) refresh the numbers for his own reels and for the businesses he is shooting. Results land in the vault (as data attached to the reel note or project file), and the dashboard reads them from there — the dashboard never calls Apify directly.

### 1.8 Trish-safe view — a projection, not a second app

Trish sees a version of the same dashboard with only Trish-safe fields: project status, deliverables, the shared Follow-ups list, and the parts of a shoot file marked for her. No private notes, no money, no other clients, no raw messages beyond what she sent herself.

- This is a permission filter on the same dashboard, not a separate build. The vault already marks what is Trish-safe: only the `## For Trish` section of a shoot file is ever shown to her, and Follow-ups is the Trish-facing list.
- Whether Trish gets her own login now or this stays demo-only for the Nov 18 conversation is an open decision (section 13).

## 2. The message and email view in detail

Jonny's core ask: "I want my messages and emails to be seen there. If I click an email, the action items are beside it."

- **One feed, two channels:** texts and emails sit in a single chronological feed. Each entry shows who it is from, when (Pacific), and the first lines. Clicking it opens the full text in a reading pane.
- **Beside it, its action items:** the reading pane has two columns — the message on the left, the action items that came from it on the right. Each item shows its status, owner, and due date, and links to the ledger entry. An item can be confirmed, edited, or dismissed from here (which writes back through the ledger — section 10).
- **The other direction:** from any action item, one tap opens its exact source message or email, scrolled to the line it came from. The source is never a vague "from Trish" — it is the message ID and timestamp.
- **Threads:** messages and emails about the same thing group into a thread view when they share a subject or a reply chain (email `threadId`, message `reply_to_message_id`). A thread shows the whole back-and-forth, with its action items collected at the side.
- **Unread and new:** new intake since Jonny last looked is marked, with the count. Reading a message in the dashboard marks it read in the dashboard only — it does not mark anything read in Apple's Messages or in Gmail.
- **Trish's booking link as the seed:** the Cal.com booking page is the smallest working example of this pattern — a live view of Jonny's real availability, generated from his real calendar. The dashboard grows that pattern: live views of his real messages, his real tasks, his real projects, all generated from the vault, none of them a separate copy.

## 3. Replying through it — the honest answer

Jonny asked if he can reply from the dashboard, knowing it is a reach. The answer is: yes for email, and yes for iMessage too — but the iMessage route runs through his Mac, not through any official Apple service, and sending as Jonny always needs his say-so first. Nothing here is a guess; each route was checked.

### 3.1 Email reply — real, and the easy one

Gmail has a real API for sending. A reply is sent in the same thread (the API takes the thread ID), so it lands as a proper reply, not a new email. Jonny's Gmail is already connected through the existing Composio connection, which is how the email log was built. So the dashboard can offer "reply" on any logged email, addressed to the right thread.

- **How it works:** the dashboard shows a reply box under the email. Jonny writes (or the agent drafts) the reply. Sending goes through the Gmail API, in-thread. The sent reply is then logged back into the email log like any other email, so the thread stays complete.
- **What it needs:** the Gmail message ID for the email being answered. The November email log does not record message IDs yet (section 1.2 gap) — intake must start recording them, and the November log can be backfilled from Gmail.
- **What stays human:** sending email as Jonny is a real send with his name on it. Replies to Trish about VPH work can be drafted by the agent and sent on Jonny's approval. Nothing sends without him seeing it first, until and unless he says a specific kind of reply is pre-approved (open decision, section 11).

### 3.2 iMessage reply — real, through his Mac

Apple has no official API for sending iMessages. There is no endpoint, no SDK, no developer program for it. That is the hard limit, and it is not going to change. But there is a real, working route that runs on Jonny's own Mac, and it is the same kind of route his intake script already uses.

- **How it works:** on a Mac, the Messages app can be told to send a message by AppleScript — the Mac's built-in automation. The command is run with `osascript`, and it sends a real blue-bubble iMessage from Jonny's own number and Apple ID, in an existing conversation. This was confirmed working on current macOS (Tahoe 26) in July 2026 research, including for the thread format his Messages database uses. The message's own database ID is the same ID the AppleScript command takes, so the dashboard can target the exact Trish thread it already reads.
- **The shape:** a small sender helper on Jonny's Mac, built the same way as the intake script that already logs Trish's texts — a script on the Mac, run on a schedule, reading and writing only through the proper channels. The dashboard sends a "send this draft to this thread" request; the helper on the Mac sends it through Messages; the sent message then appears in the Messages database, and the intake script logs it into the vault like any other message. So the dashboard shows it as sent, with the same record as a message Jonny typed himself.
- **What works:** replying in an existing one-to-one thread (Trish, Mama, anyone he already texts). Starting a new one-to-one thread with a phone number or email. Text, and files that live in the Mac's Pictures folder.
- **What does not work:** creating a new group chat from code — that has been broken since macOS 11. A group has to be created on a device first, then the helper can reply in it. There is no official way to get a notification when someone replies — the helper has to check the Messages database, which is exactly what the intake script already does every 10 minutes.
- **What it needs:** the Mac awake and logged in, Messages open, and a one-time Automation permission (macOS asks the first time a script talks to Messages). It uses Jonny's personal Apple ID and number. Apple can flag accounts that send high volumes this way, so this is for Jonny's own replies, not bulk messaging.
- **Alternatives checked, and why they lose:** BlueBubbles is an open-source server that runs on the Mac and exposes an API for iMessage — it works, but it is a second system to run and keep updated, and it still needs the same always-on Mac. The `imsg` command-line tool is a convenient wrapper around the same AppleScript route — useful, same limits. Paid services (Sendblue, Linq) send from their own numbers and hardware, not Jonny's — wrong for replying as him. The AppleScript helper on his own Mac is the best route: free, his number, no new service, and it matches how intake already works.
- **What stays human:** sending a message as Jonny is the highest-stakes thing this dashboard can do. Every send needs his approval — he reads the draft, he says send. The only exception would be a narrow pre-approval he sets himself (for example, short confirmations to Trish), which is an open decision. The dashboard never sends on its own, never sends to a new person without him, and every sent message is logged in the vault with its text and time.

### 3.3 What "reply through it" means in the interface

- A reply box under any message or email, with the thread visible above it.
- A draft queue: drafts the agent wrote, waiting for Jonny's yes. A draft shows what it is answering and what it says, nothing more.
- A sent record: once sent, the message appears in the feed marked as sent by Jonny, with the time.
- No silent sending, no auto-replies, no sending while Jonny is not looking.

## 4. New assignments, made automatically

Jonny's ask: "new assignments automatically made from xyz." The pipeline already exists in pieces. This design joins them into one flow with clear rules about what the agent may do alone.

**The flow, end to end:**

1. **Intake.** A message or email arrives. The Mac script logs Trish's texts every 10 minutes; email intake logs VPH mail. Each new item lands verbatim in the right monthly log, with its JSON record. Nothing is summarised away at this step.
2. **Suggestion.** The agent reads the new intake and pulls out concrete to-dos — the same triage the 9am / 4pm / midnight checks do now. Each suggestion carries the exact source line, a suggested owner, and a suggested project. Suggestions go into the pending-review file (`VPH/System/Pending review.md`), never straight into the ledger.
3. **Confirmation.** Jonny (or the agent, in the triage check) confirms, edits, or dismisses each suggestion. Confirming writes it into the VPH ledger in the shared format, with its source and verbatim line. Dismissing removes it from pending review with a note. Nothing becomes tracked or visible to anyone else without this step.
4. **Scheduling.** A confirmed item that is Jonny's work and has a real date becomes a TickTick task with that date and a reminder. The task ID goes back into the ledger entry. This is what puts it on the calendar (section 1.3). An item with no real date stays in the ledger as unscheduled — visible, not hidden.
5. **Doing and updating.** Jonny works the TickTick task. When the work is done, the ledger item is marked done with the date and the evidence. If the work is blocked on someone else, the item moves to waiting, with who it is waiting on.

**What the agent may do alone:** log intake verbatim; suggest action items into pending review; confirm items that are clearly routine and already decided (for example, a shoot Trish confirmed that needs a TickTick task with the date she gave). **What needs Jonny:** anything that sends a message or email as him; anything that spends money; anything that commits to a client; any deadline the agent would have to invent (it never invents one — an item with no real deadline stays dateless).

## 5. The connected state machine

This is the heart of Jonny's ask: every action item, shoot, and task has a source, and sources trigger the next phase or step until completion. Nothing sits in a list with no reason, and nothing moves without a trigger.

### 5.1 Action item lifecycle

| Phase | What it means | What moves it here | Who moves it |
|---|---|---|---|
| Suggested | Pulled from a message or email, waiting in pending review | Intake + agent triage | Agent (suggests only) |
| Confirmed | In a ledger, real work, owned | Jonny or the triage check confirms it | Jonny / agent |
| Scheduled | A TickTick task exists with a date and reminder | Agent creates the task from the ledger item | Agent |
| In progress | Jonny is working it, or its date is today | Jonny starts it, or the date arrives | Jonny |
| Waiting | Blocked on someone else | The work needs an answer, a file, or a decision from someone named | Jonny / agent |
| Done | Finished, with evidence and date | The work is complete and the evidence is recorded | Jonny / agent |
| Dropped | Jonny said not to do it, or it was superseded | Jonny says so, or a newer item replaces it, with the reason noted | Jonny |

Rules: an item never skips from suggested to done. An item never gets a deadline the source did not give. A waiting item names who it is waiting on and since when. A done item keeps its evidence and is never deleted.

### 5.2 Shoot lifecycle

| Phase | What it means | What moves it here (the trigger) |
|---|---|---|
| Booked | A shoot exists with a date. A Cal.com booking creates the project file automatically; a shoot Jonny agrees in messages gets a file made by the agent. | Booking, or Jonny's agreement in a message/email |
| Prepped | Research brief, shot list, gear, and questions are ready | The brief is written and filed with the project |
| Shot | Footage exists | Clip Resolved records the shoot, or Jonny confirms it with the Box folder as evidence |
| Edited | The cut exists | The edit is exported and the file is in Box |
| Handed off | The client has it | The delivery is sent — Box link or email recorded (section 6) |
| Invoiced | The invoice exists | Handoff triggers the invoice queue (section 1.6) |
| Paid | Money confirmed received | Payment confirmed with its source — financing is not payment |

### 5.3 Invoice lifecycle

Not sent → sent → received by client → paid → reconciled. Plus a separate state, financed, for money advanced against an invoice (BILL financing). Financed is shown next to paid, never as paid, with the net-versus-gross gap visible.

### 5.4 What "done" means

"Done" is never a feeling. For an action item, done means the work is complete and the evidence is written in the ledger notes (what was sent, where the file is, who confirmed it). For a shoot, done means handed off, invoiced, and paid. For a deliverable, done means the proof rule in section 6 is met. If the evidence is not there, it is not done, and the dashboard says what is missing.

## 6. How the dashboard knows a deliverable exists

The reconciled record of all of this is the Deliveries register (`VPH/System/Deliveries register.md`) — one record per shoot/delivery, each citing its evidence (project file, Box folder, email, handoff page). The checks below are how the register is kept true; the dashboard reads the register.

Three sources, checked against each other. No single one is enough on its own.

1. **Box.** The dashboard checks the shoot's Box folder through the Box API: list the folder's items, confirm the expected files exist (cut, b-roll, stills), read their dates and sizes, and confirm a shared link exists for the handoff. Box's API is real and documented (api.box.com/2.0 — list folder items, get file details, search, shared links; auth is OAuth 2.0 or server auth). If the files are not in Box, the deliverable shows as missing.
2. **Email.** The delivery email (Jonny sending the link, or Trish forwarding it to a client) is in the email log. The dashboard reads the log for the sent record and links it to the project.
3. **Clip Resolved.** Clip Resolved writes shot / b-roll / stills status and Box links into the project files. That write is the dashboard's record of what happened on the shoot. If Clip Resolved needs updated code to write a field the dashboard needs — the exact Box file ID, a per-version record, a handoff timestamp — that is a defined change to Clip Resolved, listed as a build task, not something the dashboard works around by guessing.

**The proof rule, restated:** a deliverable counts as delivered only when the project file says handed off AND there is a Box shared link or a sent-email record to back it. Anything less shows as "not proven" with the missing piece named.

## 7. Reels and analytics — how it runs

Covered in full in section 1.7. The running rules, added here:

- **Scheduled runs, not live calls.** Scraper runs happen on a schedule (nightly is enough for Jonny's use), over a list: the VPH page's reels (public scraper data). Results land in the vault, attached to the project file, and the dashboard reads them from there. The dashboard never calls Apify directly.
- **What is stored per reel:** plays, likes, comments, the date the numbers were pulled, and which tool pulled them. Shares and saves are not public and are not shown. A number without a date and a source is not shown.
- **The shoot-brief loop:** before a shoot, the same scraper run pulls the business's best-performing posts (top by engagement) into the research brief — this is the old Notion workflow, restored. After the shoot, the reel's own numbers join the same record, so Jonny can see what worked.
- **Cost control:** the Apify account status and remaining credit get checked before any paid run, and a monthly spend cap is set (open decision, section 11). The ScrapeCreators route through the existing connection is the cheap fallback that already works.

## 8. How the dashboard reads and writes the vault

**Reads (the dashboard only ever reads these):**

- Action ledger: `VPH/System/Action items ledger.md`. This is the one list (section 1.3).
- Message logs: `VPH/Communications/Trish texts YYYY-MM.md` — prose for reading, the fenced JSON block for full text, IDs, timestamps, reactions, replies.
- Email log: `VPH/Communications/VPH email 2026-11.md` (and future monthly files).
- Project files: `VPH/Projects/` — the job block is the project's state.
- Deliveries register: `VPH/System/Deliveries register.md` — the reconciled deliveries record (sections 1.5 and 6).
- Follow-ups: `VPH/Follow-ups.md` — the Trish-facing list.
- VPH reels: the page's reels, with analytics stored in the vault (project files and `~/workspace/vph-design/jonnys-reels-analytics.json`).
- The pending-review file: `VPH/System/Pending review.md` — suggestions waiting for confirmation.

**Writes (only through the vault's guarded save, with a checksum and a read-back):**

- Confirming a suggested item into a ledger (from pending review).
- Changing an item's status, owner, or due date — always with the evidence or reason noted.
- Removing a triaged item from pending review.
- Writing a scraper result into a reel note or project file.
- Logging a sent reply back into the message or email log.
- **Never:** rewriting or reordering log prose; hand-editing a JSON block (it is regenerated from the prose); creating a second action register; writing a dashboard-only copy of any record.

**The derived index (Syd's option B, kept):** the vault stays the source of truth for humans. For speed, the dashboard may build a read-only index from the vault files — messages by date and sender, items by status and owner, projects by stage — and rebuild it from the vault whenever it is stale. The index is disposable. If it is out of date, the dashboard says so on screen. This is the recommendation from Syd's brief, and it is the right one: it keeps the vault as the record and makes the dashboard fast without a second source of truth.

**Freshness:** every view shows when its data was last updated — intake (last message logged), email (last email logged), TickTick (last sync), Box (last check), scraper (last run). A stale feed is labelled stale, never silently shown as current.

## 9. More useful ideas — designed ahead

These are Jonny's dashboard, thought through from his actual work. None of them are generic dashboard features.

1. **Shoot-day mode.** One screen for today's shoot: the brief, shot list, gear and audio settings, defensive flags, who he is meeting, drive time and leave time, weather, and the contact's number. Everything he needs in the car, one tap from Today.
2. **Waiting-on view.** Everything blocked on someone else — who, what, and since when. The Spavia "no reply from Kristy" state would live here with its date, so nothing waits silently.
3. **Deadline radar.** The next 7 days across VPH in one strip — reel deadlines, event dates, shoot dates, handoff due dates — each with its source. A due date with no task anywhere cannot happen if the radar reads the ledger.
4. **Booking protection monitor.** Trish's booking page, watched: the first bookable slot for each event type, and a flag the moment a booked block is not protected (the Chamber consultation lesson — a slot that should have been blocked was open). This is the booking link grown into a guard.
5. **Reshoot and approval tracker.** Per version (v1, v2, final), who has it, what they said, and whether it is approved — the Frame.io pattern from Syd's research, applied to the Spavia and Osaka cases where approval was a like-reaction in a thread.
6. **Reels view.** The VPH reels with their numbers, the page's pipeline, and what is still to post. The reels analytics from section 1.7 live here, not in a separate product.
7. **Daily brief.** A short morning read, generated from the vault: what is due today, what is waiting, what is new since yesterday, what changed. Three minutes, plain words, no clicking around.
8. **Search across everything.** One search over VPH messages, emails, projects, reels, and the ledger. "Spavia" finds the messages, the emails, the ledger item, the project file, and the reel — with the source of each.
9. **Travel and buffer guard.** Travel home after a shoot or meeting is a real block (the Chamber return trip), and the dashboard treats it as one: bookings cannot land on top of travel, and a shoot that runs long shows the knock-on effect on the next booking.
10. **Freshness panel.** One strip showing when every feed last updated — intake, email, TickTick, Box, scraper runs. If the Mac has been off and intake paused, it says so, with the catch-up state.

## 10. Where Syd's brief was right, and where it was wrong

Syd's brief is `VPH/System/VPH dashboard - feature vision and build brief.md` (v2, Nov 17). It is a useful research document. It is not Jonny's dashboard design, and this design corrects it where it misses.

**Right, and reused here:**
- The creator dashboard shape: Home/today, intake feed, source-linked action queue with confirm/edit/dismiss, project pipeline board, edit queue with aging, money states with financed ≠ paid. All kept.
- The Frame.io review pattern (versions, anchored feedback, per-version approval) — kept, and applied to the approval tracker (section 9.5).
- The external research (Frame.io, Postiz, Mixpost, AgencyAnalytics, Atrium, n8n templates, OpusClip, the CEO-dashboard guide, Twenty CRM, the last30days pass) — the patterns are real and the borrow/adapt/reject calls are mostly sound. Postiz's tracker is the most useful warning in it: auth churn, duplicate posts, and misleading failure states are the cost of any multi-platform scheduler, and this design keeps publishing out of version one for exactly that reason.
- The database recommendation (option B: vault canonical + derived index) — kept (section 8).
- The demo discipline for the Nov 18 conversation with Trish: vision first, discovery second, label sample data as sample, never show live private texts or billing.

**Wrong, and corrected here:**
- "The email side has no files yet." Wrong since Nov 17: `VPH email 2026-11.md` exists with 34 emails, Nov 2–16. This design builds the email view on the real log.
- Follow-ups "still lists the completed Osaka-to-Paradise send as pending." Fixed: it is marked done.
- VPH-only scope. Syd's brief covers VPH and a Trish version. Jonny's dashboard is VPH-only too — his own VPH operation, not a second app for Trish. The difference from Syd's brief is the state machine, the reply path, and the proof rule — not the scope.
- Analytics as "later." Jonny wants reels embedded with analytics now, from the scrapers he already had. Section 1.7 restores the old Notion workflow as the standard.
- No reply path. Syd's brief never asks whether Jonny can answer from the dashboard. Section 3 answers it.
- No calendar-matched action list. Syd's brief has an action queue; it never ties the list to the calendar. Section 1.3 does.
- No state machine with triggers. Syd's brief describes stages; it never says what moves a thing from one stage to the next, or what "done" means. Section 5 does.
- The Trish version as a second app. This design makes Trish's side a permission filter on the same dashboard (section 1.8), not a separate build.

## 11. Open decisions for Jonny

Real forks — these need his call, not the builder's guess.

1. **Reply approval model.** Does Jonny approve every send, or are short confirmations to Trish pre-approved? (Section 3 — sending as him is the highest-stakes thing here.)
2. **Where the dashboard lives.** A web app (Vercel, like his other apps), a Mac app, or built into JEDM Planner (which already has his and Mama's phones)? Each changes who can open it and how it reaches the vault.
3. **Apify account and spend.** Check the Apify account's current status and credit (it hit "Platform usage exceeded" Sept 18), and set a monthly spend cap for scraper runs. Or run on the ScrapeCreators route that already works.
4. **Clip Resolved code update.** What fields must Clip Resolved write for the dashboard to prove a deliverable (Box file ID, per-version record, handoff timestamp)? Who updates it?
5. **Email message IDs.** Record the Gmail message ID on every email log entry going forward, and backfill November's 34 emails, so replies and action-item links work. (Section 1.2 gap.)
6. **Trish-safe view.** Does Trish get her own login now, or is her view demo-only for the Nov 18 conversation?
7. **The iMessage sender helper.** Build the Mac helper that sends as Jonny (section 3.2) now, or start with drafts only and add sending after he has used the dashboard a while? Building it means a script on his Mac can send messages as him — it needs his explicit yes either way.
8. **What counts as "done" for a reel delivery.** A Box link only, or Trish/Paradise confirmation too? (The Spavia case says the link alone was not enough — Kristy had it and nothing came back.)
9. **Analytics scope.** The VPH page's reels, public numbers via scrapers. VPH Instagram insights are Trish's and out of scope unless she grants access later — the dashboard must not depend on a login Jonny does not have.
10. **Who builds it.** Claude Code from this design, or someone else? The design is written so either can use it.

## 12. Build order — first to later

1. **Read-only Today, messages and email, and the one action list.** Vault reads only. No sending, no writing except confirming items into the ledger. This alone replaces the scattered lists. This is also the demo slice for the Nov 18 meeting: Today, a message with its action items beside it, the pipeline board, one deliverable with proof, the invoice queue, one reel with numbers — the demo script above, in that order. Built to the visual bar in "The visual layer" below, from the start — motion.dev, anime.js, and shadcn charts in the demo slice, not as polish later.
2. **The state machine and the invoice queue.** Ledger-driven stages, the proof rule, the financed-versus-paid split.
3. **Deliverables proof.** Box checks plus the Clip Resolved contract.
4. **Reels and analytics.** Scheduled scraper runs, numbers stored in the vault, reels embedded.
5. **Reply through it.** Drafts first, then sending with Jonny's approval — email first (the easy route), iMessage second (the Mac helper).
6. **Trish-safe view.** Last, after Jonny's own dashboard works — it is a filter on a working thing, not a second build.

---

## The visual layer — motion, components, charts, and the UI bar (from Jonny's saved notes)

Jonny is extremely picky about good UI/UX. The dashboard must not look like a generic AI-built admin panel. Every section and every interaction gets the motion and component treatment below — this is not a polish step at the end, it is how the thing is built from step 1.

**The stack comes from his own saved notes — use these, not substitutes:**
- **motion.dev** (https://motion.dev) — free animation library, written so AI can use it. Smooth transitions between views, cards that glide and morph instead of snapping. From the @jackroberts____ TikTok note ("3 Websites That Changed My Life as a Claude User", vault `Saved/TikTok/2026-11-09 jackroberts____ - 3 Websites That Changed My Life as a Claude User.md`).
- **anime.js** (https://animejs.com) — precise control over exactly how things move: springs, timelines, shapes that morph. Easing curves for every transition. Same note.
- **shadcn charts** (https://ui.shadcn.com/docs/components/chart) — charts that match the design: area charts, stacked bars, donuts. The reels analytics (section 7) are drawn with these, in the dashboard's own palette — not a default chart theme. Same note.
- **Theatre.js** (github.com/theatre-js/theatre) — motion design for the web with a graph editor and visual timeline, for any complex sequence (demo walkthrough, onboarding). From the @martiendejong_dev TikTok note ("GitHub Animation Tools", 10 verified open-source tools, vault `Saved/TikTok/2026-11-14 martiendejong_dev - GitHub Animation Tools.md`). The other tools in that note (Friction, SVG.js, Effekseer) are for his reel work, not the dashboard — don't pull them in here.
- **Claude animation skills** — the 8 free GitHub skill repos in the @okaashish IG roundup ("Animate Links — Claude Skills Roundup", vault `Saved/Instagram/2026-10-08 okaashish - Animate Links.md`): Animate (polished UI motion), GSAP Skills, Claude Design Skills (React micro-interactions), Rive Skills (user-reactive), Wiggle (logo to Lottie/GIF/MP4), Remotion, Text-to-Lottie, Three.js. The repo links are gated behind commenting "animate" on the post — the builder fetches them before building, and records the URLs in this file. The @tonistelk reel ("10 Claude Animation Styles") is a style picker only — use it to pick the dashboard's motion personality (Flat Vector / Minimal Line / Explainer 3D are the candidates; Pixel Art / Lego are not), not as a build tool.

**The bar, applied to every section and interaction:**
- Every screen transition, card open, list filter, and number change is animated — motion.dev for transitions, anime.js for the fine motion. Nothing snaps, nothing jumps, nothing loads as a dead grey box.
- Every chart is a shadcn chart in the dashboard palette, with the real numbers from section 7 — Views over time, per-reel ratios (view-to-like, view-to-comment), watch time, skip rate. No placeholder charts.
- The demo slice (build order step 1) is built to this bar from the start — what Trish sees tomorrow is the standard, not a rough draft.
- Verify on Jonny's three screens before calling any screen done: iPhone 18 Pro Max (402px), iPad (820px), MacBook (1440px). No horizontal overflow, thumb-reachable controls, legible text. If it is not beautiful and easy on all three, it is not done.

**Real analytics, fetched Nov 17 (not described, fetched):** the dashboard's reels numbers are the VPH page's reels, pulled live with public access (no VPH Instagram login) via ScrapeCreators through Composio — saved as extracted facts at `~/workspace/vph-design/jonnys-reels-analytics.json` under `vph_reels`. Headline facts: Osaka Marketplace reel (Nov 16) 14,284 plays, 543 likes, 7 comments; The Royale Eatery (Oct 30) 3,013 plays, 103 likes, 11 comments; Take a Hike Day / Dinosaur Hill (Nov 17, posted today) plays not returned yet, 10 likes. The public endpoint returns play count, not view count — plays are the public figure. Insights (reach, shares, saves) need Trish's login and are out of scope. The prototype and the build use these numbers; they do not invent others, and they never substitute Jonny's personal accounts' numbers.

---

*Sources for this design: the vault files listed in the data brief (`VPH/System/Dashboard build brief.md`, Nov 17 2026); the shared backend spec (`system/Shared backend - umbrella spec.md`); Syd's feature brief (`VPH/System/VPH dashboard - feature vision and build brief.md`, v2, Nov 17 2026) for the research it contains and the claims it gets wrong; Jonny's own words in the Nov 17 conversation about his dashboard; the Apify teaching notes at `VPH/System/Whole-system build - shared working brief.md` (Nov 7 scraper section) and `VPH/System/Legacy brief references/Restaurant brief - historical original.md`; and fresh research on Nov 17 2026 (AppleScript iMessage sending on current macOS, Box API, Apify Instagram scraper actors and pricing); the UI stack from Jonny's saved notes (@jackroberts____ motion.dev / anime.js / shadcn charts, @martiendejong_dev GitHub animation tools, @okaashish Claude animation skills, @tonistelk animation styles); and the fetched reels analytics at `~/workspace/vph-design/jonnys-reels-analytics.json` (Nov 17 2026, Instagram connector, both accounts).*
