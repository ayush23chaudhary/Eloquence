# Eloquence

Eloquence is a full‑stack AI speech coaching platform that helps users practice speaking, get objective feedback, and track their improvement over time.  
It combines browser‑based audio recording, speech analysis, AI‑generated feedback, and a gamified Practice Hub with streaks and achievements.


## 🌟 Key Features

### 1. Performance Studio
- Record speech directly in the browser using the **MediaRecorder API**.
- Backend analyzes:
  - Clarity
  - Fluency
  - Pace (words per minute)
  - Filler words
  - Overall score
- View a detailed analysis with transcript, scores, and AI‑generated feedback.


### 3. Progress & Gamification
- **UserProgress** tracked in MongoDB:
  - Completed exercises
  - Daily streaks
  - Skill levels (pronunciation, fluency, pacing, confidence, vocabulary)
  - Achievements & milestones
- Visual Progress Tracker to see improvement over time.

### 4. Authentication & Security
- JWT‑based authentication for secure login.
- Protected routes for speech analysis, practice, and stats.
- Automatic logout on token expiration.

### 5. Production Deployment
- **Frontend:** React + Vite on **Vercel**.
- **Backend:** Node.js + Express on **Render**.
- **Database:** MongoDB Atlas (cloud-hosted).
- Environment‑based configuration using `VITE_API_URL` and server env vars.

---

## Tech Stack

**Frontend**
- React (Vite)
- Axios (with centralized API client & interceptors)
- MediaRecorder API for audio capture
- SPA routing & multi‑tab layout (Performance Studio, Analysis, Practice Hub, Progress)

**Backend**
- Node.js + Express
- Mongoose (MongoDB)
- Multer (audio upload)
- JWT for auth

**AI & External Services**
- Google Generative Language (Gemini) API for feedback & practice suggestions
- Speech‑to‑Text integration using Google Cloud credentials


---

## Project Structure

```bash
Eloquence/
  server/
    index.js                # Express app entry
    package.json
    config/
      db.js                 # MongoDB connection
    models/
      User.js
      Exercise.js
      AnalysisReport.js
      UserProgress.js
    controllers/
      auth.controller.js
      speech.controller.js
      practiceHub.controller.js
    services/
      speech.service.js     # Speech analysis logic
      practiceHub.service.js# Streaks, skills, achievements
      ai.service.js         # Gemini integration
    routes/
      auth.routes.js
      speech.routes.js
      practiceHub.routes.js
    middleware/
      auth.middleware.js
      error.middleware.js
      cors.middleware.js

  client/
    package.json
    vite.config.js
    index.html
    src/
      main.jsx
      App.jsx
      utils/
        api.js              # Axios instance (with JWT + VITE_API_URL)
      components/
        layout/
          MainApp.jsx
          GuestMainApp.jsx
          TabNavigation.jsx
        performance/
          PerformanceStudio.jsx
        analysis/
          AnalysisDashboard.jsx
        practice/
          PracticeHub.jsx
          ExerciseModal.jsx
        progress/
          ProgressTracker.jsx
      pages/
        LoginPage.jsx
        SignupPage.jsx
        NotFoundPage.jsx
      styles/
        global.css
```

---

## Architecture Overview

**High-Level Flow**

1. User signs up / logs in → receives JWT.
2. In **Performance Studio** or **Practice Hub**, user records audio via browser.
3. Frontend sends audio to backend (`/api/speech/analyze`) using the Axios client.
4. Backend:
   - Validates JWT (auth middleware).
   - Accepts audio file (Multer).
   - Detects MIME type & encoding (webm/ogg/mp4).
   - Performs speech‑to‑text.
   - Computes metrics + calls Gemini for feedback.
   - Optionally stores AnalysisReport in MongoDB.
5. For Practice Hub, on **Complete**:
   - `/api/practice-hub/complete-exercise` updates UserProgress.
   - Recalculates streaks, skill levels, achievements.
   - Returns updated stats for UI refresh.

---



---

## Testing & Quality

- Manual end‑to‑end testing of:
  - Auth flows (signup/login, expired tokens).
  - Speech analysis: recording, upload, metrics, AI feedback.
  - Practice Hub: exercises, completion, progress updates.
- Axios interceptors handle:
  - Attaching JWT from `localStorage`.
  - Auto‑logout on 401 (`/login` redirect).
- Layered backend structure (models → services → controllers → routes) for readability and maintainability.

---

##  Why This Project Matters

Eloquence demonstrates:
- Real‑world full‑stack skills (React + Node + MongoDB).
- Integration with external AI and speech services.
- Non‑trivial product logic (streaks, skills, achievements, recommendations).
- Production deployment with proper env separation and CORS.

It’s designed to feel like an actual SaaS product: users can log in, record real speech, receive intelligent feedback, and build a consistent practice habit.

---

