# Teresia — Master Plan

## Metodo

Specifiche prima del codice. Sviluppo per verticali funzionali complete, coordinando backend e mobile. CI automatica durante il lavoro; test manuali e su dispositivo consolidati nella campagna finale. Il Testbook viene aggiornato progressivamente. Le percentuali sono stime di completamento dei deliverable della fase, basate su evidenze verificabili: documenti approvati, codice su main, CI, deploy e test registrati. Una fase non è completa finché non sono superati i suoi gate; le percentuali vengono riviste a ogni tranche.

## Fasi

| ID | Fase | Contenuto | Avanzamento | Stato / evidenza sintetica |
|---|---|---|---:|---|
| TER-00 | Bootstrap documentale | Visione, PRD, architettura, piano, Testbook, decisioni | **100%** | Completata: baseline e documenti canonici pubblicati su main |
| TER-01 | Discovery fonti e mercato | Mappatura insegne, fonti dati, licenze e copertura del pilot Milano e hinterland | **25%** | Dieci piste mappate; dataset open data comunale Milano DS49 qualificato CC BY 4.0 per esercizi di vicinato; nessun feed, licenza o diritto d'interrogazione live ancora qualificato; G1 bloccante |
| TER-02 | Specifiche di dominio e UX | Flusso map-first, modello dati, API e regole confronto live | **75%** | Flussi UX, dizionario dati e OpenAPI preliminare pubblicati; allineamento completo e validazione tooling ancora aperti |
| TER-03 | Fondazioni tecniche | Expo/Quarkus, CI, PostgreSQL/PostGIS, API catalogo, runtime e osservabilità | **85%** | CI backend/mobile verde, Neon/PostGIS operativo, Render LIVE e Flyway V1 verificata; backup, monitoraggio e smoke test HTTP da completare |
| TER-04 | Verticale punti vendita | Catalogo verificato retailer/store, ricerca geografica, dettaglio, geocoding e immagini autorizzate | **60%** | DS49 acquisito; 8.004 candidati in staging e 4 Carrefour Express verificati/attivi nel catalogo PostGIS; copertura restante, verifica HTTP/mobile e attribuzione UI ancora aperte |
| TER-05 | Teresia Price Engine | Connettori proprietari per retailer, product matching, normalizzazione, provenienza, applicabilità geografica e ricerca live | **12%** | Contratto adapter/orchestratore, matcher GTIN, catalogo prodotti e registro diritti granulari con enforcement DB-backed prima dell'adapter; CI 47/47 sul commit 01845e5; migrazioni V4–V6 su Render Validation ancora da verificare; nessun connettore prezzi autorizzato, G1 ancora bloccante |
| TER-06 | Preferiti e personalizzazione | Preferiti, impostazioni e privacy; eventuale account Fase 2 | **0%** | Non avviata; registrazione esclusa dalla Fase 1 |
| TER-07 | Qualità e amministrazione | Monitor fonti, latenza, disponibilità, copertura, segnalazioni e riconciliazione | **0%** | Non avviata |
| TER-08 | Comparatore prezzi | Confronto live sulla mappa per prodotto equivalente, prezzo unitario, distanza e condizioni | **10%** | Fondazioni di normalizzazione e proiezione prezzo unitario, UI mobile e ordinamento omogeneo implementati e CI verificata; confronto live subordinato a TER-05/G1 |
| TER-09 | Qualità integrata | Testbook completo, sicurezza, performance, accessibilità, E2E e device | **20%** | CI e test automatici iniziali verdi; campagna E2E, sicurezza e device non eseguita |
| TER-10 | Pilot e rilascio | Pilot geografico, monitoraggio, criteri di uscita e promozione | **0%** | Non avviata; nessun rilascio pilot autorizzato |

**Avanzamento complessivo indicativo: 38%** (media semplice delle dieci fasi TER-00…TER-07, TER-09 e TER-10; TER-08 è una fase trasversale e non viene conteggiata due volte). Il dato misura il completamento del piano, non la percentuale di funzionalità già utilizzabili dagli utenti.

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

**Avanzamento tranche: TER-03 85% · TER-04 60%.**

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


## Identità visiva e UX applicativa — nuova attività

- Direzione visiva approvata: stile fresco e giocoso, con icona Teresia basata su carrello della spesa e pin geografico; palette di riferimento blu navy, verde, arancione e bianco.
- La schermata di caricamento coordinata è approvata come concept iniziale.
- Prossimo deliverable di design: definire un design system completo e coerente per tutte le schermate (colori semantici, tipografia, spaziature, raggi, elevazioni, componenti, stati, mappe, liste, schede, modali e accessibilità).
- Solo dopo l'approvazione del design system: esportare gli asset finali separati per Android/iOS e integrare icona, adaptive icon e splash screen in Expo.
- La decisione visiva non modifica le percentuali di avanzamento finché design system e asset tecnici non sono completati e verificati.


## Design system e identità visiva — tranche attiva

- Riferimento canonico: `VISUAL_IDENTITY.md`.
- Avanzamento visuale: **40%**. Direzione creativa approvata; palette, scala tipografica, spaziatura, raggi e regole UX documentati; token condivisi creati nel mobile e prima schermata map-first aggiornata. CI mobile superata (run 52185738724); revisione su device ancora da eseguire.
- Prossimi deliverable: componenti condivisi, accessibilità/safe area, asset separati icona e splash, integrazione Expo, restyling delle schermate e test device.
- L'avanzamento complessivo Teresia resta **35%**: questa tranche non chiude una fase di prodotto e non modifica il calcolo della baseline.


### Tranche UI condivisa — 28 dicembre 2026

- Componenti base creati in `teresia-mobile/src/components/ui.tsx`: `ActionButton`, `BrandMark`, `StatusTag`.
- Schermata map-first aggiornata per usare i componenti condivisi nei pulsanti Cerca/Negozi, marchio e badge stato.
- Accessibilità di base aggiunta ai pulsanti (ruolo, etichetta, stato disabled/busy).
- CI per i commit `3066f81` e `2c6e186` avviata/queued al momento dell'aggiornamento; non conteggiata come superata.
- Avanzamento visuale aggiornato al **50%**: token, specifica e primi componenti condivisi presenti; refactoring completo, device test e asset finali ancora aperti.


### Tranche UI condivisa — verifica CI e controlli di ordinamento (28 dicembre 2026)

- Verificata la Mobile CI run **52186039976**: job `verify` completato con esito `success`; TypeScript, Expo Doctor, export JavaScript Android e audit dipendenze produzione superati.
- Aggiunto `ChoiceChip` in `src/components/ui.tsx`: chip di selezione riutilizzabile con stato selezionato e semantica accessibile.
- La schermata principale usa ora il componente condiviso per l'ordinamento Prezzo/Distanza.
- Commit successivi: `e345eb9` (componente) e `db476f1` (integrazione App.tsx). La CI run **52186654519** superata sui commit della tranche; revisione UI e touch su device ancora aperta.
- Avanzamento visuale aggiornato al **55%** dopo l'integrazione dei chip condivisi e CI verde; progetto complessivo **35%**. Nessun incremento percentuale finché la tranche corrente non supera CI e revisione UI.
- Prossimo: completare componenti per schede negozio/risultato e stati loading/error/empty, poi controlli di accessibilità e asset tecnici launcher/splash.


- Verifica conclusiva tranche ChoiceChip: Mobile CI run **52186654519** completata con esito `success`; TypeScript, Expo Doctor, Android JavaScript export e audit dipendenze produzione superati.


### Tranche UI — schede risultati e feedback inline (28 dicembre 2026)

