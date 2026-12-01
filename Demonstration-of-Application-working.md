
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


---

## 3. Audio Recording and Outfit Recommendations

Fitted allows users to describe their styling preferences through voice recordings. Gemini processes the audio and extracts information such as the occasion, budget, and clothing preferences.

### Screenshot 1 — Audio Recording and Gemini Response

<img width="332" alt="Voice recording and Gemini audio response" src="https://github.com/user-attachments/assets/d5de93cd-583e-4698-a7a0-a50a8a1d1ede" />

This screenshot shows the recorded voice request, Gemini model, audio input format, processing time, and returned JSON.

### Screenshot 2 — Generated Outfit Recommendations

<img width="1243" alt="Outfit recommendations generated from a voice request" src="https://github.com/user-attachments/assets/c70fd392-0988-49e0-a714-154ee545fa2e" />

This screenshot shows the outfit recommendations generated using the user's recorded styling preferences and budget.



---

## 4. Google Firestore Database

Fitted uses Google Firestore to store information generated through user interactions, including analyzed photos, styling requests, recommended looks, and saved outfits.

<img width="1086" height="773" alt="Firestore database overview" src="https://github.com/user-attachments/assets/15a449bb-de9b-4e1c-baa1-fa679d4c81fa" />

Photo Analysis: When users import and analyze photos, Fitted stores the information Gemini identifies, including clothing details and style preferences.

<img width="1089" height="986" alt="Photoanalysis" src="https://github.com/user-attachments/assets/c42c1ae6-14b6-4407-820b-d67e533d8f83" />

Voice Requests: When users submit voice recordings, the application saves the extracted preferences, such as occasion, budget, and clothing restrictions.

<img width="1091" height="751" alt="stylerequest" src="https://github.com/user-attachments/assets/4c8c13aa-9470-4635-b772-9e16f569a616" />



Generated Outfits: After the AI agents create outfit recommendations, Fitted stores the generated looks and related agent results.

<img width="1085" height="989" alt="looksets" src="https://github.com/user-attachments/assets/9c3b5475-30cd-45a2-b081-282106e7209d" />


Saved Looks: When users save clothing or outfits, the information is stored so they can access it again later.

<img width="1091" height="991" alt="closet" src="https://github.com/user-attachments/assets/8485b491-5fb1-4b12-998d-41832f655323" />

<img width="1085" height="754" alt="saved looks" src="https://github.com/user-attachments/assets/4441434a-0d50-40c9-adc0-e85ff0692681" />




---

## 5. Google Gemini API — Photo and Audio Processing

Fitted uses the Google Gemini API to analyze fashion images and interpret recorded voice requests.

### Audio Processing — Demonstrated

The audio screenshot in Section 3 shows the Gemini API model, submitted audio format, processing time, and returned JSON.

<img width="332" height="800" alt="Screenshot 2026-11-30 at 12 05 58 AM" src="https://github.com/user-attachments/assets/eb015354-5142-44e3-bdec-7dfc48030c99" />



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


---

## 7. Additional Feature — Shopping Recommendations

Fitted also provides shopping recommendations with real retailer products, prices, images, and links.

### Shopping Results

<img width="1425" alt="Retailer products and shopping recommendations" src="https://github.com/user-attachments/assets/3efba5a9-d068-48b9-9b00-3106695417b2" />

This screenshot demonstrates how users can explore clothing alternatives related to their recommended outfits.

