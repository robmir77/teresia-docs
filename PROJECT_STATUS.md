# Teresia — Project Status

- Data baseline: 2026-12-27; ultimo aggiornamento: 2026-12-28
- Tranche attiva: TER-05 — Teresia Price Engine proprietario; in parallelo TER-03 / TER-04 / TER-08
- Prodotto: Teresia
- Mercato iniziale: Italia
- Pilot geografico scelto: Milano e hinterland
- Stack previsto: Expo / React Native + Quarkus
- Repository: teresia-docs, teresia-backend, teresia-mobile
- Branch iniziale: main in tutti i repository
- Strategia offerte: interrogazione live, nessuna persistenza locale di offerte/prezzi promozionali (ADR-008)
- Funzione principale: ricerca prodotto e mappa dei supermercati con prezzi live, confronto per convenienza e distanza (ADR-009)

## Stato generale

Percentuali aggiornate al 2026-12-28 sulla base dei deliverable verificati e allineate a MASTER_PLAN.md. Sono stime di completamento, non metriche di utilizzo o copertura commerciale.

| Area | Stato | Avanzamento |
|---|---|---:|
| Repository GitHub e baseline documentale | Tre repository su main; documenti canonici pubblicati e mantenuti | **100%** |
| Requisiti prodotto e API | PRD, UX flows, dizionario dati e OpenAPI preliminare presenti; validazione tooling/allineamento ancora aperti | **75%** |
| Fonti dati e diritti | Dieci piste mappate; dataset comunale Milano DS49 qualificato CC BY 4.0 per esercizi di vicinato; fonti offerte live ancora non qualificate | **25%** |
| UX e flussi map-first | Flusso primario e stati documentati; prototipo parziale implementato, validazione utente/device aperta | **75%** |
| Backend Quarkus | API catalogo PostGIS e CI backend run 52254260099 superata; Render deploy automatico più recente dep-dcp1lji9lscs73di6jvg LIVE; Neon PostgreSQL 17 e Flyway V1 verificate; backup/monitoraggio e smoke test HTTP aperti | **85%** |
| Mobile Expo | Mappa, GPS, distanze, ordinamento e consultazione catalogo negozi implementati; prezzo confezione/unitario e sort unitario aggiunti; Mobile CI run 52254641618 superata (commit 82df858); build nativa e test device aperti | **65%** |
| CI/CD e ambienti | CI backend/mobile verde, Neon e Render LIVE; build nativa, backup/retention e monitoraggio da completare | **85%** |
| Testbook e qualità | Casi API/catalogo e operativi registrati; smoke test HTTP, device, E2E e campagna completa ancora da eseguire | **30%** |

**Avanzamento complessivo indicativo: 38%**, calcolato come media semplice delle fasi principali nel MASTER_PLAN (TER-00…TER-07, TER-09 e TER-10; TER-08 è trasversale e non viene conteggiata due volte).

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

- PostgreSQL + PostGIS adottati come modello DB per anagrafiche e query geografiche (ADR-012); Neon selezionato e istanza dedicata creata in AWS eu-central-1.
- Creato servizio Render teresia-backend in Frankfurt, collegato al repository teresia-backend su main, piano Free e auto-deploy attivo. Dockerfile Java 21 aggiunto al commit 8113d6d; backend CI run 52182525451 superata.
- Database Neon teresia-fase1, PostgreSQL 17, database teresia, ruolo teresia_app; PostGIS 3.5.7 installato e verificato. Project ID late-star-34855323.
- Render ha DB_USERNAME, DATABASE_JDBC_URL e DB_PASSWORD configurati. Dopo il reset della password del ruolo teresia_app, il deploy iniziale dep-dcopcbkipgvc7389t340 e il successivo deploy aggiornato dep-dcopeeeu5ums73802u4g sono terminati LIVE. I log più recenti confermano connessione a PostgreSQL 17.12, schema Flyway V1 up-to-date e Quarkus 3.40.2.1 avviato in profilo prod; il precedente deploy fallito per variabili mancanti è superato.
- Verificato lo schema Neon: PostGIS 3.5.7, migrazione V1, indice GiST su stores.location e indici di supporto presenti. Conteggi correnti: 0 retailer, 0 operatori, 0 negozi, 0 fonti. Nessun dato di esempio o reale è stato caricato.
- Mobile aggiornato su main (commit 949953a) con un flusso separato per consultare i supermercati vicini dal catalogo PostGIS; i marker catalogo non mostrano prezzi e lo stato vuoto dichiara che il catalogo è in popolamento. CI run 52184187664 superata.
- Pubblicata MAP_PROVIDER_EVALUATION.md: Geoapify individuato come candidato prioritario per una prova controllata di geocoding/routing; nessuna scelta di produzione o API key approvata. Restano da verificare copertura e precisione su Milano, termini effettivi, attribution, quote e costi.
- Geocoding e routing restano decisioni separate: il primo attribuisce coordinate a un indirizzo, il secondo calcola percorso e tempi.

## Rischi e blocchi

1. Disponibilità di API/feed interrogabili live e diritti di utilizzo/redistribuzione.
2. Copertura dei punti vendita e granularità geografica delle offerte.
3. Rate limit, latenza, disponibilità e costi dei provider.
4. Qualità della normalizzazione di prodotti e confezioni.
5. Freschezza effettiva: Teresia può verificare la fonte al momento della richiesta, ma non può rendere più frequente l'aggiornamento del retailer.

## Prossime attività

Priorità immediate coerenti con il piano: smoke test HTTP runtime; test mobile su dispositivo; prova controllata Geoapify; qualificazione delle fonti retail; backup, retention e monitoraggio.

1. Eseguire smoke test HTTP runtime su health e API nearby/detail; registrare status code e payload nel Testbook.
2. Collegare il mobile alle API catalogo e validare il flusso map-first con catalogo vuoto e, successivamente, con record verificati.
3. Eseguire una prova controllata Geoapify per geocoding/routing su un campione di indirizzi autorizzati; decidere solo dopo verifica licenza, attribution, accuratezza, quote e costi.
4. Configurare backup/retention, limiti di spesa e monitoraggio del pilot.
5. Qualificare fonti retail e ottenere autorizzazioni prima di qualsiasi interrogazione live o caricamento catalogo.

1. Validare il PRD e le priorità dell'MVP.
2. Identificare fonti ufficiali/partner che consentano interrogazione live e verificare le condizioni d'uso.
3. Definire comuni, insegne e copertura effettiva del pilot Milano e hinterland.
4. Validare flussi UX, modello dati e OpenAPI; definire provider mappa/geocoding/routing e database metadati.
5. Avviare bootstrap backend/mobile e CI su main; integrazioni commerciali subordinate a G1.


## Identità visiva Teresia

- Direzione approvata il 2026-12-28: stile fresco e giocoso.
- Concept icona scelto: carrello della spesa + pin geografico; colori di riferimento navy, verde, arancione e bianco.
- Concept splash screen coordinato approvato come riferimento.
- Stato implementazione: non integrata. L'immagine generata è un mockup composito (icona e telefono), non ancora un set di asset tecnici separati.
- Prossima attività: definizione del design system dell'intera app; successivamente esportazione icone/splash e integrazione Expo.
- Nessuna variazione alle percentuali complessive: il lavoro è una decisione di direzione creativa, non un deliverable tecnico completato.


## Identità visiva e design system

- Stato: in implementazione — **40%**.
- Direzione fresca e giocosa approvata (ADR-014); specifica `VISUAL_IDENTITY.md` pubblicata.
- Mobile: token condivisi in `src/theme/tokens.ts`; palette applicata alla schermata map-first in `App.tsx`.
- Mobile CI run 52185738724 superata; verifica su device ancora da acquisire.
- Asset finali icona/splash non ancora separati né integrati in Expo.
- Avanzamento complessivo progetto invariato: **35%**.


