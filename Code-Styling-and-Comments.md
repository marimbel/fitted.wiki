# Code Styling and Comments

- **Naming:** camelCase throughout for variables and functions (e.g.
  `analyzeOutfitPhoto`, `fetchPickedPhotos`), PascalCase for React
  component files and function names (`GoogleSignInButton`,
  `LookResultsPanel`). Test names are written as full sentences
  describing the behavior being proven (e.g. `"a hard rule failure
  forces 'revise' even if the model claims 'pass', up to the
  3-iteration cap"`), not generic labels like `test1`, so a failing
  test tells you what broke without opening the file.
- **One responsibility per file:** every Gemini call goes through
  `services/geminiService.js`; every backend HTTP call from the
  frontend goes through `services/apiClient.js`; every deterministic
  rule check goes through `agents/lookRules.js`. Routes stay thin and
  delegate to services/agents rather than containing business logic
  themselves.
- **Dependency injection, used sparingly and only where it earns its
  keep:** `agents/orchestrator.js`'s `runOrchestrator()` takes an
  optional `{ generate, firestore }` argument that defaults to the real
  Gemini call and the real Firestore client. Production code and tests
  call the exact same function; tests just pass fake
  `generate`/`firestore` functions instead, so the whole agent loop
  (including the "rule override always wins" behavior) is testable
  with no network calls, no API key, and no live database. This is the
  one place in the codebase that uses the pattern — it was not applied
  everywhere "for consistency," only where testing something important
  actually required it.
- **Comments:** every file opens with a block comment explaining its
  purpose and how it fits into the rest of the app. Non-obvious logic
  (the ID-token vs. access-token distinction in `useGoogleAuth.js`, the
  rule-override callback in `orchestrator.js`, the lifted-state pattern
  in `App.jsx`) has an inline comment explaining *why*, not just *what*.
  `// TODO` comments mark work intentionally deferred to a later phase
  (e.g. the Presenter agent in `orchestrator.js`) rather than leaving
  it unexplained.
- **Consistency with Project 1:** the new Project 2 code follows the
  same conventions already established in Project 1 (see the root
  README's "Code Quality" notes) rather than introducing a different
  style.
