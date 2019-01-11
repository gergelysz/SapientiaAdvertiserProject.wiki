Új hírdetés felvitele
Foggalmam sincs
Valaki egészítse ki
A kép feltöltését megírom -- Boróka


### Kép feltöltése
Az alkalmazásunk képek feltöltésére is alkalmas. Először a **Kép kiválasztása** gomb lenyomásával érhetjük el a gallériánkat. Ilyenkor megjelenik a kép ahogy a következő képen is láthatjuk.
![50295311_607651546351925_1603840706445574144_n](https://user-images.githubusercontent.com/40886833/51039766-9b995e80-15be-11e9-9534-85614a054a36.jpg)

**Algoritmus**
Ezt a funkcionalitást az AddFragment chooseImage metódusában implementáljuk. Ez a metódus még nem menti le a képet, csak segítségével kinyitja a gallériát és kiválasztunk egy képet.


### Kép lementése
Miután kiválasztottuk a megfelelő képet a **Kép feltöltése** gombra kattintunk. Ennek a gombnak a lenyomásával meghívódik az _uploadImage_ metódus. Ebben a metódusban lekérjük a kép URL címét és beállítjuk az Ad osztályban az _image_ adattagot a címre. Mikor mentjük le az adatbázisban az új hírdetést, akkor mentjük le a kép címét is.
