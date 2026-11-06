<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Creare un branch di fix nel fork partendo da un tag del repository di prodotto</span></h1><p><span>Questa guida descrive come creare un nuovo branch nel proprio repository fork (</span><code><span>temporary_forks</span></code><span>), partendo da uno specifico tag del repository di prodotto, e come configurare correttamente il </span><code><span>pom.xml</span></code><span> per la nuova linea di sviluppo.</span></p><h2><span>1. Posizionarsi nella cartella del progetto fork</span></h2><p><span>Se il fork è già stato clonato in locale, entrare nella directory del progetto:</span></p><pre><code><span>cd /path/to/anagraficaestesa</span></code></pre><p><span>Verificare i remote configurati:</span></p><pre><code><span>git remote -v</span></code></pre><p><span>Il risultato atteso è simile al seguente:</span></p><pre><code><span>origin  https://git.ad.rgigroup.com/iiab/temporary_forks/anagraficaestesa.git (fetch)
origin  https://git.ad.rgigroup.com/iiab/temporary_forks/anagraficaestesa.git (push)</span></code></pre><p><code><span>origin</span></code><span> identifica il repository fork personale.</span></p><h2><span>2. Configurare il repository di prodotto come upstream</span></h2><p><span>Aggiungere il repository originale come remote </span><code><span>upstream</span></code><span>:</span></p><pre><code><span>git remote add upstream https://git.ad.rgigroup.com/anagrafica/anagraficaestesa.git</span></code></pre><p><span>A questo punto:</span></p><ul><li><p><code><span>origin</span></code><span>: repository fork (</span><code><span>temporary_forks/anagraficaestesa</span></code><span>).</span></p></li><li><p><code><span>upstream</span></code><span>: repository originale di prodotto (</span><code><span>anagrafica/anagraficaestesa</span></code><span>).</span></p></li></ul><p><span>Verificare la configurazione:</span></p><pre><code><span>git remote -v</span></code></pre><p><strong><span>Nota:</span></strong><span> se </span><code><span>upstream</span></code><span> è già configurato, non è necessario aggiungerlo nuovamente.</span></p><h2><span>3. Recuperare i tag dal repository di prodotto</span></h2><p><span>Scaricare i tag disponibili nel repository originale:</span></p><pre><code><span>git fetch upstream --tags</span></code></pre><p><span>Verificare che il tag desiderato sia disponibile:</span></p><pre><code><span>git tag -l "anagraficaestesa-2026.3.15"</span></code></pre><p><span>Il comando deve restituire:</span></p><pre><code><span>anagraficaestesa-2026.3.15</span></code></pre><h2><span>4. Creare il branch di fix partendo dal tag</span></h2><p><span>Creare un nuovo branch locale con il nome previsto per la linea di fix:</span></p><pre><code><span>git checkout -b fix/2026.3.15.x anagraficaestesa-2026.3.15</span></code></pre><p><span>Il branch </span><code><span>fix/2026.3.15.x</span></code><span> sarà quindi basato esattamente sul codice presente nel tag </span><code><span>anagraficaestesa-2026.3.15</span></code><span>.</span></p><h2><span>5. Aggiornare il pom.xml</span></h2><p><span>Dopo aver creato il branch, aggiornare il </span><code><span>pom.xml</span></code><span> del progetto.</span></p><p><span>In particolare, è necessario:</span></p><ol start="1"><li><p><span>Aggiornare la versione del progetto, utilizzando la nuova versione SNAPSHOT prevista per la linea di fix.</span></p></li><li><p><span>Configurare lo SCM mantenendo i riferimenti al repository GitLab tramite la variabile </span><code><span>${CI_REPOSITORY_URL}</span></code><span>.</span></p></li></ol><p><span>Esempio:</span></p><pre><code><span>&lt;version&gt;2026.2.32.1.IIAB-SNAPSHOT&lt;/version&gt;
&lt;packaging&gt;war&lt;/packaging&gt;
&lt;name&gt;AnagraficaEstesa&lt;/name&gt;

&lt;scm&gt;
    &lt;connection&gt;scm:git:${CI_REPOSITORY_URL}&lt;/connection&gt;
    &lt;developerConnection&gt;scm:git:${CI_REPOSITORY_URL}&lt;/developerConnection&gt;
    &lt;tag&gt;HEAD&lt;/tag&gt;
