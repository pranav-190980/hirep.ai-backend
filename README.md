# hirep.ai — AI-Powered Portfolio Backend

**The intelligence behind hirep.ai.**

[![Live Website](https://img.shields.io/badge/Live-Portfolio-72f5a0?style=for-the-badge)](https://hirepai-frontend.vercel.app/)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Groq](https://img.shields.io/badge/Groq-AI_Inference-F55036?style=for-the-badge)](https://groq.com/)

## Overview

This repository contains the Python backend powering **hirep.ai**, an AI-powered professional portfolio.

The application uses FastAPI to expose a conversational API and Groq for AI inference. It extracts professional information from a resume PDF, structures that information and uses it as context to answer questions about the candidate.

The objective is to provide recruiters and visitors with an interactive way to explore a candidate's professional background instead of relying entirely on a traditional static resume.

### Live Application

🌐 **[Visit hirep.ai](https://hirepai-frontend.vercel.app/)**

### Backend API

🔗 **[https://hirepai.onrender.com](https://hirepai.onrender.com)**

📚 **[API Documentation](https://hirepai.onrender.com/docs)**

## Key Features

- **Resume Parsing:** Extracts text from PDF resumes using PyPDF.
- **Structured Information Extraction:** Uses Pydantic models and JSON schema to organize professional information.
- **LLM Integration:** Integrates Groq for AI-powered inference.
- **Context-Aware Responses:** Uses extracted resume information as context when answering questions.
- **REST API:** Exposes a FastAPI endpoint for chatbot communication.
- **CORS Configuration:** Supports requests from the deployed frontend and local development environments.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Backend development |
| FastAPI | REST API framework |
| Groq API | LLM inference |
| PyPDF | PDF text extraction |
| Pydantic | Data validation and structured output |
| Python-dotenv | Environment variable management |
| Uvicorn | ASGI server |
| Render | Backend deployment |

## Architecture

```text
                 User Question
                       |
                       v
              Frontend Application
                       |
                       v
                FastAPI /chat
                       |
                       v
                 Resume PDF
                       |
                       v
               Text Extraction
                       |
                       v
             Structured Resume Data
                       |
                       v
                  Groq API
                       |
                       v
              AI-generated Answer
                       |
                       v
               Frontend Response
```

## Resume Data Structure

The extracted resume information is organized into structured fields:

- Name
- Email
- Phone
- Total experience
- Technical skills
- Professional experience
- Education
- Projects
- Certifications

Professional experience includes company, role, duration, description and skills used.

## API Reference

### POST `/chat`

Accepts a question and returns an AI-generated answer based on the candidate's resume.

**Endpoint:**

```http
POST /chat
```

**Request:**

```json
{
  "question": "Tell me about Pranav's professional experience."
}
```

**Response:**

```json
{
  "answer": "AI-generated response based on the candidate's resume."
}
```

### GET `/`

Returns a basic API health/message response.

### GET `/docs`

Provides interactive API documentation through Swagger UI.

## Project Structure

```text
hirepai-backend/
│
├── main.py
├── requirements.txt
├── Pranav_Patil_Resume_Nike.pdf
├── .env
└── README.md
```

## Local Setup

### 1. Clone the repository

```bash
git clone <YOUR_BACKEND_REPOSITORY_URL>
```

### 2. Navigate to the backend directory

```bash
cd hirepai-backend
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

**Windows:**

```bash
venv\Scripts\activate
```

**macOS/Linux:**

```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure environment variables

Create a `.env` file:

```env
GROQ_API_KEY=your_groq_api_key
```

Never commit your API key or `.env` file to GitHub.

### 6. Run the application

```bash
uvicorn main:app --reload
```

The API will be available at:

```text
http://127.0.0.1:8000
```

Interactive documentation:

```text
http://127.0.0.1:8000/docs
```

## CORS Configuration

The backend allows the deployed frontend to communicate with the API.

The production frontend origin is:

```text
https://hirepai-frontend.vercel.app
```

Local development origins:

```text
http://127.0.0.1:5500
http://localhost:5500
```

## Deployment

| Component | Platform |
|---|---|
| Backend API | Render |
| Frontend | Vercel |
| LLM Inference | Groq |

The backend is independently deployed on Render and serves requests from the hirep.ai frontend.

## Security Considerations

- API credentials are stored using environment variables.
- `.env` files should be excluded through `.gitignore`.
- Resume files may contain personal information; avoid exposing them publicly unless intended.
- CORS should be restricted to trusted frontend origins in production.

## Author

**Pranav Patil**

Application Developer | Salesforce | Full-Stack Development | AI Engineering

- GitHub: [pranav-190980](https://github.com/pranav-190980)
- Live Portfolio: [hirep.ai](https://hirepai-frontend.vercel.app/)

---

*Developed as an exploration of LLM integration, resume parsing, REST APIs and AI-powered professional portfolios.*
