# Haladó algoritmusok

## Gráf ábrázolás

**Láncolt listás ábrázolás**
- A gráf csúcsait helyezzük el egy tömbben
- minden elemhez rendeljünk hozzá egy láncolt listát
- benne soroljuk fel az adott csúcs szomszédait

**Mátrixos ábrázolás**
- legyen a csúcsok elemszáma n
- nxn-es A mátrixban jelöljük hogy mely csúcsok vannak összekötve
- aij: i csúcsból j csúcsba vezető él súlya

## Szélességi bejárás
- adott gráf s kezdőcsúccsal
- módszeresen megvizsgálja a gráf éleit -> rátalál minden s-ből elérhető csúcsra
- a legrövidebb utak feszítőfáját adja meg -> csak a távolság számít a súly nem
- a már elért és a még felfedezetlen csúcsok közötti határvonalat egyenletesen terjeszti ki a határ teljes széltében
- Minden szintet teljesen feldolgoz, mielőtt a következőre lépne

**Az algoritmus**
- csúcsokat címkékkel látjuk el
    - d: hány élen keresztül jutottunk el a csúcsba
    - p: melyik csúcsból jutottunk el hozzá
    - ha s-ből nincs út u-ba, akkor d(u) = végtelen, p(u) = /O
    - s-re mindig p(s) = /O
- színezés
    - fehér: felfedezetlen csúcs (kezdetben mindegyik)
    - szürke: feldolgozás alatt
        - lehetnek fehér szomszédai
    - fekete: feldolgozott
        - összes szomszédja szürke

**Működése**
- első ciklus inicializálja a csúcsok címkéit
    - d(u) = végtelen, p(u) = /O
- Azokat a csúcsokat, amiket már elértünk (szürke), de még a gyerekeit nem néztük meg a Queue-ba kerülnek
- második ciklus addig fut, amíg van még fel nem dolgozott elem
- kiveszünk egy elemet és beállítjuk a gyerekeit
    - d(v) := d(u)+1
    - p(v) := u
- Ha a gyerekénél a d(u) != végtelen, akkor már korábban találtunk hozzá optimális utat
- A ciklus leáll, ha minden a kezdő csúcsból elérhető csúcsot feldolgoztunk

1. s startcsúcsot betesszük a sorba
2. a következő lépéseket addig ismételjük, míg a sor üres nem lesz
3. kivesszük a sor legelső (u) elemét
4. azokat a gyerekcsúcsokat melyeknek távolsága nem végtelen figyelmen kívül hagyjuk (ezeken már jártunk)
5. többi gyerekre (v):
    - beállítjuk a szülőjét: p(v) := u
    - és a távolságát: d(v) := d(u)+1
    - majd berakjuk a sorba

**Műveletigény**
- n = |G.V|, m = |G.E|
- MT(n, m) eleme theta(n+m)
- mT(n, m) eleme theta(n)

**Alkalmazásai**
- két u és v csomópont közötti legrövidebb út keresése (út hosszát élek számával mérve)
- Cuthill-McKee-hálószámozás
- Bináris fa szerializációja/deszerializációja
- egy páros gráf kétoldalúságának tesztelése

## Mélységi bejárás
- a gráf összes élét és csúcsát érintjük
- A végeredmény egy mélységi feszítőfa vagy egy mélységi feszítőerdő lesz, attól függően, hogy a gráf összefüggő volt-e

**Az algoritmus**
- az utoljára elért, új kivezető élekkel rendelkező v csúcsból még nem vizsgált éleket derítjük fel
- Ha a v csúcshoz tartozó összes élt megvizsgáltuk, akkor a keresés visszalép, és megvizsgálja annak a csúcsnak a kivezető éleit, amelyből v-t elértük
- amíg el nem éri az összes csúcsot, amely elérhető az eredeti kezdő csúcsból
- Ha marad olyan csúcs, amelyet nem értünk el, akkor ezek közül valamelyiket kiválasztjuk, mint új kezdő csúcsot, és az eljárást ebből kiindulva megismételjük
- addig folytatjuk, amíg az összes csúcsot el nem érjük
------
- színezés:
    - fehér: még el nem ért csúcs (kezdetben mindegyik fehér)
    - szürke: elértük a csúcsot és a belőle elérhető csúcsokat járjuk be éppen
    - fekete: befejeztük a csúcsot
- minden csúcshoz időpontot rendel
- Minden csúcshoz két időpont tartozik:
    - d: a csúcs elérési ideje, mikor értük el
    - f: a csúcs befejezési ideje, mikor fejeztük be
