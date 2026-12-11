# Print Poller — Raspberry Pi + Stampante Termica Netum

Documentazione tecnica per il sistema di stampa scontrini basato su Raspberry Pi con stampante termica USB 80mm Netum. Il servizio effettua polling sul database centrale e stampa le ricevute degli ordini di consegna.

Allineata al codice del repo `farmaconsegna-print` (backup del 22 settembre 2026). Rispetto alla versione di aprile 2026 la configurazione è in `.env` e il layout dello scontrino è cambiato.

---

## Architettura

```
┌──────────────┐       poll ogni 5s       ┌──────────────┐
│  Database    │ ◄──────────────────────► │ Raspberry Pi │
│ PrintRequests│                          │  poller.py   │
└──────────────┘                          └──────┬───────┘
                                                 │ USB
                                                 ▼
                                         ┌───────────────┐
                                         │  Netum 80mm   │
                                         │  (ESC/POS)    │
                                         └───────────────┘
```

**Flusso:**
1. Il backend inserisce una riga in `PrintRequests` con `status = 'print'`.
2. Il poller su Raspberry legge la richiesta della propria sede, la marca come `pending`, stampa, e la chiude come `printed` (o `error`).
3. Se una richiesta resta `pending` per più di 7 secondi viene chiusa come `error` con messaggio `Timeout: stampa bloccata in pending`. Non torna da sola in coda: per ristamparla bisogna rimettere `status = 'print'` a mano.

---

## Credenziali e accessi

> ⚠️ Non committare mai queste credenziali nel repository. Il file `.env` è in `.gitignore`.

### Raspberry Pi

| Campo | Valore |
|---|---|
| Hostname | `<printer>` (es. `pi-sede-napoli-1`) |
| Utente | `<printer>` |
| Password | `<Farma@2026!>` |
| Sede associata | `<sede-napoli-1>` (corrisponde a `OFFICE_CODE` nel `.env`) |

### Database

| Campo | Valore |
|---|---|
| Connection string | `<mysql+pymysql://userFarmaConsegne:$$t$K2pkK6%*Z343@database-1-instance-1.czwl6gzjdnys.eu-south-1.rds.amazonaws.com:3306/farma-consegne-prod>` |

Va nel file `/home/printer/print-api/.env`, variabile `DB_URL`. Non più come costante dentro `poller.py`.

### File `.env`

Posizione: `/home/printer/print-api/.env`, accanto a `poller.py`. `poller.py` lo carica all'avvio con `python-dotenv`.

```
OFFICE_CODE=sede-napoli-1
DB_URL=<connection string>
POLL_INTERVAL=5
```

| Variabile | Obbligatoria | Default se assente |
|---|---|---|
| `DB_URL` | sì | il processo non parte |
| `OFFICE_CODE` | no | `sede-napoli-1` |
| `POLL_INTERVAL` | no | `5` (secondi) |

`CUPS_PRINTER` può comparire nello stesso file, ma la usa solo `poller_local.py` (prova su Mac). Il servizio sulla Pi non la legge.

**Ogni Raspberry deve avere il proprio `OFFICE_CODE` univoco**, altrimenti due macchine competono per le stesse richieste.

### Stampante Netum 80mm

| Campo | Valore |
|---|---|
| Vendor ID | `0x0416` |
| Product ID | `0x5011` |
| Interfaccia | USB |
| Protocollo | ESC/POS |
| Code page | 16 (CP1252, per caratteri accentati italiani e simbolo €) |

Il poller non ha più gli ID fissi nel codice. `utils.py` prende la prima USB di classe stampante (classe 7), a livello di device oppure di interfaccia. Gli ID qui sopra servono per controllare che sia proprio la Netum:

```bash
lsusb | grep -i "0416:5011"
```

---

## Accesso remoto via Raspberry Pi Connect

La Raspberry è gestita da remoto tramite **Raspberry Pi Connect**, che fornisce shell e screen sharing senza dover esporre SSH pubblicamente.

### Setup iniziale (già eseguito sulla Pi in produzione)

