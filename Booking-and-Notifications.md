# Foglalás, fizetés és értesítések

## 7. Foglalási követelmények

<a name="fr-book-001"></a>
### FR-BOOK-001 – Panzió kiválasztása

Prioritás: P0

A foglalási kérelemben kötelező kiválasztani a két panzió egyikét.

#### Elfogadási feltételek

- Foglalás nem küldhető el panzió nélkül.
- A kiválasztott panzió azonosítója bekerül a foglalási kérelembe.
- A megjelenített árak a kiválasztott panzióhoz tartoznak.
- A kiválasztott panzióhoz tartozó szobatípusok jelennek meg.

<a name="fr-book-002"></a>
### FR-BOOK-002 – Foglalási időszak

Prioritás: P0

A látogató érkezési és távozási dátumot ad meg.

#### Elfogadási feltételek

- Múltbeli dátum nem választható.
- A távozási dátum későbbi az érkezésnél.
- A rendszer automatikusan kiszámítja az éjszakák számát.
- Hibás dátumtartomány esetén nem jelenik meg végleges kalkuláció.
- A backend ismételten validálja a dátumokat.

<a name="fr-book-003"></a>
### FR-BOOK-003 – Foglalási kapcsolattartási adatok

Prioritás: P0

A foglalási kérelemnek az alábbi kapcsolattartási adatokat kell tartalmaznia. Az e-mail-cím a visszaigazolás és a biztonságos kezelési link elküldésére szolgál:

| Mező | Kötelező |
| --- | --- |
| Kapcsolattartó neve | Igen |
| E-mail-cím | Igen |
| Telefonszám | Igen |
| Preferált nyelv | Igen |
| Megjegyzés | Nem |

#### Elfogadási feltételek

- Az e-mail-cím formátuma validált.
- A telefonszám formátuma validált.
- A név és megjegyzés maximális hossza korlátozott.
- A megjegyzés biztonságosan jelenik meg az adminfelületen.
- A backend minden mezőt szerveroldalon is validál.

<a name="fr-book-004"></a>
### FR-BOOK-004 – Foglalási kérelem, nem azonnali foglalás

Prioritás: P0

A weboldalon beküldött adat foglalási kérelemnek minősül, nem automatikusan visszaigazolt foglalásnak.

#### Elfogadási feltételek

- A foglalási oldalon egyértelmű tájékoztatás jelenik meg arról, hogy a beküldés foglalási kérés, nem végleges foglalás.
- A sikeresen elmentett kérés azonnal RECEIVED állapotot és egyedi foglalási hivatkozási számot kap.
- A látogató e-mailes visszaigazolást kap a kérés adataival és a kezelési linkkel; az e-mail sikertelensége nem vonja vissza a már elmentett kérést.
- A kapacitás és a konkrét szobakiosztás utólagos ellenőrzést igényel; a véglegesítéshez adminisztrátori visszaigazolás szükséges.

<a name="fr-book-005"></a>
### FR-BOOK-005 – Foglalási állapotok

Prioritás: P0

A foglalási kérelem a következő állapotokat használja. Az e-mail kézbesítésének állapota nem része a foglalási állapotfolyamatnak:

| Állapot | Jelentés |
| --- | --- |
| RECEIVED | Sikeresen beérkezett foglalási kérés |
| UNDER_REVIEW | Adminisztrátori ellenőrzés alatt |
| CONFIRMED | Elfogadott |
| REJECTED | Elutasított |
| CANCELLED | Törölt |

#### Elfogadási feltételek

- Új foglalási kérés kezdeti állapota RECEIVED.
- Az e-mailes visszaigazolás sikertelensége nem akadályozza a foglalási kérés létrejöttét.
- Az adminisztrátor módosíthatja az ellenőrzési és döntési állapotokat; a vendég a kezelési linken keresztül lemondhatja saját kérését.
- Minden állapotváltozás időpontja és kezdeményezője naplózható.
- Érvénytelen állapotátmenet nem hajtható végre.

<a name="fr-book-006"></a>
### FR-BOOK-006 – Csoportos foglalás

Prioritás: P0

A normál online foglalási folyamat kizárólag 20 fő alatti foglalásokhoz használható.

A 20 főbe minden életkori kategória beleszámít.

#### Elfogadási feltételek

