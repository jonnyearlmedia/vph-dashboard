# Build the REAL VPH Dashboard Mac app

You are working in ~/Code/vph-dashboard. Read DESIGN.md in this folder first — it is Jonny's actual spec for this dashboard. Then read jonny-s-dashboard-demo.html.

## The honest situation
The HTML file is a static snapshot mock. It LOOKS like the dashboard but its data is baked in — it is not the product Jonny asked for. Do not just wrap it in a web view and call it done. Your job is to build the real thing, using the HTML's visual design as the starting UI.

## What the app must be
A native macOS app (Swift, AppKit; WKWebView is fine for rendering the UI) named "VPH Dashboard", bundle id com.jonnyearlmedia.vphdashboard, installed to /Applications/VPH Dashboard.app. VPH/Trish work ONLY — no personal, school, or other content anywhere in it.

## Sections, wired to live sources (per DESIGN.md)
1. **iMessage intake** — Trish's thread (Patricia Snowden, +19258040978) read from ~/Library/Messages/chat.db on this Mac (read-only; message text is often in the attributedBody blob when text is NULL). Show the recent thread as a feed.
2. **Email intake** — Jonny's VPH email with Trish/Paradise (patricia@visitpleasanthill.com, Brigitte Onorato). Use the sources reachable from this machine; if Gmail access isn't available to the app, say so in BUILD-RESULT.md instead of faking it.
3. **Action items** — from the Master Planner, VPH list, via its API: POST https://shmack.tail35991b.ts.net/tasks/call (agent bearer keys live on lexamac under the Shared AI Memory state/app-credentials and in ~/workspace agent key files on the agent VM; if you cannot obtain a working credential from this machine, build the section against the API contract and record the blocker precisely in BUILD-RESULT.md — never hardcode fake items).
4. **Shoots pipeline + calendar** — booked → shot → delivered → paid states, from the planner data.
5. **Deliverables** — traced to evidence (Box files / sent email), never marked delivered without a source.
6. **Invoice queue / money** — invoice states (draft → sent → received → share paid out), real figures only.
7. **Reels** — Jonny's four reels on @visitpleasanthill ONLY (Osaka Marketplace, Crescent Bistro, Tacos El Patron, The Royale Eatery). Public numbers only; label the date of any count; never invent analytics.

Where a live source genuinely cannot be wired in this pass, keep the section with the current snapshot data and an honest "as of" date on it. Never present stale data as live.

## Finish line
- App builds and installs to /Applications/VPH Dashboard.app; launch it and verify each section renders its data (screenshot or equivalent proof).
- Write BUILD-RESULT.md in this folder: per section — live or static, the exact source it reads, and any blocker stated precisely.
- Work autonomously. Fix build problems yourself. Do not stop at instructions for the user.
