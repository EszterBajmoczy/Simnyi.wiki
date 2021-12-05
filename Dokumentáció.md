# Backend dokumentáció
A backend látja el a frontendünket információval, kommenteket, caff file-okat, és bmp-ket tud küldeni, hogy ezeket távolról el lehessen érni.

## A felépítés:
Egy spring boot szerver, mongodb adattárral. Az adatok elérését authorizált módon teszi lehetővé. Az authorizáció JWT tokenekkel történik. Megkülönböztetünk felhasználót és admint, a jogaikról a specifikációban részletesen beszámolunk. A felhasználó a token-nel azonosítani tudja magát, és eléri a jogosultsági körébe illeszkedő végpontokat.

### A token felépítése:
**Header:** 
* algoritmus és token típus

**Payload:**
* jogosultságok (vagy admin, vagy user)
* user id, username
* kiállító
* létrehozási dátum
* lejárati dátum

### Végpontok:
| User:                                | Jogosultak:    | Cél: |
| :---                                 | :---           | :--- |
| POST	api/public/user/register       | (mindenki)	| felhasználó regisztrálása |
| POST	api/public/user/login          | (mindenki)	| bejelentkezés |
| POST	api/admin /register            | (admin)	| admin regisztrálása |
| DELETE api/admin/delete/{név}        | (admin)	| felhasználó törlése |
| PUT	api/user/user-update           | (user, admin)	| felhasználó frissítés (új jelszó) |
| **Caff:** |
| POST	api/caff                       | (user, admin)  | caff hozzáadás |
| GET	api/caff/bmp/search/{névrész}  | (user, admin)	| caffok keresése |
| GET	api/caff/bmp/		       | (user, admin)  | összes caff előnézet lekérése |
| GET	api/caff/bmp/{id}	       | (user, admin)  | egy caff előnézet lekérése |
| PUT	api/caff/modify		       | (admin)        | caff  változtatása (név, comment) |
| DELETE api/caff/delete	       | (user, admin)  | caff törlés |
| **Comment:** |
| POST	api/comment		       | (user, admin)  | comment hozzáadása |


| **Végpontok amik body-t várnak:**    | **Várt:** |
| :---                                 | :---      |
|  api/public/user/register	       | Egy user. Name: egyedi és password: 10 hosszú kis és nagy betűvel, valamint számmal. |
| api/public/user/login	               | Egy user. Name és password. |
| api/admin /register	               | Egy user. Name: egyedi és password: 10 hosszú kis és nagy betűvel, valamint számmal. |
| api/user/user-update	               | Egy user. name: egyedi és password: 10 hosszú kis és nagy betűvel, valamint számmal. |
| api/caff		               | Egy név, és egy caff file. |
| api/caff/modify	               | Egy előre lekért caff file átírva a változtatni kívánt részeken. |
| api/comment	                       | Egy komment caffId: létező caff file id-ja, és content: a komment szövege. |

## Tesztek
Blackbox módszerrel teszteltünk, végpontok alapján.

### Az eredmények:
A jogosultságokat minden végpont jól kezelte.
|                                |          |
| ---                            | ---      |
| api/public/user/register	 | Ideális esetben jól működik, hibás adatokra jó hibákat dob |
| api/public/user/login	         | Ideális esetben jól működik, hibás adatokra jó hibákat dob |
| api/admin /register		 | Ideális esetben jól működik, hibás adatokra jó hibákat dob |
| api/admin/delete/{név}	 | Ideális esetben jól működik, hibás adatokra jó hibákat dob |
| api/user/user-update		 | Ideális esetben jól működik, hibás adatokra jó hibákat dob |
| api/caff		         | Ideális esetben jól működik, rossz bodyra nehezen érthető hibaüzenetek, de pontosak |	
| api/caff/bmp/search/{névrész}	 | Belsős adatbázis hibákat nem tud kezelni, de jó hibaüzenetet dob ideális esetben jól működik |
| api/caff/bmp/		         | Jól működik
| api/caff/bmp/{id}	         | Jól működik, hibás id-t jól jelez | 
| api/caff/modify		 | Jól működik, hibás id-t jól jelez |
| api/caff/delete		 | Jól működik |
| api/comment	                 | Ideális esetben jól működik, hibás adatokra jó hibákat dob |

