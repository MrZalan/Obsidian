- algebra: műveleteket és atomi operandusokat tartalmaz
- relációs algebra: lehetővé teszi kifejezések megfogalmazását az atomi operandusokon és az algebrai kifejezéseken végzett műveletek alkalmazásával kapott relációkon

**Műveletek**
- Halmazműveletek: unió, metszet különbség
- Projekció: adott relációt vetít le az alsó indexben szereplő attribútumokra
- Kiválasztás: kiválasztja az argumentumban szereplő reláció azon sorait, amelyek eleget tesznek az alsó indexben szereplő feltételnek
- Természetes összekapcsolás: azon sorpárokat tartalmazza R-ből és S-ből amelyek R és S azonos attribútumain megegyeznek
- Átnevezés

- monotonitás: Egy relációkon értelmezett operátor akkor monoton (monotone), ha bármelyik argumentumrelációhoz egy újabb sort hozzávéve az eredmény tartalmazza az összes olyan sort, amelyet addig tartalmazott és esetleg újabb sorokat is
- kifejezés kiértékelése: összetett kifejezést kívülről befelé haladva átírjuk kiértékelő fává, levelek: elemi kifejezések
		![[Pasted image 20260520111112.png]]

**Relációs algebra kiterjesztése**
- ismétlődések megszüntetése: select distinct
- csoportosítás: group by
- összesítő műveletek: sum, count, min, max, avg
	- a lista valamennyi eleme a következők egyike:
		- a reláció egy attribútuma: ez az attribútum egyike a csoportosító attribútumoknak (GROUP BY után jelenik meg)
		- a reláció egyik attribútumára alkalmazott összesítő operátor
- vetítési művelet kiterjesztése
- rendezési művelet: order by
- külső összekapcsolások: left, right, full outer join
	- hiányzó helyekre NULL értékek