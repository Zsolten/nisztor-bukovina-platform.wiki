# Technical architecture and testing

## 17. Technical requirements

<a name="nfr-tech-001"></a>

### NFR-TECH-001 — Frontend

Build a responsive frontend with React, TypeScript and Vite. Support routing in three languages and store favourite tours in browser `localStorage`.

<a name="nfr-tech-002"></a>

### NFR-TECH-002 — Backend

Use Java, Spring Boot, Spring Security, a REST API and Bean Validation. Organise the backend into modules with internal layers.

<a name="nfr-tech-003"></a>

### NFR-TECH-003 — Database

Store persistent business data in PostgreSQL. In the MVP, favourite tours are stored only in the browser.

<a name="nfr-tech-004"></a>

### NFR-TECH-004 — Backend modules

At minimum, provide modules for guesthouses, room types, pricing, services, bookings, authentication, administration, notifications, activities, day trips (star tours) and translations. The MVP requires no backend module for favourites.

## 18. Required automated tests

<a name="nfr-test-001"></a>

### NFR-TEST-001 — Pricing and booking

**Priority:** P0

| Area | Required coverage |
| --- | --- |
| Guest rates | Free stays for children aged 0–3, the child rate for ages 3–10 and the adult rate |
| Charges and taxes | Single-room supplement, included 11% tax and 1% tourist tax |
| Capacity and dates | Room capacity, number of nights, 30-person online limit and invalid date ranges |
| Booking and access | Status transitions, management token permissions and expiry, and unauthorised administrator access |

<a name="nfr-test-002"></a>

### NFR-TEST-002 — Frontend favourites

**Priority:** P1

Test adding a tour, preventing duplicates, removing one tour, loading favourites from `localStorage`, handling invalid JSON, displaying an empty list, clearing the entire list and handling a tour ID that no longer exists.
