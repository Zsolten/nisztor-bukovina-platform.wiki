# MVP prioritások és roadmap

## 19. MVP-prioritások

### P0 – Kötelező első verzió

Az első működő verzió csak akkor tekinthető elkészültnek, ha megvalósul:

- két panzió teljes bemutatása;
- panzió kiválasztása foglaláskor;
- szobatípusok és férőhely-ellenőrzés;
- életkor szerinti árazás;
- 11%-os árban foglalt adó;
- 1%-os idegenforgalmi adó;
- részletes árlebontás;
- foglalási kérelem;
- e-mailes visszaigazolás és kezelési link;
- foglalási kérés módosítása és lemondása;
- 20 fős csoportos limit;
- helyszíni fizetés tájékoztatása;
- panziószolgáltatások;
- fizetős szolgáltatások egyértelmű jelölése konkrét ár megjelenítése nélkül;
- reggeli és vacsora megjelenítése;
- ingyenes játékok;
- önálló csillagtúra-katalógus;
- túra-idővonal;
- programpontok részletes leírása;
- tevékenységcímkék;
- kedvenc túrák localStorage használatával;
- adminisztrátori bejelentkezés;
- adminisztrátori tartalomkezelés;
- PostgreSQL-adatbázis;
- backend-validáció;
- rate limit.

### P1 – Következő fejlesztési szint

- CAPTCHA vagy Turnstile;
- képfeltöltés;
- admin dashboard;
- túrák címke szerinti szűrése;
- kedvenclista teljes törlése;
- részletes automatikus tesztcsomag.

### P2 – Későbbi fejlesztés

- alternatív programpontok teljes működése;
- automatikus útvonal-újraszámítás;
- online fizetés;
- előlegfizetés;
- felhasználói fiókok;
- kedvencek szerveroldali szinkronizálása;
- AI-alapú túraajánlás;
- konkrét fizikai szobák kezelése;
- automatikus szobakiosztás;
- részletes adminjogosultságok;
- RabbitMQ-integráció.

## 20. MVP végállapot

Az MVP akkor tekinthető működőképesnek, ha a látogató:

- meg tudja tekinteni a két panziót;
- el tudja olvasni azok történetét és szolgáltatásait;
- meg tudja tekinteni a szobatípusokat és árakat;
- ki tudja választani a kívánt panziót;
- meg tudja adni a foglalási időszakot;
- meg tudja adni a vendégek életkori kategóriáit;
- ki tudja választani a szükséges szobatípusokat;
- megkapja a részletes árkalkulációt;
- látja a 11%-os adót és az 1%-os idegenforgalmi adót;
- foglalási kérelmet tud küldeni;
- visszaigazoló e-mailt és foglalási hivatkozási számot kap;
- a kezelési linken keresztül módosíthatja vagy lemondhatja a még kezelhető foglalási kérését;
- tájékoztatást kap a helyszíni fizetésről;
- meg tudja tekinteni a csillagtúrákat;
- el tudja olvasni a programpontok részletes leírásait;
- kedvencnek tud jelölni túrákat;
- a kedvenceket oldalfrissítés és böngésző-újraindítás után is megtalálja.

Az MVP akkor tekinthető adminisztrálhatónak, ha egy hitelesített adminisztrátor:

- módosítani tudja mindkét panzió tartalmait;
- kezelni tudja a szobatípusokat;
- kezelni tudja az árakat és adókulcsokat;
- kezelni tudja a szolgáltatásokat;
- kezelni tudja a szolgáltatások díjmentes vagy fizetős besorolását;
- meg tudja tekinteni és kezelni tudja a foglalási kérelmeket;
- kezelni tudja a csillagtúrákat;
- kezelni tudja a programpontokat;
- kezelni tudja a tevékenységeket és címkéket;
- kezelni tudja a többnyelvű tartalmakat.
