### **Fő komponensei**
- DDL: adatleíró nyelv
	- CREATE, ALTER, DROP
- DML: adatkezelő nyelv
	- INSERT, UPDATE, DELETE, SELECT
- DCL: adatvezérlő nyelv
	- GRANT, REVOKE
- Tranzakció-kezelés
	- COMMIT, ROLLBACK, SAVEPOINT
- Procedurális kiterjesztések: PL/SQL
![[Pasted image 20260520113616.png]]


**Tábla típusok**
- TABLE: alaptábla, permanens
- VIEW: nézettábla
- WITH: átmeneti munkatábla

**Záradékok**
- SELECT: milydn típusú sort szeretnénk az eredményben látni
- FROM: a tábla neve vagy relációk összekapcsolása, illetve szorzata
- WHERE: milyen feltételeknek kell eleget tenni a soroknak
![[Pasted image 20260520113554.png|235]]

**Összekapcsolások**
- Descartes-szorzat: R CROSS JOIN S
- Természetes összekapcsolás: R NATURAL JOIN S
- Théta-összekapcsolás: R JOIN S ON feltétel
- Külső összekapcsolás: R {LEFT | RIGHT | FULL} OUTER JOIN S

## **DML**
*módosító utasítások nem adnak vissza eredményt, hanem az adatbázis tartalmát változtatják meg*
- INSERT: sorok beillesztése
	- INSERT INTO R VALUES (<attr. lista>)
	- INSERT INTO R (<alkérdés>)
- DELETE: sorok törlése
	- DELETE FROM R [WHERE <feltétel>]
- UPDATE: sorok komponensei értékeinek módosítása
	- UPDATE R SET <attribútum értékadások listája> WHERE <sorokra vonatkozó feltétel>

Tranzakció: olyan folyamat, ami adatbázis lekérdezéseket, módosításokat tartalmaz
- COMMIT: végrehajtása után a tranzakció véglegesnek tekinthető
- ROLLBACK: a tranzakció abortál, az összes utasítás visszagörgetésre kerül
- elkülönülési szintek:
	- SERIALIZABLE:
		- ACID tulajdonságok teljesülnek rá
		- más tranzakciója közbeni állapotot nem láthat a felhasználó
	- REPEATEBLAE READ:
		- ~ read-committed megszorítás
		- ha az adatot újra beolvassuk, akkor amit ekőször láttunk, másodszor is látni fogjuk
	- READ COMMITTED:
		- csak kommitálás utáni adatot láthat, de nem feltétlenül mindig ugyanazt az adatot
	- READ UNCOMMITTED

ACID tulajdonságok:
- atomicity: vagy az összes utasítás hajtódik végre vagy egyik se
- consistency: megszorítások megőrződnek
- isolation: elkülönítés, a felhasználó számára úgy tűnik, hogy egymás után fitnak a tranzakciók
- durability: tartósság, befejeződött tranzakció módosításai nem vesznek el

## DDL
- CREATE: létrehozás
- DROP: eldobja a teljes leírást
- ALTER: leírás módosítás

**Megszorítás**
- adatelemek közötti kapcsolat, amelyet az AB rendszernek fent kell tartania
- kulcs, értékekre, sorokra vonatkozó
- módosítása CONSTRAINTS kulcsszóval
- önálló megszorítások: CREATE ASSERTION <név> CHECK (<feltétel>)

**Triggerek**
- olyankor hajtódnak végre, amikor valamilyen megadott esemény történik
- felhasználó mondja meg hogy egy megszorítás mikor kerüljön ellenőrzésre
- felépítésük:
	- Esemény: általában valamilyen módosítás az adatbázisban
	- WHEN feltétel
	- Tevékenység: SQL utasítás
- az eddigi megszorításoktól három dologban térnek el:
	- a triggereket a rendszer csak akkor ellenőrzi, ha bizonyos események bekövetkeznek
	- a kiváltó esemény azonnali megakadályozása helyett a trigger először egy feltételt vizsgál meg
	- ha a trigger feltétele teljesül, akkor a rendszer végrehajtja a triggerhez tartozó tevékenységet

**Nézettáblák**
- olyan reláció, amit tárolt táblák és más nézettáblák felhasználásával definiálunk
- típusai:
	- virtuális: nem tárolódik az adatbázisban, csak a relációt megadó lekérdezés
	- materializált: kiszámítódik, majd tárolásra kerül
- ugyanúgy kérdezhetők le mint az alaptáblák