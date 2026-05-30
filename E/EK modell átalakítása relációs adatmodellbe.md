Az egyed-kapcsolat (ER) modell átalakítása relációs sémává egy strukturált folyamat. Íme a főbb lépések:

**1. Egyedek (Entities) átalakítása:**
• Minden erős egyedből egy külön tábla (reláció) lesz.
• Az egyed attribútumai a tábla oszlopai lesznek.
• Az egyed elsődleges kulcsa a tábla elsődleges kulcsa (Primary Key, PK) lesz.

**2. Gyenge egyedek (Weak Entities) átalakítása:**
• A gyenge egyedből is külön tábla lesz.
• Az oszlopai a saját attribútumai, plusz a hozzá tartozó erős egyed (tulajdonos) elsődleges kulcsa.
• A tábla elsődleges kulcsa a saját parciális kulcsának és az erős egyed elsődleges kulcsának kombinációja lesz.
• Az erős egyed elsődleges kulcsa idegen kulcs (Foreign Key, FK) lesz a gyenge egyed táblájában.

**3. Kapcsolatok (Relationships) átalakítása:**
• 1:1 (Egy-az-egyhez) kapcsolat:
 • Az egyik tábla elsődleges kulcsa bekerül a másik táblába idegen kulcsként. Érdemes abba a táblába tenni, amelyik teljesen részt vesz a kapcsolatban (total participation).
  • A kapcsolat saját attribútumai is abba a táblába kerülnek, ahová az idegen kulcs.
• 1:N (Egy-a-többhöz) kapcsolat:
  • Az "1" oldal (szülő) táblájának elsődleges kulcsa bekerül az "N" oldal (gyermek) táblájába idegen kulcsként.
  • A kapcsolat saját attribútumai is az "N" oldal táblájába kerülnek.
• M:N (Több-a-többhöz) kapcsolat:
  • Egy új, külön táblát kell létrehozni a kapcsolatnak (kapcsolótábla).
  • Ennek a táblának az oszlopai a kapcsolatban részt vevő mindkét egyed elsődleges kulcsai, plusz a kapcsolat saját attribútumai.
  • A kapcsolótábla elsődleges kulcsa a két idegen kulcs kombinációja lesz.

**4. Többértékű attribútumok (Multivalued Attributes) átalakítása:**
• A többértékű attribútumból egy új tábla lesz.
• Az oszlopai az attribútum értéke és annak az egyednek az elsődleges kulcsa (idegen kulcsként), amelyhez tartozik.
• A tábla elsődleges kulcsa a két oszlop kombinációja.

**5. Összetett attribútumok (Composite Attributes):**
• Csak az összetett attribútum egyszerű (rész) attribútumai kerülnek be a táblába oszlopként. Az összetett attribútum neve nem lesz oszlop.

**Összefoglalva a kulcsokat:**
• Elsődleges kulcs (PK): Egyértelműen azonosítja a rekordot a táblában. Aláhúzással jelöljük.
• Idegen kulcs (FK): Egy másik tábla elsődleges kulcsára hivatkozik, megteremtve a kapcsolatot. Szaggatott aláhúzással vagy (FK) jelöléssel jelezzük.t

**6. Alosztály átírása**

Objektumorientált (OO) leképezés

Itt **csak az alosztályokból lesz tábla**, a szuperosztályból nem készítünk külön relációt.

- **Hogyan működik?** Minden alosztály kap egy saját relációs sémát (táblát). Ezek a táblák tartalmazzák az alosztály saját (specifikus) attribútumait, **és** megöröklik a szuperosztály összes attribútumát is. A kulcs a szuperosztály kulcsa lesz.
    
- **Példa:** `Személy(SSZ, Név)` a szuperosztály, alosztályai a `Diák(Átlag)` és `Tanár(Fizetés)`.
    
    - Eredmény: `Diák(SSZ, Név, Átlag)` és `Tanár(SSZ, Név, Fizetés)`.
        
- **Mikor ideális?** Ha a hierarchia _teljes_ (minden egyed beletartozik legalább egy alosztályba) és _diszjunkt_ (egy egyed nem lehet egyszerre több alosztály tagja).
    
- **Hátránya:** Ha egy egyed több alosztályba is beletartozik, akkor az adatai (pl. a Név) redundánsan, több táblában is szerepelni fognak.
    

Egyed-Kapcsolat (ER) leképezés

Itt **a szuperosztály és minden alosztály is külön táblát kap**.

- **Hogyan működik?** A szuperosztály relációja tartalmazza a közös attribútumokat (beleértve az elsődleges kulcsot). Az alosztályok relációi csak az alosztály-specifikus attribútumokat tartalmazzák, valamint a szuperosztály elsődleges kulcsát, ami itt külső kulcsként (Foreign Key) funkcionál.
    
- **Példa:**
    
    - Eredmény: `Személy(SSZ, Név)`, `Diák(SSZ, Átlag)`, `Tanár(SSZ, Fizetés)`. _(A Diák és Tanár táblákban az SSZ külső kulcs a Személy táblára)._
        
- **Mikor ideális?** Ez a legrugalmasabb megoldás. Tökéletes, ha egy egyed egyszerre több alosztálynak is tagja lehet (átfedő alosztályok), vagy ha nem minden egyed tartozik alosztályba (részleges hierarchia).
    
- **Hátránya:** Az adatok lekérdezéséhez (pl. egy diák neve és átlaga egyszerre) mindig táblákat kell összekapcsolni (`JOIN` művelet), ami lassíthatja a lekérdezéseket.
    

Nullértékes leképezés

Itt az egész hierarchiát **egyetlen nagy, közös táblába** vonjuk össze.

- **Hogyan működik?** Létrehozunk egyetlen relációt, amely tartalmazza a szuperosztály és **az összes** alosztály minden attribútumát.
    
- **Mi történik a hiányzó adatokkal?** Ha egy egyed nem tagja valamelyik alosztálynak, akkor az ahhoz tartozó specifikus attribútumok helyére `NULL` (üres) érték kerül.
    
- **Típusjelző (Diszkriminátor) oszlop:** Gyakran kiegészítik egy extra oszloppal (pl. `Típus`), ami megmondja, hogy az adott sor melyik alosztály(ok)ba tartozik (pl. "D" mint diák, "T" mint tanár).
    
- **Példa:**
    
    - Eredmény: `Személy(SSZ, Név, Típus, Átlag, Fizetés)`.
        
    - Ha valaki csak diák, akkor a _Fizetés_ oszlopában `NULL` lesz.
        
- **Mikor ideális?** Ha kevés alosztály van, és azoknak csak nagyon kevés saját attribútumuk van. Nincs szükség `JOIN` műveletekre, a keresés nagyon gyors.
    
- **Hátránya:** Ha sok alosztály van sok specifikus tulajdonsággal, a tábla tele lesz memóriát/tárhelyet pazarló `NULL` értékekkel (ritka/sparse tábla).