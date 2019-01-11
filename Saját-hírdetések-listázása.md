Alapvetően két típusú hirdetésről beszélhetünk, a felhasználó hirdetéseiről és a mások hirdetéséről. 
Minden hirdetés esetében elmentjük az adatbázisban, hogy ki készítette a hirdetést. Ahogy már a **Hirdetések listázása** fejezetben beszéltük a felhasználó csak az olyan hirdetéseket láthatja, amelyek számára megjeleníthetőek. Ezen belül azonban el szerettük volna különíteni a saját hirdetéseket is valamilyen formában.

### Algoritmus
Minden listaelem layout-ja egyforma. Tehát az összes elem tartalmazza az "Ez az ön hirdetése" üzenetet. Alapértelmezetten ez az üzenet viszont _INVISIBLE_-re van állítva. Ha egy olyan elemet találunk, amelynél az adatbázisban a userID mező megfelel az éppen bejelentkezett felhasználó ID-val, akkor ezt a _textboxot __VISIBLE_-re állítjuk. Ezt az algoritmust az AdsListAdapter-ben implementáltuk le.
