Íme a teljes, mindenre kiterjedő Markdown formátumú felkészülési jegyzet. Ebbe beleépítettem a tanárod összes javítását, a diákhoz tartozó mondandót, a feltett lehetséges kérdéseket, a jövőbeli fejlesztéseket, és egy **külön részletes fogalomtárat**, ami segít, hogy magabiztosan tudd elmagyarázni a mögöttes technológiákat.

# TDK Prezentációs Felkészülési Jegyzet

## I. Az Előadás Felépítése és Vázlata (Mondandó diánként)

### 1. Címdia

- **Vizuális tartalom:** A dolgozat címe, neved, affiliációd, e-mail címed, témavezetők.
    
- **Mondandó:** Üdvözöld a zsűrit és a hallgatóságot. Mutatkozz be (Horváth Zalán, ELTE IK, programtervező informatikus BSc). Ismertesd a dolgozatod címét, és említsd meg a témavezetőidet.
    

### 2. Motiváció és Célkitűzés

- **Mondandó:** A gépi tanulásban a képek vagy szövegek reprezentálására sűrű vektorokat használunk, de ezek gyakran **fekete dobozként** (külön írva!) működnek, nehezen értelmezhetőek az ember számára. A biológiai agy ezzel szemben **ritka kódolást** (sparse coding) alkalmaz, ahol egyszerre csak a neuronok töredéke aktív. A kutatásom célja egy olyan vektoralapú keresőrendszer fejlesztése, ami ezen ritka hálózatokat veti össze a sűrű rendszerekkel orvosi képkeresési feladatokon.
    

### 3. A rendszer áttekintése (Pipeline) - _[ÚJ DIA]_

- **Mondandó:** Mielőtt belemegyünk a modellekbe, nézzük meg, mit is csinál a szoftver! A bemenet egy kép (pl. egy röntgen), amiből a kiválasztott neurális háló egy látens vektort generál. Ezt a vektort az adatbázisban indexeljük. Lekérdezéskor egy új képet adunk a rendszernek, és az a hasonlósági metrikák alapján visszaadja a leginkább hasonló korábbi mintákat/betegeket.
    

### 4. Spiking Neural Networks (SNN) - _[ÚJ DIA]_

- **Mondandó:** A kutatásom legmodernebb vonala a Spiking Neural Network (SNN). A hagyományos hálókkal ellentétben – amik folytonos értékekkel dolgoznak – az SNN a **temporális ritkaságot** használja: a neuronok diszkrét időpontokban tüzelnek (spike). Az információ a tüzelések időzítésében kódolódik. Ennek hatalmas jövőbeli potenciálja van: neuromorf hardvereken nagyságrendekkel energiahatékonyabb. A dolgozatban a LIF (Leaky Integrate-and-Fire) modellt alkalmaztam.
    

### 5. Vizsgált Adathalmazok

- **Mondandó:** A modellek kiértékeléséhez három adathalmazt használtam: az alap MNIST-et (számjegyek), valamint két orvosi csomagot: a PneumoniaMNIST-et (tüdőgyulladás vs. egészséges) és a BreastMNIST-et (mammográfiai felvételek).
    

### 6. Vizsgált Architektúrák

- **Mondandó:** Három modellcsaládot vizsgáltam: a Mushroom Body SNN-t, különböző gráftopológiákra épülő Echo State Networköket, és összehasonlítási alapként konvolúciós hálókat. Mindegyiket hiperparaméter optimalizáción (MLflow, Optuna) engedtem át a maximális teljesítmény érdekében.
    

### 7. Mushroom Body SNN modell

- **Mondandó:** Ez az ecetmuslica (Drosophila) szaglásalapú tanulásáért felelős agyi régióját modellezi. A bemeneti projekciós neuronok (PN) egy hatalmas Kenyon-sejt (KC) populációba vetítenek, ami dimenziónövelést végez. A ritka kódolást egy globális gátló neuron (GGN) biztosítja. A tanulás jutalmazás-alapú (R-STDP) mechanizmussal történt, GPU-n, PyGeNN segítségével.
    

### 8. Echo State Network modellek

