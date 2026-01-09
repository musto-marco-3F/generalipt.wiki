Come fare correttamente override dei provider per sovrascrivere e personalizzare card e subCard:
 
@rgi/portal Extension Api
Ciao a tutti,
 
sono stati rilasciati @rgi/portal-api 1.5.1 e @rgi/portal 1.13.1.
 
Questa release aggiunge una funzionalità importante per le estensioni progettuali, fornita da @rgi/portal-api.
 
 
 
Summary (AI)
@rgi/portal-api – Extension API
L’API di estensione fornita da @rgi/portal-api permette di sovrascrivere e personalizzare Card e SubCard già esistenti.
L’obiettivo è consentire modifiche mirate senza perdere la logica originale.
Come funziona
L’Extension API permette di modificare:
Proprietà delle Card (titolo, widget, dimensioni, ecc.)
Proprietà delle SubCard
Route, inclusi componenti, guard e provider
Si modifica solo ciò che serve, mentre tutto il resto viene ereditato dalla definizione originale.
Override di Card e SubCard
Le funzioni principali sono:
provideCardOverride() → per modificare una Card
provideSubCardOverride() → per modificare una SubCard
Entrambe richiedono:
sourceUniqueName: il nome univoco dell’elemento da sovrascrivere
override: una funzione che riceve la definizione originale e restituisce solo le proprietà da cambiare
Questo garantisce che:
gli aggiornamenti futuri della Card originale restano validi
solo le parti modificate vengono sostituite
si possono anche rimuovere elementi (es. route) semplicemente non restituendoli
Quando conviene sovrascrivere una Card
Esempi d’uso:
Cambiare titolo, categoria o dimensione
Sostituire il widget component
Modificare le route, ad esempio:
aggiungere guard
cambiare componenti
aggiungere provider
Quando conviene sovrascrivere una SubCard
Esempi d’uso:
Cambiare titolo
Sostituire il widget
Modificare default o expanded
Aggiungere o aggiornare provider
Override durante l’Upgrade
Quando si usa la funzionalità di downgrade di @rgi/portal-api/upgrade, gli override vengono applicati automaticamente se:
provideCardOverride e provideSubCardOverride sono inclusi nello stesso NgModule o negli application providers del modulo legacy.
Inoltre, durante il downgrade si può usare un customizer, che viene applicato dopo tutti gli override, per modifiche aggiuntive.
 
La documentazione sarà portata sulla developer guide dei progetti, ma per il momento potete fare riferimento alla doc interna dove trovate anche degli esempi:
https://git.ad.rgigroup.com/architecture/frontend/portal/rgi-portal-api/-/blob/1.x/docs/extension.md?ref_type=heads
 
Per i team r&d è relativo, in quanto non dovete fare nulla per supportarla, se non la conversione a @rgi/portal-api e le downgrade api.
Ma saperlo è sicuramente importante quando supportate i progetti nelle ext. (2025.4)