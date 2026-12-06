# Quiz-FSD: Online Quiz Platform

A full stack quiz web app. Users can sign up, log in, take a quiz, and see their score. An admin can add and delete quiz questions.

## Features

- User sign up and login (token based)
- Admin login and admin dashboard
- Add and delete quiz questions
- One question at a time, with option selection
- Score, message, and badge on the result page
- Fireworks effect for a perfect score
- Share result on WhatsApp, Telegram, Email, or any app

## Tech Stack

**Frontend**
- HTML
- CSS
- JavaScript (no framework)

**Backend**
- Node.js
- REST API (`server.js` + `routes/`)
- `.env` file for config
- `seedAdmin.js` to create the admin account

## Project Structure

```
Quiz-FSD/
├── index.html      # Login, sign up, admin login
├── quiz.html       # Quiz page
├── result.html     # Score and share page
├── admin.html      # Admin dashboard
├── backend/
│   ├── routes/         # API routes
│   ├── server.js       # Server entry point
│   ├── seedAdmin.js    # Creates the admin user
│   └── package.json
└── README.md
```

## API Endpoints

| Method | Endpoint             | What it does            |
|--------|----------------------|-------------------------|
| POST   | /api/auth/register   | Create a new user       |
| POST   | /api/auth/login      | Login and get a token   |
| GET    | /api/questions       | Get all quiz questions  |
| POST   | /api/questions       | Add a question (token)  |

## How It Works

1. User logs in on `index.html`. The backend sends a token. The token is saved in the browser.
2. `quiz.html` loads questions from the backend.
3. Answers are saved in the browser.
4. `result.html` checks the answers and shows the score.

## Getting Started

### 1. Clone the repo

```bash
git clone https://github.com/Mownika-70/Quiz-FSD.git
cd Quiz-FSD
```

### 2. Set up the backend

```bash
cd backend
npm install
```

Create a `.env` file inside `backend/` and add your own values (for example, the port, database URL, and a secret key for tokens).

### 3. Create the admin user

```bash
node seedAdmin.js
```

### 4. Start the server

```bash
node server.js
```

The server runs on `http://localhost:5000`.

### 5. Open the frontend

Open `index.html` in your browser (or use the Live Server extension in VS Code).

## Future Improvements

- Move admin login fully to the backend
- Protect the admin page
- Delete questions from the database, not only the browser
- Check answers on the server
- Add a quiz timer
- Save scores per user

## Author / owner

**Mownika**
- GitHub: [Mownika-70](https://github.com/Mownika-70)
- LinkedIn: [Mownika V](https://linkedin.com/in/mownika-v-50988a275)
