# Setup Ambiente – Guida Wiki

**Prima di iniziare la configurazione, è necessario scaricare tutti i file e i manuali dai seguenti link del progetto:**

- [Guide](https://github.com/musto-marco-3F/generalipt/tree/main/guide)
- [Strumenti essenziali](https://github.com/musto-marco-3F/generalipt/tree/main/strumenti%20essenziali)

**Questi contengono tutto il materiale necessario per completare correttamente l’installazione e la preparazione dell’ambiente.**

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
   - Selezionare SOLO i permessi Read & Write di ogni sezione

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

---


## 6. Login ACR

Per poter utilizzare **pt-insurance**, è necessario seguire questi passaggi:

1. **Avviare Docker** sul proprio computer.

2. **Scaricare la cartella `acr-login`** presente nel progetto:
   - [Link alla cartella `acr-login`](https://github.com/musto-marco-3F/generalipt/tree/main/acr-login)
   - Copiare la cartella scaricata nella path seguente:
     ```
     C:\RGI\generali\pt\
     ```

3. **Accedere alla cartella `acr-login`(percorso C:\RGI\generali\pt\acr-login)** e aprire la Bash.

4. **Effettuare il login** con il comando:
   ```bash
   az login
   ```
   - Se è il **primo accesso**, selezionare **"account aziendale o dell'istituto d'istruzione"**.
   - Inserire le credenziali aziendali che **iniziano con `a-e3...`** e salvarle.

5. **Selezionare la Subscription UAT**:
   - La subscription si riconosce perché contiene la scritta **uat** nel nome.
   - Di solito si trova in **quarta posizione** nell’elenco delle subscription.

6. **Lanciare il comando per il login ACR**:
   ```bash
   ./acr-login.bat
   ```

---


## 7. Configurazione npm per iiab-pt-portal

Per poter lavorare correttamente con **iiab-pt-portal**, è necessario seguire questi passaggi:

1. **Scaricare il file `.npmrc`** dal repository GitHub:  
   
    [Link al file `.npmrc`](https://github.com/musto-marco-3F/generalipt/tree/main/iiab-pt-portal)

2. **Inserire il file `.npmrc`** nella cartella del progetto corrispondente:  
   ```
   C:\RGI\generali\pt\iiab-pt-portal\passportal-client\src\main\angular
   ```

3. **Accedere alla cartella** in cui è stato inserito `.npmrc` e lanciare il comando per autenticarsi ai registry npm privati di Azure DevOps:
   ```bash
   npx vsts-npm-auth -F -C .npmrc
   ```