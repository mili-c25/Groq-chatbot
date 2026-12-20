# Groq AI Chatbot

A web-based AI chatbot powered by the Groq API, built using Node.js, Express.js, and vanilla JavaScript. It supports real-time streaming responses and persistent chat history.

## Overview

This project demonstrates how to build a full-stack AI chatbot with a lightweight frontend and a Node.js backend. The backend securely communicates with the Groq API, while the frontend provides an interactive chat experience.

## Features

- AI-powered conversational responses using the Groq API.
- Real-time streaming of AI responses.
- Persistent conversation history using browser local storage.
- Clear chat history functionality.
- Backend API built with Express.js.
- Environment variables for API key management.
- Basic request validation and rate limiting.

## Tech Stack

| Technology | Purpose |
|---|---|
| JavaScript | Application development |
| Node.js | Backend runtime |
| Express.js | Backend API |
| Groq API | AI-generated responses |
| HTML5 | Frontend structure |
| CSS3 | Frontend styling |
| Local Storage | Chat history persistence |

## Project Structure

```text
Groq-chatbot/
├── README.md
├── backend/
│   ├── server.js
│   ├── package.json
│   ├── package-lock.json
│   ├── .env.example
│   └── .gitignore
└── frontend/
    ├── index.html
    ├── style.css
    └── script.js
```

## Getting Started

### Prerequisites

- Node.js 18 or later
- npm
- A Groq API key

### 1. Clone the repository

```bash
git clone https://github.com/mili-c25/Groq-chatbot.git
cd Groq-chatbot
```

### 2. Install dependencies

```bash
cd backend
npm install
```

### 3. Configure environment variables

Create a `.env` file inside the `backend` directory using `.env.example` as a reference.

Add your Groq API key:

```env
GROQ_API_KEY=your_groq_api_key
PORT=3000
```

Never commit your actual API key or `.env` file.

### 4. Start the application

```bash
npm start
```

Open the local URL displayed by the server in your browser (typically `http://localhost:3000`).

## How It Works

1. The user enters a message through the chat interface.
2. The frontend sends the conversation to the backend.
3. The backend validates the request and communicates with the Groq API.
4. The AI response is streamed back to the frontend.
5. The frontend displays the response and saves conversation history in local storage.

## Future Improvements

- Add automated backend tests.
- Improve error handling and input validation.
- Introduce user authentication.
- Add support for multiple conversations.
- Improve the chat interface and accessibility.
- Deploy the application publicly.

## Learning Outcomes

Through this project, I explored:

- Building REST APIs with Node.js and Express.js.
- Integrating an external AI API.
- Managing API keys using environment variables.
- Implementing streaming responses.
- Connecting frontend and backend components.
- Persisting browser data using local storage.

## Author

**Mili Chatterjee**

GitHub: [@mili-c25](https://github.com/mili-c25)
