# VPH Dashboard — pass 3: the command-center action layer

You are working in ~/Code/vph-dashboard. Passes 1 and 2 are done (see BUILD-RESULT.md and BUILD-RESULT-2.md). Read INTEGRATION.md before anything else — Addendum 3 in full (it defines this pass), and Addendum 4 (the autonomy tiers the actions operate under). Addendum 3 is Jonny's spec, stated by him: the dashboard is a command center, never a read-only visual layer. If Jonny can do it by texting an agent, he can do it in the app in fewer taps. Implement, in this order:

## 1. Action-items panel
The app lists the VPH planner list and the intake queue. From inside the app Jonny can:
- ADD an item (title + note → Master Planner via the guarded API: expected_revision + request_id, verify by readback)
- COMPLETE one (same evidence rules the engine uses)
- RE-BUCKET one (schedule it / agent does it / Jonny only / fyi)

## 2. Replies in-app — the deliberate send path
Suggested replies (Trish iMessage + VPH email) are editable in the app and SEND from the app on Jonny's tap. iMessage sends go out through the Mac's Messages (the app lives on the same machine as chat.db); email sends go through Gmail. This is the one deliberate send path in the system — the human in the app sends; the engine still never sends. Every send is recorded on the shoot profile / planner item it belongs to. No extra approval layer is added on top — the tap IS the approval.

## 3. Per-shoot actions on the shoot card
- Add an expense (writes the profile's Expenses section in the standard line format)
- Fire the delivery draft
- Re-run the research pass
- Open the handoff page
- Set the current revision

## 4. Automation triggers
- Run the invoice hand-off now (a manual trigger, not just on the last day of the month)
- Re-run an automation
- Refresh a shoot's Box state

## Rules
- All writes go through the same guarded APIs as everything else (expected_revision + request_id, verify by readback). The app keeps NO private store of shoot or item state — the profile and the planner remain the truth.
- Follow the project's existing build conventions: the app is app/main.swift + web/; ./build.sh builds and installs to /Applications and is the ONLY route that syncs automation/vph_auto.py into the app bundle. Do not hand-edit the bundle copy at /Applications/VPH Dashboard.app/Contents/Resources/automation/vph_auto.py.
- Addendum 5 (meetings) and Addendum 7 (outreach) come AFTER pass 3 — do not build them in this pass.

## Finish line
Rebuild/reinstall the app via ./build.sh, verify each action actually works, and write BUILD-RESULT-3.md in this folder: per item — done and how you verified it, or blocked and precisely why. Log the work in the shared change log the way passes 1 and 2 did. Work autonomously; fix problems yourself; do not stop at instructions for the user.
