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

## AI Agent Architecture

Fitted's recommendation flow is built from six named agents, coordinated
by one Orchestrator, rather than a single unlabeled Gemini call.

### The six agents

- **Orchestrator** — the top-level agent. Decides what runs next and in
  what order; nothing else in the backend talks to Gemini or the rule
  checker directly.
- **StyleAnalyst** — summarizes a user's photo analyses into a "Style
  DNA" profile (colors, silhouettes, aesthetic, formality).
- **LookBuilder** — proposes complete outfit looks from the product
  catalog, using the Style DNA and the user's spoken style request.
- **LookCritic** — reviews each look against deterministic rules (budget,
  category completeness, avoid-words, duplicates) and its own judgment
  (style fit, weather, occasion).
- **Presenter** — *(planned, not yet implemented — see the TODO comment
  in `backend/agents/orchestrator.js`)* will write a stylist note for the
  winning look, generate a try-on preview image, and save the result.
- **StyleScout** — *(independent of the Orchestrator)* given a reference
  photo, searches the product catalog by visual similarity using Vertex
  AI's multimodal embeddings (not text tags), then has Gemini curate and
  explain the best matches. Lives in `backend/agents/styleScout.js`,
  triggered by `POST /api/style-search`. See **Visual similarity
  search** below.

`backend/agents/orchestrator.js` is the Orchestrator agent. It runs:

**Orchestrator** -> StyleAnalyst (sequential, once) -> loop(LookBuilder
<-> LookCritic, bounded at 3 iterations) -> Presenter (named, not yet
implemented)

This mirrors how Google's ADK would structure the same thing: the
Orchestrator plays the role of a top-level `SequentialAgent`, and the
loop inside it plays the role of a nested `LoopAgent`. The one exported
entry point, `runOrchestrator()`, is the only place in the backend that
talks to the agent pipeline -- `routes/looks.js` calls it and nothing
else touches Gemini or the rule-checker directly.

### Implementation status (updated as the tool-calling rework lands)

| Agent | Status today | Planned upgrade |
|---|---|---|
| Orchestrator | Implemented — hard-coded sequential + loop control flow | — |
| StyleAnalyst | Implemented as a single structured Gemini call | Real tool-calling: `getPhotoAnalyses(uid)`, `analyzeNewPhotos(uid)` |
| LookBuilder | Implemented as a single structured Gemini call (full catalog pasted into the prompt) | Real tool-calling: `searchCatalog(filters)`, `getProduct(id)` |
| LookCritic | Implemented as a single structured Gemini call + a code-level rule override that always has final say | Real tool-calling: `checkBudget(look, budget)`, `checkAvoidList(look, brief)` — kept as a hybrid, since the code-level check must never become optional |
| Presenter | Not yet implemented | Tools: `renderTryOn(photo, products)`, `saveLook(uid, look)` |
| StyleScout | Implemented — deterministic visual-similarity ranking (code) + one structured Gemini call to curate | Real tool-calling: `searchByImage(embedding)` |

None of the implemented agents currently use Gemini's real function-calling
API — each is a single prompt-in/structured-JSON-out call, with the
*orchestration* (which step runs next) and the *rule-checking*
(`checkLookRules()`) both handled by plain application code rather than by
the model deciding to invoke a tool. That is the gap the "planned upgrade"
column above is closing, and it is the task each teammate picked up at the
Nov. 6 meeting (StyleAnalyst/LookBuilder — Marianna, LookCritic — Nico,
Presenter — Alexandra, Orchestrator/Agent Integration — Brent).

### Is each component an API endpoint or an agent tool?

