# Intro

**Application name:** Fitted

**Deployed application URL:** https://fitted-254620344303.us-central1.run.app

Fitted is an AI-powered fashion styling app. A user signs in with Google,
imports a photo from Google Photos (or uploads one), records a short
voice request describing what they're looking for, and a Gemini-backed
agent pipeline (StyleAnalyst → loop(LookBuilder ⇄ LookCritic), coordinated
by an explicit Orchestrator agent) recommends complete outfit looks from
a product catalog, which can be saved to "My Looks."

The app also carries forward Project 1's traditional frontend (Home,
About, Contact, and Architecture pages, built with HTML/CSS/JS/
Bootstrap -- Architecture explains the AI agent pipeline to a visitor)
alongside the Project 2 React SPA (Try Fitted -- the main app --
and Login), all served from the same Cloud Run service. The site nav
is: Home / About / Try Fitted / Architecture / Login / Contact.
