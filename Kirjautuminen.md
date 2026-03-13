# Kirjautuminen ja käyttöoikeuksien tarkistaminen

Sovelluksen kotisivulla `/` syötetään käyttäjätunnus ja salasana. Niiden oikeellisuus tarkistetaan `/welcome-sivulla`. Jos lähetetyt tiedot löytyvät `webuser`-taulusta, luodaan istuntomuuttujat. Jos ei löydy, renderöidään virhesivu. Virheen syy kannattaa selvittää perusteellisesti: onko tunnus väärä vai salasana. Käyttäjälle on määritelty rooli: opettaja, opiskelija tai hallinto. Tämä tieto ratkaisee, pääseekö henkilö haluamalleen sivulle. Roolitieto tarkistetaan istunnon ominaisuuksista aina ennen sivun näyttämistä. Jos roolia ei ole, käyttäjä ohjataan kotisivulle täyttämään kirjautumislomaketta.

<img width="305" height="835" alt="image" src="https://github.com/user-attachments/assets/47c8c0ff-9418-44e0-85ec-cffec3bd8c81" />


# Kirjautumistietojen lähettäminen

Sovelluksen aloitussivulla pyydetään käyttäjältä käyttäjätunnuksena Rasekon myöntämä sähkpostiosoite ja salasana, joka määritellään työpöytäsovelluksesta käyttöoikeuden myöntämisen yhteydessä. Aloitus-sivulle luodaan lomake, jonka avulla tiedot lähtetetään palvelimelle. Kirjautumistiedot käsitellään `/welcome-sivulla`. Sovelluskehitysvaiheessa kirjautumistiedot lähetetään salaamattomina `http`-protokollan avulla. Tuotannossa käytetään https-protokollaa, joka salaa liikenteen. Jotta käyttäjätunnukset ja salasanat eivät näkyisi lomakeen tietoja lähetettäessä, käytetään `POST`-metodia. Seuraavassa koodikatkelmassa on lomakkeen koodi `index.handlebars`-tiedostossa.

```handlebars
{{!-- Home page for login --}}
<div class="container">
    <div class="alignment-box">
    <form action="/welcome">
        <label for="user">Sähköpostiosoite</label><br>
        <input class="input-field" type="email" name="user" id="user"><br>
        <label for="password">Salasana</label><br>
        <input class="input-field" type="password" name="password" id="password"><br>
        <input class="raseko-button" type="submit" value="Kirjaudu">
    </form>
    </div>
</div>
```
<img width="964" height="263" alt="image" src="https://github.com/user-attachments/assets/9f07495e-3097-4858-9557-e96a296828c4" />


Kun oletuslomakerakenne luodaan Visual Studio Codessa, `form`-elementin `method`-attribuuttia ei automaattisesti määritellä, jolloin oletustoiminto on `GET`, jonka seurauksena käyttäjätunnus ja salasana näkyvät URL-osoitteessa. `POST`-metodi sijoittaa lomakkeen kenttien arvot sivun `body`-elementtiin, kun lähetyspainiketta painetaan. Silloin, kun tiedot ovat sivun body-elementissä, reititys tehdään `POST`-metodilla ja data luetaan `body`-elementistä:

```javascript
app.post('/welcome', (req, res) => {
    console.log('Welcome-sivulle lähetetty dataa POST-metodilla')
    console.log('Body-osa', req.body )
    res.render('welcome',{user: req.body.user})
})
```
Kirjautumistiedot käsitellään reitityksessä ja tulos näytetään `welcome.handlebars`-sivulla:

```handlebars
{{!-- Page for showing authentication data --}}
<body>
    <div class="container">
        <h1>Tervetuloa RASEKO:n ajoneuvojärjestelmään</h1>
        <h2>{{user}}</h2>
    </div>
</body>
```
<img width="790" height="219" alt="image" src="https://github.com/user-attachments/assets/7d2cc93b-7d95-4e23-b524-0cdb0c156f01" />

