# Postgresql-palvelin

Palvelimen asetukset ovat seuraavat:

```
// Määritellään tietokantayhteyden parametrit
const pool = new Pool({
    user: 'websovellus',
    password: 'Q2werty7',
    host: '127.0.0.1',
    port: '5432',
    database: 'autolainaus'
});
```
Käyttäjällä `websovellus` on seuraavat oikeudet tietokantaobjekteihin:
| Objekti | Tyyppi | Oikeudet |
|---|---|---|
kaikki tietokannat | tietokanta | login
ajossa | näkymä | select, reference (rx)
vapaana | näkymä | select, reference (rx)
ajopaivakirja | näkymä | select, reference (rx)
autoittain | näkymä | select, reference (rx)
autosivu | näkymä | select, reference (rx)

Muihin tietokantaobjekteihin `websovellus`-roolilla ei ole oikeuksia.