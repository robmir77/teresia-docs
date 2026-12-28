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
- Conseguenze: la discovery delle fonti precede l'implementazione degli adapter live.

## ADR-006 — Database, hosting, mappe e geocoding

- Stato: Parzialmente accettata
- Contesto: la scelta influenza costi, query geografiche, deploy e manutenzione.
- Decisione: per l'ambiente dedicato Fase 1 usare Neon PostgreSQL 17 + PostGIS in AWS eu-central-1 e Render Web Service in Frankfurt per il backend Quarkus Java 21. Repository e deploy su main; piano Render Free per il pilot tecnico iniziale.
- Conseguenze: la connessione DB usa TLS e credenziali riservate in variabili ambiente Render. La compatibilità geografica PostGIS 3.5.7 è stata verificata. Il piano Free può sospendere il servizio dopo inattività e non è una configurazione di produzione; prima del pilot commerciale rivalutare piano, backup, retention, costi e osservabilità.
- Restano aperte: provider mappe, geocoding, routing, copertura e diritti delle fonti retail.

## ADR-007 — Area geografica del primo pilot

- Stato: Accettata
- Contesto: la discovery delle fonti e la validazione del prodotto richiedono un territorio concreto.
- Decisione: il primo pilot di Teresia sarà focalizzato su Milano e hinterland.
- Conseguenze: la discovery dovrà definire i comuni inclusi e misurare la copertura reale per insegna, punto vendita e fonte. La scelta dell'area non implica che i dati siano già disponibili o che tutte le catene siano coperte.

## ADR-008 — Offerte recuperate live e non persistite

- Stato: Accettata
- Contesto: l'obiettivo di prodotto è mostrare le offerte aggiornate disponibili presso le fonti, senza mantenere un archivio locale che possa diventare obsoleto.
- Decisione: backend Quarkus interroga le fonti ufficiali o provider autorizzati al momento della richiesta; normalizza i risultati in memoria e li restituisce al mobile. Teresia non persiste offerte, prezzi promozionali, volantini o snapshot delle risposte e non usa cache persistente delle offerte.
- Dati persistenti ammessi: anagrafiche retailer e punti vendita, configurazioni e metadati delle fonti, dati account/preferenze e soli metadati tecnici/metriche minimizzati. I preferiti alle offerte, se implementati, memorizzano solo riferimenti stabili e vengono risolti nuovamente sulla fonte.
- Conseguenze: dipendenza da disponibilità, latenza, limiti e freschezza delle fonti; occorrono timeout, circuit breaker, risultati parziali dichiarati, timestamp di verifica e test che provino l'assenza di persistenza. La freschezza effettiva non può superare quella pubblicata dalla fonte.
- Alternative considerate: catalogo locale aggiornato tramite ingestion; cache persistente; entrambe respinte per il requisito di prodotto attuale. Un'eventuale cache effimera in memoria richiederà una nuova decisione esplicita.

## ADR-009 — Ricerca prodotto e mappa prezzi come esperienza primaria

- Stato: Accettata
- Contesto: la funzione centrale richiesta per Teresia è trovare il prezzo conveniente di un prodotto nei supermercati vicini, con un'esperienza simile ai navigatori che confrontano i prezzi dei distributori di carburante.
- Decisione: la schermata principale è map-first e parte dalla ricerca di un prodotto. I risultati live sono visualizzati su una mappa con marker dei punti vendita e prezzi verificati; l'utente può confrontare e ordinare per prezzo o distanza, selezionare un negozio e aprire il dettaglio dell'offerta e le indicazioni stradali. La ricerca supporta prodotto generico, marca e variante quando identificabili.
- Conseguenze: UX, API e modello transitorio devono essere progettati intorno alla ricerca geolocalizzata e ai marker prezzo. Il confronto è consentito solo tra prodotti/formati equivalenti e condizioni esplicite. I prezzi restano risultati live non persistiti secondo ADR-008. La copertura e la disponibilità dipendono dalle fonti autorizzate.


## ADR-010 — Flusso UX e modello dati prima del bootstrap applicativo

- Stato: Accettata
- Contesto: la funzione map-first richiede flussi, stati di errore/parzialità e regole di comparabilità chiari; la strategia live esclude un catalogo offerte persistente.
- Decisione: mantenere UX_FLOWS.md e DATA_DICTIONARY.md come specifiche canoniche del primo verticale. La definizione UX e del modello concettuale procede in parallelo alla qualificazione delle fonti. Il bootstrap tecnico e i contratti API possono iniziare con adapter mock/test, ma nessuna interrogazione commerciale automatizzata parte prima del gate G1.
- Conseguenze: si può avanzare sul codice infrastrutturale e sul prototipo senza violare i diritti sulle fonti; i contratti commerciali specifici restano subordinati alla qualificazione dei provider.


