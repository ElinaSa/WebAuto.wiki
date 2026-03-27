# Ajoneuvojen paikannustiedot

Ajoneuvojen paikannustiedot saadaan `app.paikannin.com`-osoitteesta API-kutsujen avulla. Seuraavassa esimerkissä haetaan Rasekon kaikkien ajoneuvojen nykyinen sijainti URL-osoitteesta `https://app.paikannin.com/public/api/devices/location/allpublic`.

Kyselyn otsakkeisiin lisätään `API_KEY`-otsake, jonka arvoksi annetaan yrityksen toimittaman avaimen arvo. 

**Avain on tallennettu Vainion Dropboxiin.** Se löytyy myös Vainion sähköpostista ja luokan opekoneelta. Lopullisessa sovelluksessa se tallennetaan `.env`- tiedostoon ja muistetaan lisätä gitignore, jolla estetään `.env`in päivittäminen repositorioon.

> ⚠️ Jos `.env` on jo jo tallennettu (trackattu) Gitiin, lisääminen .gitignoreen ei poista sitä historiasta. Tällöin `.env` on poistettava Gitin välimuistista komennoilla:
```
git rm --cached .env
git add .gitignore
git commit -m "Poistetaan .env seurannasta ja lisätään se gitignoreen"

```

<img width="1120" height="655" alt="image" src="https://github.com/user-attachments/assets/ffca7d34-6fc2-4bda-9fb2-87e7e656417d" />



API-kysely palauttaa seuraavan tulosjoukon:

```json
[
  {
    "altitude": 0,
    "deviceId": 104619,
    "deviceName": "FNK-129",
    "heading": 0,
    "lat": 60.47749710083008,
    "lon": 22.165159225463867,
    "namedLocations": [
      {
        "id": 273525,
        "name": "EK3"
      }
    ],
    "speed": 0,
    "timest": "2026-02-12T12:22:19Z",
    "timestamp": 1770898939000
  },
  {
    "altitude": 0,
    "deviceId": 98457,
    "deviceName": "FPB-343",
    "heading": 0,
    "lat": 60.4775390625,
    "lon": 22.165109634399414,
    "namedLocations": [
      {
        "id": 273525,
        "name": "EK3"
      }
    ],
    "speed": 0,
    "timest": "2026-02-12T12:59:20Z",
    "timestamp": 1770901160000
  },
  {
    "altitude": 0,
    "deviceId": 110844,
    "deviceName": "FPV-789",
    "heading": 0,
    "lat": 60.479000091552734,
    "lon": 22.162464141845703,
    "namedLocations": [
      {
        "id": 273687,
        "name": "EK4"
      }
    ],
    "speed": 0,
    "timest": "2026-02-13T10:20:39Z",
    "timestamp": 1770978039000
  },
  {
    "altitude": 0,
    "deviceId": 59640,
    "deviceName": "OXZ-915",
    "heading": 0,
    "lat": 60.477760314941406,
    "lon": 22.165241241455078,
    "namedLocations": [
      {
        "id": 273525,
        "name": "EK3"
      }
    ],
    "speed": 0,
    "timest": "2026-02-13T10:01:53Z",
    "timestamp": 1770976913000
  },
  {
    "altitude": 0,
    "deviceId": 70417,
    "deviceName": "XOE-689",
    "heading": 0,
    "lat": 60.479007720947266,
    "lon": 22.16250991821289,
    "namedLocations": [
      {
        "id": 273687,
        "name": "EK4"
      }
    ],
    "speed": 0,
    "timest": "2026-02-13T08:04:26Z",
    "timestamp": 1770969866000
  },
  {
    "altitude": 0,
    "deviceId": 98437,
    "deviceName": "XUX-682",
    "heading": 0,
    "lat": 60.67884826660156,
    "lon": 21.970617294311523,
    "namedLocations": [],
    "speed": 0,
    "timest": "2026-02-13T07:23:11Z",
    "timestamp": 1770967391000
  }
]
```

# Paikannin-palvelun käyttäminen Fetch-kirjaston avulla

Fetch on Javascriptin käyttämä kirjasto ja se on tuettuna node.js:ssä, nykyään sitä ei tarvitse erikseen asentaa.

Järjestelmässä käytetään API-kutsuja. Selainkäyttäjä saa omalta sovelluspalvelimelta dataa rajapinnan (Application Interface, API) kautta. Oma palvelin puolestaan hakee ajoneuvon sijaintitiedot **paikannin.com**-palvelun rajapinnan kautta. Sen käyttämiseen tarvitaan erillinen avain (API key), joka on vain oman palvelimen käytössä. Sitä ei milloinkaan paljasteta selainsovellukselle. Toimintaperiaate ilmenee seuraavasta kaaviosta:

