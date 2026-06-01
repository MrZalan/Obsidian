- minimális feszítőfa: ==egy összefüggő, irányítatlan gráfban található legkisebb élsúlyú feszítőfa==
- feszítőfa: ==egy olyan fa, ami a gráf összes csúcsát tartalmazza és élei az eredeti gráf élei közül valók==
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
![[Pasted image 20260519100741.png]]
