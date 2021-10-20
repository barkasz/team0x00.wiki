# Bevezetés

Egy olyan online áruházat kell készíteni, amiben egyedi formátumú animált képeket lehet böngészni. A szoftvernek a CAFF (CrySyS Animated File Format) formátumot kell támogatnia. A teljes rendszer kell, hogy tartalmazzon egy HTTP(S) protokollon elérhető távoli szolgáltatást, valamint az ahhoz tartozó webes vagy mobil klienst.

# Követelmények

Az alábbi fejezet ismerteti a szoftverrel kapcsolatos követelményeket, mind funkcionális, mind biztonsági szempontokból.

## Funkcionális követelmények
* A felhasználóknak tudni kell regisztrálni és belépni.
* A felhasználóknak tudni kell CAFF fájlt feltölteni.
* A felhasználóknak tudni kell CAFF fájlt letölteni.
* A felhasználóknak tudni kell CAFF fájlt keresni.
* A felhasználóknak kell tudni CAFF fájlhoz megjegyzést hozzáfűzni ezeket törölni/módosítani nem lehet.
* A rendszerben legyen adminisztrátor felhasználó, aki tud CAFF fájlokat törölni.
* Az adminisztrátor tud felhasználót törölni és jelszót beállítani.
* Az adminisztrátor tud másik adminisztrátort létrehozni.
* A felhasználók a rendszert csak bejelentkezés után tudják használni.
* A rendszert távolról is el lehet érni.

## Szerver oldali funkcionális követelmények
* CAFF feldolgozási képesség.
* A CAFF parsert teljesítmény megfontolásokból C/C++ nyelven kell implementálni.
* A backend többi részét Python nyelven implementáljuk.

## Kliens oldali követelmények
* A webes klienst React-ben készítjük.

