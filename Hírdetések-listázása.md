## Hírdetések listázása

A hírdetések listázása funkciónalitást a HomeFragment nevezetű fragmentben kezdjük. Lekérdjük az adatbázisban levő összes documents-et az Ads collection-ból. Ezeken a lekért hírdetéseken végig megyünk és a számunkra megfelelőket betesszük egy listába. Ezt a listát adsList-nek nevezzük. 
Az adatbázisból lekért elemek jelenleg még _DocumentSnapshot_ típusúak. Előszőr átalakítjuk _Ad típussá_. Az _Ad_ típus egy általunk létrehozott típus, amelyet a következő képet láthatunk.
