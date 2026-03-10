## Errore creazione immagine Docker gel.net
* docker network create gel-net

## Errore portal-architect-cli  

* npx portal-architect-cli install-legacy

## Errore Concurrently - AbortController
* npm install npm-run-all --save-dev
* "start-dev1-mm": "run-p watch:legacy serve-dev1",
* "serve-dev1": "node --max_old_space_size=8192 ./node_modules/@angular/cli/bin/ng serve --proxy-config proxy.dev1.conf.js",
* "start-dev-local-mm": "run-p watch:legacy serve-dev-local",
* "serve-dev-local": "node --max_old_space_size=8192 ./node_modules/@angular/cli/bin/ng serve --proxy-config proxy.local.conf.js"

## RUN COMMANDS
* mvn clean install -U -P developer-env -s [PATH]/.m2/settings-azure.xml -DskipTests

## Errore npm run build e build-watch
* fare i seguenti check e vedere se tutti danno un risultato di versione:
* node -v
* npm -v 
* npm list -g --depth 0

* se l ultimo comando non da una versione ma da un risultato tipo: " - " eseguire il seguente comando:
* npm install -g @angular/cli@15

## GEL- INSURANCE IN LOCALE
>  utilizzare la seguente configurazione
* run : clean install
* profiles : developer-env azureRepo localDocker

## PACONFATTRIBUTE

# Configurazione Permessi: PACONFATTRIBUTE

Di seguito la legenda dei codici utilizzati a database nella tabella `PACONFATTRIBUTE` per gestire la visibilità e l'editabilità della sezione "Special Acceptance Management".

## 👥 EUSERTYPE (Tipologia Utente / Ruolo)

Questo campo identifica il ruolo dell'utente loggato a sistema e determina quali permessi applicare.

| Codice `EUSERTYPE` | Ruolo / Descrizione | Comportamento Atteso sulla Card |
| :---: | :--- | :--- |
| **1** | **Direzione (Direction I)** | Visibile ma in **Sola Lettura** (V) |
| **2** | **Agente (Agent)** | **Non Visibile** e Non Modificabile (NV) |
| **3** | **Sub Agente (Sub-Agent)** | **Non Visibile** e Non Modificabile (NV) |
| **4** | **Direzione II (Direction II)** | Visibile e **Modificabile** (V; E) |

---

## ⚙️ NSTATUS (Stato e Permessi del Campo)

Questo campo viene letto dal framework GEL e inviato al Frontend per bloccare, nascondere o sbloccare i singoli campi del form (es. `Binhibcust`, `Einhibreason`, ecc.).

| Codice `NSTATUS` | Comportamento Frontend (GEL) | Significato / Utilizzo |
| :---: | :--- | :--- |
| **0** | Visibile ed Editabile | Campo **Opzionale** (L'utente può compilarlo o lasciarlo vuoto). |
| **1** | Visibile ed Editabile | Campo **Obbligatorio** (L'utente deve compilarlo per poter salvare). |
| **2** | Non Visibile (Hidden) | Campo **Nascosto** (Il frontend non renderizza l'elemento nel DOM). |
| **5** | Sola Lettura (Read-only) | Campo **Bloccato** (Il campo si vede, ma i controlli sono in `disabled`). |