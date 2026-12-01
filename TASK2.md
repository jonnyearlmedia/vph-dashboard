# VPH Dashboard — pass 2: integration + automation

You are working in ~/Code/vph-dashboard. Pass 1 is done (see BUILD-RESULT.md). Read INTEGRATION.md and CLIP-INTEGRATION.md in this folder before anything else — they are Jonny's requirements, stated by him tonight, and they outrank the pass-1 scope where they differ. Then implement, in this order:

## 1. Profile-first shoot creation
When a VPH shoot is created (from the planner, a booking, or intake below), its enriched profile AND its Box folder skeleton are created at that moment — client, date, brief, deliverables owed — named from the profile. If Box write access is not reachable from this machine, build everything up to that call and record the blocker precisely in the result file. No silent skips.

## 2. n8n automation workflows
Build these as real n8n workflows (n8n is live at n8n.jonnyearl.com; its data lives on the agent VM — if you cannot reach the n8n API from this machine, deliver importable workflow JSON files in this folder instead and say so). Document every workflow in WORKFLOWS.md: trigger, inputs, outputs, failure behavior (failures must file a planner alert item, never die silently).
- Intake: new Trish iMessage or VPH email → classify → action item in the Master Planner (VPH list) with the source attached → if it's a booking, the shoot profile (item 1) is created.
- Delivery: a deliverable appearing in the shoot's Box folder → profile updated → planner delivery item closed with that evidence → invoice state advanced.
- Money watch: invoice sent → payment watched; received → Trish's unpaid share flagged until a payment to her is recorded.
- Reply drafts: intake that needs a response gets a suggested reply drafted from thread context, attached to the item in the app. Drafts are NEVER auto-sent.

## 3. Suggested replies in the app
Surface the drafted replies from the workflows on the intake items in VPH Dashboard.app — one tap to open in Gmail/Messages with the draft, edit, or discard. Nothing sends as Jonny without his action.

## 4. Clip Resolved integration (in ITS repo: ~/Documents/ChatGPT/clip-resolved)
Per CLIP-INTEGRATION.md: the planner shoot id is the shared key. Add: profile picker at the shoot classification/confirmation step (pre-created enriched profiles from the planner, with briefs), the picked id stored on ShootGroup/ProjectRecord and written into the verified-offload manifest, and the "new shoot" fallback for off-book work. Changes go in the Clip Resolved repo itself, following its AGENTS.md/CLAUDE.md and PRODUCT_LAW — build it and run its relevant tests; record exactly what passed.

## 5. SCENARIOS.md
Draft the scenario registry per INTEGRATION.md: ~100 scenarios across intake variants, shoot lifecycle, reschedule/cancel, Clip import attachment, delivery evidence, money states, failure cases — each naming the trigger, the expected state in EVERY surface, and the proving evidence.

## Finish line
Rebuild/reinstall the app if you changed it, verify, and write BUILD-RESULT-2.md in this folder: per item — done and how you verified it, or blocked and precisely why. Log the work in the shared change log the way pass 1 did. Work autonomously; fix problems yourself; do not stop at instructions for the user.
