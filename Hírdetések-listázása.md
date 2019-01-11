## Hírdetések listázása
### Algoritmus
A hírdetések listázása funkciónalitást a HomeFragment nevezetű fragmentben kezdjük. Lekérdjük az adatbázisban levő összes documents-et az Ads collection-ból. Ezeken a lekért hírdetéseken végig megyünk és a számunkra megfelelőket betesszük egy listába. Ezt a listát adsList-nek nevezzük. 
Az adatbázisból lekért elemek jelenleg még _DocumentSnapshot_ típusúak. Előszőr átalakítjuk _Ad típussá_. Az _Ad_ típus egy általunk létrehozott típus, amelyet a következő képet láthatunk.
![adclass](https://user-images.githubusercontent.com/40886833/51037365-abae3f80-15b8-11e9-92d4-77b59cadc35c.png). 

Miután átalakítottuk a számunkra megfelelő típussá, tesztelnünk kell, hogy az adott hírdetés meg kell-e jelenjen a felhasználó számára. Az adatbázisban eltárolunk egy _visibilityRight__ nevű mezőt. Ez arra szolgál, hogy az adott hírdetést ki láthatja. Így megkülönböztethetünk különböző kódokat
* **null** ezt a hírdetést bárki láthatja, nincsen beállítva rá korlátozás
* **0** ezt a hírdetést is bárki láthatja
* **-1** ezzel a kóddal ellátott hírdetés el van rejtve. Ez azt jelenti, hogy csak a hírdetés tulajdonosa láthatja. Ha ilyen kódú hírdetéssel találkozunk, le kell teszteljük, hogy a hírdetés _userId__-ja megegyezik e az éppen belépett felhasználó ID-val. Ha igen, ez a hírdetés látható lesz a felhasználó számára. Ha nem, akkor a hírdetés nem lesz látható
* **-2** törölt hírdetést jelent. Ezt a hírdetést senki se láthatja, ezeket a hírdetéseket nem tudja visszahozni egy felhasználó sem.
* **-3** jelentett hírdetés. Ezeket sem láthatja senki, ameddig a jelentés elbírálása meg nem történik.

![listazas](https://user-images.githubusercontent.com/40886833/51037960-79054680-15ba-11e9-8710-7970ce811a0f.png)
A képen látható a listához adás algoritmusa.

### Megjelenítés
A következő képen látható a hírdetések listázásának a kinézete.

 

