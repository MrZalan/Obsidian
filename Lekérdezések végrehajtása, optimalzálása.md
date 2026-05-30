## Lekérdezésfeldolgozó
- felhasználó lekérdezéseit, valamint adatmódosító utasításait lefordítja adatbázis műveletekre, amiket végre is hajt
		![[Pasted image 20260523162819.png|245]]
- lépései:
	- elemzés: elemző fa felépítése -> lekérdezést és annak szerkezetét jellemzi
	- lekérdezésátírás: elemzőfából lekérdezésterv
		- ekvivalens tervvé átalakítás
		- logikai lekérdezésterv -> relalg kifejezéseket tartalmaz
	- logikai tervet átalakítjuk fizikai tervvé
		- operátorokhoz algoritmust választunk
		- meghatározzuk az operátorok végrehajtási sorrendjét
	![[Pasted image 20260523163331.png|291]]
## Algebrai optimalizálás
- kiszámítás költsége arányos a relációs algebrai kifejezés részkifejezéseinek megfelelő relációk tárolási méreteinek összegével
- műveleti tulajdonságokon alapuló ekvivalens átalakítások -> várhatóan kisebb relációk
- heurisztikus: nem az argumentum relációk valódi méretével számol
- eredmény nem egyértelmű: átalakítások sorrendje nem determinisztikus
- opt. algoritmus heurisztikus elvei:
	- minél hamarabb szelektáljunk -> részkifejezések várhatóan kisebb relációk legyenek
	- szorzás utáni kiválasztásokból próbáljunk természetes összekapcsolásokat képezni -> összekapcsolás hatékonyabban kiszámolható
	- vonjuk össze az egymás utáni unáris műveleteket (kiválasztásokat és vetítéseket)
		- ezekből egy kiválasztást, vagy vetítést, vagy kiválasztás utáni vetítést képezzünk
		- csökken a műveletek száma
		- kiválasztás kisebb relációt eredményez, mint a vetítés
	- keressünk közös részkifejezéseket -> így elég csak egyszer kiszámolni

## Relációs algebrai műveletek megvalósítása

**Kiválasztás**
- Lineáris keresés:
	- olvassunk be minden lapot és keressük az egyezéseket
	- átlagos költség: lapok száma ha a mező nem kulcs, különben a lapok számának fele
- Bináris keresés: csak rendezett mező esetén használható
- Elsődleges index használata
- Másodlagos index használata

**Összetett kiválasztás**
- Konjunkciós kiválasztás
	- válasszuk ki a legkisebb költségű feltételt és azt végezzük el
	- az erdményt szűrjük a többi feltételre
	- költség: egyszerű kiválasztás költsége a kiválasztott feltételre
	- ha mindegyik feltétel mezőjére van indexünk akkor keressük az indexekben és adjuk vissza a megfelelő sorok rowid-jeit
	- végül vegyük ezek metszetét
	- költség: indexekben való keresés összköltsége + rekordok beolvasása
- Diszjunkciós kiválasztás
	- lineáris keresés
	- ha mindegyik feltétel mezőjére van indexünk akkor keressük az indexekben és adjuk vissza a megfelelő sorok rowid-jeit
	- végül vegyük ezek unióját
	- költség: indexekben való keresés összköltsége + rekordok beolvasása

**Vetítés**
- kezdeti átnézés: eldobjuk a felesleges mezőket
- duplikátumok törlése: az eredményt rendezzük az összes mező szerint, így a duplikáltak szomszédosak lesznek -> ezeket kell eldobni

## Összekapcsolások

**Nested loop join**
- Sor alapú:
	- R és S két összekapcsolandó reláció
	- S a kisebb, ez lesz a belső reláció
	- menjünk végig R összes során és minde egyes sornál menjünk végig S összes során
	- ha a vizsgált két sor összekapcsolható, akkor írjuk bele az eredménybe
	- legjobb eset: S belefér a memóriába -> mindkét reláció lapjait csak egyszer kell beolvasni
	- legrosszabb eset: mindkét relációból csak egy-egy lap fér e a memóriában -> R minden soránál végig kell olvasni S-t
- Blokk alapú:
	- M a memóriába férő lapok száma
	- mindegyik iterációban R-nek M-1 lapját olvassuk be
	- szervezzük ezeket valamilyen keresési struktúrába -> kulcs az R és S közös attribútumai
	- menjünk végig laponként S-en
	- S memóriában lévő soraiból keressük meg azokat, amelyek összekapcsolhatóak valamely R-ből beolvasott sorral
	- Írjuk bele ezeket az eredményrelációba

**Merge join**
- Relációk az összekapcsolási mezők szerint rendezettek
- Egyesítjük a rendezett relációkat
- Mutatók az első rekordra mindkét relációban
- Beolvasunk S-ből egy rekordcsoportot, ahol az összekapcsolási attribútum értéke megegyezik
- Beolvasunk rekordokat R-ből és feldolgozzuk
- Rendezett relációkat csak egyszer kell végigolvasni
- Költség: rendezés költsége + a két reláció lapjainak száma

**Hash join**
- Összekapcsolási attribútumot használjuk hasítókulcsként
- Ez alapján particionáljuk R és S sorait hasítással
- Egymáshoz rendelt kosárpárokat összekapcsoljuk
	- Blokk alapú nested loop join-nal