# Civic Guide AI

India's free, neutral, and non-partisan AI-powered election education platform. Civic Guide AI helps citizens understand their voting rights, check voter eligibility, locate polling booths, explore election timelines and results, and ask questions to an AI assistant (**CivicBot**).

---

## Features

- **Info & Voting Guide**: Step-by-step guide to voter registration (Form 6) and voting, key Indian election statistics, rotating civic slogans, and an interactive Voter ID helper widget.
- **Ask AI (CivicBot)**: Conversational AI assistant powered by Google Gemini (`gemini-2.0-flash`) with quick-prompt pills and browser voice-to-text input (Web Speech API).
- **Eligibility Checker**: Interactive multi-step quiz to help users verify if they meet voter eligibility requirements.
- **Election Timeline & Countdown**: Live countdown timer in the navbar and an interactive election timeline view.
- **Polling Booth Locator**: Quick links to State Chief Electoral Officer (CEO) portals and PIN-code-based polling booth search via Google Maps.
- **Results & Constituency Info**: Searchable election results view with direct links to the Election Commission of India (ECI) portal.
- **Election Glossary**: Reference dictionary for common electoral terms (EVM, VVPAT, Model Code of Conduct, NOTA, etc.).

---

## Tech Stack

- **Frontend**: HTML5, CSS3, Vanilla JavaScript, jQuery, Bootstrap 5, Bootstrap Icons
- **Backend**: Python 3.11, FastAPI, Uvicorn, Pydantic, `google-generativeai`, `python-dotenv`
- **AI Model**: Google Gemini (`gemini-2.0-flash`)
- **Deployment**: Netlify (static frontend via `netlify.toml`) & Render / Procfile-compatible host (backend via `Procfile`)

---

## Project Structure

```text
civic-guide-ai/
├── index.html          # Main single-page application markup
├── style.css           # Custom styling and theme
├── app.js              # Frontend navigation, widgets, chat UI, and data rendering
├── main.py             # FastAPI backend and Gemini integration
├── data.json           # Static civic & registration context injected into AI prompts
├── requirements.txt    # Python dependencies
├── netlify.toml        # Netlify static hosting configuration
├── Procfile            # Process command for backend deployment
└── .python-version     # Python version specification (3.11.6)
```

---

## Local Setup

### 1. Clone the repository

```bash
git clone <repository-url>
cd civic-guide-ai
```

### 2. Backend Setup

Create and activate a Python 3.11 virtual environment, then install dependencies:

```bash
python -m venv venv
# Windows
venv\Scripts\activate
# macOS/Linux
source venv/bin/activate

pip install -r requirements.txt
```

Create a `.env` file in the project root with your Gemini API key:

```env
GEMINI_API_KEY=your_gemini_api_key_here
```

Start the FastAPI server:

```bash
uvicorn main:app --reload --port 5000
```

The API will be available at `http://localhost:5000`.

### 3. Frontend Setup

No build step is required. Open `index.html` directly in a browser or serve the directory with any static file server:

```bash
python -m http.server 8000
```

> **Note:** In `app.js`, the chat client currently points to `https://civic-guide-ai.onrender.com/chat`. To test against your local backend, update that `fetch` URL in `app.js` to `http://localhost:5000/chat`.

---

## API Reference

### `GET /`

Health check endpoint.

**Response:**

```json
{
  "status": "ok",
  "message": "Election Education Assistant API is running."
}
```

### `POST /chat`

Send a question to CivicBot.

**Request Body:**

```json
{
  "message": "How do I register to vote?",
  "language": "English"
}
```

- `message` (`string`, required): The user's question.
- `language` (`string`, optional, default `"English"`): Desired response language.

**Response:**

```json
{
  "reply": "..."
}
```

---

## Deployment

- **Frontend (Netlify)**: Configured via `netlify.toml` (`publish = "."`, no build command required).
- **Backend (Render / Heroku)**: Configured via `Procfile` (`web: uvicorn main:app --host=0.0.0.0 --port=${PORT:-5000}`). Set `GEMINI_API_KEY` in the hosting provider's environment variables.
