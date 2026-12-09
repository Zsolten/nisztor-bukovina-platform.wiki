# Guesthouses, room types, services and pricing

## 4. Guesthouse profiles

<a name="fr-gh-001"></a>

### FR-GH-001 — Separate guesthouse listings

**Priority:** P0

Each guesthouse can have its own content, gallery, room types, services, prices and contact details.

- Visitors can see both guesthouses and open a detail page for each.
- Staff can update either profile independently and deactivate a guesthouse while retaining its records.

<a name="fr-gh-002"></a>

### FR-GH-002 — Guesthouse detail page

**Priority:** P0

Show the name, short introduction, full description, guesthouse or family history, contact details, address, cover image, gallery, room types, services and public price list. Give visitors a way to start a booking request.

- Display at least one image per guesthouse. The introduction must be readable on mobile and desktop.
- Open the booking form with the guesthouse already selected. Staff edits must appear on the public page.

<a name="fr-gh-003"></a>

### FR-GH-003 — Multilingual content

**Priority:** P0

Support Hungarian, Romanian and English for the name, short and full descriptions, history, service descriptions and room type descriptions.

- Visitors can switch languages and keep their selection as they navigate.
- Use the designated default language when a translation is missing. Staff can edit each language independently.

## 5. Room types

<a name="fr-room-001"></a>

### FR-ROOM-001 — Request rooms by type

**Priority:** P0

Each guesthouse can offer a different selection of single, double, triple and quadruple rooms. Visitors choose a type and quantity. Individual room numbers are assigned later in consultation with staff. The platform does not offer individual room selection or automatic allocation.

<a name="fr-room-002"></a>

### FR-ROOM-002 — Room type records

**Priority:** P0

| Field | Required |
| --- | --- |
| Name | Yes |
| Capacity | Yes |
| Short description | Yes |
| Full description | No |
| Images | No |
| Amenities | No |
| Active status | Yes |

Staff can create and edit room types and assign them to a guesthouse. Capacity must be a positive integer. The booking form lists only active room types.

<a name="fr-room-003"></a>

### FR-ROOM-003 — Capacity check

**Priority:** P0

Total capacity is the sum of single rooms × 1, double rooms × 2, triple rooms × 3 and quadruple rooms × 4. The frontend updates the total immediately. The backend repeats the calculation and rejects a request if capacity is below the total number of guests, including children aged 0–3.

## 6. Guest categories and pricing

<a name="fr-price-001"></a>

### FR-PRICE-001 — Age-based rates

**Priority:** P0

| Guest category | Rate |
| --- | --- |
| Child aged 0–3 | Free |
| Child aged 3–10 | Child rate |
| Guest over 10 | Adult rate |

Provide a separate count for each category. Counts must be nonnegative and include at least one guest, whether paying or staying free.

<a name="fr-price-002"></a>

### FR-PRICE-002 — Public price list

**Priority:** P0

Visitors can view current prices and their currency before opening the booking form. Show the adult and child (ages 3–10) rates per person per night, free accommodation for children aged 0–3, and the single-room supplement per room per night. Staff edit current rates on one pricing screen per guesthouse. Scheduled or seasonal rates are outside the MVP.

<a name="fr-price-003"></a>

### FR-PRICE-003 — Single-room supplement

**Priority:** P0

Multiply the number of single rooms by the number of nights and the nightly supplement. Show the result separately in the price summary. The supplement is configurable per guesthouse and totals zero when no single rooms are selected. The backend verifies the total sent by the client.

<a name="fr-price-004"></a>

### FR-PRICE-004 — Live estimate

**Priority:** P0

Use the selected guesthouse, arrival and departure dates, number of nights, counts for all three age groups, room types and quantities, single-room supplement and current pricing policy. Update the estimate as inputs change without reloading the page. Display it before submission. The backend recalculates the total and its result is authoritative.

<a name="fr-price-005"></a>

### FR-PRICE-005 — Itemised estimate

**Priority:** P0

Before submission, show separate lines for adults, children aged 3–10, children aged 0–3 (zero charge) and single-room supplements. Highlight the total. Label the amount as an estimate and explain that the guesthouse must confirm the booking.

## 9. Guesthouse services

<a name="fr-service-001"></a>

### FR-SERVICE-001 — Service catalogue

**Priority:** P0

Each guesthouse manages its own services. A record can include a name, short and full descriptions, image or icon, free or paid classification and active status. Staff can create services, assign them to a guesthouse and deactivate them. List only active services publicly. Use a translated “Paid” label without quoting a price. The catalogue does not maintain prices, pricing units or seasonal rules.

<a name="fr-service-002"></a>

### FR-SERVICE-002 — Identifying paid services

**Priority:** P0

The same service may be free at one guesthouse and paid at the other. Label active paid services in the visitor’s language. Guests contact the guesthouse for prices. The catalogue has no validity periods, seasonal rules or pricing units.

<a name="fr-service-003"></a>

### FR-SERVICE-003 — Breakfast and dinner

**Priority:** P0

List breakfast and dinner separately. For each, support adult and child rates, a description, availability, an advance-request indicator, an image and active status. Rates may differ by guesthouse. Edit meal prices only on that guesthouse’s central pricing screen. Display any advance arrangements required and exclude meals from the automatic accommodation charge.

<a name="fr-service-004"></a>

### FR-SERVICE-004 — Free games and recreation

**Priority:** P0

Initially list at least badminton and table tennis as free. Staff can add images, descriptions and further games. Hide inactive games from the public site.