- **Mondandó:** Az ESN egy rögzített, véletlenszerű rekurrens magra (reservoir) épül. Három gráftopológiát vizsgáltam: Erdős-Rényi, Barabási-Albert, és a **Watts-Strogatz**. A Watts-Strogatz modellről fontos tudni, hogy a kisvilág-tulajdonság (az átlagos úthossz logaritmikusan skálázódik a csúcsokkal) mellett megőrzi a magas tranzitivitást (klaszterezettséget) is. Az ESN-nél csak a kimeneti réteg tanítható, ahol SoftShrink aktivációval értem el a vektorok ritkítását.
    

### 9. Konvolúciós neuronhálók

- **Mondandó:** Ezek jelentik a sűrű "fekete doboz" összehasonlítási alapot. A képi jellemzőket kinyerve a pixeleket egy tömör, folytonos látens térbe transzformálják (pl. ResNet, VGG alapokon).
    

### 10. Keresési Logikák

- **Mondandó:** A sűrű indexelésnél a folytonos vektortérben FAISS algoritmussal (koszinusz, L2 távolság) keresünk. A ritka indexelés esetében a képek konkrét _aktív neuronazonosítók halmazai_. Kezdetben egy invertált SQLite indexelést használtam halmazalapú (Jaccard, Overlap) metrikákkal, majd a sebesség növelésére integráltam az NMSLIB HNSW gráfalapú keresőjét.
    

### 11. Szoftver (és Interpretálhatóság)

- **Mondandó:** A szoftver interaktívan jeleníti meg a visszakeresett találatokat és a látens teret (UMAP). Itt látszik a ritka kódolás legnagyobb előnye, az **interpretálhatóság**: a hasonlóság nem egy elvont távolság, hanem konkrét, vizuálisan visszakövethető közös aktív neuronok jelenléte.
    

### 12. Eredmények

- **Mondandó:** Klasszifikációban a sűrű CNN modellek a legjobbak. Azonban az ESN modellek szorosan megközelítik ezt a teljesítményt. A keresési idők terén az SQLite JOIN műveletei lassúak, de az NMSLIB integrációjával a ritka indexelés is versenyképessé tehető a FAISS-szal szemben.
    

### 13. Összegzés

- **Mondandó:** Bár a CNN-ek a legpontosabbak, a ritka architektúrák (SNN, ESN) sokkal magasabb interpretálhatóságot és transzparenciát kínálnak. Megfelelő gráfalapú indexeléssel a sebességük is versenyképes alternatívává teszi őket az orvosi rendszerekben.
    

### 14. Elköszönés

- **Vizuális tartalom:** "Köszönöm a figyelmet!", Neved, Affiliációd, E-mail címed. (Ez a dia marad kint a kérdések alatt).
    

## II. Fogalomtár a felkészüléshez (Részletes magyarázatok)

Értsd meg mélyen ezeket a fogalmakat, hogy bármilyen kérdésre magabiztosan tudj válaszolni!

### 1. Leaky Integrate-and-Fire (LIF) modell

Az SNN-ek egyik leggyakoribb neuronmodellje, amely az idegsejtek működését elektronikusan, egy kondenzátor és egy ellenállás segítségével írja le.

- **Integrate (Integrálás):** Amikor a neuron bemeneti jelet (áramot) kap a szinapszisokon keresztül, a membránpotenciálja (feszültsége) elkezd növekedni. Mintha egy poharat töltenél vízzel.
    
- **Leaky (Szivárgás):** Ha nem érkezik elég gyorsan a bemenet, a feszültség elkezd visszacsökkenni (szivárogni) a nyugalmi szintre. (A pohár alján van egy kis lyuk). Ezért fontos a bemenetek _időzítése_.
    
- **Fire (Tüzelés):** Ha a membránpotenciál elér egy kritikus küszöböt ($V_{thresh}$), a neuron "kifakad", azaz generál egy feszültségcsúcsot (spike-ot), amit továbbít a többi neuronnak. Ezután a feszültség visszaesik az alapállapotba (reset), és egy rövid ideig a neuron nem képes újabb tüzelésre (refrakter periódus).
    

### 2. Reward-Modulated STDP (R-STDP)

