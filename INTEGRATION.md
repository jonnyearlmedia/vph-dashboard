# VPH Dashboard — full-system integration spec (Jonny, Nov 30 2026)

The dashboard is NOT a standalone app. It is the VPH face of Jonny's whole system. If a piece of VPH state exists in two places and they can disagree, that is a defect. The Master Planner (vault-backed) is the hub; the dashboard is a view + control surface over the same state every other agent and app sees.

## The connected flows

1. **Intake → action items, automatically.** Trish's iMessages, VPH emails (Trish/Paradise/Brigitte), and anything Jonny captures manually are intake. Action items are extracted and created IN THE MASTER PLANNER (VPH list) with their source attached (message/email id + timestamp). The dashboard shows planner items — it never keeps its own private to-do list.
2. **Shoot creation from anywhere.** A new shoot is born the moment it appears in any intake channel (a booking email, a Trish message, a Cal.com booking, or Jonny adding it manually in the app) — one shoot record, created once, visible in the planner, the calendar/TickTick block, and the dashboard at the same time. The existing event layer (Cal.com → planner + TickTick, reschedule/cancel propagation) is the model: the dashboard plugs into it, it does not rebuild it.
3. **The shoot profile contains everything.** Brief, source messages/emails, schedule, media, edits, deliverables, delivery evidence, invoice and payment state — one profile per shoot, everything about that shoot reachable from it.
4. **Editing is part of the profile.** When Jonny imports media in Clip (his Mac editing app), he selects the shoot at import — that selection attaches the media and everything derived from it (exports, versions) to that shoot's profile automatically. If Clip needs code changes to support the shoot picker / profile hand-off, that is in scope: spec what Clip must expose (shoot list at import, shoot id attached to exports) in a CLIP-INTEGRATION.md note in this folder.
5. **Uploads land in the profile.** When a deliverable uploads (Box), the upload is recorded on the shoot profile AND counts as delivery evidence: the planner item and the dashboard state move together, stamped with who/what completed them and when. No state is ever updated in one place only.
6. **Money follows the shoot.** Invoice state (draft → sent → received → Trish's share paid) hangs off the shoot profile and the planner money items — same numbers everywhere, from the same source.
7. **Delivery to Trish is the shoot's HANDOFF PAGE, never a plain Box link (Jonny, Dec 1 2026).** The handoff page is part of the shoot profile, created early with the profile: it carries the status tracker (Scheduled → Shot → In Production → Ready for Review → Delivered), shoot info, the deliverables as download rows on the page (Box files sit behind the page — Trish never interacts with Box directly), the IG caption with a copy button, and the contact block. The automations generate/update the page and put its link in the drafted delivery message. It currently lives at jonny-os.vercel.app/handoff?id=<hash> and is moving to **jonnyearl.com/handoff/vph/<shoot-slug>** (Jonny's examples: /handoff/vph/rootedco, /handoff/vph/lightitup — path-based, NOT a subdomain). The move is jackie's project, run alongside the Clip build; full contract in CLIP-INTEGRATION.md §6.

## The shoot page lifecycle — the page IS the shoot's source of truth (Jonny, Dec 1 2026)

Jonny's ruling: the system takes over every workflow/process for a shoot end to end, all the way to sending the invoice (the way Syd does it), and each shoot's page is the canonical record of that shoot. No shoot facts live anywhere else — not in Notion, not hardcoded into a web page, not in a chat thread, not in an app's private store.

**How the page works today (read from ~/jonny-os by jackie, Dec 1 2026):** public/handoff.html renders one record — {assignment: name, type, status, shootDate, location, address, assetStatus, handoffDescription, igCaption, contactName/Email/Role; deliverables: [{name, Box shared-link url, type, status, meta}]; releases; publishedAt} — fed by a HARDCODED_HANDOFFS object baked into the deployed HTML (Osaka is in there, with a code comment admitting it) or by a Notion backend (/api/notion/handoff-get?token=, "VPH Assignment" rows). Both sources are manual and both die in the move.

