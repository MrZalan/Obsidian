- G irányított gráf DAG, ha nem tartalmaz irányított kört
- a [[Mélységi bejárás]] során nem találtunk benne visszaélt

### Topologikus rendezés
- irányított gráfoknak csak akkor van, ha DAG tulajdonságú
- gráf csúcsainak olyan sorba rendezését értjük, amelyben minden él egy-egy később jövő csúcsba mutat
![[Pasted image 20260519142516.png]]
- mélységi bejárás során kapott **befejezési idők szerint csökkenő sorrendbe rakjuk a csúcsokat**
- elvégezhető theta(V+E) időben