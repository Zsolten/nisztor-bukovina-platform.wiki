# Csillagtúrák és turisztikai tartalom

## 10. Csillagtúra-követelmények

<a name="fr-tour-001"></a>
### FR-TOUR-001 – Önálló csillagtúra-modul

Prioritás: P0

A csillagtúrák a weboldal önálló tartalmi részét képezik.

A túrák nincsenek panzióhoz rendelve.

A két panzió azonos településen és egymáshoz közel található, ezért a rendszernek nem kell külön kezelnie, hogy egy túra melyik panzióból indul.

#### Elfogadási feltételek

- A csillagtúrák külön menüpontban érhetők el.
- A túra adatmodellje nem tartalmaz kötelező panzióazonosítót.
- A túrák mindkét panzió vendégei számára elérhetők.
- A túrák megtekintése nem függ foglalástól.

<a name="fr-tour-002"></a>
### FR-TOUR-002 – Csillagtúra-adatlap

Prioritás: P0

A rendszer körülbelül tíz előre megtervezett csillagtúrát kezel.

Minden csillagtúra tartalmazza:

| Mező |
| --- |
| Név |
| Slug |
| Rövid leírás |
| Részletes leírás |
| Fő kép |
| További képek |
| Ajánlott indulási idő |
| Várható visszaérkezési idő |
| Becsült teljes időtartam |
| Becsült utazási idő |
| Nehézségi szint |
| Címkék |
| Aktív állapot |

#### Elfogadási feltételek

- Az aktív túrák megjelennek a túralistán.
- Az inaktív túrák nem jelennek meg publikus felületen.
- A túra részletes oldala közvetlen URL-ről elérhető.
- A túra képei mobilon is megfelelően jelennek meg.
- Az adminisztrátor módosíthatja a túra adatait.

<a name="fr-tour-003"></a>
### FR-TOUR-003 – Túrapontok idővonala

Prioritás: P0

Egy csillagtúra több, sorrendbe rendezett programpontból áll.

Minden programpont tartalmazza:

| Mező |
| --- |
| Tevékenység neve |
| Rövid leírás |
| Részletes leírás |
| Helyszín |
| Érkezési idő |
| Kezdési idő |
| Befejezési idő |
| Látogatási idő |
| Utazási idő |
| Opcionális távolság |
| Képek |
| Címkék |
| Gyakorlati információk |
| Cserélhető állapot |

#### Elfogadási feltételek

- A programpontok időrendi sorrendben jelennek meg.
- Az utazási és látogatási idő elkülönül.
- A programpont részletes leírása megnyitható.
- A leírás mobiltelefonon olvasható.
- Az adminisztrátor módosíthatja a programpontok sorrendjét.

<a name="fr-tour-004"></a>
### FR-TOUR-004 – Tevékenységcímkék

Prioritás: P0

A túrákhoz és programpontokhoz több címke rendelhető.

A kezdeti címkészlet tartalmazhatja:

| Kategória | Példák |
| --- | --- |
| Program típusa | természeti, városnézés, kulturális, történelmi |
| Környezet | beltéri, szabadtéri |
| Aktivitás | könnyű, közepes, aktív |
| Célcsoport | családbarát, gyermekbarát |
| Egyéb | gasztronómiai, vallási, rossz időben is látogatható |

#### Elfogadási feltételek

- Egy túrához több címke tartozhat.
- Egy programpontnak több címkéje lehet.
- A címkék a publikus oldalon láthatók.
- Az adminisztrátor új címkét hozhat létre.
- Az adminisztrátor meglévő címkét rendelhet túrához vagy tevékenységhez.

<a name="fr-tour-005"></a>
### FR-TOUR-005 – Programpont részletes leírása

Prioritás: P0

A látogató a túra során bármikor megnyithatja egy programpont részletes leírását.

A részletes leírás tartalmazhatja:

- a hely történetét;
- kulturális vagy természeti jelentőségét;
- fontos látnivalóit;
- látogatási tanácsokat;
- nyitvatartást;
- megközelítési információkat;
- parkolási információkat;
- várható költségeket;
- szükséges felszerelést.

#### Elfogadási feltételek

- A leírás külön oldalon vagy lenyitható nézetben megnyitható.
- A leírás mobilon olvasható.
- A látogató vissza tud térni a teljes túra idővonalához.
- A tartalom három támogatott nyelven megadható.

## 11. Kedvenc túrák localStorage használatával

<a name="fr-fav-001"></a>
### FR-FAV-001 – Túra kedvencként jelölése

Prioritás: P0

A látogató bejelentkezés nélkül kedvencként jelölhet meg egy csillagtúrát.

A kedvenc állapotot a böngésző localStorage tárhelyén kell tárolni.

#### Elfogadási feltételek

