## Relációs adatbázis-sémák tervezése

**Funkcionális függőségek**
- X -> Y az R relációra vonatkozó megszorítás, miszerint ha két sor megegyezik X összes attribútumán, Y attribútumain is meg kell egyezzenek
- Definíció:
	- legyen R(U) egy relációséma, továbbá X és Y az U attr. halmaz részhalmazai
	- X-től funkcionálisan függ Y, ha bármely R feletti T tábla esetén valahányszor két sor megegyezik X-en akkor megegyezik Y-on is
- X-beli attribútumok értéke egyértelműen meghatározza az Y-beli attribútumok értékét
- Jobboldalak szétvágása:
	- X->A1A2...An akkor és csak akkor teljesül R relációra, ha X->A1, X->A2,..., X->An is teljesül R-en
	- baloldalak szétvágására nincs szabály
- szuperkulcs:
	- R(U) relációséma esetén az U attribútumhalmaz egy K részhalmaza akkor és csak akkor szuperkulcs, ha K -> U FF teljesül
- kulcs: 
	- olyan K attribútumhalmazt nevezünk kulcsnak, amelytől az összes többi attribútum függ, de K-ból bármely attribútumot elhagyva ez már nem teljesül
- Függőségek implikációja:
	- F implikálja X->Y-t ha minden olyan táblában, amelyben F összes függősége teljesül, X->Y is teljesül
![[Pasted image 20260521113341.png]]

![[Pasted image 20260521113555.png]]

![[Pasted image 20260521113813.png]]

- többértékű függőség:
	- R reláció fölött X->->Y teljesül ha bármely két sorra, amyelyek megegyeznek az X minden attribútumán, az Y attribútumaihoz tartozó értékek felcsérelhetőek, azaz a keletkező két új sor R-beli lesz
	- X minden értéke esetén az Y-hoz tartozó értékek függetlenek R-X-Y értékeitől
	- TÉF szabályok:
		- Minden FF TÉF. Ha X->Y és két sor megegyezik X-en, Y-on is megegyezik, emiatt ha ezeket felcseréljük, at eredeti sorokat kapjuk vissza, azaz X->->Y
		- Komplementálás: Ha X->->Y és Z jelöli az össze attribútum halmazát, akkor X->->Z
		- Nem lehet darabolni
		- X ->-> Y-ből nem következik, hogy X->->A, ha A eleme Y
		- Nem tranzitív

## Normálformák
### BCNF

Egy reláció (tábla) akkor van BCNF-ben, ha **minden nem triviális funkcionális függőség determinánsa szuperkulcs**.

Képlettel: ha létezik a táblában egy $X \rightarrow Y$ (X meghatározza Y-t) nem triviális funkcionális függőség, akkor $X$-nek egyedi azonosítónak (szuperkulcsnak) kell lennie.

_(Nem triviális az a függőség, ahol az $Y$ halmaz elemei nincsenek benne eleve az $X$ halmazban)._

Egyszerű ökölszabályként úgy szokták megfogalmazni: **"A táblában minden adatot a kulcs, az egész kulcs, és semmi más nem határozhat meg, mint a kulcs."**
### 3NF

Egy reláció (tábla) akkor van 3. normálformában, ha teljesít két feltételt:

1. Már eleve **2. normálformában (2NF)** van (azaz minden nem-kulcs attribútum a _teljes_ elsődleges kulcstól függ, nem csak annak egy részétől).
    
2. **Nincsenek benne tranzitív függőségek.**
    

A **tranzitív függőség** azt jelenti, hogy egy nem-kulcs oszlop egy másik nem-kulcs oszloptól függ (amely aztán az elsődleges kulcstól függ).

Formálisan kifejezve: minden $X \rightarrow Y$ nem triviális funkcionális függőség esetén igaz kell legyen, hogy:

- $X$ egy szuperkulcs, **VAGY**
    
- $Y$ egy prím attribútum (azaz része valamelyik jelölt kulcsnak).

### 2NF

Egy reláció (tábla) akkor van 2. normálformában, ha teljesíti a következő két feltételt:

1. Már **1. normálformában (1NF)** van (azaz minden cellában csak atomi, oszthatatlan értékek vannak, nincsenek benne listák vagy tömbök).
    
2. **Nincsenek benne részleges funkcionális függőségek.**
    

**Mi az a részleges függőség?** Részleges függőségről kizárólag akkor beszélhetünk, ha a táblának **összetett elsődleges kulcsa** van (tehát a kulcs több oszlopból áll). Ha egy nem-kulcs oszlop értékét már a kulcs _egyik fele_ (vagy töredéke) is egyértelműen meghatározza, és nincs szükség a teljes kulcsra hozzá, azt részleges függőségnek hívjuk.

> **Fontos ökölszabály:** Ha egy 1NF-ben lévő táblának csak egyetlen oszlopból áll az elsődleges kulcsa, akkor az a tábla automatikusan, definíció szerint 2NF-ben is van, hiszen a kulcsnak nincs "része", amitől függeni lehetne.

### 4NF

Egy reláció (tábla) akkor van 4. normálformában, ha:

1. Már **BCNF-ben van**.
    
