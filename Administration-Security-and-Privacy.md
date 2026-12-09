# Administration, security and privacy

## 13. Administration

<a name="fr-admin-001"></a>

### FR-ADMIN-001 — Administrator authentication

**Priority:** P0

Only authenticated administrators can access the admin area. Sign-in requires an email address and password. Invalid credentials produce a generic error. Passwords must never be stored in plain text. Signing out ends access to protected pages. Unauthorised API requests receive HTTP 401 or 403.

<a name="fr-admin-002"></a>

### FR-ADMIN-002 — Content management permissions

**Priority:** P0

All authenticated administrators have the same permissions across both guesthouses. There is no separate content editor role. Persist changes in the database.

| Area | Editable records |
| --- | --- |
| Accommodation | Both guesthouses, descriptions, histories, images, galleries, room types and current prices |
| Services and bookings | Services, free or paid classifications and booking requests |
| Tourism and languages | Day trips, itinerary stops, activities, tags, alternative activities and translations |

<a name="fr-admin-003"></a>

### FR-ADMIN-003 — Booking request management

**Priority:** P0

The unfiltered list shows requests for every guesthouse the administrator can access. Administrators can filter by guesthouse and status, open a request, change its status and add internal notes. A protected link in the notification email opens the relevant request directly. Internal notes are visible only to staff.

## 15. Security

<a name="nfr-sec-001"></a>

### NFR-SEC-001 — Booking request rate limits

**Priority:** P0

| Limit on the public booking endpoint | Initial value |
| --- | --- |
| Per IP address | 5 requests per 10 minutes |
| Per email address | 3 requests per hour |
| Per IP address per day | 20 requests |

Enforce the limits on the server so that clearing cookies cannot reset them. Return HTTP 429 when a limit is reached. The response may include a `Retry-After` header.

<a name="nfr-sec-002"></a>

### NFR-SEC-002 — Bot protection

**Priority:** P1

Protect the booking form with Cloudflare Turnstile, hCaptcha or an equivalent service. The backend must verify the single-use token independently of the frontend and reject a booking if the token is invalid.

<a name="nfr-sec-003"></a>

### NFR-SEC-003 — Input validation

**Priority:** P0

Validate all user input in both the frontend and backend. Define maximum field lengths. Reject malformed email addresses, invalid date ranges, negative guest or room counts and unknown guesthouses or room types. Render free text safely without interpreting it as HTML.

<a name="nfr-sec-004"></a>

### NFR-SEC-004 — Administrator sign-in protection

**Priority:** P0

Limit sign-in attempts both per IP address and per administrator email address. Use the same error message for an unknown address and an incorrect password. Hash passwords with Argon2id or bcrypt.

## 16. Privacy

<a name="nfr-priv-001"></a>

### NFR-PRIV-001 — Personal data

**Priority:** P0

Treat guest names, email addresses, phone numbers, travel dates and booking notes as personal data. Never log the full booking request or a booking management token. Mask email addresses in logs. Keep booking and personal data out of `localStorage`. Favourites identify tours only.