--------
- Élek osztályozása
    - Fa-él: a mélységi erdő egyik éle
        - fehér csúcsba megyünk
    - Vissza-él: v az u őse egy méylségi fában
        - szürke csúcsba megyünk
    - Előre-él: v az u leszármazottja egy mélységi fában
        - fekete csúcsba megyünk és d(u) < d(v)
    - Kereszt-él: u és v két olyan csúcs, amelyek ugyanannak a mélységi fának két különböző ágán vannak, vagy két különböző mélységi fában találhatók
        - fekete csúcsba megyünk és d(u) > d(v)

**Működése**
- csúcsokat konvenció szerint abc sorrendben vagy indexek szerint növekvően dolgozzuk fel
- Sorrendben vesszük az első csúcsot, ami még fehér
- növeljük a time változó értékét és beállítjuk a csúcs elérési idejét a time változó értékére
- Ezután beszínezzük szürkére a csúcsot
- Utána vesszük sorrendben a gyerekeit
- Ha a gyereke fehér, akkor fa él, ha szürke visszaél
- gyereken is megcsináljuk az előző lépéseket
- Ezután beszínezzük szürkére a csúcsot
- Utána vesszük sorrendben a gyerekeit
- Ha egy csúcsnak nincs több gyereke, befejezzük
- növeljük a time változó értékét és beállítjuk a csúcs befejezési idejét a time változó értékére és visszalépünk az ősére
- Ha a kezdőcsúcsot is befejeztük, akkor létrejött egy mélységi feszítőfa és az algoritmus keres egy újabb fehér csúcsot és kezdődik az egész elölről
- Akkor van vége az algoritmusnak, ha már nincs több fehér csúcs

1. Elérünk egy fehér csúcsot.
2. Növeljük a time változó értékét.
3. Beállítjuk a csúcs elérési idejét a time változó értékére.
4. Szürkére színezzük a csúcsot.
5. Vesszük sorrendben a gyerekeit.
6. Ha gyereke fehér, fa él, ha szürke, visszaél stb.
7. Miután végéig néztük az összes gyerekét növeljük a time változó értékét, és beállítjuk a csúcs befejezési idejét a time változó értékére.
8. Feketére színezzük a csúcsot és visszalépünk a szülőjére.
9. Ha a kezdőcsúcsot is befejeztük, keresünk egy újabb fehér csúcsot és kezdődik az egész elölről.

**Műveletigény**
- n = |G.V|, m = |G.E|
- MT(n, m), mT(n, m) eleme theta(n+m)

**Alkalmazás**
- kör detektálása
- DAG tulajdonság ellenőrzése
- topologikus rendezés
- erősen összefüggő komponensek és irányított gráfok félig összefüggőségének meghatározására

## Minimális feszítőfák
- minimális feszítőfa: egy összefüggő, irányítatlan gráfban található legkisebb élsúlyú feszítőfa
- feszítőfa: egy olyan fa, ami a gráf összes csúcsát tartalmazza és élei az eredeti gráf élei közül valók
- m.f. nem feltételnül egyértelmű, de annak súlya igen
- feszítő erdő: A G = (V, E) irányítatlan gráf feszítő erdeje a T = (V, F) gráf, ha F v. részhalmaza E és T olyan irányítatlan gráf, aminek mindegyik komponense irányítatlan fa, a fák páronként diszjunktak, és együtt éppen lefedik a G csúcshalmazát.
- biztonságos él: ha ezzel bővítve egy A élhalmazt, G összefüggő, irányítatlan, élsúlyozott gráf valamelyik minimális feszítőfája élhalmazának a részhalmaza marad A
- vágás
- keresztező él
- könnyű él a vágásban
- élhalmazt elkerüli a vágás
----------
**Tétel**
Ha G = (V,E) irányítatlan, összefüggő, élsúlyozott gráfon
- A részhalmaza a G valamelyik minimális feszítőfája élhalmazának
- az (S,V\S) vágás elkerüli az A élhalmazt,
- az (u,v) eleme E könnyű él az (S,V\S) vágásban,
akkor az (u,v) él biztonságosan hozzávehető az A élhalmazhoz.

## Általános minimális feszítőfa algoritmus
Az algoritmus az éleknek, azt az A-val jelölt halmazát kezeli, amelyre az alábbi invariáns állítás teljesül:
- Az iterációk előtt az A valamelyik minimális feszítőfának a részhalmaza.

- minden lépésben, azt az (u,v) élt határozza meg, amelyiket az A-hoz téve, továbbra is fennáll az előbbi invariáns állítás
    - A U (u,v) is egy részhalmaza az egyik minimális feszítőfának
    - biztonságos élnek hívjuk, mert nem rontja el az invariáns állítást
- kezdetben üres A élhalmazt újabb és újabb biztonságos éllel bővítünk
- |G.V|-1 bővítés után éppen a G egyik mininmális feszítőfáját kapjuk meg