### Design system — aggiornamento tranche

- Avanzamento visuale: **50%**.
- Componenti condivisi `ActionButton`, `BrandMark`, `StatusTag` aggiunti e usati nella schermata principale.
- Accessibilità base dei pulsanti implementata.
- Mobile CI per i commit `3066f81` / `2c6e186` in stato queued al momento della verifica; esito da acquisire.
- Icona PNG e splash screen native non ancora integrate; non dichiarare l'asset vettoriale o il componente BrandMark come launcher icon.
- Avanzamento complessivo Teresia invariato: **35%**.


### Aggiornamento 2026-12-28 — UI condivisa

- Mobile CI run **52186039976** verificata: `verify` success; TypeScript, Expo Doctor, Android JS export e audit dipendenze produzione superati.
- Commit mobile successivi `e345eb9` e `db476f1`: introdotto `ChoiceChip` accessibile e applicato ai controlli di ordinamento Prezzo/Distanza nella schermata principale.
- CI run **52186654519** superata sui commit e345eb9 / db476f1; test device non eseguito. VIS-003 e VIS-004 restano da eseguire per la verifica visiva e touch su device.
- Design system **55%**; avanzamento complessivo **35%** invariato.
- Priorità: completare componenti schede e stati UI, poi accessibilità/safe area, asset launcher/splash e build/device test.


- Conferma CI tranche UI: run **52186654519** conclusa `success`; TypeScript, Expo Doctor, export Android e audit dipendenze produzione superati.


### Aggiornamento UI — 28 dicembre 2026

- Componenti aggiunti: `StoreResultCard` e `InlineStatus`; integrati nella lista negozi e offerte e nei feedback di caricamento/stato informativo.
- Commit: `ca92b86`, `3ccfb0a`, `ee1ac09`.
- CI di questa tranche non ancora acquisita; test su dispositivo non eseguito. VIS-005 aperto.
- Avanzamento visuale invariato al **55%**; progetto complessivo **35%**.


- CI run **52186942862** fallita al solo step TypeScript per un'espressione opzionale su stato catalogo inferito come `never`. Fix applicato in `d6eaf30`; stato CI del fix ancora non disponibile. VIS-005 resta Da eseguire; nessun aumento percentuale.

### Aggiornamento 2026-12-28 — CI mobile schede risultati

- Mobile CI run **52187006410** sul commit `d6eaf308302551aeef5e9aa839401760ac3ce6a1` completata con esito **success**.
- TypeScript, Expo Doctor, Android JavaScript export e audit dipendenze produzione superati.
- La CI della tranche `StoreResultCard` / `InlineStatus` è chiusa; VIS-005 resta Da eseguire per verifica manuale Android/iOS (resa delle schede, stati, selezione, font scaling, touch target e safe area).
- Avanzamento visuale confermato **55%**; avanzamento complessivo confermato **35%**. Nessuna variazione percentuale: restano aperti device test, smoke test HTTP, asset tecnici e G1 fonti retail.
- Prossime priorità: (1) verifica UI su device e OPS-007 smoke test runtime; (2) completamento design system e asset launcher/splash; (3) qualificazione fonti autorizzate per G1. Nessun prezzo/demo data, scraping o deploy produzione.

### Aggiornamento 2026-12-28 — sviluppo continuo Fase 1

- Mobile commit `218a3718b056e315d065f8ce70c83b93253f8077`: ricerca riprogettata con input full-width e azioni affiancate; pannello risultati scrollabile per non comprimere la mappa.
- Mobile commit `4dd4cc370d1729ab0691f7bd205c5e48a7f0b8f2`: accessibilità migliorata per chip, schede risultato e feedback inline.
- Backend commit `d03b7b975ff55ae29557671e7eaf58509d02809f`: validazione query, coordinate finite, raggio, sort, filtri retailer e limit allineata a OpenAPI.
- Test manuali spostati a fine Fase 1 su richiesta utente; restano registrati come Da eseguire. CI automatica continua sui commit.
- Ricerca offerte continua a rispondere fail-closed quando non ci sono fonti commerciali autorizzate; nessun prezzo inventato.
- Percentuali invariate: progetto complessivo **35%**, design system **55%**. Nessun gate di test manuale o rilascio dichiarato chiuso.

### Tranche catalogo mobile — 2026-12-28

- Mobile commit `99c81f7f32c08eab09ab1111d39bdf4a68f6baaf`: selezionando un punto vendita da mappa o lista, l'app carica il dettaglio tramite API.
- Mobile commit `14e14e25e652a6c728177952d1e8ec37f76c424f`: gestione delle risposte asincrone obsolete; telefono/sito vengono mostrati solo per il negozio selezionato e solo se restituiti dall'API.
- In caso di errore nel dettaglio, il riepilogo del negozio rimane disponibile.
- Verifica manuale rinviata a fine Fase 1; nessuna percentuale aggiornata in assenza di test integrati.

### Filtri insegna catalogo — 2026-12-28

- Mobile commit `818fd884c6baf662886f90368ca4e053c0b49474`: chip di filtro generati dalle insegne effettivamente restituite dall'API; filtro coerente su marker e lista.
- Mobile commit `057ba6aef56270bccbfac6220b8e9f20ed947b10`: cambio filtro resetta selezione e dettaglio, invalidando richieste asincrone precedenti.
- Nessun elenco insegne statico o fittizio introdotto; se è presente una sola insegna, i chip non occupano spazio.
- Test UI rinviati alla campagna finale Fase 1; percentuali restano invariate.

### Aggiornamento finale tranche — 2026-12-28

- Mobile commit `6030cb1457d3ca27b0a81529b92726554d347574`: ricerca limitata a 160 caratteri come da OpenAPI, autocorrezione disabilitata e hint screen reader; selettori raggio con label e stato accessibile.
- Ricerca fonti: QBerg/QPoint FLYER aggiunto alla lista dei lead commerciali; non qualificato e non abilitato. Geoapify valutato ulteriormente su costi, quote e opzione EU, senza account o chiavi.
- Stato G1: **aperto**. Nessuna fonte live autorizzata; endpoint offerte continua a restituire 503 in modo fail-closed.
- Test manuali tutti rinviati a fine Fase 1; CI automatica resta attiva.
- Percentuali prudentemente invariate: progetto **35%**, design system **55%**.


### Aggiornamento — 28 dicembre 2026, correttezza stato offerte

- Mobile commit `cd03f4031e3f4579b07040baac65779f5fca3153`: il badge della schermata offerte non mostra più "LIVE" quando la richiesta è fallita o non è disponibile. "LIVE" compare solo dopo una risposta valida che fornisce `checkedAt`; altrimenti viene mostrato "NON DISPONIBILE". La modalità catalogo conserva il badge "CATALOGO".
- La modifica evita di comunicare all'utente una disponibilità live che il backend non può ancora garantire (G1 aperto).
- CI del commit appena pubblicato: da verificare. Test manuali rinviati alla campagna finale.
- Percentuali invariate: progetto **35%**, design system **55%**.

- Backend CI run **52247178309** sul commit `d03b7b975ff55ae29557671e7eaf58509d02809f` completata con esito **success**. Mobile CI run **52248014089** sul commit `cd03f4031e3f4579b07040baac65779f5fca3153` ancora **in progress**; nessuna dichiarazione di CI mobile superata finché il workflow non termina.

