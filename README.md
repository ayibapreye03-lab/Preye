# PVenture - Website Questionnaire

This repository contains a scaffolded full-stack web app for PVenture's "Website Design Questionnaire" — a Google Form style UI built with Vite + React + TypeScript for the frontend and a small Express backend to collect submissions and send notification emails.

Features
- Google Form-like questionnaire UI with required fields
- Contact integration: WhatsApp and Email buttons (links to your provided contacts)
- Backend /api/submit endpoint that saves submissions to a JSON file and optionally sends email notifications using Resend API (requires RESEND_API_KEY)

Quick start (develop)

1. Clone the repo
   git clone https://github.com/ayibapreye03-lab/Preye.git
   cd Preye

2. Install dependencies for frontend and backend
   cd frontend && npm install
   cd ../backend && npm install

3. Run both apps in separate terminals
   # Terminal 1: start backend
   cd backend
   npm run dev

   # Terminal 2: start frontend
   cd frontend
   npm run dev

4. Open http://localhost:5173 in your browser.

Environment
- backend/.env or environment variables (see backend/.env.example)
  - PORT=4000
  - CONTACT_EMAIL=preyeomoda96@gmail.com
  - RESEND_API_KEY= (optional — if set, backend will call Resend to send email notifications on new submissions)
  - FROM_EMAIL= (optional sender address for emails)
  - WHATSAPP_NUMBER=+2349067500968

Notes
- This is a minimal scaffold to get you started. For production you should replace the submissions.json file with a real database (Bolt Database, Postgres, Supabase, etc.) and secure your API keys and secrets.

Prepared By PVenture — Graphic Design | Branding | Printing | Website Design
