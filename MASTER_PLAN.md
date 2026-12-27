# Teresia — Master Plan

## Metodo

Specifiche prima del codice. Sviluppo per verticali funzionali complete, coordinando backend e mobile. CI automatica durante il lavoro; test manuali e su dispositivo consolidati nella campagna finale. Il Testbook viene aggiornato progressivamente. Nessuna percentuale viene aumentata senza evidenze.

## Fasi

| ID | Fase | Contenuto | Stato |
|---|---|---|---|
| TER-00 | Bootstrap documentale | Visione, PRD, architettura, piano, Testbook, decisioni | In corso |
| TER-01 | Discovery fonti e mercato | Mappatura insegne, fonti dati, licenze e copertura del pilot Milano e hinterland | In corso |
| TER-02 | Specifiche di dominio e UX | Flusso map-first ricerca prodotto → mappa prezzi → scheda negozio/dettaglio, wireframe, modello dati e regole di confronto live | In corso |
| TER-03 | Fondazioni tecniche | Setup Expo/Quarkus, CI, configurazioni, PostgreSQL/PostGIS, API catalogo e osservabilità | In corso — Neon creato, Render creato; deploy da verificare |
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
6. Completare il collegamento Render → Neon: impostare segreto DB, verificare deploy e health check; documentare backup e limiti di spesa.

## Prossima tranche

1. Integrare nel prototipo distanza GPS/centro mappa, ordinamento prezzo/distanza e miniatura punto vendita; validare UX_FLOWS.md e DATA_DICTIONARY.md.
2. Completare la matrice fonte × insegna × copertura × freschezza × diritti × modalità di interrogazione per il pilot Milano e hinterland.
3. Selezionare provider cartografico/geocoding/routing e database per metadati e query geografiche, valutando costi e limiti.
4. OpenAPI preliminare per ricerca live su mappa e punti vendita vicini pubblicata; completare validazione schema/error model e decisione su geocoding.
5. Avviare il bootstrap tecnico backend/mobile e CI su main, senza integrare fonti commerciali finché G1 non è superato.

La definizione UX e del modello concettuale può avanzare in parallelo alla qualificazione delle fonti. Non implementare crawler, interrogazioni automatizzate o adapter verso fonti non autorizzate prima del gate G1.
