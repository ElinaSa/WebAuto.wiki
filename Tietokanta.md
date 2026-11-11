# Postgresql-palvelin

Palvelimen asetukset ovat seuraavat:

```javascript
// Määritellään tietokantayhteyden parametrit
const pool = new Pool({
    user: 'websovellus',
    password: 'Q2werty7',
    host: '127.0.0.1',
    port: '5432',
    database: 'autolainaus'
});
```
> :warning: Tarkasta itselläsi käytössä oleva portti, se voi olla myös esimerkiksi 5433 tai 5434.

Käyttäjällä `websovellus` on seuraavat oikeudet tietokantaobjekteihin:
| Objekti | Tyyppi | Oikeudet | Sovellus |
|---|---|---|---|
kaikki tietokannat | tietokanta | login | työpöytä
ajossa | näkymä | select, reference (rx) | työpöytä
vapaana | näkymä | select, reference (rx) | työpöytä
ajopaivakirja | näkymä | select, reference (rx) | työpöytä, web
autoittain | näkymä | select, reference (rx) | työpöytä, web
autojen_tila | näkymä | select, reference (rx) | web
aktiivinen_ajo | näkymä | select, reference (rx) | web
web_autojen_tila | näkymä | select, reference (rx) | web
web_aktiivinen_ajo | näkymä | select, reference (rx) | web
webajopaivakirja | näkymä | select, reference (rx) | web
webkuljettajat | näkymä | select, reference (rx) | web
webrekisterit | näkymä | select, reference (rx) | web
webtarkoitukset | näkymä | select, reference (rx) | web
webuser | taulu | select, reference (rx) | web
paikkatieto | taulu | select, insert, reference (rwx) | työpöytä, web
web_paikkatieto | taulu | select, update, reference (rwx) | työpöytä, web
osasto | taulu | select, reference (rx) | työpöytä, web


Muihin tietokantaobjekteihin `websovellus`-roolilla ei ole oikeuksia.

## Työpöytäsovelluksen tietokannan taulut (tables)

