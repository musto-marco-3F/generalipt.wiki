1. Posizionati nella cartella del tuo progetto fork
Se hai già clonato il fork in locale, entra nella directory:
cd /path/to/anagraficaestesa


Verifica i remote configurati:
git remote -v


2. Configura il repository di prodotto come upstream
Aggiungi il repository originale come remote upstream:
git remote add upstream https://git.ad.rgigroup.com/anagrafica/anagraficaestesa.git


Il tuo fork rimane origin, mentre il progetto di prodotto sarà upstream.
3. Recupera i tag dal repository di prodotto
git fetch upstream --tags


Verifica che il tag sia disponibile:
git tag -l "anagraficaestesa-2026.3.15"


4. Crea un branch partendo dal tag
Ad esempio, puoi chiamarlo anagraficaestesa-2026.3.15-IIAB:
git checkout -b anagraficaestesa-2026.3.15-IIAB anagraficaestesa-2026.3.15


A questo punto hai un branch locale basato esattamente sul codice del tag di prodotto.
5. Pubblica il branch sul tuo fork
Questo è il passaggio che trasferisce il branch nel progetto temporary_forks:
git push -u origin anagraficaestesa-2026.3.15-IIAB


6. Verifica
Puoi verificare che il branch sia stato pubblicato con:
git branch -vv
git remote -v


Oppure direttamente dalla UI GitLab del tuo fork.

Riepilogo dei comandi
Se il fork è già clonato e origin è già configurato, puoi eseguire direttamente:
git remote add upstream https://git.ad.rgigroup.com/anagrafica/anagraficaestesa.git

git fetch upstream --tags

git checkout -b anagraficaestesa-2026.3.15-IIAB anagraficaestesa-2026.3.15

git push -u origin anagraficaestesa-2026.3.15-IIAB


Risultato finale:
- Repository sorgente: anagrafica/anagraficaestesa
- Versione sorgente: anagraficaestesa-2026.3.15
- Repository destinazione: iiab/temporary_forks/anagraficaestesa
- Nuovo branch: anagraficaestesa-2026.3.15-IIAB
Non modifichi il repository di prodotto: crei semplicemente una nuova linea di sviluppo nel tuo fork, basata esattamente sulla versione selezionata.

Documentazione: [Git fetch](https://git-scm.com/docs/git-fetch?utm_source=chatgpt.com) · [Git remote](https://git-scm.com/docs/git-remote?utm_source=chatgpt.com).

Nota: se upstream è già configurato, non ripetere git remote add: ti basta partire da git fetch upstream --tags.