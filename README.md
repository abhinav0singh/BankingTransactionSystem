# 🏦 Bank Transaction System

A backend for banking-grade money movement, built with **Node.js, Express, and MongoDB** — designed around the two problems that make financial systems hard: **never losing money** and **never moving it twice**.

**Built by Abhinav Singh · REST API · JWT · bcrypt · MongoDB sessions** · [Portfolio context ↗](https://abhinav-portfolio-drab.vercel.app/#archive)

### The design in one line

The ledger is the source of truth; balances are derived from history, and idempotency makes a retry safe. That separates money correctness from request timing, which is exactly where payment systems tend to fail.

```mermaid
flowchart LR
  R[Transfer request] --> I{Idempotency key}
  I -->|new| T[MongoDB session]
  I -->|retry| O[Return original result]
  T --> D[Debit + credit entries]
  D --> B[Derived balance]
```


---

## 🧠 The Core Ideas

### 📒 Ledger as the Source of Truth
Balances are **never stored and mutated directly**. Every transfer writes immutable **debit and credit ledger entries**, and an account's balance is *derived* from its ledger history using MongoDB aggregation pipelines.

**Why:** a mutable balance field can silently drift (crashed request, double update, race condition). A ledger is append-only — the history *is* the state, every rupee is traceable, and the balance can always be recomputed and audited. This is how real banks and payment systems (double-entry bookkeeping) work.

### 🔁 Idempotency
Every transfer request carries a unique **idempotency key**. If the same request is retried — a timeout, a flaky network, a double-clicked button — the system detects the key and refuses to execute the transfer twice.

**Why:** networks fail *after* the money moves but *before* the client hears back. Without idempotency, the natural client behavior (retry) duplicates the transaction. With it, retries are safe.

### 🔒 Multi-Step Consistency
Transfers touch multiple documents (debit entry, credit entry, transaction record). These are executed inside **MongoDB sessions** so the steps succeed or fail together — no half-completed transfers.

---

## ✨ Features

- 🔐 **Auth** — JWT-based stateless authentication, bcrypt password hashing, protected routes via custom middleware
- 💸 **Transfers** — ledger-backed, idempotent, session-consistent
- 📊 **Balances** — derived on demand via aggregation pipelines
- 🚦 **Account states** — active/frozen checks before any transaction executes
- ✉️ **Email notifications** — Nodemailer (Google OAuth2 SMTP) on registration and account activity
- 🧱 **Validation middleware** — requests are validated before they reach business logic

---

## 🏗️ Architecture

```
src/                      <!-- EDIT: match your actual folder names -->
├── routes/          # API endpoints
├── controllers/     # request/response handling
├── services/        # business logic (transfers, ledger, idempotency)
├── models/          # Mongoose schemas: User, Account, Transaction, Ledger
└── middleware/      # auth, validation
```

Strict separation of concerns: routes stay thin, controllers orchestrate, services own the business rules.

---

## 🔌 API Overview

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Create user (sends welcome email) |
| POST | `/api/auth/login` | Login, returns JWT |
| POST | `/api/transactions/transfer` | Transfer funds (requires `Idempotency-Key` header) |
| GET | `/api/accounts/:id/balance` | Derived balance from ledger |


---

## 🛠️ Tech Stack

| | |
|---|---|
| Runtime | Node.js + Express.js |
| Database | MongoDB + Mongoose (sessions, aggregation pipelines) |
| Auth | JWT, bcrypt |
| Email | Nodemailer + Google OAuth2 |
| Config | dotenv |
| Testing | Postman <!-- EDIT: mention your collection if you export it --> |

---

## 🚀 Getting Started

```bash
git clone https://github.com/abhinav0singh/BankingTransactionSystem.git
cd BankingTransactionSystem
npm install
```

Create a `.env` file:

```env
PORT=3000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret
EMAIL_USER=...          # <!-- EDIT: your actual env var names -->
OAUTH_CLIENT_ID=...
OAUTH_CLIENT_SECRET=...
OAUTH_REFRESH_TOKEN=...
```

```bash
npm run dev     
```

---

## 🧪 Try the Idempotency Guarantee

```bash
# Send the same transfer twice with the same key —
# money moves exactly once.
curl -X POST http://localhost:3000/api/transactions/transfer \
  -H "Authorization: Bearer <token>" \
  -H "Idempotency-Key: abc-123" \
  -H "Content-Type: application/json" \
  -d '{"to":"<account_id>","amount":500}'
```

---

## 🗺️ Possible Extensions

- [ ] Rate limiting on transaction endpoints
- [ ] Unit tests (Jest) for ledger and idempotency logic
- [ ] Docker Compose for one-command local setup
- [ ] Migration of the ledger to PostgreSQL with ACID transactions
