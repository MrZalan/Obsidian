- adott gráf s kezdőcsúccsal
- módszeresen megvizsgálja a gráf éleit -> rátalál minden s-ből elérhető csúcsra
- ==a legrövidebb utak feszítőfáját adja meg== -> csak a távolság számít a súly nem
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
![[Pasted image 20260519091452.png]]

**Műveletigény**
- n = |G.V|, m = |G.E|
- MT(n, m) eleme theta(n+m)
- mT(n, m) eleme theta(n)

**Alkalmazásai**
- két u és v csomópont közötti legrövidebb út keresése (út hosszát élek számával mérve)
- Cuthill-McKee-hálószámozás
- Bináris fa szerializációja/deszerializációja
- egy páros gráf kétoldalúságának tesztelése