```bash
# Installazione del client (versione lite, senza GUI)
sudo apt install rpi-connect-lite -y

# Abilita il servizio utente anche quando l'utente non è loggato
loginctl enable-linger

# Avvia e abilita il servizio al boot
systemctl --user enable --now rpi-connect

# Login: genera un codice da confermare via browser
rpi-connect signin
# → apre un URL tipo: https://connect.raspberrypi.com/verify/XXXX-XXXX

# Verifica stato del servizio
rpi-connect status
```

### Accesso da browser

Dashboard: <https://connect.raspberrypi.com>

Da qui si accede alla shell remota della Pi della sede desiderata. Il nome device è `<raspberry-DrMax-napoli-1>`.
per accedere :

EMAIL: `<luisa@zumbat.it>`
PASSWORD: `<asiul99FarmaPi>`

---

## File del progetto

Sulla Pi, in `/home/printer/print-api`:

| File | Ruolo |
|---|---|
| `poller.py` | Poller di produzione, avviato da systemd |
| `utils.py` | Trova la stampante USB |
| `.env` | `OFFICE_CODE`, `DB_URL`, `POLL_INTERVAL`. Non va in git |
| `poller_local.py` | Variante per Mac (stampa via CUPS). È in `.gitignore`, non va copiata sulla Pi |
| `app.py` | Endpoint HTTP di prova (`POST /print` con titolo, righe e totale). Non è il servizio `print-poller` |

Il virtualenv sulla Pi è `venv/`. In locale, nel repo, la cartella si chiama `.venv/`.

---

## Il file `poller.py`

Posizione: `/home/printer/print-api/poller.py`

### Cosa fa

1. Carica `.env` e si connette al DB con SQLAlchemy.
2. Ogni `POLL_INTERVAL` secondi (default 5):
   - Le richieste `pending` da più di 7 secondi, di questa sede, diventano `error` (`Timeout: stampa bloccata in pending`).
   - Se esiste già una richiesta `pending` per questa sede, salta il ciclo (evita doppie stampe).
   - Prende la richiesta `print` più vecchia per `OFFICE_CODE`, la marca `pending`, stampa, la chiude come `printed` o `error`.
3. Traduzione degli errori di stampa:
   - messaggio con `paper` o `offline` → `Fine carta o stampante offline`
   - messaggio con `busy` o `errno 16` → `Stampante occupata`
   - dopo un errore aspetta 1 secondo prima del ciclo successivo

### Layout dello scontrino

Carta 80mm, font A: 48 caratteri per riga (prima erano 32). Comandi ESC/POS raw, non l'astrazione di `python-escpos`, tranne il QR che viene generato con `escpos` e poi inviato in raw. Code page 16 (CP1252). Un carattere non rappresentabile diventa `?`.

Etichette e valori sono in maiuscolo. Il corpo (cliente, prodotti, totale) è a doppia altezza, stessa larghezza, con interlinea allargata perché le righe non si accavallino. I valori sono in grassetto e con spaziatura extra tra i caratteri.

Ordine di stampa:

1. Titoli centrati, grandi, uno per riga, se presenti: `receiptTitle`, poi `AGGIUNTA` se `is_aggiunta` è vero, poi `#` + numero ordine, poi `RITIRO AL BANCO` se `is_ritiro` è vero. Non c'è più la testata fissa «FarmaConsegna».
2. `DATA CONSEGNA` e `DATA ORDINE`.
3. Separatore.
4. `ORDINE DA` (0 = Telefono, 1 = WhatsApp), `DIFFERITA` se `is_differita` è vero, `SEDE`, operatore, cliente, telefono, codice fiscale, indirizzo, note. L'indirizzo esce su una riga sola, senza spezzatura a 32 caratteri.
5. Separatore, poi `PRODOTTI`. Ogni riga è `2x NOME (PRODUTTORE)`. Se c'è il tipo ricetta, sotto escono l'etichetta (`Ricetta`, `DPC`, `PT`, …) e nome e cognome del destinatario. La quantità non è più allineata a destra.
6. `TOT ORDINE  € ` senza importo: lo spazio si compila a mano. I campi `total` e `paymentMethod` del payload non vengono stampati.
7. Pagamento, solo per gli importi maggiori di zero, sulla stessa riga: `CASH € …  -  POS € …  -  BYLINK € …`.
8. `RESI: € …` se l'importo dei resi è maggiore di zero.
9. Se c'è un id ordine, separatore, titolo `SCANSIONA IN APP PER ASSEGNARE` e QR. Il contenuto è `farmaconsegnedriver://ordine/` più l'id (UUID o CUID). Il numero ordine giornaliero (`#301`) non finisce nel QR.
10. Avanzamento carta e taglio parziale. Non c'è più il footer di cortesia.

