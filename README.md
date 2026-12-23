# bhAI — Best Helping Artificial Intelligence

A polished, responsive MVP for a student-first AI study companion.

## Run locally
1. Install Node.js 20+.
2. In this folder run `npm install`.
3. Run `npm run dev`.
4. Open the local URL printed by Vite.

## What's working in this MVP
- Responsive dashboard and navigation (Home, AI Chat, Practice, My Notes, Profile)
- First-run profile setup and editable student profile
- AI chat UI with bilingual prompts, follow-up suggestions and a clearly labelled demo mode
- Save notes, generate starter notes, search notes
- Interactive quiz with scoring and explanations
- Study planner with editable daily goals and a 25-minute focus timer
- Progress widgets and browser-local persistence via localStorage

## Connect real AI (required for production)
The chat currently runs in **demo mode** and does not pretend to be a live model. To connect Gemini:
- Create a small server endpoint, e.g. `POST /api/chat`, that reads `GEMINI_API_KEY` from server environment variables.
- Send the conversation and allowed student profile context from the frontend to that endpoint.
- Call the Gemini API from the server only, validate input, add rate limits, and return structured assistant messages.
- Replace the `demoReply()` call in `src/App.jsx` with a `fetch('/api/chat', ...)` call.
- For image/PDF understanding, add authenticated upload handling and pass supported file content to the model from the server. Do not expose API keys in Vite variables or browser code.

## Production checklist
Authentication, cloud sync, secure file storage, AI moderation/rate limits, notifications, exam-specific question bank licensing, analytics consent, and automated tests still need backend implementation. MVP data is stored only in the current browser.
