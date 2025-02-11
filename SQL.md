# Asetukset
palvelimella on seuraavat asetukset:

Miten pgAdminilla saadaan classic layout
**FILE** -> **Preferences** -> ** Miscellaneous - User Interface** -> **Workspace pitää vaihtaa Classic näkymään**
![image](https://github.com/user-attachments/assets/6dc206be-7e6f-4712-af2f-17745d1ad663)


```
Installation Directory: C:\Program Files\PostgreSQL\17
Server Installation Directory: C:\Program Files\PostgreSQL\17
Data Directory: C:\Program Files\PostgreSQL\17\data
Database Port: 5433
Database Superuser: postgres
Operating System Account: NT AUTHORITY\NetworkService
Database Service: postgresql-x64-17
Command Line Tools Installation Directory: C:\Program Files\PostgreSQL\17
pgAdmin4 Installation Directory: C:\Program Files\PostgreSQL\17\pgAdmin 4
Stack Builder Installation Directory: C:\Program Files\PostgreSQL\17
Installation Log: C:\Users\adm\AppData\Local\Temp\install-postgresql.log
```

# Tietokannan luominen
PGAdmin 4.8 versiossa on ongelmia tietokannan luomisessa, jos luonti ei onnistu graafisessa käyttöliittymässä, tietokannan voi luoda query editor - ikkunassa seuraavalla komennolla/scriptilla:
```sql
-- Database: testaus
 
-- DROP DATABASE IF EXISTS testaus;
 
CREATE DATABASE testaus
    WITH
    OWNER = postgres
    ENCODING = 'WIN1252'
    LC_COLLATE = 'Finnish_Finland.1252'
    LC_CTYPE = 'Finnish_Finland.1252'
    LOCALE_PROVIDER = 'libc'
    TABLESPACE = pg_default
    CONNECTION LIMIT = -1
    IS_TEMPLATE = False;
 
COMMENT ON DATABASE testaus
    IS 'Python-testauksen tietokanta';
```
> :bulb: jos query editor painike ei aktivoidu, valitse tietokannaksi "postgres", jolloin painike aktivoituu ja kopioi edellinen skripti editorin ikkunaan ja painasuorita-painiketta (poista comment(ehkä))

```sql
-- Database: testaus
 
-- DROP DATABASE IF EXISTS testaus;
 
CREATE DATABASE testaus
    WITH
    OWNER = postgres
	TEMPLATE = template0
    ENCODING = 'WIN1252'
    LC_COLLATE = 'Finnish_Finland.1252'
    LC_CTYPE = 'Finnish_Finland.1252'
    LOCALE_PROVIDER = 'libc'
    TABLESPACE = pg_default
    CONNECTION LIMIT = -1
    IS_TEMPLATE = False;
```
jos palautus ei onnistu elellä kuvatulla tavalla, voi käyttää alkuperäsitä **SQL Power Art**- skirptiä käyttäen


´´´sql
CREATE TABLE auto (
                rekisterinumero VARCHAR(7) NOT NULL,
                merkki VARCHAR(30) NOT NULL,
                malli VARCHAR(20) NOT NULL,
                vuosimalli CHAR(4) NOT NULL,
                CONSTRAINT auto_pk PRIMARY KEY (rekisterinumero)
);
COMMENT ON TABLE auto IS 'Ajoneuvon perustiedot';


CREATE TABLE ryhma (
                ryhma VARCHAR(50) NOT NULL,
                vastuuhenkilo VARCHAR(50),
                CONSTRAINT ryhma_pk PRIMARY KEY (ryhma)
);
COMMENT ON TABLE ryhma IS 'Opiskelijan luokka';
COMMENT ON COLUMN ryhma.ryhma IS 'Ryhm n nimi, esim. auto22B tai henkilokunta';
COMMENT ON COLUMN ryhma.vastuuhenkilo IS 'Vastuuopettaja tai lahiesimies';


CREATE TABLE lainaaja (
                hetu CHAR(11) NOT NULL,
                sahkoposti VARCHAR(30),
                etunimi VARCHAR(50) NOT NULL,
                sukunimi VARCHAR(50) NOT NULL,
                ryhma VARCHAR(50) NOT NULL,
                ajokorttiluokka VARCHAR(6) NOT NULL,
                CONSTRAINT lainaaja_pk PRIMARY KEY (hetu)
);
COMMENT ON TABLE lainaaja IS 'Lainaajan (opiskelija tai ope) perustiedot';
COMMENT ON COLUMN lainaaja.hetu IS 'Kansallinen henkiltunnus';
COMMENT ON COLUMN lainaaja.sahkoposti IS 'Rasekon sahkopostiosoite';
COMMENT ON COLUMN lainaaja.ryhma IS 'Ryhman nimi, esim. auto22B tai henkilokunta';
COMMENT ON COLUMN lainaaja.ajokorttiluokka IS 'Esim AB tai ABCE';


CREATE SEQUENCE lainaus_lainausnumero_seq;

CREATE TABLE lainaus (
                lainausnumero INTEGER NOT NULL DEFAULT nextval('lainaus_lainausnumero_seq'),
                hetu CHAR(11) NOT NULL,
                rekisterinumero VARCHAR(7) NOT NULL,
                lainausaika TIMESTAMP NOT NULL,
                palautus TIMESTAMP,
                CONSTRAINT lainaus_pk PRIMARY KEY (lainausnumero)
);
COMMENT ON TABLE lainaus IS 'Lainaustapahtuman tiedot';
COMMENT ON COLUMN lainaus.lainausnumero IS 'Lainaustapahtumalle automaattisesti annettava juokseva numero';
COMMENT ON COLUMN lainaus.hetu IS 'Kansallinen henkiltunnus';
COMMENT ON COLUMN lainaus.lainausaika IS 'Paivamaara ja kellonaika, kun auto on otettu lainaan';
COMMENT ON COLUMN lainaus.palautus IS 'Palautuksen paiva ja kellonaika';


ALTER SEQUENCE lainaus_lainausnumero_seq OWNED BY lainaus.lainausnumero;

ALTER TABLE lainaus ADD CONSTRAINT auto_lainaus_fk
FOREIGN KEY (rekisterinumero)
REFERENCES auto (rekisterinumero)
ON DELETE NO ACTION
ON UPDATE NO ACTION
NOT DEFERRABLE;

ALTER TABLE lainaaja ADD CONSTRAINT ryhma_lainaaja_fk
FOREIGN KEY (ryhma)
REFERENCES ryhma (ryhma)
ON DELETE NO ACTION
ON UPDATE NO ACTION
NOT DEFERRABLE;

ALTER TABLE lainaus ADD CONSTRAINT lainaaja_lainaus_fk
FOREIGN KEY (hetu)
REFERENCES lainaaja (hetu)
ON DELETE NO ACTION
ON UPDATE NO ACTION
NOT DEFERRABLE;

```
loppu skripti
Testamisessa tarvittavan datan voi lisätä seuraavalla skriptillä
```sql

```

### Liitostyypit
Tauluja ja näkymiä voidaan liittää eri tavoin toisiinsa. Tietokantapalvelimesta riippuen käytettävissä on seuraavat liitokset: 
* INNER JOIN ne rivit valitaan, joissa molempien taulujen vastinkentissä on sama arvo
* LEFT OUTER JOIN vasemmanpuoleista taulusta valitaan kaikki rivit ja oikenpuoleista vain ne rivit, joissa arvo on sama
* RIGHT OUTER JOIN oikeanpuoleista taulusta valitaan kaikki rivit ja vasemmanpuoleisesta vain ne rivit, joissa arvo on sama
* FULL OUTER JOIN molemmista tauluista valitaan kaikki rivit
* NATURAL JOIN yhdistää taulut kuten INNER JOIN, mutta sarakenimiä ei määritellä erikseen, ei suositeltava tapa, eikä tuettu kaikissa palvelimissa
* CROSS JOIN tulosjoukossa vasemman taulun rivimäärä x oikean taulun rivimäärä

Seuraavassa esimerkissä on vasen ulkoliitos, jolla saadaan kaikki opiskelija ja heidän palauttamattomat lainauksensa:

```sql
SELECT etunimi, sukunimi, ryhma, rekisterinumero
	FROM public.lainaaja LEFT OUTER JOIN public.lainaus ON lainaaja.hetu = lainaus.hetu
	WHERE palautus IS NULL
```