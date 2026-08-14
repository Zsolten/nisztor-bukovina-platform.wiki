# Panziók, szobatípusok, szolgáltatások és árazás

## 4. Panzióbemutatási követelmények

<a name="fr-gh-001"></a>
### FR-GH-001 – Két panzió megjelenítése

Prioritás: P0

A rendszernek két külön panzió adatait kell kezelnie és megjelenítenie.

Minden panzióhoz külön tartalom, képgaléria, szobatípus, szolgáltatás, árlista és kapcsolattartási információ tartozhat.

#### Elfogadási feltételek

- A publikus oldalon mindkét panzió megjelenik.
- A látogató meg tudja nyitni mindkét panzió részletes oldalát.
- A két panzió adatai egymástól függetlenül módosíthatók.
- Egy panzió inaktívvá tehető anélkül, hogy az adatait törölni kellene.

<a name="fr-gh-002"></a>
### FR-GH-002 – Panzió részletes bemutatása

Prioritás: P0

A panzió részletes oldalának tartalmaznia kell:

- a panzió nevét;
- rövid és részletes bemutatását;
- eredet- vagy családtörténetét;
- kapcsolattartási adatait;
- címét;
- fő képét;
- képgalériáját;
- szobatípusait;
- szolgáltatásait;
- nyilvános árlistáját;
- foglalási kérelem indítására szolgáló lehetőséget.

#### Elfogadási feltételek

- Minden panzióhoz megjelenik legalább egy kép.
- A bemutatkozó tartalom mobilon és asztali nézetben is olvasható.
- A foglalási oldal a kiválasztott panzió adataival nyílik meg.
- Az adminisztrátori módosítások megjelennek a publikus felületen.

<a name="fr-gh-003"></a>
### FR-GH-003 – Többnyelvű panziótartalom

Prioritás: P0

A panziók publikus tartalmainak magyar, román és angol nyelven kell megadhatónak lenniük.

A fordítható mezők közé tartozik:

- név;
- rövid leírás;
- részletes leírás;
- történet;
- szolgáltatásleírás;
- szobatípus-leírás.

#### Elfogadási feltételek

- A látogató nyelvet válthat.
- A kiválasztott nyelv oldalváltáskor megmarad.
- Hiányzó fordítás esetén a rendszer előre meghatározott alapnyelvet használ.
- Az adminisztrátor nyelvenként külön szerkesztheti a tartalmakat.

## 5. Szobatípus-követelmények

<a name="fr-room-001"></a>
### FR-ROOM-001 – Szobatípus-alapú működés

Prioritás: P0

A rendszer nem kezel egyedileg foglalható fizikai szobákat vagy szobaszámokat.

A rendszer az alábbi szobatípusokat kezeli:

- egyágyas;
- kétágyas;
- háromágyas;
- négyágyas.

A szobatípusok panziónként eltérhetnek.

#### Elfogadási feltételek

- A látogató nem választhat konkrét szobaszámot.
- A látogató szobatípust és darabszámot választhat.
- A konkrét szobák elosztását nem végzi el automatikusan a rendszer.
- A szobakiosztás utólagos személyes egyeztetéssel történik.

<a name="fr-room-002"></a>
### FR-ROOM-002 – Szobatípus adatainak kezelése

Prioritás: P0

Minden szobatípusnak az alábbi adatokat kell tartalmaznia:

| Mező | Kötelező |
| --- | --- |
| Név | Igen |
| Férőhely | Igen |
| Rövid leírás | Igen |
| Részletes leírás | Nem |
| Képek | Nem |
| Felszereltség | Nem |
| Aktív állapot | Igen |

#### Elfogadási feltételek

- Az adminisztrátor létrehozhat és módosíthat szobatípust.
- Az adminisztrátor panzióhoz rendelheti a szobatípust.
- Az inaktív szobatípus nem jelenik meg a foglalási folyamatban.
- Egy szobatípus férőhelye pozitív egész szám.

<a name="fr-room-003"></a>
### FR-ROOM-003 – Férőhely-ellenőrzés

Prioritás: P0

