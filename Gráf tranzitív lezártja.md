- egy **irányított vagy irányítatlan gráfban honnan hova lehet eljutni**
- eljutás módja és **költsége** most **nem érdekes**
- tranzitív lezárt: 
	![[Pasted image 20260519145834.png|283]]
- tranzitív lezárthoz Warshall algoritmus
	- nn-es logikai mátrixot használunk
	- ij értéke igaz (1) ha az i és j címkéjű csúcsok között vezet út
	![[Pasted image 20260519150413.png|218]]
	

**Műveletigény**
- futási idő ugyanúgy theta(n^3)
- de logikai műveletek gyorsabbak és kisebb tárigényűek