| Component | Endpoint or tool? | Why |
|---|---|---|
| P1 — Photo Analysis | Tool (planned) for StyleAnalyst: `analyzeNewPhotos(uid)` | StyleAnalyst should decide when a photo needs (re-)analyzing, not the frontend |
| P2 — Photo Check | API endpoint | A synchronous UX gate right after upload, before any agent runs — nothing decides to invoke it |
| P3 — Virtual Try-On | Tool (planned) for Presenter: `renderTryOn(photo, products)` | Presenter decides when the winning look is ready to render |
| A1 — Voice Style Request | API endpoint | User-triggered, one-shot, no agent decision involved |
| A2 — Voice Refinement | API endpoint | Parses the follow-up into structured changes that feed the *next* Orchestrator loop iteration — the loop consumes its output, it isn't called mid-reasoning |
| StyleAnalyst | Agent | Reasons over a user's photo history to build a profile |
| LookBuilder | Agent | Reasons over the catalog + Style DNA + request to compose looks |
| LookCritic | Agent (hybrid) | Judges style fit beyond what code can check, but the code-level rule check runs unconditionally as a safety net regardless of whether the model also calls it as a tool |
| Presenter | Agent | Will decide when a look is ready to present and render |
| Orchestrator | Neither | It's the coordinator, invoked through one HTTP endpoint (`POST /api/looks/generate`) |
| StyleScout | Agent (hybrid) | Reasons over which visually-similar candidates fit; the similarity ranking itself is a deterministic code step, same hybrid pattern as LookCritic |

### Step by step: how the agents interact

1. The frontend has already gathered a signed-in user's photo analyses
   (via Google Photos or local upload + Gemini) and a parsed voice style
   request, and calls `POST /api/looks/generate`.
2. The **Orchestrator** calls **StyleAnalyst** once with the photo
   analyses. StyleAnalyst returns a Style DNA profile (JSON matching
   `styleDnaSchema`).
3. The Orchestrator enters a loop, bounded at 3 iterations:
   1. **LookBuilder** is called with the Style DNA, the style request,
      and (after the first round) the previous round's critique. It
      returns a set of candidate looks built from real product IDs.
   2. Before LookCritic runs, plain code (`checkLookRules()`) checks
      each look against budget, category completeness, avoid-words,
      duplicates and unknown product IDs — the "before-agent callback,"
      deterministic and model-free.
   3. **LookCritic** is called with the Style DNA, the request, the
      looks, and those rule-check results. It returns a critique:
      `verdict: "pass" | "revise"` plus a list of issues.
   4. `applyRuleOverride()` — the "after-agent callback" — forces
      `verdict: "revise"` if any code-level rule failed, even if the
      model said "pass." This is the one guarantee the whole pipeline is
      built to prove: a hard rule violation can never be waved through,
      regardless of what the model claims. (Proven directly by the test
      suite in `backend/tests/orchestrator.test.js`.)
   5. If the verdict is "pass," the loop ends early. Otherwise,
      LookBuilder's next prompt includes every issue from the critique,
      and the loop repeats (up to 3 rounds total).
4. *(Planned)* **Presenter** will take the final looks and critique,
   write a stylist note, generate a try-on preview image, and save the
   result. Until Presenter exists, the Orchestrator saves the result
   directly to Firestore itself.
5. The final result — looks, critique, and a full per-iteration agent
   trace — is returned to the frontend and rendered in the Results panel.

### Visual similarity search: how StyleScout works

A separate flow from the Orchestrator above, triggered by
`POST /api/style-search` with a reference photo instead of a spoken
style request:

1. The reference photo is embedded by **Vertex AI's multimodal
   embeddings** model (`backend/services/embeddingsService.js`) into a
   vector describing its visual features (silhouette, color, texture).
2. Every catalog product photo is embedded the same way — lazily on
   first use, or ahead of time via `npm run embed-products`
   (`backend/scripts/precomputeProductEmbeddings.js`), cached to
   `backend/data/productEmbeddings.json`.
3. `rankByVisualSimilarity()` (pure code, `backend/agents/styleScout.js`)
   ranks the catalog by cosine similarity and returns the top 5 —
   deterministic, same "code decides facts" pattern as `lookRules.js`.
4. Gemini curates those 5: which actually fit this person's taste
   (and Style DNA / style request, if available), with a reason each.

