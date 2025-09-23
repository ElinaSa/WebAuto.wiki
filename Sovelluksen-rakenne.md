# Kirjastot
Sovellus käyttää ulkoisia kirjastoja sekä joitakin itse luotuja kirjastoja.

## Ulkoiset kirjastot
Ulkoiset kirjastot ladataan **Node Package Manager** -komennoilla **NPM**-repositoriosta. Sovellus käyttää seuraavia ulkoisia kirjastoja:

| Kirjasto | Käyttötarkoitus | Asennuskomento |
|---|---|---|
Express | URL-reititys ja sivujen renderöinti | `npm install express`
Express-Handlebars | Sivumallinne (template) dynaamisen datan esittämiseen | `npm install express-handlebars`
pg | PostgreSQL-tietokantojen käyttäminen | `npm install pg`
pg-pool | Useiden samanaikaisten tietokantayhteyksien tuki | `npm install pg-pool`

## Omat kirjastot
Tavoitteena on pitää pääohjelma `app.js` mahdollisimman lyhyenä ja helposti luettavana. Web-palvelimen perustoimintoihin ja URL-reititykseen kuulumattomat tehtävät on määritelty erillisissä moduuleissa. Ne ilmenevät seuraavasta taulukosta:

| Kirjasto | Käyttötarkoitus | 
|---|---|
postgres-tools | Tietokantaan liittyvät operaatiot

# Projektin hakemistorakenne
Projektia varten luodaan seuraava hakemistorakenne:

<img width="349" height="767" alt="image" src="https://github.com/user-attachments/assets/465e2c25-3e67-4165-9b96-8e62a9e593ee" />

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
Hakemistossa sijaitsevat **handlebars**-sivupohjat kullekin sivuston sivulle. Sivupohjissa on sivun `body`-osan elementit. `head`-elementin sisältö on määritelty tiedostossa `main.handlebars` ja se on tallennettu alihakemistoon `layouts`.

```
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

## docs
Hakemisto on tarkoitettu sovelluksen dokumenttien säilyttämiseen. Wiki-sivujen kuvat löytyvät alihakemistosta `pictures`.

