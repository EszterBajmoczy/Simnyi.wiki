Ez a **Simnyi** csapat `Számítógép biztonság` tárgyhoz készített házi feladatához tartozó Wiki oldala. 

# A feladat leírása

## Általános leírás

A félév során egy open source alkalmazást kell elkészíteni csapatokban. A projekt célja a tanult módszerek alkalmazása a gyakorlatban, egy biztonságkritikus szoftver teljes tervezési, fejlesztési, és tesztelési folyamatának az elvégzése. Egy olyan online áruházat kell készíteni, amiben egyedi formátumú animált képeket lehet böngészni. A szoftvernek a CAFF (CrySyS Animated File Format) formátumot kell támogatnia. A teljes rendszer kell, hogy tartalmazzon egy HTTP(S) protokollon elérhető távoli szolgáltatást, valamint az ahhoz tartozó webes vagy mobil klienst.

**Felhasznált formátumok:**

* CAFF fájlformátum
  * tömörítés nélküli animációformátum
  * CIFF képek tárolására alkalmas
  * az animációhoz tartozó metaadatokat tárolja
  * Példa fájlok a teszteléshez
* CIFF fájlformátum
  * tömörítés nélküli képformátum
  * pixel informácikat tartalmaz
  * a képhez tartozó metaadatokat tárolja

## Követelmények:

* **Funkcionalitás**
  * felhasználóknak kell tudni regisztrálni és belépni
  * felhasználóknak kell tudni CAFF fájlt feltölteni, letölteni, keresni
  * felhasználóknak kell tudni CAFF fájlhoz megjegyzést hozzáfűzni
  * a rendszerben legyen adminisztrátor felhasználó, aki tud adatokat módosítani, törölni
* **Szerver oldali funkciókövetelmények**
  * CAFF feldolgozási képesség
  * teljesítménymegfontolásokból C/C++ nyelven kell implementálni
  * feladat: a CAFF fájlból egy előnézet generálása a webshopban megjelenítéshez
* **Kliens oldali követelmények**
  * vagy egy webes vagy iOS vagy Android implementáció

A félév során a projektet folyamatosan verziókövetve githubon kell fejleszteni. Az egyes mérföldkövek beadása az elkészült commithoz tartozó link leadása lesz a moodle rendszerben. 3 (+1) fázisban lesz a beadás.


# Specifikáció
[https://github.com/EszterBajmoczy/Simnyi/wiki/Specifik%C3%A1ci%C3%B3](https://github.com/EszterBajmoczy/Simnyi/wiki/Specifik%C3%A1ci%C3%B3)

# Dokumentáció
[https://github.com/EszterBajmoczy/Simnyi/wiki/Dokument%C3%A1ci%C3%B3](https://github.com/EszterBajmoczy/Simnyi/wiki/Dokument%C3%A1ci%C3%B3)

# A projekt futtatása
Első lépésként ellenőrizni kell, hogy a `backend` mappában található **`parser.exe`** fájl fut-e a környezetünkben. Ez azért fontos, mert adott környezethet fordítottuk ezt a fájlt, másik környezetben hibás lehet a futás. Ha a futtatás közben _error_-t kaptunk, akkor újra kell fordítanunk a natív komponenst. Ez egy `main.exe` fájlt generál a `native` mappában, ezt a fájlt kell beillesztenünk a `backend` mappában található `parser.exe` fájl helyére.

Ezután futtassuk a projekt **backend**-jét. A legegyszerűbben úgy tudjuk ezt megtenni, hogy IntelliJ-ben importáljuk a backendet tartalmazó mappát _Maven projektként_, ezután könnyen el tudjuk indítani a projektet.

A **frontend** egy _Angular projekt_, így könnyen futtatható az `npm start` paranccsal. A legkönnyebben ezt úgy tudjuk megtenni, hogy IntelliJ-be importáljuk a projektet, `Edit/Run configuration` menüben válasszunk `npm` konfigurációt, adjuk meg a következőket a felugró ablakban: `Command` mezőben `run`, `Scripts` mezőben `start`, így a továbbiakban már csak egy gombnyomással tudjuk futtatni a frontend-et. További információkat a frontend projekt _README.md_ fájlja tartalmaz. 