2. **Nem tartalmaz nem triviális többértékű függőséget.**
    

**Mi az a többértékű függőség?**

Jele: $X \twoheadrightarrow Y$ (X meghatározza Y halmazát).

Ez azt jelenti, hogy az $X$ egyetlen értékéhez az $Y$ értékek egy jól meghatározott halmaza tartozik, és ez a halmaz **teljesen független** a táblában lévő bármely más attribútumtól (pl. $Z$-től).

Formálisabban: ha egy táblában van egy $X \twoheadrightarrow Y$ többértékű függőség, akkor a 4NF megköveteli, hogy $X$ szuperkulcs legyen.

## Dekompozíciók
- Módosítási anomália: egy adat egy előfordulását megváltoztatjuk, más előfordulásait azonban nem
- Törlési anomália: olyan adatot is elveszítünk amit nem szeretnénk
- Beillesztési anomália: megszorítás, trigger kell, hogy ellenőrizni tudjunk

A **dekompozíció** (vagy dekomponálás) a relációs adatbázis-tervezésben egy reláció (tábla) kettő vagy több kisebb relációra való felbontását jelenti.

Ahogy az előző normálformáknál (2NF, 3NF, BCNF, 4NF) is láthattuk, a dekomponálás a mi elsődleges fegyverünk: ezzel a művelettel szüntetjük meg a redundanciát és küszöböljük ki a beszúrási, törlési és módosítási anomáliákat.

Azonban nem lehet egy táblát "csak úgy", hasraütésszerűen felvágni. Egy dekompozíció csak akkor tekinthető jónak és használhatónak, ha teljesít két nagyon szigorú matematikai feltételt.

## 1. Veszteségmentes illesztés (Lossless-Join Property)

Ez a legkritikusabb szabály: a felbontás **kötelező** feltétele. Azt jelenti, hogy ha a felbontott kisebb táblákat újra összekapcsoljuk (természetes illesztéssel, egy JOIN művelettel: $R_1 \bowtie R_2$), akkor **hajszálpontosan az eredeti táblát kell visszakapnunk**.

Megtévesztő lehet, de a "veszteséges" (lossy) felbontás a gyakorlatban általában nem azt jelenti, hogy sorok tűnnek el, hanem pont az ellenkezőjét: **fantom sorok (spurious tuples) keletkeznek**, azaz olyan adatkapcsolatok jönnek létre az összekapcsoláskor, amik a valóságban sosem léteztek.

**Példa egy ROSSZ (veszteséges) felbontásra:**

Képzeljünk el egy táblát: `(Dolgozó, Osztály, Projekt)`

Tegyük fel, hogy felbontjuk két táblára úgy, hogy az `Osztály` lesz a közös pont:

1. `(Dolgozó, Osztály)`
    
2. `(Osztály, Projekt)`
    

Ha az IT osztályon dolgozik Kovács (aki az Alpha projekten van) és Szabó (aki a Beta projekten van), akkor a visszakapcsolásnál a gép csak annyit lát, hogy mindketten IT-sek, és az IT-hoz tartozik az Alpha és a Beta projekt is. A JOIN eredményeként Kovács és Szabó is megkapja mindkét projektet – az adatbázis **fantom adatokat generált**, az eredeti információ (ki min dolgozik pontosan) elveszett.

> **Hogyan garantáljuk a veszteségmentességet?** Egy $R$ tábla $R_1$ és $R_2$ táblákra bontása akkor veszteségmentes, ha a két új tábla közös oszlopai ($R_1 \cap R_2$) szuperkulcsként viselkednek legalább az egyik új táblában. (Ezért emeltük ki mindig a determinánsokat kulcsként a normálformáknál!)

## 2. Függőségőrzés (Dependency Preservation)

Ez egy erősen ajánlott, bár néha (például BCNF esetén) feláldozható tulajdonság. Azt jelenti, hogy a felbontás után az összes eredeti üzleti szabály (funkcionális függőség) **továbbra is ellenőrizhető kell maradjon** az új, kisebb táblák valamelyikén belül, anélkül, hogy a táblákat újra össze kellene kapcsolni.

**Példa a függőség elvesztésére:**

Egy banki adatbázisban a szabály: $Bankfi\acute{o}k \rightarrow V\acute{a}ros$ (Egy fiók csak egy városban van).

Ha úgy bontjuk fel a táblákat, hogy az egyikben `(Ügyfél, Bankfiók)`, a másikban `(Ügyfél, Város)` van, akkor elveszítettük a fiók és a város közötti közvetlen kapcsolatot. Az adatbázis-kezelő (RDBMS) nem fogja tudni megakadályozni, hogy valaki felvigye a "Központi Fiókot" egyszerre Budapestre és Szegedre, hacsak nem futtat le egy drága JOIN műveletet minden egyes beszúrásnál.

**Összegzés:**

A relációs adatbázisok tervezése (a normalizálás) lényegében abból áll, hogy addig hajtunk végre **veszteségmentes** és (lehetőleg) **függőségőrző** dekompozíciókat az eredeti, egyetlen nagy táblánkon, amíg az összes keletkező kis tábla el nem éri a kívánt normálformát (leggyakrabban a 3NF-et vagy BCNF-et).