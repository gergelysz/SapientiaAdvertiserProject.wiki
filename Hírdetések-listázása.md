## Hírdetések listázása
### Algoritmus
A hírdetések listázása funkcionalitást a HomeFragment nevezetű fragmentben kezdjük. Lekérdjük az adatbázisban levő összes documents-et az Ads collection-ból. Ezeken a lekért hirdetéseken végig megyünk és a számunkra megfelelőket betesszük egy listába. Ezt a listát adsList-nek nevezzük. 
Az adatbázisból lekért elemek jelenleg még _DocumentSnapshot_ típusúak. Előszőr átalakítjuk _Ad típussá_. Az _Ad_ típus egy általunk létrehozott típus, amelyet a következő képet láthatunk.
![adclass](https://user-images.githubusercontent.com/40886833/51037365-abae3f80-15b8-11e9-92d4-77b59cadc35c.png). 

Miután átalakítottuk a számunkra megfelelő típussá, tesztelnünk kell, hogy az adott hirdetés meg kell-e jelenjen a felhasználó számára. Az adatbázisban eltárolunk egy _visibilityRight__ nevű mezőt. Ez arra szolgál, hogy az adott hirdetést ki láthatja. Így megkülönböztethetünk különböző kódokat
* **null** ezt a hirdetést bárki láthatja, nincsen beállítva rá korlátozás
* **0** ezt a hirdetést is bárki láthatja
* **-1** ezzel a kóddal ellátott hirdetés el van rejtve. Ez azt jelenti, hogy csak a hirdetés tulajdonosa láthatja. Ha ilyen kódú hirdetéssel találkozunk, le kell teszteljük, hogy a hirdetés _userId__-ja megegyezik e az éppen belépett felhasználó ID-val. Ha igen, ez a hirdetés látható lesz a felhasználó számára. Ha nem, akkor a hirdetés nem lesz látható
* **-2** törölt hirdetést jelent. Ezt a hirdetést senki se láthatja, ezeket a hirdetéseket nem tudja visszahozni egy felhasználó sem.
* **-3** jelentett hirdetés. Ezeket sem láthatja senki, ameddig a jelentés elbírálása meg nem történik.

![listazas](https://user-images.githubusercontent.com/40886833/51037960-79054680-15ba-11e9-8710-7970ce811a0f.png)
A képen látható a listához adás algoritmusa.

### Megjelenítés
A következő képen látható a hirdetések listázásának a kinézete.
![50289646_527854741041849_4017171371095228416_n](https://user-images.githubusercontent.com/40886833/51038840-d39fa200-15bc-11e9-8441-09c212f23598.jpg)

A listához **RecyclerView**t használtunk, hogy gyorsítsuk az alkalmazást. Látható, hogy az applikációnk a felhasználó saját hirdetéseinél megjelenik az "Ez az ön hirdetése" üzenet. Ezt a funkcionalitást a Saját hirdetések listázása cím alatt részletezzük.
Megvalosítottuk a jelentés funkcionalitást is, ahogy a képen látható, ezt a Hirdetés jelentése alatt fejtjük ki.

 

