
# Demonstration of Application Working

**Live Application:** https://fitted-254620344303.us-central1.run.app

_Step-by-step instructions for every screenshot: [docs/SCREENSHOT_GUIDE.md](https://github.com/marimbel/fitted/blob/main/docs/SCREENSHOT_GUIDE.md)._

This page demonstrates Fitted's main features, including personalized outfit recommendations, Google Photos integration, voice requests, Gemini API processing, and the AI agent workflow.

The demonstrations below are organized according to the six project requirements. Completed screenshots are included, and remaining tasks are marked with checkboxes for the team.

---

## 1. Application Results — Two Team Members

Fitted generates personalized outfit recommendations based on each user's preferences, budget, and styling requests.

### User 1 — Current Results

<img width="1247" alt="Imported fashion images in Google Photos" src="https://github.com/user-attachments/assets/2a56c7de-9991-452f-b0c2-45d79aa6c69e" />

### User 2 — Still Needed

- [ ] Have a second teammate sign in using their own Google account.
- [ ] Generate outfit recommendations.
- [ ] Add a separate screenshot showing their results.

**Status:** Partially Complete

---

## 2. Google Photos — Adding Images and Changing Results

Fitted allows users to import fashion images from Google Photos. Gemini analyzes these images to help understand clothing styles and generate personalized recommendations.

### Current Google Photos Demonstration

BEFORE

<img width="1024" height="555" alt="before" src="https://github.com/user-attachments/assets/aa47899e-aa9d-49e5-9f65-d1c7e0e14b12" />

<img width="1405" height="685" alt="before1" src="https://github.com/user-attachments/assets/306bce05-78f7-4c45-b2f6-e8f958b9aeb2" />


AFTER

<img width="657" alt="Fitted outfit recommendations for User 1" src="https://github.com/user-attachments/assets/a79ff352-62bf-403d-abba-9787b6be68a2" />

<img width="1450" height="889" alt="after" src="https://github.com/user-attachments/assets/7218a22b-4c9a-4add-aa40-f4fb085d7a42" />


### Still Needed

- [ ] Screenshot showing recommendations before adding a new photo.
- [ ] Add a different fashion photo to the connected Google Photos account.
- [ ] Generate recommendations again using the same styling request.
- [ ] Screenshot the updated recommendations to demonstrate the change.

**Status:** Partially Complete

---

## 3. Audio Recording and Outfit Recommendations

Fitted allows users to describe their styling preferences through voice recordings. Gemini processes the audio and extracts information such as the occasion, budget, and clothing preferences.

### Screenshot 1 — Audio Recording and Gemini Response

<img width="332" alt="Voice recording and Gemini audio response" src="https://github.com/user-attachments/assets/d5de93cd-583e-4698-a7a0-a50a8a1d1ede" />

This screenshot shows the recorded voice request, Gemini model, audio input format, processing time, and returned JSON.

### Screenshot 2 — Generated Outfit Recommendations

<img width="1243" alt="Outfit recommendations generated from a voice request" src="https://github.com/user-attachments/assets/c70fd392-0988-49e0-a714-154ee545fa2e" />

This screenshot shows the outfit recommendations generated using the user's recorded styling preferences and budget.

### Still Needed

- [ ] Record a second voice request with different preferences or a different budget.
- [ ] Screenshot the resulting recommendations to demonstrate how the output changes.

**Status:** Partially Complete

---

## 4. Google Firestore Database

Fitted uses Google Firestore to store information generated through user interactions, including analyzed photos, styling requests, recommended looks, and saved outfits.

### Still Needed

- [ ] Screenshot of `users/{uid}/photoAnalyses` showing saved photo analyses.
- [ ] Screenshot of `users/{uid}/styleRequests` showing recorded styling requests.
- [ ] Screenshot of `users/{uid}/lookSets` showing generated outfit recommendations.
- [ ] Screenshot of `users/{uid}/savedLooks` showing saved outfits.

Screenshots should show actual populated records from the application. Personal information should be hidden before uploading.

**Status:** Incomplete

---

## 5. Google Gemini API — Photo and Audio Processing

Fitted uses the Google Gemini API to analyze fashion images and interpret recorded voice requests.

### Audio Processing — Demonstrated

The audio screenshot in Section 3 shows the Gemini API model, submitted audio format, processing time, and returned JSON.

### Photo Processing — Still Needed

- [ ] Open the Google Photos section of Fitted.
- [ ] Expand **How Gemini read this** beneath an analyzed photo.
- [ ] Screenshot the Gemini model, request details, and returned photo analysis.

The final screenshots should demonstrate Gemini API calls and returned results for both audio and photo processing.

**Status:** Partially Complete

---

## 6. AI Agent Workflow and Deployment

Fitted uses a multi-agent workflow to analyze user preferences, plan outfits, evaluate recommendations, and generate personalized styling explanations.

The workflow includes Memory, StyleAnalyst, Planner, LookBuilder, CriticPanel, Judge, and Presenter.

### Screenshot 1 — Agents Processing a Request

<img width="1137" alt="Fitted agents processing a styling request" src="https://github.com/user-attachments/assets/1b601c9c-6e1c-41c5-bdf3-46df0015e863" />

This screenshot shows the agents processing a styling request, including planning and tool calls.

### Screenshot 2 — Completed Agent Workflow

<img width="1264" alt="Completed eight-step agent workflow" src="https://github.com/user-attachments/assets/87bd69a9-e270-4ade-9000-bbc7b259907c" />

This screenshot shows the completed workflow, including style analysis, planning, outfit generation, critic evaluations, and presenter notes.

### Still Needed

- [ ] Screenshot showing actual ADK agent execution and tool calls.
- [ ] Screenshot of the deployed agent service in Google Cloud Run.
- [ ] Screenshot of a `lookSets` document showing multiple critique iterations, if available.

The existing screenshots demonstrate the application's agent workflow but do not independently confirm ADK deployment.

**Status:** Partially Complete

---

## 7. Additional Feature — Shopping Recommendations

Fitted also provides shopping recommendations with real retailer products, prices, images, and links.

### Shopping Results

<img width="1425" alt="Retailer products and shopping recommendations" src="https://github.com/user-attachments/assets/3efba5a9-d068-48b9-9b00-3106695417b2" />

This screenshot demonstrates how users can explore clothing alternatives related to their recommended outfits.

