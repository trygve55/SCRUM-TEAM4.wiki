* api.js:  
Bestemmer hvilke deler av APIet som vil være tilgjengelig.
* auth.js:  
Passord hashing.
* convert.js:  
Konverterer valuta hvor det trengs dersom valuta endres noen steder.
* img_compress.js:  
Komprimerer bilder slik at de ikke tar opp mer plass enn nødvendig.
* main.js:  
Importerer moduler og gjør serveren klar.
* mysql.js:  
Database forbindelse og typecastin booleans for databasen.
* notify.js:
Henter invitasjoner til handlelister og grupper, samt varsler om gjøremål som har gått ut eller som veldig snart går ut.
* sanitize.js:  
Sørger for at input ikke blir brukt for cross-site scripting og liknende.
***
## API:
* language.js:  
Sørger for lett implementasjon og endring av språk.
* auth.js:  
Kontrollerer logg inn og logg ut tjenester, samt innlogging med facebook.
* user.js:
Bruker tjenester. Legge til, fjerne og redigere brukere. Sørger også for at brukernavn og epost stemmer.
* group.js:  
Generell gruppe relatert til funksjoner. Mer spesifikt for de ulike fanene for grupper som handleliste, innlegg, gjøremål, handleliste og statistikk. 
* shoppingList.js:  
Alt man trenger for å bruke handlelistene i systemet. Nært forbundet med budget. Inneholder også noe av funksjonaliteten for statistikk som man finner i statistikk fanen på gruppesiden.
* currency.js:  
Systemet tillater bruker å velge valuta, slik at den kan fungere sammen med andre valutaer. 
* tasks.js:  
Systemet bruker gjøremål til å påminne brukere om hva de må gjøre når. Dette samt notifikasjoner ligger her.
* tasksPrivate.js:  
Samme som tasks.js bare at det gjelder for én bruker. Disse gjøremålene kan ikke deles med andre, og kun brukeren som har laget gjøremålene vil få varsel om de.
* budget.js:
Regnskap for alt som er kjøpt og/eller solgt. Inneholder mesteparten av data brukt for statistikk siden.
* news.js:  
Dette er for innlegg som er laget i grupper. Innlegg sorteres etter når de er postet. Nyeste poster havner øverst.
* notify.js:  
Finner ut og forteller hva bruker trenger å få varsel om.
* recipe.js:  
Inneholder alt for oppskrifter og måltidsplanlegging.