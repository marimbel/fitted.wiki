# Description

## Commit history

_Screenshot: [https://github.com/marimbel/fitted/commits/main](https://github.com/marimbel/fitted/commits/main)

<img width="1034" height="395" alt="commit-history" src="https://github.com/user-attachments/assets/646bba9d-2f24-4c14-a8ec-5acc7be03c51" />


## Issue board over time

Five screenshots of the [Issues board](https://github.com/marimbel/fitted/issues), taken at different points in the project:

1. _Screenshot 1 - Initial Setup: Created GitHub Issues to organize the project's tasks and components.:_ 

<img width="676" height="574" alt="Issues-1" src="https://github.com/user-attachments/assets/ea7a06c7-6d18-432b-a31c-1c01bb00a5df" />


2. _Screenshot 2 - Early Progress: Began closing issues as the first features were completed.:_

<img width="1050" height="696" alt="Issues-2" src="https://github.com/user-attachments/assets/ef0e5f75-4127-4a55-be5c-47ebfdc6dc7e" />


3. _Screenshot 3 - Continued Development: Additional frontend and Gemini API components were completed.:_ 

<img width="1062" height="706" alt="Issues-3" src="https://github.com/user-attachments/assets/5ec4bc77-b8f6-44b4-81b0-d9158f01e142" />


4. _Screenshot 4 - Major Progress: Most development issues were closed, leaving testing, documentation, and final deliverables.:_  

<img width="1073" height="539" alt="issues-board-current" src="https://github.com/user-attachments/assets/e59b3e44-ef30-4191-8b1a-031fc8c01e45" />


5. _Screenshot 5 - Current Project Status: Shows the remaining tasks and overall project progress as we prepare for submission.:_

<img width="864" height="528" alt="Issues-4" src="https://github.com/user-attachments/assets/022284af-1266-4555-90ca-b6bce0f15fbd" />


## How the agents work

One look-generation run (`backend/agents/orchestrator.js`, streamed live
through `POST /api/looks/generate-stream`):

1. **Memory** loads what the agents learned about this user (`agents/memory.js`).
2. **StyleAnalyst** writes a Style DNA from the photo analyses.
3. **Planner** chooses tool calls; code runs them (`agents/tools.js`:
   `searchCatalog`, `splitBudget`) to build a shortlist and budget caps.
4. **Loop, up to 3 rounds:** LookBuilder drafts three looks → code checks the
   hard rules (`agents/lookRules.js`: budget, real product ids, complete
   outfit, avoid list, duplicates) → **ColorCritic, OccasionCritic and
   StyleFitCritic** review in parallel → the **Judge** merges them, and
   `applyRuleOverride` makes sure a hard-rule failure is never passed.
5. **Presenter** writes a stylist note per look; the run is saved to Firestore
   and Memory is updated.

Design rule: the model judges taste, code decides facts. The same pipeline is
built with Google ADK in `adk/fitted_stylist/agent.js` (SequentialAgent,
LoopAgent, ParallelAgent, LlmAgent, FunctionTool, a before-agent callback and
a custom Judge agent). Two more agents: **Find Similar Styles**
(`agents/similarStyles.js`: StyleReader → SearchPlanner → Google Shopping →
Ranker) and **StyleScout** (`agents/styleScout.js`: Vertex AI image embeddings
+ Gemini curation). The [Architecture page](https://fitted-254620344303.us-central1.run.app/architecture.html) shows the
diagram.

## Major code files

### Backend core

| File | What it does | Issue |
|---|---|---|
| [`backend/app.js`](https://github.com/marimbel/fitted/blob/main/backend/app.js) | Entry point for the Fitted backend. | #50 |
| [`backend/data/products.js`](https://github.com/marimbel/fitted/blob/main/backend/data/products.js) | Server-side copy of the same mock catalog the frontend uses looks LookBuilder proposes — checking a product id is real and summing real prices for the budget rule — without the backend depending on frontend source files  | #84 |

### Backend routes (`backend/routes/`)

| File | What it does | Issue |
|---|---|---|
| [`backend/routes/audio.js`](https://github.com/marimbel/fitted/blob/main/backend/routes/audio.js) | POST /api/audio/parse Body: { audioBase64, mimeType } — a clip recorded live by the frontend's useVoiceRecorder (MediaRecorder API). | #51 |
| [`backend/routes/auth.js`](https://github.com/marimbel/fitted/blob/main/backend/routes/auth.js) | Account endpoints. | #52 |
| [`backend/routes/closet.js`](https://github.com/marimbel/fitted/blob/main/backend/routes/closet.js) | GET /api/closet  -> { ids, items } PUT /api/closet  { ids, items } -> { ok: true } Stored at users/{uid}/closet/main. | #53 |
| [`backend/routes/logs.js`](https://github.com/marimbel/fitted/blob/main/backend/routes/logs.js) | The frontend half of the "Google Cloud Logging" requirement. | #54 |
| [`backend/routes/looks.js`](https://github.com/marimbel/fitted/blob/main/backend/routes/looks.js) | POST /api/looks/generate Body: { photoAnalyses, styleRequest } — runs the full agent pipeline (agents/orchestrator.js) and returns the generated looks plus the critique trace (how many loop iterations, what LookCritic fl | #55 |
| [`backend/routes/photos.js`](https://github.com/marimbel/fitted/blob/main/backend/routes/photos.js) | All routes here are protected by verifyAuthToken, which checks the ID token (Authorization header) and sets req.user. | #56 |
| [`backend/routes/shop.js`](https://github.com/marimbel/fitted/blob/main/backend/routes/shop.js) | GET /api/shop/products Returns Fitted's standalone Shop page catalog, sourced live from Shopify's Mock Shop (see services/mockShopService.js) -- a real external commerce API, not data stored in this repo. | #57 |
| [`backend/routes/similarStyles.js`](https://github.com/marimbel/fitted/blob/main/backend/routes/similarStyles.js) | POST /api/similar-styles Body: { likedItems: [{ id, name, category, image }] }   (1-6 items) returns { groups, summary, searchesUsed, trace }. | #58 |
| [`backend/routes/styleSearch.js`](https://github.com/marimbel/fitted/blob/main/backend/routes/styleSearch.js) | POST /api/style-search Body: { imageBase64, styleDna?, styleRequest? | #59 |
| [`backend/routes/tryOn.js`](https://github.com/marimbel/fitted/blob/main/backend/routes/tryOn.js) | POST /api/try-on Body: { personImageBase64, productImageUrl } Runs the real Vertex AI Virtual Try-On model (services/ virtualTryOnService.js) and returns one real generated image, in whatever pose was in personImageBase6 | #60 |

### Backend services (`backend/services/`)

| File | What it does | Issue |
|---|---|---|
| [`backend/services/analyticsService.js`](https://github.com/marimbel/fitted/blob/main/backend/services/analyticsService.js) | Server-side half of the GA4 "Analytics Implementation & Comparison" requirement. | #61 |
| [`backend/services/apiCallTracking.js`](https://github.com/marimbel/fitted/blob/main/backend/services/apiCallTracking.js) | One helper so EVERY external API call is recorded the same way, as the Analytics & Logging requirement asks: - a Cloud Logging entry (loggingService.js): what happened, how long it took, and the error if it failed - a GA | #62 |
| [`backend/services/embeddingsService.js`](https://github.com/marimbel/fitted/blob/main/backend/services/embeddingsService.js) | Wraps Google Cloud's Vertex AI Multimodal Embeddings model (multimodalembedding@001) -- turns an image into a fixed-length vector of numbers that captures its visual features (silhouette, color, texture, pattern), so two | #63 |
| [`backend/services/geminiService.js`](https://github.com/marimbel/fitted/blob/main/backend/services/geminiService.js) | Every call to the Gemini API goes through this one file — mirrors the same "single point of integration" idea as Project 1's simulateTryOn() in tryOnService.js. | #64 |
| [`backend/services/googlePhotosService.js`](https://github.com/marimbel/fitted/blob/main/backend/services/googlePhotosService.js) | Wraps the Google Photos Picker API. | #65 |
| [`backend/services/imaginedAngleService.js`](https://github.com/marimbel/fitted/blob/main/backend/services/imaginedAngleService.js) | Generates a SPECULATIVE side or back view of a person from their real front Virtual Try-On result (services/virtualTryOnService.js). | #66 |
| [`backend/services/loggingService.js`](https://github.com/marimbel/fitted/blob/main/backend/services/loggingService.js) | The "Google Cloud Logging" requirement: every call this backend makes to an external API (Gemini, Google Photos Picker) is logged here, in addition to being tracked as a GA4 event (analyticsService.js). | #67 |
| [`backend/services/mockShopService.js`](https://github.com/marimbel/fitted/blob/main/backend/services/mockShopService.js) | Fetches a real, live external product catalog from Shopify's Mock Shop -- a public GraphQL Storefront API endpoint Shopify runs specifically for development and demos, with no signup, API key, or business account require | #68 |
| [`backend/services/shoppingSearchService.js`](https://github.com/marimbel/fitted/blob/main/backend/services/shoppingSearchService.js) | The "web shopping" tool the Find Similar Styles agent calls: one search on Google Shopping (via SerpApi, https://serpapi.com/google-shopping-api) returns real products with a price, store and buy link. | #69 |
| [`backend/services/usageLimits.js`](https://github.com/marimbel/fitted/blob/main/backend/services/usageLimits.js) | Per-user daily limits for features that spend a shared paid/limited quota -- e.g. | #70 |
| [`backend/services/virtualTryOnService.js`](https://github.com/marimbel/fitted/blob/main/backend/services/virtualTryOnService.js) | Wraps Google Cloud's Vertex AI Virtual Try-On model (virtual-try-on-001) -- given a photo of a person and a photo of a garment, returns one generated image of that person wearing that garment. | #71 |

### Agents (`backend/agents/`)

| File | What it does | Issue |
|---|---|---|
| [`backend/agents/lookRules.js`](https://github.com/marimbel/fitted/blob/main/backend/agents/lookRules.js) | The hard, deterministic rules LookCritic checks before the model weighs in at all — per the proposal response: "these are facts, so the model never has to do arithmetic." This file is plain code, not an agent; the Orches | #72 |
| [`backend/agents/memory.js`](https://github.com/marimbel/fitted/blob/main/backend/agents/memory.js) | Long-term memory for the agents, one Firestore document per user: users/{uid}/agentMemory/profile = { styleDna,        // last Style DNA, so StyleAnalyst refines instead of starting over ruleCounts,      // how often eac | #73 |
| [`backend/agents/orchestrator.js`](https://github.com/marimbel/fitted/blob/main/backend/agents/orchestrator.js) | The Orchestrator: coordinates Fitted's styling agents for one request. | #74 |
| [`backend/agents/schemas.js`](https://github.com/marimbel/fitted/blob/main/backend/agents/schemas.js) | Structured-output schemas enforced on Gemini's responses within the agent pipeline. | #75 |
| [`backend/agents/similarStyles.js`](https://github.com/marimbel/fitted/blob/main/backend/agents/similarStyles.js) | Find Similar Styles -- takes the items a user hearted (from Inspiration or the catalog) and finds real, buyable products like them online. | #76 |
| [`backend/agents/styleScout.js`](https://github.com/marimbel/fitted/blob/main/backend/agents/styleScout.js) | StyleScout -- a sixth named agent, independent of the Orchestrator's StyleAnalyst -> loop(LookBuilder <-> LookCritic) flow in orchestrator.js. | #77 |
| [`backend/agents/tools.js`](https://github.com/marimbel/fitted/blob/main/backend/agents/tools.js) | The tools the Planner agent can call. | #78 |

### Google ADK agents (`adk/`)

| File | What it does | Issue |
|---|---|---|
| [`adk/fitted_stylist/agent.js`](https://github.com/marimbel/fitted/blob/main/adk/fitted_stylist/agent.js) | Fitted's stylist pipeline built with Google's Agent Development Kit (ADK for JavaScript, package @google/adk). | #148 |

### Backend middleware and config

| File | What it does | Issue |
|---|---|---|
| [`backend/middleware/rateLimiters.js`](https://github.com/marimbel/fitted/blob/main/backend/middleware/rateLimiters.js) | Request rate limiting (express-rate-limit) -- the app-level answer to "what about someone hammering our endpoints?". | #79 |
| [`backend/middleware/verifyAuthToken.js`](https://github.com/marimbel/fitted/blob/main/backend/middleware/verifyAuthToken.js) | The auth check every protected route uses. | #80 |
| [`backend/middleware/verifyGoogleToken.js`](https://github.com/marimbel/fitted/blob/main/backend/middleware/verifyGoogleToken.js) | Verifies a Google ID token -- what the frontend gets from "Sign in with Google" (Google Identity Services). | #81 |
| [`backend/config/firebaseAdmin.js`](https://github.com/marimbel/fitted/blob/main/backend/config/firebaseAdmin.js) | One shared Firebase ADMIN SDK instance for the backend -- the server-side, trusted half of Firebase Authentication. | #82 |
| [`backend/config/firestore.js`](https://github.com/marimbel/fitted/blob/main/backend/config/firestore.js) | Single shared Firestore client for the whole backend. | #83 |

### React entry points

| File | What it does | Issue |
|---|---|---|
| [`frontend/src/App.jsx`](https://github.com/marimbel/fitted/blob/main/frontend/src/App.jsx) | The root component of the Virtual Fitting Room SPA. | #85 |
| [`frontend/src/LoginApp.jsx`](https://github.com/marimbel/fitted/blob/main/frontend/src/LoginApp.jsx) | Root component for the Login page. | #86 |
| [`frontend/src/main-app.jsx`](https://github.com/marimbel/fitted/blob/main/frontend/src/main-app.jsx) | Entry point for app.html: starts analytics and mounts the Virtual Fitting Room React app. | #87 |
| [`frontend/src/main-login.jsx`](https://github.com/marimbel/fitted/blob/main/frontend/src/main-login.jsx) | Entry point for login.html: starts analytics and mounts the Login React app. | #88 |

### React pages (`frontend/src/pages/`)

| File | What it does | Issue |
|---|---|---|
| [`frontend/src/pages/FittingRoomPage.jsx`](https://github.com/marimbel/fitted/blob/main/frontend/src/pages/FittingRoomPage.jsx) | The Fitting Room: photo input, voice/text style request, LookBuilder, live agent trace, results and Find Similar Styles. | #112 |
| [`frontend/src/pages/GooglePhotosPage.jsx`](https://github.com/marimbel/fitted/blob/main/frontend/src/pages/GooglePhotosPage.jsx) | A dedicated SPA tab for importing and managing Google Photos, kept separate from the Fitting Room's own photo upload (which is for a single local file). | #113 |
| [`frontend/src/pages/MyLooksPage.jsx`](https://github.com/marimbel/fitted/blob/main/frontend/src/pages/MyLooksPage.jsx) | My Looks: saved looks and My Closet items. | #114 |
| [`frontend/src/pages/ShopPage.jsx`](https://github.com/marimbel/fitted/blob/main/frontend/src/pages/ShopPage.jsx) | A dedicated full-catalog browsing view, reusing the exact same CategoryFilter and ProductGrid components as the Fitting Room page. | #115 |

### React components (`frontend/src/components/`)

| File | What it does | Issue |
|---|---|---|
| [`frontend/src/components/AddStylesModal.jsx`](https://github.com/marimbel/fitted/blob/main/frontend/src/components/AddStylesModal.jsx) | The Fitting Room's "+ Add more Styles" popup -- a nested-in-the-page modal (Modal.jsx), not a separate window. | #89 |
| [`frontend/src/components/AgentTracePanel.jsx`](https://github.com/marimbel/fitted/blob/main/frontend/src/components/AgentTracePanel.jsx) | Shows the agents at work: one row per Orchestrator step, filled in live while looks are generated (events from services/agentStream.js), and kept afterwards as "How these looks were made". | #90 |
| [`frontend/src/components/CategoryFilter.jsx`](https://github.com/marimbel/fitted/blob/main/frontend/src/components/CategoryFilter.jsx) | A row of pill-style buttons for filtering the product grid by category. | #91 |
| [`frontend/src/components/EmailAuthCard.jsx`](https://github.com/marimbel/fitted/blob/main/frontend/src/components/EmailAuthCard.jsx) | Fitted's second REAL way to sign in: an email + password account, created and checked by Firebase Authentication (see services/emailAuthService.js for exactly what goes where). | #92 |
| [`frontend/src/components/ExploreStyleModal.jsx`](https://github.com/marimbel/fitted/blob/main/frontend/src/components/ExploreStyleModal.jsx) | The Fitting Room's "Explore Your Style" guided entry point -- a popup (Modal.jsx) that first asks what kind of exploration the user wants, THEN shows the matching choices. | #93 |
| [`frontend/src/components/FavoritesButton.jsx`](https://github.com/marimbel/fitted/blob/main/frontend/src/components/FavoritesButton.jsx) | A small, reusable heart-icon toggle button. | #94 |
| [`frontend/src/components/FindSimilarModal.jsx`](https://github.com/marimbel/fitted/blob/main/frontend/src/components/FindSimilarModal.jsx) | Shows the items the user hearted (My Closet), lets them pick up to MAX_PICK, and asks the Find Similar Styles agent for real products like them online. | #95 |
| [`frontend/src/components/GeminiCallDetails.jsx`](https://github.com/marimbel/fitted/blob/main/frontend/src/components/GeminiCallDetails.jsx) | A small "How Gemini was used" disclosure under a photo analysis or a voice request. | #96 |
| [`frontend/src/components/GoogleSignInButton.jsx`](https://github.com/marimbel/fitted/blob/main/frontend/src/components/GoogleSignInButton.jsx) | Shows a Fitted-styled "Sign in with Google" button. | #97 |
| [`frontend/src/components/LoginForm.jsx`](https://github.com/marimbel/fitted/blob/main/frontend/src/components/LoginForm.jsx) | A controlled form: every input's value comes from state owned by the parent (LoginApp) and every keystroke is reported back up through `onUsernameChange` / `onPasswordChange`. | #98 |
| [`frontend/src/components/LookBuilderModal.jsx`](https://github.com/marimbel/fitted/blob/main/frontend/src/components/LookBuilderModal.jsx) | The LookBuilder quiz popup: rounds of example photo pairs that build a style profile. | #99 |
| [`frontend/src/components/LookResultsPanel.jsx`](https://github.com/marimbel/fitted/blob/main/frontend/src/components/LookResultsPanel.jsx) | Shows the result of the agent pipeline (POST /api/looks/generate): the recommended looks, which rule checks each one passed or failed, and the critique summary — including how many loop iterations it took, which is the c | #100 |
| [`frontend/src/components/Modal.jsx`](https://github.com/marimbel/fitted/blob/main/frontend/src/components/Modal.jsx) | A small, generic "popup nested in the page" component -- the exact already used for its sign-in popup, pulled out into its own reusable component now that two more features need the same thing (see This is a real DOM ele | #101 |
| [`frontend/src/components/Navbar.jsx`](https://github.com/marimbel/fitted/blob/main/frontend/src/components/Navbar.jsx) | The main Fitted site navigation, re-implemented as a React component so it can be rendered at the top of both React pages (App and Login). | #102 |
| [`frontend/src/components/PhotoUploader.jsx`](https://github.com/marimbel/fitted/blob/main/frontend/src/components/PhotoUploader.jsx) | A small control -- not a preview box -- that lets the user pick an image from their own computer (or import one from Google Photos). | #103 |
| [`frontend/src/components/ProductCard.jsx`](https://github.com/marimbel/fitted/blob/main/frontend/src/components/ProductCard.jsx) | Renders a single product. | #104 |
| [`frontend/src/components/ProductGrid.jsx`](https://github.com/marimbel/fitted/blob/main/frontend/src/components/ProductGrid.jsx) | Lays out a list of products as ProductCards using Bootstrap's responsive grid classes (col-6 / col-md-4 / col-lg-4 below). | #105 |
| [`frontend/src/components/RegisterForm.jsx`](https://github.com/marimbel/fitted/blob/main/frontend/src/components/RegisterForm.jsx) | The "Create Account" panel. | #106 |
| [`frontend/src/components/SelectedProduct.jsx`](https://github.com/marimbel/fitted/blob/main/frontend/src/components/SelectedProduct.jsx) | Shows the Fitting Room's current try-on QUEUE -- every product the user has selected (click "Select" on a card, or drag one onto the Stage), not just one. | #107 |
| [`frontend/src/components/SpaTabs.jsx`](https://github.com/marimbel/fitted/blob/main/frontend/src/components/SpaTabs.jsx) | The Virtual Fitting Room's own internal navigation (Shop / Fitting Room / My Looks). | #108 |
| [`frontend/src/components/StyleRequestRecorder.jsx`](https://github.com/marimbel/fitted/blob/main/frontend/src/components/StyleRequestRecorder.jsx) | Record a spoken style request, listen back, then send it to Gemini. | #109 |
| [`frontend/src/components/StyleScoutResultsPanel.jsx`](https://github.com/marimbel/fitted/blob/main/frontend/src/components/StyleScoutResultsPanel.jsx) | Shows the result of the StyleScout agent (POST /api/style-search, agents/styleScout.js): a deterministic visual-similarity ranking step (candidates, each with a `similarity` score) curated and explained by one Gemini cal | #110 |
| [`frontend/src/components/TryOnPanel.jsx`](https://github.com/marimbel/fitted/blob/main/frontend/src/components/TryOnPanel.jsx) | The Fitting Room's full-width "Stage": a photo-studio-style backdrop (with a swatch picker for its color) that shows, in order: 1. | #111 |

### React hooks (`frontend/src/hooks/`)

| File | What it does | Issue |
|---|---|---|
| [`frontend/src/hooks/useBackgroundRemoval.js`](https://github.com/marimbel/fitted/blob/main/frontend/src/hooks/useBackgroundRemoval.js) | Strips the background out of whatever image is currently on the Stage (the uploaded photo, or the real Virtual Try-On result) so the person shows as a clean cutout against the Stage's own colored backdrop, instead of car | #116 |
| [`frontend/src/hooks/useGoogleAuth.js`](https://github.com/marimbel/fitted/blob/main/frontend/src/hooks/useGoogleAuth.js) | Wraps Google Identity Services (the <script src="https://accounts. | #117 |
| [`frontend/src/hooks/useGooglePhotosPicker.js`](https://github.com/marimbel/fitted/blob/main/frontend/src/hooks/useGooglePhotosPicker.js) | Drives the Google Photos Picker flow end to end: create session, wait for the pick, analyze the photos. | #118 |
| [`frontend/src/hooks/useVoiceRecorder.js`](https://github.com/marimbel/fitted/blob/main/frontend/src/hooks/useVoiceRecorder.js) | Records a short voice clip with the browser's MediaRecorder API, lets the user review it, and only then sends it to the backend for Gemini to transcribe and parse (POST /api/audio/parse). | #119 |

### Frontend services (`frontend/src/services/`)

| File | What it does | Issue |
|---|---|---|
| [`frontend/src/services/agentStream.js`](https://github.com/marimbel/fitted/blob/main/frontend/src/services/agentStream.js) | Calls POST /api/looks/generate-stream and reads its Server-Sent Events as they arrive, so the Fitting Room can show each agent step live (Memory, StyleAnalyst, Planner, LookBuilder, the critic panel, Judge, Presenter). | #120 |
| [`frontend/src/services/analytics.js`](https://github.com/marimbel/fitted/blob/main/frontend/src/services/analytics.js) | Client-side half of the GA4 "Analytics Implementation & Comparison" requirement, using Google's own react-ga4 SDK. | #121 |
| [`frontend/src/services/apiClient.js`](https://github.com/marimbel/fitted/blob/main/frontend/src/services/apiClient.js) | Small shared fetch wrapper for calling the Express backend — the Project 2 counterpart to tryOnService.js's "one place to change the API call" idea. | #122 |
| [`frontend/src/services/authSession.js`](https://github.com/marimbel/fitted/blob/main/frontend/src/services/authSession.js) | Persists the signed-in user across page loads using localStorage, so signing in once (on the Login page, or inside the Fitting Room) carries over to every other page on the site. | #123 |
| [`frontend/src/services/closetStorage.js`](https://github.com/marimbel/fitted/blob/main/frontend/src/services/closetStorage.js) | Saves "My Closet" in the browser's localStorage so it survives page reloads AND is shared between the React app (app.html) and the plain HTML/JS Inspiration page (inspiration.html), which saves items into the same two ke | #124 |
| [`frontend/src/services/closetSync.js`](https://github.com/marimbel/fitted/blob/main/frontend/src/services/closetSync.js) | Syncs My Closet with Firestore for signed-in users (backend routes/closet.js), so it follows them to other devices. | #125 |
| [`frontend/src/services/emailAuthService.js`](https://github.com/marimbel/fitted/blob/main/frontend/src/services/emailAuthService.js) | Email + password sign-up and sign-in, backed by Firebase Authentication. | #126 |
| [`frontend/src/services/findSimilarService.js`](https://github.com/marimbel/fitted/blob/main/frontend/src/services/findSimilarService.js) | Calls the Find Similar Styles agent (backend agents/similarStyles.js). | #127 |
| [`frontend/src/services/logger.js`](https://github.com/marimbel/fitted/blob/main/frontend/src/services/logger.js) | Frontend half of the "Google Cloud Logging" requirement. | #128 |
| [`frontend/src/services/profileService.js`](https://github.com/marimbel/fitted/blob/main/frontend/src/services/profileService.js) | Reads/writes the signed-in user's own profile document in Firestore (users/{uid}) through the backend -- see backend/routes/auth.js. | #129 |
| [`frontend/src/services/styleRequestService.js`](https://github.com/marimbel/fitted/blob/main/frontend/src/services/styleRequestService.js) | The typed-text counterpart to useVoiceRecorder.js's voice path -- isolates the one real API call (POST /api/audio/parse-text) behind a single function, same pattern as tryOnService.js's requestTryOn. | #130 |
| [`frontend/src/services/styleScoutService.js`](https://github.com/marimbel/fitted/blob/main/frontend/src/services/styleScoutService.js) | Isolates the real StyleScout agent call (POST /api/style-search) behind one function, same pattern as every other *Service.js file in this folder. | #131 |
| [`frontend/src/services/tryOnService.js`](https://github.com/marimbel/fitted/blob/main/frontend/src/services/tryOnService.js) | Isolates the "virtual try-on" operation behind a single function, `requestTryOn`, so the rest of the app never calls the backend's /api/try-on endpoint directly. | #132 |

### Frontend data (`frontend/src/data/`)

| File | What it does | Issue |
|---|---|---|
| [`frontend/src/data/lookBuilderPhotos.js`](https://github.com/marimbel/fitted/blob/main/frontend/src/data/lookBuilderPhotos.js) | GENERATED by scripts/build_lookbuilder_photos.py from the example photos in LookAgentBuilder/ -- re-run that script instead of editing this file by hand. | #133 |
| [`frontend/src/data/lookBuilderTaxonomy.js`](https://github.com/marimbel/fitted/blob/main/frontend/src/data/lookBuilderTaxonomy.js) | The choices the LookBuilder popup (components/LookBuilderModal.jsx) walks through AFTER its photo comparisons: who the look is for, then the season, then the kind of piece for that season. | #134 |
| [`frontend/src/data/products.js`](https://github.com/marimbel/fitted/blob/main/frontend/src/data/products.js) | Mock product catalog for the Virtual Fitting Room. | #135 |
| [`frontend/src/data/styleArchetypes.js`](https://github.com/marimbel/fitted/blob/main/frontend/src/data/styleArchetypes.js) | The "Explore by Style" half of the Fitting Room's Explore Your Style flow (ExploreStyleModal.jsx) -- a trimmed copy of the Runway Edit and Style entries from the Inspiration page's own categoryData (public/js/inspiration | #136 |

### HTML pages (`frontend/`)

| File | What it does | Issue |
|---|---|---|
| [`frontend/about.html`](https://github.com/marimbel/fitted/blob/main/frontend/about.html) | Project 1 About page (HTML/CSS/JS + Bootstrap). | #141 |
| [`frontend/app.html`](https://github.com/marimbel/fitted/blob/main/frontend/app.html) | HTML shell that mounts the React Virtual Fitting Room SPA. | #142 |
| [`frontend/architecture.html`](https://github.com/marimbel/fitted/blob/main/frontend/architecture.html) | Agent Architecture page: interactive diagram of the agent pipeline. | #143 |
| [`frontend/contact.html`](https://github.com/marimbel/fitted/blob/main/frontend/contact.html) | Project 1 Contact page with a validated form. | #144 |
| [`frontend/index.html`](https://github.com/marimbel/fitted/blob/main/frontend/index.html) | Home page: launches the Fitted app. | #145 |
| [`frontend/inspiration.html`](https://github.com/marimbel/fitted/blob/main/frontend/inspiration.html) | Inspiration (Look Book) page: seasons and styles, with hearts that save to My Closet. | #146 |
| [`frontend/login.html`](https://github.com/marimbel/fitted/blob/main/frontend/login.html) | Minimal HTML shell that mounts the React Login app. | #147 |

### Project 1 page scripts (`frontend/public/js/`)

| File | What it does | Issue |
|---|---|---|
| [`frontend/public/js/architecture.js`](https://github.com/marimbel/fitted/blob/main/frontend/public/js/architecture.js) | Hover interaction for the Agent Architecture page's pipeline diagram. | #137 |
| [`frontend/public/js/contact.js`](https://github.com/marimbel/fitted/blob/main/frontend/public/js/contact.js) | Client-side validation and a simulated submission for the Contact page. | #138 |
| [`frontend/public/js/inspiration.js`](https://github.com/marimbel/fitted/blob/main/frontend/public/js/inspiration.js) | Vanilla-JS click-through routing for the Inspiration (Look Book) page. | #139 |
| [`frontend/public/js/main.js`](https://github.com/marimbel/fitted/blob/main/frontend/public/js/main.js) | Shared vanilla-JS behavior loaded on every traditional HTML page (Home, About, Contact). | #140 |

### Scripts (`scripts/`)

| File | What it does | Issue |
|---|---|---|
| [`scripts/analytics_report.py`](https://github.com/marimbel/fitted/blob/main/scripts/analytics_report.py) | Pulls GA4 and Cloud Logging data and draws the figures for the Analytics&Logging report. | #149 |
| [`scripts/build_inspiration_photos.py`](https://github.com/marimbel/fitted/blob/main/scripts/build_inspiration_photos.py) | Turns the raw photos in inspiration/ (hand-picked, or downloaded by scripts/fetch_inspiration_images.py) into what the Inspiration (Look Book) page's detail views load: 1. | #150 |
| [`scripts/build_lookbuilder_photos.py`](https://github.com/marimbel/fitted/blob/main/scripts/build_lookbuilder_photos.py) | Turns the raw example photos in LookAgentBuilder/ into what the LookBuilder popup (frontend/src/components/LookBuilderModal.jsx) actually loads: 1. | #151 |
| [`scripts/fetch_inspiration_images.py`](https://github.com/marimbel/fitted/blob/main/scripts/fetch_inspiration_images.py) | Finds clothing photos on the web (SerpApi Google Images) and files them into the Inspiration folders. | #152 |
| [`scripts/prepare_cutout_upload.py`](https://github.com/marimbel/fitted/blob/main/scripts/prepare_cutout_upload.py) | Packs the Inspiration photos that still need background removal into one compact folder for Google Colab (scripts/colab_remove_backgrounds.ipynb), where a free GPU does the work in minutes instead of hours on a laptop. | #153 |
| [`scripts/remove_backgrounds.py`](https://github.com/marimbel/fitted/blob/main/scripts/remove_backgrounds.py) | Gives Inspiration photos a clean lookbook look: removes each photo's background, keeps the person + outfit (or the product, for shoe/bag shots), and places it on Fitted's cream color, framed consistently at the same 3:4  | #154 |
| [`scripts/upload_images_to_gcs.sh`](https://github.com/marimbel/fitted/blob/main/scripts/upload_images_to_gcs.sh) | Uploads Inspiration images to a Cloud Storage bucket (optional image hosting). | #155 |

### Deployment

| File | What it does | Issue |
|---|---|---|
| [`Dockerfile`](https://github.com/marimbel/fitted/blob/main/Dockerfile) | Builds the production image: compiles the React frontend and packages it with the Express backend for Cloud Run. | #156 |
