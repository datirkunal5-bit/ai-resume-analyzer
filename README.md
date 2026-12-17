<div align="center">

# 🧠 AI Resume Analyzer

**Upload a PDF resume, name your target role, and get instant AI feedback: Resume Score, ATS Score, strengths, missing skills and concrete suggestions.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Vercel-000000?style=for-the-badge&logo=vercel)](https://ai-resume-analyzer-peach-eight.vercel.app/)
[![API Health](https://img.shields.io/badge/API%20Health-Render-46E3B7?style=for-the-badge&logo=render&logoColor=black)](https://ai-resume-analyzer-4m47.onrender.com/api/health)

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-4-38B2AC?logo=tailwindcss&logoColor=white)
![Node](https://img.shields.io/badge/Node.js-Express-339933?logo=nodedotjs&logoColor=white)
![Gemini](https://img.shields.io/badge/Google-Gemini%202.5%20Flash-4285F4?logo=google&logoColor=white)

</div>

> ⚠️ **Heads up:** the backend runs on Render's free tier and sleeps after ~15 minutes of inactivity. The first request can take 30-60 seconds while it wakes up. That's expected, not a bug.

---

## 📸 Screenshots

<!-- Add 2-3 screenshots to a /screenshots folder, then uncomment: -->
<!--
| Upload | Results |
|---|---|
| ![Upload](screenshots/upload.png) | ![Results](screenshots/results.png) |
-->

---

## ✨ Features

- 📄 **PDF upload** with file-type and 5 MB size validation
- 🎯 **Role targeting**: the analysis is tailored to the job role you enter
- 📊 **Resume Score and ATS Score** (0-100 each)
- ✅ **Strengths** and ❌ **missing skills** breakdown
- 💡 **Actionable suggestions** plus a short summary
- ⚡ **Responsive UI** built with Tailwind CSS
- 🔒 **Privacy-minded**: resumes are processed in memory and never written to disk or a database

---

## 🧭 How It Works

```mermaid
flowchart LR
    A[User uploads PDF + job role] --> B[React client]
    B -->|multipart/form-data| C[Express API]
    C --> D[Multer: validate and buffer in memory]
    D --> E[pdf-parse: extract text]
    E --> F[Gemini 2.5 Flash: structured prompt]
    F -->|JSON analysis| C
    C --> B
    B --> G[Scores, strengths, gaps, suggestions]
```

1. The client sends the PDF and job role as `multipart/form-data`.
2. **Multer** accepts only PDFs up to 5 MB and keeps the file in memory.
3. **pdf-parse** extracts the raw text.
4. The text and role go to **Gemini** with a prompt that demands a strict JSON shape.
5. The server cleans any stray markdown fences, parses the JSON and returns it.
6. The client renders the result.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite, Tailwind CSS 4, React Router, Axios |
| Backend | Node.js, Express 4, Multer, pdf-parse, CORS, dotenv |
| AI | Google Gemini API (`@google/genai`, model `gemini-2.5-flash`) |
| Deployment | Vercel (client), Render (server) |

---

## 🧱 Engineering Decisions

- **Layered backend**: routes → controllers → services, so PDF parsing and the Gemini call are isolated and easy to test or swap.
- **Centralized error handling**: controllers call `next(error)` and a single middleware returns consistent JSON errors, using a custom `AppError` class for expected failures.
- **Fail fast on config**: the server refuses to start if `GEMINI_API_KEY` is missing, instead of failing on the first request.
- **Input validation**: missing file, missing job role and unreadable PDFs each return a clear 400/422 message.
- **Defensive AI parsing**: the model is told to return JSON only, and the service still strips code fences before `JSON.parse`.
- **CORS locked to the client origin** via `CLIENT_URL`.

---

## 📁 Project Structure

```
ai-resume-analyzer/
├── client/                      # React (Vite) frontend
│   └── src/
│       ├── components/          # Navbar, Hero, UploadBox, JobRoleInput, Footer
│       ├── pages/               # Home
│       ├── services/api.js      # Axios API layer
│       └── main.jsx, App.jsx
└── server/                      # Express backend
    ├── server.js                # Entry point
    └── src/
        ├── app.js               # Express app setup
        ├── config/env.js        # Environment config + validation
        ├── routes/              # health, resume
        ├── controllers/         # resume.controller.js
        ├── services/            # pdf.service.js, gemini.service.js
        ├── middlewares/         # upload (Multer), errorHandler
        └── utils/AppError.js
```

---

## 🚀 Run Locally

**Prerequisites:** Node.js 18+ and a free [Gemini API key](https://aistudio.google.com/app/apikey).

```bash
git clone https://github.com/datirkunal5-bit/ai-resume-analyzer.git
cd ai-resume-analyzer
```

**1. Backend**
```bash
cd server
npm install
```
Create `server/.env`:
```env
PORT=5000
CLIENT_URL=http://localhost:5173
GEMINI_API_KEY=your_gemini_api_key_here
```
```bash
npm run dev      # http://localhost:5000
```

**2. Frontend**
```bash
cd ../client
npm install
```
Create `client/.env`:
```env
VITE_API_BASE_URL=http://localhost:5000
```
```bash
npm run dev      # http://localhost:5173
```

---

## 🔌 API Reference

### `GET /api/health`
Returns server status and a timestamp.

### `POST /api/resume/upload`
`multipart/form-data`

| Field | Type | Required | Notes |
|---|---|---|---|
| `resume` | File | Yes | PDF only, max 5 MB |
| `jobRole` | String | Yes | e.g. `Frontend Developer` |

**Success (200)**
```json
{
  "status": "success",
  "message": "Resume analyzed successfully",
  "jobRole": "Frontend Developer",
  "analysis": {
    "resumeScore": 78,
    "atsScore": 65,
    "strengths": ["..."],
    "missingSkills": ["..."],
    "suggestions": ["..."],
    "summary": "..."
  }
}
```

**Errors**

| Status | When |
|---|---|
| 400 | No file attached, or job role missing |
| 422 | PDF has no extractable text (e.g. a scanned image) |
| 500 | AI request failed or returned invalid JSON |

---

## 🗺️ Roadmap

- [x] Landing page and upload UI
- [x] PDF parsing and Gemini integration
- [x] Frontend ↔ backend integration
- [x] Centralized error handling
- [x] Deployed (Vercel + Render)
- [ ] Downloadable PDF report of results
- [ ] Compare multiple analyses over time
- [ ] Rate limiting on the upload endpoint
- [ ] OCR support for scanned resumes

---

## ⚠️ Notes

- Resumes are not stored anywhere. They exist in server memory only while a request is processed.
- The Gemini free tier has per-minute and daily rate limits.
- Built as a portfolio/learning project. Review Google's API terms before using it with sensitive data in production.

---

## 📄 License

MIT. See [LICENSE](LICENSE).

---

<div align="center">

Built by **[Kunal Datir](https://github.com/datirkunal5-bit)** · [LinkedIn](https://www.linkedin.com/in/kunal-datir-735274374/)

</div>
