Systemet benytter seg av tjenestene Travis-CI og Codecov som verktøy for kontinuerlig utvikling og testdekning av prosjektet.

[![Build Status](https://travis-ci.org/trygve55/SCRUM-TEAM4.svg?branch=master)](https://travis-ci.org/trygve55/SCRUM-TEAM4) [![codecov](https://codecov.io/gh/trygve55/SCRUM-TEAM4/branch/master/graph/badge.svg)](https://codecov.io/gh/trygve55/SCRUM-TEAM4)

***

## Travis CI

```yaml
language: node_js
sudo: false
node_js:
  - "node"
```
Jajaj

```yaml
notifications:
  email: false
```

Her tests

```yaml
branches:
  only:
  - master
```


script:
  - npm tst

after_success:
  - codecov

services:
  - mysql


```yaml
before_install:
  - mysql -e 'CREATE DATABASE test;'
  - mysql -u root test < SQL/server.sql
  - npm install -g codecov
```

