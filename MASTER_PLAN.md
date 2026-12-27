# Teresia — Master Plan

## Metodo

Specifiche prima del codice. Sviluppo per verticali funzionali complete, coordinando backend e mobile. CI automatica durante il lavoro; test manuali e su dispositivo consolidati nella campagna finale. Il Testbook viene aggiornato progressivamente. Nessuna percentuale viene aumentata senza evidenze.

## Fasi

| ID | Fase | Contenuto | Stato |
|---|---|---|---|
| TER-00 | Bootstrap documentale | Visione, PRD, architettura, piano, Testbook, decisioni | In corso |
| TER-01 | Discovery fonti e mercato | Mappatura insegne, fonti dati, licenze e copertura del pilot Milano e hinterland | In corso |
| TER-02 | Specifiche di dominio e UX | Flussi, wireframe, modello dati, tassonomia, regole prezzo/offerta | Da avviare |
| TER-03 | Fondazioni tecniche | Setup Expo/Quarkus, CI, configurazioni, database, API contract, osservabilità | Da avviare |
| TER-04 | Verticale punti vendita | Ricerca località, geocoding, punti vendita vicini e dettaglio | Da avviare |
| TER-05 | Verticale offerte | Ingestion autorizzata, normalizzazione, catalogo offerte, ricerca e filtri | Da avviare |
| TER-06 | Preferiti e personalizzazione | Account se necessario, preferiti, impostazioni e privacy | Da avviare |
| TER-07 | Qualità e amministrazione | Monitor fonti/importazioni, segnalazioni, riconciliazione | Da avviare |
| TER-08 | Comparatore prezzi | Identità prodotto, formati, unità e confronto tra negozi | Evoluzione |
| TER-09 | Qualità integrata | Testbook completo, sicurezza, performance, accessibilità, E2E e device | Da avviare |
| TER-10 | Pilot e rilascio | Pilot geografico, monitoraggio, criteri di uscita e promozione | Da avviare |

## Gate di avanzamento

- G0 — Specifiche: requisiti e questioni bloccanti approvati.
- G1 — Fonti: fonti autorizzate e copertura minima del pilot documentate.
- G2 — Contratti: modello dati e API approvati.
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

## Prossima tranche

1. Mappare insegne e punti vendita nell'area metropolitana di Milano e comuni limitrofi, distinguendo copertura verificata da ipotesi.
2. Individuare fonti ufficiali/partner e verificare condizioni d'uso, licenze e modalità di accesso.
3. Costruire una matrice fonte × insegna × copertura × freschezza × diritti.
4. Solo dopo G1, definire il perimetro MVP e dettagliare UX, modello dati e API.

Non implementare crawler o importatori prima del gate G1.
