# Nativ parser tesztelése
A natjv parser beolvassa a caff fájlt, feldolgozza, átkonvertálja gif fájlformátumba és visszaírja egy fája.
# Dinamikus tesztelés
## AFL
Lefordítottuk a forráskódot a “afl-clang++” program és a  “-lm -std=” kapcsolók segítségével. Alább látható a teljes parancs:
“afl-clang++ -lm -std=c++11 src/main.cpp src/ciff/ciff.cpp src/ciff/ciff.hpp src/cpplog.hpp src/caff/caff_parser.cpp src/caff/caff.hpp src/cpplog.hpp src/caff/date_validator.hpp src/gif_converter.cpp src/gif_converter.h src/gif-h/gif.h”

**Fordítás:**
![Afl forditas](https://github.com/barkasz/team0x00/blob/main/docs/images/afl-forditas.png)

A fordítást követően teszteltük, hogy a clang fordítóval fordított program a követelményeknek megfelelően működik-e. A futtatás után a program ugyanazt a kimenetet adta mint a g++ fordítóval fordított program. Alább a program kimenete látható.
![Afl forditas tesztelese](https://github.com/barkasz/team0x00/blob/main/docs/images/afl-forditas-tesztelese.png)

Ezt követően 18 óráig futattuk az afl programot. Az alábbi paranccsal indítottuk el az afl programot:
![Afl fuzzolas parancs](https://github.com/barkasz/team0x00/blob/main/docs/images/afl-fuzzolas-parancs.png)

Alább látható az afl futás közben
![Afl fuzzolas futas kozben](https://github.com/barkasz/team0x00/blob/main/docs/images/afl-fuzzolas-futas-kozben.png)

Az ábrán látszik, hogy egyszer sem történ összeomlás lefagyás pedig csak egyszer történt.

## Valgrind
A Valgrind használatához is újrafordított a program a “g++” fordítóval és a “-Wall -lm -g -std=c++11” paramáterekkel.
Az alábbi két ábrán látható a valgrind program kiemenete:


# Statikus tesztelés
## SonarLint
A fejlesztés során a CLion SonarLint kiegészítőjét használtuk. A fejlesztés során ahol lehetett az általa javasolt megoldásokat használtuk.


# Integrált tesztelés
## Manuális teszt
A csapat minden tagja, végig kattingatta a felhasználói felületet és minden megfelelően működött.

## Selenium tesztelés
Integrációs tesztek Selenium IDE környezetben készültek, Chrome böngésző segítségével. 
A tesztkörnyezet a következő lépések segítségével üzemelhető be:
* Selenium IDE Chrome extension letöltése https://www.selenium.dev/selenium-ide/
* Selenium IDE jogosultságok beállítása:

chrome://extensions/ -> Selenium IDE: Details menüpont -> Allow access to file URLs engedélyezése (a fájlfeltöltés miatt van rá szükség)
![chrome-extensions](https://github.com/barkasz/team0x00/blob/main/docs/images/chrome-extensions.png)
![selenium allow access](https://github.com/barkasz/team0x00/blob/main/docs/images/selenium-allow-access.png)
* A selenium teszt gyűjteményeket a selenium/team0x00-caffgram.side fájl tartalmazza, amely gyűjtemény a Selenium IDE-be importálható és futtatható.
![selenium tesztek](https://github.com/barkasz/team0x00/blob/main/docs/images/selenium-tests.png)