```mermaid
flowchart LR
    PHOTO["Reference photo"] -->|"multimodal embedding"| VERTEX["Vertex AI<br/>Multimodal Embeddings"]
    CATALOG[("Product catalog<br/>(10 items)")] -.->|"embedded once,<br/>cached"| VERTEX
    VERTEX -->|"query vector"| RANK["rankByVisualSimilarity()<br/>(code, cosine similarity)"]
    VERTEX -.->|"catalog vectors"| RANK
    RANK -->|"top 5 candidates"| SCOUT["StyleScout<br/>(Gemini call: curate + explain)"]
    SCOUT --> RESULT["Curated matches + reasons"]
```

### Visual workflow

```mermaid
flowchart TD
    FE["React Frontend"] -->|"POST /api/looks/generate"| ORCH["Orchestrator"]
    ORCH --> SA["StyleAnalyst<br/>(Gemini call)"]
    SA -->|"Style DNA"| LB

    subgraph LOOP ["Loop — bounded at 3 iterations"]
        LB["LookBuilder<br/>(Gemini call)"] -->|"candidate looks"| RULES["checkLookRules()<br/>(code, before-agent callback)"]
        RULES -->|"ruleCheck results"| LC["LookCritic<br/>(Gemini call)"]
        LC -->|"critique: pass / revise"| OVERRIDE["applyRuleOverride()<br/>(code, after-agent callback)"]
        OVERRIDE -->|"revise: issues fed back"| LB
    end

    OVERRIDE -->|"pass"| PRES["Presenter<br/>(planned, not yet implemented)"]
    PRES -.->|"stylist note + try-on image"| FS[("Firestore: lookSets")]
    OVERRIDE -. "today: saved directly, no Presenter yet" .-> FS
    FS --> FE
```

### APIs and tools used to build this

- **Gemini API** (`@google/generative-ai` Node SDK) — every structured
  call: photo analysis, voice parsing, and all three implemented agents.
- **Vertex AI Multimodal Embeddings** (`multimodalembedding@001`, via
  REST + `google-auth-library`) — turns a photo into a vector for
  StyleScout's visual-similarity search.
- **Google Identity Services** — real "Sign in with Google" (ID token)
  plus a separate OAuth consent flow for Google Photos access.
- **Google Photos Picker API** — lets a signed-in user pick photos from
  their own Google Photos library without granting broad library access.
- **Firestore** (`@google-cloud/firestore`) — persistence for photo
  analyses, style requests, generated look sets, and saved looks.
- **Google Cloud Logging** (`@google-cloud/logging`) — structured logs
  from both the backend and (relayed through `POST /api/logs`) the
  frontend, in one shared log stream.
- **Google Analytics 4** — client-side via `react-ga4`, server-side via
  the GA4 Measurement Protocol (a direct HTTPS call, since GA4 has no
  server-side SDK).
- **Browser MediaRecorder API** — live voice recording in the browser.
- **Express** — the backend's routing and middleware.
- **Cloud Run** — single-container deployment (multi-stage Docker build
  serving both the built frontend and the API from one origin).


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
- `agents/styleScout.js` — the StyleScout agent: ranks the product
  catalog by visual similarity to a reference photo (deterministic
  code step), then one Gemini call to curate the top matches.
  Independent of orchestrator.js.
- `services/embeddingsService.js` — calls Vertex AI's multimodal
  embeddings model (REST + `google-auth-library`, same auth pattern as
  the rest of the backend) and exposes `cosineSimilarity()`.
- `scripts/precomputeProductEmbeddings.js` — one-time script
  (`npm run embed-products`) that embeds every catalog photo ahead of
  time, so StyleScout doesn't re-embed the catalog on every cold start.
- `routes/auth.js`, `routes/photos.js`, `routes/audio.js`,
  `routes/looks.js`, `routes/logs.js`, `routes/styleSearch.js` — the
  HTTP endpoints the frontend
  calls, each thin and delegating to the services/agents above.
  `routes/logs.js` is the relay the frontend posts its own log events
  to, so client-side and server-side logging land in the same stream.
- `data/products.js` — the server-side copy of the product catalog,
  used to validate looks the agents propose.
- `tests/lookRules.test.js`, `tests/orchestrator.test.js`,
  `tests/styleScout.test.js` — automated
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