- Creati componenti condivisi `StoreResultCard` e `InlineStatus` in `src/components/ui.tsx`.
- Integrate le schede nel catalogo negozi e nella lista offerte; prezzo opzionale, distanza esplicita, immagine/fallback esistente e stato selezionato accessibile.
- Uniformati i feedback di caricamento e stato informativo/empty con `InlineStatus`.
- Commit mobile: `ca92b86`, `3ccfb0a`, `ee1ac09`. CI non ancora acquisita; nessun esito automatico o device test dichiarato.
- Percentuali restano design system **55%** e progetto complessivo **35%** finché la CI e la revisione visuale non sono verificate.


- Verifica CI della tranche schede: run **52186942862** ha rilevato un errore TypeScript nella nuova espressione di selezione catalogo (`selectedCatalogStore?.id`, stato inferito come `never`). Correzione applicata nel commit `d6eaf30` rimuovendo un flag di selezione non necessario nella lista catalogo (la scheda selezionata è già resa nel pannello dedicato). Esito CI del commit correttivo ancora da acquisire; gate resta aperto.

### Aggiornamento tranche UI — 28 dicembre 2026

- Mobile CI run **52187006410** sul commit correttivo `d6eaf30` completata con esito **success**.
- Step superati: installazione dipendenze, TypeScript, Expo Doctor, Android JavaScript export e audit dipendenze di produzione.
- Il gate CI della tranche `StoreResultCard` / `InlineStatus` è chiuso. La verifica manuale VIS-005 su Android/iOS resta aperta.
- Avanzamento invariato: design system **55%**, progetto complessivo **35%**.

### Sequenza operativa successiva

1. **Chiudere la tranche UI su device**: verificare schede, stati loading/empty/error, selezione, font scaling, touch target e safe area su Android e iOS; registrare VIS-003/004/005.
2. **Chiudere i controlli runtime**: eseguire smoke test HTTP su `/q/health`, `/api/v1/stores/nearby` (incluso risultato vuoto e input non valido) e `/api/v1/stores/{storeId}` (record inesistente); registrare OPS-007.
3. **Completare design system**: estendere componenti e stili alle schermate rimanenti, poi produrre asset separati launcher/adaptive icon/splash e verificare build native.
4. **Qualificare G1**: contattare/valutare provider e fonti ufficiali, completare matrice diritti/costi/copertura/freschezza/modalità live. Nessun adapter o scraping prima dell'autorizzazione.
5. **Solo dopo G1**: avviare TER-05 motore offerte live e collegare il comparatore; mantenere l'esperienza Fase 1 senza account.
6. **Preparare qualità operativa**: backup/retention, monitoraggio, limiti di spesa e test E2E; nessuna promozione in produzione prima di G6.

### Tranche sviluppo continuo — 28 dicembre 2026

**Vincolo operativo aggiornato:** i test manuali e la campagna integrata vengono consolidati alla fine della Fase 1. La CI automatica resta attiva sui commit, ma non si interrompe la sequenza di implementazione per attendere i test manuali.

- Mobile: barra di ricerca portata su layout verticale (campo a larghezza piena e azioni affiancate) per evitare compressione dei pulsanti sui dispositivi stretti.
- Mobile: pannello risultati reso scorrevole con altezza massima, mantenendo la mappa visibile e accessibile.
- Mobile: etichette e hint di accessibilità aggiunti ai controlli riutilizzabili e alle schede risultato.
- Backend: validazione ricerca offerte allineata al contratto OpenAPI: query 2–160 caratteri, coordinate/raggio finite e nei limiti, ordinamento ammesso, massimo 20 filtri retailer e limite 1–100.
- Ricerca offerte live resta fail-closed con HTTP 503 finché G1 non autorizza e configura fonti commerciali; nessun dato simulato.

**Test differiti:** VIS-003/004/005, OPS-007 e campagna E2E restano nel Testbook come Da eseguire a fine Fase 1. Nessuna percentuale viene aumentata senza evidenza di completamento.

**Sequenza di sviluppo successiva:** completare catalogo e dettaglio negozio lato mobile; completare contratto e gestione errori della ricerca; sviluppare l'architettura adapter provider-neutral senza abilitare fonti non autorizzate; proseguire la qualificazione G1 in parallelo; completare asset identità visiva e configurazione release candidate.

### Tranche catalogo mobile — 28 dicembre 2026

- Alla selezione di un negozio da marker, callout o lista, il mobile richiede `GET /api/v1/stores/{storeId}`.
- Il dettaglio mostra telefono e sito solo se restituiti dal backend; se la richiesta fallisce, la scheda riepilogativa resta utilizzabile.
- Le richieste dettaglio sono protette da un contatore di selezione: risposte tardive di un negozio precedente non sovrascrivono la selezione corrente.
- Nessun dato di contatto viene inventato e il dettaglio resta limitato ai campi realmente forniti dall'API.
- Test di navigazione/dettaglio e casi di risposta fuori ordine sono rinviati alla campagna finale di Fase 1.

### Filtri insegna nel catalogo — 28 dicembre 2026

- La schermata catalogo ricava le insegne effettivamente presenti nella risposta API e offre chip orizzontali per mostrare tutte le insegne o filtrare una singola insegna.
- Il filtro è applicato coerentemente sia ai marker della mappa sia alla lista, senza inventare categorie o opzioni non presenti nel catalogo.
- Il cambio filtro azzera la selezione/dettaglio precedente e invalida eventuali richieste dettaglio ancora in corso.
- Il filtro è client-side sui risultati del catalogo già ricevuti; la query server-side `retailer` resta disponibile per ottimizzazioni future quando il volume dati lo richiederà.

### Ricognizione fonti e rifiniture ricerca — 28 dicembre 2026

- Aggiunta al mobile la lunghezza massima del testo di ricerca coerente con OpenAPI (160 caratteri), disattivata la correzione automatica e aggiunto un hint accessibile.
- I controlli raggio espongono label e stato selezionato agli screen reader.
- QBerg/QPoint FLYER qualificato documentalmente come lead commerciale da contattare, non come fonte disponibile: nessuna API, licenza consumer downstream, copertura Milano o pricing confermati dalle pagine pubbliche.
- Geoapify: aggiornata valutazione di prezzi/quote e opzione endpoint EU; DPA e condizioni contrattuali effettive da verificare prima di un test con dati reali.
- G1 resta aperto. Non sono stati creati account, API key o contatti commerciali; nessun dato retail acquisito.


### Proseguimento Fase 1 — 28 dicembre 2026

- Scelta operativa: completare in parallelo l'esperienza mobile e predisporre un contratto provider-neutral per le fonti offerte, mantenendo il backend fail-closed fino al superamento di G1. L'astrazione non autorizza né interroga fonti commerciali.
- Correzione mobile: il badge della ricerca offerte non dichiara più "LIVE" in assenza di una risposta valida con timestamp di verifica; mostra "NON DISPONIBILE" fino alla disponibilità effettiva dei dati. Il catalogo negozi mantiene il badge dedicato.
- Geoapify resta il candidato prioritario per un PoC controllato di geocoding: il piano Free pubblicato consente uso commerciale entro quota/limiti e con attribuzione OpenStreetMap + Geoapify; il limite pubblicato è 3.000 crediti/giorno e 5 richieste/secondo. L'endpoint EU è disponibile come opzione tecnica, ma non equivale da solo a una valutazione privacy/contrattuale completa.
- Nessuna chiave API creata, nessuna richiesta reale effettuata, nessun dato geocodificato persistito. G1 e revisione DPA/termini restano aperti.
- Test manuali invariati e rinviati alla campagna finale; la CI del nuovo commit mobile deve ancora essere verificata.

