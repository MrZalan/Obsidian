**Konzisztencia**
- az adatbázisokra különböző megszorítások adhatók meg
- ab. kozisztens állapotban van, ha kielégíti az összes ilyen megszorítást
- konzisztencia sérülhet:
	- tranzakcióhiba: hibásan megírt, rosszul ütemezett, félbehagyott tranzakciók
	- adatbázis-kezelési hiba: ab-kezelő valamelyik kopmponense nem vagy rosszul hajtja végre a feladatát
	- hardverhiba: elvész egy adat vagy megváltozik az értéke
	- adatmegosztásból származó hiba

**Tranzakció**
- konzisztenciát tartó ab-műveletek sorozata
- helyesség feltétele:
	- ha leáll egy vagy több tranzakció, akkor is konzisztens adatbázist kapunk
	- minden egyes tranzakció induláskor konzisztens adatbázist lát
- ACID tulajdonságok
	- Atomicity: tranzakciót vagy teljesen végrehajtjuk vagy sehogy
	- Consistency: tranzakció végrehajtása után is teljesülnek az ab-ben előírt megszorítások
	- Isolation: minden tranzakciónak látszólag úgy kell lefutnia, mintha ez idő alatt semmilyen másik tranzakciót sem hajtanánk végre
	- Durability: ha egyszer egy tranzakció befejeződött, akkor már soha nem veszhet el az ab-re kifejtett hatása

### Tranzakciók alaptevékenységei
- tr. és ab. kölcsönhatásának 3 helyszíne van
	- ab. elemeit tartalmazó lemezblokk területe
	- pufferkezelő által használt virtuális v. valós lemezterület
	- tr. memóriaterülete
- beolvasáshoz először az abelemet a memóriapufferbe kell hozni, ha még nincs ott
- ezt követően tudja a puffer tartalmát a tr. saját memóriaterületére beolvasni
- alapműveletek:
	- INPUT(X): X abelemet tartalmazó lemezblokk másolása a pufferbe
	- READ(X,t): X abelem bemásolása a t tr. lokális változójába
		- ha X-et tartalmazó blokk még nincs memóriában akkor előbb INPUT(X)
	- WRITE(X,t): t lokális változó tartalma az X abelem memóriapufferbeli tartalmába másolódik
		- ha X-et tartalmazó blokk még nincs memóriában akkor előbb INPUT(X)
	- OUTPUT(X): X abelemet tartalmazó blokk kiírása lemezre

### Naplózás és helyreállítás
**Naplózás**
- szükség van az adatok helyreállíthatóságára (rendszerhibák)
- vmilyen biztonságos módszerrel rögzíti az ab-ban végrehajtott módosítások történetét
- naplóbejegyzések sorozata
	- arról tartalmaznak információt, hogy mit tett egy tr.
- naplóbejegyzések:
	- START T: T tr. végrehajtásának kezdete
	- COMMIT T: T tr. rendben befejeződött
	- ABORT T: T tr. nem tudott sikeresen befejeződni
		- általa tett változtatásokat nem kell lemezre másolni v. ha a lemezre másolódtak akkor vissza kell állítani

**UNDO naplózás.**

a. Add meg az UNDO naplózás U1 és U2 szabályát.

- U1:
    - Ha a T tr. módosítja az X ab.elemet, akkor a <T,X,v> típusú naplóbejegyzést azt megelőzően kell lemezre kiírni, mielőtt X új értékét a lemezre írná a rendszer
- U2:
    - Ha a tr. hibamentesen befejeződött, akkor a COMMIT naplóbejegyzést csak azt követően szabad a lemezre írni, hogy a tr. által módosított összes ab.elem már a lemezre íródott, de ezután viszont a lehető leggyorsabban

b. Mi a lemezre írás sorrendje UNDO naplózás esetén?

1. Az ab.elemek módosítására vonatkozó naplóbejegyzések kiírása
2. Maguknak a módosított ab.elemeknek a kiírása
3. COMMIT naplóbejegyzés kiírása

c. Add meg a helyreállítás algoritmusát UNDO naplózás esetén.

- naplót a végéről kezdjük átvizsgálni
- jegyezzünk meg minden olyan tr-t, amihez már láttunk COMMIT v. ABORT bejegyzést
- ha egy tr. még nem fejeződött be, akkor a módosítás hatását semmissé kell tenni (a régi értéket visszaírni)
- minden befejezetlen tr.-ra vonatkozólag egy ABORT naplóbejegyzés
- napló lemezre írásra → FLUSH LOG

