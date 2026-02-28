## Cursor Cloud specific instructions

### Overview

AdaptLearnPro is an adaptive AI-powered quiz platform. It has a Node.js/Express backend and a vanilla HTML/CSS/JS frontend (no build step).

### Running the dev server

```bash
npm run dev
```

This starts the Express server with nodemon on port 3000. The server serves the static frontend from `frontend/` and provides the quiz generation API at `/api/quiz/generate`.

### Environment variables

Copy `backend/.env.example` to `backend/.env` and set `GEMINI_API_KEY` to a valid Google Gemini API key. Without a valid key, the server starts but AI quiz generation returns 401 errors. The sample quiz (`/html/index.html`) works without the API key since it uses static questions.

### Key gotchas

- **No linting, tests, or build step**: The project has no ESLint, no test framework, and no build/compile step. The frontend uses CDN-loaded Tailwind CSS and Font Awesome.
- **Server crash without GEMINI_API_KEY**: `backend/server/gemini-service.js` throws at module load if `GEMINI_API_KEY` env var is not set at all. Set it to any value (even a placeholder) to let the server start; actual AI features will gracefully degrade to fallback questions.
- **Health check**: `GET /api/health` returns `{"status":"OK"}` when the server is running.
- **Sample quiz vs AI quiz**: The home page (`/html/home.html`) has a "Go to sample quiz" link that loads `/html/index.html` with pre-defined questions (no API needed). The "Generate Quiz" button requires a working Gemini API key.
