- ==mohó algoritmus==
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
![[Pasted image 20260519100833.png]]


**Műveletigény**
Q prioritásos sor megvalósításától függ (most kupaccal)
- n = |G.V|, m = |G.E|
- T(n,m) eleme O(m*logn)
- Fibonacci-kupaccal megvalósított prioritásos sort használó Prim algoritmusának futási ideje O(m+n*logn)

**Alkalmazás**
- városok közötti utak tervezése
- elektromos hálózatok tervezése
- számítógépes hálózatok