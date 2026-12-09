# MVP priorities and roadmap

## 19. Release priorities

### P0 — Required for the first release

| Area | Required capabilities |
| --- | --- |
| Guesthouses | Complete profiles for both properties and guesthouse selection during booking |
| Rooms and pricing | Room types, capacity checks, age-based rates, included 11% tax, 1% tourist tax and an itemised price breakdown |
| Booking | Submit a request, receive an acknowledgement and management link, amend or cancel an eligible request, enforce the 30-person online limit and explain payment at the property |
| Services | List guesthouse services, label paid services without quoting a price, and show breakfast, dinner and free games |
| Tourism | Independent day-trip catalogue, itinerary timeline, detailed descriptions of stops, activity tags and favourites stored in `localStorage` |
| Administration and infrastructure | Administrator sign-in and content management, PostgreSQL, backend validation and rate limiting |

### P1 — Next development stage

CAPTCHA or Turnstile, image uploads, an admin dashboard, tour filtering by tag, clearing all favourites and a detailed automated test suite.

### P2 — Later development

Full support for alternative itinerary stops, automatic route recalculation, online payments and deposits, user accounts, server-side favourites sync, AI tour recommendations, management and automatic allocation of individual rooms, fine-grained administrator permissions and RabbitMQ integration.

## 20. MVP completion criteria

### Visitor experience

- Browse both properties, read their histories and services, and see room types and prices.
- Select a guesthouse, dates of stay, guests by age category and the required room types.
- Receive an itemised estimate showing the 11% tax and the 1% tourist tax.
- Submit a booking request and receive an acknowledgement email and booking reference.
- Use the management link to amend or cancel an eligible request and see how to pay at the property.
- Browse day trips, read detailed stop descriptions and mark tours as favourites. Favourites remain available after a reload or browser restart.

### Administrator experience

An authenticated administrator can edit both guesthouse profiles, manage room types, prices and tax rates, maintain services and their free or paid classification, and review and manage booking requests. Administrators can also manage day trips, itinerary stops, activities, tags and multilingual content.
