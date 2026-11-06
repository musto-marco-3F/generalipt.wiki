<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Creare un branch nel fork partendo da un tag del repository di prodotto</span></h1><p><span>Questa guida descrive come creare un nuovo branch nel proprio repository fork (</span><code><span>temporary_forks</span></code><span>), partendo da uno specifico tag del repository di prodotto, senza modificare il repository originale.</span></p><h2><span>1. Posizionarsi nella cartella del progetto fork</span></h2><p><span>Se il fork è già stato clonato in locale, entrare nella directory del progetto:</span></p><pre><code><span>cd /path/to/anagraficaestesa</span></code></pre><p><span>Verificare i remote configurati:</span></p><pre><code><span>git remote -v</span></code></pre><p><span>Il risultato atteso è simile al seguente:</span></p><pre><code><span>origin  https://git.ad.rgigroup.com/iiab/temporary_forks/anagraficaestesa.git (fetch)
origin  https://git.ad.rgigroup.com/iiab/temporary_forks/anagraficaestesa.git (push)</span></code></pre><p><code><span>origin</span></code><span> identifica il repository fork personale.</span></p><h2><span>2. Configurare il repository di prodotto come upstream</span></h2><p><span>Aggiungere il repository originale come remote </span><code><span>upstream</span></code><span>:</span></p><pre><code><span>git remote add upstream https://git.ad.rgigroup.com/anagrafica/anagraficaestesa.git</span></code></pre><p><span>A questo punto:</span></p><ul><li><p><code><span>origin</span></code><span>: repository fork (</span><code><span>temporary_forks/anagraficaestesa</span></code><span>).</span></p></li><li><p><code><span>upstream</span></code><span>: repository originale di prodotto (</span><code><span>anagrafica/anagraficaestesa</span></code><span>).</span></p></li></ul><p><span>Verificare la configurazione:</span></p><pre><code><span>git remote -v</span></code></pre><p><strong><span>Nota:</span></strong><span> se </span><code><span>upstream</span></code><span> è già configurato, non è necessario aggiungerlo nuovamente.</span></p><h2><span>3. Recuperare i tag dal repository di prodotto</span></h2><p><span>Scaricare i tag disponibili nel repository originale:</span></p><pre><code><span>git fetch upstream --tags</span></code></pre><p><span>Verificare che il tag desiderato sia disponibile:</span></p><pre><code><span>git tag -l "anagraficaestesa-2026.3.15"</span></code></pre><p><span>Il comando deve restituire:</span></p><pre><code><span>anagraficaestesa-2026.3.15</span></code></pre><h2><span>4. Creare un branch partendo dal tag</span></h2><p><span>Creare un nuovo branch locale basato esattamente sul tag di prodotto.</span></p><p><span>Ad esempio, utilizzando il nome:</span></p><p><code><span>anagraficaestesa-2026.3.15-IIAB</span></code></p><p><span>Eseguire:</span></p><pre><code><span>git checkout -b anagraficaestesa-2026.3.15-IIAB anagraficaestesa-2026.3.15</span></code></pre><p><span>A questo punto è stato creato un nuovo branch locale che parte esattamente dal codice presente nel tag selezionato.</span></p><h2><span>5. Pubblicare il branch sul proprio fork</span></h2><p><span>Pubblicare il nuovo branch sul repository fork (</span><code><span>origin</span></code><span>):</span></p><pre><code><span>git push -u origin anagraficaestesa-2026.3.15-IIAB</span></code></pre><p><span>L'opzione </span><code><span>-u</span></code><span> configura il tracking tra il branch locale e quello remoto, permettendo di utilizzare successivamente i comandi </span><code><span>git push</span></code><span> e </span><code><span>git pull</span></code><span> senza specificare ogni volta il remote e il branch.</span></p><h2><span>6. Verificare la creazione del branch</span></h2><p><span>Verificare che il branch sia stato creato e pubblicato correttamente:</span></p><pre><code><span>git branch -vv</span></code></pre><p><span>Verificare anche i remote configurati:</span></p><pre><code><span>git remote -v</span></code></pre><p><span>In alternativa, è possibile verificare direttamente dalla UI GitLab del proprio fork che il nuovo branch sia presente.</span></p><div><hr></div><h2><span>Riepilogo dei comandi</span></h2><p><span>Se il fork è già stato clonato e </span><code><span>origin</span></code><span> è già configurato, è sufficiente eseguire i seguenti comandi:</span></p><pre><code><span># Configurazione upstream (solo se non è già presente)
git remote add upstream https://git.ad.rgigroup.com/anagrafica/anagraficaestesa.git

# Recupero dei tag dal repository di prodotto
git fetch upstream --tags

# Creazione del branch a partire dal tag selezionato
git checkout -b anagraficaestesa-2026.3.15-IIAB anagraficaestesa-2026.3.15

# Pubblicazione del branch sul fork
git push -u origin anagraficaestesa-2026.3.15-IIAB</span></code></pre><h2><span>Risultato finale</span></h2>
Elemento | Valore
-- | --
Repository sorgente | anagrafica/anagraficaestesa
Versione sorgente | anagraficaestesa-2026.3.15
Repository destinazione | iiab/temporary_forks/anagraficaestesa
Nuovo branch | anagraficaestesa-2026.3.15-IIAB

