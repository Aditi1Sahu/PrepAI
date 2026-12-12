# PrepAI – AI-Powered Interview Preparation Platform

PrepAI is an AI-powered interview preparation platform designed to help users practice technical and HR interviews through personalized questions and AI-assisted feedback.

## Features

- User authentication and account management.
- Resume upload and analysis.
- AI-generated interview questions based on role, experience, and interview type.
- Technical and HR interview preparation.
- Interactive interview sessions.
- AI-assisted answer evaluation and feedback.
- Dashboard to track interview preparation progress.

## Tech Stack

**Frontend**
- React
- Vite
- JavaScript
- CSS

**Backend**
- Node.js
- Express.js
- MongoDB
- Mongoose

**AI Integration**
- OpenRouter API

## Project Architecture

React Frontend → Express.js REST API → MongoDB

The backend handles authentication, interview management, resume processing, and AI integration.

## Running Locally

### 1. Clone the repository

```bash
git clone https://github.com/Aditi1Sahu/PrepAI.git
cd PrepAI
```

### 2. Install dependencies

For the backend:

```bash
cd backend
npm install
```

For the frontend:

```bash
cd frontend
npm install
```

### 3. Configure environment variables

Create the required `.env` files using the environment variable names documented in the project.

Backend variables:

```env
MONGO_URI=
JWT_SECRET=
NODE_ENV=development
OPENROUTER_API_KEY=
```

Frontend:

```env
VITE_API_URL=http://localhost:5000/api
```

### 4. Start the backend

```bash
npm run dev
```

### 5. Start the frontend

```bash
npm run dev
```

## Project Purpose

PrepAI aims to make interview preparation more accessible through personalized AI-generated questions, resume-based preparation, and interactive practice sessions.

## Author

**Aditi Sahu**

GitHub: [Aditi1Sahu](https://github.com/Aditi1Sahu)
