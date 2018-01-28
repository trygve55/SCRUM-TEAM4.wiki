## XSS
Alle vektorer for Cross Site Scripting er sanitert i systemet ved hjelp av npm modulen "express-sanitizer", basert på Caja-HTML-Sanitizer. Den eneste inputen som ikke blir sanitert er passord.
https://www.npmjs.com/package/express-sanitizer

## Injection
Overalt hvor data sendes til databasen, blir inputen "escapet" ved bruk av Prepared Statements. Der hvor det også kan sendes inn hvilke variabler som skal oppdateres blir inputen sjekket med en "whitelist approach", altså sjekkes det at variabelnavnene er på listen av forhåndsgodkjente variabelnavn. Dermed sikrer vi også at ikke alle kolonnene i databasetabellen kan oppdateres, kun de som brukeren har tilgang til.

## Insecure Direct Object Reference og Function Level Access Control
Alle API kall tilgjengelig i backend er laget med tanken at man har tilgang til så lite som mulig, altså kun det man trenger for at det skal fungere, og ikke mer. Hvis noen prøver å sende HTTP requests rett til serveren, skal de få enten 403 Forbidden, 401 Unauthorized eller 400 Bad Request når de ikke har rett tilgang.

## Sensitive Data Exposure
Passord er lagret kryptert med hashing og salt. Dette sikrer at det er veldig vanskelig å få tak i passordene fra serveren. Selv hvis angripere får tak i hashet passord, blir det veldig vanskelig å knekke dem, selv ved bruk av metoder som "rainbow table attack". Vi lagrer ikke noe annet som er sensitivt nok til at det ligger kryptert på serveren.

## Cross-Site Request Forgery
Dette er et sikkerhetsproblem vi ikke har sikret mot. Det tar lang tid å implementere, og er vanskelig å gjøre riktig. Siden vi ikke har noe data som er veldig verdifullt har vi ikke prioritert beskyttelse mot denne vektoren på den korte utviklingstiden tilgjengelig for oss.

## Sikkerhetskonfigurasjon
Vi bruker en npm module som heter "Helmet" for å sikre flere vektorer. https://www.npmjs.com/package/helmet