# Felhasznált libraryk.
### Bootstrap
Napjaink legnépszerűbb front-end keretrendszere

### Jquery
JavaScript könyvtár, mely a HTML kód, és a kliensoldali JavaScript közötti kapcsolatot hangsúlyozza

### Smarty
PHP alapú webes sablonrendszer. Fő feladata, hogy szétválassza az alkalmazás logikáját, illetve a megjelenítési réteget. A Smarty modell-nézet-vezérlő szerűen sablonfájlokat használ, melyekben speciális Smarty „tagek” segítségével határozható meg a generált HTML, vagy XML kód.
 
Google map
Openlayers.org


## PHP Data Objects (PDO) nevű adatbázis-elérési absztrakciós réteg használata.
PDO egy adatbázis-elérési absztrakciós réteget biztosít: egy olyan absztrakt programozói felületet, mely utasításkészletében nem függ a mögötte álló adatbázis-kezelőtől. A PDO önmagában csak egy egységes programozói felületet biztosít, nem lehetséges csak vele SQL utasítások futtatása, az egyes adatbázisok eléréséhez adatbázis-specifikus PDO vezérlőkre van szükség, amelyek az adott adatbázis-kezelő függvények segítségével implementálják a PDO absztrakt interfészét. A PDO-n keresztül már sokféle adatbázis-kezelő érhető el: MySQL, Oracle, MS SQL, PostrgreSQL, SQLite, stb. 