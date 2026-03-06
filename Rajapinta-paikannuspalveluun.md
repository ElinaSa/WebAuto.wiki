Rasekon hankkiman palvelun rajapintakuvaukset löytyvät [paikannussovelluksen dokumentaatiosta](https://app.paikannin.com/public/docs/).

Vanhoja esimerkkejä ulkoisten rajapintojen käyttämisestä Node.js-sovelluksessa löytyy [tämän repositorion esimerkeistä](https://github.com/TiViOpetus/NodeHarjoituksia).

# Paikannin.com -palvelu
Ajoneuvojen paikannustiedot saadaan `app.paikannin.com`-osoitteesta API-kutsujen avulla. Seuraavassa esimerkissä haetaan Rasekon kaikkien ajoneuvojen nykyinen sijainti URL-osoitteesta `https://app.paikannin.com/public/api/devices/location/allpublic`.

Esimerkit poimittu repositoriosta Raision-seudun-koulutuskuntayhtymä/WebAuto.

Kyselyn otsakkeisiin lisätään `API_KEY`-otsake, jonka arvoksi annetaan yrityksen toimittaman avaimen arvo. 

** Avain on tallennettu Vainion Dropboxiin.** Se löytyy myös Vainion sähköpostista ja luokan opekoneelta. Lopullisessa sovelluksessa se tallennetaan `env`- tiedostoon ja muistetaan lisätä gitignore.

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