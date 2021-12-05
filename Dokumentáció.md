# Backend dokumentáció
A backend látja el a frontendünket információval, kommenteket, caff file-okat, és bmp-ket tud küldeni, hogy ezeket távolról el lehessen érni.
## A felépítés:
Egy spring boot szerver, mongodb adattárral. Az adatok elérését authorizált módon teszi lehetővé. Az authorizáció JWT tokenekkel történik. Megkülönböztetünk felhasználót és admint, a jogaikról a specifikációban részletesen beszámolunk. A felhasználó a token-nel azonosítani tudja magát, és eléri a jogosultsági körébe illeszkedő végpontokat.
### A token felépítése:
**Header:** 
* algoritmus és token típus

**Payload:**
* jogosultságok (vagy admin, vagy user)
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


# Frontend dokumentáció
asd

# Natív komponens dokumentáció
asd