**The design:**
1. **One record.** The vault-backed shoot profile (keyed by the Master Planner shoot id) holds every field the page renders, plus the money state. The page at jonnyearl.com/handoff/vph/<slug> is a render of that profile — same design/template as today's handoff.html, with its two data sources (hardcoded + Notion) replaced by one profile read. The slug is minted when the profile is born and the URL never changes for the life of the shoot.
2. **Born early.** Profile created (booking, intake, Cal.com, manual) → slug minted → page live immediately in Scheduled state with whatever is known (date, location, brief).
3. **Every stage is an event, every event re-renders the page:** booking confirmed → Scheduled · Clip import.completed → Shot/In Production · export.ready → deliverable candidates on the profile · Box upload verified → the delivery automation writes each deliverable's Box link + status into the profile, tracker flips to Ready for Review, then Delivered when the delivery message goes out · caption drafted → caption card on the page · invoice drafted → sent → payment received → money state on the profile and the page's record complete.
4. **The invoice is the last step of the same pipeline** (not a separate chore): generated from the profile (deliverables + rate), attached to the handoff link, queued for Jonny's one tap to send (his standing send gate), then payment is watched and the profile closes the loop.
5. **Clip Resolved never touches the page.** Clip emits the events and records Box links on the profile (CLIP-INTEGRATION.md §6); the automation layer (n8n / event consumer / dashboard automations) renders and updates the page.
6. **Hosting:** served from lexamac behind the Cloudflare tunnel on the jonnyearl.com apex path /handoff/vph/<slug> (the wishlist.jonnyearl.com pattern proves the tunnel route; the apex path needs its ingress entry).

## Rules
- One home per fact: planner/vault for work state, Box for files, chat.db/Gmail for communications. The dashboard reads (and, where Jonny acts in it, writes through the same APIs) — it does not fork state.
- Completions are evidence-driven (a Box upload, a sent email, a booking event), stamped completedAt/completedBy, and propagate to every surface.
- Anything the dashboard cannot yet do live must be labeled with its data's "as of" — never silently stale, never faked.

