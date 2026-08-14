# Technikai követelmények és tesztelés

## 17. Technikai követelmények

<a name="nfr-tech-001"></a>
### NFR-TECH-001 – Frontend

A frontend technológiai alapja:

- React;
- TypeScript;
- Vite;
- reszponzív kialakítás;
- háromnyelvű routing;
- localStorage-alapú kedvenckezelés.

<a name="nfr-tech-002"></a>
### NFR-TECH-002 – Backend

A backend technológiai alapja:

- Java;
- Spring Boot;
- Spring Security;
- REST API;
- Bean Validation;
- moduláris rétegezett architektúra.

<a name="nfr-tech-003"></a>
### NFR-TECH-003 – Adatbázis

A tartós üzleti adatokat PostgreSQL-adatbázisban kell tárolni.

A kedvenc túrák nem kerülnek PostgreSQL-be az MVP-ben.

<a name="nfr-tech-004"></a>
### NFR-TECH-004 – Backend modulok

A backend legalább az alábbi modulokat tartalmazza:

| Modul |
| --- |
| guesthouse |
| room type |
| pricing |
| service |
| booking |
| authentication |
| administration |
| notification |
| activity |
| star tour |
| translation |

A kedvencekhez az MVP-ben nem szükséges backend modul.

## 18. Kötelező automatikus tesztek

<a name="nfr-test-001"></a>
### NFR-TEST-001 – Ár- és foglalási tesztek

Prioritás: P0

Automatikus teszt szükséges legalább az alábbi esetekhez:

| Tesztelendő funkció |
| --- |
| 0–3 éves gyermek ingyenes |
| 3–10 éves gyermekár |
| Felnőttár |
| Egyágyas felár |
| 11%-os adótartalom |
| 1%-os idegenforgalmi adó |
| Férőhely-számítás |
| Éjszakák számítása |
| 30 fős online limit |
| Hibás dátumtartomány |
| Foglalási állapotváltások |
| Kezelési token jogosultsága és lejárata |
| Jogosulatlan adminhozzáférés |

<a name="nfr-test-002"></a>
### NFR-TEST-002 – Kedvencek frontendtesztjei

Prioritás: P1

Automatikus frontendteszt szükséges az alábbi esetekhez:

| Tesztelendő funkció |
| --- |
| Túra hozzáadása a kedvencekhez |
| Duplikált hozzáadás megakadályozása |
| Túra eltávolítása |
| Kedvencek betöltése localStorage-ból |
| Hibás JSON kezelése |
| Üres kedvenclista kezelése |
| Teljes lista törlése |
| Nem létező túraazonosító kezelése |
