# Teresia

**Trova il prodotto. Confronta i prezzi sulla mappa.**

Teresia è un navigatore dei prezzi della spesa: cerchi un prodotto e visualizzi su una mappa i supermercati vicini con i prezzi live disponibili, per individuare i punti vendita più convenienti.

L'idea nasce da Teresa. Il primo mercato di riferimento è l'Italia.

## Repository

- [teresia-docs](https://github.com/robmir77/teresia-docs): specifiche, architettura, piano, decisioni e Testbook.
- [teresia-backend](https://github.com/robmir77/teresia-backend): API e servizi backend Quarkus.
- [teresia-mobile](https://github.com/robmir77/teresia-mobile): applicazione mobile Expo / React Native.

## Documentazione canonica

- [Visione e obiettivi](PRODUCT_VISION.md)
- [Requisiti di prodotto](PRODUCT_REQUIREMENTS.md)
- [Architettura](ARCHITECTURE.md)
- [Piano master](MASTER_PLAN.md)
- [Stato progetto](PROJECT_STATUS.md)
- [Testbook](TESTBOOK.md)
- [Registro decisioni](DECISIONS.md)
- [Registro sviluppo](DEVELOPMENT_LOG.md)
- [Discovery fonti — Pilot Milano](SOURCE_DISCOVERY_MILANO.md)
- [Qualificazione fonti e partnership](SOURCE_PARTNER_QUALIFICATION.md)
- [Flussi UX map-first](UX_FLOWS.md)
- [Dizionario dati](DATA_DICTIONARY.md)
- [Specifiche catalogo punti vendita](STORE_CATALOG_SPEC.md)
- [Contratto API preliminare OpenAPI](openapi/teresia-v1.yaml)
- [ADR-011 — Fondazioni e mappa](DECISIONS.md#adr-011--fondazioni-mobile-e-backend-per-il-primo-prototipo)
- [ADR-012 — Catalogo geografico PostGIS](DECISIONS.md#adr-012--modello-geografico-del-catalogo-punti-vendita)

## Principi di lavoro

1. Specifiche e decisioni prima dell'implementazione.
2. Backend Quarkus e mobile Expo, con contratti API documentati.
3. Un'unica linea di sviluppo integrata: usare `main` nei tre repository, senza creare branch aggiuntivi salvo decisione esplicita.
4. Implementazioni raggruppate per verticali funzionali end-to-end.
5. CI automatica durante lo sviluppo; campagna manuale e su dispositivo organizzata nel Testbook e concentrata nelle fasi di verifica.
6. Nessuna percentuale di completamento senza evidenze verificabili.
7. Nessuna pubblicazione in produzione prima del superamento dei gate di qualità, sicurezza e validazione.

## Stato iniziale

I tre repository sono stati creati e risultano inizialmente vuoti. Questa documentazione costituisce la baseline iniziale del prodotto; i punti non ancora decisi sono esplicitamente registrati come aperti.