## ADR-011 — Fondazioni mobile e backend per il primo prototipo

- Stato: Accettata per il prototipo MVP
- Contesto: occorre implementare presto la schermata map-first e le API senza vincolare il prodotto a fonti commerciali non ancora autorizzate.
- Decisione: backend Quarkus 3.40 LTS su Java 21; mobile Expo SDK 58 / React Native 0.88; mappa tramite react-native-maps (Apple Maps su iOS e Google Maps su Android con chiave Android protetta e limitata). Le prime route API sono fail-closed e restituiscono 503 finché non sono configurati catalogo punti vendita e fonti live autorizzate. Il client non memorizza offerte.
- Conseguenze: il prototipo può essere compilato e verificato senza dati commerciali; per il rilascio Android occorre configurare una chiave Google Maps con restrizioni su package e firma. Provider di geocoding e costi/termini cartografici restano da qualificare prima del pilot.
- Alternative: MapLibre con provider tile dedicato; rinviato per ridurre la complessità del primo prototipo, da rivalutare prima del pilot se costi o requisiti di portabilità lo richiedono.


## ADR-012 — Modello geografico del catalogo punti vendita

- Stato: Accettata (scelta tecnologica e provider Fase 1)
- Contesto: Teresia deve mantenere un'anagrafica stabile dei retailer e dei singoli negozi e cercare i negozi entro un raggio geografico senza archiviare offerte o prezzi.
- Decisione: adottare PostgreSQL come modello relazionale e PostGIS come estensione geografica. Le coordinate WGS84 (latitudine/longitudine) sono la fonte leggibile e interoperabile; le query di prossimità usano `geography(Point, 4326)` e indice GiST. Per l'ambiente dedicato Fase 1 il provider è Neon PostgreSQL 17 in AWS eu-central-1; PostGIS 3.5.7 è stato installato e verificato. Il backend è ospitato su Render Frankfurt. Backup/retention e verifica end-to-end della connettività restano da completare.
- Integrità: retailer/insegna, operatore legale e store fisico sono concetti distinti. Un negozio non è pubblicabile come verificato senza indirizzo e coordinate con provenienza; immagini/loghi richiedono un riferimento ai diritti. Nessun seed dimostrativo o coordinate inventate.
- Conseguenze: migrazioni versionate; query ST_DWithin e ordinamento per distanza; import catalogo solo da fonti lecite/accordi o inserimento manuale verificato. Le offerte rimangono transitorie secondo ADR-008.
- Alternative: database relazionale senza estensione geografica (calcolo applicativo), scartato come soluzione primaria per il catalogo; motore geospaziale separato, non necessario per l'MVP.


## ADR-013 — Valutazione separata di mappe, geocoding e routing

- Stato: Proposta — non approvata per produzione
- Contesto: Teresia deve visualizzare una mappa, geocodificare gli indirizzi dei negozi in un catalogo condiviso persistente e, in seguito, mostrare distanze/percorsi stradali. I termini dei provider possono limitare conservazione, redistribuzione e uso dei risultati su mappe di terzi; l'app opera nel SEE.
- Decisione proposta: mantenere `react-native-maps` per il prototipo e sottoporre Geoapify a una prova tecnica controllata come candidato prioritario per geocoding e routing. Non utilizzare il Nominatim pubblico o i tile OSM pubblici per geocoding/tiles massivo o produzione commerciale. Non usare Google Geocoding/Routes come fonte del catalogo persistente condiviso senza una revisione legale dei termini SEE.
- Conseguenze: prima di approvare il provider occorre testare copertura e precisione su un campione di indirizzi autorizzati, verificare la licenza effettiva di memorizzazione/visualizzazione, attribution, rate limit, SLA, costi e segreti server-side. Nessuna API key o dato geocodificato viene aggiunto in questa fase.
- Alternative considerate: Google Maps Platform (forte integrazione SDK ma restrizioni SEE su uso/caching dei contenuti geocoding/routing); Mapbox (buone quote Maps/Directions, ma Permanent Geocoding senza free tier e con limiti di redistribuzione); MapTiler (tile provider commerciale, ma richiede piano Flex per uso commerciale secondo pricing pubblicato).
- Evidenze: `MAP_PROVIDER_EVALUATION.md` con fonti ufficiali e limiti della ricognizione.


## ADR-014 — Direzione visiva iniziale di Teresia

