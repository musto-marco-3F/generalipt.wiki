
# Guida tecnica: modifica degli enumerati in PASS Platform

## 1. Individuare l'enumerato da modificare

Ogni enumerato è identificato univocamente dal proprio `idEnum`.

Per individuare il file XML in cui è definito, eseguire una ricerca dalla root del repository.

**Ricerca per ID dell'enumerato:**

```bash
grep -rn 'idEnum="1050003"' products/ projects/ --include=*.xml
```

**Ricerca per attributo (colonna) che utilizza l'enumerato:**

Ad esempio, per individuare l'enumerato associato all'attributo `ETIPOCOASS`:

```bash
grep -rn 'attrName="ETIPOCOASS"' products/ projects/ --include=*.xml
```

Il percorso del file individuato permette di capire a quale livello appartiene l'enumerato e dove effettuare la modifica.

In PASS Platform possiamo distinguere tre livelli di intervento:

| Livello | Percorso | Ambito della modifica |
|---|---|---|
| Country | `projects/IIAB/PT/...` | Solo Portogallo (PT) |
| Prodotto | `products/<area>/<modulo>/...` | Tutte le country che utilizzano il prodotto |
| GEL | `projects/IIAB/GEL/...` | Tutte le country IIAB che utilizzano GEL |

La scelta del livello corretto dipende dall'ambito funzionale della modifica.

---

## 2. Caso A – Modifica limitata al Portogallo (PT)

Se la modifica deve essere applicata esclusivamente al Portogallo, è necessario utilizzare l'override dell'enumerato nel progetto `iiab-pt-pass-platform-dbm`.

**File da modificare:**

```text
projects/IIAB/PT/iiab-pt-pass-platform-dbm/
└── iiab-pt-pass-platform-dbm-dbo/
    └── src/main/enums/EnumeratiExt.xml
```

### 2.1 Definizione dell'override

Nel file `EnumeratiExt.xml` bisogna ridefinire l'enumerato utilizzando lo stesso `idEnum` della definizione originale.

Esempio:

```xml
<enumerated idEnum="1050003"
            description="SX: Tipi responsabilita"
            defaultValue="0"
            overwrite="false">

    <item-attributes>
        <item-attribute attrName="ENSRESPCALCOLATA"
                        default="0"
                        tableName="PSSINDATISPECAUTO"/>
    </item-attributes>

    <item-enums>
        <item-enum value="4"
                   label="Non compatibile"
                   startDate="01/01/2000">

            <item-description value="Non applicabile" language="it"/>
            <item-description value="Not applicable" language="en"/>
            <item-description value="Não aplicável" language="pt"/>

        </item-enum>
    </item-enums>

</enumerated>
```

**Significato degli elementi principali:**

- `idEnum`: identificativo dell'enumerato. Deve coincidere con quello della definizione originale.
- `description`: descrizione dell'enumerato.
- `defaultValue`: valore predefinito dell'enumerato.
- `overwrite`: indica la modalità di gestione della definizione rispetto a quella originale.
- `item-attributes`: contiene gli attributi (coppie tabella/colonna) che utilizzano l'enumerato.
- `item-enum`: definisce un singolo valore dell'enumerato.
  - `value`: codice effettivamente memorizzato nel database.
  - `label`: descrizione base del valore.
  - `startDate`: data di inizio validità, nel formato `dd/MM/yyyy`.
  - `endDate`: data di fine validità, utilizzabile per dismettere un valore.

Per ogni `item-enum` è possibile definire le descrizioni nelle diverse lingue attraverso `item-description`.

**Attenzione alle traduzioni:**

Per gli enumerati utilizzati in Portogallo, è opportuno prevedere almeno:

- `pt`: portoghese.
- `en`: inglese.

Le due definizioni già presenti nel file `EnumeratiExt.xml` contengono attualmente le lingue `it`, `en`, `fr`, `es`, `de`, `eu-ES`, `ca-ES` e `gl-ES`, ma non `pt`.

**Nota sul parametro `overwrite`:**

Nelle definizioni attualmente presenti nel file viene utilizzato `overwrite="false"`.

Il comportamento atteso è:

- `false`: integra la definizione originale con le modifiche dell'override.
- `true`: sostituisce la definizione originale.

Il comportamento deve essere verificato prima di utilizzare `true`, per evitare di sovrascrivere informazioni non intenzionalmente modificate.

### 2.2 Rigenerazione dello script SQL

Dopo aver modificato il file XML, è necessario rigenerare lo script SQL degli enumerati.

Posizionarsi nella cartella del modulo `-dbo`:

```bash
cd projects/IIAB/PT/iiab-pt-pass-platform-dbm/iiab-pt-pass-platform-dbm-dbo
```

Eseguire il comando Maven:

```bash
mvn clean install -P generate-dbo -s settings-azure.xml
```

Il profilo `generate-dbo` esegue il processo di generazione degli script SQL utilizzando un database H2 locale.

Durante il processo:

1. Vengono caricati gli enumerati definiti nel progetto.
2. Vengono importati anche gli enumerati provenienti da GEL, distribuiti attraverso la dipendenza ZIP `iiab-gel-pass-platform-dbm-dbo:enumerati`.
3. Vengono applicate le definizioni e gli eventuali override.
4. L'export genera nuovamente lo script SQL completo degli enumerati.

**File SQL generato:**

```text
src/main/sql/ddldml_enums/12-dml-prj-enums-full.sql
```

### 2.3 Verifica delle modifiche

Al termine della generazione, verificare il diff del file SQL.

