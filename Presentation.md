# Presentation

_Placeholder — once the deck and recording exist, replace this with:_
- Link to `Presentation.pdf` (exported from the slide deck).
- Unlisted YouTube URL to `Presentation.mp4`.

## Suggested outline (fill in once you build the deck)

A reasonable slide order, based on what's actually implemented:

1. **What Fitted is** — the one-line pitch + a screenshot of the
   Fitting Room.
2. **The minimum complete workflow** — the 6 steps from the proposal
   response (auth → photo analysis → voice → agents → display/save →
   deploy), each with a short screenshot.
3. **Agent architecture** — the Orchestrator diagram (StyleAnalyst →
   loop(LookBuilder ⇄ LookCritic)), and the one thing worth
   highlighting: code-enforced rules always override the model's
   verdict, demonstrated by the automated test.
4. **What changed from the proposal, and why** — the table already
   written up in the proposal-feedback response (Google Photos only,
   Google Identity Services instead of Firebase Auth, one Cloud Run
   service, etc.) — this shows you responded to the review, which the
   review itself asked for.
5. **Analytics & Logging** — what's tracked (GA4 client + server) and
   logged (Cloud Logging both sides), and why they're two different
   requirements being satisfied two different ways.
6. **Live demo** — either live or recorded, walking through sign-in →
   photo → voice → Generate Looks → save to My Looks.
7. **What's deferred to a later phase, on purpose** — Presenter agent,
   virtual try-on, voice refinement, Pinterest — framed as "staged
   deliberately," not "ran out of time."