d. Egyszerű ellenőrzőpont képzés lépései (ellenőrzőpont leállítással).

1. megtiltjuk az új tr-k indítását
2. megvárjuk míg minden futó tr. véget ér
3. FLUSH LOG
4. naplóba bejegyzést készítünk az ellenőrzőpontról (CHECKPOINT) és újból FLUSH LOG
5. újra fogadjuk a tr-kat

e. Működés közbeni ellenőrzőpont képzés UNDO esetén, helyreállítás.

1. `<START CKPT<T1,…,Tk>>` naplóbejegyzés készítése és FLUSH LOG
2. meg kell várni a T1,…,Tk tr-k mindegyikének a befejeződését, nem tiltva közben újabb tr-k indítását
3. ha a T1,…,Tk tr-k mindegyike befejeződött, akkor `<END CKPT>` naplóbejegyzés készítése és FLUSH LOG

**REDO naplózás.**

a. Add meg a REDO naplózás R1 szabályát.

- mielőtt az adatbázis bármely X elemét a lemezen módosítanánk, az X módosítására vonatkozó összes naplóbejegyzésnek, azaz a módosító bejegyzéseknek és a COMMIT bejegyzésnek is a lemezre kell kerülnie

b. Mi a lemezre írás sorrendje REDO naplózás esetén?

1. módosító naplóbejegyzések lemezre írása
2. COMMIT lemezre írása
3. ab.elemek értékének cseréje a lemezen
4. `<END T>` bejegyzés naplóba írása és FLUSH LOG

c. Add meg a helyreállítás algoritmusát REDO naplózás esetén.

- feljegyezzük azokat a tr-kat amelyekhez volt COMMIT, de nem volt END
    - → ezeket kell helyrehozni
- naplót elejétől haladva újabbak felé átvizsgáljuk
    - → módosításokat újra végrehajtjuk
- helyrehozott tr-khoz END naplóbejegyzés

d. Mi a különbség a REDO és a módosított REDO napló között?

- módosítottnál nem használunk `<END T>` bejegyzést a befejezett tr-kra, helyette a a helyreállítás során a be nem fejezetteket jelöljük meg `<ABORT T>` bejegyzéssel

e. Ellenőrzőpont képzés REDO esetén, helyreállítás.

1. `<START CKPT(T1,…,Tk)>` naplóbejegyzés elkészítése és lemezre írása
2. az összes olyan ab.elem kiírása a lemezre, amelyeket olyan tr-k írtak, amelyek a `<START CKPT(T1,…,Tk)>` naplóba írásakor már befejeződtek, de a puffereik lemezre még nem kerültek
3. `<END CKPT>` naplóba írása és FLUSH LOG

**UNDO/REDO naplózás.**

a. Add meg az UNDO/REDO naplózás UR1 szabályát.

- Mielőtt az adatbázis bármely X elemének értékét valamely T tr. által végzett módosítás miatt a lemezen módosítanánk, ezt megelőzően a módosító bejegyzésnek a lemezre kell kerülnie

b. Add meg az UNDO/REDO naplózás UR2 szabályát.

- A `<COMMIT T>` naplóbejegyzést azonnal a lemezre kell írni, amint megjelenik a naplóban

c. Add meg a helyreállítás algoritmusát UNOD/REDO naplózás esetén.
![[Pasted image 20260526204907.png|377]]

d. Ellenőrzőpont képzés UNOD/REDO esetén, helyreállítás

1. naplóba `<START CKPT(T1,…,Tk)>`
2. írjuk a lemezre az összes piszkos puffert (amelyek módosított ab.elemeket tartalmaznak)
3. `<END CKPT>` és FLUSH LOG

### Konkurenciakezelés
**Ütemezések (soros, sorbarendezhető, konfliktusok, megelőzési gráf stb.).**

a. Mit nevezünk konfliktusnak?

- Olyan egymást követő műveletek az ütemezésben, amelynek ha a sorrendjét megcseréljük, akkor legalább az egyik tr. viselkedése megváltozhat

b. Mit nevezünk sorbarendezhető és konfliktus-sorbarendezhető ütemezésnek?

- sorbarendezhető
    - olyan ütemezés, amelyik ugyanolyan hatással van az adatbázis állapotára mint valamelyik soros ütemezés
- konfliktus-sorbarendezhető
    - olyan ütemezés, amelyik konfliktusekvivalens valamely soros ütemezéssel

c. Mi az a megelőzési gráf?

- csúcsok az ütemezés tranzakciói
    
- az i csúcsból a j csúcsba akkor vezet irányított él, ha Ti < Tj
    
    ![[Pasted image 20260526205112.png|360]]
    