- Verifica CI tranche: Backend CI run **52247178309** sul commit `d03b7b9` completata con esito **success**. Mobile CI run **52248014089** sul commit `cd03f40` è ancora **in progress** al momento dell'aggiornamento.

- Aggiornamento CI: mobile run **52248014089** sul commit `cd03f4031e3f4579b07040baac65779f5fca3153` completata con esito **success**. Restano rinviate le verifiche manuali su dispositivo.


### Tranche ricerca robusta e contratto adapter offerte — 28 dicembre 2026

- Mobile 1b4e7bd3cd4e7d178d1ad1c99f7f38d14a4b0c92: la ricerca distingue errori applicativi, assenza di fonti autorizzate e problemi di rete; visualizza codice errore e request ID quando restituiti dal backend.
- Il caso NO_AUTHORIZED_LIVE_SOURCES è presentato come indisponibilità legata al gate G1, non come ricerca vuota o risultato live.
- Backend be5a2c2ce2591baa56501332c59e9baac3c48689: aggiunto il contratto provider-neutral OfferSourceAdapter, con richiesta normalizzata e payload offerta comprensivo di prezzo, prezzo unitario, validità, loyalty, condizioni e provenienza.
- Il contratto non è collegato a un provider, non è registrato/invocato dal runtime e non abilita interrogazioni. Il fail-closed 503 resta invariato finché G1 non è superato.
- CI backend avviata (run 52248626893 queued). La CI mobile per l'ultimo commit non è ancora comparsa nei risultati consultati; da acquisire senza dichiararla superata.
- Test manuali invariati: rinviati alla campagna finale. Percentuali invariate (progetto 35%, design system 55%).


- CI mobile acquisita: run 52248640601 sul commit 1b4e7bd3cd4e7d178d1ad1c99f7f38d14a4b0c92 conclusa con esito success. CI backend aggiornata: run 52248759994 sul commit c37a71a0b8a2dd23625938a9f8546b720541f7ae queued; include i test di immutabilità del contratto adapter.


### Orchestrazione offerte multi-fonte con gate G1 — 28 dicembre 2026

- Backend commit `c8fd51883ea88d3a4ac18de7d49de8b9807041a8`: introdotto `OfferSearchOrchestrator`, coordinatore provider-neutral che controlla il gate globale, configurazione e autorizzazione downstream prima di invocare un adapter.
- Il coordinatore distingue `UNAVAILABLE`, `AVAILABLE` e `PARTIAL`, conserva timestamp e identificativi delle fonti riuscite, scarta risposte con identità fonte incoerente e tollera il fallimento di una fonte quando altre restituiscono risultati validi.
- Commit test `627232b10c756b1879ee9a59473813f90926b1e0`: test per gate disabilitato, fonte non autorizzata, risposta parziale e identità fonte incoerente.
- L'orchestratore è infrastruttura non collegata all'endpoint pubblico; la proprietà deployment `teresia.sources.live.enabled` resta false e `/api/v1/offers/map` resta fail-closed 503. Nessun provider attivato.


### Validazione payload offerta normalizzato — 28 dicembre 2026

- Backend `d589aaf`: il record normalizzato Offer ora valida identità/prodotto obbligatori, prezzo non negativo, valuta ISO alfabetica a tre caratteri, EAN/GTIN con lunghezza ammessa e intervallo temporale coerente.
- Backend test `43b7506`: aggiunti casi validi, prezzo negativo, valuta non valida, EAN malformato e finestra di validità invertita.
- CI del commit test da acquisire. Queste validazioni sono a livello del contratto, non implicano ingestione o attivazione di fonti.


### Tranche comparabilità prezzi unitari — 28 dicembre 2026

- Aggiunta al backend `UnitPriceNormalizer`: normalizza solo denominatori espliciti e compatibili (g/kg → kg, ml/l → l, pezzi → pezzo).
- Unità mancanti, ambigue, non positive o non riconosciute restano non confrontabili; nessuna conversione presunta tra confezioni o quantità ignote.
- La logica è una fondazione di dominio isolata: non modifica l'endpoint offerte, non attiva fonti e non supera G1.
- Test automatici aggiunti per equivalenze metriche, separazione pezzi/massa/volume e input non validi. Test manuali restano differiti.


### Regola di dominio — prezzo confezione e prezzo unitario di riferimento

- Ogni risultato del comparatore deve mantenere distinti il **prezzo della confezione** e il **prezzo per unità di riferimento**.
- Regole standard Teresia: massa → €/kg; volume → €/l; conteggio → €/pz; lunghezza → €/m; superficie → €/m², quando la quantità netta è dichiarata e l'unità è supportata.
- Il prezzo di riferimento si calcola dal prezzo effettivo della confezione diviso la quantità netta normalizzata. Non si deduce la quantità dal nome commerciale o da una confezione non specificata.
- I confronti sono ammessi solo tra stessa dimensione fisica e stessa valuta. Dati mancanti, unità incompatibili o quantità ambigue producono prezzo unitario non disponibile, mai un valore stimato.
- Esempio: 500 g a 2,00 € → 4,00 €/kg; 750 g a 2,70 € → 3,60 €/kg. Entrambi i prezzi (2,00 €/2,70 € e 4,00 €/kg/3,60 €/kg) restano visibili.


### Tranche integrazione prezzo confezione/unitario — 28 dicembre 2026

- Backend: il modello transitorio OfferSourceAdapter.Offer conserva la quantità netta della confezione (packageQuantity, packageUnit) separata dal prezzo confezione; espone una normalizzazione del prezzo unitario che usa prima il prezzo confezione/quantità netta oppure, in alternativa, un denominatore esplicito fornito dalla fonte.
- Backend: aggiunti controlli di coerenza sulla quantità e test per confezione da 500 g a 2,00 € (4,00 €/kg) e prezzo fonte 0,149 €/100 ml (1,49 €/l). Il test della normalizzazione liquidi aveva un riferimento variabile errato ed è stato corretto; le CI dei commit correttivi sono in corso/da acquisire.
- OpenAPI: chiariti i significati di packageQuantity/packageUnit e unitAmount/unit; il secondo valore è il prezzo normalizzato per unità di riferimento, non il prezzo della confezione.
- Mobile: la scheda selezionata e le righe risultati mostrano prezzo confezione, quantità e prezzo unitario quando presenti; aggiunto ordinamento unitario limitato allo stesso denominatore normalizzato e alla stessa valuta. Gli elementi senza unità compatibile non vengono mescolati nel ranking unitario.
- Il prezzo confezione resta sempre visibile. Se quantità o denominatore mancano, l'app mostra che il prezzo unitario non è disponibile e non lo stima.
- La REST API non è ancora collegata all'orchestratore e resta fail-closed HTTP 503; G1 è ancora aperto. Nessun provider attivato, nessun deploy.
- CI backend/mobile della tranche da verificare prima di aggiornare gli esiti automatici. Test manuali e device restano differiti alla campagna finale. Percentuali complessive invariate fino a CI verificata.


### Verifica CI e delivery della tranche prezzi unitari — 28 dicembre 2026

- Backend CI run 52254260099 sul commit 948399744d4800b02cbfac8053dfe6fa5d409540: success. Compilazione e suite Maven completate; inclusi i test UnitPriceNormalizerTest e OfferSourceAdapterTest.
- Mobile CI run 52254318336 sul commit fbce6e1fea851e425a814af14a805110e8a9c6ec: success. TypeScript, Expo Doctor, Android JavaScript export e production dependency audit superati.
- I casi automatici API-019…API-026 possono essere marcati Superato; MOB-009 resta Da eseguire per la verifica manuale su dispositivo e con payload API reali.
- Verificato che Render teresia-backend ha autoDeploy=yes su main: il push backend ha avviato automaticamente il deploy dep-dcp1jba9lscs73di3p00 (trigger new_commit). Non è stato lanciato un deploy manuale; il deploy è poi terminato LIVE in Validation alle 08:12:56Z (correzione riportata sotto). Questo comportamento automatico va disabilitato dal Dashboard prima delle prossime tranche che non devono essere distribuite.
- Nessun provider commerciale è stato attivato. L'endpoint offerte resta fail-closed 503 finché G1 non è superato. Nessun dato retail è stato acquisito. Percentuali invariate.


