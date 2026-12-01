# Analytics+Logging

## Implementation status: done (GA4 property G-GXQTHYG7HR live from Nov 29). Report: pending real usage data.

Report source and figures script: [docs/analytics-report](https://github.com/marimbel/fitted/tree/main/docs/analytics-report)
[Fitted Analytics and Logging Report.pdf](https://github.com/user-attachments/files/35695747/Fitted.Analytics.and.Logging.Report.pdf)


The code side of this requirement is fully implemented (see the files
below); what's still missing is real traffic to analyze, since the
report needs actual trends over time, not synthetic numbers. Once
friends/family/colleagues have used the live app for a while, come
back to this page and fill in the **Report** section below from real
GA4 and Cloud Logging data, then attach the final PDF here.

## What's implemented

**Client-side (GA4 via `react-ga4`, a browser SDK):**
- `frontend/src/services/analytics.js` — `initAnalytics()`,
  `trackPageview()`, `trackEvent()`.
- Page views tracked on every static page load (`index.html`,
  `about.html`, `contact.html`) and on every SPA route change inside
  `app.html` (`App.jsx`'s `RouteTracker`).
- Events tracked: photo upload, favoriting a product, signing in,
  calling the Gemini-backed "Generate Looks" action, saving a look,
  and the Contact page's form submission.

**Server-side (GA4 Measurement Protocol — a raw HTTPS POST, since GA4
has no server-side SDK):**
- `backend/services/analyticsService.js` — `trackServerEvent()`.
- Fired from every Gemini call (`geminiService.generateStructured()`,
  so PhotoAnalysis, VoiceParsing, StyleAnalyst, LookBuilder and
  LookCritic are all covered by one choke point) and every external
  Google Photos Picker API call (`googlePhotosService.js`).

This client/server split is itself the point of comparison the report
needs to discuss: the browser SDK can't see server-only work (a
Gemini call, a Picker API call), and the Measurement Protocol can't
see anything that happens purely in the browser (a page view before
any API call) — so both halves are necessary, and comparing what each
one can and can't observe on its own is the actual analysis.

**Logging (Google Cloud Logging, both sides, one shared log stream):**
- `backend/services/loggingService.js` — `logApiCall()`, writing to
  the `fitted-api-requests` log.
- Backend: every Gemini call and every Google Photos Picker API call
  is logged with duration, success/failure, and (on failure) the error
  message.
- Frontend: `frontend/src/services/logger.js` posts to `POST
  /api/logs` (`backend/routes/logs.js`), which re-logs it tagged
  `source: "frontend"` — so a single Cloud Logging query can show
  frontend and backend events side by side, distinguished by `source`.

## Report (fill in once there's real usage data)

_Check this structure against the actual Analytics+Logging handout
before finalizing — this is a best-effort draft of the shape, not a
copy of the exact required headers._

1. **Three tracked metrics**, each with: a graph of real GA4/Logging
   data over the usage period, the trend observed, and its
   limitations (e.g. small sample size, test users only, short
   collection window).
2. **Frontend logging** — what's logged, a sample of real log entries,
   and what it reveals about how the app was actually used.
3. **Backend logging** — same, for the Gemini/Photos API calls; this
   is also a natural place to report real latency/error-rate numbers
   for the Gemini calls, since `durationMs` is already recorded on
   every one.
4. **Client vs. server analytics comparison** — what each approach
   could and couldn't capture, using concrete examples from the data
   collected (see "What's implemented" above for the framing).
