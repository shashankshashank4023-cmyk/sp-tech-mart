# Contributing to SP Tech Mart

Contributions, bug reports, and architecture feedback are welcome!

## Local Setup
- **Backend:** Java 17, Maven (ackend/) — runs standalone in H2 demo mode with 29 seeded SKUs, or with MySQL 8
- **Frontend:** Node.js + pnpm (pnpm install && pnpm dev)

## Pull Request Guidelines
1. Fork the repo and create a feature branch from main.
2. Keep checkout pricing, Razorpay signature checks, and pessimistic inventory locking covered by tests.
3. Never commit .env files, Razorpay secrets, or database credentials.
4. Ensure GitHub Actions CI passes before review.