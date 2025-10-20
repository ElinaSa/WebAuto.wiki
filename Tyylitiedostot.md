# Tyylimääritykset

Sovelluksen tyylit on määritelty tiedostossa `style.css`. Se sijaitsee `public\css`-hakemistossa. Käytettävä tyylitiedosto on määritelty `main.handlebars`-tiedostossa, joka on tallennettu hakemistoon `views\layouts`.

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