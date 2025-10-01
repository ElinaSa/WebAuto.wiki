# Yksikkötestaus
Yksikkötestausta (unit testing) tehdään **Jest**-kirjaston avulla. Kirjasto asennetaan komennolla `npm install --save-dev jest`, jolloin siitä tulee projektin sovelluskehitysriippuvuus. Testejä voidaan ajaa komentoriviltä ja sitä tarkoitusta varten muokataan `package.json`-tiedoston `scripts`-lohkosta `test`-avaimen arvoa: 

```json
"scripts": {
  "test": "jest"
},
```
Visual Studio Codea varten on useita laajennuksia, jotka mahdollistavat automatisoidun testien suorittamisen. Tässä projektissa käytetään **Jest**-laajennusta, jonka tekijä on **Orta**. Laajennuksen asennuksen jälkeen testitulokset saadaan näkyviin Visual Studio Coden vasemman reunan kuvakepalkista **tests**-painikkeella. Kun JavaScript-tiedosto tallennetaan, testit suoritetaan automaattisesti.
