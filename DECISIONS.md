# Teresia — Decision Log

Le decisioni vengono registrate con ID, stato, contesto, alternative, scelta e conseguenze. Una proposta non è una decisione approvata finché lo stato non viene aggiornato.

## ADR-001 — Repository separati per documentazione, backend e mobile

- Stato: Accettata
- Contesto: il progetto richiede specifiche centrali e cicli di rilascio distinti per client e server.
- Decisione: usare tre repository: `teresia-docs`, `teresia-backend`, `teresia-mobile`.
- Conseguenze: la documentazione di prodotto e progetto vive in docs; ogni repository applicativo mantiene codice e test specifici.

## ADR-002 — Stack applicativo Expo + Quarkus

- Stato: Accettata
- Contesto: lo stack scelto per Teresia è lo stesso già adottato nel progetto MVPiQ.
- Decisione: Expo / React Native per mobile e Quarkus per backend.
- Conseguenze: contratti API e DTO devono essere documentati e verificati tra i repository.

## ADR-003 — Sviluppo iniziale su main senza branch aggiuntivi

- Stato: Accettata
- Contesto: mantenere semplice la gestione di tre repository e non disperdere il lavoro.
- Decisione: usare `main` come linea integrata iniziale in tutti e tre i repository; non creare branch aggiuntivi salvo necessità esplicita.
- Conseguenze: commit piccoli e descrittivi, CI attiva e coordinamento delle modifiche cross-repository.

## ADR-004 — Documentazione come baseline prima dell'implementazione

- Stato: Accettata
- Contesto: evitare di costruire funzionalità prima di aver chiarito obiettivi, requisiti, dati e flussi.
- Decisione: completare e validare Vision, PRD, architettura, piano, decision log e Testbook prima del bootstrap funzionale.
- Conseguenze: le questioni aperte che possono cambiare il modello dati o la legalità delle fonti diventano gate.

## ADR-005 — Fonti dati promozionali: nessuna acquisizione non verificata

- Stato: Accettata
- Contesto: volantini, immagini, cataloghi e prezzi possono essere soggetti a condizioni d'uso e diritti.
- Decisione: non avviare scraping, copia o redistribuzione sistematica finché fonte, autorizzazioni e condizioni non sono state verificate.
- Conseguenze: la discovery delle fonti precede l'implementazione della pipeline di ingestion.

## ADR-006 — Database, hosting, mappe e geocoding

- Stato: Aperta
- Contesto: la scelta influenza costi, query geografiche, deploy e manutenzione.
- Alternative: da valutare sulla base di requisiti, disponibilità e costi.
- Decisione: non fissare un provider prima della fase di fondazioni tecniche.


## ADR-007 — Area geografica del primo pilot

- Stato: Accettata
- Contesto: la discovery delle fonti e la validazione del prodotto richiedono un territorio concreto.
- Decisione: il primo pilot di Teresia sarà focalizzato su Milano e hinterland.
- Conseguenze: la discovery dovrà definire i comuni inclusi e misurare la copertura reale per insegna, punto vendita e fonte. La scelta dell'area non implica che i dati siano già disponibili o che tutte le catene siano coperte.
