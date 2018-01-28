Denne applikasjonen krever: 
* [Node.js og NPM (Node Package Manager)](https://nodejs.org)
* MySQL server som er satt opp med SQL/server.sql, og den rette MySQL server dataen i mysql.js
* User acces token og APP ID fra facebook developer plassert i public/js/login.js samt api/auth.js.

For å innstalere prosjektet:

```sh
$ cd <path to local project-directory>
$ git https://github.com/trygve55/SCRUM-TEAM4.git
$ cd SCRUM-TEAM4
$ npm install
```

## Usage

To launch the application

```sh
$ npm start
```
The application require an internet connection in order to connect to the database, and will be available at [here](http://localhost:8000) på serverens egen domene med porten 8000

## Endre port
For å endre porten serveren kjører på gjøres dette i server.js på linje:1 bytt ut .listen(8000); på slutten av linjen med .listen([ønsket port]);
## Endre email
En egen email bør settes opp for å sende emailer, for å sette nytt passord etter at det gamle er glemt, og for å verifisere kontoen når en opprettes. For å bruke den nye emailen må en variabel "mailOptions" i user.js endres.