A szinaptikus súlyok (a neuronok közötti kapcsolatok erőssége) tanulási mechanizmusa a Mushroom Body modellben.

- **STDP (Spike-Timing-Dependent Plasticity):** Az az elv, hogy ha a pre-szinaptikus neuron _éppen azelőtt_ tüzel, mielőtt a poszt-szinaptikus neuron is tüzelne, a kapcsolatuk erősödik (mert ok-okozati viszony van köztük). Ha fordítva történik, a kapcsolat gyengül.
    
- **Reward (Jutalmazás):** Sima STDP esetén a hálózat magától (felügyelet nélkül) tanul. Az R-STDP bevezet egy harmadik tényezőt (a jutalmat vagy büntetést). Amikor a két neuron megfelelő sorrendben tüzel, csak egy "jogosultsági nyom" (eligibility trace) jön létre, ami lassan halványul. Ha ezalatt az időablak alatt megérkezik a "jutalom" jel (pl. mert a hálózat jól ismerte fel a képet), akkor a nyom átalakul tényleges súlynövekedéssé. Ez biológiailag a dopamin hatásának felel meg.
    

### 3. Echo State Network (ESN)

A Rekurrens Neurális Hálózatok (RNN) egy speciális, nagyon gyorsan tanítható formája (a Reservoir Computing családba tartozik).

- **A Reservoir (Mag):** Egy fix, véletlenszerűen összekötött neuronhálózat. Amikor adat érkezik bele, az egy dinamikus "visszhangot" (echo) kelt a hálózatban a rekurrens (visszacsatolt) kapcsolatok miatt. Ez egyfajta beépített rövidtávú memória, ami a bemenetet egy sokkal magasabb dimenziós (lineárisan jobban szeparálható) térbe képezi le.
    
- A lényeg: **Ezt a belső magot egyáltalán nem tanítjuk!** A súlyai fixek maradnak.
    
- **A Readout (Kimenet):** Csak a reservoir-ból kivezető legutolsó, egyszerű lineáris réteget tanítjuk (pl. lineáris regresszióval), ami elképesztően felgyorsítja a tanulást a hagyományos RNN-ekhez képest.
    

### 4. Gráftopológiák és a Kisvilág (Small-World) tulajdonság

Az ESN reservoir magjának szerkezetét határozzák meg:

- **Erdős-Rényi:** Egy teljesen véletlen gráf. Minden lehetséges él egy fix $p$ valószínűséggel létezik vagy nem létezik. A csúcsok fokszáma haranggörbét (binomiális/Poisson eloszlást) követ. Nincsenek benne "gócpontok".
    
- **Barabási-Albert:** Skálafüggetlen (scale-free) hálózat. Úgy jön létre, hogy a hálózat növekedésekor az új csúcsok nagyobb valószínűséggel kötnek be azokhoz a csúcsokhoz, amiknek már amúgy is sok kapcsolatuk van (preferenciális kapcsolódás - "a gazdag gazdagabb lesz"). Így jönnek létre az elosztó központok, az ún. _hubok_ (mint a repülőtereknél vagy az interneten).
    
- **Watts-Strogatz:** Kifejezetten a kisvilág jelenség modellezésére hozták létre. Egy szabályos rácsból (pl. gyűrűből) indul, ahol mindenki a közvetlen szomszédait ismeri (nagy a _tranzitivitás/klaszterezettség_, azaz "a barátom barátja is az én barátom"). Ezután véletlenszerűen néhány élt átkötnek távoli csúcsokhoz (rövidítések).
    
- **A Kisvilág (Small-World) tulajdonság pontos definíciója:** A hálózat bármely két csomópontja között meglepően rövid az átlagos távolság. Matematikailag: az átlagos úthossz a hálózatban lévő csúcsok számának _logaritmusával_ skálázódik ($L \propto \log N$). _Fontos (a tanárod javítása miatt): A kisvilág tulajdonság definíciójába a tranzitivitás (klaszterezettség) nem tartozik bele, azt csak a WS modell tudja extraként!_
    

### 5. FAISS (Facebook AI Similarity Search)

