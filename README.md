# MCQ Quiz App

A single-page HTML application that loads multiple-choice questions from a JSON file to provide an interactive timed quiz experience.

## Features
* **JSON-driven:** Load quizzes via drag-and-drop or file picker.
* **Live timer:** Auto-submits when time expires.
* **Instant feedback:** Green ✓ for correct answers, red ✗ for wrong ones.
* **Full review:** Detailed scorecard with explanations.

## Workflow Diagram
```text
[ LLM Prompt ]
      │
      ▼
[ quiz.json ] ───► [ HTML SPA ]
      │                   │
      │                   ├──► ⏱️ Live Timer
      │                   ├──► 🟩🟥 Instant Feedback
      │                   └──► 📊 Score & Review
```

## Usage
1. Generate `quiz.json` using the provided LLM prompt.
2. Open `mcq-quiz.html` in any browser.
3. Upload the JSON and start the quiz.
