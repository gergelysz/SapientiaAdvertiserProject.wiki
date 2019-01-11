## Részletek
Külön a projekt specifikációja nem kérte, de mi szükségét éreztük egy olyan Fragment létrehozásának, amely a lista elemek rákattintásával jön elő. Itt olvashatjuk el a hosszabb leírást, itt törölhetjük vagy rejthetjük el a hirdetésünket illetve itt oszthatjuk meg. 


Ezt egésszében a DetailsFragment-ben valósítottuk meg. A következő képen láthatjuk a kinézetét. 

### Algoritmus
Nehézséget okozott számunkra a fragment betöltése és az adatok megfelelő átvitele. 
A lista elem megnyomásával előszőr is az AdsListAdapterben a lista elemen levő onClick metódus hívodik meg.
