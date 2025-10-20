# Handlebars-sivut
Sovelluksen sivut on tallennettu `views`-hakemistoon. Sivuissa on HTML-dokumentin `body`-osat. `head`-osan sisältö on tallennettu `main.handlebars`-tiedostoon, joka sijaitsee `views`-hakemiston `layouts`-alihakemistossa.

| Sivu | Tarkoitus | Dynaamisen datan avaimet |
|---|---|---|
`/` | Aloitussivu: kirjautuminen | `username`, `password`
`/vehicleList` | Luettelo ajoneuvoista ja niiden tila | Tulosjoukko: `vehicleList`. Sarakkeet: `rekisterinumero`, `merkki`, `malli`, `paikkoja`, `automaatti` ja `status`.
`/vehicleDetail`| Yksittäisen auton tiedot | Sarakkeet: `rekisterinumero`, `kuljettaja`, `tarkoitus` ja `lahto`.
`/diary` | Kaikkien autojen ajopäiväkirjat yhdessä taulukossa |Tulosjoukko: `diaryData`. Sarakkeet: kts [tietokantadokumentaatio](https://github.com/TiViOpetus/Autolainaus_hallinta/wiki/Yll%C3%A4pit%C3%A4jille#ajop%C3%A4iv%C3%A4kirja)

## Vehiclelist

TÄHÄN KUVA SIVUSTA KUN TOIMII HALUTUSTI

