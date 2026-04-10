# Kirjastot
Sovellus käyttää ulkoisia kirjastoja sekä joitakin itse luotuja kirjastoja.

## Ulkoiset kirjastot
Ulkoiset kirjastot ladataan **Node Package Manager** -komennoilla **NPM**-repositoriosta. Sovellus käyttää seuraavia ulkoisia kirjastoja:

| Kirjasto | Käyttötarkoitus | Asennuskomento |
|---|---|---|
Express | URL-reititys ja sivujen renderöinti | `npm install express`
Express-Handlebars | Sivumallinne (template) dynaamisen datan esittämiseen | `npm install express-handlebars`
Express-session | Evästeet istuntotietojen tallentamiseen | `npm install express-session`
dotenv | Ympäristömuuttujien käsittely | `npm install dotenv`
pg | PostgreSQL-tietokantojen käyttäminen | `npm install pg`
pg-pool | Useiden samanaikaisten tietokantayhteyksien tuki | `npm install pg-pool`

## Omat kirjastot
Tavoitteena on pitää pääohjelma `app.js` mahdollisimman lyhyenä ja helposti luettavana. Web-palvelimen perustoimintoihin ja URL-reititykseen kuulumattomat tehtävät on määritelty erillisissä moduuleissa. Ne ilmenevät seuraavasta taulukosta:

| Kirjasto | Käyttötarkoitus | 
|---|---|
postgres-tools | Tietokantaan liittyvät operaatiot

# Projektin hakemistorakenne
Projektia varten luodaan seuraava hakemistorakenne:

<img width="304" height="697" alt="kansiorakenne_updated drawio" src="https://github.com/user-attachments/assets/ac572ad6-4921-4f12-824b-df4d1cb61dc8" />


## Juurihakemisto 
Projektin juurihakemistossa on pääohjelma `app.js` sekä itse tehdyt kirjastot sekä ulkoisten kirjastojen lataamiseen tarvittavat tiedostot. Tiedostojen nimet ja käyttötarkoitukset ilmenevät seuraavasta taulukosta.
| Tiedosto | Käyttötarkoitus | 
|---|---|
`app.js`| Varsinainen Express-sovellus, projektin pääohjelma 
`postgres-tools.js` | Moduuli tietokantaoperaatioiden suorittamiseen
`settings.json`| Sovelluksen asetukset
`package.json`| Sovelluksen tiedot ja riippuvuudet
`package-lock.json`| Tallennetut riippuvuudet
`.gitignore` | Estää node.js:n roskatiedostojen päivitykset etärepositorioon

## Public
Hakemistosta löytyvät alihakemistot sivujen staattisille elementeille, kuten **css**-tiedostoille, kuville, kuvakkeille ja selainpään javascript-koodille.

## Views
Hakemistossa sijaitsevat **handlebars**-sivupohjat kullekin sivuston sivulle. Sivupohjissa on sivun `body`-osan elementit. `head`-elementin sisältö on määritelty tiedostossa `main.handlebars` ja se on tallennettu alihakemistoon `layouts`. Sivuilla toistuvat elementit on tallennettu `partials`-hakemistoon.

```html
<!DOCTYPE html>
<html lang="fi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Node-kertaus</title>
</head>
<body>
    {{{body}}}
</body>
</html>

```
`{{{body}}}` on paikkamerkki varsinaisille handlebars-sivuille. Niissä on vain html body-elementtiin kuuluvia osia.

> :bulb: Jos haluat kirjoittaa Handlebars-tiedostoon kommentteja, se tehdään näin: `{{!-- This is a comment --}}`.

Useammalla sivulla käytetty valikko `menu.handlebars` on tallennettu `views\partials`-hakemistoon. Yksittäisillä sivuilla valikko tuodaan näkyviin seuraavasti:

```html
<body> 
    {{>menu}}   
    <div class "container">
        <h1>Auton kaikki ajot</h1>
        <p>Seuraavasta taulukosta näkyy valitsemasi auton kaikki ajot</p>
        <table class="diary-table">
            <tr>
                <th>Kuljettaja</th>
                <th>Tarkoitus</th>
                <th>Lähtö</th>
                <th>Paluu</th>
            </tr>
            {{#each diaryData}}
            <tr class="tr-highlighted">         
                <td>{{nimi}}</td>
                <td>{{tarkoitus}}</td>
                <td>{{otettu}}</td>
                <td>{{palautettu}}</td>
            </tr>
            {{/each}}
        </table>
    </div>
</body>
```
Huomaa merkintätapa `{{> partials_tiedoston_nimi}}`.

## docs
Hakemisto on tarkoitettu sovelluksen dokumenttien säilyttämiseen. Wiki-sivujen kuvat löytyvät alihakemistosta `pictures`.

# Handlebars-sivut

| Handlebars-sivun nimi | käyttötarkoitus | selaimen URL |
|---|---|---|
main | Elementtien asettelu | -
menu | Sivunavigointi | -
index | Sisäänkirjautuminen | `/`
welcome | Näyttää sisään kirjautuneen käyttäjän tiedot | `welcome`
vehiclelist | Kaikkien ajoneuvojen tiedot kortteina | `vehiclelist`
diary | Kaikkien ajoneuvojen ajot taulukkomuodossa | `diary`
filterDiary | Ajojen suodattamisen arvojen valinta | `filterDiary`
filteredDiary | Suodatuksessa valittujen arvojen mukainen ajopäiväkirja |
vehicleDetail | Ajossa olevan ajoneuvon tiedot | `vehicleDetail?register=[rekisterinumero]`
vehiclePosition | Ajossa olevan ajoneuvon sijainti | `vehiclePosition?register=[rekisterinumero]`
vehicleDiary | Ajoneuvon kaikki ajot taulukkona | `vehicleDiary?register=[rekisterinumero]`
diaryTax | Ajotiedot verottajan vaatimusten mukaisesti |


iconList
invalidPassword | Virheilmoitus salasana |
invalidUserName | Virheilmoitus käyttäjätunnus |
notAuthorized |  Virheilmoitus käyttäjärooli / oikeudet | 

_vehicles | Ajoneuvojen tiedot taulukkona |_


### Handlebarsin päivitys

GitHubin Dependapot alerts antoi varoituksen package-lock.jsonin haavoittuvuuksista ja kehotti päivittämään handlebarsin version.

Version päivitys käy helpoiten terminaalissa komennolla `npm install handlebars@latest`.
Haavoittuvuuksien korjaamiseksi annetaan komento `npm audit fix`.
Varmistaaksesi, että haavoittuvuudet ovat poistuneet, voit vielä ajaa komennon `npm audit`.