### Lainaaja:
```sql
-- Table: public.lainaaja

-- DROP TABLE IF EXISTS public.lainaaja;

CREATE TABLE IF NOT EXISTS public.lainaaja
(
    hetu character(11) COLLATE pg_catalog."default" NOT NULL,
    etunimi character varying(50) COLLATE pg_catalog."default" NOT NULL,
    sukunimi character varying(50) COLLATE pg_catalog."default" NOT NULL,
    ajokorttiluokka character varying(6) COLLATE pg_catalog."default" NOT NULL,
    automaatti boolean NOT NULL,
    sahkoposti character varying(30) COLLATE pg_catalog."default",
    CONSTRAINT lainaaja_pkey PRIMARY KEY (hetu)
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS public.lainaaja
    OWNER to postgres;

REVOKE ALL ON TABLE public.lainaaja FROM autolainaus;

GRANT INSERT, DELETE, SELECT, UPDATE ON TABLE public.lainaaja TO autolainaus;

GRANT ALL ON TABLE public.lainaaja TO postgres;

COMMENT ON TABLE public.lainaaja
    IS 'Lainaajan (opiskelija tai ope) perustiedot';

COMMENT ON COLUMN public.lainaaja.hetu
    IS 'Kansallinen henkilötunnus';

COMMENT ON COLUMN public.lainaaja.ajokorttiluokka
    IS 'Esim. AB tai ABCE';

COMMENT ON COLUMN public.lainaaja.sahkoposti
    IS 'Rasekon sähköpostiosoite';
```
### Ajoneuvotyyppi:
```sql
-- Table: public.ajoneuvotyyppi

-- DROP TABLE IF EXISTS public.ajoneuvotyyppi;

CREATE TABLE IF NOT EXISTS public.ajoneuvotyyppi
(
    tyyppi character varying(30) COLLATE pg_catalog."default" NOT NULL,
    CONSTRAINT ajoneuvotyyppi_pkey PRIMARY KEY (tyyppi)
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS public.ajoneuvotyyppi
    OWNER to postgres;

REVOKE ALL ON TABLE public.ajoneuvotyyppi FROM autolainaus;

GRANT INSERT, DELETE, SELECT, UPDATE, REFERENCES ON TABLE public.ajoneuvotyyppi TO autolainaus;

GRANT ALL ON TABLE public.ajoneuvotyyppi TO postgres;
```
### Auto:
```sql
-- Table: public.auto

-- DROP TABLE IF EXISTS public.auto;

CREATE TABLE IF NOT EXISTS public.auto
(
    rekisterinumero character varying(7) COLLATE pg_catalog."default" NOT NULL,
    kaytettavissa boolean NOT NULL DEFAULT true,
    merkki character varying(30) COLLATE pg_catalog."default" NOT NULL,
    malli character varying(20) COLLATE pg_catalog."default" NOT NULL,
    vuosimalli character(4) COLLATE pg_catalog."default" NOT NULL,
    henkilomaara integer,
    tyyppi character varying COLLATE pg_catalog."default",
    automaatti boolean NOT NULL,
    vastuuhenkilo character varying(30) COLLATE pg_catalog."default",
    kuva bytea,
    CONSTRAINT auto_pkey PRIMARY KEY (rekisterinumero),
    CONSTRAINT ajoneuvotyyppi_fk FOREIGN KEY (tyyppi)
        REFERENCES public.ajoneuvotyyppi (tyyppi) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS public.auto
    OWNER to postgres;

REVOKE ALL ON TABLE public.auto FROM autolainaus;

GRANT INSERT, DELETE, SELECT, UPDATE ON TABLE public.auto TO autolainaus;

GRANT ALL ON TABLE public.auto TO postgres;

COMMENT ON TABLE public.auto
    IS 'Ajoneuvon perustiedot';
```
### Tarkoitus:
```sql
-- Table: public.tarkoitus

-- DROP TABLE IF EXISTS public.tarkoitus;

CREATE TABLE IF NOT EXISTS public.tarkoitus
(
    tarkoitus character varying(30) COLLATE pg_catalog."default" NOT NULL,
    CONSTRAINT tarkoitus_pk PRIMARY KEY (tarkoitus)
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS public.tarkoitus
    OWNER to postgres;

REVOKE ALL ON TABLE public.tarkoitus FROM autolainaus;

GRANT INSERT, DELETE, SELECT, TRIGGER, UPDATE, REFERENCES ON TABLE public.tarkoitus TO autolainaus;

GRANT ALL ON TABLE public.tarkoitus TO postgres;
```
### Lainaus:
```sql
-- Table: public.lainaus

-- DROP TABLE IF EXISTS public.lainaus;

CREATE TABLE IF NOT EXISTS public.lainaus
(
    lainausnumero integer NOT NULL DEFAULT nextval('lainaus_lainausnumero_seq'::regclass),
    tarkoitus character varying(30) COLLATE pg_catalog."default",
    hetu character(11) COLLATE pg_catalog."default" NOT NULL,
    rekisterinumero character varying(7) COLLATE pg_catalog."default" NOT NULL,
    palautus timestamp without time zone,
    lainausaika timestamp without time zone DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT lainaus_pkey PRIMARY KEY (lainausnumero),
    CONSTRAINT auto_lainaus_fk FOREIGN KEY (rekisterinumero)
        REFERENCES public.auto (rekisterinumero) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT lainaaja_lainaus_fk FOREIGN KEY (hetu)
        REFERENCES public.lainaaja (hetu) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT tarkoitus_lainaus_fk FOREIGN KEY (tarkoitus)
        REFERENCES public.tarkoitus (tarkoitus) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS public.lainaus
    OWNER to postgres;

REVOKE ALL ON TABLE public.lainaus FROM autolainaus;

GRANT INSERT, DELETE, SELECT, UPDATE ON TABLE public.lainaus TO autolainaus;

GRANT ALL ON TABLE public.lainaus TO postgres;

COMMENT ON TABLE public.lainaus
    IS 'Lainaustapahtuman tiedot';

COMMENT ON COLUMN public.lainaus.lainausnumero
    IS 'Lainaustapahtumalle automaattisesti annettava juokseva numero';

COMMENT ON COLUMN public.lainaus.hetu
    IS 'Kansallinen henkilötunnus';

COMMENT ON COLUMN public.lainaus.palautus
    IS 'Palautuksen päivä ja kellonaika';
```
### Siirto:
```sql
-- Table: public.siirto

-- DROP TABLE IF EXISTS public.siirto;

CREATE TABLE IF NOT EXISTS public.siirto
(
    rekisterinumero character varying(7) COLLATE pg_catalog."default",
    merkki character varying(30) COLLATE pg_catalog."default",
    malli character varying(30) COLLATE pg_catalog."default",
    tarkoitus character varying(30) COLLATE pg_catalog."default",
    hetu character varying(11) COLLATE pg_catalog."default",
    etunimi character varying(50) COLLATE pg_catalog."default",
    sukunimi character varying(50) COLLATE pg_catalog."default",
    otto timestamp without time zone,
    palautus timestamp without time zone
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS public.siirto
    OWNER to postgres;
```

