# Yksikkötestaus
Yksikkötestausta (unit testing) tehdään **Jest**-kirjaston avulla. Kirjasto asennetaan komennolla `npm install --save-dev jest`, jolloin siitä tulee projektin sovelluskehitysriippuvuus. Testejä voidaan ajaa komentoriviltä ja sitä tarkoitusta varten muokataan `package.json`-tiedoston `scripts`-lohkosta `test`-avaimen arvoa: 

```json
"scripts": {
  "test": "jest"
},
```
Visual Studio Codea varten on useita laajennuksia, jotka mahdollistavat automatisoidun testien suorittamisen. Tässä projektissa käytetään **Jest**-laajennusta, jonka tekijä on **Orta**. Laajennuksen asennuksen jälkeen testitulokset saadaan näkyviin Visual Studio Coden vasemman reunan kuvakepalkista **tests**-painikkeella. Kun JavaScript-tiedosto tallennetaan, testit suoritetaan automaattisesti.

![Jest-laajennus](https://github.com/ElinaSa/WebAuto/blob/development/docs/pictures/JestTestausVSCode.png)

Testien tila näkyy myös ikkunan alareunan tilarivillä: 

![Jest status](https://github.com/ElinaSa/WebAuto/blob/development/docs/pictures/JestTestResults.png)

# Testien kirjoittaminen
Testit kirjoitetaan testitiedostoihin. Perinteisesti Jest-kirjastossa on tehty oma testi kullekin testattavalle luokalle tai funktiolle. Nykyisin kirjasto mahdollistaa useamman testin tallentamisen samaa testitiedostoon. Jotta testaussovellukset löytävät testit, ne on nimettävä oikealla tavalla: `moduuli.test.js`, `moduuli`-sana korvataan testattavan moduulin nimellä. 

Testausta varten moduulin luokat ja funktiot on julkaistava. Tämä tehdään moduulin lopussa olevalla komennolla `module.exports`. Joskus joudutaan testausta varten julkaisemaan kirjastosta komponentteja, joita ei tarvitse normaalisti moduulia (kirjastoa) käytettäessä julkaista. Esim. testattaessa moduulin `postgres-tools.js` toimintoja

```javascript
module.exports = {pool, insertQuery, selectQuery, getFreeVehicles, getVehiclesInUse, getVehicleDetails, 
getVehicleDetails2, getDiary, runQueryWithValues, getLocationByReg, getVehicleData };
```
Testitiedostossa tuodaan testattava moduuli `require`-komennolla:
```javascript
const pgTools =require('./postgres-tools')
```
> :warning: Vaikka testattava moduuli on samassa hakemistossa testaustiedoston kanssa, sen polku pitää määritellä. Tästä syystä projektin juuressa olevien moduulien eteen pitää muistaa lisätä `./` Huomaa unix-tyyppinen hakemistoerotin.

## Useamman testin sijoittaminen samaan tiedostoon
Jos halutaan suorittaa useampia testejä yhdessä testaustiedostossa, testit on sijoitettava `describe`-funktion sisälle:

```javascript
// Container function to include several test functions
describe('a string to describe the module to be tested', () => {

  // 1st test for object or function in the module
  test('a string to identify function or object etc to be tested', () => {

  ...

  });

  // 2nd test for object or function in the module
  test('a string to identify function or object etc to be tested', () => {

  ...

  });

})
```

## Synkronisen koodin testaaminen
Silloin kun testataan funktioita tai metodeja, joissa ei ole käytetty callback-funktioita, promise- tai async-await -rakenteita, testin kirjoittaminen on suoraviivaista:

```javascript
// A test code for function named someFunction from module importedModule
    test('testing someFunction', () => {
          
        // Call the function and check if returned results are correct
        expect (importedModule.someFunction(parameters)).toBe(expectedValue);
        });

```

## Asynkronisen koodin testaaminen
Seuraavassa esimerkissä testataan postgres-tools -moduulin asynkronista funktiota:

```javascript
// A test code for async function named someFunction for module importedModule
   test('testing someFunction', () => {

      // Call the function and check if returned results are correct
      importedModule.someFunction(parameters)then((returnValue) => {
          expect(returnValue).toBe(expectedValue);
      });
   })
```

## Tulosten vertaaminen
Funktioita ja olioiden ominaisuuksia testattaessa voidaan käyttää erilaisia vertailuja (matchers). Usein halutaan tutkia palauttaako funktio jonkin tietyn arvon. Silloin käytetään `toBe`-vertailua. Se ei kuitenkaan yleensä toimi objektien vertailussa, koska verrattava olio ja testin tulos sijaitsevat eri muistipaikoissa. Olioiden vertailussa voi käyttää `toEqual`-vertailua. Esim. tietokantakyselyt palauttavat olioita, jolloin vertailu voisi olla esi. seuraava: `expect(resultset.rows).toEqual(correctResultset);`.

[Esimerkkejä vertailusta](https://jestjs.io/docs/using-matchers)

# APIn testaaminen

APIa voisi testata esim. Postmanin avulla. Tällä kertaa kuitenkin päädyimme lataamaan VS Codeen laajennuksen. Kun laajennus on ladattu nettisivuilta, se pitää vielä asentaa VS Coden laajennuksissa. 

VS Codelle sopivia vaihtoehtoja olisi mm. Bruno, Thunder Client, EchoAPI ja REST Client.

Brunoa kokeiltiin, mutta sen käyttö ei tuntunut kovin selkeältä. [Bruno](https://www.usebruno.com/downloads) 
[Thunder Client](https://www.thunderclient.com/)
[text](url)