## It is an automation system, not a visual layer (Jonny, Nov 30 2026)
The dashboard is the control surface of automations that actually run. n8n (live at n8n.jonnyearl.com, already running Jonny's workflows) is the default engine; build whatever else is needed properly rather than faking it in the UI.

- **Suggested replies.** Every intake message/email that needs a response gets a drafted reply sitting on the item, written from the thread context and Jonny's tone. One tap for Jonny to send, edit, or discard. HARD RULE: drafts are suggested, never auto-sent — a message goes out as Jonny only with his tap (his standing gate across all his systems).
- **Intake automations.** New Trish message / VPH email → classified → action item created in the planner with source → shoot created if it's a booking → Jonny's dashboard and planner show it without anyone filing it by hand.
- **Lifecycle automations.** Booking confirmed → calendar/TickTick block + shoot profile created. Deliverable uploaded (Box) → profile updated + planner item closed with evidence + invoice state advanced. Invoice sent → payment watched; received → Trish's share flagged as owed until paid.
- **Watch automations.** Deadlines inside shoots (footage due, delivery due) surface themselves before they bite; a client thread gone quiet past its expected reply gets flagged with a suggested follow-up draft.
- Each automation is an n8n workflow (or a named service where n8n genuinely doesn't fit), listed in a WORKFLOWS.md in this folder with its trigger, inputs, outputs, and failure behavior. An automation that fails must fail loudly (planner alert item), never silently.
- This whole build doubles as the working proof for Jonny's AI-automation consulting: the patterns built here (intake → planner → drafts → lifecycle automations) are the sellable template. Build them like they'll be shown to a client.

## The 100 scenarios
This integration gets a scenario registry the way the orchestration system did: ~100 concrete scenarios covering intake variants (booking email vs Trish text vs manual add), shoot lifecycle states, reschedule/cancel propagation, import-in-Clip attachment, upload/delivery evidence, invoice/payment states, and failure cases (offline, missing credential, conflicting updates). Each scenario names the trigger, the expected state in EVERY surface (planner, TickTick/calendar, dashboard profile, Clip), and the evidence that proves it. Draft the registry as SCENARIOS.md in this folder; the build is not "integrated" until the scenarios pass or their blockers are stated precisely.
# The shoot system — build contract (2026-12-01)

Everything Jonny ruled in the 2026-12-01 main-chat design session, written as the contract the build follows. Owner: jackie. This section supersedes any older framing in this doc where they conflict. The lifecycle: **birth → profile → research → brief → shoot → ingest → edit → delivery → invoice → paid → archived.** Built VPH-first but template-shaped: client specifics (storage account, contacts, rates) are configuration, never hardwired, because other clients get their own dashboard modules on this same flow within weeks.

## Lanes (who does what)

- **n8n (lexamac)** is the event spine: webhooks in, stage events carried, page re-renders fired, research-owed and supervisor checks. It holds NO AI credentials and makes NO AI calls — it routes and records.
- **The Mac engine** (`automation/vph_auto.py`) keeps only the jobs that physically need Jonny's MacBook: Trish's iMessage (chat.db), Box Drive, Gmail drafts. Its intake is jackie's to maintain now — it is not rebuilt, its events feed the same spine.
- **jackie** is the researcher (she can actually look at the Instagram posts) and the builder of this system.
- **Syd** delivers: the leave-time brief (her own Instinct voice reading jackie's script) and the invoice execution (BILL + PDF + email in one pass). Syd does not research.
- **The profile is the record.** Every fact lives in the vault shoot profile (`VPH/Projects/shoot-*.md`, keyed by `planner_id`). Nothing about a shoot lives only in a chat thread, an app's private store, or an agent's memory.

## Birth — five doors, one funnel

Doors: (1) Trish books on the hub page / Cal.com → webhook; (2) Trish texts or emails a new shoot → intake classifies it a booking; (3) Jonny taps + New shoot in the dashboard; (4) Clip Resolved creates a new shoot at import; (5) Jonny tells an agent in chat. Doors 1–4 already run; door 5 is an agent creating the same records by hand through the same shapes.

At birth, automatically, in order: profile file created (planner_id as the shared key) → planner shoot item with a step per deliverable owed + the Invoice step → Box folder skeleton → slug minted and the handoff page live in Scheduled state → research job queued → calendar/TickTick block (Cal.com path exists; non-Cal.com shoots are a known gap, see Open items).

Profile additions this contract makes: `rate` (default **110**, dollars, adjustable per shoot — Jonny: it goes up or down by instance), an `## Expenses` section (see Invoicing), the research sections (`## Brief`, `## Sources` per the research skill), and a `## Brief script` section holding the spoken script Syd reads.

## Research layer

Standard: the `shoot-research-brief` skill (jackie's custom skill; vault copy in `Knowledge/VPH/System/`). Summary of the contract: research fires when a profile is born (the old system's autotrigger pattern) with a refresh pass closer to the shoot; it covers the assignment itself, **what was discussed in the emails** (especially threads an agent ran as Jonny — who he was speaking to, what was asked, what was promised), the place (site, Instagram, reviews), press and accolades, VPH's own history incl. the last 10 VPH Instagram captions, and the people (**who Jonny asks for on arrival, verified role — never assumed**) plus logistics. It produces: the story (owners, accolades — framed as things Jonny can say on arrival; he arrives already knowing it), the distinct thing, the primary angle, defensive flags, on-arrival questions, and **the solid 4, maybe 5 interview questions — never 10**. No invented facts; unclear is stated as unclear. No load-bearing predictive shot list. Downstream it feeds the handoff bio, the `## For Trish` text, the brief, and after the shoot the caption (standard: last 10 VPH captions studied + Paradise's SEO guidance honored).

## The brief (delivery of research)

The night-before strategist brief is **dropped** (Jonny, 2026-12-01). The brief fires **one hour before Jonny has to leave** for the shoot — leave time, not shoot time (leave-time computation is an open build item: real start minus drive time from the profile address minus his padding). **Audio is the main format**: a spoken script (~5 minutes is fine) written by jackie into the profile's `## Brief script`, read by Syd in Instinct's own voice, sent by iMessage with the text brief and the 4–5 questions. Jonny listens while driving; assume he cannot read. Jonny does not open the Muse app (or any app) to receive it — iMessage is the channel. Syd reads jackie's research from the profile; if research is missing at fire time, that is a system failure to surface, not a silence.

## Handoff page

URL: `jonnyearl.com/handoff/vph/<slug>` — a path on the apex, never a subdomain. The page is a **render of the profile** (the jonny-os `handoff.html` design/template ported to lexamac), replacing both old data sources (the hardcoded object and the Notion fallback). Born at Scheduled, re-rendered at every stage event, the URL never changes for the life of the shoot. Trish's side is **view/download only — no approval layer** (Jonny ruling). Clip Resolved never touches the page: Clip's job ends at verified Box upload + the events (`import.completed`, `export.ready`, delivered) with Box links recorded on the profile; the automation layer updates the page.

**Delivery trigger, precisely:** Box confirms every owed deliverable uploaded **AND** the page is complete (bio on, caption written, deliverables listed) → the profile flips to delivered → the delivery email to Trish with the page link is drafted → **Jonny taps send** (the approval gate lives here, on client delivery) → the profile records the send. Files alone never trigger a send.

Old shoots (Osaka, Align, Rooted) are **not** rebuilt and get no new profiles/slugs (Jonny ruling); their existing links stand.

## Invoicing — the ledger is the truth

- **The ledger**: a page in the VPH vault (`Knowledge/VPH/Money/Invoice ledger.md`). The moment a shoot is delivered, a line item writes itself: shoot, delivered date, deliverables, the rate from its profile, profile link, status `uninvoiced`. **Whatever is on the ledger is confirmed billable — there is no other test and no approval step.**
- **Reimbursements**: expenses live on the shoot profile's `## Expenses` (what, amount, date, receipt link). Added by telling an agent ("reimburse: $24 parking for Light Up"), the dashboard's add-expense control on the shoot card, or forwarding a receipt (intake files it). At delivery — or immediately for a shoot-less expense via an agent — the expense writes a ledger line marked **reimbursement**, tied to its shoot, added into the invoice total.
- **The runs**: the 1st and the 15th of the month, automatic (plus manual trigger any time). The system hands Syd the run: all `uninvoiced` lines and the total.
- **Execution is Syd's, whole**: she builds the BILL invoice (BILL has no usable API — browser only — and Syd is the agent who navigates it), generates the branded PDF (the pattern from Jonny's sent mail), and sends the email — one pass, from the ledger, with no back-and-forth and no approval. She marks the lines invoiced with the invoice number; profiles flip `invoice: sent`; the money watch completes them on the BILL paid evidence (`invoice: paid`).
- **Archive**: every sent invoice PDF is pulled from the Sent email and filed to Jonny's Google Drive business folder, linked from the ledger line (`invoice_link` on the profile too). Tax season = one folder, not a hunt.
- **No share exists.** The money flow is: invoice via BILL → Trish accepts → Jonny is paid. The engine must never create a share item (removed 2026-12-01).

## The general intake layer (under everything, not a VPH feature)

Every action item arriving by email or iMessage — any sender, shoot-related, admin, or personal — is classified into exactly four buckets: **(1) schedule it** (calendar/TickTick with real buffers), **(2) an agent can do it** (routed to the owning agent with a definition of done; completes on evidence, never on a claim), **(3) only Jonny can do it** (a Master Planner item, enriched, the ask stated plainly), **(4) fyi** (filed, silent). Same rules as the VPH intake: source attached, deduped on the source reference, never a second copy. The VPH intake, the reconciliation sweeps, and the iMessage self-thread inbox are instances of this layer today; the build unifies them under these rules.

## Supervision

Every stage transition is an event the spine can check: a profile older than a day with empty research sections, a delivered shoot with no ledger line, a ledger line uninvoiced past a run date, a page that failed to re-render — each is a failure that files a planner alert, the way the Mac engine's automations already do. The five supervisor workflows in `n8n/` get imported into n8n on lexamac as part of this build.

## Open items (jackie's list, flagged to Jonny 2026-12-01)

Leave-time computation · releases tracking on the profile (who signed, who is missing, where forms live) · revision state (which cut is current, what Trish has approved) · late-born shoot degradation (what the brief becomes with 3 hours' notice) · booking confirmation content (what Trish receives when she books — verify end to end) · non-Cal.com shoot calendar blocks · Clip v2 steps 9/12 + shoot-picker merge (Claude's lane; until then delivery state comes from the Box watcher).

## Addendum 3 — The dashboard is a command center (Jonny, 2026-12-01)

Jonny's day-one spec (2026-11-30, restated emphatically 2026-12-01): the VPH Dashboard is a Mac app because Jonny ACTS from it. It is an internal software tool — a command center — never a read-only visual layer. Any pass that ships view-only is a wrong build. If Jonny can do it by texting an agent, he can do it in the app in fewer taps.

### The action set (pass 3)
- **Action items:** the app lists the VPH planner list and the intake queue. Jonny can ADD an item (title + note → planner via the guarded API), COMPLETE one (same evidence rules the engine uses), and re-bucket one (schedule it / agent does it / Jonny only / fyi).
- **Replies in-app:** suggested replies (Trish iMessage + VPH email) are editable in the app and SEND from the app on Jonny's tap. iMessage sends go out through the Mac's Messages (the app lives on the same machine as chat.db); email sends go through Gmail. This is the one deliberate send path in the system — the human in the app sends; the engine still never sends. Every send is recorded on the shoot profile / planner item it belongs to.
- **Per-shoot actions on the shoot card:** add an expense (writes the profile's Expenses section in the standard line format), fire the delivery draft, re-run the research pass, open the handoff page, set the current revision.
- **Triggers:** run the invoice hand-off now (not just on the last-day-of-month), re-run an automation, refresh a shoot's Box state.

### Rules
- All writes go through the same guarded APIs as everything else (expected_revision + request_id, verify by readback). The app keeps NO private store of shoot or item state — the profile and the planner remain the truth.
- Sends from the app are Jonny's own act (his tap), so no extra approval layer is added on top — the tap IS the approval.

## Addendum 4 — The autonomy tiers: when an action item is DONE by an agent, not listed (Jonny's question, jackie's line, 2026-12-01)

The capture layer's "an agent does it" bucket is governed by three tiers. This is the standing definition every agent classifies against.

**Tier 1 — just done, reported after.** Anything reversible, internal, or mechanical whose done-state is provable: scheduling/rescheduling Jonny's own blocks, capture, filing, planner hygiene, ALL research, creating drafts of anything, chasing/verifying information, and the internal machine (ledger lines, handoff page updates, folders, agent-to-agent messages). No tap, no draft review.

**Tier 2 — done, but Jonny sees it before it leaves.** Anything that speaks AS Jonny to a real person or commits him (a date, a price, a deliverable). Replies are drafted from the actual thread + profile + what was already promised — never template-brainless (the standard: the Amy email, 2026-12-01). Jonny's tap sends, ideally in the dashboard (Addendum 3). The work is 100% done; only the voice is his to release.

**Tier 3 — never automated, only prepped.** Money out, signatures, accepting terms, deleting real work, anything legal. Agents build everything up to the final act.

**Graduation (tier 2 → tier 1) is by TYPE, never by vibes.** A reply type graduates when it is pure acknowledgment or pure fact restated from the record ("got it, adding that" / "the shoot is 4:30 on Crescent Drive" / "received, thank you"). Jonny approves a TYPE once; the system then sends that type itself and logs every send where he can see it (dashboard + Change log). Anything negotiating, apologizing, promising new work, or answering something the record does not already settle stays tier 2 permanently. A type can be revoked at any time.

**The done-state test.** An item is agent-doable only if it can name its done-state and the evidence that proves it ("reply sent — in the Sent folder"). If it cannot, it is not an item yet: break it down until each piece can, or it honestly belongs to Jonny (tier 3 / Jonny-only bucket).

## Addendum 5 — Manual adds, meeting intake, memory in the app, AI in the system (Jonny, 2026-12-01)

**Manual add is a first-class door.** Action items are extracted from email + iMessage into the to-do list (the planner) — and Jonny can add to that same list manually, in the dashboard, in seconds (quick-add: title, optional note, bucket). A verbal ask, a thought in the car — it lands in the same list with the same rules as an extracted item (source marked "manual"). No separate list, no second class.

**Meeting intake (new layer).** Jonny records meetings — Zoom and in person. The dashboard gets a Meetings section:
- Ingest: Jonny uploads a recording in the dashboard, OR recordings land automatically (Zoom cloud recordings / a watched folder — both routes feed the same pipeline).
- Pipeline: transcribe (the existing transcription stack) -> summary + decisions + action items extracted -> action items filed to the planner with the meeting as their source -> transcript + meeting note saved into the vault (shared memory), linked from the dashboard.
- The meeting note carries: who was there, what was decided, what was promised (by either side), and the items it produced. A meeting is an intake source like email and iMessage — it goes through the same tiers (Addendum 4).

**The app reads THE memory.** Jonny asked whether the app can have "a whole memory and understanding of everything." Yes — the way it already works underneath: the vault/shared memory IS the one memory (people, shoots, decisions, history), and the dashboard surfaces it: search the memory from the app, see a shoot's whole history, a person's file, the decisions behind an item. The app never grows a second private memory — it is a window into the one shared memory every agent uses, so what the app knows and what the agents know can never drift apart.

**AI lives in the system (Jonny's ruling, 2026-12-01).** Jonny is not afraid to use his Claude/Anthropic key to put AI wherever it improves a part — classification, drafting, meeting summaries, memory search. Preference order: (1) plumbing stays deterministic and AI-free where it works (sustainable without AI is the goal for mechanics), (2) where AI makes a part materially better, the SYSTEM gets its own AI via Jonny's Anthropic key — the system should be its own, not routed through jackie, (3) jackie-delegation is the fallback, not the design. This settles the direction of the long-open planner-server Anthropic key question: the key goes into the system; only the mechanics (generated vs pasted) remain Jonny's pick.

## Addendum 6 — The AI placement map (Jonny, 2026-12-01)

Where in-system AI (Jonny's Anthropic key) replaces an iffy part or unlocks a new one. Standing behavior: jackie flags new candidate spots whenever she sees one, in the moment — Jonny asked for this explicitly.

**Iffy today -> AI makes it solid:**
1. Intake classification. The engine falls back to keyword rules when its claude -p call fails — keywords miss asks buried in long emails and misfile chit-chat. In-system AI with the full thread classifies + buckets + enriches in one pass. This is the capture layer's quality ceiling; it is the first placement.
2. Captions + intro hooks. Jonny's standing complaint: they need hand-holding. At delivery, AI drafts the caption + hooks from the profile (story, angle, last-10-VPH-captions style, Paradise SEO guidance) onto the handoff page for his one tap.
3. Brief first drafts. The research pass starts from sources; AI drafts the brief fields from the assignment + place + thread so the agent pass edits instead of starting cold. Decisive for late-born shoots (an instant decent draft beats no brief).
4. Suggested replies. Same upgrade as classification: profile + thread context in-system, the not-brainless standard, instead of thin fallback drafts.
5. Receipt -> expense line. A forwarded receipt photo/email is read by AI vision: amount, what, date extracted into the profile's Expenses lines, image kept as proof. Today a human reads it.
6. Reconciliation residue. Deterministic keys handle most matching; the fuzzy remainder (is this email about that item?) is judgment — AI with the item's full context, fewer phantom flags.
7. Money-watch parsing. Regex catches the standard BILL/card notices; an AI pass over the odd ones catches what patterns miss (the Workspace suspension was found by reading, not matching).

**Not possible before -> now possible:**
8. Semantic memory search. The vault is keyword-searched today; embedding search over the shared memory is what makes "the app understands everything" real — ask a question, get the decision/thread/profile that answers it.
9. Meeting intake (Addendum 5). Transcription is plumbing; the summary, decisions, and action-item extraction are AI. Without it the layer does not exist.

**Stays deterministic on purpose:** bookings propagation, rollover/board math, delivery confirmation from Box flags, ledger writes, watchdog signals. Provable beats clever for anything that moves money or marks things done.

## Addendum 7 — Outreach: Jonny's own pipeline is a first-class section (Jonny, 2026-12-01)

The fact that forced this (Jonny, 2026-12-01): the majority of his recent shoots were NOT coordinated by Trish — they are his own outreach (Align Yoga is the standing example), and that outreach is tracked nowhere. The lifecycle therefore has two birth doors at scale: Trish bookings AND Jonny's outreach conversions. This is why client-as-configuration (Addendum/main spec) was the right call: an outreach client is a direct client, not a VPH shoot.

**The outreach record** (one per prospect, in the vault — Knowledge/Business/Outreach/, with a register page): business, contact (name + verified role), channel (IG DM / email / in person), what was pitched, every touch with dates, status, next step + its date.
Statuses: lead -> pitched -> replied -> in talks -> booked -> shot -> delivered -> paid -> repeat (or dead). 

**The trigger.** Status -> booked births a shoot profile through the same profile-first door as every other shoot (client = the business itself; rate set per instance; the full lifecycle — research, brief, handoff page, ledger — runs unchanged).

**Follow-up pressure.** Outreach dies quietly without follow-ups: a record with no reply inside its window surfaces as a planner nudge + a drafted follow-up (tier rules apply — the draft waits for his tap until a follow-up type is approved). Gone-quiet is a system state, not Jonny's memory problem.

**Intake knows outreach.** Replies to his outreach (email/DM) are recognized by the capture layer and attached to the outreach record (same dedup/source rules), updating its status — Amy's Align emails would have landed on the Align record automatically.

**Dashboard.** An Outreach section: the pipeline as a board (status columns), add-a-prospect in seconds (manual door), each record opening into its touches, its linked shoot profile, and its memory page. Same rule as everywhere: the vault records are the truth; the section is a window + a set of controls, not a private store.

First record: Align Yoga (filed 2026-12-01 from verified history: Amy, admin@alignyoga.studio; shot and delivered Nov 2026; video approved by Amy Nov 30; invoiced $110 on invoice 2026-4119).
