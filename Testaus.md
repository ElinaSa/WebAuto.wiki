# Yksikkötestaus
Yksikkötestausta (unit testing) tehdään **Jest**-kirjaston avulla. Kirjasto asennetaan komennolla `npm install --save-dev jest`, jolloin siitä tulee projektin sovelluskehitysriippuvuus. Testejä voidaan ajaa komentoriviltä ja sitä tarkoitusta varten muokataan `package.json`-tiedoston `scripts`-lohkosta `test`-avaimen arvoa: 

```json
"scripts": {
  "test": "jest"
},
```
Visual Studio Codea varten on useita laajennuksia, jotka mahdollistavat automatisoidun testien suorittamisen. Tässä projektissa käytetään **Jest**-laajennusta, jonka tekijä on **Orta**. Laajennuksen asennuksen jälkeen testitulokset saadaan näkyviin Visual Studio Coden vasemman reunan kuvakepalkista **tests**-painikkeella. Kun JavaScript-tiedosto tallennetaan, testit suoritetaan automaattisesti.

![Jest-laajennus](https://github.com/ElinaSa/WebAuto/blob/development/docs/pictures/JestTestausVSCode.png)

# Testien kirjoittaminen
Testit kirjoitetaan testitiedostoihin. Perinteisesti Jest-kirjastossa on tehty oma testi kullekin testattavalle luokalle tai funktiolle. Nykyisin kirjasto mahdollistaa useamman testin tallentamisen samaa testitiedostoon. Jotta testaussovellukset löytävät testit, ne on nimettävä oikealla tavalla

[text](https://github.com/ElinaSa/WebAuto/blob/development/docs/pictures/JestTestResults.png)
