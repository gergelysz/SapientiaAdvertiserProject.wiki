### Firebase komponensek, melyeket használtunk

* Authentication (Phone number authentication)
* Realtime Database (Firebase Firestore beta)
* Storage

### Megoldásunk

Mivel a Firebase-ben más helyen tárolódnak az Authentication-ben használt telefonszámok, belépéskor/regisztráláskor ezeket egy külön adatbázisban is kellett tárolnunk, hogy tudjuk, melyik felhasználóhoz melyik telefonszám talál, az egyszerűbb profilkezelés érdekében.

Az adatbázisban két collection ("tábla") szerepel, egy amiben a reklámokat tároljuk (ads) és egy amiben a felhasználókat. Minden reklámhoz tartozó képet a Firebase Storage-ben tároljuk (images/), melyet az "ads" táblából érjük el az "image" fieldben tárolt linkkel.