A sűrű vektorok (pl. CNN kimenetek) gyors keresésére szolgáló algoritmuscsalád.

- Mivel a sűrű vektorok minden eleme egy lebegőpontos szám, a geometriai távolságok (Euklideszi/L2, Koszinusz) kiszámítása az adatbázis minden elemével rettentő lassú (brute-force).
    
- A FAISS ezt úgy gyorsítja fel, hogy az adatteret részekre osztja (pl. K-means clustering segítségével ún. Voronoi cellákra). Amikor keresünk, nem nézi meg az egész adatbázist (Inverted File Index - IVF), csak azokat a cellákat/vektorokat, amik a lekérdezéshez közel esnek. Emellett hardveresen (C++, GPU) is végletekig van optimalizálva.
    

### 6. NMSLIB (HNSW - Hierarchical Navigable Small World) működése

Egy gráfalapú közelítő kereső algoritmus (ANN - Approximate Nearest Neighbor), amit a ritka vektorok gyorsítására használtál a dolgozatod végén.

- Ahelyett, hogy listában tárolná a vektorokat, a HNSW egy **többrétegű gráfot** épít az elemekből.
    
- **Hogyan működik a keresés?** Pontosan úgy, mint az "ugrólisták" (Skip Lists). A legfelső réteg nagyon ritka (csak pár elem van benne). Itt a lekérdezés tesz pár hatalmas "ugrást" az adatterület megfelelő régiója felé (mintha autópályán menne). Ha megtalálta a legközelebbi csúcsot, leereszkedik a következő, sűrűbb rétegre. Itt finomít a pozíción, majd megint leereszkedik. A legalsó réteg (ami az összes adatot tartalmazza) már csak a közvetlen szomszédságban végzi el a lokális, precíz keresést.
    
- Ezért drasztikusan gyorsabb a Jaccard metrikával is, mint az SQLite JOIN műveletei.
    

## III. Lehetséges Kérdések és Válaszok (Q&A)

**1. Kérdés: Miért olyan lassú az SQLite a FAISS-hez képest, ha fordított indexelést használ?**

- **Válasz:** A ritka reprezentációk az adatbázisban több tucat, vagy akár száz aktív neuron azonosítóját jelentik képenként. Bár a fordított indexelés szűkíti a teret, az egyezések (halmazok metszeteinek és unióinak) kiszámítása rengeteg sor szintű `JOIN` műveletet és aggregációt (Jaccard, Overlap) igényel lekérdezésenként, ami egy relációs adatbázisban számításigényes. A FAISS ezzel szemben egy dedikált, C++-ban írt, memóriában tartott, mátrixműveletekre optimalizált könyvtár.
    

**2. Kérdés: A Watts-Strogatz modellnél miért írta a kisvilág tulajdonság mellé a tranzitivitást is a vázlatában?**

- **Válasz:** Ezt szerencsére időközben pontosítottam a dián! Maga a "kisvilág-tulajdonság" (small-world property) szigorúan véve _csak azt jelenti_, hogy a gráfban az átlagos úthossz a csúcsok számának logaritmusával skálázódik. A Watts-Strogatz modell különlegessége azonban az, hogy ezen úthossz rövidülése _mellett_ (amit az átkötésekkel ér el) képes megőrizni a reguláris rácsokra jellemző lokális struktúrát, vagyis a magas klaszterezettséget/tranzitivitást is.
    

**3. Kérdés: Miből adódik az SNN Mushroom Body alacsonyabb klasszifikációs teljesítménye a konvolúciós hálókkal szemben?**

- **Válasz:** Az SNN modell egy biológiailag inspirált, biológiailag plauzibilis felépítést (R-STDP, ritkítás gátlással) alkalmaz egy sekélyebb hierarchiában. A CNN-ek ezzel szemben több konvolúciós rétegen keresztül, tiszta matematikai Backpropagation algoritmussal optimalizálnak végig. A Backprop stabilabb gradiens-áramlást biztosít a konkrét osztályozási feladatra, ami növeli a pontosságot, de a biológiai hűség és az interpretálhatóság feláldozásával jár.
    

