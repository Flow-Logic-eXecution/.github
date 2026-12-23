## Cosa cambia

<!-- Descrizione breve e motivazione. Collegare l'issue o l'ADR, se c'è, e le pull request negli altri repository (ADR-0019). -->

## Checklist di sicurezza

Spuntare solo ciò che vale; scrivere "n/a" accanto alle voci non pertinenti.
Le regole complete sono in [sviluppo-sicuro.md](https://github.com/Flow-Logic-eXecution/flx-docs/blob/main/docs/sviluppo-sicuro.md).

- [ ] Nessun segreto, password o dato reale nel codice, nei test o nei file di configurazione.
- [ ] Query solo con parametri; ordinamenti e filtri dinamici da un elenco di valori ammessi.
- [ ] DTO dedicati e validati per richieste e risposte; nessuna entità esposta.
- [ ] Ogni nuovo endpoint dichiara il permesso richiesto (ADR-0007).
- [ ] Dati di persone: filtro sull'ambito dentro la query e test "A non vede / non modifica B".
- [ ] Azioni rilevanti registrate nell'audit nella stessa transazione (ADR-0004).
- [ ] Log senza dati personali, cookie o chiavi (ADR-0005).
- [ ] Angular: nessun `innerHTML` con dati, nessun `bypassSecurityTrust*`, nessun dato personale nel browser.
- [ ] Nuove dipendenze motivate (manutenzione, diffusione, licenza) (ADR-0006).
- [ ] Se la modifica tocca sicurezza o dati: ADR e [threat model](https://github.com/Flow-Logic-eXecution/flx-docs/blob/main/docs/threat-model.md) aggiornati.

## Come è stato verificato

<!-- Test aggiunti o eseguiti, prove manuali. -->