A rendszernek ki kell számítania a kiválasztott szobatípusok összes férőhelyét.

A foglalási kérelem csak akkor küldhető el, ha a kiválasztott férőhely legalább megegyezik a teljes vendéglétszámmal.

#### Számítás

```text
Teljes férőhely =
    egyágyas szobák száma × 1
  + kétágyas szobák száma × 2
  + háromágyas szobák száma × 3
  + négyágyas szobák száma × 4
```

#### Elfogadási feltételek

- A férőhely számítása a frontendben azonnal frissül.
- A backend ugyanazt a számítást ismételten ellenőrzi.
- Elégtelen férőhely esetén a foglalás nem küldhető el.
- A 0–3 éves gyermekek is beleszámítanak a férőhelyigénybe.

## 6. Vendégkategóriák és árazás

<a name="fr-price-001"></a>
### FR-PRICE-001 – Életkor szerinti vendégkategóriák

Prioritás: P0

A foglalási folyamat három vendégkategóriát kezel.

| Kategória | Árazás |
| --- | --- |
| 0–3 éves gyermek | Ingyenes |
| 3–10 éves gyermek | Gyermekár |
| 10 év feletti vendég | Felnőttár |

#### Elfogadási feltételek

- Mindhárom kategória külön mezőben adható meg.
- A vendégek száma nem lehet negatív.
- Legalább egy fizető vagy nem fizető vendéget meg kell adni.
- A 0–3 éves gyermekek díja nulla.
- A 3–10 éves gyermekek után a gyermekár alkalmazandó.
- A 10 év feletti vendégek után felnőttár alkalmazandó.

<a name="fr-price-002"></a>
### FR-PRICE-002 – Nyilvános árlista

Prioritás: P0

A látogatónak foglalás indítása nélkül is meg kell tudnia tekinteni az aktuális árakat.

Az árlista tartalmazza:

| Árelem | Megjelenítés |
| --- | --- |
| Felnőttár | Személy/éjszaka |
| Gyermekár | 3–10 év, személy/éjszaka |
| 0–3 éves gyermek | Ingyenes |
| Egyágyas felár | Szoba/éjszaka |

#### Elfogadási feltételek

- Az árlista elérhető a foglalási oldal megnyitása előtt.
- Az árak panziónként eltérhetnek.
- A megjelenített árak pénzneme egyértelműen látható.
- Az adminisztrátor az adott panzió aktuális árait egyetlen Árkezelés felületen módosíthatja.
- Az MVP-ben az árakhoz nem tartozik ütemezett vagy szezonális érvényességi időszak.

<a name="fr-price-003"></a>
### FR-PRICE-003 – Egyágyas szoba felára

Prioritás: P0

Az egyágyas szobák használatához külön felár tartozik.

#### Számítás

```text
Egyágyas felár =
egyágyas szobák száma × éjszakák száma × napi felár
```

#### Elfogadási feltételek

- A felár az árösszesítőben külön sorban jelenik meg.
- A felár panziónként módosítható.
- Nulla egyágyas szoba esetén a felár nulla.
- A backend nem fogadja el a kliens által küldött végösszeget ellenőrzés nélkül.

<a name="fr-price-004"></a>
### FR-PRICE-004 – Dinamikus árkalkuláció

Prioritás: P0

A rendszer a foglalási adatok módosításakor automatikusan újraszámítja a várható fizetendő összeget.

A kalkuláció bemenetei:

| Bemenet |
| --- |
| Kiválasztott panzió |
| Érkezési dátum |
| Távozási dátum |
| Éjszakák száma |
| Felnőttek száma |
| 3–10 éves gyermekek száma |
| 0–3 éves gyermekek száma |
| Szobatípusok és darabszámok |
| Egyágyas felár |
| Aktuális árpolitika |

#### Elfogadási feltételek

- Az összeg az adatok változtatásakor frissül.
- A kalkuláció nem igényel oldalfrissítést.
- A számított végösszeg elküldés előtt látható.
- A backend újraszámítja az összeget.
- A backend által számított összeg tekintendő végleges kalkulációnak.