Per l'enumerato modificato devono essere presenti le relative istruzioni SQL, in particolare quelle riguardanti:

- `PIENUMENUMERATO`
- `PIENUMATTRIBUTO`
- Le tabelle contenenti i valori degli enumerati e le relative descrizioni/etichette.

È importante verificare che le modifiche riguardino esclusivamente l'enumerato interessato e che non siano state introdotte variazioni indesiderate su altri enumerati.

### 2.4 Commit e rilascio

La modifica deve essere committata includendo entrambi i file:

1. `EnumeratiExt.xml`
2. `12-dml-prj-enums-full.sql`

Lo script SQL viene incluso nello ZIP degli enumerati attraverso il file di assembly:

```text
src/assembly/enums.xml
```

Durante il rilascio, lo ZIP viene distribuito e lo script SQL viene applicato al database.

**Nota:** nella stessa cartella è presente anche `EnumeratiCustomerExt.java`, che rappresenta il formato Java legacy per la definizione degli enumerati. Per le nuove modifiche è necessario utilizzare la definizione XML in `EnumeratiExt.xml`.

---

## 3. Caso B – Modifica valida per tutte le country (livello prodotto)

Se la modifica deve essere applicata a tutte le country che utilizzano un determinato prodotto, è necessario intervenire direttamente nel modulo di prodotto che possiede l'enumerato.

**Percorso standard:**

```text
products/<area>/<modulo>/src/site/public/enumerati/Enumerati<Modulo>.xml
```

Ad esempio:

```text
products/danni/passptfdanni/src/site/public/enumerati/EnumeratiPtfDanni.xml
```

### 3.1 Modifica della definizione XML

Utilizzando la ricerca descritta al punto 1, individuare il file XML che contiene l'enumerato e modificare il relativo blocco:

```xml
<enumerated idEnum="...">
    ...
</enumerated>
```

Il formato della definizione è lo stesso descritto nel caso A.

In questo livello è possibile trovare anche attributi aggiuntivi, ad esempio `constantName` sugli elementi `item-enum`.

È importante:

- Non eliminare gli attributi già presenti.
- Mantenere coerenti le definizioni esistenti.
- Aggiornare le traduzioni in tutte le lingue previste, compreso `pt`.
- Preservare eventuali informazioni aggiuntive necessarie al funzionamento del prodotto.

### 3.2 Packaging dell'enumerato

Il modulo di prodotto include le definizioni degli enumerati all'interno di un apposito artefatto ZIP.

Il packaging viene configurato attraverso:

```text
src/assembly/enumerati.xml
```

La modifica del file XML viene quindi distribuita attraverso il rilascio di una nuova versione del prodotto.

### 3.3 Propagazione della modifica alle country

Per rendere effettiva la modifica nelle country che utilizzano il prodotto, è necessario:

1. Modificare la definizione XML nel progetto di prodotto.
2. Rilasciare una nuova versione del prodotto contenente lo ZIP degli enumerati aggiornato.
3. Aggiornare la versione del prodotto nelle dipendenze della country interessata.
4. Rigenerare gli script SQL della country utilizzando il profilo `generate-dbo` (vedi caso A).

Quest'ultimo passaggio è fondamentale: durante la generazione vengono importati anche gli enumerati provenienti dalle dipendenze, inclusi quelli del prodotto.

La rigenerazione aggiorna quindi lo script:

```text
12-dml-prj-enums-full.sql
```

che conterrà anche le modifiche provenienti dalla nuova versione del prodotto.

**Attenzione – Guardrail G2**

Gli enumerati definiti nei moduli di prodotto fanno parte del codice OOTB RGI.

Una modifica diretta a livello prodotto deve essere effettuata esclusivamente se si appartiene al team responsabile del prodotto oppure se l'intervento è stato concordato con il team stesso.

In caso contrario, la modifica comporta una personalizzazione del codice OOTB e può violare il guardrail G2.

Se la modifica è richiesta esclusivamente per una country, utilizzare l'override descritto nel caso A.

---

## 4. Caso C – Modifica comune a tutte le country IIAB (livello GEL)

Esiste un livello intermedio tra la personalizzazione della singola country e la modifica del prodotto: **GEL**.

Questo livello è appropriato quando la modifica deve essere condivisa da tutte le country IIAB che utilizzano GEL, ma non deve essere introdotta direttamente nel prodotto OOTB RGI.

**Percorso del progetto:**

```text
projects/IIAB/GEL/iiab-gel-pass-platform-dbm/
└── iiab-gel-pass-platform-dbm-dbo/
    └── src/main/enums/
```

A differenza delle definizioni XML utilizzate nei casi precedenti, in GEL gli enumerati sono definiti in Java.

Tra i file principali troviamo:

```text
EnumeratiShared.java
EnumeratiCustomerExt.java
EnumeratiMotorService.java
```

La modifica deve essere effettuata nel file Java che contiene la definizione dell'enumerato interessato.

Gli enumerati GEL vengono successivamente distribuiti attraverso lo ZIP degli enumerati di GEL.

Le country IIAB, tra cui PT, ricevono queste definizioni attraverso la dipendenza GEL.

Durante la generazione `generate-dbo` della country, gli enumerati GEL vengono importati e inclusi nello script SQL finale, insieme agli eventuali override locali.

**Quando utilizzare GEL:**

- La modifica deve essere comune a più country IIAB.
- Non è necessario modificare il comportamento del prodotto OOTB RGI.
- La modifica deve essere gestita e distribuita centralmente attraverso GEL.

---