Campi del payload che il poller ignora, anche se il backend li manda: `total`, `paymentMethod`, `showTotals`, `receiptKind`, e sui prodotti `notes`, `ordered`, `pickup`, `recipeType` (usa `recipeTypeLabel`).

Funzioni chiave:

| Funzione | Scopo |
|---|---|
| `init(p)` | Reset stampante (`ESC @`) |
| `set_code_page(p, 16)` | Imposta CP1252 per accentate e € |
| `align(p, "ct"\|"rt"\|"lt")` | Allineamento |
| `bold(p, True/False)` | Grassetto |
| `size(p, w, h)` | Dimensione carattere (0-7 per asse) |
| `char_spacing(p, n)` | Spaziatura extra tra i caratteri del valore |
| `body_size(p)` | Doppia altezza del corpo e interlinea |
| `print_label_value(...)` | Etichetta + valore in maiuscolo, valore in grassetto |
| `print_qr(p, content)` | QR centrato |
| `resolve_qr_content(payload)` | Id ordine → link `farmaconsegnedriver://ordine/…` |
| `find_printer()` in `utils.py` | Prima USB di classe stampante |
| `cut(p)` | Taglio carta parziale |

---

## Servizio systemd (`print-poller`)

Il poller gira come servizio systemd in modo da ripartire automaticamente al boot e in caso di crash.

### File unit

Posizione: `/etc/systemd/system/print-poller.service`

```ini
[Unit]
Description=Print Poller
After=network-online.target
Wants=network-online.target

[Service]
User=printer
WorkingDirectory=/home/printer/print-api
ExecStart=/home/printer/print-api/venv/bin/python poller.py
Restart=always

[Install]
WantedBy=multi-user.target
```

**Cosa fa, riga per riga:**

- `After=network-online.target` + `Wants=network-online.target` → aspetta che la rete sia pienamente attiva prima di partire (il poller deve poter contattare il DB).
- `User=printer` → gira come utente `printer`, non come root (stesso utente che ha accesso alla USB della stampante).
- `WorkingDirectory=/home/printer/print-api` → le chiamate relative (es. `poller.py` in `ExecStart`) partono da qui, e da qui viene letto il `.env`.
- `ExecStart=.../venv/bin/python poller.py` → usa il Python del virtualenv, quindi pesca le dipendenze installate in `venv/` senza bisogno di `source venv/bin/activate`.
- `Restart=always` → se il processo crasha o esce, systemd lo rilancia automaticamente.
- `WantedBy=multi-user.target` → parte al boot della macchina, senza bisogno di login.

### Creazione del servizio da zero su una nuova Pi

Se si deve ripartire da zero su una nuova Raspberry:

```bash
# Crea il file con l'editor
sudo nano /etc/systemd/system/print-poller.service
# (incolla il contenuto del blocco [Unit]/[Service]/[Install] qui sopra)

# Ricarica systemd per fargli vedere il nuovo file
sudo systemctl daemon-reload

# Abilita l'avvio al boot + avvia subito
sudo systemctl enable --now print-poller

# Verifica che sia partito correttamente
sudo systemctl status print-poller
```

### Comandi di gestione quotidiana

```bash
# Entra nel progetto
cd ~/print-api

# Modifica il poller o la configurazione
nano poller.py
nano .env

# Riavvia il servizio dopo modifiche al codice o al .env
sudo systemctl restart print-poller

# Controlla lo stato (running / failed / ultima riga di log)
sudo systemctl status print-poller

# Log in tempo reale (Ctrl+C per uscire)
sudo journalctl -u print-poller -f

# Log delle ultime N righe
sudo journalctl -u print-poller -n 200

# Log di oggi
sudo journalctl -u print-poller --since today

# Stop / start manuali
sudo systemctl stop print-poller
sudo systemctl start print-poller
```

### Virtualenv (`venv`)

#### Cos'è e perché lo usiamo