- **Correzione stato deploy:** Render ha completato il deploy automatico dep-dcp1jba9lscs73di3p00 sul commit backend 9483997 con stato **LIVE** alle 08:12:56Z. È stato avviato dal trigger automatico new_commit, non da un comando di deploy manuale. Il runtime è quindi aggiornato in Validation; non è stata effettuata alcuna promozione Production. La verifica HTTP applicativa degli endpoint resta separata e non è stata eseguita.


- **Ultima verifica mobile:** dopo il commit di rifinitura etichette 82df858efa126c4e0edcf33c9d5ced4a946d6a2c, Mobile CI run **52254641618** completata con esito **success** (TypeScript, Expo Doctor, Android JavaScript export e audit dipendenze). La campagna manuale MOB-008 resta aperta.


### Proiezione REST dei prezzi normalizzati — 28 dicembre 2026

- Aggiunta OfferPriceView come proiezione REST transitoria: amount/currency rappresentano il prezzo della confezione; unitAmount/unit sono valorizzati solo dalla normalizzazione a unità di riferimento.
- Il mapper usa il prezzo confezione e la quantità netta esplicita, oppure un denominatore esplicito della fonte; non espone il denominatore sorgente come se fosse già un prezzo €/kg o €/l.
- Se la normalizzazione non è possibile, unitAmount e unit restano null. La proiezione non persiste dati e non è ancora collegata a /api/v1/offers/map.
- Aggiunti test per 500 g a 2,00 €, 0,149 €/100 ml e quantità/denominatore mancanti. CI backend run da acquisire.
- G1 resta aperto; nessuna fonte autorizzata o attivata. Il comportamento fail-closed 503 resta invariato.


- Verifica proiezione REST: Backend CI run 52255002761 sul commit fa48925 completata con esito success. Test OfferPriceViewTest superati per quantità netta, denominatore quotato e quantità/denominatore mancanti. Il DTO resta non collegato all'endpoint pubblico, che continua a essere fail-closed fino a G1.


- **Deploy Validation aggiornato:** Render dep-dcp1lji9lscs73di6jvg sul commit backend fa48925 terminato **LIVE** alle 08:17:31Z tramite auto-deploy new_commit. Nessuna promozione Production. Il deploy non implica che l'endpoint offerte sia attivo: G1 resta aperto e la route continua a restituire 503 fail-closed.

- TER-08 aggiornato dal 5% al **10%** per le fondazioni verificabili di normalizzazione, DTO e UI mobile con CI verde; non implica disponibilità di confronto live, che resta bloccata da G1.


### Diagnostica per fonte dell'orchestrazione live — 28 dicembre 2026

- L'orchestratore ora restituisce uno stato separato per ogni fonte: success, partial, unavailable o not_authorized, con nome, timestamp, latenza, conteggio risultati e nota di copertura quando disponibile.
- Fonti non configurate e non autorizzate vengono escluse prima dell'invocazione; il gate globale disabilitato continua a terminare prima di ispezionare/invocare gli adapter.
- Errori runtime dei provider non vengono esposti al client: la diagnostica usa un messaggio neutro e mantiene i risultati delle fonti funzionanti, marcando l'esito complessivo partial.
- Implementazione commit backend 4f72dcb; CI run 52256242122 in corso al momento dell'aggiornamento. Nessun adapter concreto aggiunto, G1 resta aperto, endpoint pubblico 503 fail-closed.

- **CI diagnostica fonti:** Backend CI run 52256242122 sul commit 4f72dcb completata con esito success. I test di orchestrazione per gate, autorizzazioni, errori parziali, identità fonte e risposte incomplete sono verdi.


- **Deploy Validation completato:** dep-dcp1pc29lscs73dibabg sul commit 4f72dcb terminato LIVE alle 08:25:45Z. Log runtime confermano PostgreSQL 17.12, Flyway valida 1 migration e schema V1 up-to-date, Quarkus 3.40.2.1 avviato. Durante il bootstrap sono stati emessi due warning Vert.x BlockedThreadChecker (circa 3 s); nessuna nuova occorrenza nella finestra immediatamente successiva. Da monitorare nelle prossime verifiche.


### Proiezione diagnostica fonti nel contratto REST — 28 dicembre 2026

- Aggiunta OfferSourceStatusView che traduce gli stati interni dell'orchestratore nei valori previsti da OpenAPI: success, partial, unavailable, not_authorized.
- Espone solo metadati operativi (id/nome, timestamp, latenza, conteggio, nota copertura), senza dettagli delle eccezioni interne.
- Test automatici aggiunti; backend CI run da acquisire. DTO non ancora collegato alla route pubblica; nessuna fonte reale abilitata.

- **CI mapping REST fonti:** Backend CI run 52256615417 sul commit 63bff75 completata con esito success. Il DTO OfferSourceStatusView è verificato per success, not_authorized e unavailable.
- Deploy Render Validation dep-dcp1qha9lscs73dicmbg sul commit 63bff75 terminato LIVE alle 08:28:04Z. Nessun nuovo warning BlockedThreadChecker rilevato nella finestra immediatamente successiva al bootstrap.


## 2026-12-28 — Contratto REST offerte collegato (in verifica CI)

- Backend `6704843dbd0ffecf95d24cc1835a933fdfe5174e` su `main`: collegato l'orchestratore alla route `GET /api/v1/offers/map` tramite `OfferMapSearchService`.
- L'orchestratore mantiene l'identità della fonte accanto a ogni offerta aggregata (`SourcedOffer`), evitando di perdere la provenienza durante il merge.
- L'associazione offerta–negozio è fail-closed: UUID negozio, `retailerKey`, stato attivo, fonte catalogo abilitata/approvata, coordinate verificate e raggio vengono controllati insieme da una query PostGIS. Le offerte non associate non vengono restituite.
- Distanza in metri e tipo `straight_line` provengono dal catalogo PostGIS. Ordinamento prezzo raggruppa per valuta; prezzo unitario raggruppa per unità di riferimento e valuta; distanza ordina per metri. Valori mancanti restano in coda.
- La risposta 200 proietta prodotto, prezzo confezione, prezzo unitario normalizzato, quantità/unità, validità, condizioni, loyalty, fonte, timestamp, negozio e distanza. Le risposte parziali segnalano `completeness=partial`.
- Le risposte 503 possono includere la diagnostica sintetica delle fonti. Il gate `teresia.sources.live.enabled=false` resta invariato; nessun adapter non autorizzato viene invocato e nessuna offerta demo viene introdotta.
- Aggiunto test automatico di assemblaggio del contratto con adapter e repository sintetici. CI Backend run **52258876564** avviata, esito ancora da verificare.
- Percentuali TER-05/TER-08 e avanzamento complessivo **invariati** fino a CI e verifica runtime. Il test SQL PostGIS contro catalogo reale e i test manuali restano da eseguire.


- Aggiornamento CI: la prima run backend 52258876564 ha compilato correttamente il progetto e ha eseguito 30 test; un'unica asserzione del test nuovo si aspettava `comparable` invece di `conditional` per un'offerta con condizioni promozionali. Corretta l'aspettativa nel commit backend `36261980bbb1cb77f5d04a6f54bb85ad1f73de83`; nuova CI 52259125430 avviata, esito ancora da verificare. La logica applicativa è coerente: una condizione promozionale rende il confronto `conditional`.


