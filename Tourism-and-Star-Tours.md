# Csillagtúrák és turisztikai tartalom

## 10. Hatókör és rögzített döntések

<a name="fr-tour-001"></a>
### FR-TOUR-001 - Önálló, autós csillagtúra-modul

Prioritás: P0

A csillagtúrák a weboldal önálló, publikus turisztikai részét képezik. A túrák nem tartoznak egyetlen panzióhoz sem; mindkét panzió vendégei és foglalás nélküli látogatók is elérhetik őket.

Ebben a fejlesztési körben kizárólag **autós** túrák vannak. Gyalogos túra, GPX-import, gyalogos útvonalprofil és vendégoldali saját útvonaltervező nem része a hatókörnek.

#### Elfogadási feltételek

- A csillagtúrák külön menüpontban érhetők el.
- A túra adatmodellje nem tartalmaz kötelező panzióazonosítót.
- Az aktív turisztikai tartalom foglalástól függetlenül megtekinthető.
- A publikus térképen csak autós útvonal és autós menetidő jelenik meg.

## 11. Fogalmak

| Fogalom | Jelentés |
| --- | --- |
| Látnivaló | Önálló, meglátogatható turisztikai pont koordinátával, saját ikonnal, thumbnail-lel és leírással. |
| Csillagtúra | Sorrendbe állított látnivalókból felépülő, autóval bejárható útvonal. |
| Túraállomás | Egy látnivaló a konkrét csillagtúrán belüli sorrenddel. |
| Ajánlott kitérő | Egy túrához kapcsolt, nem kötelező látnivaló. |
| Útvonalszakasz | Két egymást követő túraállomás közötti, tényleges közúti szakasz. |
| Útszakasz-megjegyzés | Egy konkrét útvonalszakasz vezetési figyelmeztetése, például köves út vagy esőben fokozott óvatosság. |
| Távolságmátrix | Adatbázisban tárolt, látnivalópárok közötti, irányított autós km- és menetidő-adat. |

## 12. Csillagtúra-adatlap

<a name="fr-tour-002"></a>
### FR-TOUR-002 - Csillagtúra tartalma és publikus adatlapja

Prioritás: P0

Minden csillagtúra tartalmazza a nevét, slugját, rövid és részletes leírását, fő képét, további képeit, címkéit, saját térképi színét és aktív állapotát. A teljes autós távolság és vezetési idő a tárolt útvonalszakaszokból számolódik, nem kézzel szerkesztett érték.

#### Elfogadási feltételek

- Az aktív túra megjelenik a publikus térképen és listában, az inaktív nem.
- A túra közvetlen URL-ről megnyitható.
- A túra képei mobilon is rendezett módon jelennek meg.
- A túra összes km- és vezetési ideje automatikusan frissül az állomások vagy szakaszok változásakor.
- A hitelesített adminisztrátor módosíthatja a túra adatait.

## 13. Látnivalók

<a name="fr-tour-003"></a>
### FR-TOUR-003 - Látnivaló-katalógus

Prioritás: P0

A látnivaló önálló turisztikai tartalom, ezért több túrához is hozzárendelhető. Minden aktív látnivalóhoz tartozik név, slug, kategória, kategóriához kötött saját térképi ikon, koordináta, thumbnail, rövid 1-2 mondatos leírás, részletes leírás, képek, belépő- és gyakorlati információk, valamint aktív állapot.

A belépő szabadon szerkeszthető, sablonos rich-text mező. Nem készül külön szezon-, korcsoport- vagy képletalapú ármodell. A sablon a megjelenés egységességét segíti, de a szöveg tartalmát nem korlátozza.

#### Elfogadási feltételek

- Minden aktív látnivaló saját, kategória szerinti ikonnal jelenik meg a térképen.
- A térképi rövid nézet thumbnail-t és rövid leírást mutat.
- A részletes nézet megjeleníti a rich-text tartalmat, a képeket, a belépő- és gyakorlati információkat.
- Egy látnivalónál látszik, mely aktív csillagtúrák érintik.
- Az adminisztrátor létrehozhat, szerkeszthet, aktiválhat és inaktiválhat látnivalót.