- Mobile CI run **52248014089** sul commit `cd03f4031e3f4579b07040baac65779f5fca3153` completata con esito **success**. La correzione del badge è quindi coperta dai controlli automatici; VIS-005 e il nuovo controllo di stato restano da verificare manualmente a fine Fase 1.


### Aggiornamento — 28 dicembre 2026, ricerca robusta e adapter

- Mobile commit 1b4e7bd3cd4e7d178d1ad1c99f7f38d14a4b0c92: errori della ricerca offerte distinti per codice applicativo/rete; mostrati codice e request ID backend quando disponibili. L'assenza di fonti autorizzate è esplicitata come gate G1 aperto.
- Backend commit be5a2c2ce2591baa56501332c59e9baac3c48689: creato OfferSourceAdapter provider-neutral con criteri di ricerca, risposta fonte e campi normalizzati per offerte/prezzi/validità/condizioni/provenienza.
- Nessun provider implementato o attivato; nessun payload commerciale richiesto o persistito. L'endpoint /api/v1/offers/map continua a rispondere fail-closed 503 senza fonti autorizzate.
- Backend CI run 52248626893 in stato queued al controllo. Mobile CI dell'ultimo commit non ancora restituita dal controllo; da acquisire.
- Test manuali restano Da eseguire nella campagna finale. Percentuali prudenti invariate: progetto 35%, design system 55%.

- Verifica CI: Mobile CI run 52248640601 sul commit 1b4e7bd è Superata. Backend CI run 52248759994 sul commit c37a71a è queued; nessun esito backend ancora dichiarato.


### Orchestrazione offerte — 28 dicembre 2026

- Aggiunto `OfferSearchOrchestrator` backend (`c8fd518`) con gate globale, controllo configurazione/autorizzazione per adapter, aggregazione multi-fonte e stati disponibile/parziale/non disponibile.
- Aggiunti test automatici (`627232b`) per impedire chiamate quando il gate è chiuso o la fonte non è autorizzata, e per gestire errori parziali e identità fonte non coerenti.
- Codice non collegato all'API; `teresia.sources.live.enabled=false` e endpoint offerte invariato su 503 senza fonti autorizzate.
- CI del commit test da acquisire; nessun esito dichiarato al momento dell'aggiornamento.

- Hardening modello offerta: `OfferSourceAdapter.Offer` valida campi obbligatori, prezzo/valuta, EAN/GTIN e date di validità (`d589aaf`); test dedicati aggiunti (`43b7506`). CI in attesa di acquisizione. Nessuna fonte attivata.


### Aggiornamento — comparabilità prezzi unitari (28 dicembre 2026)

- Backend `UnitPriceNormalizer` aggiunto su `main`: conversioni rigorose verso €/kg, €/l e €/pezzo a partire da denominatori espliciti.
- Unità ambigue/non supportate non producono un prezzo comparabile. La logica non assume equivalenza tra formati confezione.
- Test automatici dedicati aggiunti; esito CI della nuova tranche da acquisire. Nessun provider attivato, G1 ancora aperto; nessun deploy.


### Regola prezzo unitario — decisione funzionale (28 dicembre 2026)

- Regola confermata: mostrare sempre il prezzo della confezione e, quando calcolabile, il prezzo normalizzato per unità di riferimento.
- Unità di riferimento previste: kg, litro, pezzo, metro e metro quadrato; confronti solo tra stessa dimensione e valuta.
- Il calcolo usa prezzo confezione e quantità netta esplicita. Se quantità o unità mancano/non sono interpretabili, il prezzo unitario resta non disponibile.
- Backend aggiornato con `UnitPriceNormalizer.fromPackage`; CI della tranche da verificare. La funzione è ancora una fondazione di dominio, non collegata all'endpoint offerte.


### Aggiornamento — 28 dicembre 2026, prezzi unitari su adapter e mobile

- Esteso il modello backend OfferSourceAdapter.Offer con quantità netta e unità della confezione, mantenute distinte dal prezzo confezione e dal prezzo unitario quotato.
- Aggiunto normalizedUnitPrice(): calcolo da prezzo confezione e quantità netta; se questa manca, usa solo un denominatore esplicito fornito dalla fonte. Unità non interpretabili o dati incompleti non producono un valore confrontabile.
- Aggiornato OpenAPI per distinguere chiaramente quantità confezione, prezzo confezione e prezzo normalizzato per unità di riferimento.
- Mobile: visualizzazione di prezzo confezione, quantità e prezzo unitario; nuovo ordinamento unitario che confronta esclusivamente valori con stessa unità di riferimento e valuta.
- CI backend: una precedente esecuzione ha evidenziato errori di compilazione nei test di normalizzazione; corretti i riferimenti e gli argomenti dei test. La run sul commit più recente è stata avviata ma non ancora verificata.
- CI mobile sul commit di visualizzazione/ordinamento avviata, esito da acquisire.
- Nessuna modifica al gate G1: endpoint offerte ancora 503 senza fonti autorizzate; nessun deploy o provider live. Test manuali rinviati alla campagna finale; avanzamento complessivo invariato al 35%.


### Verifica — 28 dicembre 2026, integrazione prezzi unitari

- Backend CI run 52254260099 sul commit 9483997: Superata (build Maven e test automatici).
- Mobile CI run 52254318336 sul commit fbce6e1: Superata (TypeScript, Expo Doctor, export Android JS e audit dipendenze).
- Il mobile mostra prezzo confezione, quantità e prezzo unitario quando forniti dal contratto API; l'ordinamento unitario non mescola valute o unità di riferimento differenti.
- API-019…API-026 registrati come Superato per la parte automatizzata; test manuale MOB-008 e verifica device restano Da eseguire.
- Render risulta configurato con autoDeploy=yes/commit su main. Il commit backend ha generato automaticamente il deploy dep-dcp1jba9lscs73di3p00, ancora update_in_progress all'ultimo controllo. Nessun deploy manuale è stato richiesto; disattivare l'auto-deploy dal Dashboard prima di altre modifiche da mantenere non distribuite.
- G1 resta aperto; nessun provider live attivo, nessuna offerta persistita, endpoint /api/v1/offers/map ancora fail-closed 503. Avanzamento complessivo invariato al 35%.


- Correzione deploy: il deploy Render automatico dep-dcp1jba9lscs73di3p00 sul commit 9483997 è terminato **LIVE** alle 08:12:56Z. È un deploy dell'ambiente Validation attivato automaticamente da autoDeploy=yes su main; nessun deploy Production o comando manuale. Il fatto che Render lo abbia marcato LIVE non sostituisce gli smoke test HTTP, ancora aperti.

- Ultima Mobile CI: run 52254641618 sul commit 82df858 superata; TypeScript, Expo Doctor, export Android e audit dipendenze verdi.
- Log Render Validation del deploy automatico: Quarkus 3.40.2.1 avviato, connessione PostgreSQL 17.12, Flyway V1 validata e schema up-to-date. Render ha marcato il servizio LIVE. È presente un singolo warning Vert.x blocked-thread durante l'avvio; da monitorare, non è stato osservato un errore di startup. Smoke test HTTP applicativi restano aperti.


### Aggiornamento — 28 dicembre 2026, proiezione prezzo REST

- Aggiunta OfferPriceView nel backend per proiettare in modo sicuro il prezzo confezione e il prezzo normalizzato nel formato atteso da OpenAPI.
- La proiezione espone unitAmount/unit come €/kg, €/l, €/pz, €/m o €/m² solo quando la normalizzazione è possibile; altrimenti i campi restano null.
- Test automatici aggiunti per quantità netta, denominatore quotato e dati mancanti. Backend CI run 52255002761 avviata, esito da acquisire.
- Non collegata ancora all'endpoint pubblico; /api/v1/offers/map resta 503 fail-closed. Nessun provider attivato, nessuna persistenza, nessun deploy Production.