&lt;/scm&gt;

&lt;properties&gt;</span></code></pre><p><strong><span>Attenzione:</span></strong><span> la versione indicata è un esempio. Deve essere valorizzata secondo la versione prevista per la specifica linea di sviluppo.</span></p><p><span>La configurazione SCM consente di mantenere il riferimento al repository del fork utilizzato dalla pipeline CI/CD.</span></p><h2><span>6. Pubblicare il branch sul proprio fork</span></h2><p><span>Pubblicare il nuovo branch sul repository fork (</span><code><span>origin</span></code><span>):</span></p><pre><code><span>git push -u origin fix/2026.3.15.x</span></code></pre><p><span>L'opzione </span><code><span>-u</span></code><span> configura il tracking tra il branch locale e quello remoto, permettendo di utilizzare successivamente i comandi </span><code><span>git push</span></code><span> e </span><code><span>git pull</span></code><span> senza specificare ogni volta il remote e il branch.</span></p><h2><span>7. Verificare la configurazione</span></h2><p><span>Verificare che il branch sia stato creato e pubblicato correttamente:</span></p><pre><code><span>git branch -vv</span></code></pre><p><span>Verificare i remote configurati:</span></p><pre><code><span>git remote -v</span></code></pre><p><span>Controllare inoltre che il </span><code><span>pom.xml</span></code><span> contenga:</span></p><ul><li><p><span>La versione SNAPSHOT prevista.</span></p></li><li><p><span>La configurazione SCM con </span><code><span>${CI_REPOSITORY_URL}</span></code><span>.</span></p></li><li><p><span>Il tag SCM impostato a </span><code><span>HEAD</span></code><span>.</span></p></li></ul><p><span>In alternativa, è possibile verificare direttamente dalla UI GitLab del proprio fork che il branch sia presente.</span></p><div><hr></div><h2><span>Riepilogo dei comandi</span></h2><p><span>Se il fork è già stato clonato e </span><code><span>origin</span></code><span> è già configurato:</span></p><pre><code><span># Configurazione upstream (solo se non è già presente)
git remote add upstream https://git.ad.rgigroup.com/anagrafica/anagraficaestesa.git

# Recupero dei tag dal repository di prodotto
git fetch upstream --tags

# Creazione del branch di fix a partire dal tag
git checkout -b fix/2026.3.15.x anagraficaestesa-2026.3.15

# Dopo aver aggiornato il pom.xml, pubblicazione del branch
git add pom.xml
git commit -m "Configure fix branch version and SCM"
git push -u origin fix/2026.3.15.x</span></code></pre><h2><span>Risultato finale</span></h2>
Elemento | Valore
-- | --
Repository sorgente | anagrafica/anagraficaestesa
Versione sorgente | anagraficaestesa-2026.3.15
Repository destinazione | iiab/temporary_forks/anagraficaestesa
Nuovo branch | fix/2026.3.15.x
Versione Maven | 2026.2.32.1.IIAB-SNAPSHOT (esempio)
SCM connection | scm:git:${CI_REPOSITORY_URL}
SCM tag | HEAD

<p><strong><span>Importante:</span></strong><span> questa procedura non modifica il repository di prodotto. Crea una nuova linea di sviluppo nel proprio fork, basata esattamente sul tag selezionato, con una versione Maven e una configurazione SCM dedicate alla linea di fix.</span></p><h2><span>Documentazione ufficiale</span></h2><ul><li><p><a href="https://git-scm.com/docs/git-fetch"><span>Git – git fetch</span></a></p></li><li><p><a href="https://git-scm.com/docs/git-remote"><span>Git – git remote</span></a></p></li><li><p><a href="https://git-scm.com/docs/git-checkout"><span>Git – git checkout</span></a></p></li><li><p><a href="https://git-scm.com/docs/git-push"><span>Git – git push</span></a></p></li></ul></body></html><!--EndFragment-->
</body>
</html># Creare un branch di fix nel fork partendo da un tag del repository di prodotto

Questa guida descrive come creare un nuovo branch nel proprio repository fork (`temporary_forks`), partendo da uno specifico tag del repository di prodotto, e come configurare correttamente il `pom.xml` per la nuova linea di sviluppo.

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