### osasto (uusi taulu lisätty)
``` sql
-- Table: public.osasto

-- DROP TABLE IF EXISTS public.osasto;

CREATE TABLE IF NOT EXISTS public.osasto
(
    osasto character varying(30) COLLATE pg_catalog."default" NOT NULL,
    CONSTRAINT osasto_pkey PRIMARY KEY (osasto)
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS public.osasto
    OWNER to postgres;

REVOKE ALL ON TABLE public.osasto FROM autolainaus;
REVOKE ALL ON TABLE public.osasto FROM websovellus;

GRANT INSERT, DELETE, SELECT, UPDATE ON TABLE public.osasto TO autolainaus;

GRANT ALL ON TABLE public.osasto TO postgres;

GRANT SELECT, REFERENCES ON TABLE public.osasto TO websovellus;
```
## Websovelluksen taulut
Osasto lisätty.

### webuser

```sql
-- Table: public.webuser

-- DROP TABLE IF EXISTS public.webuser;

CREATE TABLE IF NOT EXISTS public.webuser
(
    email character varying(200) COLLATE pg_catalog."default" NOT NULL,
    password character varying(64) COLLATE pg_catalog."default" NOT NULL,
    user_role character varying(30) COLLATE pg_catalog."default" NOT NULL DEFAULT 'opiskelija'::character varying,
    department character varying(50) COLLATE pg_catalog."default",   
    CONSTRAINT webuser_pkey PRIMARY KEY (email)
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS public.webuser
    OWNER to postgres;

REVOKE ALL ON TABLE public.webuser FROM websovellus;

GRANT ALL ON TABLE public.webuser TO postgres;

GRANT REFERENCES, SELECT ON TABLE public.webuser TO websovellus;
```

### paikkatieto

```sql
-- Table: public.paikkatieto

-- DROP TABLE IF EXISTS public.paikkatieto;

CREATE TABLE IF NOT EXISTS public.paikkatieto
(
    kirjaus_id integer NOT NULL DEFAULT,
    device_id integer NOT NULL,
    drive_start_timest character varying(30) NOT NULL,
    drive_stop_timest character varying(30) NOT NULL,
    route_start_position json NOT NULL,
    route_stop_position json NOT NULL,
    drive_start_odo integer NOT NULL,
    drive_stop_odo integer NOT NULL,
    CONSTRAINT paikkatieto_pkey PRIMARY KEY (kirjaus_id)
);

```
### webpaikkatieto

```sql
-- Table: public.webpaikkatieto
 
-- DROP TABLE IF EXISTS public.webpaikkatieto;
 
CREATE TABLE IF NOT EXISTS public.webpaikkatieto
(
    paikkatietoid integer NOT NULL,
    lainausnumero integer NOT NULL,
    kaupunki character varying(30) COLLATE pg_catalog."default" NOT NULL,
    katunumero character varying(10) COLLATE pg_catalog."default" NOT NULL,
    CONSTRAINT webpaikkatieto_pkey PRIMARY KEY (paikkatietoid)
)
 
TABLESPACE pg_default;
 
ALTER TABLE IF EXISTS public.webpaikkatieto
    OWNER to postgres;
 
REVOKE ALL ON TABLE public.webpaikkatieto FROM autolainaus;
REVOKE ALL ON TABLE public.webpaikkatieto FROM websovellus;
 
GRANT INSERT, DELETE, SELECT, UPDATE ON TABLE public.webpaikkatieto TO autolainaus;
 
GRANT ALL ON TABLE public.webpaikkatieto TO postgres;
 
GRANT INSERT, DELETE, SELECT, UPDATE ON TABLE public.webpaikkatieto TO websovellus;
```

