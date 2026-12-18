# AGENTS.md - Instructions for AI Coding Agents

## 1. Project Overview

You are working on KaamHisab AI, a Marathi-first, voice-first, offline-first Android application for daily-wage workers and group coordinators.

Read README.md and SPEC.md before making project changes.

## 2. Development Rules

- Follow the project specification.
- Work one phase at a time.
- Do not skip planned phases.
- Keep the MVP small and practical.
- Do not create unnecessary features.
- Explain important decisions in simple English.
- Do not assume a task is complete without testing it.

## 3. Architecture Rules

- Mobile application: Flutter and Dart.
- Backend: Python and FastAPI.
- Local database: SQLite.
- Cloud database: PostgreSQL.
- Keep mobile, backend, and ML code separated.
- Use clear module and file names.

## 4. Business Logic Rules

- Maintain individual records for every worker.
- Never combine all workers into one wage record.
- Calculate wages using reliable decimal or integer arithmetic.
- Prevent duplicate records.
- Track advances, partial payments, and pending balances separately.
- Maintain an audit trail for important changes.

## 5. Worker Protection Rules

- A coordinator cannot finalize a record alone.
- Workers must be able to confirm or dispute their records.
- Clearly identify who created each record.
- Never claim that the application independently verifies cash payments.

## 6. AI/ML Rules

- AI must not save records without user confirmation.
- Identify missing and ambiguous information.
- Keep extracted information editable.
- Do not describe pretrained inference as model training.
- Never invent datasets, training results, accuracy, or evaluation metrics.
- Document actual experiments and results only.

## 7. Privacy and Security

- Never hardcode API keys, passwords, or secrets.
- Never commit private voice recordings or personal datasets.
- Obtain consent before using recordings for model development.
- Collect only necessary user information.
- Do not require GPS for normal usage.

## 8. Offline-first Rules

- Core record creation must work offline.
- Store records locally.
- Maintain a synchronization queue.
- Prevent duplicate synchronization.
- Never silently overwrite conflicting records.
- Preserve important record history.

## 9. UI and Accessibility

- Use simple Marathi-friendly language.
- Keep text readable and buttons touch-friendly.
- Follow the purple, orange, cream, and white design direction.
- Display offline status clearly.
- Make voice input easy to access.
- Avoid cluttered screens.

## 10. Code Quality

- Write clean, readable, maintainable code.
- Use meaningful variable and function names.
- Add comments where logic is not obvious.
- Handle errors properly.
- Add tests for important business logic.
- Update documentation when architecture or behavior changes.

## 11. Git Rules

- Use small, meaningful commits.
- Never commit .env files, secrets, private data, or unnecessary generated files.
- Check git status before committing.
- Write clear commit messages.

## 12. Working Style

- Explain the task before making major changes.
- Work step by step.
- Do not make unrelated changes.
- Ask before making major architectural decisions.
- Report what was actually implemented and tested.
- Clearly mention incomplete work and limitations.
