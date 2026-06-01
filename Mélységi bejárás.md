- a gráf összes élét és csúcsát érintjük
- ==A végeredmény egy mélységi feszítőfa vagy egy mélységi feszítőerdő lesz, attól függően, hogy a gráf összefüggő volt-e==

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
    ![[Pasted image 20260519091527.png]]
    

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

![[Pasted image 20260519100645.png]]


**Műveletigény**
- n = |G.V|, m = |G.E|
- MT(n, m), mT(n, m) eleme theta(n+m)

**Alkalmazás**
- kör detektálása
- [[DAG]] tulajdonság ellenőrzése
- topologikus rendezés
- erősen összefüggő komponensek és irányított gráfok félig összefüggőségének meghatározására - [[Kosaraju algoritmus]]
- 