## Kruskal algoritmus
- mohó algoritmus (adott pillanatban legjobbnak látszó élt részesíti előnyben)
- A gráf éleit súlyuk szerint monoton növekvő sorrendben veszi sorba
- A kört képző éleket eldobja
- invariáns: A G = (V,E) összefüggő, irányítatlan, élsúlyozott gráf feszítő erdeje (V,A), és A részhalmaza a G valamelyik minimális feszítőfája élhalmazának
- az algoritmus ellenőrzi, hogy a gráf összefüggő e (ha igen k=1, ha nem k>1 értékkel tér vissza)

**Működése**
- Kezdetben az erdőben minden egyes csúcs egy komponens (fa)
- Az éleket monoton növekvő sorrendben vesszük sorba
- Ehhez egy minimum prioritásos sort használunk
- Az algoritmus kiveszi a minimum prioritású sorból a legkisebb súlyú élt
- Ha ez az erdő két tetszőleges komponensét összekötő legkisebb súlyú él, akkor ezt hozzávesszük az A élhalmazhoz, és ezzel együtt összevonjuk a két komponenst
- Ha nem két különböző komponenst köt össze, akkor eldobjuk az élt, mivel kör keletkezne

**Halmazműveletek**
- makeSet(V):
    - beállítja mindegyik komponens (fa) gyökerének önmagát és a fa méretét beállítja 1-re
    - Mindegyik csúcsból egy egyelemű irányított fát képez
- findSet(v):
    - megkeresi a csúcsot tartalmaző irányított fa gyökércsúcsát
    - keresés közben a v csúcs minden ősének beállítja a gyökércsúcsot
- union(x,y):
    - az irányított fák gyökércsúcsait köti össze
    - A kisebb méretű irányított fát a nagyobb vagy vele egyenlő méretű irányított fa gyökere alá köti

**Műveletigény**
Q prioritásos sor megvalósításától függ (most kupaccal)
- findset(v): O(logn)
- makeSet(v) és union(x,y): theta(1)
- n = |G.V|, m = |G.E|
- T(n,m) eleme O(m*logn)

**Alkalmazás**
- városok közötti utak tervezése
- elektromos hálózatok tervezése
- számítógépes hálózatok
- annak a tételnek az egyszerű bizonyítására készült, hogy a minimális költségű feszítőfa egyértelmű, ha a gráfban nincs két azonos súlyú él

## Prim algoritmus
- mohó algoritmus
- az A halmaz élei egyetlen fát formáznak
- A fa építése egy tetszőlegesen kiválasztott gyökércsúcsból indul
- addig növekszik, amíg az összes csúcsot el nem értük
- Minden lépésben azt a könnyű élt vesszük hozzá az A fához, amelyik egy A-beli csúcsot köt össze egy A-n kivüli csúccsal
    - könnyű és biztonságos él
- A fában még nem szereplő csúcsok a végrehajtás közben egy Q minimum prioritásos sorban helyezkednek el
- csúcsokhoz címkéket rendelünk
    - p: a csúcs szülője
    - c: a csúcs és a szülője közti él súlya
        - c(u) = w(p(u),u)
- alapvetően p(u)=/O és c(u) = végtelen
- futás után egyik csúcs c értéke sem lehet végtelen
    - azt jelentené, hogy nem összefüggő a gráf és nem lehet elérni minden csúcsot

**Működése**
- első ciklusban inicializáljuk minden csúcs szülőjét /O-ra és költségét végtelenre
- min Q-ban eltároljuk az A fában még nem szereplő csúcsokat
- második ciklus során végig nézzük az adott csúcsból kimenő éleket
- ha úgy tűnik, hogy ebből a csúcsból olcsóbb úton tudunk eljutni egy csúcsba, akkor azt frissítjük
- ilyenkor a sort is újra kell rendezni

**Műveletigény**
Q prioritásos sor megvalósításától függ (most kupaccal)
- n = |G.V|, m = |G.E|
- T(n,m) eleme O(m*logn)
- Fibonacci-kupaccal megvalósított prioritásos sort használó Prim algoritmusának futási ideje O(m+n*logn)

**Alkalmazás**
- városok közötti utak tervezése
- elektromos hálózatok tervezése
- számítógépes hálózatok

## Legrövidebb utak egy forrásból
- Befejezéskor egy legrövidebb utak fáját kapunk
- A Bellman-Ford és a DAG negatív élsúlyokkal is tud dolgozni, a Dijkstra nem
- Amennyiben a gráf tartalmaz a start csúcsból elérhető negatív összsúlyú kört, akkor a legrövidebb utak problémának nincs megoldása
- Alapvetően irányított gráfokkal foglalkozunk, de a feladat irányítatlan gráfok esetén is megoldható
    - Ebben az esetben nem engedhetünk meg negatív éleket egy forrásból sem
- d(u)
