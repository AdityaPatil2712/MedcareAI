# MedCare AI - Intelligent Medication Reminder Agent

MedCare AI is an intelligent, highly accessible medication reminder application designed for hackathon submissions. It is tailored for elderly and young patients alike, optimizing daily schedules, checking for drug conflicts, and utilizing a LangChain-powered AI agent to formulate empathetic reminder notifications and clinical safety advice for missed doses.

## Core Features
1. **Accessibility-First Design**: Offers scalable font layouts, high-contrast themes, and audio voice synthesis to support elderly or visually impaired users.
2. **Conflict-Free Schedule Engine**: Computes medication timings, spacing reminders by 20 minutes to prevent physical swallowing fatigue.
3. **Drug Interaction Scanner**: Screens medication profiles against a database of known combinations to prevent adverse events.
4. **AI Personalization (LangChain)**: Modulates language tones based on patient age and adherence stats, providing empathetic reminders and safe missed-dose guidelines.
5. **Interactive Adherence Dashboard**: Computes daily compliance logs and plots weekly compliance statistics on a responsive SVG bar chart.

## Technology Stack
- **Backend**: FastAPI (Python), SQLAlchemy (ORM), SQLite (Database)
- **AI Agent**: LangChain, Azure OpenAI (GPT-4/GPT-3.5) / OpenAI API (Fallback)
- **Frontend**: React (Vite, custom CSS modules)
- **Notifications**: Twilio SMS (Sandbox Mode), SMTP Email, gTTS Text-to-Speech
- **Observability**: OpenTelemetry Console Tracing

## Project Structure
```
medcare-ai/
├── backend/
│   ├── main.py (FastAPI app)
│   ├── models.py (SQLAlchemy models)
│   ├── database.py (Session initializer)
│   ├── schedule_engine.py (Spacing and calculations)
│   ├── interaction_checker.py (Mock combinations checker)
│   ├── ai_agent.py (LangChain agent prompts & fallbacks)
│   ├── notifications.py (Twilio, SMTP, TTS wrappers)
│   ├── seed.py (Database seeder script)
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── package.json
│   ├── index.html
│   ├── src/
│   │   ├── main.jsx
│   │   ├── App.jsx
│   │   ├── api.js (Backend connector)
│   │   ├── index.css (Premium accessible styles)
│   │   └── components/
│   │       ├── PatientForm.jsx (Onboarding & Switching)
│   │       ├── MedicationManager.jsx (CRUD + Warnings)
│   │       ├── ScheduleView.jsx (Reminders + TTS + AI Rescheduling)
│   │       ├── Dashboard.jsx (SVG Charts & Streaks)
│   │       └── ChatAssistant.jsx (AI LangChain Chat)
├── docs/
│   ├── ARCHITECTURE.md (Diagrams & Privacy alignment)
│   ├── API.md (REST Endpoint details)
│   └── SETUP.md (Installation steps)
└── README.md
```

## Running the Application
Refer to [docs/SETUP.md](file:///c:/Users/Administrator/MedcareAI/docs/SETUP.md) for step-by-step commands to set up the Python environment, seed database tables, execute automated tests, and run the React + FastAPI services.