- **CI tranche contratto offerte:** backend commit `36261980bbb1cb77f5d04a6f54bb85ad1f73de83`, run 52259125430 **success**. I test automatici API-030–API-034 sono superati per assemblaggio/ordinamenti/DTO con repository sintetico. La verifica della query PostGIS contro un catalogo popolato e lo smoke test HTTP restano aperti. Percentuali TER-05/TER-08 e complessiva invariate; G1 resta bloccante.


- **Deploy Validation verificato:** Render deploy `dep-dcp22961egvs73c86vhg` sul commit `36261980bbb1cb77f5d04a6f54bb85ad1f73de83` terminato **LIVE** alle 08:44:42Z. Log di avvio: connessione Neon PostgreSQL 17.12, Flyway V1 validata e schema aggiornato, Quarkus 3.40.2.1 avviato su `0.0.0.0:10000`. Non è stato possibile eseguire da questa sessione una richiesta HTTP esterna di smoke test; resta nel Testbook. Nessuna promozione Production.

## 2026-12-28 — Prima qualificazione fonte e anagrafica retailer Milano

- Individuato il dataset ufficiale del Comune di Milano DS49 – Attività commerciali: esercizi di vicinato in sede fissa, aggiornato al 03/12/2026 e distribuito in CSV con licenza CC BY 4.0.
- Il dataset dichiara copertura Milano, esercizi di vicinato (superficie di vendita fino a 250 m²), insegna, settore merceologico, indirizzo/CAP e coordinate LONG_X_4326/LAT_Y_4326.
- Limiti: archivio amministrativo non necessariamente omogeneo o aggiornato alla stessa data per ogni attività; non copre da solo medie/grandi strutture e non prova da solo che ogni record sia un supermercato attivo. I record vanno filtrati per settore/ATECO e verificati prima dell'attivazione.
- Registrata in Neon la fonte catalogo DS49 con diritti APPROVED, modalità OPEN_DATA_CC_BY_4_0, abilitata e riferimento esplicito a dataset/licenza. Registrate cinque anagrafiche retailer: Esselunga, Carrefour, Conad, Coop e Tigros. Nessun logo è stato abilitato.
- Verifica DB: 1 fonte e 5 retailer; 0 operatori e 0 negozi. Nessun negozio è stato inventato o attivato. La query nearby continua correttamente a restituire items: [] finché non vengono importati record verificati.
- Download automatico del CSV non completato nell'ambiente di lavoro; non è stata eseguita alcuna importazione massiva. Il prossimo passo è acquisire il CSV ufficiale, filtrare solo esercizi alimentari pertinenti e verificare i record/coordinate.
- TER-01 aggiornato al 25%; TER-04 resta 50% perché non esistono ancora negozi importati e verificati. Avanzamento complessivo arrotondato al 36%. G1 per offerte live resta separato e aperto.


## 2026-12-28 — DS49 acquisito e candidati in staging

- TER-04 passa dal 50% al **55%**: dataset ufficiale acquisito e profilato; migration V2 e staging non pubblico deployati; 8.004 record candidati inseriti e verificati su Neon.
- L'avanzamento complessivo passa dal 36% al **37%** secondo la media semplice delle dieci fasi conteggiate.
- Non sono stati promossi record in `stores`: la ricerca pubblica resta vuota fino a verifica puntuale di insegna, attività, coordinate e stato. CAT-003, CAT-004 e CAT-007 restano aperti.


## 2026-12-28 — Primo lotto negozi verificati pubblicabili

- TER-04 passa al **60%**: quattro punti vendita Carrefour Express sono stati riconciliati con candidati DS49, verificati sullo store locator ufficiale e inseriti come ACTIVE in `stores`.
- Le coordinate sono state prese dal link Google Maps collegato alle pagine ufficiali Carrefour; scostamento rispetto alle coordinate DS49: 19–40 m. Nessuna accuratezza metrica viene dichiarata nel DB (`coordinate_accuracy_meters=NULL`).
- La query PostGIS equivalente a nearby su raggio 5 km dal centro di Milano restituisce quattro negozi con distanze 1,25–3,09 km.
- 8.000 candidati restano PENDING_REVIEW; nessuna promozione automatica. Test HTTP esterno e verifica su device ancora aperti.
- Avanzamento complessivo indicativo **38%**; G1 offerte live resta separato e non superato.


## 2026-12-28 — Cartografia gratuita MapLibre + OpenFreeMap

- Decisione di rendering mappa: sostituire `react-native-maps` / Google Maps Android con `@maplibre/maplibre-react-native` e stile vettoriale Positron da OpenFreeMap (`https://tiles.openfreemap.org/styles/positron`).
- Mobile commit `6af9c5fe8f9c429f8ffc29d952170b30c3d256ea` su `main`: rimosso il plugin Google Maps e la variabile `GOOGLE_MAPS_ANDROID_API_KEY`; aggiunto il plugin MapLibre; mantenuti Expo Location, backend API, catalogo, marker negozi/prezzi, selezione e distanze; aggiunto messaggio di fallback in caso di mancato caricamento cartografico.
- Nessun account Google Billing, carta o API key richiesti per la cartografia OpenFreeMap pubblica. Il servizio dichiara uso commerciale consentito e nessun limite pubblicato di richieste/visualizzazioni; è però best-effort, senza SLA e senza garanzia di continuità. Non equivale a costo zero per l'intera infrastruttura Teresia.
- MapLibre è codice nativo: Expo Go non è supportato; occorre rigenerare Android con Expo Prebuild ed eseguire una nuova build APK.
- CI mobile sul commit: da verificare. Test su dispositivo della mappa, marker, geolocalizzazione e fallback: MOB-011, Da eseguire.
- Percentuali TER-01 25%, TER-04 60% e avanzamento complessivo 38% invariati fino a CI e verifica su device. Nessuna promozione Production.


- **CI mobile completata:** GitHub Actions run **52268883228** sul commit `6af9c5fe` conclusa **success** il 28/12/2026. Installazione dipendenze, TypeScript, Expo Doctor, export Android JavaScript e audit dipendenze production superati. Non è stato eseguito un build Gradle nativo in CI; la compilazione APK e il test su device restano il prossimo gate. Percentuali invariate.


## 2026-12-28 — G1: qualificazione preliminare AZ Labs Grocery API

- Identificato AZ Labs Grocery API come candidato prioritario per una prova tecnica gratuita: 250 richieste/mese, massimo 50/giorno, senza carta; tre store flagship fissi sul piano Free.
- La documentazione dichiara supporto per sette insegne italiane, ma copertura e granularità variano per retailer e piano.
- L'API distingue prezzo online, promozione, osservazione, prezzo loyalty, localizzazione, data di rilevazione e attribuzione. È quindi tecnicamente promettente per il modello provider-neutral già implementato.
- Limite decisivo: AZ Labs dichiara di non avere accordi con i retailer e di non poter concedere i relativi diritti. La responsabilità delle condizioni upstream resta a Teresia. Inoltre un prezzo online/CAP/nazionale non può essere associato a una filiale fisica senza prova di corrispondenza.
- Nessuna chiave creata, nessuna chiamata API eseguita, nessuna spesa o fonte abilitata. TER-01 resta 25%; TER-05 resta 0%; G1 non superato. Il prossimo step è prova gratuita shopper-initiated, verifica dei tre store Free e dei termini upstream, senza caching persistente.


### AZ Labs — account coverage verified (28/12/2026)

