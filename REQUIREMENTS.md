# Requirements

## Problem statement
During winter, donation groups may have blankets and jackets while nearby shelters need them. Coordination through messages and spreadsheets can lead to outdated stock, duplicate pickup claims, and delayed deliveries.

## Goal
Build a simple web application that makes available winter donations and shelter needs visible and lets volunteers claim a pickup safely.

## User roles
### Donation centre
- Add a donation item.
- Specify item type, quantity, and collection area.
- View its donation status.

### Shelter
- Submit a request for item type and quantity.
- View request status.

### Volunteer
- View available donation listings.
- Claim a donation pickup.
- See whether a claim succeeded or the item was already claimed.

## Functional requirements (MVP)
- FR-01: Create a donation listing.
- FR-02: List available donations.
- FR-03: Create a shelter request.
- FR-04: Claim an available donation.
- FR-05: Reject a duplicate claim.
- FR-06: Show success and error messages in the UI.

## Non-functional requirements
- NFR-01: Use HTTPS for API communication.
- NFR-02: Validate user input in the backend.
- NFR-03: Use least-privilege IAM permissions.
- NFR-04: Log errors without logging secrets or unnecessary personal data.
- NFR-05: Keep the interface simple and mobile-friendly.
- NFR-06: Keep AWS costs controlled and clean up resources after testing.

## Out of scope for the first version
- Real payment processing.
- Live GPS tracking or route optimisation.
- Complex AI matching.
- Full identity verification.
- Storing sensitive beneficiary details.