d. Hogyan működik a megelőzési gráf, mire használjuk?

- ha tartalmaz irányított kört → S nem konfliktus-sorbarendezhető
- ha nem tart. → csúcsok bármelyik topologikus sorrendje megad egy konfl.ekv. soros sorrendet

**Zárak (jogszerűség, konzisztencia, 2PL, várakozási gráf, holtpont).**

a. Mit jelent a jogszerűség, konzisztencia?

- konzisztencia:
    - ha egy tr. olvasni v. írni akar egy ab.elemet, előtte zárolnia kell, később pedig el kell engednie a zárat
- jogszerűség
    - egyszerre két tr. nem zárolhatja ugyanazt az elemet

b. Mit nevezünk kétfázisú zárolásnak?

- minden zárolási művelet megelőzi az összes zárfeloldási műveletet

c. A kétfázisú zárolás tétele.

- konzisztens, kétfázisú zárolású tranzakciók bármely jogszerű ütemezését át lehet alakítani konfliktusekvivalens soros ütemezéssé

d. Mi az a várakozási gráf?

- csúcsai a tranzakciók
- Ti-ből van él Tj-be, ha Ti vár egy olyan zár elengedésére, amit Tj tart éppen

e. Hogyan segít a várakozási gráf a holtpont felismerésében?

- az ütemezés során egy adott pillanatban pontosan akkor nincs holtpont ha az adott pillanathoz tartozó várakozási gráfban nincs irányított kör

f. Mit nevezünk a csúcsok topologikus sorrendjének?

- egy körmentes gráf csúcsainak topologikus sorrendje a csúcsok bármely olyan rendezése, amelyben minden a → b élre az a csúcs megelőzi a b csúcsot a top. rendezésben

**További zármódok (osztott, kizárólagos, növelési, módosítási, kompatibilitási mátrix, felminősítés).**

a. Hogyan működik a zárolás, ha két típusú zárunk van (osztott és kizárólagos)?

- tetszőleges X ab.elemet vagy egyszer lehet zárolni kizárólagosan vagy akárhányszor lehet zárolni osztottan, ha még nincs kizárólagosan zárolva
- ha egy tr. írni akarja X-t, akkor X-en kizárólagos zárral kell rendelkeznie
- ha olvasni akarja → akár osztott, akár kizárólagos zár is megfelel

b. Mi az a kompatibilitási mátrix, mire használhatjuk?

![[Pasted image 20260526205203.png|354]]

c. Hogyan működik a zárak felminősítése?

- T tr. felminősíti az L1 zárját az L1-nél erősebb L2 zárra az A ab.elemen ha L2 típusú zárat kér és kap A-ra, amelyen már birtokol egy L1 típusú zárat

d. Mire jó a növelési művelet és a növelési zár?

- sok tr. csak növeli vagy csökkenti egy elem értékét
- a növelések tetszőleges sorrendben kiszámíthatók
- nem cseréhető fel sem olvasással, sem írással

e. Mi az a módosító zár?

- Ti tranzakciónak csak az X olvasására ad jogot
- később csak a módosítási zárat lehet felminősíteni írásira, az olvasási zárat nem
- megakadályozza hogy bármilyen más zárat adjunk az ab.elemre

**Zárolási ütemező, hierarchikus zárak, időbélyegzés és érvényesítés (zártábla, faprotokoll, szemcsézettség, figyelmeztető zárak).**

a. Hogyan működik a zárolási ütemező?

![[Pasted image 20260526205531.png|216]]

- I. rész:
    - fogadja a tr-k által generált kérések sorát és minden ab. hozzáférési művelet elé beszúrja a megfelelő zárolási műveletet
- II.rész:
    - fogadja a műveletek sorozatát és mindegyiket végrehajtja
    - ha ab. hozzáférés → továbbítja az ab.-hoz és végrehajtja
    - ha zárolás → megvizsgálja a zártáblát
        - ha engedélyezhető → módosítja a zártáblát
        - ha nem → bejegyzés a zártáblába a várakozásról és késlelteti a tr-t

b. Mi az a zártábla? Hogyan épül fel?

- csak azok az ab.elemek szerepelnek benne, amelyekre van kiadva zár
    
- zárolási információkat tartalmaz
    
    - csoportos mód → az adatelemre kiadott legerősebb zár
        ![[Pasted image 20260526205605.png|366]]
        
    - várakozási bit → van e legalább egy tr. amely az A zárolására várakozik
        ![[Pasted image 20260526205627.png|345]]
    