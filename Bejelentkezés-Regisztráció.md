# Bejelentkezés
Bejelentkezéskor mindig szükséges a telefonszám megadása az sms ellenőzéshez, ekkor az alkalmazás leellenőrzi, hogy szerepel-e az adatbázisban az adott telefonszám, ha nem, értesíti a felhasználót, hogy regisztrálnia kell, ellenkező esetben a Firebase Phone Authentication implementációja egy kódot küld sms-ben, amit majd a felhasználónak be kell írni. Ha a telefonszám azon telefonhoz tartozik, amelyről épp lekértük az sms-t, akkor automatikusan belépteti a felhasználót (AdsActivity).

![](https://imgur.com/a/PiyGSlR)

# Regisztráció
Regisztráláshoz szükséges megadni a felhasználó nevét (keresztnév és vezetéknév) és a telefonszámát, amelyet leellenőriz az alkalmazás. Először is megnézi, hogy szerepel-e az adatbázisban, ha igen, akkor értesít, hogy már regisztráltak az adott telefonszámmal, ha nem, létrehoz egy új felhasználót az adatbázisban, amint a felhasználó megadja az sms-ben kapott kódot.

![](https://imgur.com/a/04zZXj5)