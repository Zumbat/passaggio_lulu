# Cron

Tre job su cron-job.org, fuori dalle Live Activity. I primi due stanno su `https://backoffice-barbieri.zetabarber.it`. Il terzo sta sul servizio di face recognition.

## Richiesta bonifici automatici

`GET /business/pagamenti/check`

Nessun token e nessun secret. Guarda i saldi dei pagamenti in app e, se un salone può ricevere un bonifico, crea la richiesta e manda l’email al salone.

Non parte se manca l’IBAN, se c’è già una richiesta aperta, o se l’ultimo bonifico inviato è più recente di 20 giorni. I saloni 2 e 73 sono esclusi. Sotto i 10 euro non genera nulla.

Ogni giro ne crea al massimo 30. Quelli da 300 euro in su occupano un tetto di 5 ogni 20 giorni, in tutta la piattaforma: se il tetto è pieno, in quel giro passano solo gli importi più bassi.

## Allineamento scadenze

`GET /business/statistiche/syncSubscriptions`

Header `x-cron-secret` oppure `?secret=`, con il valore di `CRON_SECRET`. Senza secret risponde `403`.

Legge gli abbonamenti Stripe attivi e, se l’ultima fattura è pagata, allinea `saloni.scadenza` alla fine del periodo Stripe. Guarda solo i saloni la cui scadenza è da 7 giorni fa in poi.

Non aggiorna se la differenza tra le due date è di 10 giorni o più, se la fattura non è pagata, o se l’abbonamento è di un prodotto escluso. A fine giro manda a `info@zetabarber.it` il riepilogo, con in allegato i saloni lasciati fuori per quella differenza di date.

## Face recognition

`GET https://zeta-face-recognition-4b175719164b.herokuapp.com/health`

Nessun token. Non analizza foto: risponde solo che il servizio è su (`status: ok`).

Serve a non far addormentare il dyno Heroku. Il servizio, repo `zetabarber/face-recognition`, è quello che dal backend riceve la foto e restituisce la forma del volto (`POST /analyze`). All’avvio carica i modelli: se il dyno è spento, la prima richiesta vera aspetta quel caricamento. Il cron lo tiene acceso.