# Käyttäjän pitäminen kirjautuneena
HTTP- ja HTTPS-protokollaa käytettäessä ei muodosteta samanlaista istuntoa (session) kuin perinteisissä asiakas-palvelin -sovelluksissa. Kun käyttäjä suorittaa jonkin operaation ja siirrytään uudelle sivulle, tunnistautumistiedot eivät ole enää käytettävissä, koska teknisesti on kyseessä uusi istunto. Eräs ratkaisu ongelmaan on tallentaa käyttäjän tiedot *evästeeseen* (cookie), joka tallentuu selainkoneeseen. Silloin, kun koneella on eväste käytössään käyttäjätunnuksen ja salasanan asemesta tarkistetaan evästeen tiedot. Jos ne löytyvät selainkoneesta eivätkä ne ole ajallisesti vanhentuneita, voidaan jatkaa palvelimen käyttämistä. Palvelin pitää tietoja keskusmuistissaan tai tallentaa ne sopivaan tietokantaan. Toinen yleisesti käytetty menetelmä on **JWT (JSON Web Tokens)**, joka tarjoaa hieman erilaisen tavan ylläpitää käyttäjätietoja.

## Express-session-kirjasto
Seuraavassa esimerkissä otetaan käyttöön istuntojen hallinta `express-session`-kirjaston avulla. Kirjasto asennetaan komennolla `npm install express-session`. Kirjaston asennuksen jälkeen se otetaan käyttöön ja tehdään tarvittavat asetukset:

```javascript
// WEB APPLICATION FOR SERVING RASEKO'S VEHICLE LENDING DATABASE
// ===============================================================

// LIBRARIES
// ---------

// External libraries
// ------------------

// Express Web Server
const express = require('express');

// Handlebars templating engine for Express
const {engine} = require('express-handlebars');

// Session handler to store login information
const session = require('express-session');

...

// Setup session handler
app.use(session({
    secret: 'hippopotamus', // Signing passphrase for cookies
    resave: false, // Unmodified sessions will not be saved
    saveUninitialized: false, // Unmodified new sessions will not be saved
    cookie: {
        maxAge: 600000 // Max lifetime for the cookie in ms, 10 minutes
    }
}));
```
Sovellukseen määritellään reitit kirjatumista (authentication) ja käyttöaikeuksien myöntämistä (authorization) varten.

```javascript
// Route to home page containing login form
app.get('/', (req, res) => {
    res.render('index')
});

app.post('/welcome', (req, res) => {
    console.log('Welcome-sivulle lähetetty dataa POST-metodilla');
    console.log('Body-osa', req.body );
    // Set session data
    req.session.user =
        { id: 1, username: req.body.user, authorized: true };
    res.render('welcome',{user: req.body.user});
});

app.get('/cookieTest', (req, res) => {
    console.log('Istuntotiedot cookieTest-sivu:', req.session)
    res.render('cookieTest', {sessionUser: req.session.user.username,
        sessionEnds: req.session.cookie._expires
    })
});

app.get('/logout', (req, res) => {
    req.session.destroy((err) => {
        if(err) {
            res.render('logoutError');
        }
        else {
            res.render('logout');
        }
    })
})
```
Esimerkissä aloitussivun `/ index.handlebars`-lomake lähettää käyttäjätunnuksen ja salasanan `/welcome`-osoitteeseen. Niiden perusteella luodaan istuntotiedot, joissa on käyttäjätunnus, nimi sekä tieto käyttöoikeudesta. Esimerkistä on jätetty pois varsinainen käyttöoikeuksien tarkistus tietokannasta. Sivun latauspyynnön mukana tulee istunto-objekti, joka sisältää käyttäjän koneeseen tallennettavan evästeen tiedot. Istuntotietoihin lisätään tässä vaiheessa käyttäjätunnus ja muut tarvittavat tiedot, joiden perusteella päätetään saako käyttäjä avata jonkin tietyn sivun.

`/cookieTest`-osoitteessa luetaan istuntotietoja ja näytetään ne konsolilla. Käyttäjän nimi ja istunnon vanhenemishetki näytetään myös `cookieTest.handlebars`-sivulla. `/logout`-sivulla tuhotaan tehty istuntotunniste.

<img width="642" height="278" alt="image" src="https://github.com/user-attachments/assets/fb32fec2-e050-46ca-be30-5a5488c851bb" />

Sovellus vaatii varautumisen siihen, että järjestelmään yritetään tulla ilman kirjautumista joko tahallisesti tai siten, että sivun URL-osoite on tallentunut selaimen sivuhistoriaan. Jos istuntotiedot ovat puutteelliset, käyttäjä ohjataan takaisin aloitussivulle komennolla `res.redirect('/');`. Siellä annettujen oikeiden kirjautumistietojen jälkeen `/welcome`-reitin koodi luo tarvittavat käyttäjätiedot ja liittää ne istunnon tietoihin.


