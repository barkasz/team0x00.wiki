## A Frontend elindítása

A webalkalmazásunk frontend részét nem konténerizáltuk, mivel nem járt volna a fejlesztés közben sok előnnyel, lévén, hogy nem mikrofrontendet fejlesztettünk, hanem egyetlen React projektben készítettük el az alkalmazás frontend részét.



Az indításhoz a frontend gyökérkönyvtárában kell kiadni a következő parancsokat:

- *npm i* - telepíti a React alkalmazás futtatásához szükséges dependenciákat
- *npm start* - elindítja a React alkalmazást a localhost 3000-es portján



**FONTOS!** A frontend ezen módú futtatása production-ben nem elfogadható, csupán fejlesztési céllal használható az *npm start* segítségével való hostolás. Mivel mi proxy-t is definiáltunk a *package.json* fájlban, production módba való átálláskor figyelni kell arra is, hogy a proxynak is másfajta megvalósítást találjunk (pl. ngnix segítségével).



## A forráskód szervezése

A frontend forráskódját az *src* mappán belül találhatjuk. Az *npm start* parancs az index.js fájlt kezdi el futtatni, mely az *components/App.js* komponenst indítja el. Ez a frontend kiindulópontja, innen kerül meghívásra a megfelelő route-ok hatására a többi komponens.

### Komponenesek

A frontendhez használt komponeneseket az *src/components* mappába szerveztük. Itt találhatóak az egyes oldalaknak megfelelő komponensek, és a kisebb komponensek is.

Minden komponens saját mappával rendelkezik, melyben megtalálható a hozzátartozó, a logikát tartalmazó *.js* fájl, valamint a megjelenítéséhez felhasznált *.css* stíluslap is.



A különálló oldalak:

- Login - a bejelentkezési valamint regisztrációs oldal

- Content - a bejelentkezés után ide navigálunk, tartalmazza azokat a részeket, melyek azonosak a felület minden oldalán bejelentkezés után (pl. sidebar)

- Explore - Itt jelenik meg a post feed

- Upload - CAFF feltöltés, poszt létrehozás oldala

- Search - Keresési találatok megjelenítése

- Users - Admin felhasználók számára elérhető oldal, ahol menedzselhetők a platform felhasználói

  

Kisebb komponensek:

- Sidebar
- Post
- Comment
- Popup

---

### Szolgáltatások

Az *src/services* mappába emeltük ki a több komponens által használt, logikát tartalmazó kódrészleteket. Ezek közül a legfontosabb az *api-service.js*, mely a backend API-val való kommunikáció függvényeit tartalmazza.

#### API Service

Az API service-ben szerepelnek az API-val való kommunikációt segítő segédfüggvényeink. Az itt lévő függvények mind aszinkronok, bennük a fetch api-t használtuk fel a kommunikáció megvalósítására.

Fontos észrevétel, hogy mindegyik fetch url-ben hiányzik a host name és a port - ezeket a *package.json*-ben elkészített proxy segítségével fordítjuk le a backend megfelelő címére. Ez a proxy az *npm start* parancs kiadásával automatikusan elindul, és átirányítja a frontendről indított kéréseket. Ennek segítségével áthidalhatók a *CORS* okozta kommunikációs problémák, hiszen így a böngésző úgy látja, a kérések nem egy különálló forrásba mennek. A *CORS* problémákat azonban másképpen is meg lehet oldani, backend oldalon a megfelelő origin policy-k meghatározásával, majd az azoknak megfelelő kérések indításával.



#### Profile Picture Service

Ez a service csupán esztétikai célokat szolgál, a *picsum* nevű oldalról ad vissza egy url-t egy véletlenszerűen kiválasztott képhez. Ezt használjuk az alkalmazásban a profilképek előállítására, megjelenítésére. Ha a *picsum* nem elérhető, mindenhol beállítottunk egy default fallback képet, melyet az *assets/default-user.png* címen találunk.

---

### Hook-ok

Az alkalmazásban hook-okat használunk a globális állapot elérésére. A mostani alkalmazás esetében egyetlen ilyen információra van szükség, a jelenlegi felhasználóra.

Bejelentkezéskor a backend-től visszakapjuk a bejelentkezett felhasználó adataik, és ezt letároljuk a Session Storage-ba. Így a megfelelő oldalakon le tudjuk kérni az aktuális user felhasználónevét, valamint adminisztrátori jogát.

Ezt a célt szolgálja a *hooks/useToken* cutom hook, mely segítségével beállítható, és kiolvasható ez a token.

---

### Assetek

Az alkalmazásban használt képeket, ikonokat mind az *src/assets* mappába helyeztük. Innen importálják be az egyes komponensek a nekik szükséges statikus asseteket.

---

### Stílusok

A stílusok megvalósítására a hagyományos, .*css* stíluslapokat választottuk, nem haszáltunk preprocessort a fejlesztés során. A specifikusan az egyes komponensekhez tartozó stílusokat a nekik megfelelő mappában helyeztük el a *components*-en belül, így a komponensek a stílusaikkal együtt könnyen újrafelhasználhatók, és könnyebben tudunk navigálni a definiált stílusok között is.

Az általános, globális stílusokat az  *src/styles* mappában levő *stylesheet.css* fájl tartalmazza. Kommentekkel igyekeztük ezt is megfelelően strukturálni, hogy ne legyen túl nehezen áttekinthető.

Az alkalmazás elsődleges betűtípusa a *Poppins* font család, melyet az *src/fonts* mappából lokálisan hostolunk, és innen importáljuk be a stíluslapokba is.



## Authorizáció megvalósítása

Igyekeztünk a frontenden is elkülöníteni, melyek azok a felületek, melyekhez hozzáférhet egy látogató, egy felhasználó és egy adminisztrátor.

A bejelentkezéskor a backendtől kapunk egy session tokent, mely minden későbbi hívás indításakor automatikusan bekerül a request-be. A backend ezt használja fel a tényleges authorizáció elvégzésére.

Sikeres bejelentkezéskor azonban a frontenden is elmentünk egy tokent a session storage-ba. Ha ide bekerül a megfelelő struktúrájú adat, akkor elérhetővé válik a felhasználó számára az alkalmazás fő felülete, a post feed. Ennek a tokennek a hiányában a látogató csak a login oldalt képes elérni.

A session storage-be elmentett token tartalmazza a felhasználó nevét és jogosultságát (jelen esetben azt, hogy admin-e a felhasználó). Ha rendelkezik admin jogosultsággal, a következő extra felületelemekt jelenítjük meg számára:

- Elérhetővé válik egy hivatkozás a sidebar-on a Users oldalra
  - ez az oldal a *localhost:3000/users* url-en érhető el  
  - **ide el tud navigálni olyan felhasználó is, aki nem admin!**
  - viszont számára nem fognak megjelenni a felhasználók, hiszen a backend nem ad vissza semmit olyan kérésre, mely nem adminisztrátor jogú felhasználótól érkezik
- A posztokon megjelenik egy törlés gomb
  - az adminok ennek segítségével törölhetik a posztokat



Kijelentkezéskor tölörjük a session storage-ben lévő tokent, így a felhasználó ismét csak a login oldalt lesz képes meglátogatni.
