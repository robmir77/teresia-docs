# Teresia — Master Plan

## Metodo

Specifiche prima del codice. Sviluppo per verticali funzionali complete, coordinando backend e mobile. CI automatica durante il lavoro; test manuali e su dispositivo consolidati nella campagna finale. Il Testbook viene aggiornato progressivamente. Nessuna percentuale viene aumentata senza evidenze.

## Fasi

| ID | Fase | Contenuto | Stato |
|---|---|---|---|
| TER-00 | Bootstrap documentale | Visione, PRD, architettura, piano, Testbook, decisioni | In corso |
| TER-01 | Discovery fonti e mercato | Mappatura insegne, fonti dati, licenze e copertura del pilot Milano e hinterland | In corso |
| TER-02 | Specifiche di dominio e UX | Flusso map-first ricerca prodotto → mappa prezzi → scheda negozio/dettaglio, wireframe, modello dati e regole di confronto live | In corso |
| TER-03 | Fondazioni tecniche | Setup Expo/Quarkus, CI, configurazioni, PostgreSQL/PostGIS, API catalogo e osservabilità | In corso — Render LIVE, connessione Neon e Flyway V1 verificate; backup/retention e osservabilità da completare |
| TER-04 | Verticale punti vendita | Catalogo verificato retailer/store, ricerca geografica, dettaglio, geocoding e immagini autorizzate | In corso |
| TER-05 | Verticale offerte live | Adapter autorizzati, interrogazione real time, normalizzazione transitoria, ricerca e filtri; nessun catalogo locale di offerte | Da avviare |
| TER-06 | Preferiti e personalizzazione | Account se necessario, preferiti, impostazioni e privacy; riferimenti alle offerte senza snapshot | Da avviare |
| TER-07 | Qualità e amministrazione | Monitor fonti, latenza, disponibilità, copertura, segnalazioni e riconciliazione tecnica | Da avviare |
| TER-08 | Comparatore prezzi | Confronto live sulla mappa per prodotto equivalente, prezzo unitario, distanza e condizioni | Parte integrante MVP |
| TER-09 | Qualità integrata | Testbook completo, sicurezza, performance, accessibilità, E2E e device | Da avviare |
| TER-10 | Pilot e rilascio | Pilot geografico, monitoraggio, criteri di uscita e promozione | Da avviare |

## Gate di avanzamento

- G0 — Specifiche: requisiti e questioni bloccanti approvati.
- G1 — Fonti: fonti autorizzate per interrogazione live e copertura minima del pilot documentate.
- G2 — Contratti: modello dati persistente/transitorio e API approvati.
- G3 — CI: build e test automatici backend/mobile verdi.
- G4 — Runtime: deploy di validazione, health check e log verificati.
- G5 — E2E: flussi reali superati e registrati nel Testbook.
- G6 — Release: sicurezza, privacy, licenze, backup e supporto verificati.

## Regole di gestione

- Repository docs: documentazione canonica.
- Repository backend e mobile: implementazione e test specifici.
- Branch di lavoro iniziale: `main` in tutti e tre i repository; non creare branch aggiuntivi senza una ragione concordata.
- Ogni tranche aggiorna Development Log, Project Status, piano e Testbook.
- I test manuali non interrompono ogni tranche; i controlli automatici e la CI restano parte del ciclo.
- Nessun ambiente o dato di produzione viene creato o modificato senza una decisione esplicita.
- Le percentuali saranno calcolate per deliverable verificati, non per codice scritto.

## Tranche attiva — TER-03 / TER-04

1. Formalizzare PostgreSQL + PostGIS come motore dati geografico; Neon selezionato e istanza dedicata creata.
2. Definire schema relazionale retailer/store, provenienza coordinate, verifica indirizzo e diritti immagine.
3. Implementare migrazioni versionate, repository e API nearby/detail con query geospaziale e test automatici.
4. Definire la pipeline di caricamento catalogo da fonti autorizzate o inserimento verificato; nessun seed inventato e nessuno scraping.
5. Qualificare provider di geocoding e routing, separando geocoding (coordinate) da routing (percorso/ETA).
6. Completato collegamento Render → Neon: DB_PASSWORD configurata, servizio LIVE, connessione PostgreSQL e migrazione Flyway V1 verificate dai log. Restano backup/retention, limiti di spesa e monitoraggio.

## Prossima tranche

1. Eseguire smoke test HTTP runtime su `/q/health`, `/api/v1/stores/nearby` e `/api/v1/stores/{storeId}`; verificare risposte 200/400/404 e registrare gli esiti nel Testbook. Il catalogo è ancora vuoto: una nearby valida deve restituire `items: []`.
2. Flusso mobile di consultazione dei punti vendita vicini implementato su main (commit 949953a): completare CI, test su device e smoke test HTTP; mantenere chiara la distinzione tra distanza lineare e percorso stradale.
3. Provider shortlist documentata in MAP_PROVIDER_EVALUATION.md: Geoapify candidato prioritario per prova controllata di geocoding/routing; mantenere il rendering mappa attuale. Validare licenza, attribution, copertura Milano, accuratezza, quote e costi prima di adottarlo.
4. Completare la matrice fonte × insegna × copertura × freschezza × diritti × modalità di interrogazione per il pilot Milano e hinterland; G1 resta bloccante per le offerte live.
5. Configurare backup/retention, limiti di spesa e monitoraggio; completare il gate operativo prima del pilot.

La definizione UX e del modello concettuale può avanzare in parallelo alla qualificazione delle fonti. Non implementare crawler, interrogazioni automatizzate o adapter verso fonti non autorizzate prima del gate G1.
