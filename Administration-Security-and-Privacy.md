# Adminisztráció, biztonság és adatvédelem

## 13. Adminisztrációs követelmények

<a name="fr-admin-001"></a>
### FR-ADMIN-001 – Adminisztrátori hitelesítés

Prioritás: P0

Az adminfelület csak hitelesített adminisztrátor számára érhető el.

#### Elfogadási feltételek

- Bejelentkezés e-mail-címmel és jelszóval történik.
- Hibás adatok esetén általános hibaüzenet jelenik meg.
- A jelszó nem kerül egyszerű szövegként tárolásra.
- Kijelentkezés után a védett oldalak nem érhetők el.
- Jogosulatlan API-kérés HTTP 401 vagy 403 választ kap.

<a name="fr-admin-002"></a>
### FR-ADMIN-002 – Teljes tartalomkezelési jogosultság

Prioritás: P0

Minden adminisztrátor módosíthatja:

| Tartalomtípus |
| --- |
| Mindkét panzió |
| Panzióleírások |
| Panziótörténetek |
| Képek és galériák |
| Szobatípusok |
| Aktuális árak |
| Szolgáltatások |
| Szolgáltatások díjmentes vagy fizetős besorolása |
| Foglalási kérelmek |
| Csillagtúrák |
| Programpontok |
| Tevékenységek |
| Címkék |
| Alternatív programok |
| Fordítások |

#### Elfogadási feltételek

- Nincs panziónkénti adminisztrátori korlátozás.
- Nincs külön tartalomszerkesztői szerepkör.
- Minden hitelesített admin ugyanazokkal a jogokkal rendelkezik.
- A módosítások perzisztensen adatbázisba kerülnek.

<a name="fr-admin-003"></a>
### FR-ADMIN-003 – Foglalási kérelmek kezelése

Prioritás: P0

Az adminisztrátor megtekintheti és kezelheti a foglalási kérelmeket.

#### Elfogadási feltételek

- A foglalások listázhatók.
- Szűrés nélkül a lista minden, az adminisztrátor számára elérhető panzió foglalását mutatja.
- A foglalások panzió és állapot szerint szűrhetők.
- A foglalás részletes adatai megnyithatók.
- Az adminisztrátor állapotot módosíthat, és az értesítő e-mailből érkező védett hivatkozásról közvetlenül megnyithatja az adott foglalást.
- Az adminisztrátor belső megjegyzést adhat hozzá.
- A belső megjegyzést a vendég nem látja.

## 15. Biztonsági követelmények

<a name="nfr-sec-001"></a>
### NFR-SEC-001 – Foglalási rate limit

Prioritás: P0

A publikus foglalási endpointot korlátozni kell.

#### Kezdeti limitek

| Korlát | Érték |
| --- | --- |
| IP-címenként | 5 kérés / 10 perc |
| E-mail-címenként | 3 kérés / óra |
| IP-címenként naponta | 20 kérés |

#### Elfogadási feltételek

- Limit elérésekor HTTP 429 válasz érkezik.
- A válasz tartalmazhat Retry-After fejlécet.
- A rate limit nem csak frontendoldalon működik.
- A limitet nem lehet egyszerű cookie-törléssel megkerülni.

<a name="nfr-sec-002"></a>
### NFR-SEC-002 – Botvédelem

Prioritás: P1

A foglalási űrlapot Cloudflare Turnstile, hCaptcha vagy hasonló botvédelemmel kell ellátni.

#### Elfogadási feltételek

- A botvédelmi token szerveroldalon kerül ellenőrzésre.
- Érvénytelen token esetén a foglalás nem jön létre.
- A token egyszer használható.
- A backend nem bízik meg kizárólag a frontend eredményében.

<a name="nfr-sec-003"></a>
### NFR-SEC-003 – Inputvalidáció

Prioritás: P0

Minden felhasználói adatot frontend- és backendoldalon is validálni kell.

#### Elfogadási feltételek

- Maximális mezőhosszak vannak meghatározva.
- Hibás e-mail-cím nem fogadható el.
- Érvénytelen dátumtartomány nem fogadható el.
- Negatív vendég- vagy szobaszám nem fogadható el.
- Nem létező panzió vagy szobatípus nem fogadható el.
- A szabad szöveg HTML-ként nem renderelhető.

<a name="nfr-sec-004"></a>
### NFR-SEC-004 – Admin login védelme

Prioritás: P0

Az adminisztrátori belépési kísérleteket korlátozni kell.

#### Elfogadási feltételek

- IP-címenkénti korlát alkalmazandó.
- Admin e-mail-címenkénti korlát alkalmazandó.
- Nem létező e-mail és hibás jelszó esetén azonos hibaüzenet jelenik meg.
- A jelszavak Argon2id vagy bcrypt használatával tárolandók.

## 16. Adatvédelmi követelmények

<a name="nfr-priv-001"></a>
### NFR-PRIV-001 – Személyes adatok kezelése

Prioritás: P0

A rendszer személyes adatként kezeli:

- a vendég nevét;
- e-mail-címét;
- telefonszámát;
- utazási dátumait;
- foglalási megjegyzését.

#### Elfogadási feltételek

- A teljes foglalási request nem kerül alkalmazáslogba.
- Az e-mail-cím logban maszkolva jelenik meg.
- A foglaláskezelési token nem kerül logba.
- A localStorage nem tartalmaz foglalási vagy személyes adatot.
- A kedvencek kizárólag túraazonosítókat tartalmaznak.
