Systemet benytter seg av tjenestene Travis-CI og Codecov som verktøy for kontinuerlig utvikling og testdekning av prosjektet.



***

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
  - npm install -g codecov
```

### Codecov

Brukes for å vise testdekningen til prosjektet. Modulen [npm codecov](https://www.npmjs.com/package/codecov) ble installert for å få denne funksjonen til å fungere. 

```yaml
script:
  - npm tst
```

Brukes for å kjøre testene med testdekning med Codecov






***

##### Lenker til prosjektes Travis-CI og Codecov

[![Build Status](https://travis-ci.org/trygve55/SCRUM-TEAM4.svg?branch=master)](https://travis-ci.org/trygve55/SCRUM-TEAM4) [![codecov](https://codecov.io/gh/trygve55/SCRUM-TEAM4/branch/master/graph/badge.svg)](https://codecov.io/gh/trygve55/SCRUM-TEAM4)

