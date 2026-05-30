- előfeltétele hogy egy [[DAG]] gráfban nincs s-ből elérhető irányított kör, így negatív kör sem

**Működése**
- elkészítjük a gráf egy topologikus rendezését [[Mélységi bejárás]] segítségével
- befejezési idők szerinti sorrendben berakjuk a csúcsokat egy verembe
- **kiterjesszük a csúcsokat a topologikus rendezésnek megfelelő sorrendben**

**Műveletigény**
- n = |G.V|, m = |G.E|
- MT(n,m) eleme theta(n+m)
- mT(n,m) eleme theta(n)