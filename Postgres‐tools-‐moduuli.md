# Funktioita tietokannan käsittelyyn
Moduulissa on funktioita, jotka mahdollistavat PostgreSQL-tietokannan käyttämisen sovelluksesta käsin. Funktiot perustuvat **Node-Pg**-kirjastoon ja siihen kuuluvaan **Pg-Pool**-luokkaan. 

Moduuliin on määritelty seuraavat funktiot. Funktioiden toiminta on kuvattu lisäämällä määrityksiin docstring-ohjeet. Moduulissa on määritelty tietokantayhteyden muodostus `connection`-olioon. Se sisältää tarvittavat parametrit. Kaikki funktiot ovat asynkronisia.

| Funktio | Käyttötarkoitus |
|---|---|
`insertQuery` | Tiedon lisääminen tauluun SQL-lauseen avulla
`selectQuery` | Kyselyn suorittaminen SQL-lauseen avulla
`getVehicleData`| Palauttaa `autojen_tila`-näkymän tiedot
`getFreeVehicles`| Palauttaa `vapaana`-näkymän tiedot
`getVehiclesInUse`| Palauttaa `ajossa`-näkymän tiedot
`getVehicleDetails2`| Palauttaa `aktiivinen_ajo`-näkymästä halutun auton tiedot rekisterinumeron perusteella
`runQueryWithValues`| Palauttaa tulosjoukon objektina annetun SQL-lauseen ja siihen liittyvien arvojen perusteella
`getDiary`| Palauttaa `ajopaivakirja`-näkymän tiedot
`getLocationByReg`| Palauttaa `ajopaivakirja`-näkymästä auton tiedot rekisterinumeron perusteella
`convertToDateTimeObject`| Muuntaa aikaleiman web-käyttöön soveltuvaksi merkkijonoksi, esim. 2025-12-01 10:30

Moduulia varten on luotu omat testit tiedostoon `postgres-tools.test.js`. Testaus vaatii `pool`-olion lisäämisen moduulin julkaistaviin elementteihin.