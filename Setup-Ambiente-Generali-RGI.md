# Setup Ambiente – Guida Wiki

## 1. Installazioni preliminari
- Node.js: `v14.21.3`
- JDK: `17`
- Maven: `3.9.6`

---

## 2. Configurazione credenziali RGI
1. Scaricare FortiClient e configurare il Remote Access.
2. Dopo la connessione, si riceverà un'email per installare l'app sul cellulare.
3. Configurare Zero Trust Telemetry.

---

## 3. Configurazione credenziali generali
1. Scaricare Citrix Workspace.
2. Configurarlo secondo le istruzioni aziendali.
3. Disabilitare il proxy quando ci si collega tramite Citrix.

---

## 4. Credenziali amministratore (accesso progetti)
1. Accedere al repository Azure DevOps:  
   https://dev.azure.com/GeneraliInsuranceInABox/iiab-pt/_git/iiab-pt-insurance

2. Generare un nuovo token personale da:  
   https://dev.azure.com/GeneraliInsuranceInABox/_usersSettings/tokens

   - Cliccare su New Token  
   - Impostare validità annuale  
   - Selezionare tutti i permessi Read & Write

---

## 5. Configurazione Maven
1. Nella cartella `.m2`, inserire il file `settings-azure.xml`.
2. All'interno del tag `<password>`, incollare il token generato precedentemente.

### Esempio file settings-azure.xml
```xml
<settings>
  <servers>
    <server>
      <id>azure-artifacts</id>
      <username>azure</username>
      <password>TUO_TOKEN_PERSONALE_QUI</password>
    </server>
  </servers>
</settings>
```