## 14. Térkép és kattintási viselkedés

<a name="fr-tour-004"></a>
### FR-TOUR-004 - Térképi megjelenítés és részletnézetek

Prioritás: P0

A térkép egyszerre mutatja az aktív látnivalókat és az aktív csillagtúrák saját színű útvonalait.

#### Kötelező kattintási szabály

- **Látnivaló ikonra vagy markerre kattintva** az adott látnivaló részlete nyílik meg: thumbnail, rövid leírás, kategória, belépő- és gyakorlati információk, kapcsolódó túrák.
- **Csillagtúra útvonalára kattintva** maga a csillagtúra részlete nyílik meg: név, képek, leírás, állomások, teljes km/idő és útszakasz-megjegyzések.
- Egy kiválasztott túra vonalán levő marker továbbra is a látnivalót nyitja meg, nem a túrát.

#### Elfogadási feltételek

- A marker és az útvonal kattintása nem keveri össze a két tartalomtípust.
- A kiválasztott tartalomnál egyértelmű visszalépés van a térképhez.
- A térkép melletti lista és a térkép ugyanazokat az aktív adatokat használja.
- A térkép, a panelek és a részletoldalak mobilon használhatók.

## 15. Autós távolságmátrix és útvonalszakaszok

<a name="fr-tour-005"></a>
### FR-TOUR-005 - Tárolt autós távolság- és menetidőadatok

Prioritás: P0

A távolságmátrix **adatbázisban tárolt** adat. Egy új látnivaló létrehozásakor, illetve koordinátájának módosításakor a rendszer lekéri a többi aktív látnivalóhoz tartozó autós távolságot és menetidőt, majd az eredményt perzisztensen eltárolja.

Az irányított értékek külön tárolódnak: `A -> B` és `B -> A` eltérhet. A tárolt eredményhez számítási idő, forrás és hibaállapot is tartozik. A publikus oldal nem hív külső útvonal- vagy távolságszolgáltatást.

Egy túra összeállításakor az admin nem ad meg kézzel km-t vagy vezetési időt: ezeket a rendszer a tárolt mátrixból és az egymást követő szakaszokból tölti ki.

#### Elfogadási feltételek

- Koordináta létrehozása vagy módosítása csak az érintett látnivalópárok számítását indítja el.
- A km és a menetidő adatbázisban marad meg újratöltés után is.
- A mátrix hiánya vagy számítási hibája látható az adminisztrátornak.
- Hiányos vagy hibás szakaszadatú túra nem publikálható.
- A publikus térkép és túraoldal a tárolt adatot használja.

<a name="fr-tour-008"></a>
### FR-TOUR-008 - Túraállomások, kitérők és tényleges útvonalgeometria

Prioritás: P0

Az adminisztrátor látnivalókat választhat ki, sorrendbe rendezhet és opcionális kitérőként jelölhet egy csillagtúrán belül. Két egymást követő fő állomás között tényleges közúti geometria tárolódik, ezért a térképen nem légvonal jelenik meg.

Az ajánlott kitérőhöz a rendszer a tárolt mátrixból számít többlet km- és vezetési időt. A vendégoldali, saját útvonal összeállítása későbbi fejlesztés.

#### Elfogadási feltételek

- A fő állomások sorrendje adminból módosítható.
- A teljes km és idő a fő állomások sorrendjéből számolódik.
- A térképi vonal a tárolt, tényleges közúti szakaszokat használja.
- Az ajánlott kitérő elkülönül a kötelező állomástól, és számolt többlet adatot mutat.

## 16. Útszakasz-megjegyzések

<a name="fr-tour-006"></a>
### FR-TOUR-006 - Vezetési figyelmeztetések egy konkrét szakaszhoz

Prioritás: P0

Az adminisztrátor egy csillagtúra konkrét útvonalszakaszához megjegyzést adhat. A megjegyzés címet, rich-text szöveget és súlyosságot tartalmaz: információ, figyelem vagy fokozott figyelem.