## 4. Creare il branch di fix partendo dal tag

Creare un nuovo branch locale con il nome previsto per la linea di fix:

```bash
git checkout -b fix/2026.3.15.x anagraficaestesa-2026.3.15
```

Il branch `fix/2026.3.15.x` sarà quindi basato esattamente sul codice presente nel tag `anagraficaestesa-2026.3.15`.

## 5. Aggiornare il pom.xml

Dopo aver creato il branch, aggiornare il `pom.xml` del progetto.

In particolare, è necessario:

1. Aggiornare la versione del progetto, utilizzando la nuova versione SNAPSHOT prevista per la linea di fix.
2. Configurare lo SCM mantenendo i riferimenti al repository GitLab tramite la variabile `${CI_REPOSITORY_URL}`.

Esempio:

```xml
<version>2026.2.32.1.IIAB-SNAPSHOT</version>
<packaging>war</packaging>
<name>AnagraficaEstesa</name>

<scm>
    <connection>scm:git:${CI_REPOSITORY_URL}</connection>
    <developerConnection>scm:git:${CI_REPOSITORY_URL}</developerConnection>
    <tag>HEAD</tag>
</scm>

<properties>
```

**Attenzione:** la versione indicata è un esempio. Deve essere valorizzata secondo la versione prevista per la specifica linea di sviluppo.

La configurazione SCM consente di mantenere il riferimento al repository del fork utilizzato dalla pipeline CI/CD.

## 6. Pubblicare il branch sul proprio fork

Pubblicare il nuovo branch sul repository fork (`origin`):

```bash
git push -u origin fix/2026.3.15.x
```

L'opzione `-u` configura il tracking tra il branch locale e quello remoto, permettendo di utilizzare successivamente i comandi `git push` e `git pull` senza specificare ogni volta il remote e il branch.

## 7. Verificare la configurazione

Verificare che il branch sia stato creato e pubblicato correttamente:

```bash
git branch -vv
```

Verificare i remote configurati:

```bash
git remote -v
```

Controllare inoltre che il `pom.xml` contenga:
- La versione SNAPSHOT prevista.
- La configurazione SCM con `${CI_REPOSITORY_URL}`.
- Il tag SCM impostato a `HEAD`.

In alternativa, è possibile verificare direttamente dalla UI GitLab del proprio fork che il branch sia presente.

---

## Riepilogo dei comandi

Se il fork è già stato clonato e `origin` è già configurato:

```bash
# Configurazione upstream (solo se non è già presente)
git remote add upstream https://git.ad.rgigroup.com/anagrafica/anagraficaestesa.git

# Recupero dei tag dal repository di prodotto
git fetch upstream --tags

# Creazione del branch di fix a partire dal tag
git checkout -b fix/2026.3.15.x anagraficaestesa-2026.3.15

# Dopo aver aggiornato il pom.xml, pubblicazione del branch
git add pom.xml
git commit -m "Configure fix branch version and SCM"
git push -u origin fix/2026.3.15.x
```

## Risultato finale

| Elemento | Valore |
|---|---|
| Repository sorgente | `anagrafica/anagraficaestesa` |
| Versione sorgente | `anagraficaestesa-2026.3.15` |
| Repository destinazione | `iiab/temporary_forks/anagraficaestesa` |
| Nuovo branch | `fix/2026.3.15.x` |
| Versione Maven | `2026.2.32.1.IIAB-SNAPSHOT` (esempio) |
| SCM connection | `scm:git:${CI_REPOSITORY_URL}` |
| SCM tag | `HEAD` |

**Importante:** questa procedura non modifica il repository di prodotto. Crea una nuova linea di sviluppo nel proprio fork, basata esattamente sul tag selezionato, con una versione Maven e una configurazione SCM dedicate alla linea di fix.

## Documentazione ufficiale

- [[Git – git fetch](https://git-scm.com/docs/git-fetch)](https://git-scm.com/docs/git-fetch)
- [[Git – git remote](https://git-scm.com/docs/git-remote)](https://git-scm.com/docs/git-remote)
- [[Git – git checkout](https://git-scm.com/docs/git-checkout)](https://git-scm.com/docs/git-checkout)
- [[Git – git push](https://git-scm.com/docs/git-push)](https://git-scm.com/docs/git-push)