## Adatbázis
Az adatbázisunkat MongoDB-vel készítettük. Ezt a döntést a tesztelés és fejlesztés könnyítésének céljából hoztuk, így hatékonyabban tudtunk haladni a feladatunkkal. Mivel ez nem éles projekt, ezért nem foglalkoztunk titoktartással, viszont tudjuk, hogy ez egy éles projekt keretén belül erre külön policy-t kell kialakítani, és nagy figyelmet kell fordítani ennek betartására.

A projekt tartalmaz egy `docker-compose.yml` fájlt a Mongo adatbázis létrehozásához.

Lokális futtatáshoz, amit tesztelés és fejlesztés céljából használtunk, módosítani kell a `backend/src/main/resources/application.properties` fájl `spring.data.mongodb.uri` property-jét, a `localhost`-ot kell átírni `dufart.hu`-ra.


# Frontend dokumentáció
A kliens Angular keretrendszerben készült.

A frontend-backend közötti kommunikáció saját REST API segítségével valósul meg, ezekhez mind backend, mind frontend oldalon azonos service-ek tartoznak. Frontendnél ezeket a service-eket hívják meg a különböző komponensek a HTTP GET/POST/PUT/DELETE hívásokat.  

## Komponensek
* **`app:`** Ez az alkalmazás alapkomponense. Itt található a navigációs sávként használt toolbar, ami a különböző oldalakra irányító gombokat jeleníti meg, illetve egy kijelentkezésre szolgáló Logout gombot is.

* **`main:`** Nem bejelentkezett felhasználókat átirányítja a bejelentkező oldalra (_auth_ komponens). Bejelentkezett felhasználók itt tekinthetik meg a feltöltött CAFF fájlokat, és egy gomb segítségével feltölthetnek új fájlokat is (_upload_ komponens). A lista egy elemére átkerülünk a kiválasztott CAFF fájl részleteit megjelenítő oldalra (_caff_ komponens).

