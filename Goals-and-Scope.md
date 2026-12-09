# Goals and scope

The linked requirements specify the detailed implementation rules. This page defines the product goals and the boundaries of the minimum viable product (MVP).

<a name="goal-010"></a>

### GOAL-010 — Acknowledge requests immediately

A saved request immediately becomes `RECEIVED`. Email the guest in their preferred language and explain that the stay still awaits confirmation. At the same time, notify the selected guesthouse’s booking recipients. A delivery failure on either side must preserve the saved request.

[FR-BOOK-004](Booking-and-Notifications#fr-book-004) · [FR-BOOK-005](Booking-and-Notifications#fr-book-005) · [FR-EMAIL-001](Booking-and-Notifications#fr-email-001) · [FR-EMAIL-002](Booking-and-Notifications#fr-email-002)

<a name="goal-011"></a>

### GOAL-011 — Help visitors choose a guesthouse with confidence

Provide genuine photos, contact details, the family or property history, rooms, services and prices in multiple languages.

[FR-GH-001](Accommodation-and-Pricing#fr-gh-001) · [FR-GH-002](Accommodation-and-Pricing#fr-gh-002)

<a name="goal-012"></a>

### GOAL-012 — Make the site easy to use and accessible

Visitors can find essential information unaided and submit a request without creating an account, on mobile and desktop.

[FR-BOOK-001](Booking-and-Notifications#fr-book-001) · [FR-BOOK-003](Booking-and-Notifications#fr-book-003)

<a name="goal-013"></a>

### GOAL-013 — Manage a request without an account

The secure link in the acknowledgement email lets guests view, amend or cancel a pending request. Changes and cancellations after confirmation require direct contact with the guesthouse.

[FR-BOOK-007](Booking-and-Notifications#fr-book-007) · [FR-BOOK-008](Booking-and-Notifications#fr-book-008) · [FR-BOOK-009](Booking-and-Notifications#fr-book-009)

<a name="goal-014"></a>

### GOAL-014 — Make it easy to contact staff

Show phone and email details at decision points, especially on guesthouse pages, in the booking flow and for group enquiries of 20 or more people.

<a name="goal-015"></a>

### GOAL-015 — Let visitors explore the region independently

Visitors can browse nature and history itineraries independently of booking and save favourites in their browser. [Day trips and attractions](Tourism-and-Star-Tours)

<a name="goal-016"></a>

### GOAL-016 — Use email for shared booking management

Email is the starting point for daily booking work. Nisztor and Bukovina can have separate notification recipients or share an address. Administrators manage requests for both properties in one interface. Actions initiated from an email require separate confirmation on a protected admin page.

[FR-ADMIN-003](Administration-Security-and-Privacy#fr-admin-003) · [FR-EMAIL-002](Booking-and-Notifications#fr-email-002) · [FR-EMAIL-003](Booking-and-Notifications#fr-email-003)

## Outside the MVP

Online payments and deposits, automatic allocation of individual rooms, guest accounts, multi-day route planning and fully AI-generated itineraries.
