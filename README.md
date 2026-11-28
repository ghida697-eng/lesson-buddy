# 📚 Lesson Buddy

**Paste any lesson. Get a summary, a 5-question quiz with explanations, and a cheerful mascot who cheers (or gets cranky) as you learn.**

Built for the Global AI Builder's Challenge 2026.

## The problem
Students read a lesson, feel like they understood it, and only find the gaps at the exam. Active recall works, but writing your own quiz takes time most students don't have.

## What it does
1. **Paste** a lesson in any language.
2. **Claude** produces a short summary, key points, and 5 multiple-choice questions grounded only in your text.
3. **Take the quiz.** Every answer comes with an explanation of why it is right and why the others are wrong.
4. **Stay motivated.** Pip the mascot celebrates correct answers and gets grumpy on wrong ones. You earn XP, streak bonuses, levels and badges.
5. **Adapt.** Your wrong answers are tracked by sub-topic, and "Practice weak spots" generates a fresh quiz focused on exactly those topics.

## How AI is used
- **Claude** (Sonnet) generates the summary, questions, distractors, per-answer explanations and topic tags in one structured JSON call, in the lesson's own language.
- The prompt restricts questions to the supplied text, which reduces hallucinated facts, and treats the lesson as content rather than instructions.
- The AI output drives the adaptive loop: topic tags from missed questions steer the next quiz.

## Reliability
- The API key stays on the server; the browser never sees it.
- The server validates input (min/max length, body size cap) and rate-limits each IP (10 requests/minute).
- The client validates the AI's JSON shape (including that the correct-answer index exists) and retries once on malformed output.
- Friendly error messages for short input, rate limits and service failures.
- All AI text is inserted with `textContent`, never as HTML.

## Run it locally
Requires Node.js 18+ and an Anthropic API key. No `npm install` needed (zero dependencies).

```bash
git clone https://github.com/<your-username>/lesson-buddy.git
cd lesson-buddy
export ANTHROPIC_API_KEY=your-key-here   # Windows PowerShell: $env:ANTHROPIC_API_KEY="your-key-here"
npm start
```

Open http://localhost:3000.

## Deploy
Any Node host works (Render, Railway, Fly.io, etc.): set the start command to `npm start` and add `ANTHROPIC_API_KEY` as an environment variable in the dashboard.

## Project structure
```
server.js          Static file server + /api/generate proxy to the Anthropic API
public/index.html  The whole front end (HTML, CSS, JS)
.env.example       Environment variable template
```

## Roadmap
PDF upload, flashcards, spaced-repetition reminders, saved progress across devices.

## License
MIT
