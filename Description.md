# Description

**Commit history screenshot:** _paste a screenshot here. On GitHub:
open the repo → **Insights** → **Commits**, or just the repo's main
page's commit count link (e.g. "127 commits") → screenshot the list._

**Issue board screenshots (5, over time):** _once GitHub Issues exist
for this project (one per component — see the project tracker), take
5 screenshots of the Issues board at different points as work gets
done, spaced out over the remaining weeks. A single screenshot taken
right before submission does not satisfy this — it has to show
progress over time, so start taking these now rather than waiting._

## Major code files

### Backend (`backend/`)
- `app.js` — Express entry point; mounts every route (including
  `/api/logs`), serves the built frontend as static files in
  production, sets the JSON body size limit (photos/audio arrive as
  base64), starts the server.
- `middleware/verifyGoogleToken.js` — verifies the Google ID token sent
  with every request and attaches the signed-in user's id/email/name to
  `req.user`.
- `config/firestore.js` — the one shared Firestore client every other
  file imports from.
- `services/geminiService.js` — every Gemini API call in the app goes
  through here: `analyzeOutfitPhoto()`, `parseVoiceRequest()`, and the
  shared `generateStructured()` helper the agent pipeline reuses. Also
  where every Gemini call is tracked (GA4) and logged (Cloud Logging).
- `services/googlePhotosService.js` — creates/polls a Google Photos
  Picker session and downloads the bytes of whatever the user picked;
  also tracked and logged.
- `services/analyticsService.js` — sends server-side events to GA4 via
  the Measurement Protocol (no browser SDK available server-side).
- `services/loggingService.js` — writes structured entries to Google
  Cloud Logging, tagged by `source: "backend"` or `"frontend"`.
- `agents/schemas.js` — the exact JSON shape Gemini is constrained to
  return at each step (Style DNA, a look set, LookCritic's critique).
- `agents/lookRules.js` — deterministic (non-AI) checks: budget math,
  unknown product ids, category completeness, avoid-words, duplicates.
- `agents/orchestrator.js` — the Orchestrator agent itself: coordinates
  StyleAnalyst, then a bounded LookBuilder ⇄ LookCritic loop (max 3
  iterations) with a rule-check callback that can override the model's
  verdict. Presenter is named here as a planned 4th agent, not yet
  implemented (see the TODO comment in the file).
- `routes/auth.js`, `routes/photos.js`, `routes/audio.js`,
  `routes/looks.js`, `routes/logs.js` — the HTTP endpoints the frontend
  calls, each thin and delegating to the services/agents above.
  `routes/logs.js` is the relay the frontend posts its own log events
  to, so client-side and server-side logging land in the same stream.
- `data/products.js` — the server-side copy of the product catalog,
  used to validate looks the agents propose.
- `tests/lookRules.test.js`, `tests/orchestrator.test.js` — automated
  tests (Node's built-in test runner) covering the rule-check logic and
  the full Orchestrator flow, including the "a hard rule failure always
  forces revise" guarantee, with no live Gemini or Firestore calls.

### Frontend (`frontend/src/`)
- `App.jsx` — root component for the React SPA; owns the lifted state
  (photo, selected product, favorites) shared across the Shop /
  Fitting Room / My Looks pages, and tracks SPA route-change pageviews.
- `LoginApp.jsx` — Project 1's intentionally-simulated login/Create
  Account flow (never connects to a real backend — see the course
  spec for that page); separate from the real Google sign-in below.
- `pages/FittingRoomPage.jsx` — the main page: the Project 1 two-column
  layout, plus the Project 2 "Get AI Style Recommendations" section
  (real Google sign-in, Google Photos import, voice recording,
  generated looks).
- `pages/MyLooksPage.jsx`, `pages/ShopPage.jsx` — the other two SPA
  routes.
- `hooks/useGoogleAuth.js` — wraps Google Identity Services: the real
  "Sign in with Google" (ID token) plus the separate OAuth consent flow
  for Google Photos access (access token) — two different scopes/tokens
  by design.
- `hooks/useGooglePhotosPicker.js` — drives the Photos Picker session
  create/poll/analyze flow against the backend.
- `hooks/useVoiceRecorder.js` — wraps the browser's MediaRecorder API
  and sends the result to the backend for parsing.
- `components/GoogleSignInButton.jsx`, `StyleRequestRecorder.jsx`,
  `LookResultsPanel.jsx` — the Project 2 UI pieces that aren't in the
  reused Project 1 component set.
- `services/apiClient.js` — the one shared `fetch()` wrapper every
  backend call goes through.
- `services/analytics.js` — wraps `react-ga4` for client-side GA4
  tracking (page views + custom events).
- `services/logger.js` — fire-and-forget POST to `/api/logs`, so
  frontend events land in the same Cloud Logging stream as the backend.
- `services/tryOnService.js` — Project 1's simulated single-item
  try-on; kept as-is and still used by the original flow.
- `data/products.js` — the mock product catalog (frontend's copy; the
  backend has its own copy in `backend/data/products.js` used to
  validate agent output independently).