- Render Validation deploy `dep-dcp3camt77fs73a6ce1g` LIVE; zero-credit retailer catalog probe returned HTTP 200, plan `free`, 7 Italian retailers.
- Included in current Free account: Esselunga, Lidl, Aldi. Not included: Iperal, Conad, Carrefour, Coop.
- No product search performed and no credits consumed. The provider remains disabled for public offers until upstream retailer rights and geographic precision are qualified. G1 is still open; do not map online/CAP/national prices to physical branches.


### Gate G1 — stop condition after Free coverage verification (28/12/2026)

The AZ Labs Free plan technically covers Esselunga, Lidl and Aldi, but AZ Labs does not grant upstream retailer rights. Preliminary official-source review found an explicit written-consent requirement for Esselunga content; redistribution rights for Lidl and ALDI remain unverified. Do not spend a product-search credit or enable the adapter until rights are cleared. Next action is retailer authorization or a different provider/source with documented downstream rights. `teresia.sources.live.enabled=false` remains mandatory.


## Decisione di prodotto — Teresia Price Engine (28/12/2026)

Teresia costruisce e possiede il proprio motore di raccolta autorizzata, normalizzazione, matching e ricerca. Nessun aggregatore esterno è una dipendenza core. I fornitori terzi possono essere solo sorgenti opzionali e sostituibili, dopo verifica dei diritti downstream.

Riferimento tecnico canonico: `PRICE_ENGINE_ARCHITECTURE.md`. Decisione registrata come ADR-016 in `DECISIONS.md`.

### Tranche attiva TER-05

1. Contratto adapter e orchestratore provider-neutral già presenti; mantenere il gate globale fail-closed.
2. Costruire catalogo prodotto canonico e matching conservativo: GTIN esatto; in assenza di GTIN, nome + marca + quantità/unità normalizzate; nessun merge fuzzy automatico.
3. Completare modello di prezzo/offerta con provenienza, validità, loyalty, canale e ambito geografico.
4. Separare i connettori per retailer dal dominio Teresia; nessuna dipendenza obbligatoria da aggregatori.
5. Qualificare e integrare la prima fonte diretta solo dopo autorizzazione documentata.
6. Mantenere ADR-008: prezzi/offerte live non persistiti per default; ogni deroga richiede licenza esplicita e nuova decisione.

### Sequenza immediata

- Completati `ProductIdentityMatcher` (GTIN con checksum, fallback attributi forti) e schema `products` / `product_identifiers` con funzione SQL di validazione GTIN (commit `651a6efa63f58b14ebf2166befe59bd6f44010ff`).
- Le CI iniziali hanno individuato e corretto due problemi: accessor del matcher e credenziale AZ Labs resa obbligatoria in ambiente test. Il matcher ha completato i propri 7 test JUnit (run `52275784927`), ma la run complessiva è fallita sull'avvio Quarkus per la configurazione AZ Labs. Fix: `AZLABS_API_KEY` ora è `Optional` e il probe salta in sicurezza quando assente (commit `28f675c57aa4e05c994887839cb06d9f324cce64`). CI backend run `52275996209` sul commit `28f675c57aa4e05c994887839cb06d9f324cce64` completata con esito success: 37 test, 0 failure/error; `ProductIdentityMatcherTest` 7/7. DAT-008 e OPS-008 Superati.
- Prossimo: catalogo/prodotto canonico e DTO di provenienza; poi policy di source registry e primo connettore autorizzato.
- G1 resta indipendente dal completamento tecnico: nessuna fonte viene interrogata prima dell'autorizzazione.


## Tranche parallela — autorizzazioni retailer (28/12/2026)

- Attività avviata senza modificare le percentuali delle fasi tecniche: identificazione dei canali ufficiali e richiesta di instradamento ai team Digital/Data Partnerships/Legal.
- Esselunga: modulo partnership ufficiale individuato; le richieste non stampa non vanno inviate all'ufficio stampa.
- Lidl: Direzione Generale, centralino e PEC societaria verificati; ottenere il referente business prima dell'invio.
- ALDI: sede e PEC societaria verificate; chiedere il referente Digital/Commercial Partnerships tramite canale di instradamento.
- Prossimo gate: inviare richieste personalizzate ai destinatari competenti, registrando evidenza di invio. Nessun contatto è stato ancora effettuato.
- Il gate fonti resta deny-by-default; nessuna raccolta commerciale non autorizzata. La sperimentazione privata non equivale a licenza d'uso.


## Tranche attiva — TER-05 registro diritti fonte (28/12/2026)

- Implementata su backend main la migration V5 per autorizzazioni granulari per fonte, retailer e categoria dati, con operazioni, territorio, finalità, prova, termini, validità e revisione.
- Implementata una policy fail-closed con test unitari. L'esito CI è ancora in corso e non incrementa la percentuale TER-05.
- Prossimo: verificare CI e Flyway V5 in Validation; implementare repository DB e collegare il controllo dei diritti all'orchestrator prima di qualsiasi invocazione adapter; aggiungere test d'integrazione che dimostrino il blocco preventivo.
- G1 e teresia.sources.live.enabled=false restano invariati. Nessuna fonte prezzi è abilitata.


### TER-05 — Enforcement runtime autorizzazioni (28/12/2026)

- Aggiunto controllo DB-backed prima dell'invocazione di ogni adapter; scope per fonte e retailer, categoria PRICE, operazioni FETCH/DISPLAY, territorio e finalità.
- Le ricerche non filtrate richiedono un grant source-wide; le ricerche filtrate richiedono copertura completa per ogni retailer selezionato.
- Aggiunta source_key univoca per collegare gli adapter al registro. Nessuna fonte esistente è mappata o autorizzata automaticamente.
- CI backend run 52279151656 in corso. Il completamento e la verifica Flyway V5/V6 su Neon sono gate ancora aperti. Il gate globale offerte rimane OFF.


## Aggiornamento — fonte Esselunga (28/12/2026)

- Il project owner riferisce che Esselunga ha autorizzato l'utilizzo del Digital Grid e ha indicato due endpoint JSON ufficiali; specifica in `ESSELUNGA_SOURCE_INTEGRATION.md`.
- Questo è il primo candidato retailer con endpoint direttamente indicato. L'autorizzazione documentale e il perimetro downstream (prezzi, immagini, app consumer, rate limit, geografia) devono essere allegati e verificati nel registro prima dell'attivazione.
- Prossimo sviluppo: parser/adapter Esselunga testato su fixture e mantenuto disabilitato; chiarire parametri di ricerca/paginazione e semantica territoriale prima della prima query automatica.
- La risposta campione non contiene storeId né prova di applicabilità a una filiale: nessun prezzo viene associato alla mappa fino a evidenza store-specific.
- Il gate globale `teresia.sources.live.enabled=false` resta invariato; nessun dato prezzo raccolto o persistito.
- TER-05 resta al 12% e avanzamento complessivo al 38%: la nuova evidenza sblocca la progettazione specifica, non costituisce ancora adapter, grant DB o flusso live verificato.

## Tranche tecnica Esselunga — 28/12/2026

