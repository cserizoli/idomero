ZOLI 7 NAPOS KIHÍVÁSA – TELEPÍTÉSI ÚTMUTATÓ

A csomag tartalma:
- index.html                 az alkalmazás
- background.webp            a legutóbb küldött, DISCIPLINE feliratú háttérkép
- manifest.webmanifest       telepítési adatok és alkalmazásnév
- sw.js                      offline gyorsítótár (v3)
- icon-192.png, icon-512.png alkalmazásikonok

GITHUB PAGES KÖZZÉTÉTEL
1. A GitHub idomero repository Code oldalán válaszd az Add file > Upload files lehetőséget.
2. Csomagold ki ezt a ZIP-et.
3. A ZIP-BEN LÉVŐ ÖSSZES FÁJLT töltsd fel a repository gyökérkönyvtárába. Az új fájlokkal írd felül a régi index.html és sw.js fájlokat.
4. Győződj meg róla, hogy a background.webp is a gyökérkönyvtárban van, és felülírja a korábbi háttérképet.
5. Kattints a Commit changes gombra.
6. Actions alatt várd meg a pages build and deployment zöld pipáját.

A webcím változatlan:
https://cserizoli.github.io/idomero/

IPHONE FRISSÍTÉS
- Zárd be az alkalmazást teljesen, majd nyisd meg újra.
- Ha a régi kinézet marad, nyisd meg a webcímet Safariban, frissítsd az oldalt, majd indítsd újra a főképernyőre telepített appot.
- Ha továbbra is a régi háttér látható, távolítsd el az ikont a főképernyőről, nyisd meg az oldalt Safariban, majd add hozzá ismét a Főképernyőhöz.

FONTOS
A mérés mentési kulcsa változatlan maradt, így ugyanazon az eszközön a korábban elmentett mérési állapot megmarad. Az adatok továbbra is helyben tárolódnak, nem szinkronizálódnak automatikusan más eszközök között.

GOMBOK
- START: elindítja a mérést és rögzíti a kezdés időpontját.
- STOP: megállítja a mérést.
- FOLYTATÁS: a korábban mért időtől folytatja.
- NULLÁZÁS: törli az aktuális mérést; a következő START új mérést indít.