- API-027: Backend CI run 52255002761 sul commit fa48925 Superata; proiezione REST mantiene prezzo confezione e restituisce prezzo unitario normalizzato solo quando supportato. Endpoint pubblico ancora non collegato.

- Secondo deploy automatico Validation dep-dcp1lji9lscs73di6jvg sul commit fa48925 completato **LIVE** alle 08:17:31Z. Nessun deploy Production; il DTO è distribuito ma non è collegato all'endpoint live offerte. G1 aperto e smoke test HTTP applicativi ancora da eseguire.

- Controllo log del deploy più recente dep-dcp1lji9lscs73di6jvg: nessuna nuova occorrenza del warning Vert.x BlockedThreadChecker nella finestra di avvio consultata; il singolo warning del deploy precedente resta monitorato.


### Aggiornamento — 28 dicembre 2026, diagnostica delle fonti

- OfferSearchOrchestrator arricchito con diagnostica per singola fonte: stato, nome, checkedAt, latenza, resultCount e coverageNote.
- Adapter non configurati o non autorizzati sono esplicitamente riportati e non invocati. Il gate globale OFF non ispeziona né invoca alcun adapter.
- Un errore di una fonte non annulla i risultati delle altre; stato complessivo PARTIAL e messaggio diagnostico neutro, senza propagare eccezioni interne.
- Backend commit 4f72dcb; CI 52256242122 in corso. G1 resta aperto; nessun provider concreto e nessun dato offerta. Endpoint pubblico resta fail-closed 503.

- Backend CI run 52256242122 sul commit 4f72dcb: **success** (job verify e tutti gli step completati). Test automatici di diagnostica per fonte superati.
- Deploy Render Validation dep-dcp1pc29lscs73dibabg avviato automaticamente da new_commit sul commit 4f72dcb; al momento di questo aggiornamento ancora update_in_progress. Nessun deploy manuale o Production.

- Render Validation deploy dep-dcp1pc29lscs73dibabg sul commit 4f72dcb terminato **LIVE** alle 08:25:45Z. Runtime: PostgreSQL 17.12 connesso, Flyway 1 migration validata, schema V1 up-to-date, Quarkus 3.40.2.1 avviato.
- Due warning Vert.x BlockedThreadChecker hanno segnalato un blocco di circa 3 secondi su entrambi gli event-loop durante il bootstrap; non sono state trovate nuove occorrenze nella finestra successiva. Da monitorare, non equivale a un crash: Render ha marcato il deploy LIVE. Nessun test HTTP applicativo diretto eseguito.


### Aggiornamento — 28 dicembre 2026, mapping diagnostica REST

- Aggiunta OfferSourceStatusView per mappare i risultati interni dell'orchestratore al contratto OpenAPI SourceStatus, inclusi gli stati not_authorized e unavailable.
- Il DTO espone solo diagnostica controllata, non eccezioni/provider internals. Test automatici aggiunti; CI da acquisire.
- Commit backend 63bff75. Render auto-deploy dep-dcp1qha9lscs73dicmbg avviato (build_in_progress) dal push su main; il precedente deploy Validation resta LIVE finché quello nuovo non termina. Nessun deploy Production.

- Backend CI run 52256615417 sul commit 63bff75: **success** (job verify e tutti gli step verdi); API-029 superato.
- Render Validation dep-dcp1qha9lscs73dicmbg sul commit 63bff75 terminato **LIVE** alle 08:28:04Z tramite auto-deploy su main. Nessun nuovo warning Vert.x BlockedThreadChecker nella finestra log immediatamente successiva.
- Il DTO REST dei source status è distribuito, ma non è ancora collegato all'endpoint offerte. /api/v1/offers/map continua a restare fail-closed 503 finché G1 non è superato; nessun provider live attivo.


## Tranche offerte REST — 28 dicembre 2026 (in verifica CI)

- Backend main: `6704843dbd0ffecf95d24cc1835a933fdfe5174e`.
- Collegati orchestratore, catalogo PostGIS e risposta REST `/api/v1/offers/map`.
- Ogni offerta mantiene il proprio sourceId; viene restituita solo se store UUID e retailerKey corrispondono a un punto vendita attivo, con coordinate verificate e fonte catalogo approvata, entro il raggio richiesto.
- La distanza è calcolata in PostGIS e dichiarata come `straight_line`. Ordinamenti distinti per prezzo/valuta, prezzo unitario/unità+valuta e distanza.
- Payload REST include prezzo confezione, prezzo unitario normalizzato, quantità, validità, condizioni, loyalty, provenienza, stato fonti e completezza.
- Il 503 resta attivo quando non esistono fonti autorizzate; se il gate è aperto ma le fonti non sono disponibili, include gli stati sintetici delle fonti.
- Test di assemblaggio con adapter/repository sintetici aggiunto. Backend CI run 52258876564: in corso al momento dell'aggiornamento.
- Non sono stati aggiunti feed reali, dati demo o credenziali. G1 resta aperto. Test PostGIS runtime e manuali ancora da eseguire; percentuali non modificate.


- Aggiornamento CI: la prima run backend 52258876564 ha compilato correttamente il progetto e ha eseguito 30 test; un'unica asserzione del test nuovo si aspettava `comparable` invece di `conditional` per un'offerta con condizioni promozionali. Corretta l'aspettativa nel commit backend `36261980bbb1cb77f5d04a6f54bb85ad1f73de83`; nuova CI 52259125430 avviata, esito ancora da verificare. La logica applicativa è coerente: una condizione promozionale rende il confronto `conditional`.


- Backend CI run **52259125430** sul commit `36261980bbb1cb77f5d04a6f54bb85ad1f73de83`: **success**. I test API-030–API-034 superano l'assemblaggio del contratto, associazione applicativa, ordinamenti, prezzo/validità/condizioni e provenienza usando adapter e repository sintetici.
- Limite noto: il test non popola il catalogo PostGIS e non esegue ancora la query SQL di associazione su record reali. Lo smoke test DB/runtime resta da eseguire. G1 è ancora chiuso, il flag live resta false e nessuna offerta live viene restituita.


- **Deploy Validation verificato:** Render deploy `dep-dcp22961egvs73c86vhg` sul commit `36261980bbb1cb77f5d04a6f54bb85ad1f73de83` terminato **LIVE** alle 08:44:42Z. Log di avvio: connessione Neon PostgreSQL 17.12, Flyway V1 validata e schema aggiornato, Quarkus 3.40.2.1 avviato su `0.0.0.0:10000`. Non è stato possibile eseguire da questa sessione una richiesta HTTP esterna di smoke test; resta nel Testbook. Nessuna promozione Production.

## Aggiornamento catalogo Milano — 28 dicembre 2026

- Fonte qualificata per il catalogo anagrafico: Comune di Milano, dataset DS49 “Attività commerciali: esercizi di vicinato in sede fissa”, aggiornato 03/12/2026, licenza CC BY 4.0.
- Copertura e campi: Milano; esercizi di vicinato fino a 250 m²; insegna, settore merceologico, codice ATECO, indirizzo, CAP e coordinate WGS84.
- Caveat: dataset amministrativo, non necessariamente omogeneo/aggiornato per ogni record; non rappresenta da solo le medie/grandi strutture né certifica l'operatività attuale di ciascun esercizio. Filtraggio e verifica puntuale obbligatori.
- Neon: registrata 1 fonte DS49 (APPROVED, enabled=true, OPEN_DATA_CC_BY_4_0) e 5 retailer master (Esselunga, Carrefour, Conad, Coop, Tigros). Logo rights restano NOT_AVAILABLE.
- Conteggi verificati dopo il seed: 1 catalog source, 5 retailer, 0 operatori, 0 stores. Nessun negozio attivo inserito; nearby restituisce ancora lista vuota.
- Il CSV non è stato scaricato/importato in questa tranche; nessun record o coordinata è stato inventato. TER-04 resta 50%; TER-01 sale al 25%; avanzamento complessivo indicativo 36%.
- La fonte DS49 riguarda esclusivamente il catalogo negozi e non abilita acquisizione o redistribuzione di offerte/prezzi promozionali: G1 offerte live resta aperto.


