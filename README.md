# Blanket Run
**A winter donation coordination platform built with AWS serverless services.**

Blanket Run helps donation centres publish available blankets and jackets, shelters request supplies, and volunteers claim pickups. Its key reliability feature is preventing the same donation stock from being claimed more than once.

## Project status
This repository is the documentation and planning starter pack. Add the application code as the hackathon implementation progresses.

## Proposed technology
- Frontend: HTML, CSS, JavaScript (hosted with AWS Amplify)
- API: Amazon API Gateway (HTTP API)
- Backend: AWS Lambda using Python 3
- Database: Amazon DynamoDB
- Notifications: Amazon SNS (optional for MVP)
- Logs: Amazon CloudWatch
- Permissions: AWS IAM execution roles

## MVP features
1. Create a donation listing.
2. Create a shelter request.
3. View available donations.
4. Claim a donation / pickup.
5. Update stock safely with a DynamoDB conditional write.

## Repository layout
```text
blanket-run/
├── README.md
├── docs/
│   ├── ARCHITECTURE.md
│   ├── REQUIREMENTS.md
│   ├── DATABASE_DESIGN.md
│   ├── API_SPECIFICATION.md
│   ├── SECURITY_AND_COST.md
│   ├── IMPLEMENTATION_PLAN.md
│   ├── TEST_PLAN.md
│   └── SUBMISSION_CHECKLIST.md
├── backend/
│   ├── create_donation/
│   ├── create_request/
│   ├── list_donations/
│   └── claim_donation/
└── frontend/
    ├── index.html
    ├── styles.css
    └── app.js
```

## Getting started
Read the documents in `docs/` before implementation. Build and test one feature at a time. Never commit AWS access keys, passwords, `.env` files containing secrets, or personal information.

## Important
This is a prototype for a hackathon, not a production platform for handling real vulnerable people's personal data. Use sample/demo data unless you have appropriate consent and safeguards.
