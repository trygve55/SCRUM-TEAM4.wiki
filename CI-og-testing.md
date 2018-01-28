Systemet benytter seg av tjenestene Travis-CI og Codecov som verktøy for kontinuerlig utvikling og testdekning av prosjektet.




### Travis CI

Prosjektet er satt opp slik at hver gang noe blir lagt til i master-greinen på GitHub blir det satt opp en test-database, deretter kjører testene med test-dataen fra [SQL/demo.sql](https://github.com/trygve55/SCRUM-TEAM4/blob/master/SQL/demo.sql) og hvis byggingen av prosjektet med testene er suksessful blir testdekningen til jobben som nettop kjørte sendt til Codecov.

```yaml
#.travis.yml
language: node_js
sudo: false
node_js:
  - "node"

notifications:
  email: false

branches:
  only:
  - master

script:
  - npm tst

after_success:
  - codecov

services:
  - mysql

before_install:
  - mysql -e 'CREATE DATABASE test;'
  - mysql -u root test < SQL/server.sql
  - mysql -u root test < SQL/demo.sql
  - npm install -g codecov
```

### Codecov

Brukes for å vise testdekningen til prosjektet. Modulen [npm codecov](https://www.npmjs.com/package/codecov) ble installert for å få denne funksjonen til å fungere. 

```yaml
script:
  - npm tst
```

Brukes for å kjøre testene med testdekning med Codecov

## Testdekning


#### Viktige metoder som testes

Metode | Route | Prioritet | Årsak
------------ | ------------- | ------------ | ------------
/api/user/register | POST | Høy | Mister mye funksjonalitet uten
/api/user/checkPassword | POST | Middels | Sikkerhet
/api/user/password | POST | Høy | Endrer passord 

#### Kode som ikke testes

Linjer av koden som har med facebook-api'et får vi ikke testet fordi "back-end" krever at man er en fullverdig facebook-bruker som vi ikke får til å kjøre i setupen til testene. Det er også noen veldig kompliserte POST og PUT metoder som ikke blir testet via enhetstesting, siden det ville kreve veldig kompliserte, ufleksible tester som egentlig strider med prinsippene for enhetstesting. Det ville også ta veldig lang tid for lite utbytte, noe som strider med SCRUM metodikken. I steden er disse testet manuelt ekstra grundig for å sikre riktig funksjonalitet. For å teste login med Facebook så trenger vi en user access token fra facebook men denne er bare gyldig i to timer og krever en en facebook bruker som logger inn med brukernavn og passord hver gang for å hente en ny user access token.

REST kall som behandler bilder komprimerer og resizer bilder før de lagres, dermed er det vanskelig å sjekke om det vi får tilbake er akkurat det vi forventer.

Måten Codecov kjører er også litt feil, fordi den teller noen filer som ikke egentlig skal testes, som trekker ned total codecov. 


***

##### Lenker til prosjektes Travis-CI og Codecov

[![Build Status](https://travis-ci.org/trygve55/SCRUM-TEAM4.svg?branch=master)](https://travis-ci.org/trygve55/SCRUM-TEAM4) [![codecov](https://codecov.io/gh/trygve55/SCRUM-TEAM4/branch/master/graph/badge.svg)](https://codecov.io/gh/trygve55/SCRUM-TEAM4)

