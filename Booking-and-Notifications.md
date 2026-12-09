# Booking, payment and notifications

## 7. Booking requests

<a name="fr-book-001"></a>

### FR-BOOK-001 — Select a guesthouse

**Priority:** P0

Visitors must choose one of the two guesthouses before submitting a request. Store its identifier in the request and display its prices and room types.

<a name="fr-book-002"></a>

### FR-BOOK-002 — Dates of stay

**Priority:** P0

Require arrival and departure dates. Reject dates in the past and departures on or before arrival. Calculate the number of nights automatically. Withhold the final estimate for invalid dates and validate the dates again on the backend.

<a name="fr-book-003"></a>

### FR-BOOK-003 — Contact details

**Priority:** P0

| Field | Required |
| --- | --- |
| Contact name | Yes |
| Email address | Yes |
| Phone number | Yes |
| Preferred language | Yes |
| Note | No |

Use the email address to send the acknowledgement and secure management link. Validate email and phone formats, limit name and note lengths, and display notes safely in the admin area. The backend validates every field.

<a name="fr-book-004"></a>

### FR-BOOK-004 — Request submission and acknowledgement

**Priority:** P0

Explain on the booking page that the guesthouse must check capacity, allocate rooms and confirm the stay. A successfully saved request immediately receives the status `RECEIVED` and a unique booking reference. Email the guest the request details and management link. A delivery failure must leave the saved request intact.

<a name="fr-book-005"></a>

### FR-BOOK-005 — Request status

**Priority:** P0

| Status | Meaning |
| --- | --- |
| `RECEIVED` | Request successfully received |
| `UNDER_REVIEW` | Staff are reviewing the request |
| `CONFIRMED` | Accepted |
| `REJECTED` | Declined |
| `CANCELLED` | Cancelled |

New requests start as `RECEIVED` regardless of acknowledgement email delivery. Track email delivery separately. Staff can update review and decision statuses. Guests can cancel eligible requests through their management link. Each transition must support logging its time and initiator. Reject invalid transitions.

<a name="fr-book-006"></a>

### FR-BOOK-006 — Group bookings

**Priority:** P0

Count all age groups toward the online limit of 30 guests. Allow requests for exactly 30. For 31 or more, block normal online submission in both the frontend and backend. Show clear group booking guidance and a phone contact.

<a name="fr-book-007"></a>

### FR-BOOK-007 — Guest management link

**Priority:** P0

Guests can view and manage their own request without an account. Include the booking reference and a secure link in the acknowledgement email. Use a random, unguessable token scoped to one request. Never store its raw value in the database or application logs. Invalid or expired tokens cannot access booking data. The page displays only the associated request.

<a name="fr-book-008"></a>

### FR-BOOK-008 — Amend a request

**Priority:** P0

Guests can edit requests in `RECEIVED` or `UNDER_REVIEW` through the management link. Revalidate dates, party size, guesthouse, room type and contact details. Enforce the 30-person limit and recalculate the price. Return the amended request to `RECEIVED`, record the amendment time and notify both guest and administrator by email. Direct editing is unavailable for `CONFIRMED`, `REJECTED` or `CANCELLED` requests.

<a name="fr-book-009"></a>

### FR-BOOK-009 — Cancel a request

**Priority:** P0

Ask the guest to confirm cancellation through the management link. Allow cancellation for `RECEIVED` and `UNDER_REVIEW`. For `CONFIRMED` requests, display the selected guesthouse’s direct contact details instead. On cancellation, set the status to `CANCELLED`, log the time and initiator and email the guest and administrator. Cancelled requests cannot be edited. Repeated cancellation attempts cause no further transition.

## 8. Payment

<a name="fr-pay-001"></a>

### FR-PAY-001 — Pay at the guesthouse

**Priority:** P0

All MVP payments take place at the property, by cash or bank card. Explain this before submission. The booking page offers no online payment, the price summary asks for no card details and the system stores no card data.

<a name="fr-pay-002"></a>

### FR-PAY-002 — Future online payments

**Priority:** P2

The architecture must allow for a future payment integration. It may support deposits, full payment, payment status, transaction identifiers and refunds. The MVP requires neither a payment interface nor a payment provider integration.

## 14. Email notifications

<a name="fr-email-001"></a>

### FR-EMAIL-001 — Guest acknowledgement and management link

**Priority:** P0

After saving the request as `RECEIVED`, send an acknowledgement in the guest’s preferred language. It acknowledges receipt and does not verify the guest’s email address. Explain that the stay still awaits confirmation. Include the reference, request summary and secure link for amendments and cancellation.

Use a dedicated authenticated transactional sender and set `Reply-To` to the guesthouse’s public contact address. Expired or revoked tokens must be unusable. Never log the full token. A delivery failure must neither delete the request nor change its booking status.

<a name="fr-email-002"></a>

### FR-EMAIL-002 — Guesthouse notifications and staff actions

**Priority:** P0

Each new `RECEIVED` request triggers an email to the selected guesthouse’s configured recipients. Each property can have one or more internal addresses, independently of its public contact address. An internal address may be shared by both properties.

- Include the booking reference, guesthouse name, stay dates, party size and a link to the admin detail page.
- Staff can start an acceptance, rejection, proposed amendment or guest message from the email. Links lead to the protected admin area. After sign-in, return staff to the selected booking and action. An HTTP GET must never change booking status.
- Notify staff again when a guest amends or cancels a request. Failed delivery must leave the request intact.

<a name="fr-email-003"></a>

### FR-EMAIL-003 — Guest updates and administrator messages

**Priority:** P1

Staff can send a personal message from the booking detail page. Notify guests of decisions relevant to them.

- Email the guest in their preferred language when a request becomes `CONFIRMED` or `REJECTED`.
- Include the booking reference in proposed amendments and free-text messages sent from the admin area.
- Show automated and staff messages, delivery status and failed attempts in the admin booking history. Exclude internal notes from emails and guest-visible history.
- A delivery failure must preserve a recorded status change or staff message.
- In the MVP, guest replies go to the selected property’s contact mailbox. Automatic processing or import of replies into the admin history is outside scope.
