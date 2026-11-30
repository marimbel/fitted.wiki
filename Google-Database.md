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

users/{uid}                          (profile document)
  email, name, preferences, lastLoginAt

users/{uid}/agentMemory/profile      (what the agents remember)
  styleDna, ruleCounts: { budget: n, ... }, lessons: string[], runs: number

users/{uid}/closet/main              (My Closet, synced across devices)
  ids: string[], items: { [id]: { name, category, price, image, source } }, updatedAt

users/{uid}/usage/{YYYY-MM-DD}       (daily limits)
  findSimilar: number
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

Every read and write goes through the Express backend (the browser never
talks to Firestore directly). The user's id comes from the verified Google
token (`req.user.uid`).

| Operation | Query (Firestore Admin SDK) | Where in the code | When in the app |
|---|---|---|---|
| **Add** | `collection('users/{uid}/photoAnalyses').add({...})` | `services/geminiService.js` `analyzeOutfitPhoto()` | A photo is imported or uploaded and Gemini analyzes it |
| **Add** | `collection('users/{uid}/styleRequests').add({...})` | `geminiService.parseVoiceRequest()` / `parseTextRequest()` | A voice or typed request is parsed |
| **Add** | `collection('users/{uid}/lookSets').add({...})` | `agents/orchestrator.js` | Generate looks finishes |
| **Add** | `collection('users/{uid}/savedLooks').add({...})` | `routes/looks.js` `POST /api/looks/saved` | User saves a look |
| **Read** | `collection('users/{uid}/savedLooks').get()` | `GET /api/looks/saved` | My Looks opens |
| **Read** | `doc('users/{uid}/agentMemory/profile').get()` | `agents/memory.js` `loadMemory()` | Start of every agent run |
| **Read** | `doc('users/{uid}/closet/main').get()` | `routes/closet.js` `GET /api/closet` | Signed-in user opens the app |
| **Update** | `doc('users/{uid}').set({ lastLoginAt }, { merge: true })` | `routes/auth.js` login | Every sign-in |
| **Update** | `doc('users/{uid}').set({ preferences }, { merge: true })` | `PUT /api/auth/preferences` | Preferences change |
| **Update** | `doc('users/{uid}/agentMemory/profile').set(memory)` | `agents/memory.js` `saveMemory()` | End of every agent run: new Style DNA, rule counts, lessons |
| **Update** | `doc('users/{uid}/closet/main').set({ ids, items })` | `PUT /api/closet` | User hearts or un-hearts an item (debounced 800 ms) |
| **Update (transaction)** | `runTransaction`: read `usage/{date}`, then `set({ findSimilar: n + 1 }, { merge: true })` | `services/usageLimits.js` | Each Find Similar run; refused with 429 after 3 a day |
| **Remove** | `collection('users/{uid}/savedLooks').doc(id).delete()` | `DELETE /api/looks/saved/:id` | User removes a saved look |
| **Remove** | un-hearted ids leave `closet/main` on the next `set` | `PUT /api/closet` | User un-hearts an item |

**Screenshots (before and after):**

1. _Firestore console: `users/{uid}/lookSets` before generating looks (note the count)._
2. _The same collection after generating: the new document with styleDna, looks, critique._
3. _`savedLooks` after saving a look, then after removing it._
4. _`agentMemory/profile` after a second run (runs: 2, lessons)._
5. _`closet/main` before and after hearting an item on the Inspiration page._