<a name="fr-price-005"></a>
### FR-PRICE-005 – Árlebontás

Prioritás: P0

A foglalás elküldése előtt a rendszernek részletes árlebontást kell megjelenítenie.

#### Kötelező megjelenített elemek

| Árösszetevő |
| --- |
| Felnőttek szállásdíja |
| 3–10 éves gyermekek szállásdíja |
| 0–3 éves gyermekek díja: 0 |
| Egyágyas szobák felára |
| Fizetendő végösszeg |

#### Elfogadási feltételek

- Az árlebontás a foglalás beküldése előtt látható.
- Minden összetevő külön sorban jelenik meg.
- A végösszeg vizuálisan kiemelt.
- A felület jelzi, hogy az összeg előzetes kalkuláció.
- A felület jelzi, hogy a végleges foglalás utólagos visszaigazolást igényel.

## 9. Panziószolgáltatások

<a name="fr-service-001"></a>
### FR-SERVICE-001 – Szolgáltatások kezelése

Prioritás: P0

A szolgáltatások panziónként kezelendők.

Minden szolgáltatás az alábbi adatokat tartalmazhatja:

| Mező |
| --- |
| Név |
| Rövid leírás |
| Részletes leírás |
| Kép vagy ikon |
| Díjmentes vagy fizetős állapot |
| Aktív állapot |

#### Elfogadási feltételek

- Az adminisztrátor szolgáltatást hozhat létre.
- A szolgáltatás egy adott panzióhoz rendelhető.
- A szolgáltatás inaktívvá tehető.
- A publikus oldalon csak aktív szolgáltatások jelennek meg.
- A fizetős szolgáltatás lokalizált „Fizetős” jelöléssel jelenik meg, konkrét ár nélkül.
- A szolgáltatáskatalógusban nem kezelhető ár, áregység vagy szezonális árszabály.

<a name="fr-service-002"></a>
### FR-SERVICE-002 – Fizetős szolgáltatások jelölése

Prioritás: P0

A szolgáltatások panziónként díjmentes vagy fizetős besorolást kaphatnak. A konkrét szolgáltatási árakról a vendég közvetlenül érdeklődik.

#### Elfogadási feltételek

- Ugyanaz a szolgáltatás a két panziónál eltérő díjmentes vagy fizetős besorolást kaphat.
- Az aktív fizetős szolgáltatás a publikus oldalon lokalizált jelöléssel jelenik meg.
- A publikus szolgáltatáslista nem jelenít meg konkrét szolgáltatási árat.
- A szolgáltatáskatalógus nem tartalmaz időszakot, szezonális szabályt vagy áregységet.

<a name="fr-service-003"></a>
### FR-SERVICE-003 – Étkezési szolgáltatások

Prioritás: P0

A rendszernek támogatnia kell a reggeli és vacsora szolgáltatások megjelenítését.

Mindkét szolgáltatásnál kezelhető:

- felnőttár;
- gyermekár;
- leírás;
- elérhetőség;
- előzetes igénylés szükségessége;
- kép;
- aktív állapot.

#### Elfogadási feltételek

- A reggeli és vacsora külön szolgáltatásként jelenhet meg.
- Az árak panziónként eltérhetnek.
- A reggeli és vacsora aktuális árai kizárólag az adott panzió központi Árkezelés felületén módosíthatók.
- A szolgáltatás jelezheti, hogy előzetes egyeztetés szükséges.
- Az étkezési szolgáltatás nem kerül automatikusan a szállásdíjhoz.

<a name="fr-service-004"></a>
### FR-SERVICE-004 – Ingyenes játékok

Prioritás: P0

A rendszernek meg kell jelenítenie a panziók ingyenesen használható játékait és szabadidős eszközeit.

A kezdeti tartalom legalább:

- tollaslabda;
- pingpong.

#### Elfogadási feltételek

- A szolgáltatások ingyenesként vannak megjelölve.
- A szolgáltatáshoz kép és leírás adható.
- Az adminisztrátor további játékokat adhat hozzá.
- Az inaktív játék nem jelenik meg a publikus oldalon.
