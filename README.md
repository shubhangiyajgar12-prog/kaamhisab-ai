# KaamHisab AI

**A Marathi-first, voice-first, offline-first Android application for daily-wage workers and group coordinators.**

## 1. About the Project

KaamHisab AI helps daily-wage workers maintain their own records of attendance, wages, advances, payments, and pending balances.

Workers can access their records through a simple mobile application and Marathi voice assistance.

## 2. Problem Statement

Many daily-wage workers depend on handwritten notebooks or coordinators to maintain their work and wage records.

They may find it difficult to independently track:
- Daily attendance
- Total earnings
- Advances received
- Partial and full payments
- Pending wages

KaamHisab AI aims to make these records accessible and transparent.

## 3. Target Users

### Worker
- View personal work history.
- Check earnings and pending wages.
- View advances and payments.
- Confirm or dispute records.

### Group Coordinator
- Create and manage worker groups.
- Add workers.
- Record daily work.
- Maintain individual wage and payment records.

## 4. Main Features

- Marathi voice-based work entry.
- Daily attendance tracking.
- Wage and payment calculation.
- Advance and pending balance tracking.
- Worker confirmation and dispute system.
- Offline record storage and synchronization.
- Work history and dashboard.
- Shareable payment receipt (Pavti).

## 5. Technology Stack

| Component | Technology |
|---|---|
| Mobile App | Flutter, Dart |
| Backend | Python, FastAPI |
| Local Database | SQLite |
| Cloud Database | PostgreSQL |
| AI/ML | PyTorch, Hugging Face |
| Version Control | Git, GitHub |

## 6. Project Structure

```text
kaamhisab-ai/
├── mobile/
├── backend/
├── ml/
│   ├── data/
│   ├── asr/
│   ├── nlp/
│   └── metrics/
├── docs/
├── README.md
├── SPEC.md
├── AGENTS.md
└── .gitignore
```

## 7. Core Principles

- Worker-controlled records.
- Two-sided confirmation.
- Offline-first functionality.
- Marathi-friendly interface.
- AI suggestions require user confirmation before saving.
- Minimal personal data collection.

## 8. Development Status

Project setup and documentation are in progress.

Features, datasets, model training, testing, and deployment will be documented only after implementation and verification.

## 9. Important Note

KaamHisab AI is a record-keeping assistant. It does not independently verify actual cash payments.

## 10. License

To be decided.
