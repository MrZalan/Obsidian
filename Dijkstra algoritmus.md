- Előfeltétele, hogy ==**a gráfban nem lehet negatív súlyú él**==
- ==**minden csúcsot és minden élt legfeljebb egyszer dolgoz fel**==
- ==mohó algoritmus==
	- minden lépésben azt a csúcsot választja kiterjesztésre, melybe a start csúcsból a legrövidebb utat találta

**Működése**
- csúcsokhoz címkéket rendelünk:
	- d: start csúcsból mekkora költséggel érhető el az adott csúcs
	- p: optimális úton melyik csúcsból jutottunk el hozzá
- minimum prioritásos sort használ a d(v) értékekkel
- minden csúcs rendelkezik három állapottal (nem elért, elért, kész)
	- még nem kész csúcsokat rakjuk a prior. súlyba
- Amikor egy csúcs kikerül a sorból, akkor oda már vezet legrövidebb út
- ha a sorból olyan csúcs kerül ki, melyre d(u)=végtelen, akkor nem érhető el a start csúcsból

1. s startcsúcsát súlyát 0-ra állítjuk
2. kövi lépéseket addig ismételjük míg a konténerünk üres nem lesz
3. kivesszük a sor legjobb (u) elemét és "kész"-re állítjuk
4. ha egy gyerekcsúcs (v) nem kész, és jelenleg hozzávezető út súlya kisebb, mint az eddigi, akkor: a szülőjét u-ra állítjuk (p(v)=u) és súlyát frissítjük (d(v)=d[u]+d(u,v))
5. a többi csúcsot kihagyjuk

![[Pasted image 20260519100110.png|451]]


**Műveletigény**
- függ a prior. sor implementációjától (most mininmum kupac)
- n = |G.V|, m = |G.E|
- MT(n,m) eleme O((n+m)*logn)
- mT(n,m) eleme theta(n)

**Alkalmazás**
- Google Maps
- Social media oldalak ismerősök ajánlásához
- OSPF routing protokoll
- 