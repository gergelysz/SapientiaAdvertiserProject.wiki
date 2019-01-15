# Bejelentkezés
Bejelentkezéskor mindig szükséges a telefonszám megadása az sms ellenőzéshez, ekkor az alkalmazás leellenőrzi, hogy szerepel-e az adatbázisban az adott telefonszám, ha nem, értesíti a felhasználót, hogy regisztrálnia kell, ellenkező esetben a Firebase Phone Authentication implementációja egy kódot küld sms-ben, amit majd a felhasználónak be kell írni. Ha a telefonszám azon telefonhoz tartozik, amelyről épp lekértük az sms-t, akkor automatikusan belépteti a felhasználót (AdsActivity).

![screenshot_2019-01-15_14-42-37](https://user-images.githubusercontent.com/44032038/51182638-86cb0c80-18d7-11e9-828a-52115fc5f668.png)

# Regisztráció
Regisztráláshoz szükséges megadni a felhasználó nevét (keresztnév és vezetéknév) és a telefonszámát, amelyet leellenőriz az alkalmazás. Először is megnézi, hogy szerepel-e az adatbázisban, ha igen, akkor értesít, hogy már regisztráltak az adott telefonszámmal, ha nem, létrehoz egy új felhasználót az adatbázisban, amint a felhasználó megadja az sms-ben kapott kódot.

![screenshot_2019-01-15_14-42-58](https://user-images.githubusercontent.com/44032038/51182582-5b482200-18d7-11e9-9b69-7ff1733d026f.png)