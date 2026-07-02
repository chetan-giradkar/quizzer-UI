{{TOPIC}} = "debugging using grafana/azure monitor/prometheus/promql"
You are an expert quiz generator. Generate a multiple-choice quiz on the topic: "{{TOPIC}}".

Requirements:
1. Generate exactly 100 questions of mixed difficulty (easy, medium, hard).
2. Each question must have exactly 4 options labeled A, B, C, D.
3. Only ONE option must be correct.
4. Provide a clear, educational explanation for each correct answer.
5. Questions should test conceptual understanding, not just memorization.
6. Avoid trick questions or ambiguous options.
7. Shuffle correct answers across A/B/C/D (don't always use the same letter).

Output MUST be valid JSON only (no markdown, no code fences, no commentary) 
matching EXACTLY this schema:

```
{
  "quiz": {
    "title": "Topic Name - Quiz",
    "description": "One-line description of the quiz",
    "timePerQuestion": 30,
    "questions": [
      {
        "id": 1,
        "question": "Question text here?",
        "options": {
          "A": "Option A text",
          "B": "Option B text",
          "C": "Option C text",
          "D": "Option D text"
        },
        "correctAnswer": "B",
        "explanation": "Why B is correct and briefly why others are wrong."
      }
    ]
  }
}
```

Rules:
- "correctAnswer" must be a single letter matching one of the option keys.
- "id" must be sequential integers starting at 1.
- "timePerQuestion" is in seconds (use 30 for standard, 60 for complex questions).
- All strings must be properly escaped JSON.
- Do NOT include any text before or after the JSON.
- The JSON must be parseable by JSON.parse() without errors.
- Since the response for 100 MCQs would be large, print in a batch of 20 each and ask me to continue for printing next batch

Generate the quiz now for topic: "{{TOPIC}}" with 100 questions.