Un **virtualenv** (ambiente virtuale Python) è una cartella isolata che contiene una propria copia dell'interprete Python e delle librerie installate con `pip`. Tutto ciò che installi mentre il venv è attivo finisce lì dentro, senza toccare il Python di sistema.

Serve per tre motivi:

1. **Isolamento delle dipendenze.** Il poller usa versioni specifiche di `sqlalchemy`, `python-escpos`, `python-dotenv`, `pyusb`, ecc. Installarle a livello di sistema (`sudo pip install ...`) significherebbe sporcare il Python di Raspberry Pi OS, che viene usato anche da utility del sistema operativo. Un aggiornamento di una libreria potrebbe rompere qualcos'altro.
2. **Riproducibilità.** Chiunque crei una nuova Pi può ricreare lo stesso ambiente in pochi comandi.
3. **Niente `sudo`.** Le installazioni nel venv non richiedono permessi di root, quindi è più difficile fare danni.

Nel nostro progetto il venv vive in `/home/printer/print-api/venv/`. Il servizio systemd punta direttamente a `venv/bin/python`, quindi non serve "attivarlo" per far girare il poller — systemd usa quel Python specifico e pesca automaticamente le dipendenze corrette.

#### Creare il venv da zero (nuova Pi)

```bash
# Assicurati che il pacchetto venv sia installato sul sistema
sudo apt install python3-venv -y

# Entra nella cartella del progetto
cd ~/print-api

# Crea il venv nella sottocartella "venv"
python3 -m venv venv

# Attiva il venv (il prompt cambia e mostra "(venv)" davanti)
source venv/bin/activate

# Aggiorna pip alla versione più recente
pip install --upgrade pip

# Dipendenze del poller
pip install sqlalchemy python-escpos pymysql python-dotenv pyusb

# Esci dal venv
deactivate
```

Da notare: la cartella `venv/` **non va committata** su git (di solito è già in `.gitignore`). Viene rigenerata su ogni macchina.

#### Attivare e disattivare il venv

```bash
# Attivazione — il prompt diventa "(venv) printer@printer:~/print-api $"
source venv/bin/activate

# Disattivazione
deactivate
```

Quando il venv è attivo, i comandi `python` e `pip` puntano alle versioni del venv, non a quelle di sistema. Puoi verificarlo con:

```bash
which python   # deve rispondere: /home/printer/print-api/venv/bin/python
which pip      # deve rispondere: /home/printer/print-api/venv/bin/pip
```

#### Aggiungere o aggiornare una dipendenza

```bash
cd ~/print-api
source venv/bin/activate

pip install nuova-libreria
# oppure, per aggiornare una libreria esistente:
pip install --upgrade nome-libreria

deactivate

# Riavvia il poller per caricare le nuove dipendenze
sudo systemctl restart print-poller
```

#### Se il venv si rompe

Se qualcosa va storto (versioni incompatibili, installazioni parziali, ecc.) la via più veloce è ricrearlo da zero:

```bash
cd ~/print-api
rm -rf venv
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install sqlalchemy python-escpos pymysql python-dotenv pyusb
deactivate
sudo systemctl restart print-poller
```

---

## Schema tabella `PrintRequests`

Il poller si aspetta almeno queste colonne (inferite dalle query):

| Colonna | Tipo | Descrizione |
|---|---|---|
| `id` | PK | Identificativo richiesta |
| `officeCode` | string | Sede destinataria (filtra chi deve stampare) |
| `status` | enum | `print` \| `pending` \| `printed` \| `error` |
| `payload` | JSON / TEXT | JSON con ordine, cliente, prodotti, pagamenti |
| `errorMsg` | string | Messaggio errore (se `status = 'error'`) |
| `createdAt` | datetime | Timestamp creazione |
| `updatedAt` | datetime | Timestamp ultima modifica di stato |

### Stati

- **`print`** → richiesta pronta da stampare, in attesa di essere presa dal poller.
- **`pending`** → il poller l'ha presa e sta stampando. Se resta in questo stato > 7s diventa `error`, non torna a `print`.
- **`printed`** → stampa completata con successo.
- **`error`** → stampa fallita, timeout, o stampante occupata. `errorMsg` contiene il dettaglio.

### Esempio di `payload`

