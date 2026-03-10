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

* 