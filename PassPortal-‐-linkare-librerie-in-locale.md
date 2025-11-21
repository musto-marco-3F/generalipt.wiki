1.  git clone del repo della card. Es. https://git.ad.rgigroup.com/easycards/angular-libs/motor-issue-card: 
2. npm install (dopo la pull -r).
Se il comando "npm install" non funziona, verificare di avere il file C:\\Users\[nome.cognome\].npmrc con le seguenti righe:
```
color=false
registry=https://rgiregistry.ad.rgigroup.com:8443/repository/npm-group 
```
3. npm run build
4. dentro dist/rgi/[nome_card] lanciare:
   **npm link**
5. Nel progetto (realepassportal) sotto src/main/angular lanciare: **npm link  @rgi/[nome_card]**
6. Per verificare che la card sia linkata nel progetto verificare da esplora risorse che ci sia la freccina sulla card:
![motor-issue-card-linked](uploads/f2c33787d55468809db407b7c05e5d9d/motor-issue-card-linked.PNG)
7. Nel progetto sotto src/main/angular eseguire di nuovo **npm run build** e successivamente **npm run start-local** o npm run start-int
8. Per fare le modifiche e stare in watch, all'interno del repo della card:
**npm run watch-lib**
9. Ricapitolando per stare in watch le fasi sono:
- Seguire gli step fino al punto 4 (incluso)
- Nella cartella del repository motor-issue-card eseguire il comando del punto 8
- Riprendere dal punto 5 fino al punto 7
- In questo modo ogni volta che si effettua una modifica sul motor-issue-card, non si dovranno eseguire nuovamente tutte le fasi

----------------------------------------------------------------

Per i moduli nuovi (che contengono dei file scss) è necessario lanciare i seguenti comandi:
Dopo aver terminato i punti 1, 2 e 3 elencati sopra, lanciare
1. "npm run watch-lib" dentro la cartella del progetto di prodotto. (questo processo rimarrà in ascolto)
2. "npm run watch-themes" dentro la cartella del progetto di prodotto. (questo processo rimarrà in ascolto)
3. dentro dist/rgi/[nome_card] lanciare "npm link"
4. Nella cartella client del portal (rmapassportal) sotto src/main/angular lanciare "npm link @rgi/[nome_card]" (assicurarsi che ci sia il collegamento su node_modules)
5. "npm run start-local" stesso path del punto 4.