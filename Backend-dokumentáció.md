## Backend elindítása

A webalkalmazásunk két fő részre osztható, backendre és frontendre. A backend szolgáltatást konténerizált formában tettük elérhetővé a frontend számára. A konténerizálásra Docker-t használtunk, ennek megfelelően elkészítettük a saját Docker Image-ünket. Az adatbázis szerverek futtatására a DockerHub-on elérhető megfelelő Docker Image-eket használtuk. 

Annak érdekében, hogy a backend szolgáltatások könnyedén indíthatók legyenek az image-eket docker-compose segítségével szerveztük egységbe. Ennek segítségével nem csak az alkalmazás indítása és leállítása vált egyszerűen kezelhetővé, de szolgáltatás kapunk az alkalmazás automatikus menedzselésére ís. 

A dockerizált környezet nagy mértékben segítette a frontend fejlesztési folyamatokat is.

Backend szolgáltatások elindítása:

```
docker-compose up -d
```



### A forráskód szervezése

A backend forráskódja a web-server mappa alatt található.

web-server:

- config
- deployment
- docs
- res
- src



#### config

A config mappában egy .ini kiterjesztésű fájl található, melynek segítségével az alkalmazás paramétereit konfigurálhatjuk, ide értve a session kezelés, sqlite3 adatbázis, mongodb adatbázis és caff adatbázis egyes paramétereit.

config.ini:

```ini
[SESSION]
SECRET_KEY = This should be a secret
SESSION_PERMANENT = True
SESSION_FILE_DIR = /opt/session
SESSION_TYPE = filesystem
SESSION_FILE_THRESHOLD = 100
PERMANENT_SESSION_LIFETIME = 60

[USER]
USER_DB = /opt/users.db

[USERDB_INIT]
ADMIN_USERNAME = admin
ADMIN_PASSWORD = admin

[CAFF]
UPLOAD_FOLDER = /opt/media/
IMAGES_DB = /opt/images.db

[MONGO]
MONGODB_URI = mongodb://admin:admin@mongo:27017/app?authSource=admin&readPreference=primary&ssl=false
APP_DATABASE = app
POSTS_COLLECTION = posts
```



#### deployment

A deployment mappában két dockerfile található. Ezek a Dockerfile-ok az alklamzás Image-ek elkészítésében játszanak fontos szerepet. A fejlesztés megkönnyítés érdekében létrhoztunk egy olyan Dockerfile-t, melynek segítségével a Docker Container-ben és a host gépen lévő forrásfájlok módosítása szinkronban marad, így tehát a fejlesztés során történő módosítások hatására az alklamzás újraindult, melyben szerepet játszott a Werkzeug nevű WSGI szerver is. Ez a módosítások hatására automatikusan újraindul.

#### docs

A docs mappában található a backend szolgáltatások által nyújtott végpontok egy áttekintő leírása Postman Collection formájában. Ezt a Collection-t a fejlesztés során folyamatosan szinkronban tartottuk az éppen jelenlegi állapottal. Ez fontos volt mivel a frontend fejlesztése ezen leírás alapján történt.

#### res

A res folder egy gyűjtő mappaként szolgált a fejlesztés során. Itt találhatók a kiadott caff fájok.

#### src

Az src nevű mappa a forráskódot tartalmazza. Erről részletesebben a következő részben írunk.



### Forráskód szervezése

A backend implementálása során figyelmet fordítottunk arra, hogy a leadott rendszerterv alapján készítsük el és szervezzük a forráskódot illetve a komponenseket.

Az elkészített komponensek logikai felbontása és a koponensek felelősségei:

- auth: Autentikáció és autorizáció
- caff: Caff  és Gif fájlok letöltése, feltöltése és törlése
- init: A perzisztens tárak inicializálására szolgáló komponensek.
- post: A posztok és kommentek, létrehozása, módosítása, törlése és lekérése.
- third_party: A C++ nyelven írt konverter (caff -> giff)
- user: Felhasználók kezelése, törlése és módosítása.

### A sub-modulok felépítése

A sub-modulok implementálása során törörekedtünk az átlátható és karbantartható kódszervezésre, így az összes sub-modul egy sémára illeszkedik. Fontosnak tartottuk a rétegzés bevezetését ennek megfelelően a rétegek közti kommunikációt ígyekeztünk minimalizálni. 

Minden sub-modul a következő modulokat tartalmazza:

- routes.py
- service.py
- *db.py
- exceptions.py

A routes modul a kommunikációs réteg feladatainak elvégzéséért felelős. Ide érkeznek be a kérésék, és innen kerülnek kiküldésre az esetleges hibaüzenetek, illetve válaszok. A routes modulok a megfelelő service modulok által nyújtott szolgáltatásokat használják fel a kérések végrahjtásához. A service modulok a logikát tartalmazzák, ami jelen esetben viszonylag egyszerűnek mondható. A service réteg az adatelérési réteg szolgáltatásaira épít, melyek implementációja a *db modulokban található. 