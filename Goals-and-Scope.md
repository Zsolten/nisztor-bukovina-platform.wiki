# Célok és hatókör

> A részletes megvalósítási szabályokat a kapcsolódó `FR-*` követelmények határozzák meg. Ez az oldal a termékcélt és az MVP-határokat rögzíti.

<a name="goal-010"></a>
## GOAL-010 - Azonnali kérelem-visszaigazolás

A sikeresen elmentett foglalási kérés azonnal `RECEIVED` állapotba kerül. A vendég a saját nyelvén visszaigazoló e-mailt kap, amely egyértelműen jelzi, hogy a kérés még nem elfogadott foglalás. Ezzel egy időben a kiválasztott panzió foglalási értesítési címzettjei is értesülnek az új kérésről; az e-mail kézbesítési hibája egyik esetben sem módosíthatja a már elmentett foglalási kérelmet.

Kapcsolódó követelmény: [FR-BOOK-004](Booking-and-Notifications#fr-book-004), [FR-BOOK-005](Booking-and-Notifications#fr-book-005), [FR-EMAIL-001](Booking-and-Notifications#fr-email-001), [FR-EMAIL-002](Booking-and-Notifications#fr-email-002).

<a name="goal-011"></a>
## GOAL-011 - Bizalomépítő panzióbemutatás

A látogató hiteles, részletes és többnyelvű információból dönthessen: valódi képek, kapcsolattartási adatok, családi vagy panziótörténet, szobák, szolgáltatások és árak.

Kapcsolódó követelmény: [FR-GH-001](Accommodation-and-Pricing#fr-gh-001), [FR-GH-002](Accommodation-and-Pricing#fr-gh-002).

<a name="goal-012"></a>
## GOAL-012 - Egyszerű és hozzáférhető használat

A látogató segítség nélkül találja meg a fontos információkat, és fiók létrehozása nélkül küldhessen foglalási kérelmet asztali és mobilnézetben is.

Kapcsolódó követelmény: [FR-BOOK-001](Booking-and-Notifications#fr-book-001), [FR-BOOK-003](Booking-and-Notifications#fr-book-003).

<a name="goal-013"></a>
## GOAL-013 - Foglalási kérés kezelése fiók nélkül

A vendég a visszaigazoló e-mailben kapott biztonságos kezelési linken fiók nélkül megtekintheti, módosíthatja vagy lemondhatja a még el nem fogadott kérését. Megerősített kérés közvetlen módosítása és önkiszolgáló lemondása nem része az MVP-nek; az ilyen változás közvetlen egyeztetést igényel a panzióval.

Kapcsolódó követelmény: [FR-BOOK-007](Booking-and-Notifications#fr-book-007), [FR-BOOK-008](Booking-and-Notifications#fr-book-008), [FR-BOOK-009](Booking-and-Notifications#fr-book-009).

<a name="goal-014"></a>
## GOAL-014 - Közvetlen kapcsolatfelvétel

A telefonszám és e-mail-cím minden fontos döntési ponton könnyen megtalálható, különösen a panzióoldalakon, a foglalási folyamatban és a 20 vagy több fős csoportos érdeklődésnél.

<a name="goal-015"></a>
## GOAL-015 - Önálló turisztikai tartalom

A csillagtúrák a foglalástól függetlenül böngészhetők. A látogató természeti és történelmi programok között válogathat, majd a kedvenceit helyben, a böngészőben mentheti.

Kapcsolódó követelmény: [Csillagtúrák és turisztikai tartalom](Tourism-and-Star-Tours).

<a name="goal-016"></a>
## GOAL-016 - E-mail-központú, közös foglaláskezelés

Az e-mailes értesítés a napi foglaláskezelés belépési pontja: a Nisztor és Bukovina Panzió saját értesítési címzettjei megkapják a hozzájuk tartozó kéréseket, ugyanakkor a két panzió ugyanazt a címet is használhatja. Az adminisztrátorok egy közös adminfelületen látják és kezelik mindkét panzió foglalásait. Az e-mailből indított műveletek mindig védett adminoldalon, külön megerősítéssel történnek.

Kapcsolódó követelmény: [FR-ADMIN-003](Administration-Security-and-Privacy#fr-admin-003), [FR-EMAIL-002](Booking-and-Notifications#fr-email-002), [FR-EMAIL-003](Booking-and-Notifications#fr-email-003).

## MVP-n kívüli elemek

- online fizetés és előlegfizetés;
- konkrét fizikai szobák automatikus kiosztása;
- felhasználói vendégfiókok;
- többnapos útvonaltervező;
- teljes AI-alapú programgenerálás.
