# Demonstration of Application working

Live app: https://fitted-254620344303.us-central1.run.app

_Step-by-step instructions for every screenshot: [docs/SCREENSHOT_GUIDE.md](https://github.com/marimbel/fitted/blob/main/docs/SCREENSHOT_GUIDE.md)._

_Fill in each numbered item below with a screenshot once you've walked
through the corresponding step on the live site. The walkthrough script
underneath each item tells you exactly what to click so the screenshot
actually proves the thing it needs to prove._

1. **Per-teammate results** — a separate screenshot of the app
   producing results for at least 2 different team members' Google
   accounts.
   - Script: go to `/app.html` (not `/login.html` — that page is
     Project 1's intentionally simulated login, unrelated to real
     auth). Click **Sign in with Google**, using one teammate's Google
     account, then click **Grant Google Photos access** (a separate
     consent step — sign-in alone does not grant Photos access). Run
     the full flow (photo → voice request → Generate Looks) and
     screenshot the result. Repeat signed out, with a second
     teammate's account.

2. **New photo → changed output** — a screenshot before and after
   adding a new photo to the Google Photos account used for testing,
   showing the recommendation output changes accordingly.

3. **Audio capture → changed output** — a screenshot of the voice
   recording UI, and the resulting style request / recommendation it
   produced. Try two clearly different requests (e.g. a $75 budget vs.
   a $400 budget) to show the output actually depends on what was said.

4. **Database contents** — screenshots of the Firestore console
   showing `users/{uid}/photoAnalyses`, `styleRequests`, `lookSets`,
   and `savedLooks` documents actually populated from your test runs.

5. **Gemini API calls** — screenshots showing a request/response pair
   for both the photo-analysis call and the voice-parsing call (e.g.
   from browser dev tools' Network tab hitting `/api/photos/analyze`
   and `/api/audio/parse`, or the Cloud Logging console now that
   backend Gemini calls are logged there — see the Analytics+Logging
   page).

6. **Agent use** — a screenshot of a `lookSets` document showing
   `critique.iterations` > 1 (proof the LookBuilder/LookCritic loop
   actually revised a look — an easy way to force this is a very tight
   budget, e.g. $50, which the first draft will usually exceed), plus
   a screenshot of the deployed Cloud Run service's URL/console
   confirming it's the same live deployment.

## If sign-in or Photos import doesn't work while you're doing this

Checked already, but worth confirming again right before recording:
in Google Cloud Console → APIs & Services → Credentials → the OAuth
2.0 Client ID → **Authorized JavaScript origins** must include
`https://fitted-254620344303.us-central1.run.app` exactly (no trailing
slash). If sign-in fails, check the browser console for an
`origin_mismatch` or `redirect_uri_mismatch` error first.
