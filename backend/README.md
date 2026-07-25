# AI Resume & Job Matching Platform - Backend API

A clean, production-ready Node.js, Express.js, and TypeScript backend powered by **Google Gemini AI** (`gemini-3.6-flash`) for AI resume parsing, job description analysis, ATS scoring, skill gap evaluation, and career recommendations.

---

## 🌟 Tech Stack

- **Runtime & Framework:** Node.js, Express.js, TypeScript
- **AI Engine:** `@google/genai` (Model: `gemini-3.6-flash`)
- **Document Parsers:** `pdf-parse` (PDF extraction), `mammoth` (DOCX extraction)
- **File Uploads:** `multer` (with automatic temp file cleanup)
- **Security & Utilities:** `helmet`, `cors`, `dotenv`
- **Build Tooling:** `tsx`, `typescript` (`tsc`)

---

## 📂 Backend Project Structure

```text
backend/
├── src/
│   ├── config/
│   │   └── gemini.ts           # Gemini AI client configuration
│   ├── controllers/
│   │   ├── resumeController.ts # POST /api/resume/upload
│   │   ├── jobController.ts    # POST /api/job/upload
│   │   └── analysisController.ts # POST /api/analyze
│   ├── middleware/
│   │   └── upload.ts           # Multer file upload & format validation
│   ├── routes/
│   │   ├── resumeRoutes.ts     # Resume API routes
│   │   ├── jobRoutes.ts        # Job API routes
│   │   └── analysisRoutes.ts   # Match Analysis API routes
│   ├── services/
│   │   ├── geminiService.ts    # Gemini AI prompts & parsing
│   │   ├── parserService.ts    # PDF / DOCX / TXT file text parser
│   │   └── matchingService.ts  # End-to-end matching orchestrator
│   ├── app.ts                  # Express setup, middleware & routes
│   ├── server.ts               # Application entry point
│   └── types.ts                # TypeScript interfaces & response types
├── uploads/                    # Temporary file processing folder
├── .env.example                # Environment variables template
├── package.json                # Dependencies & build scripts
├── tsconfig.json               # Backend TypeScript compiler config
└── README.md                   # Setup & deployment guide
```

---

## 🚀 API Endpoints

### 1. `GET /`
API root info endpoint returning server status and endpoint map.

### 2. `GET /api/health`
Health check endpoint to verify backend availability.

### 3. `POST /api/resume/upload`
Uploads a candidate's resume (PDF, DOCX, or TXT) or raw text body.
- **Multipart Form Data:** `resume` (file)
- **JSON Body:** `{ "text": "Resume content..." }`

### 4. `POST /api/job/upload`
Uploads a job description (PDF, DOCX, or TXT) or raw text body.
- **Multipart Form Data:** `job` (file)
- **JSON Body:** `{ "text": "Job description content..." }`

### 5. `POST /api/analyze`
Generates full match analysis between parsed resume and job description using Gemini AI.
- **Request Body:**
  ```json
  {
    "resumeText": "...",
    "jobText": "..."
  }
  ```

- **Response Format:**
  ```json
  {
    "success": true,
    "resume": {
      "name": "Jane Doe",
      "email": "jane@example.com",
      "phone": "+1 555-0199",
      "skills": ["TypeScript", "React", "Node.js"],
      "education": [...],
      "experience": [...]
    },
    "job": {
      "title": "Senior Full Stack Engineer",
      "company": "Tech Corp",
      "requiredSkills": ["React", "TypeScript", "Node.js", "GraphQL"],
      "responsibilities": [...]
    },
    "match": {
      "score": 87,
      "atsScore": 91,
      "missingSkills": ["GraphQL", "Docker"],
      "strengths": [...],
      "weaknesses": [...],
      "hiringRecommendation": "Strong Candidate - Invite for Technical Interview",
      "recommendations": [...],
      "resumeImprovements": [...],
      "skillsToLearn": [...],
      "projectsToAdd": [...],
      "certificationSuggestions": [...],
      "interviewPreparationTips": [...]
    }
  }
  ```

---

## 💻 Local Setup & Development

### 1. Install Dependencies
```bash
npm install
```

### 2. Configure Environment Variables
Copy `.env.example` to `.env`:
```bash
cp .env.example .env
```
Provide your Google Gemini API key:
```env
PORT=5000
GEMINI_API_KEY=your_gemini_api_key_here
FRONTEND_URL=http://localhost:5173
```

### 3. Run Locally in Watch Mode
```bash
npm run dev
```
The server will boot up at `http://localhost:5000`. Test the health check at `http://localhost:5000/api/health`.

### 4. Build and Test Production Output
```bash
npm run build
npm start
```

---

## ☁️ Deploying to Render

1. Push your backend repository to GitHub.
2. Sign in to [Render](https://render.com/) and click **New +** -> **Web Service**.
3. Select your GitHub repository.
4. Set the following settings:
   - **Environment:** `Node`
   - **Build Command:** `npm install && npm run build`
   - **Start Command:** `npm start`
5. In **Environment Variables**, configure:
   - `GEMINI_API_KEY`: Your Gemini API key
   - `FRONTEND_URL`: Your Vercel frontend URL (e.g. `https://your-app.vercel.app`)
   - `NODE_ENV`: `production`
6. Click **Create Web Service**. Your backend will deploy live at `https://your-backend.onrender.com`.

---

## 🔗 Connecting Backend (Render) to Frontend (Vercel)

1. Open your **Vercel Project Dashboard**.
2. Go to **Settings** -> **Environment Variables**.
3. Add:
   - `VITE_API_URL` = `https://your-backend.onrender.com/api`
4. Redeploy your Vercel frontend.
5. Make sure `FRONTEND_URL` in your Render backend settings matches your deployed Vercel domain to ensure CORS requests pass seamlessly.
