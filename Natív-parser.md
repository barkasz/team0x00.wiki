# Nativ parser
A Nativ parser három fő komponensből és épül fel. A caff fájlokat beolvasó caff komponensből a caff fájlokon belüli ciff fájlokat beolvasó ciff komponensből és a beolvasott caff fájlokat gif fájlokká konvertáló gif_convert-ből. 
## Input validáció
- A nativ parser hibaüzenettel tér vissza ha a fájl formátuma nem megfelelő.
- A caff komponens caff_parser.cpp fájl read_file_to_uint8 függvénye végzi a fájl - beolvasást. Ha a fájl nem létezik ez a függvény jelzi.
- Ha túlságosan kicsi a fájl a parseCaff függvény hibaüzenetet jelez.
- A header blokk ellenőrzését a parse_caff_header
- A process_blocks_contents függvény ellenőrzi a blokk ID értékeket
- Szemantikai ellenőrzések:
	- parse_caff_header függvény ellenőrzi a magic karaktereket
	- parse_caff_credits függvény ellenőrzi a dátumot
	- A ciff blokkok parsolását a ciff komponens ciff.cpp parseCiff függvénye végzi. Ez a függvény minden mezőt ellenőriz. Itt mezők hosszúságát is ellenőrzi.
	- A caff parser minden blokk beolvasásakor ellenőrzi hogy nem fogja-e túlolvasni a fájlt a feldolgozás során.
	- parseCaff függvény ellenőrzi az animált blokkok számát.

## Nativ parser fordítása és használata
A nativ parsert a a fő könyvtárban a  `make` parancs futtatásával tudjuk lefordítani. A fordítás statikusan linkeli a könyvtárakat a lefordított állományhoz, ez a konténerben való futtatáshoz szükséges. A `make webserver_converter` parancs lefuttatásával a webszerver mappájába fordítja a bináris állományt. A nativ parsert az alábbi módon lehet futtatni:

```

Usage: ./converter <input filename> <output filename>

```