### Verifica operativa aggiuntiva — 28 dicembre 2026

- `GET /q/health` verificato dal browser dell'utente: Quarkus `status=UP`, database connection health check `UP`.
- `GET /api/v1/stores/nearby?lat=45.4642&lon=9.1900` verificato: `items=[]`. Risultato atteso perché il DB contiene 0 stores; non è un difetto dell'endpoint.
- Richiesta con coordinate assenti/non valide verificata: `INVALID_COORDINATES`.
- Schema e dati Neon ricontrollati direttamente: 1 fonte DS49 APPROVED/enabled, 5 retailer ACTIVE, 0 operatori, 0 stores.
- Restano da eseguire: verifica dettaglio negozio con record reale, test PostGIS su catalogo popolato, smoke test offerte (che deve rimanere fail-closed con G1 non superato), campagna manuale mobile.
- Il tentativo di acquisizione del CSV DS49 non è riuscito per indisponibilità di accesso rete/DNS nell'ambiente; la scheda ufficiale documenta in alternativa la DataStore API CKAN. CAT-003 resta bloccato in attesa del CSV/export completo. Percentuali invariate: TER-01 25%, TER-04 50%, progetto 36%.


### DS49 — CSV acquisito e profilato (28/12/2026)

- File presente su `teresia-docs/main/download/ds49_commercio_esercizi_vicinato_sede_fissa.csv`; 28.387 record, 18 colonne.
- 8.004 record con settore alimentare/ittico, ma solo 14 classificati ATECO come supermercati e 164 come minimercati; molti record non hanno ATECO o hanno classificazioni miste/anomale.
- Backend V2 aggiunge una tabella di staging non pubblica per candidati, con conservazione del record originale e flag di qualità. CI 52264968732 superata; deploy Render Validation in corso di verifica.
- Nessun record attivato in `stores`; G1 offerte live resta chiuso/fail-closed. CAT-003 e CAT-004 rimangono aperti.


### Esito import DS49 in staging — 28/12/2026

- Migration backend V2 `store_import_candidates` deployata su Render Validation; deploy `dep-dcp2jp15efls73fhm6v0` LIVE sul commit `8b004ffd5b6ae95e8f0635ae2d381369da0b4264`.
- Backend CI run `52264968732` conclusa success.
- Neon: 8.004 candidati DS49 in staging, tutti `PENDING_REVIEW`; 7.884 con geografia PostGIS e 120 senza coordinate. Tipi: 14 `SUPERMARKET_ATECO`, 161 `MINIMARKET_ATECO`, 7.829 `FOOD_SECTOR`.
- Controllo PostGIS: query di distanza da Piazza Duomo eseguita sui candidati con coordinate. Alcuni record dimostrano perché la revisione è necessaria (es. farmacia classificata con settore alimentare e flag `SPECIAL_CATEGORY`).
- Tabella separata e non esposta via API; `stores=0` invariato. Nessuna attività è comparsa nella mappa pubblica.
- TER-04 aggiornato al 55%; avanzamento complessivo 37%. TER-01 resta 25%; G1 offerte live resta separato e non superato.


### Primo lotto di punti vendita verificati — 28/12/2026

Quattro Carrefour Express sono stati verificati tramite store locator ufficiale Carrefour, con coordinate tratte dal link Google Maps della pagina ufficiale, e inseriti nel catalogo:
- Via Cosseria 1, 20136 — 45.4521118, 9.1843883.
- Via Fontana 22, 20122 — 45.4615021482, 9.2054688971.
- Via Giovanni da Milano 7, 20133 — 45.4695659276, 9.2246395962.
- Viale Gran Sasso 3, 20131 — 45.4837723, 9.2180559.

Tutti e quattro sono `ACTIVE`, associati al retailer Carrefour e alla fonte DS49 approvata; le pagine ufficiali sono registrate nel campo website. Nessun logo è stato abilitato. Il confronto delle coordinate ufficiali con DS49 mostra scarti tra 19 e 40 metri; l'accuratezza metrica resta non dichiarata.

Verifica Neon: 4 stores totali/attivi; 8.004 candidati in staging, 4 ACCEPTED e 8.000 PENDING_REVIEW. La query PostGIS per un raggio di 5 km da Piazza Duomo restituisce i quattro negozi con distanze 1,25 / 1,41 / 2,77 / 3,09 km. La route HTTP pubblica e il test su device devono ancora essere verificati.
- TER-04 aggiornato al 60%; avanzamento complessivo 38%. TER-01 25%; G1 offerte live ancora aperto.


## Cartografia mobile senza Google Billing — 2026-12-28

- Mobile `main` aggiornato al commit `6af9c5fe8f9c429f8ffc29d952170b30c3d256ea`: MapLibre React Native 11.5.2 + OpenFreeMap Positron.
- Rimossi `react-native-maps`, il plugin Google Maps Android e la dipendenza da `GOOGLE_MAPS_ANDROID_API_KEY`; app config ora richiede soltanto `EXPO_PUBLIC_API_BASE_URL`.
- Mantenute le API backend e le funzionalità di ricerca negozi/prezzi, marker, selezione e posizione del dispositivo. In caso di errore della cartografia, l'elenco risultati resta disponibile e viene mostrato un messaggio.
- OpenFreeMap pubblico dichiara servizio gratuito, uso commerciale consentito, nessuna API key/registrazione e nessun limite pubblicato di richieste/visualizzazioni. Servizio best-effort senza SLA e senza garanzia di continuità: la gratuità del provider non garantisce gratuità dell'intero prodotto o dell'infrastruttura.
- La CI mobile e la build APK nativa sono ancora da verificare. Expo Go non è supportato da MapLibre: usare `npx expo prebuild --platform android` e una build Gradle.
- Test manuale MOB-011 da eseguire sul dispositivo. Percentuali complessive invariate: TER-01 25%, TER-04 60%, progetto 38%.


### Verifica CI migrazione cartografica — 28/12/2026

- GitHub Actions Mobile CI run **52268883228** sul commit `6af9c5fe`: **success**. Superati install dependencies, TypeScript, Expo Doctor, Android JavaScript export e production dependency audit.
- La CI non esegue ancora `expo prebuild` né `gradlew assembleRelease`: il codice JavaScript/config è verificato, ma la compilazione nativa Android e la verifica su dispositivo restano aperte (MOB-011).


## G1 — Candidato provider API prezzi (2026-12-28)

AZ Labs Grocery API è stato identificato come candidato prioritario per una prova tecnica senza costi ricorrenti obbligatori: piano Free con 250 richieste/mese e 50/giorno, senza carta. La documentazione dichiara sette insegne italiane ma solo tre store flagship fissi sul piano Free.

**Non è una fonte ancora approvata.** AZ Labs specifica di non avere accordi con i retailer e di non poter concedere diritti sui contenuti upstream. Restano da verificare i termini delle singole insegne, la copertura reale del CAP di Milano, la distinzione tra prezzi online/promozionali/di filiale e la possibilità di associare una quotazione a un negozio Teresia. Nessun prezzo online o di zona sarà presentato come prezzo di una filiale fisica senza corrispondenza verificata.

