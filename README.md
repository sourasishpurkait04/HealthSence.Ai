HealthSense.AI is an advanced full-stack healthcare platform designed to analyze patient symptoms and generate smart, structured health reports. The application combines secure authentication, guided disease assessment forms, AI-powered risk analysis, PDF report generation, SOS emergency support, and an admin dashboard into one complete workflow. From data input to final report output, the system helps users move through a clear digital health process that is accessible, responsive, and practical.

## Key Features

- AI-powered symptom analysis using multiple AI providers
- Intelligent risk scoring system from 0 to 100
- Detailed and structured health reports
- Personalized recommendations and recovery guidance
- Doctor suggestions with location-based support
- Downloadable PDF reports
- Secure authentication with JWT-based login and registration
- Admin dashboard for monitoring reports and SOS alerts
- General condition analysis with uploaded files and symptom description
- Responsive interface for laptop and mobile devices

## Application Flow

```text
Home
  ↓
Login / Register
  ↓
Dashboard         Sos
  ↓               ↓
Select Disease    Admin Page(Alart)
  ↓
Form Page
  ↓
AI Processing
  ↓
Report Page
  ↓
Download PDF
```

## Tech Stack

| Layer | Tech Used |
|---|---|
| Frontend | React.js, Vite, React Router DOM |
| Styling & UI | Custom CSS, Framer Motion, Lenis, Unicorn Studio React |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| AI | Google Gemini, Groq, Hugging Face |
| Storage | Cloudinary |
| PDF | Puppeteer |
| Auth | JWT, bcryptjs |
| Maps | Google Maps API |
| Validation & Security | express-validator, helmet, cors, express-rate-limit |
| Scheduling | node-cron |
| Email | Nodemailer |

## Authentication

The platform includes a secure authentication system using JWT for login and registration. It supports protected user routes and role-based admin access so normal users and administrators have clearly separated workflows.

## Admin Features

The admin panel allows administrators to monitor submitted reports, review high-risk cases, track SOS alerts, update report status, and manage healthcare workflow visibility through a dedicated dashboard.

## AI Functionality

The AI layer analyzes symptoms, uploaded documents, and disease-specific inputs to generate structured reports. It produces risk scores, likely condition summaries, medical advice, recommendations, and supporting insights using a fallback-based multi-provider AI flow.

## Report Output

Each generated report includes:

- Patient details
- Risk score from 0 to 100
- AI-generated summary
- Symptoms analysis
- Health advice and recommendations
- Risk factors and urgent care guidance
- Doctor suggestions
- Downloadable PDF report

## Project Highlights

- Full-stack healthcare workflow from assessment to report generation
- Support for disease-specific forms and general condition analysis
- Secure file upload and cloud storage integration
- Mobile-friendly and responsive interface
- Admin monitoring and emergency SOS support
- Deployment-ready structure for free hosting

## Repository Structure

```text
Hackathon/
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── jobs/
│   │   ├── middlewares/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── services/
│   │   └── utils/
│   ├── .env.example
│   └── package.json
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── context/
│   │   ├── hooks/
│   │   ├── pages/
│   │   ├── routes/
│   │   ├── services/
│   │   └── utils/
│   ├── .env.example
│   └── package.json
├── DEPLOY_FREE.md
└── render.yaml
```

## Future Impact

This project has the potential to improve early health awareness by helping users understand symptoms before visiting a doctor. In the future, the platform can expand into telemedicine support, multilingual accessibility, richer clinical integrations, and smarter real-time healthcare guidance for underserved and remote communities.
