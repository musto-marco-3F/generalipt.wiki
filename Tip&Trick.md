## Errore creazione immagine Docker gel.net
* docker network create gel-net

## Errore portal-architect-cli  
* npx portal-architect-cli install-legacy

## * npm install npm-run-all --save-dev
* "start-dev1-mm": "run-p watch:legacy serve-dev1",
* "serve-dev1": "node --max_old_space_size=8192 ./node_modules/@angular/cli/bin/ng serve --proxy-config proxy.dev1.conf.js",
* "start-dev-local-mm": "run-p watch:legacy serve-dev-local",
* "serve-dev-local": "node --max_old_space_size=8192 ./node_modules/@angular/cli/bin/ng serve --proxy-config proxy.local.conf.js"



## * mvn clean install -U -P developer-env -s [PATH]/.m2/settings-azure.xml -DskipTests

## Istallazione PORTAL-EXT 
in iiab-gel-por-anuglar-lib : 
-delete node_modules and package-lock.json
run npm i -f 
then npm run build-watch
until it says  somethinf like this : 
Built Angular Package

- from: C:\rgi\projects\GENERALI\iiab-gel-por-angular-lib\projects\rgi\iiab-portal-ext

- to:   C:\rgi\projects\GENERALI\iiab-gel-por-angular-lib\dist\rgi\iiab-portal-ext

Build at: 2025-11-20T14:31:46.787Z - Time: 132392ms

Compilation complete. Watching for file changes...
-----------------------------------------------------------------------

 