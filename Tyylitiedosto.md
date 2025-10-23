# Tyylimääritykset

Sovelluksen tyylit on määritelty tiedostossa `style.css`. Se sijaitsee `public\css`-hakemistossa. Käytettävä tyylitiedosto on määritelty `main.handlebars`-tiedostossa, joka on tallennettu hakemistoon `views\layouts`.

## Sivuston värit 

Sivujen elementeissä käytetään Rasekon graafisen ohjeistuksen mukaisia värejä.
<img width="917" height="490" alt="image" src="https://github.com/user-attachments/assets/587c0e30-9ec4-4b18-8908-f8ee2a7d8c8a" />


## CSS-luokat

Tyylimäärityksissä käytettävät luokat ilmenevät seuraavasta taulukosta.

| Luokka | Käyttötarkoitus | 
|---|---|
`.container`| Yleinen määritys yksittäisen auton tms. tietojen esittämiseen sivulla: koko ja marginaalit
`.card-group`| Autokorttien ryhmä: float, välit ja marginaalit
`.card-ajossa`| Autokortin muotoilut: float, värit, välit ja marginaalit
`.card-vapaana`| Autokortin muotoilut: float, värit, välit ja marginaalit
`.vehicle-image`| Auton kuvan skaalaus ja reunat
`.card-body`| Autokortin marginaalit
`.card-title`| Autokortin otsikon asetukset
`.card-text`| Autokortin leipätekstin asetukset
`.ajossa-btn`| Autokortin linkkinä toteutetun painikkeen asetukset
`.vapaana-btn`| Autokortin linkkinä toteutetun painikkeen asetukset

## Mediakyselyt
Koko sivua koskeva mediakysely määrittelee alle 600 px leveiden näyttöjen toiminnan. Kyselyssä säädetään sivun pääkontin (container) koko. Esimerkiksi autojen tilasivulla `vehiclelist.handlebars` määritellään `.card.group`-elementin leveydeksi koko näytön leveys:

```css
@media (min-width: 600px) {
    .card-group {
        width: 100%;
    } 
}
```
## Luokkien dynaaminen valinta

Handlebars-tiedostossa voidaan valita elementin luokka dynaamisesti sivun renderöintidatan perusteella. Tästä syystä osa luokkien nimistä on suomeksi. Tietokannasta saatavan suomenkielisen tiedon perusteella valitaan sopiva luokka tiedon näyttämiseen. Seuraavassa esimerkissä on `vehiclelist.handlebars`-tiedostossa tehtyjä tyyliasetuksia:

```handlebars
<body>
    <!-- Main container of the page is card-group -->
    <div class="card-group">

        <!-- Loop through vehicle list and render dynamic data -->
        {{#each vehicleList}}

        <!-- Create a card for every vehicle and set style according to status -->
        <div class="card-{{status}}"><img class="vehicle-image" src="/images/{{rekisterinumero}}.png" />
            <div class="card-body">
                <h4 class="card-title">{{rekisterinumero}} <br>on {{status}}</h4>
                <p class="card-text">{{merkki}} {{malli}}<br />henkilömäärä {{henkilomaara}}<br />automaatti {{automaatti}}</p>
                    <!-- add link to individual vehicle and style it as a button -->
                    <a class="{{status}}-btn" href="http://localhost:8080/vehicleDetail?register={{rekisterinumero}}">Näytä</a>
            </div>
        </div>
        {{/each}}
    </div>
</body>
```
Esimerkissä ajoneuvon tila, joka on luettavissa `{{status}}`-muuttujasta, valitsee oikean tyylin luokan kuten `.card-ajossa`tai `.card-vapaana` tai painikkeen tyylin `.ajossa-btn`tai `.vapaana-btn`.

> :warning: Painikkeet on toteutettu hyperlinkkeinä, jotka muotoillaan näyttämään painikkeilta. Koodissa linkki on määritelty seuraavasti: `<a class="{{status}}-btn" href="http://localhost:8080/vehicleDetail?register={{rekisterinumero}}">Näytä</a>`. Siinä sivun osoite viittaa paikalliseen koneeseen. Tätä ei voi käyttää tuotantoympäristössä, vaan URL-osoitteen pitää viitata todelliseen palvelimeen sen DNS-nimellä.