- Minden túrakártyán vagy túraoldalon megjelenik egy kedvenc ikon.
- A látogató egy kattintással hozzáadhatja a túrát a kedvencekhez.
- A kedvenc ikon állapota azonnal megváltozik.
- Ugyanaz a túra nem tárolható többször.
- A művelethez nincs szükség felhasználói fiókra.

<a name="fr-fav-002"></a>
### FR-FAV-002 – Kedvencek tárolási formátuma

Prioritás: P0

A kedvenc túrákat a frontendnek JSON-formátumban kell tárolnia a localStorage tárhelyen.

#### Tárolási kulcs

```text
favoriteStarTours
```

#### Ajánlott tárolási struktúra

```text
[
  {
    "tourId": "tour-identifier",
    "addedAt": "2026-07-31T09:00:00Z"
  }
]
```

#### Elfogadási feltételek

- Az adat JSON-formátumban kerül tárolásra.
- Az alkalmazás hibás vagy sérült adat esetén nem omlik össze.
- Hibás tárolt adat esetén a rendszer üres kedvenclistával indul.
- A tárolási kulcs egyetlen, dokumentált konstansból származik.
- A túra teljes tartalma nem kerül a localStorage-ba, csak az azonosító és szükséges metaadat.

<a name="fr-fav-003"></a>
### FR-FAV-003 – Kedvencek tartóssága

Prioritás: P0

A kedvenc túráknak az oldal frissítése és a böngésző újraindítása után is meg kell maradniuk.

#### Elfogadási feltételek

- Oldalfrissítés után a kedvenc állapot megmarad.
- A böngészőfül bezárása után a kedvencek nem vesznek el.
- A böngésző újranyitása után a kedvencek betöltődnek.
- Másik böngészőben vagy eszközön a kedvencek nem szinkronizálódnak.
- A böngészőadatok törlése eltávolíthatja a kedvenceket.

<a name="fr-fav-004"></a>
### FR-FAV-004 – Kedvenc eltávolítása

Prioritás: P0

A látogató eltávolíthat egy korábban kedvencnek jelölt túrát.

#### Elfogadási feltételek

- A kedvenc ikon ismételt megnyomása eltávolítja a túrát.
- Az eltávolított túra törlődik a localStorage-ból.
- A felület azonnal frissül.
- A többi kedvenc túra változatlan marad.

<a name="fr-fav-005"></a>
### FR-FAV-005 – Kedvenc túrák oldala

Prioritás: P0

A rendszernek külön oldalt kell biztosítania a kedvencnek jelölt túrák megtekintésére.

#### Elfogadási feltételek

- A kedvencek oldal minden tárolt túrát megjelenít.
- A kedvenc túra megnyitható.
- A túra eltávolítható a kedvencek oldalról.
- Üres lista esetén tájékoztató üzenet jelenik meg.
- Nem létező vagy inaktív túraazonosító esetén a rendszer nem omlik össze.
- Az érvénytelen kedvenc bejegyzés eltávolítható a tárolóból.

<a name="fr-fav-006"></a>
### FR-FAV-006 – Kedvencek törlése

Prioritás: P1

A látogató egy művelettel törölheti a teljes kedvenclistát.

#### Elfogadási feltételek

- A törlés előtt megerősítés kérhető.
- A megerősítés után a favoriteStarTours kulcs törlődik vagy üres listára változik.
- A felület azonnal üres állapotot jelenít meg.
- A művelet nem töröl más localStorage adatot.

<a name="fr-fav-007"></a>
### FR-FAV-007 – Kedvencek technikai korlátai

Prioritás: P0

A rendszernek egyértelműen kezelnie kell a localStorage használatából eredő korlátokat.

#### Követelmények

- A kedvencek nem minősülnek felhasználói fiókhoz kötött adatnak.
- A kedvencek nem kerülnek backend-adatbázisba.
- A kedvencek nem szinkronizálódnak több eszköz között.
- Privát böngészési módban a tartósság nem garantált.
- Böngészőadatok törlése esetén a lista elveszhet.
- A localStorage-ban érzékeny vagy személyes adat nem tárolható.

## 12. Alternatív programpontok

<a name="fr-alt-001"></a>
### FR-ALT-001 – Alternatív programpontok előkészítése

Prioritás: P2

Egy túrapont megjelölhető cserélhetőként, és alternatív tevékenységek rendelhetők hozzá.

Az MVP-ben nem kötelező az idővonal automatikus újraszámítása.

#### Elfogadási feltételek

- Egy programpont cserélhetőnek jelölhető.
- Több alternatív tevékenység rendelhető hozzá.
- Az alternatívák adminisztrációs felületen kezelhetők.
- A teljes automatikus útvonal-újraszámítás külön későbbi fejlesztési feladatként kezelhető.