<p><strong><span>Importante:</span></strong><span> questa procedura non modifica il repository di prodotto. Crea semplicemente una nuova linea di sviluppo nel proprio fork, basata esattamente sulla versione selezionata tramite tag.</span></p><h2><span>Documentazione ufficiale</span></h2><ul><li><p><a href="https://git-scm.com/docs/git-fetch"><span>Git – git fetch</span></a></p></li><li><p><a href="https://git-scm.com/docs/git-remote"><span>Git – git remote</span></a></p></li><li><p><a href="https://git-scm.com/docs/git-checkout"><span>Git – git checkout</span></a></p></li><li><p><a href="https://git-scm.com/docs/git-push"><span>Git – git push</span></a></p></li></ul></body></html><!--EndFragment-->
</body>
</html># Creare un branch nel fork partendo da un tag del repository di prodotto

Questa guida descrive come creare un nuovo branch nel proprio repository fork (`temporary_forks`), partendo da uno specifico tag del repository di prodotto, senza modificare il repository originale.

## 1. Posizionarsi nella cartella del progetto fork

Se il fork è già stato clonato in locale, entrare nella directory del progetto:

```bash
cd /path/to/anagraficaestesa
```

Verificare i remote configurati:

```bash
git remote -v
```

Il risultato atteso è simile al seguente:

```text
origin  https://git.ad.rgigroup.com/iiab/temporary_forks/anagraficaestesa.git (fetch)
origin  https://git.ad.rgigroup.com/iiab/temporary_forks/anagraficaestesa.git (push)
```

`origin` identifica il repository fork personale.

## 2. Configurare il repository di prodotto come upstream

Aggiungere il repository originale come remote `upstream`:

```bash
git remote add upstream https://git.ad.rgigroup.com/anagrafica/anagraficaestesa.git
```

A questo punto:

- `origin`: repository fork (`temporary_forks/anagraficaestesa`).
- `upstream`: repository originale di prodotto (`anagrafica/anagraficaestesa`).

Verificare la configurazione:

```bash
git remote -v
```

**Nota:** se `upstream` è già configurato, non è necessario aggiungerlo nuovamente.

## 3. Recuperare i tag dal repository di prodotto

Scaricare i tag disponibili nel repository originale:

```bash
git fetch upstream --tags
```

Verificare che il tag desiderato sia disponibile:

```bash
git tag -l "anagraficaestesa-2026.3.15"
```

Il comando deve restituire:

```text
anagraficaestesa-2026.3.15
```

## 4. Creare un branch partendo dal tag

Creare un nuovo branch locale basato esattamente sul tag di prodotto.

Ad esempio, utilizzando il nome:

`anagraficaestesa-2026.3.15-IIAB`

Eseguire:

```bash
git checkout -b anagraficaestesa-2026.3.15-IIAB anagraficaestesa-2026.3.15
```

A questo punto è stato creato un nuovo branch locale che parte esattamente dal codice presente nel tag selezionato.

## 5. Pubblicare il branch sul proprio fork

Pubblicare il nuovo branch sul repository fork (`origin`):

```bash
git push -u origin anagraficaestesa-2026.3.15-IIAB
```

L'opzione `-u` configura il tracking tra il branch locale e quello remoto, permettendo di utilizzare successivamente i comandi `git push` e `git pull` senza specificare ogni volta il remote e il branch.

## 6. Verificare la creazione del branch

Verificare che il branch sia stato creato e pubblicato correttamente:

```bash
git branch -vv
```

Verificare anche i remote configurati:

```bash
git remote -v
```

In alternativa, è possibile verificare direttamente dalla UI GitLab del proprio fork che il nuovo branch sia presente.

---

## Riepilogo dei comandi

Se il fork è già stato clonato e `origin` è già configurato, è sufficiente eseguire i seguenti comandi:

```bash
# Configurazione upstream (solo se non è già presente)
git remote add upstream https://git.ad.rgigroup.com/anagrafica/anagraficaestesa.git

# Recupero dei tag dal repository di prodotto
git fetch upstream --tags

# Creazione del branch a partire dal tag selezionato
git checkout -b anagraficaestesa-2026.3.15-IIAB anagraficaestesa-2026.3.15

# Pubblicazione del branch sul fork
git push -u origin anagraficaestesa-2026.3.15-IIAB
```

## Risultato finale

| Elemento | Valore |
|---|---|
| Repository sorgente | `anagrafica/anagraficaestesa` |
| Versione sorgente | `anagraficaestesa-2026.3.15` |
| Repository destinazione | `iiab/temporary_forks/anagraficaestesa` |
| Nuovo branch | `anagraficaestesa-2026.3.15-IIAB` |

**Importante:** questa procedura non modifica il repository di prodotto. Crea semplicemente una nuova linea di sviluppo nel proprio fork, basata esattamente sulla versione selezionata tramite tag.

## Documentazione ufficiale

- [[Git – git fetch](https://git-scm.com/docs/git-fetch)](https://git-scm.com/docs/git-fetch)
- [[Git – git remote](https://git-scm.com/docs/git-remote)](https://git-scm.com/docs/git-remote)
- [[Git – git checkout](https://git-scm.com/docs/git-checkout)](https://git-scm.com/docs/git-checkout)
- [[Git – git push](https://git-scm.com/docs/git-push)](https://git-scm.com/docs/git-push)