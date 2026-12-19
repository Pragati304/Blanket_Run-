# API Specification (MVP)

Base URL: the API Gateway invoke URL created during deployment.

All request and response bodies use JSON.

## 1. Create donation
- Method: `POST`
- Path: `/donations`
- Body:
```json
{
  "itemType": "BLANKET",
  "quantity": 10,
  "area": "Latur",
  "donorName": "Community Collection Centre"
}
```
- Success: `201 Created`
- Validation error: `400 Bad Request`

## 2. List available donations
- Method: `GET`
- Path: `/donations`
- Success: `200 OK`
- Response:
```json
{
  "donations": [
    {
      "donationId": "don-1001",
      "itemType": "BLANKET",
      "quantity": 10,
      "area": "Latur",
      "status": "AVAILABLE"
    }
  ]
}
```

## 3. Create shelter request
- Method: `POST`
- Path: `/requests`
- Body:
```json
{
  "itemType": "JACKET",
  "quantityNeeded": 5,
  "area": "Latur",
  "shelterName": "Demo Shelter"
}
```
- Success: `201 Created`
- Validation error: `400 Bad Request`

## 4. Claim donation
- Method: `POST`
- Path: `/donations/{donationId}/claim`
- Body:
```json
{
  "volunteerName": "Demo Volunteer"
}
```
- Success: `200 OK`
- Already claimed: `409 Conflict`
- Not found: `404 Not Found`

## Standard error response
```json
{
  "error": "Donation is no longer available"
}
```

## API implementation notes
- Return a `statusCode` and JSON `body` from each Lambda handler.
- Set `Content-Type: application/json`.
- Validate path parameters and request JSON.
- Avoid returning internal stack traces to the browser.
