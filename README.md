# 🖥️ Dark Mode Coding Instructor AI

A sleek, dark-themed web app that acts as your personal AI coding instructor. Powered by Google's Gemini API, it answers programming questions with detailed explanations and formatted code examples.

---

## ✨ Features

- **AI-Powered Answers** — Uses Google Gemini (`gemini-2.5-flash`) to respond to coding questions
- **Coding-Only Mode** — The AI stays on-topic; non-coding questions get rejected
- **Code Formatting** — Responses render code blocks with syntax-styled `<pre><code>` formatting
- **Dark UI** — Fully styled dark mode interface with a sidebar, cards, and gradient accents
- **Keyboard Support** — Press `Enter` to submit (use `Shift+Enter` for newlines)
- **Sidebar Navigation** — Clickable menu items with active state highlighting

---

## 🚀 Getting Started

### Prerequisites

- A modern browser (Chrome, Firefox, Edge)
- A valid [Google Gemini API key](https://aistudio.google.com/app/apikey)

### Setup

1. **Clone or download** this repository.
2. Open `index.html` in a text editor.
3. Replace the placeholder API key with your own:

```js
const GEMINI_API_KEY = "YOUR_API_KEY_HERE";
```

4. Open `index.html` in your browser — no build step needed.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML / CSS | Structure and dark-mode styling |
| Vanilla JavaScript | UI logic and API calls |
| Google Gemini API | AI response generation |
| Font Awesome 6 | Icons |

---

## 💬 Usage

1. Type a coding question into the text area.
2. Click **Ask Coding Instructor** or press `Enter`.
3. The AI responds with a detailed explanation and code examples where relevant.

**Example questions to try:**
- `Explain how promises work in JavaScript`
- `Show me a Python implementation of quicksort`
- `What is the difference between stack and heap memory?`

---

## ⚠️ Important Notes

- **API Key Security:** The Gemini API key is embedded directly in the HTML file. Do **not** commit this file to a public repository with your real key. Use environment variables or a backend proxy for production use.
- **Non-Coding Questions:** The AI is instructed to refuse off-topic questions by design.
- The sidebar menu items are UI-only and do not navigate to different pages in this version.

---

## 📁 Project Structure

```
index.html      # Single-file app — all HTML, CSS, and JS in one place
README.md       # This file
```

---

## 📄 License

This project is open source. Feel free to use, modify, and distribute it.