**4. Kérdés: Hogyan garantálja, hogy a ritka reprezentáció interpretálhatóbb a sűrű vektoroknál?**

- **Válasz:** A sűrű vektoroknál minden dimenzió egy folytonos, elosztott lebegőpontos szám, aminek nincs közvetlen fizikai vagy képi jelentése (fekete doboz). A ritka kódolásnál a hálózat kimenete _konkrét neuronok indexeinek halmaza_. Ha a lekérdezett kép és a visszaadott kép között nagy a Jaccard hasonlóság, pontosan listázni tudjuk, hogy _mely_ indexű neuronok tüzeltek mindkét képnél. Ezen közös aktív neuronok a bemenet specifikus képi mintázataihoz (pl. élek, kontúrok) köthetők, így az orvos vagy a felhasználó számára a hasonlóság konkrét jellemzőkkel indokolható.
    

## IV. Jövőbeli Fejlesztési Irányok (Kitekintés)

Ha a zsűri megkérdezi, hogyan vinnéd tovább a kutatást, ezekkel a válaszokkal lenyűgözheted őket.

### 1. Fejlettebb Biológiai Tanulási Mechanizmusok az SNN-ben

A jelenleg használt R-STDP (Reward-Modulated STDP) mellett a természet (és a rovarok agya) sokkal finomhangoltabb algoritmusokat alkalmaz:

- **Klasszikus STDP a belső rétegekben:** A gombatest Kenyon-sejtjei (KC) alkalmazhatnának sima (felügyelet nélküli) STDP-t, hogy a bemenet leggyakoribb szerkezeti mintázataira fókuszáljanak, míg a jutalmazás csak a kimeneti (MBON) rétegnél történne.
    
- **Háromtényezős (Three-factor) neuromoduláció:** A biológiai gombatestben a dopamin felel a negatív (büntetés), az oktopamin a pozitív (jutalom) megerősítésért. A jelenlegi R-STDP szétválasztása erre a két külön pályára (eltérő tanulási rátákkal) árnyaltabb súlyfrissítést tenne lehetővé.
    
- **Gátló STDP (iSTDP) és Homeosztatikus plaszticitás:** A Giant Glomerular Neuron (GGN) gátló erejének dinamikus adaptációja (iSTDP), valamint a neuronok tüzelési küszöbének lassan változó, globális skálázása (homeosztázis) megakadályozná, hogy bizonyos neuronok teljesen "elhaljanak" vagy túlzottan dominánssá váljanak.
    
- **Késleltetés alapú tanulás (Axonal Delay Plasticity):** Az idegrendszer a szinaptikus súlyok mellett az impulzusok terjedési sebességét is optimalizálja. Ennek beépítése a modellbe segítené a spike-ok pontosabb szinkronizációját.
    

### 2. Neuromorf Számítástechnika (Neuromorphic Computing)

Ez a legnagyobb hardveres ígéret a jövőre nézve:

- Bár a dolgozatban a szimuláció hagyományos GPU-n futott (a PyGeNN révén), az igazi áttörést a dedikált neuromorf chipek (pl. Intel Loihi, IBM TrueNorth) jelentenék.
    
- Ezek a chipek fizikailag mintázzák a neuronokat és szinapszisokat (nem von Neumann architektúrák).
    
- Mivel az SNN-ben a neuronok csak diszkrét "spike" esetén végeznek számítást (**eseményvezérelt működés**), egy neuromorf hardveren a ritka reprezentáció felépítése nagyságrendekkel kevesebb energiát fogyasztana, mint egy CNN futtatása egy GPU-n. Ez hordozható, diagnosztikai orvosi eszközökben forradalmi újítás lehetne.
    

### 3. Egyéb gyakorlati fejlesztések

- **Komplexebb adathalmazok:** A rendszert érdemes lenne kiterjeszteni a teljes MedMNIST palettára, vagy valós (magasabb felbontású) orvosi adatokra, kiegészítve orvosi metaadatokkal egy hibrid kereséshez.
    
- **Modern alapok:** A konvolúciós (CNN) hálókat ki lehetne egészíteni vagy felváltani Vision Transformerekkel (ViT) a sűrű összehasonlító elemzés során.