**Elemei**
- egyed: entitás
- egyedhalmaz: ~ OOP osztály fogalma (hasonló egyedek összessége)
- attribútum: egyedek tulajdonságai (atomi értékűek)
- kapcsolatok: más egyedhalmazokkal való kapcsolatok
	![[Pasted image 20260520091845.png|382]]
- séma: E(A1,...An) egyedhalmaz séma
	- DOM(Ai): a lehetséges értékek halmaza
- előfordulás: konkrét egyedek
	- E={e1,...,em}
	- ei(k) eleme DOM(Ak) az egyedek halmaza
	- minden attribútumban nem egyezhetnek meg
		- vagyis az összes tulajdonság szuperkulcsot alkot
- K(E1,E2) bináris kapcsolat
- szerepek: élek címkéi

**Kapcsolatok típusai**
*vegyünk hozzá egy K(E1,E2) bináris kapcsolatot alapul*
- sok-egy: K előfordulásaiban minden E1-beli egyedhez legfeljebb 1 E2-beli tartozhat
	- 'egy' oldalát jelzi nyíé
- sok-sok: minden E1-beli egyedhez több E2-beli egyed tartozhat, és fordítva
- egy-egy: minden E1-beli egyedhez legfeljebb egy E2-beli egyed tartozhat és fordítva
	- mindkét végén van nyíl
	- lekerekített nyíl: pontosan egy, azaz minden első halmazbeli entitásnak pontosan egy párja van a második egyedhalmazból

**Egyéb fogalmak**
- alosztály: speciális eset, háromszög jelöli
	- egyedeknek minden alosztályban vannak reprezentánsai, amihez hozzátartoznak
	- ha az e egyed szerepel egy alosztályban, akkor e szerepel az ősosztályban is
- kulcs: az attribútumoknak egy olyan halmaza, amelyekre nem létezhet két olyan egyed, amelyek a kulcsattribútumok mindegyikén azonos értéket vennének fel
	- aláhúzással jelöljük
	- öröklődési hierarchiában csak a gyökér egyedhalmaznak lehet kulcsa
		- ez lesz a hierarchiában szereplő többi alosztálynak is a kulcsa
	![[Pasted image 20260520094525.png]]
	
- gyenge egyedhalmaz: ahhoz hogy E egyedhalmaz elemeit azonosítsuk, egy vagy több, E-ből induló sok-egy kapcsolatot követve a kapcsolódó egyedek kulcsértékeire is szükségünk van
	- dupla téglalap jelzi
	![[Pasted image 20260520094505.png]]

**Tervezési alapelvek**
- valósághű modellezés: megfelelő tulajdonságok tartozzanak az egyedosztályokhoz
- redundancia elkerülése: ugyanazt a dolgot ne tüntessük fel többféle módon
- egyszerűség: fölöslegesen ne vegyünk fel egyedosztályokat
- tulajdonságú vagy egyedosztály: ha tudunk osztály helyett tulajdonságot vegyünk fel