Nessuna chiave API creata, nessuna chiamata live eseguita, nessun costo sostenuto, nessun adapter abilitato. G1 resta bloccante; TER-01 25%, TER-05 0%, avanzamento complessivo invariato al 38%.


### Configurazione credenziale AZ Labs — 2026-12-28

- L'utente ha configurato la variabile segreta `AZLABS_API_KEY` sul servizio Render `teresia-backend` (Validation).
- Deploy Render `dep-dcp3b34s728c73auc9jg` completato con stato **LIVE** alle 10:11:26Z; trigger `service_updated`.
- Il valore della chiave non è stato letto, copiato, registrato o inserito nel repository.
- La configurazione è presente nel runtime deployato, ma il backend attuale non contiene ancora un adapter AZ Labs e il gate `teresia.sources.live.enabled` resta `false`. La chiave da sola non abilita la ricerca.
- Prossimo deliverable: adapter AZ Labs con chiamata shopper-initiated, parsing di provenienza/localizzazione/freschezza, protezione da caching e mapping esplicito retailer/store. Prima di mostrare offerte, verificare la copertura effettiva del piano Free e i termini upstream; i prezzi online o di zona non devono essere attribuiti ai quattro store fisici Carrefour.


### AZ Labs coverage probe — implementation in progress (2026-12-28)

- Backend `AzLabsStoreCatalogProbe` added on `teresia-backend/main` to call only `GET /api/v1/grocery/stores?country=it` at startup, using `AZLABS_API_KEY` from environment.
- The retailer-directory endpoint is documented as zero-credit. No product search, price payload, or paid endpoint is called by this probe.
- Logs are sanitized to status, plan, retailer id/name and `includedInPlan`; the API key and raw response are never logged.
- The global offer gate remains disabled; this probe does not authorize retailer content or expose prices.
- Commits: `1cb32d51a8da86a11c2080faa0a0ac1105e25850` and safety fix `68ce7b107bcd46c0d2ec9e02bdce629c0111dadc`. Render deploy `dep-dcp3camt77fs73a6ce1g` is LIVE (28/12/2026 10:16:04Z). Startup logs confirm HTTP 200 and `plan=free`, with 7 Italian retailer records.
- Verified Free coverage: Esselunga, Lidl, Aldi included; Iperal, Conad, Carrefour and Coop excluded. This does not activate the source or public offers endpoint.
- Next: qualify upstream retailer terms for the three included retailers, then implement the shopper-initiated adapter and map-safe location policy.


### AZ Labs — upstream rights gate (28/12/2026)

- Free account coverage probe is verified: Esselunga, Lidl and Aldi included; four other listed retailers excluded. SRC-001 Superato, SRC-006 Superato.
- Upstream rights are not cleared. AZ Labs expressly does not grant retailer rights. Esselunga's official app listing states that reproduction/publication/distribution of original content requires written consent; no sufficient downstream redistribution permission was found for Lidl or ALDI in this preliminary check.
- Therefore SRC-002 product search is intentionally blocked (no credit spent), SRC-003 is blocked pending written permissions/adequate licences, and the live-source global gate remains OFF. No prices are exposed.


## Teresia Price Engine — decisione e prima implementazione (28/12/2026)

- Decisione di prodotto: Teresia sviluppa e possiede motore, modello prodotto, matching, normalizzazione, ricerca e API. Non si adotta un aggregatore esterno come dipendenza core; eventuali feed terzi sono ingressi opzionali e sostituibili.
- Specifica canonica: `PRICE_ENGINE_ARCHITECTURE.md`; decisione ADR-016.
- Backend: commit `08cd48f268308b856ef9154e620ca08c1955dc3e` aggiunge `ProductIdentityMatcher` e test JUnit.
- Matching: GTIN/EAN identico per corrispondenza esatta; in assenza di GTIN, nome, marca e quantità/unità normalizzate devono coincidere. GTIN diversi, marche/formati discordanti e dati incompleti non producono merge automatico. Nessun fuzzy matching.
- Le CI iniziali hanno evidenziato errori di accessor e una configurazione obbligatoria AZ Labs che impediva l'avvio Quarkus senza chiave. I 7 test del matcher sono passati; la run complessiva `52275784927` è fallita per il probe. Fix applicato: `AZLABS_API_KEY` in `Optional`, con skip se assente, commit `28f675c57aa4e05c994887839cb06d9f324cce64`. CI backend run `52275996209` sul commit `28f675c57aa4e05c994887839cb06d9f324cce64` success: 37 test, 0 failure/error; matcher 7/7. DAT-008 e OPS-008 Superati. Render Validation autodeploy del commit `28f675c` in build al momento dell'aggiornamento.
- Il matcher è una fondazione di dominio, non abilita prezzi live né persistenza. `teresia.sources.live.enabled=false`; nessun adapter prezzi attivo; G1 resta bloccante.
- Avanzamento TER-05 **5%** per il primo deliverable di matching su main; avanzamento complessivo **38%**. Nessun deploy Render richiesto per questa libreria pura e nessuna modifica runtime.


### Teresia Price Engine — catalogo canonico prodotti (28/12/2026)

- TER-05 avanza all'**8%**: matching deterministico e schema persistente del catalogo identità prodotto implementati; nessun prezzo/offerta viene memorizzato.
- Backend commit corrente `651a6efa63f58b14ebf2166befe59bd6f44010ff`: `ProductIdentityMatcher`, `products`, `product_identifiers`, validazione GTIN con cifra di controllo via Java e funzione PostgreSQL.
- Schema V3 introdotto e applicato su Render Validation al commit iniziale; funzione GTIN corretta con migration V4 senza modificare il checksum della migration V3 già applicata.
- CI backend run `52276896227`: **success**, 39 test, 0 failure/error. ProductIdentityMatcherTest 7/7; ProductCatalogSchemaTest 2/2.
- Deploy Render Validation della migration V4 ancora da completare/verificare. DAT-009 resta Da eseguire fino a log Flyway versione 4 e avvio servizio LIVE.
- Il catalogo prodotti è vuoto: nessun prodotto inventato o importato. Nessuna tabella prezzi/offerte; ADR-008 invariata.
- `teresia.sources.live.enabled=false`; nessun adapter prezzi attivo; G1 resta bloccante.


## Autorizzazioni retailer — prima ricognizione (28/12/2026)

- Creato e aggiornato `RETAILER_AUTHORIZATION_PLAN.md` con canali ufficiali individuati per Esselunga, Lidl Italia e ALDI Italia.
- Esselunga: pagina ufficiale indirizza le partnership a un modulo dedicato; il contatto ufficio stampa non va usato per richieste non stampa.
- Lidl: Direzione Generale e centralino ufficiali identificati; PEC societaria verificata. Ufficio comunicazione distinto dal referente commerciale.
- ALDI: sede societaria e PEC verificate; ufficio stampa identificato solo come possibile canale di instradamento, non come titolare delle autorizzazioni.
- Tutte e tre restano in stato DISCOVERY: nessuna email/PEC/modulo inviato, nessun contatto dichiarato come avvenuto e nessuna autorizzazione ottenuta.
- Gate fonti resta deny-by-default; `teresia.sources.live.enabled=false`. Nessuna raccolta commerciale attivata.


## Teresia Price Engine — registro granulare dei diritti (28/12/2026)

