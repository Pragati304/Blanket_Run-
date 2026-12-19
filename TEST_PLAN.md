# Test Plan

## Functional tests
| Test | Action | Expected result |
|---|---|---|
| T-01 | Create donation with valid fields | Donation saved; 201 response |
| T-02 | Create donation with quantity 0 | Rejected; 400 response |
| T-03 | List donations | Available donations returned |
| T-04 | Create shelter request with valid fields | Request saved; 201 response |
| T-05 | Claim available donation | Claim succeeds; status becomes CLAIMED |
| T-06 | Claim same donation again | Rejected with 409 Conflict |
| T-07 | Claim unknown donation ID | 404 Not Found |
| T-08 | Submit malformed JSON | 400 Bad Request |

## Integration tests
- Frontend can call API Gateway.
- API Gateway invokes the correct Lambda.
- Lambda can access DynamoDB using its execution role.
- SNS notification is sent only after a successful claim, if SNS is implemented.

## Demo test sequence
1. Add a donation of 10 blankets.
2. Show it in the available donations list.
3. Create a shelter request for blankets.
4. Claim the donation as a volunteer.
5. Try to claim it again and show the duplicate-claim protection.
6. Show the updated status and, if implemented, notification.

## Evidence to capture
- Working application screens.
- Successful API response.
- DynamoDB item status change.
- Duplicate claim rejected.
- CloudWatch log showing successful invocation (hide account identifiers and sensitive data).
