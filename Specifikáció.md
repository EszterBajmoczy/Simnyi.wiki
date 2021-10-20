# Tervezési fázis

## Funkcionális követelmények

- A szoftver a CAFF (CrySyS Animated File Format) formátumot támogatja.
- A programmal animált képeket lehet böngészni.
- A felhasználóknak tudnak regisztrálni és belépni az alkalmazásba.
- Regisztrált felhasználó tud CAFF fájlt feltölteni, letölteni és a sajátjait törölni, továbbá a feltöltött fájlok között tud keresni.
- A felhasználó tud bármelyik CAFF fájlhoz megjegyzést hozzáfűzni.
- Van adminisztrátor jogosultságú felhasználó, aki tudja a CAFF fájlok adatait módosítani, törölni.

![use-case diagram](https://raw.githubusercontent.com/wiki/EszterBajmoczy/Simnyi/use-case.png)

## Biztonsági követelmények

Az alkalmazás használatához a felhasználóknak regisztrálniuk kell az oldalon, viszont a tőlük érkező kérések a rendszerünkre nézve veszélyt jelenthetnek. Az alkalmazás működéséhez a felhasználói adatokat és a feltöltött állományokat is tárolni kell. A szoftver biztonsági követelményeit hat kategóriába sorolhatjuk: bizalmasság, integritás, elérhetőség, autentikáció, autorizáció, auditálás.
A következő követelményeket fogalmaztunk meg ezekhez a kategóriákhoz:

-	**Bizalmasság**
    -	A felhasználók láthatják az összes feltöltött elemet.
-	**Integritás**
    -	Az adott felhasználó jelszavát csak ő maga módosíthatja.
    -	Csak adminisztrátor felhasználó tudja bármely CAFF file adatait módosítani.
    -	Csak regisztrált felhasználók tölthetnek fel és le file-okat.
-	**Elérhetőség**
    -	Új felhasználót bármikor lehet regisztrálni.
    -	A felhasználók bármikor bejelentkezhetnek a rendszerbe.
    -	A felhasználók bármikor fel- és letölthetnek file-okat, illetve kommentálhatnak hozzájuk.
    -	Az adminisztrátor felhasználó bármikor módosíthatja és törölheti a file-okat.
-	**Authentikáció**
    -	A felhasználók csak bejelentkezés után tölthetnek fel és le képeket, illetve kommentálhatnak.
-	**Autorizáció**
    -	File-ok feltöltése, módosítása, azok kommentálása felhasználóhoz kötött.
    -	A file-ok törléséhez adminisztrátori szerepkör szükséges.
-	**Auditálás**
    -	A felhasználók tevékenységét naplózni kell.

A követelmények meghatározása után meg tudjuk fogalmazni, hogy milyen biztonsági célokat szeretnénk megvalósítani: naplózás, biztonságos adattárolás és hozzáférés védelem.

## Threat assessment

Az assetek azonosításából és az azokra leselkedő veszélyek azonosításából áll össze a threat assessment. Míg az előbbihez a use case-eket kell elemezni, addig az utóbbihoz a STRIDE keretrendszer nyújt segítséget.

### Assetek azonosítása

A Threat, Risk, Vulnerability Analysis során három különböző típusú assetet különítünk el:

-   fizikai assetek
-	emberi assetek
-	logikai assetek

Az egyes use case-ekhez szükséges adatfolyamok átgondolása során arra jutottunk, hogy a rendszert webes felületen tesszük elérhetővé a felhasználók számára, ezzel biztosítva a távoli elérést. Szükséges lesz egy autentikációs komponensre, mely kezeli a felhasználók bejelentkezését, mindehhez a komponensnek szüksége van a felhasználói adatokra. Továbbá egy access control asset-re is szükség van a file kezelő mellett, aminek a segítségével elérhetőek és felhasználóhoz rendelhetőek a file állományok. 

![data-flow diagram](https://raw.githubusercontent.com/wiki/EszterBajmoczy/Simnyi/data-flow.png)

### Támadó modell kidolgozása

A támadó modell kidolgozásához a STRIDE keretrendszert használtuk, melynek elemei: megszemélyesítés, hamisítás, tevékenységek letagadása, információ szivárgás, szolgáltatás-megtagadás, jogosultsági szint emelése.

Megszemélyesítéssel kapcsolatos veszélyek forrása lehet bármelyik külső szereplő, akivel interakcióba lépünk. Néhány lehetséges támadás:

- A felhasználó megpróbál CAFF fájlt módosítani, pedig ezt csak adminisztrátorok tehetik meg.
- A felhasználó megpróbál CAFF fájlt törölni, pedig ezt csak adminisztrátorok tehetik meg.
- A felhasználó megpróbál hozzáférni egy másik felhasználó adataihoz, pedig ehhez csak adminisztrátorok férhetnek hozzá.

Hamisításra a belső folyamatok esetén kell felkészülnünk: ilyenkor a támadók az egyes komponensek viselkedését támadhatják, módosíthatják. Adatfolyam esetében a komponensek közötti kommunikáció (kérések és válaszok) van kitéve veszélynek.

### Szükséges biztonsági funkcionalitások

A biztonsági követelmények kielégítéséhez többféle biztonsági funkcionalitást kell megterveznünk, implementálnunk és tesztelnünk. A szükséges biztonsági funkcionalitások listáját a biztonsági követelmények és abues case-ek elemzésével kaphatjuk meg.

Először is, az alkalmazás használatához az autentikációt kell megvalósítanunk. A tervezett alkalmazással böngészőn keresztül léphetnek interakcióba a felhasználók, adminisztrátorok, ezért jelszó alapú autentikációt választottunk.

A rendszer felhasználói lehetnek sima felhasználók vagy adminisztrátor felhasználók. Egy felhasználó tud CAFF fájlt letölteni, keresni, belépni és megjegyzést hozzáfűzni. Egy adminisztrátor ezen felül CAFF fájlokat tud törölni és módosítani. Ehhez szerep alapú autorizációs mechanizmust fogunk implementálnunk.

A felhasználók személyes adatait és az autentikációhoz szükséges jelszót védenünk kell szivárgás és illetéktelen hozzáférés ellen. Azért a személyes adatokat titkosítanunk kell tárolás és átvitel során, a jelszavakat pedig biztonságosan kell tárolnunk. A fiókok biztonságához jelszó policy-t dolgoztunk ki: a jelszónak legalább 10 karakter, kis- és nagybetűt és számot kell tartalmaznia.

## Architektúra tervek

A struktúra bemutatására komponens, míg a viselkedések bemutatására szekvencia diagrammokat használva mutatjuk be a rendszer működését.

### A struktúra
![struct-diagram diagram](https://raw.githubusercontent.com/wiki/EszterBajmoczy/Simnyi/struct-diagram.png)

A rendszer komponenseit az ábrán szemléltetjük. Kilenc interfészen keresztül érhetik el a felhasználók, ezek az alábbiak:

- **Felhasználói fiók létrehozása:** Minden felhasználó (köztük az adminok is) ezen keresztül hozhatják létre fiókjaikat
- **Bejelentkezés:** Az autentikáció lebonyolításáért felelős interfész
- **Felhasználói adat módosítása:** A felhasználók ezen az interfészen keresztül módosíthatják (szigorúan csak saját) adataikat
- **Felhasználói adat lekérdezése:** Ezen keresztül lehet elérni a felhasználók adatait
- **File feltöltés:** A file-okat ezen keresztül lehet a rendszer részévé tenni
- **File keresés:** Bizonyos adatai alapján filterezhetjük vele az egyes file-okat
- **File letöltés:** A file lokális memóriánkba helyezését elősegítő interfész
- **File törlés:** A file kivételét segíti elő a rendszerből.
- **Megjegyzés:** adott file-t láthatunk el kommentárral, ennek a segítségével

A felhasználók adatait a felhasználói adatbázisban vannak tárolva. Ezen adatokat egy különálló logikai komponensen keresztül lehet elérni. Ez hasonló módon van implementálva az egyes képeknél. A két logikai komponenst egy külön interfésszel kötjük össze, amin keresztül lehetőség van a két adatbázis összerendelésére. A szerepkörök lekérésére az egyes felhasználó jogosultságainak meghatározásakor van szükség. A komponensek naplózzák, a tevékenységeket.

Az UMLsec segítségével megjelenítve a biztonsági követelményeket a következő ábrát kapjuk. <<critical>> sztereotípiát kaptak a rendszer szempontjából kritikus erőforrások. Ahol csak aspektus volt kritikus fontosságú, ott tagged value-kat használtunk ezek jelölésére.Az erőforrásoktól való függéseket dependenciákkal jelöljük, amiken a biztonsági követelmények újfent sztereotípiákkal vannak jelölve. Az interfészeken tagged value-kkal jelöltük, hogy az adott komponens mely aspektusai védendőek.

![struct-sec-diagram diagram](https://raw.githubusercontent.com/wiki/EszterBajmoczy/Simnyi/struct-sec-diagram.png)

## UML szekvencia diagramok
Az alábbi szekvencia diagramok bemutatják a rendszer működését a fentebb vázolt use-case esetekhez.

### Regisztráció és bejelentkezés
![seq1 diagram](https://raw.githubusercontent.com/wiki/EszterBajmoczy/Simnyi/seq1.png)
### Fájl keresés, letöltés, feltöltés
![seq2 diagram](https://raw.githubusercontent.com/wiki/EszterBajmoczy/Simnyi/seq2.png)
### Megjegyzés hozzáadása fájlhoz, fájl módosítás admin jogosultsággal, fájl törlés.
![seq3 diagram](https://raw.githubusercontent.com/wiki/EszterBajmoczy/Simnyi/seq3.png)

## Tesztelési tervek

Az alkalmazás több fázisban kerül tesztelésre. Első körben megtörténik magának a natív CAFF parsernek a tesztelése, majd a funkcionális követelményeknek való megfelelés ellenőrzése. A kódolási standardoknak és stílusoknak való megfelelés ellenőrzése folyamatosan történik a fejlesztés folyamán.

### Natív CAFF parser tesztelése
A Natív CAFF parser elkészítése után megtörténik ennek az önálló tesztelése, első körben a rendelkezésünkre álló három példa segítségével, majd ezen fájlok kisebb-nagyobb módosításával.

### Funkcionális és használhatósági tesztelés

Ezután a funkcionális tesztelés történik meg, amelynek során a Funkcionális követelmények című fejezetben támasztott követelményeket ellenőrizzük le pontról pontra.

A funkcionális tesztelést black box, azaz fekete doboz tesztelésként hajtjuk végre, vagyis ezen tesztelési fázis során nem kerül áttekintésre a forráskód, csupán jelen specifikáció alapján (és segítségével) történik meg a tesztelés.

Továbbá ennek a tesztelési fázissal párhuzamosan kerülnek ellenőrzésre az olyan nem funkcionális követelmények is, mint a könnyen használhatóság, hozzáférhetőség, megbízhatóság és az egyéb UX követelményeknek való megfelelés.

### Kódolási standardoknak és stílusoknak való megfelelés

Mind a két feltétel ellenőrzése folyamatosan történik a fejlesztés folyamán.

A kódolási stílus ellenőrzéséhez és szabályainak a betartásához a CLion alapértelmezett sémáját használjuk, amely biztosítja, hogy folyamatosan egy egységes kinézetű és könnyebben karbantartható kódunk legyen.

A kódolási standardoknak való megfelelést a CLion beépített statikus C/C++ ellenőrzője a Clang-el kiegészítve biztosítja és ellenőrzi. Ezek már a fejlesztés során jelzik a problémás kódrészleteket, így időben észrevehetjük az olyan kódrészleteket, amelyek könnyedén biztonsági réseket vagy egyéb hibákat jelenthetnek. (További információ: [clang.llvm.org](https://clang.llvm.org/docs/index.html))
