# Intro

**Application name:** Fitted

**Deployed application URL:** [https://fitted-254620344303.us-central1.run.app](https://fitted-254620344303.us-central1.run.app)

**Code:** [https://github.com/marimbel/fitted](https://github.com/marimbel/fitted)

Fitted is an AI stylist. A user signs in with Google, brings in outfit photos
from **Google Photos** (our SocialNetwork X, through the Google Photos Picker
API) or uploads them, and records a spoken style request. **Gemini** analyzes
the photos and the audio, and a team of AI agents (StyleAnalyst, a Planner
that calls tools, LookBuilder, three parallel critics and a Judge, and a
Presenter) builds, critiques and explains three outfits from the catalog. The
agents remember each user between runs, every step streams live to the
screen, and the results are stored in **Firestore**. The same pipeline is also
built with **Google's Agent Development Kit** (`adk/`). Find Similar Styles
finds real products online for the pieces a user saved.

The app is launched from the Project 1 website (Home, About, Contact,
Inspiration and Architecture pages, built with HTML/CSS/JS and Bootstrap),
and everything is served from one **Google Cloud Run** service.