- Implementati parser JSON e adapter HTTP provider-specific su backend `main` (commits `54273d7`, `2684f21`, `d25fcae`, `a9b64fe`, `9777457`, `1723b1d`, `b2d0671`, `be7f7f3`, `f36fd2d`, `7961e94`).
- Il parser distingue prezzo base e promo attiva, verifica date e cardinalità minima degli array, non interpreta `code` come GTIN e non inventa un negozio.
- L'adapter usa solo l'endpoint configurato, filtra localmente la pagina ricevuta e segnala partial quando il catalogo è troncato. Ricerca testuale lato provider e paginazione restano da qualificare.
- Neon Validation: fonte Esselunga registrata ma `enabled=false`, `rights_status=PENDING`, 0 grant PRICE approvati.
- Corretto il rights check per gli adapter con retailer scope: una ricerca generale verifica il grant del retailer posseduto dall'adapter, senza richiedere un grant source-wide.
- CI iniziale ha rilevato l'endpoint config vuoto non compatibile con il converter SmallRye; corretto con sentinel `disabled`. CI finale superata: run `52280997164`, 53/53 test, BUILD SUCCESS. Render deploy del commit `7961e94`: build BUILD SUCCESS, deploy/health check ancora in corso; nessuna attivazione live.
- Gate globale live OFF; nessun endpoint chiamato dal backend; nessuna offerta mostrata o persistita. Nessun deploy di produzione.
- TER-05 resta al 12% e overall al 38% finché CI, deploy Validation, paginazione/ricerca e autorizzazione documentale non sono verificati.


## Tranche Lidl — discovery 28/12/2026

- Aggiunta fonte Lidl Italia al registro Neon Validation: source key `lidl`, ID `2c71cf0c-8040-4815-8955-f3c20470d6c9`, `enabled=false`, `rights_status=PENDING`, nessun grant PRICE APPROVED.
- URL ricevuto: `https://www.lidl.it/q/search?q=latte`.
- La route è una pagina di ricerca web, non una API JSON documentata. Prima di implementare il parser occorre una fixture HTML autorizzata e verificare il payload SSR, campi prezzo e paginazione.
- Aggiunta proprietà backend `teresia.sources.lidl.search-url`, default `disabled`; nessuna chiamata viene eseguita.
- Teresia continuerà a collegarsi direttamente al dominio Lidl, senza usare provider scraper/aggregatori terzi.
- TER-05 e avanzamento complessivo invariati: nessun adapter Lidl operativo e nessuna raccolta live.


### Lidl JSON connector — 28/12/2026

- Endpoint JSON ufficiale storefront individuato dal project owner: `/q/api/search`, con parametri `q`, `fetchsize`, `locale=it_IT`, `assortment=IT`, `offset`, `version=2.1.0`.
- Implementati parser difensivo e adapter HTTP diretto in backend; header dedicato `application/mindshift.search+json`, timeout e pacing 1s.
- Prima tranche limitata a 48 risultati e prima pagina; paginazione multi-page ancora da fare. Catalogo trattato come nazionale, non associato a negozio; pertanto le offerte non entrano nella mappa.
- CI e deploy della nuova tranche in corso/non ancora confermati. Nessuna chiamata live al catalogo e nessun grant Lidl APPROVED. TER-05 e avanzamento totale restano invariati fino a CI e verifica fixture italiana.


### ALDI Italia — adapter iniziale e interpretazione canale vendita (28/12/2026)

- Il project owner riferisce conferma ALDI e fornisce l'endpoint diretto https://asl.api.aldi.it/commerce/v3/product-search-suggestion con parametri serviceType=walk-in, q e servicePoint, più un payload JSON reale per la ricerca latte.
- Neon Validation: fonte aldi, ID b51d5c53-41e5-42ca-893b-1d459c5b3fb4, enabled=false, rights_status=PENDING; nessun grant PRICE APPROVED. La conferma riferita non sostituisce l'archiviazione della comunicazione scritta e del relativo perimetro downstream.
- Backend main: aggiunti AldiProductSearchParser, AldiOfferSourceAdapter e test JUnit. Il parser converte gli importi numerici in centesimi, conserva SKU come identificativo fonte (non GTIN), marca, prezzo precedente testuale, prezzo unitario esplicito, confezione, data di disponibilità e flag di canale.
- Chiarimento del project owner: notForSale=true indica non acquistabile online, non non vendibile in negozio. Il parser conserva il flag ma non esclude per questo i prodotti dalla proiezione di prezzo fisico; esclude solo prodotti dismessi o astratti. La disponibilità fisica e il prezzo applicabile alla filiale devono comunque essere confermati.
- Il payload di esempio non fornisce un ID Teresia di negozio. servicePoint=H371 è configurazione obbligatoria ma non viene tradotta in uno store senza evidenza ufficiale; storeId=null mantiene i risultati fuori dalla mappa.
- L'endpoint è un suggerimento/ricerca, non un catalogo completo: il parser marca sempre complete=false. Paginazione e semantica di copertura non sono ancora verificate.
- Configurazione ALDI_SEARCH_URL e ALDI_SERVICE_POINT con default disabled; nessuna chiamata ALDI eseguita dal backend, nessun prezzo persistito, global gate teresia.sources.live.enabled=false invariato.
- Backend CI run 52283545708 sul commit 5cc0086 completata SUCCESS (job verify); Render deploy dep-dcp49obki81s73aqcfcg sullo stesso commit LIVE il 2026-12-28 alle 11:18:28Z. I log confermano avvio Quarkus 3.40.2.1, validazione di 6 migrazioni Flyway e schema DB aggiornato. Questo valida build e deploy, non abilita la fonte: gate globale OFF, ALDI PENDING/disabilitata e nessun prezzo acquisito.
- TER-05 resta al 12% e overall al 38%: adapter iniziale e fixture sono deliverable parziali, mentre G1, autorizzazione scritta, paginazione, store mapping e prova runtime restano aperti.


### Evidenza ufficiale service point H371 — 28/12/2026

- La ricerca sul locator ufficiale ALDI ha identificato il percorso store `/Milano/Via-Cenisio-11/H371`: ALDI Via Cenisio 11, 20154 Milano. Fonte ufficiale: https://www.aldi.it/punti-vendita-e-orari-di-apertura/l/Milano/Via-Cenisio-11/H371
- Il codice `H371` coincide quindi con l'identificativo del punto vendita ALDI di Via Cenisio 11, Milano. La corrispondenza tra il codice e la filiale è verificata dal locator ufficiale; non è ancora una prova sufficiente che il payload del product-search-suggestion sia prezzo specifico per quella filiale o che ogni prodotto sia fisicamente disponibile.
- Il retailer ALDI è già presente in Neon come `brand_key=aldi`, ID `006b55fe-6233-4675-aeb5-e1562042b43b`, ACTIVE; `logo_rights_status=NOT_AVAILABLE`. Non usare logo ALDI finché non autorizzato.
- Non esiste ancora un record in `stores` per Via Cenisio 11. Le coordinate reperite da directory terze non sono state considerate coordinate verificate e non sono state inserite. Nessuna riga negozio creata, nessuna offerta associata.
- Prossimo gate geografico: acquisire coordinate affidabili e verificare la semantica del campo `servicePoint` con ALDI; poi creare il record negozio con provenienza e accuratezza documentate. La fonte prezzi rimane PENDING/disabilitata e il gate globale OFF.


### Finalizzazione test gate ALDI — 28/12/2026

- Backend CI run 52284359673 sul commit `aa7a143ad76a9029699ef90b17484f3441ed86da` conclusa SUCCESS (job verify completato).
- Test `aldiSourceRequiresAldiScopedGrantBeforeAnyEndpointInvocation` prova che l'orchestratore passa il retailer scope `aldi` al rights checker e non invoca il connector quando il grant non è APPROVED.
- Render deploy `dep-dcp4cbbbc2fs73951qg0` per lo stesso commit è LIVE alle 11:22:46Z. Startup log conferma Flyway validate 6 migrations e schema version 6 up to date.
- DAT-039 Superato come test automatico negativo; nessuna richiesta HTTP ALDI è stata eseguita.


## Tranche demo utilizzabile e verifica DB-backed — 28/12/2026

