- ==mohó algoritmus (adott pillanatban legjobbnak látszó élt részesíti előnyben)==
- A gráf éleit súlyuk szerint monoton növekvő sorrendben veszi sorba
- A kört képző éleket eldobja
- ==invariáns: A G = (V,E) összefüggő, irányítatlan, élsúlyozott gráf feszítő erdeje (V,A), és A részhalmaza a G valamelyik minimális feszítőfája élhalmazának==
- az algoritmus ellenőrzi, hogy a gráf összefüggő e (ha igen k=1, ha nem k>1 értékkel tér vissza)

**Működése**
- Kezdetben az erdőben minden egyes csúcs egy komponens (fa)
- Az éleket monoton növekvő sorrendben vesszük sorba
- Ehhez egy minimum prioritásos sort használunk
- Az algoritmus kiveszi a minimum prioritású sorból a legkisebb súlyú élt
- Ha ez az erdő két tetszőleges komponensét összekötő legkisebb súlyú él, akkor ezt hozzávesszük az A élhalmazhoz, és ezzel együtt összevonjuk a két komponenst
- Ha nem két különböző komponenst köt össze, akkor eldobjuk az élt, mivel kör keletkezne
![[Pasted image 20260519100815.png]]


**Halmazműveletek**
- makeSet(V):
    - beállítja mindegyik komponens (fa) gyökerének önmagát és a fa méretét beállítja 1-re
    - Mindegyik csúcsból egy egyelemű irányított fát képez
    ![[Pasted image 20260519091240.png]]
    
- findSet(v):
    - megkeresi a csúcsot tartalmaző irányított fa gyökércsúcsát
    - keresés közben a v csúcs minden ősének beállítja a gyökércsúcsot
    ![[Pasted image 20260519091254.png]]
    
- union(x,y):
    - az irányított fák gyökércsúcsait köti össze
    - A kisebb méretű irányított fát a nagyobb vagy vele egyenlő méretű irányított fa gyökere alá köti
![[Pasted image 20260519091306.png]]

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