- Backend main commit 46367a23f73df43befa3b535e0aa5487483a2271: aggiunta migration V5 source_data_rights, con autorizzazioni per fonte, retailer (opzionale), categoria dati, operazioni, territorio, finalità, prova documentale, versione termini, validità e revisione.
- La registrazione di un'autorizzazione APPROVED richiede conferma separata dei diritti del provider e dei diritti upstream del retailer, oltre a evidenza, termini, reviewer e date. Nessuna autorizzazione è preinserita.
- Aggiunta SourceRightsPolicy con valutazione fail-closed e test per stato, prove, upstream, categoria, retailer, operazione, finalità, territorio e scadenza.
- CI backend run 52278666623 in corso; nessun esito dichiarato.
- Render Validation deploy V5 in coda dietro un precedente deploy ancora update_in_progress; applicazione Flyway V5 non verificata.
- La policy è al momento una fondazione testata in isolamento: non è ancora collegata al runtime adapter/orchestrator né a un pannello amministrativo. Il gate globale offerte resta OFF.


## Price Engine — enforcement runtime del registro diritti (28/12/2026)

- Backend commit `b2cdeafba476b6a82b09d8522c26f4de1fe68fde`: aggiunti `SourceRightsChecker` e `SourceRightsAuthorizer`, che leggono il registro PostgreSQL prima dell'invocazione dell'adapter.
- La ricerca filtrata richiede autorizzazione per ciascuna insegna richiesta; la ricerca senza filtro richiede un grant source-wide. Sono richiesti entrambi gli usi FETCH e DISPLAY, territorio e finalità configurati.
- Aggiunta migration V6 per la chiave stabile `catalog_sources.source_key`, collegata al sourceId degli adapter. Le fonti esistenti non ricevono chiavi automaticamente.
- Il controllo è fail-closed in caso di grant mancante, errore DB, scope parziale o fonte sconosciuta.
- Commit di test `01845e5626a5a1332b409808f185ff345931d5ab`: test d'integrazione PostgreSQL dell'autorizzatore e test che verifica che un diniego del registro impedisca la chiamata all'adapter.
- Backend CI run `52279151656` in corso; esito non ancora acquisito. Render Validation è in coda per un precedente deploy bloccato; V5/V6 non ancora verificate su Neon.
- Nessun adapter prezzi è attivo e `teresia.sources.live.enabled=false` resta invariato.


### Verifica CI — enforcement runtime diritti fonte (28/12/2026)

- Backend CI run 52279151656 sul commit 01845e5626a5a1332b409808f185ff345931d5ab: **success**, 47 test, 0 failure/error.
- SourceRightsAuthorizerTest superato: grant specifico retailer consente ricerca solo per l'insegna coperta; ricerca non filtrata e retailer sconosciuto sono negati.
- OfferSearchOrchestratorTest superato: un diniego del rights registry impedisce la chiamata all'adapter.
- DAT-011, DAT-012 e DAT-014 marcati Superato. DAT-010 attende il test DB negativo aggiunto nel commit 2ea4043; DAT-013 attende deploy Validation.
- TER-05 aggiornato al 12%; avanzamento complessivo indicativo resta 38% (arrotondamento del piano).
- Render: deploy 01845e5 in build; deploy precedente d850e4 terminato update_failed. Il commit successivo 2ea4043 è in coda. Le migrazioni V5/V6 sono state successivamente verificate su Neon Validation: `source_data_rights` e `catalog_sources.source_key` presenti.


## Aggiornamento 2026-12-28 — fonte Esselunga

- Il project owner riferisce che Esselunga ha dato il consenso all'uso di due endpoint Digital Grid e ha fornito esempi JSON. Dettaglio tecnico e scope in `ESSELUNGA_SOURCE_INTEGRATION.md`.
- La fonte è il primo candidato retailer con endpoint indicati direttamente. La comunicazione originale e il perimetro di utilizzo downstream non sono ancora registrati nel rights registry; non è stato creato un grant APPROVED.
- Neon Validation verificato: `source_data_rights` e `catalog_sources.source_key` esistono dopo il deploy Render `dep-dcp3tpg3o20c739revp0` LIVE (commit backend `2ea4043cc911e444155fb0c2d28c3a562c5c16d2`).
- L'endpoint di catalogo campione restituisce campi prezzo e promozione, ma non un ID filiale. Le offerte non possono ancora essere associate a marker o punti vendita specifici.
- Adapter Esselunga non implementato; nessuna chiamata automatica/prodotto live eseguita; `teresia.sources.live.enabled=false` invariato.
- TER-05 resta 12%, avanzamento complessivo 38%. La tranche è in qualificazione tecnica e documentale, non in produzione.

### Esselunga adapter — implementazione iniziale 28/12/2026

- Backend main: parser `EsselungaDigitalGridParser`, adapter `EsselungaOfferSourceAdapter`, endpoint configurabile tramite `ESSELUNGA_DIGITAL_GRID_ENDPOINT` con default `disabled`.
- Il connettore consuma esclusivamente l'endpoint fornito dal project owner; la ricerca del testo è per ora un filtro locale sulla pagina ricevuta, non una query upstream. `item_found > items ricevuti` genera risposta parziale.
- Diritti adapter: `authorizationRetailerKey()=esselunga`; l'orchestratore restringe il controllo DB a Esselunga anche nelle ricerche non filtrate.
- Neon Validation fonte `esselunga`: ID `2ae77614-4b8d-4571-9a24-f3adaef63870`, `enabled=false`, `rights_status=PENDING`, grant PRICE APPROVED = 0.
- CI precedenti fallite solo all'avvio Quarkus perché config endpoint era stringa vuota; corretto usando sentinel non vuoto `disabled`. Run finale per commit `7961e94` in attesa.
- Nessuna chiamata live; global gate `teresia.sources.live.enabled=false`; nessuna offerta persistita o associata a negozi.


### CI Esselunga — esito

- Backend CI run `52280997164` sul commit `7961e94ffdbf5090fa262ce44abfa0c46c83c88a`: 53 test, 0 failure, 0 error, 0 skipped; BUILD SUCCESS.
- I test dedicati Esselunga (4) e rights scope orchestrator (7) passano.
- Deploy Render Validation `dep-dcp42nmt77fs73a6oti0` è in build; attesa stato LIVE e smoke health.


### Lidl Italia — discovery 28/12/2026

- Fonte registrata in Neon Validation: `lidl`, ID `2c71cf0c-8040-4815-8955-f3c20470d6c9`, `enabled=false`, `rights_status=PENDING`, 0 grant PRICE APPROVED.
- Endpoint comunicato: `https://www.lidl.it/q/search?q=latte`.
- Proprietà backend aggiunta: `teresia.sources.lidl.search-url`, default `disabled`.
- Il link è una route web; il formato risposta non è stato ancora acquisito e validato. Le fonti tecniche indipendenti suggeriscono una pagina SSR Nuxt, ma non costituiscono contratto ufficiale né sono usate come provider.
- Nessuna chiamata live, nessuna offerta acquisita, nessun adapter operativo.
- Bloccanti: fixture HTML autorizzata, verifica paginazione/prezzi/validità, scope geografico e archiviazione della comunicazione scritta Lidl.


### Lidl Italia — adapter backend preliminare

- Endpoint JSON diretto ricevuto: `https://www.lidl.it/q/api/search?...&locale=it_IT&assortment=IT&version=2.1.0`.
- Implementati `LidlSearchParser`, `LidlOfferSourceAdapter` e test unitari parser. Il parser usa `items[].gridbox.data`, `gridbox.meta.ean`, `price.price`, `oldPrice`, `basePrice.text`, `packaging.text`, `numFound` e `offset`, contratto osservato in implementazioni pubbliche cross-country.
- Adapter configurato sul dominio ufficiale Lidl Italia, Accept `application/mindshift.search+json`, prima pagina max 48, pacing 1s. Nessun provider terzo.
- Schema italiano non ancora verificato su risposta live/fixture; il container di lavoro non ha risoluzione DNS esterna, quindi nessuna chiamata HTTP diretta è stata completata.
- Prezzi considerati nazionali; `storeId=null` e quindi nessuna offerta Lidl viene mostrata sulla mappa fino a prova di scope per filiale.
- Rights registry: fonte `lidl` ancora `enabled=false`, `rights_status=PENDING`, 0 grant PRICE APPROVED. Gate globale live OFF. Nessun prezzo scaricato.
- CI per i commit Lidl in corso; attendere il run sul commit più recente prima di considerare la tranche validata.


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