```json
{
  "orderNumber": "1042",
  "date": "14/05/2026, 15:30",
  "delivery_date": "15/05/2026",
  "is_aggiunta": false,
  "is_ritiro": false,
  "is_differita": false,
  "operator": "Dr.ssa Verdi",
  "siteName": "Napoli 1",
  "orderType": 0,
  "receiptTitle": null,
  "id": "cmtl868hj0002uoyy9dt3muw1",
  "customer": {
    "name": "Mario Rossi",
    "phone": "3331234567",
    "fiscalCode": "RSSMRA80A01F839X",
    "address": "Via Roma 10, Napoli",
    "notes": "Lasciare in portineria"
  },
  "products": [
    {
      "name": "Tachipirina 1000 mg compresse",
      "qty": 2,
      "manufacturer": "Angelini",
      "recipeTypeLabel": "Ricetta",
      "recipientFirstName": "Mario",
      "recipientLastName": "Rossi"
    }
  ],
  "cash": "20.00",
  "pos": "25.50",
  "link": "0.00",
  "returns": "3.50"
}
```

`orderType`: `0` Telefono, `1` WhatsApp. `delivery_date` può stare anche dentro `customer`. L'id per il QR può arrivare come `id`, `orderId`, `order_id`, oppure `qrCode` / `qr_code`.

---

## Troubleshooting

### La stampa non parte

1. **Servizio attivo?**
   ```bash
   sudo systemctl status print-poller
   ```
2. **Log recenti:**
   ```bash
   sudo journalctl -u print-poller -n 100
   ```
3. **Manca il `.env` o `DB_URL`?** Il processo esce subito se `DB_URL` non c'è.
4. **Stampante vista via USB?**
   ```bash
   lsusb | grep 0416
   ```
5. **Permessi sulla USB** — l'utente deve essere nel gruppo `lp` / `dialout` o avere una udev rule per il dispositivo. Se vedi errori tipo `could not claim interface`, probabilmente manca il permesso. Il poller usa la prima USB di classe stampante: se ne è collegata un'altra, può prendere quella sbagliata.

### Stampa bloccata in `pending`

Dopo 7 secondi il poller la segna `error` da solo, con `errorMsg = 'Timeout: stampa bloccata in pending'`. Per farla ristampare:

```sql
UPDATE PrintRequests SET status = 'print', errorMsg = NULL WHERE id = <ID>;
```

### Errore "Fine carta o stampante offline"

Caricare carta nuova, verificare che il coperchio sia chiuso, premere l'eventuale tasto di reset della stampante. Il poller riproverà le richieste ancora in stato `print` al ciclo successivo. Quella già finita in `error` va rimessa a `print` a mano.

### Errore "Stampante occupata"

La USB ha risposto `busy` / errno 16. Di solito basta aspettare che finisca il lavoro precedente e rimettere la richiesta a `print`.

### Caratteri accentati sbagliati

Verificare che `set_code_page(p, 16)` sia chiamato in `stampa()` e che `encode_text` usi `cp1252`. I caratteri fuori da CP1252 escono come `?`. Se la stampante sostituita non supporta CP1252, cambiare l'indice della code page (consultare il manuale Netum).

### Connessione a Raspberry Pi Connect persa

```bash
rpi-connect status
rpi-connect signin   # rigenera codice se necessario
systemctl --user restart rpi-connect
```

---

## Deploy di una nuova sede

1. Flash Raspberry Pi OS Lite sulla scheda SD (non ha interfaccia grafica; valutare un OS con interfaccia grafica).
2. Primo login, cambio password, update: `sudo apt update && sudo apt full-upgrade -y`.
3. Installare Raspberry Pi Connect e fare il pairing (vedi sezione sopra).
4. Clonare il repo in `/home/printer/print-api` e creare il virtualenv `venv`.
5. Creare `.env` con `OFFICE_CODE` univoco della sede, `DB_URL` e, se serve, `POLL_INTERVAL`.
6. Collegare la stampante Netum via USB, verificare con `lsusb`.
7. Creare il file `/etc/systemd/system/print-poller.service` (vedi template sopra).
8. `sudo systemctl daemon-reload && sudo systemctl enable --now print-poller`.
9. Inviare una richiesta di test dal backend e verificare la stampa.

---

*Ultimo aggiornamento: dicembre 2026, allineata al codice di `farmaconsegna-print` (env e layout scontrino).*