## Use-case-ek
![Use-case diagram](https://github.com/barkasz/team0x00/blob/main/docs/images/abrak-UseCaseDiagram.png)

## Biztonsági követelmények
* Bizalmasság (confidentiality)
	* A feltöltött fájlokat csak a regisztrált, bejelentkezett felhasználók és adminisztrátorok érik el.
* Integritás (integrity)
	* Csak adminisztrátor módosíthat vagy törölhet adatot.
* Elérhetőség (availability)
	* A rendszer funkciói mindig elérhetőek a felhasználók számára.
* Autentikáció (authentication)
	* A felhasználói fiókok regisztráció során jönnek létre.
	* A rendszer csak bejelentkezés után használható.
* Autorizáció (authorization)
	* Az adatok módosításának, törlésének joga az adminisztrátori szerepkörhöz kötött.
* Auditálás (auditing)
	* Minden felhasználó és adminisztrátor tevékenységét naplózni kell.

# Threat assessment
## Assetek megállapítása
A felhasználók regisztrációt követően be tudnak jelentkezni a rendszerbe és ha ezt megtették tudnak CAFF állományokat feltölteni, letölteni és keresni, valamint minden képhez tudnak kommenteket fűzni.

Az adminisztrátorok négyféleképpen tudják használni a rendszert. Tudnak felhasználókat és CAFF állományokat törölni. Tudnak felhasználói adatokat módosítani mint a felhasználóknak jelszót beállítani felhasználónak adminisztratív jogokat adni (így lesz egy új adminisztrátor). Az adminisztrátor csak bejelentkezés után lesznek adminisztratív jogosultságai.

Az üzemeltetéshez szükségünk lesz néhány fizikai assetre. Kellenek szerverek a szolgáltatás futtatásához illetve az adatok tárolásához. Ezen kívül a távoli elérés biztosításához szükségünk lesz hálózati eszközökre.

Kétféle emberi asset található a rendszerben, az általános felhasználó (User) és az adminisztratív jogokkal rendelkező adminisztrátor (Administrator).

Végül a logikai asseteket mutatjuk be. A felhasználók egy webböngészőn, Webserver komponensen, keresztül tudnak kommunikálni a rendszerrel. Mivel minden tevékenység bejelentkezéshez kötött, így a rendszernek fontos részét képezi az Autentikációs komponens. Ennek a komponensnek szüksége van a felhasználók adataira, valamint ellenőriznie kell hogy egy adott felhasználó éppen be van-e jelentkezve a rendszerbe. Ezeket az adatokat a Felhasználói adatkezelő komponenstől tudja lekérni. A felhasználói adatkezelő komponens kezeli a felhasználói adatbázist, valamint a session adatbázist. A felhasználói adatbázisban tároljuk a felhasználókat a jelszavakkal együtt, a session adatbázisban pedig a folyamatban levő munkameneteket. A felhasználók a webböngészőn keresztül tudnak a CAFF állományokkal műveleteket végezni. A Tartalomkezelő komponens kezeli CAFF állományok feltöltését, letöltését, illetve az állományokhoz fűzött kommenteket, valamint a keresési funkciót. A Tartalomkezelő komponens a CAFF fájlokhoz tartozó kommenteket egy adatbázisban tárolja, a CAFF fájlokat pedig a fájlrendszerben tárolja.

## A rendszer adatfolyam ábrája
![Adatfolyam abra](https://github.com/barkasz/team0x00/blob/main/docs/images/abrak-AdatfolyamAbra.png)

## STRIDE
A threatek meghatározására a STRIDE-ot használtuk.

|                          |Threats                                                                                               |
|--------------------------|------------------------------------------------------------------------------------------------------|
|Spoofing                  |● Egyik felhasználó másnak adja ki magát például adminisztrátornak                                    |
|Tampering                 |●	Hálózati kommunikáción átmenő adat módosítása<br>a felhasználó és a webszerver közt, harmadik fél által<br>● Feltöltött tartalom ellenőrzésének megkerülése                                             |
|Repudiation               |● Az adminisztrátor nyomtalanul módosít/töröl valamit<br>● A felhasználó úgy tölt fel képet, hogy az nem kerül naplózásra   |
|Information Disclosure    |● Jelszók, személyes adat (feltöltött képek, felhasználónév, email cím)<br>kiszivárgása a rendszeren kívülre<br>●	Session adatok kiszivárgása                                                                                        |
|Denial of Service         |● A webszerver túlterhelésével elérhetetlenné válhat a teljes szolgáltatás                            |
|Elevation of Privilege    |● Adminisztrátorként regisztrál normál felhasználó<br>●	Bejelentkezés nélkül adatok elérése           |

## Abuse Case

* A felhasználó megpróbálja más felhasználó adatait törölni/módosítani, pedig ezt csak adminisztrátorok tehetnék meg.
* A felhasználó megpróbál képeket törölni pedig ezt csak adminisztrátorok tehetnék meg.
* Nem bejelentkezett látogató megpróbál hozzáférni a feltöltött képekhez, vagy adatokat módosítani.
* A felhasználó megpróbál hozzáférni más felhasználókról tárolt adatokhoz.
* A támadó megpróbálja törölni az adatbázisok tartalmát.
* A támadó kártékony kódot ír egy beviteli mezőbe.

## Biztonsági mechanizmusok

* Autentikáció, jelszó alapú (jelszót hashelve és salt-olva tároljuk)
	* Megakadályozza a jogosulatlan hozzáférést
* Logging
	* Nyoma van a rendszer ellen történő támadásoknak illetve támadási kísérleteknek.
* Hozzáférés vezérlés
	* Ellenőrzi az egyes felhasználók nem lépik-e túl a jogkörüket.
* Titkosított kommunikáció
	* Védelem a lehallgatásos és visszajátszásos támadások ellen
* Adatok (személyes adatok) titkosított tárolása
	* A adatbázisokhoz történő engedély nélküli hozzáférés esetén sem szivárog ki azok tartalma.
* Bemenet ellenőrzés
	* A felhasználói bemeneteket escape-elve dolgozzuk fel és tároljuk.

## Architektúra tervek 
![Component Diagram](https://github.com/barkasz/team0x00/blob/main/docs/images/abrak-ComponentDiagram.png)

## A rendszer viselkedése
A rendszer viselkedését a use-case-ek működését leíró szekvencia diagramokkal szemléltetjük.

![Session ellenorzes](https://github.com/barkasz/team0x00/blob/main/docs/images/sequence-session-ellenorzes.png)

***

![Adminisztrator hozzaadas](https://github.com/barkasz/team0x00/blob/main/docs/images/sequence-adminisztrator-hozzaadas.png)

***

![CAFF feltoltes](https://github.com/barkasz/team0x00/blob/main/docs/images/sequence-CAFF-feltoltes.png)

***

![CAFF kereses](https://github.com/barkasz/team0x00/blob/main/docs/images/sequence-CAFF-kereses.png)

***

![CAFF torles](https://github.com/barkasz/team0x00/blob/main/docs/images/sequence-CAFF-torles.png)

***

![Kommenteles](https://github.com/barkasz/team0x00/blob/main/docs/images/sequence-kommenteles.png)

***

![Felhasznaloi adatmodositas](https://github.com/barkasz/team0x00/blob/main/docs/images/sequence-felhasznaloi-adatmodositas.png)

***

![Felhasznaloi fiok torlese](https://github.com/barkasz/team0x00/blob/main/docs/images/sequence-felhasznaloi-fiok-torlese.png)

***

![Felhasznaloi fiok letrehozasa](https://github.com/barkasz/team0x00/blob/main/docs/images/sequence-felhasznaloi-fiok-letrehozasa.png)

***

![Kijelentkezes](https://github.com/barkasz/team0x00/blob/main/docs/images/sequence-kijelentkezes.png)

***

![Bejelentkezes](https://github.com/barkasz/team0x00/blob/main/docs/images/sequence-bejelentkezes.png)

# Tesztelési tervek

## Unit test
A fejlesztés során a Catch2 framework (CAFF parser) segítségével készülnek a unit tesztek.<br>
[https://github.com/catchorg/Catch2](https://github.com/catchorg/Catch2)

FLASK teszteléshez pytest<br>
[https://pytest.org](https://pytest.org)

## Funkcionális tesztelés
Manuális és Automata tesztek az egyes funkciók helyes működésének tesztelésére.<br>
Selenium tesztek.
[https://www.selenium.dev/](https://www.selenium.dev/)

## Biztonsági tesztelés

|Biztonsági tesztelési pontok                    |Választott megoldás                          |
|------------------------------------------------|---------------------------------------------|
|Coding standard                                 | [SEI CERT Coding standards](https://wiki.sei.cmu.edu/confluence/display/seccode/SEI+CERT+Coding+Standards)                |
|Coding standard betartásához statikus elemző    | [SonarLint](https://www.sonarlint.org/)     |
|Natív CAFF parser dinamikus tesztelése          | [AFL](https://github.com/google/AFL)<br>[valgrind](https://www.valgrind.org/) |

### SonarLint
A SonarLint könnyen integrálható a legtöbb fejlesztő környezethez, aminek segítségével fejlesztés közben figyelmeztet a különböző biztonsági hibákra.

### AFL
Az american fuzzy lop (AFL) egy brute-force fuzzer, amelynek segítségével különböző bemeneteket állíthatunk elő a program száma. A fuzzer feljegyzi, hogy mely bemenetekre omlott össze a program, így később ez alapján javíthatunk a program működésén.

### valgrind
A valgrind tool segítségével automatikusan detektálni tudjuk a memória szivárgásokat.