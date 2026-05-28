# AI Resume ATS Analyzer

A full-stack resume analyzer that uploads PDF resumes, extracts resume text, compares it with a job description, and returns an ATS compatibility score plus AI-powered suggestions.

## Features

- React + Vite frontend
- Express backend with MongoDB authentication
- PDF resume upload and text extraction
- Keyword extraction from resume and job description
- ATS score calculation based on keyword overlap
- Gemini / OpenAI AI analysis for resume suggestions
- Protected resume upload and analysis endpoints

## Project Structure

- `client/` - React frontend
- `server/` - Express backend
- `server/controllers/` - API controllers
- `server/routes/` - Auth and resume routes
- `server/models/` - Mongoose user and resume models
- `server/utils/` - Resume parsing, keyword extraction, ATS scoring, AI analysis
- `server/middleware/` - Auth, file upload handling

## Getting Started

### Prerequisites

- Node.js (v18+ recommended)
- npm
- MongoDB database
- OpenAI / Gemini API credentials if using AI features

### Setup

1. Clone the repository

```bash
git clone <repo-url>
cd "AI Resume ATS Analyzer - Copy"
```

2. Install dependencies

```bash
cd server
npm install
cd ../client
npm install
```

3. Configure environment variables

Create a `.env` file inside `server/` with:

```env
MONGODB_URI=<your-mongodb-connection-string>
JWT_SECRET=<your-jwt-secret>
OPENAI_API_KEY=<your-openai-api-key>
GOOGLE_API_KEY=<your-google-ai-api-key>
GOOGLE_API_PROJECT=<your-google-project-id>
```

4. Start the backend

```bash
cd server
npm start
```

5. Start the frontend

```bash
cd ../client
npm run dev
```

## Scripts

### Frontend (`client`)

- `npm run dev` - Start Vite development server
- `npm run build` - Build production assets
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

### Backend (`server`)

- `npm start` - Start Express server

## API Endpoints

### Auth

- `POST /auth/register` - Register a new user
- `POST /auth/login` - Log in and receive JWT token

### Resume

- `POST /resume/upload` - Upload a PDF resume (`multipart/form-data`, field name: `resume`)
- `POST /resume/analyze` - Analyze resume text and job description

> Both `/resume/upload` and `/resume/analyze` require a valid JWT token in the `Authorization` header.

## Notes

- The backend serves the React app in production when `NODE_ENV=production`.
- The analyzer currently uses Gemini/OpenAI for AI-driven resume suggestions.

## License

This project is provided as-is.
