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