- Stato: Accettata come direzione creativa; implementazione tecnica da completare.
- Contesto: l'app necessita di un'identità riconoscibile e di una UI coerente tra tutte le schermate.
- Decisione: adottare uno stile fresco e giocoso. Il concept approvato usa un carrello della spesa integrato con un pin geografico, palette blu navy/verde/arancione/bianco e wordmark Teresia. La splash screen riprende lo stesso linguaggio visivo e lo slogan “Trova. Confronta. Risparmia.”.
- Conseguenze: il concept generato resta il riferimento creativo. Prima dell'integrazione occorre produrre asset separati e adatti alle specifiche Android/iOS. Prima di uniformare le schermate occorre definire e approvare un design system completo (token, tipografia, spaziature, componenti, stati, accessibilità e regole responsive).
- Limiti: il mockup composito generato non è l'icona finale pronta per il bundle e non prova l'avvenuta integrazione nell'app.


## ADR-015 — Rendering cartografico gratuito per il pilot Teresia

- Stato: Accettata per Fase 1/pilot tecnico; soggetta a verifica su dispositivo e monitoraggio disponibilità.
- Contesto: l'utente ha richiesto di non attivare Google Billing e di non introdurre costi cartografici obbligatori. Il prototipo utilizzava `react-native-maps` con Google Maps SDK Android e chiave API.
- Decisione: sostituire il rendering con `@maplibre/maplibre-react-native` 11.5.2 e usare l'istanza pubblica OpenFreeMap con stile Positron (`https://tiles.openfreemap.org/styles/positron`). Rimuovere la dipendenza da `GOOGLE_MAPS_ANDROID_API_KEY` e il plugin `react-native-maps`. Mantenere Expo Location per il consenso/recupero posizione e le API backend/PostGIS esistenti per negozi e distanze.
- Costi e termini: OpenFreeMap dichiara istanza pubblica gratuita, nessun limite pubblicato a richieste/visualizzazioni, uso commerciale consentito e nessuna API key/registrazione; il servizio è as-is, best-effort, senza SLA né garanzia di continuità. Questa ADR non garantisce costo zero per hosting, database, geocoding, routing o altri componenti Teresia.
- Conseguenze tecniche: MapLibre contiene codice nativo e non funziona in Expo Go; è necessario rigenerare il progetto Android con Expo Prebuild e compilare un nuovo APK. Attribution viene gestita da MapLibre. La UI deve mantenere utilizzabile l'elenco anche se il servizio cartografico non è raggiungibile.
- Confini: questa ADR riguarda solo il rendering della mappa. Geocoding e routing restano separati secondo ADR-013; non viene introdotto alcun servizio di geocodifica.
- Evidenza implementativa: teresia-mobile/main commit `6af9c5fe8f9c429f8ffc29d952170b30c3d256ea`; CI e verifica device da completare con MOB-011.
- Fonti: https://maplibre.org/maplibre-react-native/docs/setup/expo/ ; https://openfreemap.org/ ; https://openfreemap.org/tos/ .


## ADR-016 — Teresia Price Engine proprietario

- Stato: Accettata.
- Contesto: l'obiettivo originario di Teresia è offrire ricerca e confronto prezzi tramite un servizio sviluppato e controllato dal progetto, evitando una dipendenza strutturale da aggregatori esterni.
- Decisione: Teresia possiede il dominio prodotto, il matching, la normalizzazione prezzi/offerte, il motore di ricerca e ranking, le API e i connettori retailer. Ogni insegna/operatore avrà un adapter interno separato dietro un contratto provider-neutral. Aggregatori o fornitori terzi, se mai utilizzati, sono solo sorgenti opzionali e sostituibili, non il motore centrale.
- Acquisizione: sono ammessi solo canali autorizzati (API/feed/accordi/export o import manuale con diritti adeguati). Nessuno scraping generico, bypass di protezioni o riutilizzo automatico di contenuti pubblici senza licenza.
- Matching: GTIN/EAN esatto; in assenza di GTIN, fallback deterministico su nome, marca e quantità/unità normalizzate. Nessun merge fuzzy automatico; conflitti e dati incompleti restano irrisolti.
- Prezzi: mantenere ADR-008 come default Fase 1, con risultati live/transitori e senza persistenza locale. Ogni futura cache o archiviazione richiede diritti specifici e una nuova decisione.
- Geografia: una quotazione viene associata a un negozio fisico solo con identificativo e applicabilità di filiale esatti e verificati; prezzi online/CAP/nazionali non sono mappati a una filiale.
- Conseguenze: il gate G1 resta obbligatorio per ciascuna fonte e ciascun uso. La presenza di una chiave o un endpoint tecnicamente accessibile non costituisce autorizzazione. Il motore può progredire indipendentemente dal completamento commerciale dei connettori.
- Riferimento: `PRICE_ENGINE_ARCHITECTURE.md`; primo componente `ProductIdentityMatcher` nel backend commit `08cd48f268308b856ef9154e620ca08c1955dc3e`, con verifica della cifra di controllo GTIN; CI finale in attesa.
