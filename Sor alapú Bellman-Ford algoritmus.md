- ==előfeltétele, hogy nincs s-ből elérhető negatív kör==
- irányított gráf esetén lehetnek negatív súlyú élek
- szélességi bejárás speciális módosulata
- ==Irányítatlan gráf esetén az algoritmus akkor ad megoldást, ha a gráf **nem tartalmaz a start csúcsból elérhető negatív súlyú élt**==
- ==irányított esetben azonban megengedett a negatív súlyú él, de a start csúcsból elérhető **negatív összsúlyú kör nem**==
- képes felismerni, ha van a gráfban a start csúcsból elérhető negatív összsúlyú kör és ekkor az algoritmus leállítható

**Működése**
- csúcsokhoz címkéket rendelünk:
	- d: start csúcsból mekkora költséggel érhető el az adott csúcs
	- e: hány él kell ahhoz, hogy eljussunk az adott csúcsba a start csúcsból
	- p: az optimális úton melyik csúcsból jutottunk el hozzá, (szülője)
- sort használ
- **bármelyik csúcs többször is visszakerülhet a sorba**
- ha valamely e(u)=n, akkor negatív összsúlyú kört találtunk
- menet:
	- 0.menet: start csúcs feldolgozása
	- (i+1).menet: az i-edik menet végén a sorban lévő csúcsok feldolgozása
1. startcsúcs súlyát állítsuk 0-ra
2. n-1 iterációban menjünk végig az összes csúcson; minden csúcsot (u) vessünk össze minden csúccsal (v); ha olcsóbb utat találtunk v-be akkor frissítjük a súlyát (d[v]=d[u]+d(u,v)) és szülőjét (p(v)=u)
3. ha az n-edik iterációban is történt módosítás, negatív kör van a gráfban
![[Pasted image 20260519141827.png|278]]


**Műveletigény**
- MT(n) eleme O(n*m)

**Alkalmazás**
- távolságvektoros változatát számítógépes hálózatoknál routing protokollok
- ARPANET útválasztó algoritmusa volt