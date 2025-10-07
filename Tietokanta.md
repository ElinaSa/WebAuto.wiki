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

## Tietokannan taulut (tables)

Lainaaja:
```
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


## Tietokannan näkymät (views)

Autoittain:

```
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
Vapaana:

```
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

Ajossa:

```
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
Ajopäiväkirja:

```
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

