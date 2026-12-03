# CompileCritic — AI Code Learning Platform

**Learn. Practice. Code. Master.**

CompileCritic is a browser-based, AI-powered coding and learning platform that brings together a multi-language cloud compiler, automated AI code review, an interactive AI coding assistant, curated learning playlists, and customizable coding quizzes in a single unified workspace.

**Live Demo:** [https://compile-critic-web.onrender.com](https://compile-critic-web.onrender.com)  
*(Note: Hosted on Render's free tier; the initial load may take ~30–50 seconds if the server is waking up from inactivity.)*

## Why CompileCritic?

Beginners frequently have to jump between disconnected tools—writing code in one editor, running it in an online compiler, pasting errors into a separate AI chat, and switching tabs for quizzes or tutorials. CompileCritic removes that friction by delivering a **closed-loop learning environment** directly in the browser with zero local setup.

## Key Features

* **Multi-Language Cloud Compiler:** Write, compile, and run **C, C++, Java, Python, and JavaScript** code with custom input (`stdin`), execution metrics, and separate output and compilation-error panels powered by Judge0 CE.
* **AI Code Review:** Receive instant feedback on written code, including error explanations, optimization tips, and plain-text time/space complexity analysis (`O(1)`, `O(N)`, etc.).
* **AI Guide (Coding Chatbot):** Describe coding problems or paste snippets into a dedicated conversational assistant powered by Google Gemini, complete with automatic multi-model fallback for high reliability.
* **Dynamic Coding Quizzes:** Practice across **C, Java, Python, and JavaScript** with customizable question counts (5, 10, 15, or 20) and difficulty levels (**Easy, Medium, Difficult**), along with instant score, accuracy, and answer breakdown.
* **Curated Learning Hub:** Browse handpicked **DSA, C++, and Python** playlists directly from the home page.
* **User Accounts & Snippet History:** Register, log in, reset passwords using security questions, and save or delete code snippets stored in MongoDB.
* **Responsive & Accessible UI:** Navy-blue dark theme with a split-screen desktop workspace, stacked mobile/tablet layout, and keyboard-friendly navigation.

## Tech Stack

| Layer | Technology |
| ----- | ----- |
| **Frontend** | HTML5, CSS3, Vanilla JavaScript |
| **Backend** | Node.js, Express.js |
| **Database** | MongoDB, Mongoose |
| **Code Execution** | Judge0 CE API (Base64-encoded submissions) |
| **AI Integration** | Google Gemini API (`@google/genai`) |
| **Security & Utilities** | `bcryptjs`, `dotenv`, `cors` |
| **Deployment** | Render |

## System Architecture

```text
Frontend Workspace (HTML / CSS / JS)
              │
              ▼  REST API
Node.js + Express Server (server.js)
   ├──► Judge0 CE API        (Isolated Cloud Compilation & Execution)
   ├──► Google Gemini API    (AI Code Review & AI Guide Chatbot)
   └──► MongoDB / Mongoose   (User Accounts & Saved Code Snippets)
```

## Project Structure

```text
├── models/
│   ├── User.js              # User schema (credentials & security question)
│   └── snippet.js           # Saved code snippet schema
├── server.js                # Express server, Judge0 proxy, Gemini AI & DB routes
├── home.html                # Landing page & curated learning hub
├── index.html               # Multi-language compiler & AI review workspace
├── ai-chatbot.html          # Dedicated AI Guide chat interface
├── quiz.html                # Dynamic coding quiz interface
├── history.html             # Saved snippets dashboard
├── login.html               # Login, registration & password reset
├── about.html               # Platform overview & features
├── chatbot.js               # Frontend AI chat logic
├── quiz.js                  # Quiz flow & scoring logic
├── quizQuestions.js         # Language & difficulty question bank
├── *.css                    # Modular stylesheets for each view
├── package.json             # Project metadata & dependencies
├── .gitignore               # Excludes node_modules/, temp/, and .env
└── .env                     # Local environment variables (not tracked in Git)
```

## API Endpoints

| Method | Endpoint | Description |
| ----- | ----- | ----- |
| `POST` | `/api/run` or `/api/compile` | Compiles and runs code via Judge0 CE with optional custom input |
| `POST` | `/api/chat` | Sends coding questions or review requests to Google Gemini |
| `POST` | `/api/register` | Creates a new user with hashed password and security answer |
| `POST` | `/api/login` | Authenticates an existing user |
| `POST` | `/api/forgot-password` | Verifies security answer and updates the user's password |
| `POST` | `/api/snippets/save` | Saves a code snippet to the user's history |
| `GET` | `/api/snippets/history/:userId` | Fetches saved snippets for a specific user |
| `DELETE` | `/api/snippets/:id` | Deletes a saved snippet by its ID |

## Getting Started (Local Setup)

### Prerequisites

* [Node.js](https://nodejs.org/) (v18 or higher recommended)
* [MongoDB](https://www.mongodb.com/) (local MongoDB instance or MongoDB Atlas URI)
* A [Google Gemini API Key](https://ai.google.dev/)

### Installation

1. **Clone this repository:**

   ```bash
   git clone <repository-url>
   cd <repository-folder>
   ```

2. **Install dependencies:**

   ```bash
   npm install
   ```

3. **Configure environment variables:**
   Create a `.env` file in the project root directory and add:

   ```env
   GEMINI_API_KEY=your_google_gemini_api_key
   JUDGE0_URL=https://ce.judge0.com
   MONGO_URI=your_mongodb_connection_string
   PORT=5001
   ```

4. **Start the server:**

   ```bash
   npm start
   ```

   *(or run `node server.js` directly)*

5. **Open the application:**
   Navigate to `http://localhost:5001/home.html` in your browser.

## Security & Environment Notes

* Passwords and password-recovery security answers are hashed with `bcryptjs` before being stored in MongoDB.
* API keys and database credentials are loaded via `dotenv` from `.env`, which is excluded from version control alongside `node_modules/` and `temp/`.

## Future Scope

* Support for additional programming languages
* Dedicated topic-wise Data Structures & Algorithms (DSA) practice module with hints
* Expanded quiz question bank with deeper performance analytics
* Personalized problem recommendations based on skill level and history
* User progress dashboard with coding streaks, badges, and milestones

## License

Developed as an academic project. Feel free to explore, fork, and build upon it.