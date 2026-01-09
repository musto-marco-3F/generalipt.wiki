# Override dei provider per personalizzare Card e SubCard  
## @rgi/portal – Extension API

Con le versioni **@rgi/portal-api 1.5.1** e **@rgi/portal 1.13.1** è stata introdotta una funzionalità chiave per le **estensioni progettuali**, che consente di **sovrascrivere e personalizzare Card e SubCard esistenti** senza perdere la logica originale.

Questa funzionalità è fornita da **@rgi/portal-api**.

---

## Obiettivo

Permettere modifiche **mirate e sicure** a Card e SubCard già definite, mantenendo:
- compatibilità con gli aggiornamenti futuri
- ereditarietà del comportamento originale
- controllo puntuale solo sulle parti da modificare

---

## Come funziona l’Extension API

L’Extension API consente di sovrascrivere:

- **Proprietà delle Card**
  - titolo
  - widget
  - dimensioni
  - categoria
- **Proprietà delle SubCard**
- **Route**
  - component
  - guard
  - provider

Il principio è semplice:  
👉 **si modifica solo ciò che serve**, tutto il resto viene automaticamente ereditato dalla definizione originale.

---

## Override di Card e SubCard

Le API principali sono:

- `provideCardOverride()`
- `provideSubCardOverride()`

Entrambe richiedono:

| Parametro | Descrizione |
|---------|------------|
| `sourceUniqueName` | Nome univoco della Card/SubCard da sovrascrivere |
| `override` | Funzione che riceve la definizione originale e restituisce **solo** le proprietà da modificare |

### Caratteristiche chiave

- Gli aggiornamenti futuri della Card originale restano validi
- Vengono sostituite solo le parti esplicitamente modificate
- È possibile **rimuovere elementi** (es. una route) semplicemente **non restituendoli** nell’override

---

## Quando conviene sovrascrivere una Card

Casi d’uso tipici:

- Cambiare:
  - titolo
  - categoria
  - dimensione
- Sostituire il `widget component`
- Modificare le route:
  - aggiungere una `guard`
  - cambiare il `component`
  - aggiungere o modificare i `provider`

---

## Quando conviene sovrascrivere una SubCard

Casi d’uso tipici:

- Cambiare il titolo
- Sostituire il widget
- Modificare:
  - `default`
  - `expanded`
- Aggiungere o aggiornare provider

---

## Override durante l’upgrade / downgrade

Quando si utilizza la funzionalità di **downgrade** di  
`@rgi/portal-api/upgrade`, gli override vengono applicati automaticamente se:

- `provideCardOverride`
- `provideSubCardOverride`

sono inclusi:
- nello **stesso NgModule**
- oppure negli **application providers** del modulo legacy

### Customizer

Durante il downgrade è possibile usare anche un **customizer**, che viene applicato:
- **dopo** tutti gli override
- per effettuare ulteriori modifiche specifiche

---

## Note per i team R&D

Per i team **R&D** l’impatto è minimo:

- non è richiesto alcun supporto aggiuntivo
- è necessaria solo:
  - la conversione a `@rgi/portal-api`
  - l’uso delle downgrade API

Tuttavia, conoscere questa funzionalità è **fondamentale** quando si supportano progetti di estensione (**ext**, 2025.4).

---

## Documentazione

La documentazione ufficiale sarà integrata nella **developer guide** dei progetti.  
Nel frattempo, è possibile fare riferimento alla documentazione interna (con esempi):

👉  
https://git.ad.rgigroup.com/architecture/frontend/portal/rgi-portal-api/-/blob/1.x/docs/extension.md?ref_type=heads