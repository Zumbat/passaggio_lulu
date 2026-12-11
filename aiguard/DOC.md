# AIGuard

AIGuard controlla l’uso degli strumenti di intelligenza artificiale in azienda. Copre i siti nel browser (ChatGPT, Copilot, Gemini, Claude e gli altri) e, con l’agente desktop, le app installate sul computer (app ChatGPT, Claude Desktop, Claude Code).

Se in un messaggio c’è un dato sensibile (codice fiscale, IBAN, password, parole riservate…), AIGuard può sostituirlo con un segnaposto prima dell’invio, avvisare la persona o bloccare l’invio. L’amministratore riceve un’email con chi, quale strumento e che tipo di dato: mai il dato stesso e mai il testo del messaggio.

## Cosa vede l’amministratore

In console si scelgono le regole (Sostituisci, Avvisa, Blocca o nessun controllo), anche diverse per reparto. Panoramica e Attività mostrano chi usa l’AI e quali dati sono stati intercettati, mai i valori. Da *Estensione* si copia il codice `AG1-…` e il link di download. Gli avvisi email partono subito, al massimo uno ogni 10 minuti per persona.

## File caricati

L’estensione ferma il caricamento, il server riconosce il documento e applica la regola, poi cancella il file. Con Sostituisci i dati veri diventano segnaposto (`[EMAIL]`, `[IBAN]`…). Identità, immagini e PDF scansionati non si anonimizzano. Dal menu dell’estensione si possono rimettere i nomi veri. Se l’analisi non risponde, restano i controlli su IBAN, codici fiscali, email e password.

### Quale AI fa l’analisi

I messaggi li controllano le regole, senza un modello. L’AI serve per i file e per i siti non ancora in elenco. Di base è il servizio della piattaforma. Nella scheda del tenant si può invece usare Claude con la chiave dell’azienda, un Ollama raggiungibile da internet o un gateway AIGuard. La chiave resta cifrata e la scelta vale subito.

## Estensione e agente

L’estensione sta nel browser e protegge i siti. L’agente sta sul computer, in background, e protegge le app desktop: il browser non lo legge, perché di quello si occupa l’estensione. Con lo stesso computer i due risultano un solo dispositivo se condividono l’identificativo della macchina.

L’agente tiene un inventario delle app AI e, sulle richieste verso i loro domini, sostituisce o blocca secondo le stesse regole di Protezione. I file sensibili li blocca. La persona vede una notifica di sistema. Finché il certificato locale non è confermato, l’agente lascia passare il traffico senza leggerlo.

---

## Installare l’estensione

Si scarica dalla pagina pubblica `/download` della console (il link è anche in *Estensione*), oppure dal link dell’invito via email. Il codice di attivazione inizia con `AG1-` e lo dà il referente: in console, pagina *Estensione*. Con l’invito via email il codice si inserisce da solo.

Chrome, Edge e Brave. Se è impostato `EXTENSION_STORE_URL`, il pulsante apre il Chrome Web Store: *Aggiungi a Chrome*, poi *Aggiungi estensione*.

Senza store si scarica `aiguard-chrome.zip`:

1. Estrarre la cartella (per esempio in Documenti) e non spostarla né cancellarla dopo.
2. Aprire `chrome://extensions` (su Edge: `edge://extensions`), attivare *Modalità sviluppatore* e premere *Carica estensione non pacchettizzata*. Scegliere la cartella estratta.
3. Cliccare lo scudo AIGuard nella barra (se non si vede: icona del puzzle, poi la puntina). Incollare il codice, scrivere l’email aziendale e premere *Attiva*.
4. Ricaricare le pagine di ChatGPT, Copilot o Gemini già aperte. Lo scudo verde indica che la protezione è attiva.

Per tutti i Chrome aziendali, la pagina *Estensione* ha una policy da incollare nella Google Admin console: l’estensione si installa e si attiva da sola, e alla persona resta solo da indicare l’email.

## Come funziona l’agente desktop

Copre le app AI fuori dal browser (ChatGPT, Claude Desktop, Claude Code) e resta in background. Legge solo il traffico di quei domini, con un certificato creato sul computer: il resto di internet e i browser non li tocca. Sul testo sostituisce o blocca come in Protezione e avvisa la persona; i file sensibili li blocca. Segnala anche quali app sono installate, senza contenuti.

Il collegamento usa lo stesso codice `AG1-` e l’email. Il pulsante *Collega* della pagina di download apre `http://127.0.0.1:8899/enroll`. Se non parte nulla: `http://127.0.0.1:8899/setup`.

### Installazione su macOS

Pacchetto `AIGuard.pkg`, macOS 12 o successivo.

1. Aprire `AIGuard.pkg` da Download e seguire l’installazione. macOS chiede la password del Mac.
2. Tornare alla pagina di download e premere *Collega questo Mac* (codice `AG1-` ed email). Confermare nella finestra di macOS.
3. Quando macOS chiede il certificato di AIGuard, inserire di nuovo la password del Mac. Chiudere le app AI già aperte con Comando + Q e riaprirle.

### Installazione su Windows

Installatore `AIGuard-Setup.exe`, Windows 10 e 11. Non è firmato: Windows mostra *PC protetto da Windows*. Si preme *Ulteriori informazioni*, poi *Esegui comunque*, e alla richiesta di amministratore *Sì*.

1. Finita l’installazione, tornare alla pagina e premere *Collega questo PC* (codice ed email). Confermare con OK.
2. Quando Windows chiede di installare il certificato di AIGuard, rispondere *Sì*. Chiudere le app AI già aperte con Ctrl + Q e riaprirle.

In alternativa, da PowerShell (menu Start), un comando scarica e installa senza l’avviso di Windows. Con codice ed email collega anche il PC; senza, il collegamento si fa dopo dalla pagina. Il comando è nella pagina di download, sotto *Preferisci un comando?*.
