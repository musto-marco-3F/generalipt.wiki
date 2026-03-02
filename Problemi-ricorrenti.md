# Errore: Provider not found / file mappato aperto

## Causa
Processo Java rimasto attivo o file Maven bloccato.

## Soluzione rapida

```bat
taskkill /IM java.exe /F
del /s /q C:\Users\rmaiese\.m2\repository\*.lastUpdated