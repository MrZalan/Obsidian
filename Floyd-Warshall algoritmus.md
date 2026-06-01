- ==adott **élsúlyozott gráf minden rendezett csúcspárjára** a két csúcs közti **legrövidebb út** megkeresése==
- Irányított gráf esetén megengedünk negatív éleket, negatív összsúlyú köröket azonban nem
- irányítatlan esetben negatív éleket sem engedünk meg
- ==csúcsmátrixos [[Gráf ábrázolás]]-ra épül==
- ==**Megengedünk negatív élsúlyokat, de negatív összsúlyú köröket nem**==
- D mátrix: Dij az i és j csúcs közti optimális út hosszát tartalmazza
- p mátrix: közvetlen megelőző csúcsokat tároljuk
	- pij az i és j csúcs között vezető optimális úton, j csúcs közvetlen megelőzőjét tartalmazza
- optimális utakat belső csúcsok mentén keresünk
	- <v1,v2,...,vk>út  minden v1-től és vk-tól különböző csúcs

**Működése**
- minden lépésben felrajzoljuk a mátrixokat
- ha a gráf irányítatlan, akkor a mátrixok a főátlóra szimmetrikusak
- A k-adik lépésben végigmegyünk D mátrix celláin, és megnézzük, hogy az  (i,j) cella esetén  (i,k) és  (k,j) cellák összege optimálisabb-e, ha igen, akkor módosítjuk az értékét
- k-adik lépésben a k.adik oszlop és sor soha nem változik meg
![[Pasted image 20260519145217.png|317]]


**Műveletigény**
- MT(n) eleme theta(n^3)
- mT(n) eleme theta(n^2)