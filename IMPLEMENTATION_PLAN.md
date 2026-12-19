# Implementation Plan

## Before coding
- Confirm event registration and required student verification.
- Confirm AWS account access and billing plan.
- Create a public GitHub repository.
- Add this documentation pack.
- Decide a demo location and use fictional sample data.
- Check Python and Git are installed locally.

## Build order (prioritise a working MVP)
### Step 1 — Frontend shell
Create a simple responsive page with sections/tabs for:
- Add donation
- Add shelter request
- Available donations
- Volunteer claim

### Step 2 — DynamoDB table
Create the `BlanketRun` table with `PK` and `SK` string keys. Add a few fictional test items only if useful.

### Step 3 — Python Lambda functions
Implement and test:
1. `create_donation`
2. `list_donations`
3. `create_request`
4. `claim_donation`

Use Boto3 and environment variables for table/topic names.

### Step 4 — API Gateway
Create routes and connect each route to its Lambda function. Enable CORS only for the required frontend origin/methods/headers.

### Step 5 — Connect frontend
Use JavaScript `fetch()` to call the API. Display loading, success, empty, and error states.

### Step 6 — Duplicate claim test
Send two claim requests for the same donation. Exactly one should succeed; the other should receive 409 Conflict.

### Step 7 — Optional SNS
Only after the core flow works, create an SNS topic and publish a notification after a successful claim.

### Step 8 — Deploy and demonstrate
Host frontend with Amplify. Test all routes from the deployed site. Capture a short demo and update the README.

## Suggested hackathon time allocation
- First: create the simplest end-to-end donation flow.
- Second: add shelter requests and listing.
- Third: implement safe claiming and error handling.
- Last: polish UI, test, document, record demo and submit.

Do not spend most of the available time on styling or optional features. A small working application is better than a large incomplete one.
