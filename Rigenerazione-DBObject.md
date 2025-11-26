### Caso semplice – Solo country
* Lanciare la pipeline BuildDBM della country in modalità snapshot (Es. SP https://dev.azure.com/GeneraliInsuranceInABox/iiab-sp/_build?definitionId=853)
* Terminato il job, viene creata una pull request su iiab-{country}-db che fa partire la validazione script.
* Dopo la validazione, approvare manualmente la pull request per completare l’attività (Approve + autocomplete)
* Rilanciare il job buildDBM della country in modalità release.
* Lanciare la pipeline Deploy to dev{target} facendo attenzione alle resources selezionate


### Caso completo – GEL + country
* Lanciare la piepeline BuildDBM ( https://dev.azure.com/GeneraliInsuranceInABox/iiab-gel/_build?definitionId=848 ) su GEL in modalità snapshot.
* Terminato il job, viene creata una pull request su iiab-gel-db che fa partire la validazione script.
* Dopo la validazione, approvare manualmente la pull request su iiab-gel-db (Approve + autocomplete)
* Rilanciare il job buildDBM in modalità release.

Al termine, per le country partono automaticamente le pipeline upgrade-from-gel.
Una volta terminate queste pipeline, parte il job DBM a livello country.
Terminato il job, viene creata una pull request su iiab-{country}-db che fa partire la validazione script.
Dopo la validazione, approvare manualmente la pull request ( Approve + autocomplete)
Lanciare il job buildDBM della country in modalità release.
* Lanciare la pipeline Deploy to dev{target} facendo attenzione alle resources selezionate

----------------------------------------------------------------------------------