- 19 fő esetén a foglalási folyamat folytatható.
- 20 vagy több fő esetén a foglalás nem küldhető el.
- A rendszer megjeleníti a telefonos kapcsolatfelvételi lehetőséget.
- A látogató egyértelmű csoportos foglalási tájékoztatást kap.
- A backend is visszautasítja a 20 vagy több főre küldött normál foglalást.

<a name="fr-book-007"></a>
### FR-BOOK-007 – Vendégoldali kezelési link

Prioritás: P0

A vendég regisztráció és bejelentkezés nélkül, a visszaigazoló e-mailben kapott biztonságos kezelési linken keresztül megtekintheti és kezelheti saját foglalási kérését.

#### Elfogadási feltételek

- A visszaigazoló e-mail tartalmazza a foglalási hivatkozási számot és a kezelési linket.
- A link véletlenszerű, nem kitalálható tokent tartalmaz.
- A token kizárólag egy foglalási kéréshez biztosít hozzáférést.
- A token nyers értéke nem kerül az adatbázisba vagy az alkalmazáslogba.
- Érvénytelen vagy lejárt tokennel a foglalási adatok nem érhetők el.
- A kezelési oldalon kizárólag az adott foglalási kérés adatai jelennek meg.

<a name="fr-book-008"></a>
### FR-BOOK-008 – Foglalási kérés módosítása

Prioritás: P0

A vendég a kezelési linken keresztül módosíthatja a még el nem fogadott foglalási kérését.

#### Elfogadási feltételek

- Csak RECEIVED vagy UNDER_REVIEW állapotú kérés módosítható.
- A módosított dátumok, vendéglétszám, panzió, szobatípus és kapcsolattartási adatok ismételten validálásra kerülnek.
- A 20 fős korlátozás módosításkor is érvényes.
- Az árkalkuláció a módosított adatok alapján újraszámolódik.
- A módosított kérés állapota RECEIVED lesz.
- A módosítás időpontja naplózásra kerül, és a vendég valamint az adminisztrátor értesítő e-mailt kap.
- CONFIRMED, REJECTED vagy CANCELLED állapotú kérés közvetlenül nem módosítható.

<a name="fr-book-009"></a>
### FR-BOOK-009 – Foglalási kérés lemondása

Prioritás: P0

A vendég a kezelési linken keresztül lemondhatja saját foglalási kérését.

#### Elfogadási feltételek

- Lemondás előtt a rendszer külön megerősítést kér.
- RECEIVED vagy UNDER_REVIEW állapotú kérés mondható le a kezelési linken.
- CONFIRMED állapotú kérésnél a kezelési oldal nem kínál önkiszolgáló lemondást, hanem megjeleníti a kiválasztott panzió közvetlen kapcsolattartási adatait.
- Sikeres lemondás után az állapot CANCELLED.
- A lemondás időpontja és kezdeményezője naplózásra kerül.
- A vendég és az adminisztrátor értesítő e-mailt kap.
- Lemondott kérés később nem módosítható.
- Az ismételt lemondási kérés nem hoz létre új állapotváltozást.

## 8. Fizetési követelmények

<a name="fr-pay-001"></a>
### FR-PAY-001 – Helyszíni fizetés

Prioritás: P0

Az MVP-ben minden fizetés a helyszínen történik.

Az elfogadott fizetési módok:

- készpénz;
- bankkártya.

#### Elfogadási feltételek

- A foglalási oldalon nincs online fizetési lehetőség.
- A látogató elore latja a weboldalon, hogy a fizetés a helyszínen történik.
- Az árösszesítő nem kér bankkártyaadatokat.
- A rendszer nem tárol fizetési kártyaadatokat.

<a name="fr-pay-002"></a>
### FR-PAY-002 – Jövőbeli online fizetés támogatása

Prioritás: P2

A rendszer architektúráját úgy kell kialakítani, hogy később online fizetés hozzáadható legyen.

A jövőbeli bővítés tartalmazhat:

- előlegfizetést;
- teljes összegű fizetést;
- fizetési státuszt;
- tranzakcióazonosítót;
- visszatérítést.

Ez a követelmény az MVP-ben nem igényel felhasználói felületet vagy fizetési szolgáltató integrációt.

## 14. E-mail-értesítési követelmények

<a name="fr-email-001"></a>
### FR-EMAIL-001 – Foglalási kérés visszaigazolása és kezelési link

Prioritás: P0

