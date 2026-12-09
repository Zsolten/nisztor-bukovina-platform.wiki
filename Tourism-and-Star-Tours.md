# Self-drive day trips and attractions

## 10. Scope

<a name="fr-tour-001"></a>

### FR-TOUR-001 — Independent self-drive itineraries

**Priority:** P0

Day trips have their own public navigation entry. They are available to guests of either property and to visitors without a booking. A tour requires no guesthouse identifier. Active tourism content can be viewed independently of the booking process.

This release covers driving routes and driving times only. Walking tours, walking route profiles, GPX import and visitor-built routes are outside scope.

## 11. Terminology

| Term | Meaning |
| --- | --- |
| Attraction | An independently visitable point of interest with coordinates, an icon, a thumbnail and a description. |
| Day trip (star tour) | A driving itinerary made up of attractions in a defined order. |
| Tour stop | An attraction with an assigned position in a particular itinerary. |
| Suggested detour | An optional attraction linked to a tour. |
| Route segment | The actual road between two consecutive tour stops. |
| Road note | Driving advice for a specific segment, such as a warning about loose stones or wet conditions. |
| Distance matrix | Stored driving distances in kilometres and travel times for ordered pairs of attractions. |

## 12. Tour details

<a name="fr-tour-002"></a>

### FR-TOUR-002 — Public tour page

**Priority:** P0

Each tour has a name, slug, short and full descriptions, cover image, additional images, tags, map colour and active status. Calculate total driving distance and time from stored route segments. Recalculate both when stops or segments change.

Show active tours on the public map and list. Hide inactive tours. Each tour has a direct URL and an image layout suitable for mobile. Authenticated administrators can edit tour details.

## 13. Attractions

<a name="fr-tour-003"></a>

### FR-TOUR-003 — Attraction catalogue

**Priority:** P0

An attraction can belong to several tours. Each active attraction has a name, slug, category, category-specific map icon, coordinates, thumbnail, one- or two-sentence introduction, full description, images, admission information, practical advice and active status.

Admission information is an editable rich-text field. A template gives entries a consistent appearance while allowing any wording. There is no separate seasonal, age-based or formula-based admission price model.

- Show each active attraction with its category icon. The map preview shows its thumbnail and short description.
- The detail view shows formatted content, images, admission information, practical advice and the active tours that visit the attraction.
- Staff can create, edit, activate and deactivate attractions.

## 14. Map interactions

<a name="fr-tour-004"></a>

### FR-TOUR-004 — Map and detail views

**Priority:** P0

Display active attractions alongside active tour routes, each in its own colour.

| Visitor action | Detail view |
| --- | --- |
| Select an attraction marker, including one on the selected route | Open the attraction with its thumbnail, introduction, category, admission details, practical advice and related tours. |
| Select the route line | Open the tour with its name, images, description, stops, total distance, driving time and road notes. |

Provide a clear way back to the map from either view. The adjacent list and the map use the same active records. The map, panels and detail pages must work on mobile.

## 15. Driving distance matrix and route segments

<a name="fr-tour-005"></a>

### FR-TOUR-005 — Stored driving distances and times

**Priority:** P0

When staff create an attraction or change its coordinates, retrieve driving distances and times between it and the other active attractions. Recalculate only affected pairs. Store values by direction because A → B and B → A may differ. Persist the calculation time, source and error status alongside the results.

When staff assemble a tour, fill in distances and times from the stored matrix and consecutive segments. Staff do not enter these figures manually. The values survive reloads. Show missing or failed calculations to administrators and prevent publication if segment data is missing or invalid. Public maps and tour pages use stored results without calling an external routing or distance service.

<a name="fr-tour-008"></a>

### FR-TOUR-008 — Ordered stops, detours and road geometry

**Priority:** P0

Staff can select attractions, reorder the main stops and mark optional detours. Compute tour totals from the sequence of main stops. Store the actual road geometry between consecutive main stops and draw it on the map. Show suggested detours separately with their additional distance and driving time calculated from the matrix. Visitor-built itineraries are planned for a later release.

## 16. Road notes

<a name="fr-tour-006"></a>

### FR-TOUR-006 — Driving advice for a specific segment

**Priority:** P0

Staff can create, edit and delete a note on an identified tour segment. Each note has a title, rich text and a severity level (information, caution or extra caution). Examples include a rocky road, a narrow winding road or a warning to take extra care in rain. Advice about the destination itself belongs in the attraction’s practical information.

Display the note against the relevant segment on the map and tour detail page. Distinguish severity levels with both text and visual cues.

## 17. Editorial content

<a name="fr-tour-007"></a>

### FR-TOUR-007 — Rich-text editing

**Priority:** P0

Staff can edit tour descriptions, full attraction descriptions, admission details, practical advice and road notes. Support paragraphs, headings, subheadings, bold text, lists and links. Apply consistent styling in the editor and across public views.

Disallow raw HTML, CSS and JavaScript input or execution. Public rendering must never execute pasted code. Manage editorial content separately for Hungarian, Romanian and English. Hungarian is required and supplies the fallback for missing Romanian or English translations. System interface labels and validation messages are outside the editor’s scope.

## 18. Favourites in the browser

<a name="fr-fav-001"></a>

### FR-FAV-001 — Save a favourite

**Priority:** P0

Visitors can toggle a favourite with one click on either the tour card or the detail page, without signing in. Store favourites only in browser `localStorage` under `favoriteStarTours`. Each entry contains only the tour ID and the time it was added.

Favourites must survive reloads and browser restarts. Prevent duplicates. If the stored JSON is invalid or corrupt, start with an empty list without raising an error. Favourites contain no personal data and are neither stored in the database nor synced across devices.

<a name="fr-fav-002"></a>

### FR-FAV-002 — View and remove favourites

**Priority:** P0

A dedicated page lists the currently active tours matching the stored IDs. Visitors can open a tour there and remove it from either the favourites page or the tour page. Removal immediately updates the interface and `localStorage`. Provide a clear empty state. Missing or inactive IDs must not cause errors, and stale entries can be removed.

<a name="fr-fav-003"></a>

### FR-FAV-003 — Clear all favourites

**Priority:** P1

After confirmation, visitors can clear all favourites in one action. Clear only the `favoriteStarTours` key.

## 19. Later work

- Walking tours and walking route profiles
- GPX import
- Visitor-built itineraries
- Live distance or routing API calls per visitor request
- Server-side favourites or cross-device sync
- Automatic recalculation of the full route for alternative stops
