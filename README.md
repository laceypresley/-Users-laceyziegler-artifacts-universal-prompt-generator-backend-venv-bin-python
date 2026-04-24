# Universal Prompt Generator - Real Version

This is the **production-ready** version of the Universal Style Translator.

## Tech Stack
- **Frontend**: Next.js 15 + TypeScript + Tailwind + shadcn/ui
- **Backend**: FastAPI (Python)
- **AI**: GPT-4o (Vision + Prompt Generation)

## Quick Start (Local Development)

### 1. Frontend (Next.js)
```bash
cd frontend
npm install
npm run dev
```

### 2. Backend (FastAPI)
```bash
cd backend
python -m venv venv
source venv/bin/activate  # or venv\Scripts\activate on Windows
pip install -r requirements.txt
uvicorn main:app --reload
```

## Environment Variables
Create `.env.local` in frontend and `.env` in backend with:
```
OPENAI_API_KEY=your_key_here
```

## Features (Current)
- Real image analysis using GPT-4o
- Dynamic prompt generation
- Model-specific optimization
- Prompt variations
- User prompt history (coming soon)

## Next Steps
- Add authentication
- Add database (PostgreSQL)
- Add prompt library
- Add direct image generation integration

This is the foundation for the ultimate prompt generator.