## Työpöytäsovelluksen näkymät (views)
Työpöytäsovelluksen näkymien alkuperäinen dokumentaatio [Autolainaus hallinta -sovelluksen repositoriossa](https://github.com/TiViOpetus/Autolainaus_hallinta)

### Autoittain:

```sql
-- View: public.autoittain

-- DROP VIEW public.autoittain;

CREATE OR REPLACE VIEW public.autoittain
 AS
 SELECT auto.rekisterinumero,
    auto.merkki,
    auto.malli,
    lainaus.tarkoitus,
    lainaaja.hetu,
    lainaaja.sukunimi,
    lainaaja.etunimi,
    date_trunc('minute'::text, lainaus.lainausaika) AS otto,
    date_trunc('minute'::text, lainaus.palautus) AS palautus
   FROM auto
     JOIN lainaus ON auto.rekisterinumero::text = lainaus.rekisterinumero::text
     JOIN lainaaja ON lainaus.hetu = lainaaja.hetu
  ORDER BY auto.rekisterinumero, lainaus.lainausaika DESC;

ALTER TABLE public.autoittain
    OWNER TO postgres;
COMMENT ON VIEW public.autoittain
    IS 'Ajopäiväkirja autokohtaisesti käänteisessä aikajärjestyksessä eli uusimmat lainaukset ensin.';

GRANT SELECT, REFERENCES ON TABLE public.autoittain TO autolainaus;
GRANT ALL ON TABLE public.autoittain TO postgres;

```
### Vapaana:

```sql
-- View: public.vapaana

-- DROP VIEW public.vapaana;

CREATE OR REPLACE VIEW public.vapaana
 AS
 SELECT rekisterinumero,
    merkki,
    malli,
    automaatti,
    henkilomaara
   FROM auto
  WHERE kaytettavissa = true AND NOT (rekisterinumero::text IN ( SELECT ajossa.rekisterinumero
           FROM ajossa))
  ORDER BY rekisterinumero;

ALTER TABLE public.vapaana
    OWNER TO postgres;

GRANT SELECT, REFERENCES ON TABLE public.vapaana TO autolainaus;
GRANT ALL ON TABLE public.vapaana TO postgres;

```

### Ajossa:

```sql
-- View: public.ajossa

-- DROP VIEW public.ajossa;

CREATE OR REPLACE VIEW public.ajossa
 AS
 SELECT lainaus.rekisterinumero,
    auto.merkki,
    auto.malli,
    auto.automaatti,
    auto.henkilomaara,
    (lainaaja.etunimi::text || ' '::text) || lainaaja.sukunimi::text AS kuljettaja
   FROM lainaaja
     JOIN lainaus ON lainaaja.hetu = lainaus.hetu
     JOIN auto ON lainaus.rekisterinumero::text = auto.rekisterinumero::text
  WHERE lainaus.palautus IS NULL AND auto.kaytettavissa = true;

ALTER TABLE public.ajossa
    OWNER TO postgres;

GRANT SELECT, REFERENCES ON TABLE public.ajossa TO autolainaus;
GRANT ALL ON TABLE public.ajossa TO postgres;

```
### Ajopäiväkirja:

```sql
-- View: public.ajopaivakirja

-- DROP VIEW public.ajopaivakirja;

CREATE OR REPLACE VIEW public.ajopaivakirja
 AS
 SELECT lainaus.rekisterinumero,
    auto.merkki,
    lainaus.tarkoitus,
    lainaus.hetu,
    lainaaja.sukunimi,
    lainaaja.etunimi,
    date_trunc('minute'::text, lainaus.lainausaika) AS otto,
    date_trunc('minute'::text, lainaus.palautus) AS palautus
   FROM auto
     JOIN lainaus ON auto.rekisterinumero::text = lainaus.rekisterinumero::text
     JOIN lainaaja ON lainaus.hetu = lainaaja.hetu
  ORDER BY lainaus.lainausaika DESC;

ALTER TABLE public.ajopaivakirja
    OWNER TO postgres;
COMMENT ON VIEW public.ajopaivakirja
    IS 'Ajopäiväkirja kaikista autoista ja ajoista';

GRANT SELECT, REFERENCES ON TABLE public.ajopaivakirja TO autolainaus;
GRANT ALL ON TABLE public.ajopaivakirja TO postgres;

```
## Web-sovelluksen näkymät
Selainpohjaista sovellusta ajatellen tietokantaan tehtiin uusia näkymiä. Niiden käyttämiseen luotiin uusi käyttäjärooli `websovellus`.

Käyttäjätunnus voidaan luoda seuraavalla komennolla:
```psql
-- Role: websovellus
-- DROP ROLE IF EXISTS websovellus;

CREATE ROLE websovellus WITH
  LOGIN
  NOSUPERUSER
  INHERIT
  NOCREATEDB
  NOCREATEROLE
  NOREPLICATION
  NOBYPASSRLS
  ENCRYPTED PASSWORD 'SCRAM-SHA-256$4096:NSUUOJxWJke5wlHtmeuQgQ==$I57FUoLT0h2bwoKCWQw1Mm5Hd2wl+dL6rLvOlfKXplo=:LfUm1EKht+yEMDBAce9zanRsaGy7rSj5Nn9tCmJKfks=';

COMMENT ON ROLE websovellus IS 'Rasekon autolainaussovelluksen websovellus';
```
### autojen_tila

Autojen tilatiedon saamiseksi luodaan näkymä `autojen_tila`, jota käytetään sivulla `vehicleList.handlebars`:
```sql
CREATE VIEW autojen_tila AS
(
         SELECT auto.rekisterinumero,
            auto.merkki,
            auto.malli,
            auto.henkilomaara,
            auto.automaatti,
            'vapaana'::text AS status
           FROM auto
          WHERE auto.kaytettavissa = true
        EXCEPT
         SELECT auto.rekisterinumero,
            auto.merkki,
            auto.malli,
            auto.henkilomaara,
            auto.automaatti,
            'vapaana'::text AS status
           FROM auto
             JOIN lainaus ON auto.rekisterinumero::text = lainaus.rekisterinumero::text
          WHERE auto.kaytettavissa = true AND lainaus.palautus IS NULL
) UNION
 SELECT auto.rekisterinumero,
    auto.merkki,
    auto.malli,
    auto.henkilomaara,
    auto.automaatti,
    'ajossa'::text AS status
   FROM auto
     JOIN lainaus ON auto.rekisterinumero::text = lainaus.rekisterinumero::text
  WHERE auto.kaytettavissa = true AND lainaus.palautus IS NULL;
```

`websovellus`-käyttäjälle annetaan `SELECT`ja `REFERENCES`-oikeudet näkymään.

### aktiivinen_ajo

Näkymä `aktiivinen_ajo` hakee tietokannasta ajossa olevan auton tiedot. Sitä käytetään `vehicleDetail.handlebars`-sivun tuottamiseen.

```sql
-- View: public.aktiivinen_ajo

-- DROP VIEW public.aktiivinen_ajo;

CREATE OR REPLACE VIEW public.aktiivinen_ajo
 AS
 SELECT rekisterinumero,
    (etunimi::text || ' '::text) || sukunimi::text AS kuljettaja,
    tarkoitus,
    otto
   FROM ajopaivakirja
  WHERE palautus IS NULL;

ALTER TABLE public.aktiivinen_ajo
    OWNER TO postgres;

GRANT ALL ON TABLE public.aktiivinen_ajo TO postgres;
GRANT SELECT, REFERENCES ON TABLE public.aktiivinen_ajo TO websovellus;
```
### webajot

```sql
-- View: public.webajot

-- DROP VIEW public.webajot;

CREATE OR REPLACE VIEW public.webajot
 AS
 SELECT rekisterinumero,
    tarkoitus,
    (sukunimi::text || ' '::text) || etunimi::text AS nimi,
    otto,
    palautus
   FROM ajopaivakirja
  ORDER BY rekisterinumero, otto DESC;

ALTER TABLE public.webajot
    OWNER TO postgres;
COMMENT ON VIEW public.webajot
    IS 'tiivistetty ajopäiväkirja web-sovellusta varten';

GRANT ALL ON TABLE public.webajot TO postgres;
GRANT SELECT ON TABLE public.webajot TO websovellus;

```

### webrekisterit

```sql
-- View: public.webrekisterit

-- DROP VIEW public.webrekisterit;

CREATE OR REPLACE VIEW public.webrekisterit
 AS
 SELECT DISTINCT rekisterinumero
   FROM webajot
  ORDER BY rekisterinumero;

ALTER TABLE public.webrekisterit
    OWNER TO postgres;

GRANT ALL ON TABLE public.webrekisterit TO postgres;
GRANT SELECT ON TABLE public.webrekisterit TO websovellus;

```

### webtarkoitukset

```sql
-- View: public.webtarkoitukset

-- DROP VIEW public.webtarkoitukset;

CREATE OR REPLACE VIEW public.webtarkoitukset
 AS
 SELECT DISTINCT tarkoitus
   FROM webajot
  ORDER BY tarkoitus;

ALTER TABLE public.webtarkoitukset
    OWNER TO postgres;

GRANT ALL ON TABLE public.webtarkoitukset TO postgres;
GRANT SELECT ON TABLE public.webtarkoitukset TO websovellus;


```

### webkuljettaja


```sql
-- View: public.webkuljettajat

-- DROP VIEW public.webkuljettajat;

CREATE OR REPLACE VIEW public.webkuljettajat
 AS
 SELECT DISTINCT nimi
   FROM webajot
  ORDER BY nimi;

ALTER TABLE public.webkuljettajat
    OWNER TO postgres;

GRANT ALL ON TABLE public.webkuljettajat TO postgres;
GRANT SELECT ON TABLE public.webkuljettajat TO websovellus;

```

### web_autojen_tila 
Näkymään on lisätty osasto-tieto. 

```sql
-- View: public.web_autojen_tila

-- DROP VIEW public.web_autojen_tila;

CREATE OR REPLACE VIEW public.web_autojen_tila
 AS
(
         SELECT auto.rekisterinumero,
            auto.osasto,
            auto.merkki,
            auto.malli,
            auto.henkilomaara,
            auto.automaatti,
            'vapaana'::text AS status,
            false AS ajossa
           FROM auto
          WHERE auto.kaytettavissa = true
        EXCEPT
         SELECT auto.rekisterinumero,
            auto.osasto,
            auto.merkki,
            auto.malli,
            auto.henkilomaara,
            auto.automaatti,
            'vapaana'::text AS status,
            false AS ajossa
           FROM auto
             JOIN lainaus ON auto.rekisterinumero::text = lainaus.rekisterinumero::text
          WHERE auto.kaytettavissa = true AND lainaus.palautus IS NULL
) UNION
 SELECT auto.rekisterinumero,
    auto.osasto,
    auto.merkki,
    auto.malli,
    auto.henkilomaara,
    auto.automaatti,
    'ajossa'::text AS status,
    true AS ajossa
   FROM auto
     JOIN lainaus ON auto.rekisterinumero::text = lainaus.rekisterinumero::text
  WHERE auto.kaytettavissa = true AND lainaus.palautus IS NULL
  ORDER BY 6 DESC;

ALTER TABLE public.web_autojen_tila
    OWNER TO postgres;

GRANT ALL ON TABLE public.web_autojen_tila TO postgres;
GRANT SELECT, REFERENCES ON TABLE public.web_autojen_tila TO websovellus;

```
### webajot_localtime 
Aika-asetukset

```sql
-- View: public.webajot_localtime

-- DROP VIEW public.webajot_localtime;

CREATE OR REPLACE VIEW public.webajot_localtime
 AS
 SELECT rekisterinumero,
    tarkoitus,
    (sukunimi::text || ' '::text) || etunimi::text AS nimi,
    (otto AT TIME ZONE 'Europe/Helsinki'::text) AS otettu,
    (palautus AT TIME ZONE 'Europe/Helsinki'::text) AS palautettu
   FROM ajopaivakirja
  ORDER BY rekisterinumero, otto DESC;

ALTER TABLE public.webajot_localtime
    OWNER TO postgres;

GRANT ALL ON TABLE public.webajot_localtime TO postgres;
GRANT SELECT, REFERENCES ON TABLE public.webajot_localtime TO websovellus;

```

### webajopaivakirja

```sql

-- View: public.webajopaivakirja

-- DROP VIEW public.webajopaivakirja;

CREATE OR REPLACE VIEW public.webajopaivakirja
 AS
 SELECT rekisterinumero,
    tarkoitus,
    (sukunimi::text || ' '::text) || etunimi::text AS nimi,
    to_char(otto, 'YYYY-MM-DD HH24:MI:SS'::text) AS otettu,
    to_char(palautus, 'YYYY-MM-DD HH24:MI:SS'::text) AS palautettu
   FROM ajopaivakirja
  WHERE palautus IS NOT NULL
  ORDER BY rekisterinumero, otto DESC;

ALTER TABLE public.webajopaivakirja
    OWNER TO postgres;

GRANT ALL ON TABLE public.webajopaivakirja TO postgres;
GRANT SELECT, REFERENCES ON TABLE public.webajopaivakirja TO websovellus;
```

### webaktiivinen_ajo

```sql
-- View: public.webaktiivinen_ajo

-- DROP VIEW public.webaktiivinen_ajo;

CREATE OR REPLACE VIEW public.webaktiivinen_ajo
 AS
 SELECT rekisterinumero,
    (etunimi::text || ' '::text) || sukunimi::text AS kuljettaja,
    tarkoitus,
    to_char(otto, 'YYYY-MM-DD HH24:MI:SS'::text) AS otto
   FROM ajopaivakirja
  WHERE palautus IS NULL;

ALTER TABLE public.webaktiivinen_ajo
    OWNER TO postgres;

GRANT ALL ON TABLE public.webaktiivinen_ajo TO postgres;
GRANT SELECT, REFERENCES ON TABLE public.webaktiivinen_ajo TO websovellus;

```

### web_paikkatieto

```sql
-- Table: public.web_paikkatieto

-- DROP TABLE IF EXISTS public.web_paikkatieto;

CREATE TABLE IF NOT EXISTS public.web_paikkatieto
(
    paikkatieto_id integer NOT NULL,
    lainausnumero integer NOT NULL,
    a_kaupunki character varying(30) COLLATE pg_catalog."default" NOT NULL,
    a_katu character varying(30) COLLATE pg_catalog."default" NOT NULL,
    a_katunumero character varying(10) COLLATE pg_catalog."default" NOT NULL,
    b_katu character varying(30) COLLATE pg_catalog."default" NOT NULL,
    b_kaupunki character varying(30) COLLATE pg_catalog."default" NOT NULL,
    b_katunumero character varying(10) COLLATE pg_catalog."default" NOT NULL,
    alku_km integer NOT NULL,
    loppu_km integer NOT NULL,
    CONSTRAINT web_paikkatieto_pk PRIMARY KEY (paikkatieto_id),
    CONSTRAINT web_paikkatieto_lainausnumero_fk FOREIGN KEY (lainausnumero)
	REFERENCES public.lainaus (lainausnumero)
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS public.web_paikkatieto
    OWNER to postgres;

REVOKE ALL ON TABLE public.web_paikkatieto FROM autolainaus;
REVOKE ALL ON TABLE public.web_paikkatieto FROM websovellus;

GRANT INSERT, DELETE, SELECT, UPDATE ON TABLE public.web_paikkatieto TO autolainaus;

GRANT ALL ON TABLE public.web_paikkatieto TO postgres;

GRANT SELECT, UPDATE, REFERENCES ON TABLE public.web_paikkatieto TO websovellus;

COMMENT ON COLUMN public.web_paikkatieto.alku_km
    IS 'Matkamittarin lukema metreinä, jaa 1000:lla';

COMMENT ON COLUMN public.web_paikkatieto.loppu_km
    IS 'Matkamittarin lukema metreinä, jaa 1000:lla';

```

> ⚠️  Taulujen tekstikenttien tietotyyppinä on character varying. Kentästä luetaan sovellukseen vain ne merkit, mitä on käytetty. Jos tietotyypiksi valitaan character, sovellukseen tulevat myös täytemerkit (padding). Esim. rooli opiskelija on `opiskelija           `. Siitä on poistettava lopussa olevat tyhjät, jotta voidaan tehdä vertailu tyyliin `if user_role == 'opiskelija'`.