- Mobile teresia-mobile commit 8c964f91ec54c9c48cab24b7dc678518e1e65674: all'avvio, se EXPO_PUBLIC_API_BASE_URL è configurato, la schermata carica automaticamente il catalogo dei punti vendita verificati e apre la mappa in modalità negozi. La ricerca prezzi resta esplicita e separata; nessun prezzo demo o sintetico viene mostrato.
- Backend teresia-backend commit 075b2cc7f760cb4f8db36ca6fd3b5782899675df: aggiunto test @QuarkusTest con PostgreSQL reale del servizio CI. Il test crea una fonte e un retailer isolati, verifica che un grant PRICE PENDING neghi la ricerca e impedisca l'invocazione dell'adapter, poi promuove il grant di test ad APPROVED con evidenza completa e verifica che FETCH/DISPLAY scoped autorizzi la chiamata.
- Backend CI run 52285187418 è stata acquisita ma risulta ancora queued; non si dichiara superata. Render deploy dep-dcp4eog2206s73bl72gg per il commit 075b2cc7f760cb4f8db36ca6fd3b5782899675df è LIVE; startup Quarkus confermato, Flyway 6/6 validate e schema v6 up to date. Mobile CI del commit 8c964f9 non ancora acquisita.
- Questo test usa PostgreSQL in CI, non modifica il registro Neon Validation e non costituisce prova di autorizzazione commerciale per ALDI. In Neon ALDI resta PENDING, senza grant PRICE APPROVED; teresia.sources.live.enabled=false.
- Testbook: DAT-041 aggiornato come integrazione PostgreSQL CI; DAT-042 aggiunto per la verifica manuale del caricamento automatico mappa/negozi su dispositivo.
- Percentuali TER-05 (12%) e complessiva (38%) invariate fino a CI superata e gate di prodotto effettivamente chiusi. Nessun prezzo o negozio non verificato aggiunto.


### Verifica Mobile CI — avvio demo map-first (28/12/2026)

- Mobile CI run 52285218405 sul commit 8c964f91ec54c9c48cab24b7dc678518e1e65674 completata con esito SUCCESS.
- Il controllo automatico include TypeScript, Expo Doctor, export JavaScript Android e audit dipendenze di produzione.
- DAT-042 resta Da eseguire per la verifica su build Android nativa e device: la CI non esegue Gradle assembleRelease né installa l'app su smartphone.
- La nuova schermata iniziale carica il catalogo negozi solo quando EXPO_PUBLIC_API_BASE_URL è configurato; il test su device deve confermare risposta backend, marker, lista e comportamento di errore.


### Esito finale — integrazione diritti PostgreSQL (28/12/2026)

- Backend CI run 52285187418 sul commit 075b2cc7f760cb4f8db36ca6fd3b5782899675df completata SUCCESS: 63 test, 0 failure, 0 error, 0 skipped; BUILD SUCCESS.
- SourceRightsAuthorizerPostgresTest 1/1 superato su PostgreSQL PostGIS reale in GitHub Actions: grant PENDING negato, adapter non invocato; grant APPROVED completo e scoped autorizzato, adapter invocato una sola volta.
- DAT-041 marcato Superato. La prova non scrive su Neon Validation e non rappresenta un'autorizzazione commerciale per i retailer.
- Neon Validation ricontrollato: ALDI, Esselunga e Lidl sono tutte enabled=false, rights_status=PENDING, approved PRICE grants=0. Global live gate resta OFF.
- Render autodeploy del commit 075b2cc7f760cb4f8db36ca6fd3b5782899675df ancora queued; il deploy precedente 4c7d9a7 è update_in_progress. Nessun LIVE dichiarato per il nuovo commit.


### Deploy backend demo — 28/12/2026

- Render deploy dep-dcp4eog2206s73bl72gg sul commit 075b2cc7f760cb4f8db36ca6fd3b5782899675df completato LIVE alle 11:29:16Z.
- Log di avvio: Quarkus 3.40.2.1 avviato; Flyway ha validato tutte le 6 migrazioni e confermato schema v6 aggiornato.
- Questo deploy include solo test e rifiniture non invasive rispetto al runtime precedente; global gate prezzi resta OFF. La CI backend 52285187418 è SUCCESS con 63 test, inclusa l'integrazione PostgreSQL dell'authorizer.


### Rafforzamento Mobile CI — build Android nativa (28/12/2026)

- Aggiornato il workflow mobile sul commit d4dd12745768ae32fc49a13eeacb4a37ad483cec: setup JDK 17 e Android SDK, Expo prebuild per Android e Gradle assembleRelease.
- Mobile CI run 52285800196 è queued; nessun esito dichiarato prima della conclusione.
- Obiettivo: verificare la compilazione nativa di MapLibre e dei moduli Expo, non soltanto l'export JavaScript. MOB-012 aggiunto al Testbook.
- La build/installazione fisica e il test su smartphone restano comunque necessari per DAT-042.


### Correzione bootstrap Android CI — 28/12/2026

- La prima esecuzione del nuovo step Android CI (run 52285800196) è fallita prima dell'installazione dipendenze: android-actions/setup-android@v3 ha invocato il vecchio package SDK 'tools', non più disponibile con il cmdline-tools preinstallato sul runner.
- Correzione applicata sul mobile main commit 2085bb9ae23c13bebd18b3095737caa8ecbbe53f: rimosso lo step incompatibile e mantenuto l'SDK Android preinstallato nel runner GitHub, con JDK 17.
- La nuova run sul commit correttivo deve ancora essere acquisita; MOB-012 resta Da eseguire. Non si dichiara superata la build Gradle.


### APK demo pipeline e diagnostica catalogo — 28/12/2026

- Mobile CI commit 6b4908f390b4676a8ac30a92125de2c95e20f2b4: aggiunti EXPO_PUBLIC_API_BASE_URL Validation a livello job e upload-artifact del file app-release.apk (artifact teresia-android-release, retention 14 giorni). Run 52290886906 è in corso nella fase Gradle assembleRelease; non dichiarare l'APK disponibile prima del completamento dell'upload.
- Mobile commit successivo 4a1a31af67e15993a084183973e18efe50854430 migliora la diagnostica della ricerca nearby: HTTP non-2xx riporta codice/request ID; rete non raggiungibile produce NETWORK_ERROR. CI run 52290969572 è in corso; sarà questo il commit da preferire per la build finale.
- La guida DEMO_GUIDE.md contiene il link diretto alla run CI e la procedura di download dell'artifact. MOB-013 verifica download/installazione APK, MOB-014 verifica gli stati errore del catalogo.
- Nessuna modifica alle autorizzazioni fonti o ai prezzi live. Nessun incremento percentuali finché la build/artifact e la prova sul dispositivo non sono verificate.


### Chiusura asset launcher Android — 29/12/2026

- Rimosso il blocco tecnico dell'icona launcher: mancavano sia la configurazione Expo sia gli asset PNG; aggiunti master SVG, generazione automatica PNG in `postinstall` e configurazione Android adaptive icon.
- Commit mobile finale della tranche: `3e30e7a867ea2ac37c0161e2f5a4fa3b484fa687` (branch `main`).
- Gate successivi: CI completa inclusa `assembleRelease`, artifact APK scaricabile e verifica visiva dopo installazione su smartphone. Non incrementare le percentuali prima di queste evidenze.

- Hardening dello script di generazione PNG per Windows/Linux completato sul commit `808d250ab4c1697fbdf6ff3219307eb26d765be0`. Run CI finale `52482345491` queued; il run precedente `52482212572` ha superato Expo prebuild con asset generati, mentre `assembleRelease` è ancora in corso. Test fisico launcher ancora da eseguire.
