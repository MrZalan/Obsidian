- keresést gyorsító segédstruktúrák
- több mezőre is lehet készíteni
- nem csak a főfájlt hanem az indexet is karban kell tartani -> plusz költség
- ha keresési mező egyik indexmezővel sem esik egybe -> kupac szervezés
- indexrekordok szerkezete (a,p)
	- a: egy érték az indexelt oszlopban
	- p: blokkmutató, arra a blokkra mutat, amelyben A=a értékű rekordot tároljuk
- mindig rendezett az indexértékek szerint

### Elsődleges index
- főfájl is rendezett
- emiatt csak egy elsődleges indexet lehet megadni
- elég a főfájl minden blokkjának legkisebb rekordjához készíteni indexrekordot -> ritka index
- indexrekordból sokkal több fér egy blokkba, mint a főfájl rekordjaiból
- keresés
	- indexfájlban nem szerepel minden érték
	- ezért csak fedőértéket kereshetünk
		- legnagyobb olyan indexérték, amely a keresett értéknél kisebb vagy egyenlő
	- bináris kereséssel: log2(B(I))
	- a blokkmutatónak megfelelő blokkot még be kell olvasni -> 1 + log2(B(I))
- módosítás
	- a rendezett fájlba kell beszúrni
	- ha az első rekord változik a blokkban, akkor az indexfájlba is be kell szúrni
	- üres helyeket hagyunk főfájl és az indexfájl blokkjaiban is

### Másodlagos index
- a főfájl rendezetlen
- többet is meg lehet adni
- főfájl minden rekordjához kell készíteni indexrekordot -> sűrű index
- keresés ugyanúgy bináris kereséssel + blokk beolvasása -> 1 + log2(B(I))
	- de elsődlegesnél rosszabb mert több az indexrekord
- főfájl kupac szervezésű
- ugyanúgy rendezett fájlba kell beszúrni és üres helyeket hagyunk

### Bitmap index
- oszlopok adott értékeihez rendeljük hozzá
- ha az oszlopban az i.sor értéke megegyezik az adott értékkel, akkor a bitmap index i. tagja egy 1-es
- ha az oszlopban sz i.sor érétke nem egyezik meg az adott értékkel, akkor a bitmap index i.tagja 0
- lekérdezésnél indexeket AND-eljük illetve OR-oljuk
- szakaszhossz kódolással lehet tömöríteni

### Többszintű indexek
- indexfájlt is meg lehet indexelni elsődleges index-szel
- főfájl lehet rendezett vagy rendezetlen
- t.szintű index: az indexszinteket is indexeljük összesen t szintig
- t. szinten bináris kereséssel keresük meg a fedő indexrekordot
- log2(B(I(t))) + t blokkolvasás

### B-fa index
- fa struktúrájú indexek B-fákkal ábrázolhatók
- egy csomópontjához több kulcsérték tartozhat
- mutatók más csomópontokra mutatnak
- kiegyenlítettek: minden ág egyenlő hosszú
- kiküszöbölik a változó elérési időket (bináris fák)
- nem engedjük meg az adatfájl címek tárolását levélszint felett
	- minden elérés ugyanolyan hosszú út
	- egyenlő elérési idők
- B+fa: legalább 50%ban telített B-fa
- B\*fa: legalább 66%-ban telített B-fa

### Hasító index
- a rekordok edényekbe particionálva helyezkednek el
- h hasítómezőn értelmezett fv. osztja szét őket
- hatékony egyenlőségi keresés, beszúrás, törlés
- nem támogatja az intervallumos keresést
- rekordokat blokkláncokba soroljuk
- statikus hasítás: blokkláncok száma előre adott
- dinamikus hasítás: blokkláncok száma a tárolt adatok alapján változhat
- hasítófv. általában maradékos osztáson alapszik
- jó hasítófv.: rekordokat egyenletese sorolja be
- keresés költsége:
	- ha az indexmező és a keresési mező eltér -> kupac szervezés
	- ha az indexmező és a keresési mező megegyezik -> elég csak a h(a) sorszámú kosarat végignézni, amely B/K blokkból álló kupacnak felel meg
