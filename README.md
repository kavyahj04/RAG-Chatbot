# ChatBot Demo Frontend

A research-grade chat interface built with React, designed for academic studies via Prolific. Participants interact with an AI chatbot before being redirected to a post-study Qualtrics survey.

## Features

- Real-time chat with AI backend
- Automatic session initialization on load
- Paste prevention (typing only — by design for research integrity)
- Prolific + Qualtrics integration via URL parameters
- Clean dark UI with IBM Plex font

## Tech Stack

- React 18
- CSS Variables for theming
- Deployed on Vercel

## Getting Started

### Prerequisites
- Node.js 18+
- npm

### Installation
```bash
git clone https://github.com/kavyahj04/ChatBot-demo-Frontend
cd ChatBot-demo-Frontend
npm install
npm start
```

## URL Parameters

The app reads these from the URL automatically:

| Parameter | Description |
|---|---|
| `PROLIFIC_PID` | Participant ID from Prolific |
| `SESSION_ID` | Session ID from Prolific |
| `STUDY_ID` | Study identifier |
| `qr_pre` | Pre-study QR code value |

## How It Works

1. App loads → automatically starts a chat session with the backend
2. Participant types messages (paste is disabled for research integrity)
3. After conversation → clicks "Continue to Post-Survey"
4. Redirects to Qualtrics with session data in URL

## Backend

This frontend connects to the ChatBot Demo Backend deployed on Railway.
EOF