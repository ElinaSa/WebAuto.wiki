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
