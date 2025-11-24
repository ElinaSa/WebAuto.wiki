

Sovelluksen aloitussivulla pyydetään käyttäjältä käyttäjätunnuksena Rasekon myöntämä sähkpostiosoite ja salasana, joka määritellään työpöytäsovelluksesta käyttöoikeuden myöntämisen yhteydessä. Aloitus-sivulle luodaan lomake, jonka avulla tiedot lähtetetään palvelimelle. Kirjautumistiedot käsitellään `/welcome-sivulla`. Sovelluskehitysvaiheessa kirjautumistiedot lähetetään salaamattomina `http`-protokollan avulla. Tuotannossa käytetään https-protokollaa, joka salaa liikenteen. Jotta käyttäjätunnukset ja salasanat eivät näkyisi lomakeen tietoja lähetettäessä, käytetään `POST`-metodia. Seuraavassa koodikatkelmassa on lomakkeen koodi `index.handlebars`-tiedostossa.

```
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
<img width="970" height="269" alt="image" src="https://github.com/user-attachments/assets/8d691733-631d-420a-8b4e-e6781ef606a9" />
