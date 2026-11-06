# "Google Database"

## Part 1: Setup and structure

Fitted uses **Firestore** (`@google-cloud/firestore`), configured in
`backend/config/firestore.js` with the project id from
`GCP_PROJECT_ID`. Everything is scoped under one collection per user:

```
users/{uid}/photoAnalyses/{analysisId}
  garments: string[], colors: string[], formality: number (1-5),
  styleKeywords: string[], notes: string, analyzedAt: ISO timestamp

users/{uid}/styleRequests/{requestId}
  rawTranscript: string, occasion: string, budget: number,
  mustHaves: string[], avoid: string[], formality: number,
  weather: string, parsedAt: ISO timestamp

users/{uid}/lookSets/{lookSetId}
  styleDna: { styleKeywords, preferredColors, formalityRange, notes }
  looks: [{ name, productIds, reasoning }]
  critique: { verdict, issues, summary, iterations }
  agentTrace: [ one entry per loop iteration ]
  styleRequest: (the request this run was generated from)
  createdAt: ISO timestamp

users/{uid}/savedLooks/{lookId}
  (a saved look, as returned by /api/looks/generate, plus savedAt)
```

`{uid}` is Google's stable account id (the ID token's `sub` claim),
never the email — see `middleware/verifyGoogleToken.js`.

## Security rules

Firestore Security Rules deny all client-side reads/writes by default
(`allow read, write: if false;`). Every read and write in this app
goes through the backend, authenticated via the verified Google ID
token in `req.user.uid` — the database is never opened up to direct
browser access, so the rules staying deny-all is correct, not an
oversight.

## Part 2: Add / update / remove, and queries used

- **Add:** `db.collection('users/{uid}/photoAnalyses').add(...)` in
  `geminiService.analyzeOutfitPhoto()`; same pattern for
  `styleRequests` (`parseVoiceRequest`), `lookSets`
  (`orchestrator.runOrchestrator`), and `savedLooks`
  (`POST /api/looks/saved`).
- **Read:** `db.collection('users/{uid}/savedLooks').get()` in
  `GET /api/looks/saved`.
- **Remove:** `db.collection('users/{uid}/savedLooks').doc(id).delete()`
  in `DELETE /api/looks/saved/:id`.
- _(Screenshot placeholder: once deployed, add a screenshot of the
  Firestore console showing these collections populated.)_