Példák: „Köves út”, „Keskeny szerpentin”, „Esőben fokozott óvatosság”. A látnivaló helyszíni tanácsa nem ide kerül, hanem a látnivaló gyakorlati információi közé.

#### Elfogadási feltételek

- A megjegyzés mindig egy egyértelműen azonosított túra-útszakaszhoz tartozik.
- A térképen és a túra részletén az érintett szakasznál jelenik meg.
- A súlyosság vizuálisan és szövegesen is megkülönböztethető.
- Az adminisztrátor létrehozhat, módosíthat és törölhet megjegyzést.

## 17. Szerkeszthető, egységes tartalom

<a name="fr-tour-007"></a>
### FR-TOUR-007 - Rich-text turisztikai tartalomszerkesztés

Prioritás: P0

Az adminisztrátor rich-text szerkesztőben kezeli a szerkesztői tartalmakat: túraleírás, látnivaló részletes leírása, belépő, gyakorlati információ és útszakasz-megjegyzés. A szerkesztő támogatja a bekezdést, címet, alcímet, félkövért, felsorolást és linket.

A szerkesztő és a publikus megjelenítés egységes dizájnt használ. A nyers HTML, CSS és JavaScript bevitel vagy futtatás nem engedélyezett. A tartalom nyelvenként kezelhető a platform HU/RO/EN és magyar fallback szabálya szerint.

#### Elfogadási feltételek

- A támogatott formázások egyforma módon jelennek meg minden turisztikai nézetben.
- A publikus renderelés nem futtat beillesztett kódot.
- A magyar tartalom kötelező; a hiányzó román/angol tartalom magyarra esik vissza.
- A rendszer-UI szövegek és validációs üzenetek nem válnak szabadon szerkeszthetővé.

## 18. Kedvenc túrák böngészőoldali tárolással

<a name="fr-fav-001"></a>
### FR-FAV-001 - Kedvenc jelölése és tárolása

Prioritás: P0

A látogató fiók és bejelentkezés nélkül jelölhet meg csillagtúrát kedvencként. A kedvencek kizárólag a böngésző `localStorage` tárhelyén, a `favoriteStarTours` kulcs alatt tárolódnak. Egy bejegyzés csak a túraazonosítót és a hozzáadás időpontját tartalmazza.

#### Elfogadási feltételek

- A túrakártyán és a túra részletén egy kattintással kapcsolható a kedvenc állapot.
- A kedvenc állapot oldalfrissítés és a böngésző újraindítása után is megmarad.
- Ugyanaz a túra nem tárolható kétszer.
- Hibás vagy sérült tárolt JSON esetén az alkalmazás üres listával, hiba nélkül indul.
- A kedvencek nem kerülnek adatbázisba, nem szinkronizálódnak más eszközre, és nem tartalmaznak személyes adatot.

<a name="fr-fav-002"></a>
### FR-FAV-002 - Kedvencek oldala és eltávolítás

Prioritás: P0

Külön kedvencek oldal listázza a böngészőben tárolt túraazonosítókhoz tartozó jelenleg aktív túrákat. Innen és a túraoldalról is eltávolítható egy kedvenc.

#### Elfogadási feltételek

- Az üres lista egyértelmű tájékoztatást ad.
- A kedvencek oldalról megnyitható a túra.
- Az eltávolítás azonnal frissíti a felületet és a `localStorage`-t.
- Nem létező vagy inaktív túraazonosító nem okoz hibát, a hibás bejegyzés eltávolítható.

<a name="fr-fav-003"></a>
### FR-FAV-003 - Teljes kedvenclista törlése

Prioritás: P1

A látogató egy megerősített művelettel törölheti valamennyi kedvencét. A művelet kizárólag a `favoriteStarTours` kulcsot érinti.

## 19. Kifejezetten későbbi fejlesztés

- gyalogos túrák és gyalogos útvonalprofilok;
- GPX-import;
- vendégoldali saját útvonal összeállító;
- valós idejű, látogatói kérésenkénti távolság- vagy útvonal-API hívás;
- kedvencek szerveroldali mentése vagy eszközök közötti szinkronja;
- alternatív programpontok automatikus teljes útvonal-újratervezése.
