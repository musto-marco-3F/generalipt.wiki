<html>
<body>
<!--StartFragment--><h1><span>Guida tecnica: modifica degli enumerati in PASS Platform</span></h1><h2><span>1. Individuare l'enumerato da modificare</span></h2><p><span>Ogni enumerato è identificato univocamente dal proprio </span><code><span>idEnum</span></code><span>.</span></p><p><span>Per individuare il file XML in cui è definito, è possibile utilizzare </span><code><span>grep</span></code><span> dalla root del repository.</span></p><p><strong><span>Ricerca per ID dell'enumerato:</span></strong></p><pre><code><span>grep -rn 'idEnum="1050003"' products/ projects/ --include=*.xml</span></code></pre><p><strong><span>Ricerca per attributo (colonna) che utilizza l'enumerato:</span></strong></p><p><span>Ad esempio, per individuare l'enumerato associato all'attributo </span><code><span>ETIPOCOASS</span></code><span> sulla tabella </span><code><span>PCVERSIONE</span></code><span>:</span></p><pre><code><span>grep -rn 'attrName="ETIPOCOASS"' products/ projects/ --include=*.xml</span></code></pre><p><span>Il percorso del file individuato permette di capire a quale livello appartiene l'enumerato e, di conseguenza, dove effettuare la modifica.</span></p><p><span>In PASS Platform possiamo distinguere tre possibili livelli di intervento:</span></p>
Livello | Percorso | Ambito della modifica
-- | -- | --
Country | projects/IIAB/PT/... | Solo Portogallo (PT)
Prodotto | products/<area>/<modulo>/... | Tutte le country che utilizzano il prodotto
GEL | projects/IIAB/GEL/... | Tutte le country IIAB che utilizzano GEL

<h3><span>Flusso di propagazione</span></h3><pre><code><span>                 MODIFICA ENUMERATO
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
       COUNTRY         PRODOTTO         GEL
          |              |              |
     EnumeratiExt    EnumeratiXML   Enumerati*.java
          |              |              |
          |         Nuova versione      |
          |              |              |
          |         ZIP enumerati       |
          |              |              |
          +--------------+--------------+
                         |
                         v
                IMPORT ENUMERATI
                 (generate-dbo)
                         |
                         v
              GENERAZIONE SCRIPT SQL
                         |
                         v
          12-dml-prj-enums-full.sql
                         |
                         v
                ZIP ENUMERATI
                         |
                         v
                 RILASCIO COUNTRY
                         |
                         v
                  DATABASE COUNTRY</span></code></pre><p><strong><span>Regola generale:</span></strong><span> prima di modificare un enumerato, individuare sempre la sua definizione originale e stabilire se la variazione deve essere limitata a una country, condivisa tra le country IIAB oppure applicata a tutte le country che utilizzano il prodotto. Da questa scelta dipendono il progetto da modificare, il formato della definizione e il processo di rilascio.</span></p><!--EndFragment-->
</body>
</html>