A foglalási kérelem sikeres mentése után a rendszer a vendég preferált nyelvén visszaigazoló e-mailt küld a látogatónak. Az e-mail értesítés, nem e-mail-cím-ellenőrzés. A levél elkülönített, hitelesített rendszerfeladóról érkezik; a vendég válaszai a kiválasztott panzió nyilvános kapcsolati címére kerülnek.

#### Elfogadási feltételek

- A foglalási kérés kezdeti állapota RECEIVED.
- Az e-mail egyértelműen jelzi, hogy a kérés még nem visszaigazolt foglalás.
- Az e-mail tartalmazza a foglalási hivatkozási számot és a foglalási kérés összefoglalóját.
- Az e-mail biztonságos kezelési linket tartalmaz a módosításhoz és lemondáshoz.
- A levél feladója nem a panzió napi használatú kapcsolati postafiókja, hanem konfigurált tranzakciós rendszerfeladó.
- A `Reply-To` cím a kiválasztott panzió nyilvános kapcsolati e-mail-címe.
- Lejárt vagy visszavont kezelési token nem használható.
- A kézbesítési hiba nem törli és nem módosítja a foglalási kérés üzleti állapotát.
- A token teljes értéke nem kerül alkalmazáslogba.

<a name="fr-email-002"></a>
### FR-EMAIL-002 – Panziónkénti adminértesítés és e-mailes kezelési belépési pont

Prioritás: P0

Minden sikeresen beérkezett foglalási kérésről a kiválasztott panzióhoz beállított értesítési címzettek kapnak e-mailt. Az értesítő e-mail az adminisztráció e-mailes belépési pontja: a kezelő ebből megnyithatja a megfelelő foglalást és elindíthatja a szükséges műveletet a védett adminfelületen.

#### Elfogadási feltételek

- A RECEIVED állapotú kérés adminértesítést generál.
- Minden panzióhoz külön egy vagy több foglalási értesítési e-mail-cím állítható be.
- Ugyanaz az értesítési e-mail-cím mindkét panziónál megadható; a rendszer erre nem alkalmaz egyediségi korlátozást.
- A foglalási értesítési e-mail-cím elkülönül a panzió nyilvánosan megjelenő kapcsolati e-mail-címétől.
- Az értesítés tartalmazza a foglalási hivatkozási számot, a panzió nevét, a tartózkodás időszakát, a vendégek számát és az admin részletező oldalának hivatkozását.
- Az értesítésből indítható elfogadás, elutasítás, módosítási ajánlat és vendégüzenet írása, de egyetlen e-mailes hivatkozás sem módosíthat foglalási állapotot HTTP GET kérésre.
- A hivatkozások védett adminfelületre vezetnek. Bejelentkezés után az adminisztrátor a megfelelő foglaláshoz és a megkezdett művelethez tér vissza.
- Vendégoldali módosítás vagy lemondás esetén az adminisztrátor új értesítést kap.
- Sikertelen e-mail-küldés nem törli a foglalási kérelmet.

<a name="fr-email-003"></a>
### FR-EMAIL-003 – Vendégértesítések és adminisztrátori üzenetek

Prioritás: P1

Az adminisztrátor a foglalás adatlapjáról személyes üzenetet küldhet a vendégnek, illetve a rendszer értesíti a vendéget minden, számára releváns adminisztrátori döntésről.

#### Elfogadási feltételek

- CONFIRMED vagy REJECTED állapotváltozáskor a vendég a preferált nyelvén értesítést kap.
- Módosítási ajánlat és szabad szöveges vendégüzenet az adminfelületről indítható, és a foglalási hivatkozási számot tartalmazza.
- Az elküldött automatikus és adminisztrátori üzenetek, kézbesítési állapotuk, valamint a sikertelen küldési próbálkozások megjelennek a foglalás adminisztrátori előzményeiben.
- Az adminisztrátori belső megjegyzések sem e-mailben, sem a vendégnek látható előzményekben nem jelennek meg.
- Az e-mail-küldési hiba nem vonja vissza a már sikeresen rögzített foglalási állapotváltozást vagy adminisztrátori üzenetet.
- Az MVP-ben a vendég e-mailes válasza a kiválasztott panzió kapcsolati postafiókjába érkezik; a bejövő levelek automatikus feldolgozása vagy admin-előzménybe importálása nem része ennek a követelménynek.
