## Errore creazione immagine Docker gel.net
* docker network create gel-net

## Errore portal-architect-cli  
disconnettersi da Citrix e rimanere in vpn RGI
* npx portal-architect-cli install-legacy

## * npm install npm-run-all --save-dev
* "start-dev1-mm": "run-p watch:legacy serve-dev1",
* "serve-dev1": "node --max_old_space_size=8192 ./node_modules/@angular/cli/bin/ng serve --proxy-config proxy.dev1.conf.js",
* "start-dev-local-mm": "run-p watch:legacy serve-dev-local",
* "serve-dev-local": "node --max_old_space_size=8192 ./node_modules/@angular/cli/bin/ng serve --proxy-config proxy.local.conf.js"



## * mvn clean install -U -P developer-env -s [PATH]/.m2/settings-azure.xml -DskipTests

## Istallazione PORTAL-EXT 
### iiab-gel-por-anuglar-lib : 
-delete node_modules and package-lock.json
run npm i -f 
then npm run build-watch
until it says  somethinf like this : 
Built Angular Package

- from: C:\rgi\projects\GENERALI\iiab-gel-por-angular-lib\projects\rgi\iiab-portal-ext

- to:   C:\rgi\projects\GENERALI\iiab-gel-por-angular-lib\dist\rgi\iiab-portal-ext

### pt-portal:

* delete node_modules and package-lock.json
* ensure you are using nedeed version for rgi/anag
* run under the root folder : mvn clean install -U -P azureRepo --settings C:\Users\oussema.jebali\.m2\settings-azure.xml , the path for settings-azure and the file it self depends on how you added your xml maven configuration
* after successful build go to path passportal-client/src/main/angular , run : npm link npm link @generaligroup/iiab-portal-ext
* then start your pt-portal project 
* that will make you linked the iiab-gel-por-anuglar-lib and pt-portal locally so you can test your changes  


## Errore npm run build e build-watch
* fare i seguenti check e vedere se tutti danno un risultato di versione:
* node -v
* npm -v 
* npm list -g --depth 0

* se l ultimo comando non da una versione ma da un risultato tipo: " - " eseguire il seguente comando:
* npm install -g @angular/cli@15



