# Blanket Run — Architecture

## 1. Architecture overview

```mermaid
flowchart TD
    U[Donation centre / Shelter / Volunteer] --> WEB[Web application]
    WEB --> AMP[AWS Amplify Hosting]
    WEB --> API[Amazon API Gateway HTTP API]
    API --> L1[Python Lambda: Create Donation]
    API --> L2[Python Lambda: Create Shelter Request]
    API --> L3[Python Lambda: List Donations]
    API --> L4[Python Lambda: Claim Donation]
    L1 --> DB[(Amazon DynamoDB)]
    L2 --> DB
    L3 --> DB
    L4 -->|Conditional update| DB
    L4 --> SNS[Amazon SNS - optional notifications]
    L1 --> CW[Amazon CloudWatch Logs]
    L2 --> CW
    L3 --> CW
    L4 --> CW
```

## 2. Request flow
1. A user opens the web application hosted by Amplify.
2. The browser sends an HTTPS request to API Gateway.
3. API Gateway invokes the relevant Python Lambda function.
4. Lambda validates the input and reads/writes DynamoDB using Boto3.
5. Lambda returns a JSON response to the browser.
6. For a successful claim, Lambda may publish an SNS notification.

## 3. AWS components and responsibilities

| Component | Responsibility |
|---|---|
| Amplify Hosting | Hosts the static web frontend |
| API Gateway HTTP API | Exposes HTTPS endpoints |
| AWS Lambda (Python) | Implements application rules |
| DynamoDB | Stores donation and shelter-request records |
| SNS | Optional email/SMS notifications |
| CloudWatch | Lambda logs and troubleshooting |
| IAM | Grants each Lambda only the AWS permissions it needs |

## 4. MVP simplification
Start with a simple demo interface and sample user names/roles. Do not collect sensitive personal information. Add Amazon Cognito authentication only if the core workflow is working and time permits.

## 5. Key reliability rule: prevent double claims
The claim Lambda must use a DynamoDB conditional update. It should only change a donation from `AVAILABLE` to `CLAIMED` if its current status is still `AVAILABLE`. If another volunteer already claimed it, DynamoDB rejects the second update and the API returns HTTP 409 Conflict.

## 6. Architecture decisions
- Use one table initially if it keeps the prototype simple, with a clear `PK` and `SK` design.
- Use separate Lambda functions by operation for clarity.
- Keep SNS optional until the core create/list/claim flow works.
- Do not add EC2, Kubernetes, or a complex CI/CD pipeline to the MVP.
