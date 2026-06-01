## PSM
- problémák léphetnek fel amikor SQL utasításokat egy alkalmazás részeként tároljuk
	- osztott változók használata: közös változók a nyelv és az SQL utasítás között
	- típuseltérés problémája: egyes adattípusok nem fordulnak elő a magasszintű nyelvekben
		- lekérdezés eredménye hogyan használható fel?:
			- skalárérték
			- egyetlen sor -> SELECT INTO
			- lista -> kurzor használata
- megközelítés programozási szempontból:
	- SQL kiterjesztése procedurális eszközökkel 
		- adatbázis séma részeként tárolt kódrészekkel, modulokkal
		- pl: PSM = Persistent Stored Modules, Oracle PL/SQL
	- Beágyazott SQL
		- EXEC SQL - előfordító alakító át a befogadó gazdanyelvre pl. C
	- Hívásszintű felület
		- hagyományos nyelvben programozunk
		- függvénykönyvtárat használunk az adatbázishoz való hozzáféréshez
		- pl: CLI = call-level-interface, JDBC
- PSM: SQL utasítások és konvencionális (if, while, stb) keverékéből áll
	- paraméterezés: IN, OUT, INOUT
	- néhány fontosabb utasítás:
		- eljárás meghívása: CALL
		- visszatérési érték típusa: RETURN
		- változó deklarálása: DECLARE
		- értékadás: SET
		- utasítások BEGIN...END között
		- SQL utasítások, DML, MERGE
		- ciklusból kilépés: LEAVE
		- címke: utasításnak lehet adni
		- WHILE-DO cikluson kívül REPEAT-UNTIL

**Kivételek**
- 5 jegyű SQLSTATE karakterlánc
- DECALRE <CONTINUE/EXIT/UNDO> HANDLER FOR <feltétel lista> <utasítás>

**Kurzorok**
- ha a SELECT eredménye több sorral tér vissza
- valamilyen ciklussal járjuk be az eredmény sorait
- alapvetően egy tuple-változó ami végigmegy egy lekérdezés eredményének minden tuple-én
- DECLARE <sormutató> CURSOR FOR (<lekérdezés>)
- előtte szükséges OPEN <sormutató>
	![[Pasted image 20260521110405.png|377]]

## PL/SQL
- nem csak tárolni lehet eljárásokat, hanem futtatni is lehet a generic query interface-ből
- deklarációs rész külön válik a törzstől és opcionális
	![[Pasted image 20260521110942.png]]
	