# Teresia — Testbook

## Regole

Il Testbook è il registro unico dei test di progetto. Ogni caso contiene ID, prerequisiti, procedura, risultato atteso, esito, evidenze e versione/commit.

Gli esiti ammessi sono:
- Da eseguire
- Superato
- Fallito
- Bloccato
- Da ripetere

I test automatici e la CI vengono eseguiti durante lo sviluppo. La campagna manuale, mobile e end-to-end viene organizzata per tranche integrate e consolidata prima del pilot. Non segnare un test come superato senza evidenza.

## Convenzione ID

- DOC: documentazione e requisiti
- API: backend/API
- MOB: mobile
- E2E: end-to-end
- DAT: fonti, ingestion e qualità dati
- SEC: sicurezza e privacy
- OPS: ambienti, delivery e osservabilità

## Casi iniziali

| ID | Area | Prerequisiti | Procedura | Risultato atteso | Esito | Evidenza / commit |
|---|---|---|---|---|---|---|
| DOC-001 | Documentazione | Repository docs accessibile | Verificare presenza README, Vision, PRD, Architettura, Piano e Status | Documenti canonici presenti e collegati | Da eseguire | — |
| DOC-002 | Requisiti | PRD disponibile | Verificare che i requisiti MVP siano identificati e le questioni aperte esplicite | Nessun requisito ambiguo viene trattato come approvato | Da eseguire | — |
| DAT-001 | Fonti | Candidati fonte identificati e checklist di qualificazione disponibile | Verificare titolarità, licenza, diritti downstream, copertura, schema dati, freschezza, condizioni e metodo di accesso per Milano e hinterland | Fonte approvata prima dell'acquisizione/redistribuzione; copertura geografica documentata | Bloccato | Gate G1 |
| API-001 | API | Contratti API approvati | Eseguire test schema, validazione, paginazione ed errori | Risposte coerenti con il contratto | Da eseguire | — |
| API-002 | Geografia | Dataset punti vendita di test per Milano e hinterland | Cercare entro raggio e verificare distanze/coordinate | Risultati entro il perimetro richiesto; comuni coperti dichiarati | Da eseguire | — |
| DAT-002 | Offerte | Dataset autorizzato | Verificare validità, fonte, duplicati e applicabilità geografica | Nessuna offerta scaduta mostrata come attiva | Da eseguire | — |
| DAT-003 | Prezzi | Prodotti con quantità/unità note | Verificare normalizzazione e prezzo unitario | Calcoli corretti; casi ambigui non confrontati | Da eseguire | — |\n| DAT-004 | Applicabilità promozioni | Campione di offerte con condizioni carta, limiti territoriali e negozi esclusi | Verificare regole di applicabilità e condizioni per ogni offerta | Le offerte sono mostrate solo nel perimetro corretto e con condizioni obbligatorie visibili | Da eseguire | — |
| MOB-001 | Mobile | Build installabile | Testare GPS con permesso concesso e negato | Ricerca disponibile anche con località manuale | Da eseguire | — |
| MOB-002 | Mobile | API di ricerca disponibili | Cercare offerte, applicare filtri e aprire dettaglio | UI coerente, stati loading/error/empty gestiti | Da eseguire | — |
| E2E-001 | E2E | Backend e mobile su ambiente validation; dati pilot autorizzati | Selezionare una zona di Milano/hinterland, trovare negozi, cercare un'offerta e aprirne il dettaglio | Flusso completo con dati e fonte coerenti nell'area del pilot | Da eseguire | — |
| SEC-001 | Sicurezza | Ambiente di test | Verificare segreti, autorizzazioni, rate limiting e log | Nessun segreto o dato personale esposto | Da eseguire | — |
| OPS-001 | Operatività | Deploy validation | Verificare health check, log, metriche e recovery | Servizi osservabili e recuperabili | Da eseguire | — |

## Registro esecuzioni

| Data | Test ID | Esito | Versione / commit | Evidenza | Note |
|---|---|---|---|---|---|
| — | — | — | — | — | Nessuna esecuzione registrata |

## Gate di chiusura

Il pilot non può essere dichiarato pronto se i casi bloccanti relativi a fonti e diritti, accuratezza dei prezzi, privacy, sicurezza, flussi mobile e affidabilità operativa non sono superati o formalmente risolti.
