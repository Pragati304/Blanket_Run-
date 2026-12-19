# Database Design

## Recommended MVP table: `BlanketRun`

Use Amazon DynamoDB with a string partition key `PK` and string sort key `SK`.

### Donation item
Example item:
```json
{
  "PK": "DONATION#don-1001",
  "SK": "DETAILS",
  "donationId": "don-1001",
  "itemType": "BLANKET",
  "quantity": 10,
  "area": "Latur",
  "donorName": "Community Collection Centre",
  "status": "AVAILABLE",
  "createdAt": "2026-12-18T10:00:00Z"
}
```

### Shelter request
```json
{
  "PK": "REQUEST#req-2001",
  "SK": "DETAILS",
  "requestId": "req-2001",
  "itemType": "BLANKET",
  "quantityNeeded": 5,
  "area": "Latur",
  "shelterName": "Demo Shelter",
  "status": "OPEN",
  "createdAt": "2026-12-18T10:10:00Z"
}
```

### Claim record (optional for MVP)
```json
{
  "PK": "CLAIM#claim-3001",
  "SK": "DETAILS",
  "claimId": "claim-3001",
  "donationId": "don-1001",
  "volunteerName": "Demo Volunteer",
  "status": "CLAIMED",
  "createdAt": "2026-12-18T10:20:00Z"
}
```

## Status values
- Donation: `AVAILABLE`, `CLAIMED`, `DELIVERED`
- Request: `OPEN`, `PARTIALLY_FULFILLED`, `FULFILLED`, `CANCELLED`

## Important validation
- Quantity must be a positive integer.
- Item type should be from an allowed list, e.g. `BLANKET`, `JACKET`.
- Do not allow a claim if status is not `AVAILABLE`.
- Never trust frontend validation alone; validate in Lambda too.

## Double-claim protection
Use `UpdateItem` with a condition equivalent to:
`attribute_exists(PK) AND #status = :available`

Set status to `CLAIMED` only when the condition succeeds. A conditional-check failure means another user has already claimed it; return HTTP 409.

## Query considerations
For a small demo, a table scan may be acceptable to list a few sample donations, but explain that production systems should use a suitable GSI/query design rather than relying on scans at scale.
