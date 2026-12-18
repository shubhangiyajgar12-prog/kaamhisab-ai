# KaamHisab AI - Product Specification

## 1. Project Overview

KaamHisab AI is a Marathi-first, voice-first, offline-first Android application for daily-wage workers and group coordinators.

Its purpose is to help workers maintain their own work and wage records.

## 2. Target Users

### Worker
- View personal attendance and work history.
- Check total earnings.
- View advances and payments.
- Check pending wages.
- Confirm or dispute records created in their name.

### Group Coordinator
- Create and manage worker groups.
- Add workers to groups.
- Record daily work.
- Record individual wages and payments.
- Send records to workers for confirmation.

Farmer/Employer functionality is outside the initial MVP.

## 3. MVP Modules

1. Registration and Profile
2. Worker and Group Management
3. Daily Work Records
4. Wage and Payment Tracker
5. Confirmation and Dispute System
6. Marathi AI Voice Assistant
7. Dashboard and Work History
8. Offline Storage and Synchronization
9. Voice Readback
10. Shareable Payment Receipt (Pavti)

## 4. Wage Calculation

### Daily Wage
Earnings = Number of days × Daily rate

### Hourly Wage
Earnings = Working hours × Hourly rate

### Piece-rate Wage
Earnings = Completed units × Rate per unit

### Pending Balance
Total received = Advances + Payments

Pending balance = Total earned - Total received

Use integer paise or Decimal for money calculations. Never use floating-point arithmetic for money.

Each worker must have an individual wage record.

## 5. Confirmation System

- Coordinator cannot make a worker's record final alone.
- Worker can confirm or dispute the record.
- Show who created the record.
- Maintain confirmation status and timestamps.
- Never claim that the application independently verifies cash payments.

## 6. AI Voice Assistant

Workflow:

1. User speaks in Marathi.
2. Speech recognition converts audio into text.
3. NLP extracts relevant information.
4. Missing or ambiguous fields are identified.
5. Application displays a confirmation card.
6. User can edit the extracted information.
7. Record is saved only after user confirmation.

AI must never save a record directly.

## 7. AI/ML Requirements

### Automatic Speech Recognition
- Establish a Marathi ASR baseline.
- Evaluate using Word Error Rate (WER).
- Explore fine-tuning with consent-based recordings.

### NLP Extraction
Extract:
- Work type
- Date
- Worker names or count
- Wage amount
- Days
- Hours
- Completed units

Compare rule-based extraction with a trained model when sufficient data is available.

Pretrained inference must not be described as model training.

## 8. Offline Functionality

- Allow core record creation without internet.
- Store data locally in SQLite.
- Maintain a synchronization queue.
- Synchronize when internet returns.
- Prevent duplicate submissions.
- Never silently overwrite conflicting records.

## 9. Technology Stack

### Mobile
Flutter, Dart, SQLite

### Backend
Python, FastAPI, SQLAlchemy, Alembic

### Database
PostgreSQL

### AI/ML
PyTorch, Hugging Face Transformers, scikit-learn

### Testing and Development
Git, GitHub, pytest, Docker

## 10. Planned Database Entities

- users
- groups
- group_members
- work_records
- work_assignments
- payments
- confirmations
- voice_entries
- notifications
- sync_queue
- audit_logs

## 11. Privacy and Security

- Collect minimum personal information.
- Do not require GPS for normal usage.
- Obtain consent before collecting voice recordings.
- Never commit passwords, API keys, or private datasets.
- Maintain an audit trail for important changes.

## 12. UI Guidelines

- Simple Marathi-friendly interface.
- Large readable text and touch-friendly buttons.
- Purple, orange, cream, and white color direction.
- Main navigation: Home, Work, Groups, Profile.
- Voice input should be easy to access.
- Clearly display offline status.

## 13. Out of Scope for MVP

- Job marketplace
- Handwriting OCR
- Income forecasting
- ML-based anomaly detection
- Advanced employer analytics
- On-device ASR optimization

## 14. Development Phases

1. Product validation and specification
2. Backend foundation
3. Data collection and preparation
4. Flutter application
5. Offline synchronization
6. ASR and NLP development
7. Module integration
8. Pilot testing and evaluation
9. Deployment and documentation

## 15. Core Product Principle

The worker must be able to access and challenge records created in their name.

KaamHisab AI is a worker-controlled record-keeping assistant, not a job-search or labour marketplace.
