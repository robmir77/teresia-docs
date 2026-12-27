# Teresia — Project Status

- Data baseline: 2026-12-27
- Tranche attiva: TER-03 / TER-04 — fondazioni e catalogo punti vendita
- Prodotto: Teresia
- Mercato iniziale: Italia
- Pilot geografico scelto: Milano e hinterland
- Stack previsto: Expo / React Native + Quarkus
- Repository: teresia-docs, teresia-backend, teresia-mobile
- Branch iniziale: main in tutti i repository
- Strategia offerte: interrogazione live, nessuna persistenza locale di offerte/prezzi promozionali (ADR-008)
- Funzione principale: ricerca prodotto e mappa dei supermercati con prezzi live, confronto per convenienza e distanza (ADR-009)

## Stato generale

<!-- Percentuali volutamente non assegnate: non esistono ancora deliverable implementati e verificati. -->

| Area | Stato | Avanzamento |
|---|---|---:|
| Repository GitHub | Tre repository su main; documentazione canonica e primi scaffold applicativi pubblicati | 100% |
| Documentazione baseline | Prima stesura pubblicata; aggiornata la decisione sulle offerte live | In corso |
| Requisiti prodotto e API | PRD, flussi, dizionario dati e OpenAPI catalogo estesa; validazione tooling e allineamento implementazione ancora necessari | In corso |
| Fonti dati e diritti | Dieci piste mappate; modalità di accesso live, operatori locali e diritti ancora da verificare | 0% |
| UX e flussi map-first | Flussi primari e stati UX documentati in UX_FLOWS.md; prototipo e validazione ancora da fare | In corso |
| Backend Quarkus | Catalogo PostGIS, migrazione Flyway e repository aggiunti; API esistente collegata al catalogo; CI backend run 52182018520 superata: migrazione PostGIS/Flyway, API nearby/detail, filtri insegna e gate fonti verificati | In corso |
| Mobile Expo | Scaffold Expo SDK 58 su main; mappa, ricerca, posizione e chiamata API implementate; build non ancora eseguita | In corso |
| CI/CD e ambienti | Backend Maven verify superato; mobile TypeScript, Expo Doctor, export Android e audit dipendenze superati su main; build nativa e deploy non ancora eseguiti | In corso |
| Testbook | Test per freschezza live e non persistenza aggiunti; non eseguiti | In corso |

## Fatti verificati

- I tre repository GitHub sono stati creati.
- La metadata API GitHub li ha restituiti con branch predefinito `main`.
- Al momento della verifica iniziale risultavano vuoti.
- È stata pubblicata la baseline documentale in questo repository.
- La ricognizione web ha individuato dieci piste ufficiali/di marchio (Esselunga, Carrefour, Lidl, MD, ALDI, Conad, Eurospin, PAM, Tigros e Coop); per alcune sono state verificate schede di negozi milanesi e operatori di cooperative Conad. Non è stata verificata alcuna licenza di riuso o interrogazione automatizzata.
- Pubblicata la checklist SOURCE_PARTNER_QUALIFICATION.md per la valutazione documentale, tecnica, commerciale e legale delle fonti.
- Approvata ADR-008: offerte e prezzi promozionali non vengono archiviati da Teresia; il backend dovrà interrogare fonti autorizzate al momento della richiesta. È una decisione documentale, non una funzionalità già implementata o verificata.
- Definita ADR-009: la funzione primaria è ricerca prodotto con risultati su mappa, marker prezzo per punto vendita e confronto per prezzo/distanza. La UX è map-first; non è ancora implementata.

- Creati UX_FLOWS.md e DATA_DICTIONARY.md: flusso principale map-first e modello persistente/transitorio formalizzati a livello concettuale; non sono ancora implementati.
- Pubblicato openapi/teresia-v1.yaml con contratto preliminare per ricerca live su mappa e punti vendita vicini; non ancora validato con tooling OpenAPI.
- Creato lo scaffold backend Quarkus 3.40 LTS con endpoint fail-closed, health extension, test API e CI su main.
- Creato lo scaffold mobile Expo SDK 58 con mappa, ricerca prodotto, richiesta posizione su azione utente, marker prezzo da API e CI su main. Nessun prezzo demo o cache locale.
- Backend CI completata con esito success: compilazione e test automatici superati (run 52179537529). La prima esecuzione mobile si è fermata prima dell'installazione dipendenze per cache npm senza lockfile; workflow corretto. La seconda ha superato TypeScript ma Expo Doctor ha rilevato versioni non allineate; package.json aggiornato alle versioni SDK 58. La run 52179944514 ha superato TypeScript ed Expo Doctor.

## Fatti verificati — catalogo punti vendita

- Migrazione Flyway V1 applicata in CI su PostgreSQL 16 + PostGIS.
- Query geografica PostGIS con ST_DWithin/ST_Distance, ordinamento per distanza e filtro insegna.
- Le API espongono solo negozi attivi collegati a fonti abilitate e approvate.
- Test API-007/008/009/010/011/012 superati nella CI backend run 52182018520 (commit ec00aa3).
- Non sono stati inseriti dati reali: popolamento catalogo e verifica fonti/coordinate restano da fare.

## Decisioni tecniche della tranche

- PostgreSQL + PostGIS adottati come modello DB per anagrafiche e query geografiche (ADR-012); provider gestito non ancora selezionato.
- Nessun catalogo di negozi reali viene caricato senza fonte e coordinate verificabili. Nessun dato di esempio deve essere confuso con dati di produzione.
- Geocoding e routing restano decisioni separate: il primo attribuisce coordinate a un indirizzo, il secondo calcola percorso e tempi.

## Rischi e blocchi

1. Disponibilità di API/feed interrogabili live e diritti di utilizzo/redistribuzione.
2. Copertura dei punti vendita e granularità geografica delle offerte.
3. Rate limit, latenza, disponibilità e costi dei provider.
4. Qualità della normalizzazione di prodotti e confezioni.
5. Freschezza effettiva: Teresia può verificare la fonte al momento della richiesta, ma non può rendere più frequente l'aggiornamento del retailer.

## Prossime attività

1. Implementare schema PostgreSQL/PostGIS e migrazioni versionate.
2. Implementare API `/stores/nearby` e `/stores/{storeId}` con validazione, provenienza e query entro raggio.
3. Scegliere provider gestito Postgres, verificando regione, estensioni, backup, costi e connettività backend.
4. Definire pipeline di caricamento del catalogo senza scraping non autorizzato.

1. Validare il PRD e le priorità dell'MVP.
2. Identificare fonti ufficiali/partner che consentano interrogazione live e verificare le condizioni d'uso.
3. Definire comuni, insegne e copertura effettiva del pilot Milano e hinterland.
4. Validare flussi UX, modello dati e OpenAPI; definire provider mappa/geocoding/routing e database metadati.
5. Avviare bootstrap backend/mobile e CI su main; integrazioni commerciali subordinate a G1.