### Gate ALDI specifico

- Aggiunto test `aldiSourceRequiresAldiScopedGrantBeforeAnyEndpointInvocation`: verifica che l'orchestratore richieda il grant retailer-scoped `aldi` e non invochi l'adapter se il registro diritti nega l'autorizzazione.
- Backend CI 52284359673 SUCCESS sul commit `aa7a143ad76a9029699ef90b17484f3441ed86da`.
- Il test usa un adapter controllato e non esegue richieste HTTP al servizio ALDI. La fonte in Neon resta PENDING/disabilitata e il gate globale OFF.
- DAT-039 Superato come prova automatica di denial; DAT-036 resta bloccato per la creazione del record store geograficamente verificato e la conferma di applicabilità del prezzo.


### Finalizzazione test gate ALDI — 28/12/2026

- Backend CI run 52284359673 sul commit `aa7a143ad76a9029699ef90b17484f3441ed86da` conclusa SUCCESS (job verify completato).
- Test `aldiSourceRequiresAldiScopedGrantBeforeAnyEndpointInvocation` prova che l'orchestratore passa il retailer scope `aldi` al rights checker e non invoca il connector quando il grant non è APPROVED.
- Render deploy `dep-dcp4cbbbc2fs73951qg0` per lo stesso commit è LIVE alle 11:22:46Z. Startup log conferma Flyway validate 6 migrations e schema version 6 up to date.
- DAT-039 Superato come test automatico negativo; nessuna richiesta HTTP ALDI è stata eseguita.


### Chiarimento copertura test diritti ALDI

Il test DAT-039 è un test unitario dell'orchestratore con un rights checker stub che nega la richiesta. Dimostra la propagazione dello scope `aldi` e che il connector non viene invocato in caso di denial; non è un test d'integrazione del `SourceRightsAuthorizer` contro Neon/PostgreSQL. Il test d'integrazione reale resta DAT-041 Da eseguire. In ogni caso il registro Neon attuale mostra la fonte PENDING e zero grant PRICE APPROVED.


## Stato aggiornato — demo map-first e rights integration (28/12/2026)

- La schermata mobile ora avvia automaticamente la ricerca dei punti vendita verificati, purché l'URL backend sia presente nella build. Il primo avvio mostra quindi il catalogo negozi e la mappa invece di una mappa vuota; la ricerca prezzi resta separata.
- Commit mobile: 8c964f91ec54c9c48cab24b7dc678518e1e65674. CI non ancora acquisita al momento dell'aggiornamento; build Android nativa e prova su device non eseguite.
- Backend: aggiunto SourceRightsAuthorizerPostgresTest con PostgreSQL reale in CI. Copre denial per grant PENDING e mancata chiamata adapter, poi autorizzazione per grant APPROVED con scope retailer, FETCH/DISPLAY, territorio IT, finalità PRIVATE_TEST ed evidenza completa.
- Commit backend finale: 075b2cc7f760cb4f8db36ca6fd3b5782899675df; Backend CI run 52285187418 ancora queued. Render deploy dep-dcp4eog2206s73bl72gg LIVE; startup Quarkus confermato, Flyway 6/6 validate e schema v6 up to date.
- La prova PostgreSQL è isolata e usa record temporanei in CI. Neon Validation non è stato modificato: ALDI, Lidl ed Esselunga restano PENDING/disabilitate, zero grant PRICE APPROVED; gate globale live OFF.
- Il catalogo attualmente contiene quattro Carrefour Express verificati nell'area Milano. Non vengono aggiunti ALDI H371 o altri negozi finché coordinate e applicabilità non sono documentate.
- Stato prodotto: la demo può dimostrare mappa, ricerca negozi, filtri e dettaglio dei punti vendita verificati. La ricerca prezzi live resta correttamente indisponibile fino al superamento di G1; non mostra dati fittizi.
- TER-05 resta 12%, avanzamento complessivo 38%. Non si aumenta la percentuale sulla sola presenza del test o del codice in attesa di CI.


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


### Mobile — gestione errori catalogo negozi (28/12/2026)

- Commit mobile 4a1a31af67e15993a084183973e18efe50854430: la ricerca nearby espone ora errorCode e requestId nelle risposte HTTP non-2xx; le eccezioni di rete sono classificate NETWORK_ERROR. La UI può quindi distinguere un errore dal risultato legittimo di zero negozi.
- La CI del commit è in attesa di acquisizione; nessun esito dichiarato.


### APK demo pipeline e diagnostica catalogo — 28/12/2026

- Mobile CI commit 6b4908f390b4676a8ac30a92125de2c95e20f2b4: aggiunti EXPO_PUBLIC_API_BASE_URL Validation a livello job e upload-artifact del file app-release.apk (artifact teresia-android-release, retention 14 giorni). Run 52290886906 è in corso nella fase Gradle assembleRelease; non dichiarare l'APK disponibile prima del completamento dell'upload.
- Mobile commit successivo 4a1a31af67e15993a084183973e18efe50854430 migliora la diagnostica della ricerca nearby: HTTP non-2xx riporta codice/request ID; rete non raggiungibile produce NETWORK_ERROR. CI run 52290969572 è in corso; sarà questo il commit da preferire per la build finale.
- La guida DEMO_GUIDE.md contiene il link diretto alla run CI e la procedura di download dell'artifact. MOB-013 verifica download/installazione APK, MOB-014 verifica gli stati errore del catalogo.
- Nessuna modifica alle autorizzazioni fonti o ai prezzi live. Nessun incremento percentuali finché la build/artifact e la prova sul dispositivo non sono verificate.


### Fix icona launcher Android — 29/12/2026

- Causa verificata: `app.config.ts` non configurava `icon` né `android.adaptiveIcon`; inoltre il repository non conteneva asset PNG. Android mostrava quindi l'icona predefinita Expo.
- Correzione su `teresia-mobile/main`: master SVG `cf8e51306cb66627479795971e4122d52ad9892c`; generatore `b3036e8148804763dd89f3d8fe1f295661e4def0`; configurazione Expo `31da70b1c5f336b604318d5cdfa35cb2641205ec`; postinstall Sharp `3e30e7a867ea2ac37c0161e2f5a4fa3b484fa687`.
- `npm install` genera `assets/icon.png` e `assets/adaptive-icon.png`; Expo usa il primo come icona principale e il secondo come foreground adaptive con sfondo navy `#061943`.
- Mobile CI run `52482198081` sul commit `3e30e7a` è in corso, attualmente in Install dependencies. Non dichiarare ancora superata la build nativa né la verifica sul telefono.
- Per la verifica finale servirà installare l'APK nuovo con `adb install -r`; la cache launcher può richiedere un aggiornamento/reinstallazione dell'app.

- Hardening successivo: commit mobile `808d250ab4c1697fbdf6ff3219307eb26d765be0` usa `fileURLToPath`/`path.join` nello script, evitando percorsi `file:` non portabili su Windows. Run CI `52482345491` queued per il commit più recente; run `52482212572` sul commit precedente ha già superato Install dependencies, TypeScript, Expo Doctor, export Android e Expo prebuild; Gradle è ancora in corso.