![main-component](https://github.com/EszterBajmoczy/Simnyi/blob/main/wiki-images/frontend_home.png)

A keresőmező segítségével a fájlok között tud név alapján szűrni a felhasználó.

![main-component-search-example](https://github.com/EszterBajmoczy/Simnyi/blob/main/wiki-images/frontend_home_search.png)

* **`auth:`** A felhasználó ezen az oldalon tud regisztrálni, illetve bejelentkezni. Egy felhasználó egy felhasználónévvel és jelszóval rendelkezik. A jelszó mező típusát password-re állítottuk, így a begépelt szöveg nem jelenik meg a képernyőn.

![login](https://github.com/EszterBajmoczy/Simnyi/blob/main/wiki-images/frontend_login.PNG)

* **`profile:`** Ezen az oldalon lehetősége van a felhasználónak, hogy az aktuális jelszavát módosítsa.

![profile-settings](https://github.com/EszterBajmoczy/Simnyi/blob/main/wiki-images/frontend_profile_settings.png)

* **`caff:`** Egy adott CAFF file részleteit megjelenítő oldal. A parser segítségével megjelenítjük a CAFF file-t bmp formátumban, ezen kívül megtekinthető a fájl neve és a fájlhoz fűzött kommentek is. A fájl nevét admin felhasználó tudja szerkeszteni, a fájlhoz pedig bármilyen felhasználó tud kommenteket fűzni. Admin felhasználó továbbá el tudja távolítani a kommenteket, illetve törölheti a fájlt. A CAFF fájl egy gomb segítségével letölthető.

![caff-admin](https://github.com/EszterBajmoczy/Simnyi/blob/main/wiki-images/frontend_admin_getBmpById.png)

* **`upload:`** Ezen az oldalon tudja kiválasztani a felhasználó a feltöltendő CAFF fájlt. Az Upload gomb megnyomása után feltöltődik a kép, mely a kezdőoldalon (_main_ komponens) található listában meg is fog jelenni. 

![upload](https://github.com/EszterBajmoczy/Simnyi/blob/main/wiki-images/frontend_upload_file.png)

* **`admin:`** Admin felhasználók számára készült kezelőfelület, ahol admin felhasználókat lehet beregisztrálni, illetve felhasználókat lehet eltávolítani. Az adminok a többi felhasználóhoz hasonlóan felhasználónévvel és jelszóval rendelkeznek, ezeket kell megadni az ő regisztrációjukkor is. Felhasználó eltávolításához a hozzá tartozó felhasználónevet kell ismerni, ezt kell beírni a _Username_ mezőbe, gomb megnyomásakor eltávolítódik a felhasználó az adatbázisból.

![admin](https://github.com/EszterBajmoczy/Simnyi/blob/main/wiki-images/frontend_admin.PNG)

# Natív komponens dokumentáció
A project tartalmaz egy a Ciff és Caff file-okhoz íródott parser-t.
Ez a parser “.bmp” (statikus) előnézetet generál az egyes file-ok böngészésének elősegítése érdekében.

### A felépítés:
A parser c++ nyelven íródott, így a memórihasználatot, és sebességet jobban tudjuk kontrollálni. Három fő file-ból áll, a “Ciff.h” és “Caff.h” header file-okból, amik leírják a kiterjesztés adatstruktúráját, és a “main.cpp” file-ból, amie zek segítségével létrehozza a bmp file-t.

(Az adatokat megfelelő méretű unsigned integer formátumban tároljuk, így gyakorlatilag bit-ről bit-re menthetőek fölösleges memóriafoglalás nélkül.)

A header file-ok struktúrája megegyezik az alábbi helyen leírt file-ok felépítésével:
* Caff: [https://www.crysys.hu/downloads/vihima06/2020/CAFF.txt](https://www.crysys.hu/downloads/vihima06/2020/CAFF.txt)
* Ciff: [https://www.crysys.hu/downloads/vihima06/2020/CIFF.txt](https://www.crysys.hu/downloads/vihima06/2020/CIFF.txt)

### A feldolgozás menete:
A “main.cpp” két argumentumot kap, a Caff file elérési útvonalát, valamint a mentendő file leendő elérési útvonalát. (ilyen sorrendben). Ezeket ellenőrzi, és amennyiben léteznek, elkezdi a feldolgozást. Létrehoz egy üres Caff változót, amit elkezd feltölteni.

A header-t a credit-eket és az animációt külön függvény olvassa, minden adatot rendszerez, majd megalkot egy bitmap-et, amit a fent említett helyre ment.

Ha a futtatás valamilyen hibába ütközik, újra kell fordítani a parsert, mert az általunk fordított és feltöltött verzió lehetséges, hogy nem ugyanolyan rendszerre készült.

## Tesztelés

### Memória használat:
A memória használatot Valgrind-dal teszteltük.

A kimenetből látszik, hogy nincs a rendszerben memória szivárgás.

![memory-usage](https://github.com/EszterBajmoczy/Simnyi/blob/main/wiki-images/backend_teszteles_kep1.png)
 
### G++
A tesztelés közben a Valgrind nem akart elindulni, így g++-szal is lebuildeltük a projektet, ami szerencsés véletlen, hisz potenciális problémaforrásként megmutatta, hogy int-eket hasonlítunk össze a más értékhatárokkal rendelkező uint64_t-kkel. Ezt javítottuk.

![gpp](https://github.com/EszterBajmoczy/Simnyi/blob/main/wiki-images/backend_teszteles_kep2.png)
 
