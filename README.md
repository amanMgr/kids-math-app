# Math Magic! 🧮

A fun, kid-friendly math practice game for grades K–5. Single HTML file — no install, no build step, no dependencies to manage. Just open it in a browser and play.

## ▶️ How to Run

Open `index.html` in **Google Chrome** (required for Voice Mode; Click Mode works in any modern browser).

That's it. No server, no setup.

## ✨ Features

- **Grade-appropriate problems (K–5)** — each grade has its own problem generator:
  - **Kindergarten:** counting, simple addition, number order
  - **1st:** addition/subtraction within 20, missing addends
  - **2nd:** two/three-digit arithmetic, ×2/×5/×10 tables
  - **3rd:** full multiplication & division tables, multi-step expressions
  - **4th:** multi-digit multiplication, long division, fractions, area
  - **5th:** decimals, percentages, exponents, order of operations
- **Four difficulty levels** — Beginner 🌱, Intermediate 🌻, Advanced 🔥, and **Challenge 🧩** (Math Kangaroo–style word problems: patterns, perimeter, speed × time, averages, and two-step problems)
- **Two play modes:**
  - **👆 Click Mode** — tap one of four answer choices
  - **🎤 Voice Mode** — the app reads the question aloud and the child *says* the answer. Speech recognition handles kids' speech quirks ("for" → 4, "ate" → 8, "twenty four" → 24)
- **Timed questions** with a color-changing timer bar and speed bonus points
- **Scoring, streaks, and celebration** — confetti, star bursts, spoken praise, and accuracy tracking
- **Hints** available on every question, plus a skip button
- Remembers your grade and level between sessions

## 🛠 Tech

- React 18 + Babel (standalone, via CDN)
- Tailwind CSS (via CDN)
- Web Speech API (`SpeechRecognition` + `SpeechSynthesis`) for Voice Mode
- Everything lives in one `index.html`

> **Note:** An internet connection is needed on first load for the CDN scripts. Voice Mode is Chrome-only.

## 📜 License

MIT — see [LICENSE](LICENSE).