<img width="439" height="261" alt="APIKEY" src="https://github.com/user-attachments/assets/8d5386c8-ad87-423d-8118-92614d65f6de" />


Autolainaus-sovelluksen palvelimella on omat URL-osoitteet API-kutsujen tekemistä varten. Käyttäjän selain hakee auton paikkatiedon `.handlebars`-tiedostoon upotetun skriptin perusteella oman palvelimen kautta. Auton paikantamiseen ja kartan piirtämiseen tarvittava koodi on seuraava:

```handlebars
         <script>
                // Async function to get data from server API
                const loadJsonData = async() => {

                    // Get vehicles registernumber from element and construct an api call
                    let queryRegister = document.getElementById('register').innerHTML;
                    let apicall = '/api/vehiclePositionData?register='+queryRegister;

                    // Use Javascript native fetch function to get data
                    const response = await fetch(apicall);

                    // Get data as json
                    const jsonData = await response.json();

                    // Convert it back to object
                    const data = await JSON.parse(jsonData);
                
                    // Get individual properties
                    let latitude = data.lat;
                    let longitude = data.lon;
                    let register = data.register;
                    
                    // Initialize the map and set its view to the specified coordinates and zoom level
                    let rasekomap = L.map('mapid').setView([latitude, longitude], 16);

                    // Add a tile layer to the map (OpenStreetMap tiles)
                    L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
                        attribution: 'Map data © <a href="https://openstreetmap.org">OpenStreetMap</a> contributors',
                        maxZoom: 19,
                    }).addTo(rasekomap);

                    // Add a marker at the specified coordinates
                    let marker = L.marker([latitude, longitude]).addTo(rasekomap);

                    // Set the popup text by handlebars variable
                    marker.bindPopup(`{{register}}`);
                }

                // Call the function
                loadJsonData();
            </script>
```
Palvelinsovelluksen `app.js`-tiedostossa on URL-reititys, joka palauttaa tarvittavat tiedot. Seuraavassa esimerkissä annetaan esimerkkinä kiinteät paikkatiedot:

```javascript
app.get('/api/vehiclePositionData', (req,res) =>{
    console.log(req.query)
    register = req.query.register


    // Example data as JavaScript object from external source
    // let data = {key: value}
    let data = {lat: 60.4786,
                lon: 22.1636,
                register: register
    }


    // Convert data to JSON
    let jsonData = JSON.stringify(data)


    // Send JSON data as response
    res.json(jsonData)
})
```
Silloin, kun palvelin hakee dynaamisesti tiedot toiselta palvelimelta, URL-reititys käyttää `fetch`-funktiota lukeakseen tiedot `paikannin.com`in API-kutsujen avulla. Ne on suojattu API-avaimella, joka on lisättävä API-kutsun otsaketietoihin (HTTP header). Seuraavassa esimerkissä on kuvattu, miten otsaketietoihin lisätään API-avain.

```javascript
// Vaadittu URL
fetch("https://api.example.com/data", {
  // tehdään pyyntö GET metodina
  method: "GET",

  // Headerin käyttö
  headers: {
    "Authorization": "Bearer YOUR_TOKEN"
  }
})
  // Response kääntää datan JSON muodossa
  .then(response => response.json())

  // Tulostetaan sivulta tuleva tieto konsoliin
  .then(data => console.log(data))

  // Catch hoitaa vikatilanteen ja tulostaa vian konsoliin
  .catch(error => console.error(error));
```

# Paikannin-palvelun käyttäminen Requests-kirjaston avulla.

Pyhtonilla käytetään Requests-kirjastoa.

**Requests** on kirjasto, jonka avulla Python-sovellus pystyy hakemaan dataa Web-palveluista. Seuraavassa koodikatkelmassa on esimerkki kirjaston käyttämisestä. Kirjasto asennetaan komennolla `pip install requests`.

```python
import requests

# Vaadittu URL
url = "https://api.example.com/data"

# Headerin käyttö 
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

# Tallenetaan GET metodin data response muuttujaan
response = requests.get(url, headers=headers)

# Tulostetaan response JSON muodossa.
print(response.json())
```

Visual Studio Codessa on useita eri vaihtoehtoja HTTP-pyyntöjen lähettämiseen ja vastausten tarkasteluun. Seuraavassa kuvassa on EchoAPI-laajennuksen avulla tehty kysely ajoneuvon sijainnista:


![Kysely paikannin.com apin avulla]("C:\Users\elina\OneDrive\Tiedostot\GitHub\WebAuto\docs\pictures\EchoApi.png")


## Ajoneuvon ajopäiväkirjatietojen hakeminen

Ajopäiväkirjaan tarvittavat tiedot saadaan kyselyllä: `get https://app.paikannin.com/public/api/devices/routes/nopoints/{deviceId}/{startTime}/{endTime}`.




