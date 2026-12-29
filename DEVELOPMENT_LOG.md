# Teresia — Development Log

## 2026-12-27 — Avvio progetto

- Scelto il nome Teresia, ispirato a Teresa, ideatrice del prodotto.
- Creati i repository GitHub:
  - https://github.com/robmir77/teresia-docs
  - https://github.com/robmir77/teresia-backend
  - https://github.com/robmir77/teresia-mobile
- Verificati i metadati dei repository: tutti hanno `main` come branch predefinito e risultavano inizialmente vuoti.
- Avviata la documentazione-first baseline.
- Pubblicati README, Product Vision, PRD, Architecture, Master Plan, Project Status, Testbook e Decision Log.
- Nessuna implementazione applicativa o infrastruttura è stata avviata.
- Prossimo focus: discovery delle fonti dati, validazione del PRD e definizione del pilot geografico/insegne.

## 2026-12-27 — Definizione area del pilot

- Confermata Milano e hinterland come area geografica del primo pilot.
- Aggiornati PRD, Master Plan, Project Status e Decision Log.
- La delimitazione dei comuni e delle insegne resta subordinata alla verifica della copertura delle fonti e dei relativi diritti.
- Prossimo focus: discovery documentata delle fonti ufficiali/partner e matrice di copertura; nessuna acquisizione automatizzata avviata.

## 2026-12-27 — Estensione discovery insegne Milano

- Estesa la ricognizione a Conad, Eurospin, PAM, Tigros e Coop, oltre alle cinque insegne già censite.
- Rilevate pagine ufficiali con selezione del negozio e volantini/offerte; per alcune catene sono state individuate schede di punti vendita a Milano.
- Coop resta da attribuire con precisione alla cooperativa/operatore territoriale.
- Aggiunto DAT-004 al Testbook per verificare condizioni loyalty, limiti territoriali e negozi esclusi.
- Nessuna fonte è ancora autorizzata per acquisizione o redistribuzione; G1 resta aperto.

## 2026-12-27 — Qualificazione delle fonti

- Estesa la documentazione Conad con esempi di negozi milanesi che indicano cooperative differenti; la titolarità va quindi verificata per singolo punto vendita/operatore.
- Aggiunta evidenza ufficiale Tigros per applicabilità territoriale di alcune offerte a Milano via Novara.
- Creato SOURCE_PARTNER_QUALIFICATION.md con checklist standard per diritti, schema dati, copertura, SLA, costi e approvazione G1.
- G1 resta aperto: nessun contratto, feed o permesso di redistribuzione è stato ottenuto o verificato.

## 2026-12-27 — Decisione offerte live senza persistenza

- Registrata ADR-008: il backend Quarkus interroga le fonti autorizzate al momento della richiesta; i risultati sono normalizzati in memoria e restituiti al mobile.
- Esclusa la persistenza di offerte, prezzi promozionali, volantini e snapshot; nessuna cache persistente delle offerte.
- Distinti i dati persistenti ammessi (retailer, negozi, configurazioni fonti, preferenze utente e metadati tecnici minimizzati) dai DTO commerciali transitori.
- Aggiornati PRD, Architecture, Master Plan, Project Status e Testbook.
- Aggiunti test DAT-002 (interrogazione live), DAT-005 (freschezza/indisponibilità) e DAT-006 (non persistenza), oltre all'aggiornamento dei test mobile/E2E.
- Nessuna integrazione live è stata avviata: G1 resta aperto in attesa di diritti e canali tecnici verificati.

## 2026-12-27 — Funzione primaria map-first

- Definita la ricerca prodotto con risultati su mappa dei supermercati vicini e prezzi live come esperienza centrale di Teresia, sul modello dei navigatori per il confronto dei prezzi carburante.
- La schermata principale parte dalla ricerca prodotto; i marker mostrano i prezzi disponibili per punto vendita e consentono confronto per convenienza/distanza, apertura della scheda negozio e dettaglio offerta.
- Aggiunti FND-011 e FND-012 al PRD, endpoint candidato per risultati mappa e casi MOB-003, API-003 ed E2E-002 al Testbook.
- Aggiornati architettura, Master Plan e stato progetto. La decisione è documentale: nessuna UX o API è ancora implementata.


## 2026-12-27 — Avvio definizione del verticale map-first

- Creati UX_FLOWS.md e DATA_DICTIONARY.md su main.
- Formalizzati flusso primario ricerca prodotto → interrogazione live → mappa prezzi → scheda negozio → navigazione, inclusi stati parziali, errori, posizione manuale e condizioni promozionali.
- Formalizzata la separazione tra anagrafiche/configurazioni persistenti e DTO commerciali transitori; esclusi esplicitamente snapshot, tabelle offerte e cache persistente.
- Aggiornati Master Plan, Project Status, Testbook e Decision Log (ADR-010).
- La specifica concettuale può avanzare in parallelo alla qualificazione delle fonti; G1 resta bloccante per le interrogazioni commerciali reali.
- Prossimo step: definire OpenAPI preliminare e selezionare provider cartografico/geocoding e database metadati; quindi bootstrap Quarkus/Expo e CI su main.


## 2026-12-27 — Primo contratto API map-first

- Creato openapi/teresia-v1.yaml su main con endpoint preliminari GET /offers/map e GET /stores/nearby.
- Definiti risultati mappa, prezzi, condizioni, timestamp di verifica, stato delle fonti, completezza e casi di errore.
- Aggiunto API-004 al Testbook per validazione automatica della specifica OpenAPI.
- Il contratto è preliminare: non esiste ancora implementazione backend e non sono state collegate fonti commerciali.


## 2026-12-27 — Bootstrap tecnico backend e mobile

- Creato su main lo scaffold backend Quarkus 3.40 LTS / Java 21 con REST JSON, health check, endpoint preliminari /api/v1/offers/map e /api/v1/stores/nearby e test iniziali.
- Le route restituiscono 503 esplicito finché non sono disponibili fonti live autorizzate e catalogo punti vendita; nessun dato commerciale dimostrativo viene generato.
- Creato su main lo scaffold Expo SDK 58 / React Native 0.88 con react-native-maps, expo-location, ricerca prodotto, mappa centrata sul pilot Milano, marker per risultati API e pannello di stato.
- La posizione viene richiesta solo su azione dell'utente; la ricerca non salva offerte o prezzi in storage locale.
- Aggiunte workflow CI GitHub Actions per backend e mobile; esecuzione reale delle pipeline ancora da verificare dopo installazione/build.
- Registrata ADR-011 per le versioni e la scelta cartografica del prototipo. Il geocoding e i costi/termini dei provider restano aperti.


## 2026-12-27 — Prima verifica CI

- Backend CI run 52179537529 completata con esito success; build Maven e test Quarkus/RestAssured superati. API-005 marcato Superato.
- Prima run mobile fallita nella fase setup-node perché il caching npm richiedeva un lockfile non ancora presente; non è un errore del codice applicativo.
- Rimosso il caching npm dal workflow mobile; la nuova run deve ancora completarsi.

- Mobile CI run 52179858918: installazione dipendenze e TypeScript superati; Expo Doctor ha segnalato versioni non allineate (TypeScript, @types/react, React Native). Aggiornate le versioni nel package.json secondo Expo SDK 58; run 52179944514 in attesa di esito.

- Mobile CI run 52179944514 completata con esito success: installazione dipendenze, TypeScript ed Expo Doctor superati. Backend CI run 52179537529 già verde. OPS-002 marcato Superato. Build native Android/iOS e deploy restano da eseguire.


## 2026-12-27 — Distanza e immagine punto vendita

- Esteso il prototipo mobile per calcolare la distanza dei negozi dalla posizione GPS autorizzata; in assenza di GPS usa il centro della mappa e lo dichiara.
- Aggiunto ordinamento dinamico per prezzo o distanza, mantenendo visibili entrambi i valori nei risultati.
- Aggiunta miniatura remota del punto vendita tramite imageUrl facoltativo, con fallback a iniziale in caso di URL assente o errore.
- La distanza di fallback usa Haversine ed è in linea d'aria: non viene presentata come distanza stradale. Routing e tempi di percorrenza restano subordinati a un provider dedicato.
- Aggiornati OpenAPI, PRD, UX_FLOWS, DATA_DICTIONARY e Testbook (MOB-005, MOB-006, API-006).
- Le immagini sono visualizzate solo quando la fonte e i relativi diritti sono verificati; nessuna immagine commerciale viene copiata in storage locale.

- Esteso il contratto OpenAPI con distanceType (straight_line/route) e imageUrl opzionale per StoreSummary; aggiornato il dizionario dati per distinguere distanza lineare e percorso.

- Mobile CI run 52180577761 completata con esito success: installazione dipendenze, TypeScript, Expo Doctor, export JavaScript Android e audit dipendenze di produzione superati. Il controllo automatico copre la compilazione JS, non sostituisce la build nativa o il test su dispositivo.


## 2026-12-27 — Avvio fondazioni e catalogo punti vendita

- Avviata la tranche TER-03/TER-04 su `main`, senza creare branch aggiuntivi e senza deploy.
- Verificata la baseline documentale e il POM/configurazione Quarkus; la prima implementazione backend va ancora ispezionata/realizzata prima di dichiarare disponibili le API catalogo.
- Formalizzata ADR-012: PostgreSQL + PostGIS per anagrafiche e ricerca geografica; il provider gestito resta da selezionare.
- Esteso il modello Store con operatore locale, indirizzo normalizzato, coordinate WGS84, provenienza/verifica, accuratezza, stato e metadati diritti immagine.
- Esteso il contratto OpenAPI con dettaglio store, filtro insegna e metadati geografici.
- Aggiunti API-007/008/009 e DAT-008 al Testbook; tutti da eseguire. Nessun catalogo reale caricato e nessuna coordinata inventata.
- G1 resta aperto: nessuna interrogazione o acquisizione automatizzata di contenuti retail senza autorizzazione.


## 2026-12-27 — Prima implementazione catalogo PostGIS

- Aggiunte dipendenze Quarkus JDBC PostgreSQL e Flyway; configurazione datasource via variabili d'ambiente senza fissare il provider gestito.
- Aggiunta migrazione V1 con `catalog_sources`, `retailers` e `stores`, vincoli su coordinate, stati e diritti immagini, trigger per derivare il punto geografico PostGIS e indice GiST.
- Aggiunti repository JDBC e API GET `/api/v1/stores/nearby` e GET `/api/v1/stores/{storeId}`. La ricerca usa ST_DWithin, distanza ST_Distance, filtra fonti non approvate/disabilitate e negozi non attivi.
- Aggiunti test di integrazione per ricerca vicina, dettaglio e coordinate non valide; CI configurata con servizio PostgreSQL/PostGIS.
- Commit backend della tranche: migration `5d509b0`, DTO/repository/resource `c87dcaa`–`fe6ca71`, test `3305ed6`; workflow CI run 52181583931 in coda al momento dell'aggiornamento.
- Nessun dato reale o seed demo inserito. Nessun endpoint di scrittura pubblico aggiunto. Import catalogo e verifica fonti/coordinate restano il passo successivo.

- Prima CI del catalogo ha rilevato la duplicazione della route `/api/v1/stores/nearby` perché esisteva già `it.teresia.api.StoresResource`; integrata la nuova logica nella risorsa esistente e rimossa la risorsa duplicata. La correzione è su main; esito CI del commit correttivo ancora da acquisire.

- Backend CI run 52181870792 completata con esito success: compilazione Quarkus, migrazione PostGIS/Flyway e test di integrazione catalogo superati sul commit 809832a. Il primo tentativo aveva evidenziato una route duplicata; la logica è stata integrata nella risorsa StoresResource esistente e la duplicazione rimossa.
- Aggiunto un ulteriore test per il filtro insegna (commit ec00aa3); la relativa CI deve ancora concludersi. Il success CI 52181870792 non include questo test aggiuntivo.

- Backend CI run 52182018520 completata con esito success sul commit ec00aa3: build Maven, migrazione PostGIS/Flyway e test d'integrazione per nearby, dettaglio, validazione coordinate, filtro insegna e fonti non approvate superati. API-007/008/009/010/011/012 aggiornati a Superato nel Testbook.

## 2026-12-27 — Provisioning infrastruttura dedicata Fase 1

- Creato progetto Neon dedicato teresia-fase1 nella regione AWS eu-central-1, PostgreSQL 17, branch main, database teresia e ruolo applicativo teresia_app. Project ID: late-star-34855323.
- Installata e verificata l'estensione PostGIS 3.5.7 tramite PostGIS_Full_Version(). Nessun dato di negozi demo inserito.
- Aggiunto Dockerfile multi-stage Java 21/Quarkus fast-jar su teresia-backend, commit 8113d6dbbfd6d316669bb264516afd8247208531.
- Creato servizio Render teresia-backend in Frankfurt, collegato a GitHub robmir77/teresia-backend, branch main, auto-deploy su commit, piano Free. Service ID srv-dcop7a2vcj2c7398b4s0.
- Configurati in Render DB_USERNAME e DATABASE_JDBC_URL. Il trasferimento automatico di DB_PASSWORD dal connettore Neon al connettore Render è stato bloccato dai controlli di sicurezza; il segreto va inserito manualmente nella sezione Environment del servizio Render. Non è stato scritto nel repository o nei log.
- Prima build Render avviata con deploy dep-dcop7aavcj2c7398b670; non dichiarata LIVE finché password, deploy e health check non sono verificati.
- Testbook: OPS-003 superato; OPS-004 bloccato in attesa del segreto e della verifica runtime.

- Verifica successiva Render: la build Docker/Maven è terminata con BUILD SUCCESS, ma il primo avvio Quarkus è fallito perché il deploy era partito prima del salvataggio di DB_USERNAME e DATABASE_JDBC_URL; i log riportano datasource disattivato per URL non impostato. Le variabili non segrete sono ora salvate per i deploy successivi; completare DB_PASSWORD nel Dashboard e ridistribuire.


## 2026-12-27 — Deploy Render e collegamento Neon verificati

- Reimpostata la password del ruolo applicativo `teresia_app` nel progetto Neon dedicato; la nuova credenziale è stata inserita direttamente in Render, senza transitare in chat o repository.
- Deploy Render `dep-dcopcbkipgvc7389t340` completato con esito `succeeded`; il servizio `teresia-backend` risulta LIVE.
- I log runtime confermano connessione a PostgreSQL 17.12, validazione e applicazione della migrazione Flyway V1, avvio di Quarkus 3.40.2.1 in profilo `prod` e messaggio Render `Your service is live`.
- Verificato su Neon con query read-only: PostGIS 3.5.7; tabelle `catalog_sources`, `retailers`, `retail_operators`, `stores`, `flyway_schema_history`; indice spaziale GiST e indici di supporto presenti.
- Conteggi DB verificati: 0 retailer, 0 operatori, 0 negozi e 0 fonti. Nessun dato dimostrativo o retail non autorizzato caricato.
- Backend CI run 52182525451 superata sul commit Dockerfile `8113d6d`.
- OPS-004 marcato Superato; aggiunto OPS-007 per smoke test HTTP runtime degli endpoint health, nearby e detail, ancora da eseguire direttamente.
- Il gate G1 resta aperto: nessuna fonte retail è ancora autorizzata per interrogazione automatizzata o redistribuzione.
- Prossimo focus: smoke test API runtime, integrazione mobile del catalogo, provider mappe/geocoding/routing e configurazione backup/retention/monitoraggio.


## 2026-12-27 — Consultazione catalogo negozi nel mobile

- Aggiunta su `teresia-mobile/main` (commit `949953a`) una modalità distinta "Negozi" che interroga `GET /api/v1/stores/nearby` con origine, raggio e limite.
- La mappa mostra marker neutri per i punti vendita verificati; la lista presenta insegna, nome, indirizzo e distanza in linea d'aria. Non visualizza prezzi nella modalità catalogo.
- Aggiunta selezione del negozio e stato vuoto esplicito quando non esistono punti vendita verificati nel raggio.
- Nessun dato dimostrativo è stato introdotto; il DB continua a contenere zero negozi e zero fonti.
- Aggiunto MOB-007 al Testbook. GitHub Actions Mobile CI run 52184187664 è stata avviata sul commit e risulta in coda al momento della registrazione.
- Prossimo step: acquisire esito CI, eseguire smoke test runtime e poi testare su dispositivo; integrare punti vendita reali soltanto dopo verifica fonte/coordinate e autorizzazioni.


## 2026-12-27 — CI mobile verde e rifinitura API catalogo

- Mobile CI run 52184187664 superata sul commit `949953a`: installazione dipendenze, TypeScript, Expo Doctor, export JavaScript Android e audit dipendenze di produzione.
- Il caso MOB-007 resta da eseguire su dispositivo: la CI verifica build JS e tipi, non il rendering effettivo della mappa o le interazioni native.
- Rifinito il repository backend (commit `a961bf`): il dettaglio negozio restituisce l'operatore locale attivo coerentemente con nearby e usa il logo retailer come fallback solo se presente e autorizzato nel database.
- Aggiunto test automatico (commit `48b87cc`) che verifica il fallback logo autorizzato sia su nearby sia su detail; CI backend run 52184291826 e deploy Render automatico sono in corso.
- Aggiunto API-013 al Testbook; non segnare il caso come superato prima dell'esito CI.


## 2026-12-27 — Provider geospaziale e rifinitura catalogo

- Backend CI run 52184291826 superata sul commit `48b87cc`: aggiunto test d'integrazione per il fallback del logo retailer autorizzato in nearby e detail; API-013 marcato Superato.
- La correzione backend su `a961bf` rende coerente il campo operatore nel dettaglio e usa `retailers.logo_url` come fallback solo se il vincolo DB rights VERIFIED/reference è rispettato.
- Mobile CI run 52184187664 superata sul commit `949953a`; MOB-007 resta da provare su dispositivo.
- Pubblicata `MAP_PROVIDER_EVALUATION.md` e proposta ADR-013. Geoapify è il candidato prioritario per prova tecnica di geocoding/routing perché dichiara uso commerciale nel piano Free entro quota e possibilità di memorizzare/riutilizzare risultati secondo i propri termini. Nessun provider è approvato per produzione.
- I termini Google Maps SEE e le policy OSM pubbliche sono stati esaminati: i limiti di caching/uso con mappe rendono necessario non assumere che Google Geocoding/Routes o i servizi pubblici OSM siano idonei al catalogo condiviso persistente.
- Prossimo step: completare deploy automatico del backend aggiornato, poi smoke test runtime e prova Geoapify solo su indirizzi autorizzati/verificati.


## 2026-12-27 — Deploy backend aggiornato

- Backend CI run 52184291826 superata sul commit `48b87cc`.
- Deploy Render `dep-dcopeeeu5ums73802u4g` completato con stato LIVE.
- I log del nuovo runtime confermano connessione a PostgreSQL 17.12, Flyway V1 validata e schema aggiornato, Quarkus 3.40.2.1 avviato in profilo prod.
- Health check configurato su `/q/health`; il servizio risulta LIVE su Render.
- OPS-004 aggiornato; OPS-007 resta da eseguire per il collaudo diretto degli endpoint.


## 2026-12-27 — Baseline percentuali di avanzamento

- Introdotte in `MASTER_PLAN.md` percentuali per ogni fase TER-00…TER-10, con TER-08 trattata come fase trasversale e non conteggiata due volte nell'indicatore complessivo.
- Avanzamento complessivo iniziale: 35%, media semplice delle dieci fasi principali conteggiate. Le percentuali rappresentano deliverable completati con evidenze, non copertura del prodotto né tempo trascorso.
- Baseline per fase: TER-00 100%, TER-01 20%, TER-02 75%, TER-03 85%, TER-04 50%, TER-05 0%, TER-06 0%, TER-07 0%, TER-08 5% (trasversale), TER-09 20%, TER-10 0%.
- Allineato `PROJECT_STATUS.md` con percentuali per area. Le percentuali verranno aggiornate dopo ogni tranche solo quando cambiano le evidenze (commit, CI, deploy, test o documenti verificati).


## 2026-12-28 — Direzione visiva iniziale approvata

- Generato un concept coordinato per icona app e schermata di caricamento Teresia.
- Approvato lo stile fresco e giocoso, con simbolo carrello della spesa + pin geografico e palette navy, verde, arancione e bianco.
- Approvato il concept della splash screen con wordmark Teresia e slogan “Trova. Confronta. Risparmia.”.
- Il risultato generato è un mockup di presentazione, non un asset app pronto: icona quadrata pulita, varianti adaptive Android/iOS e splash screen devono ancora essere esportate e verificate separatamente.
- Nuova attività da pianificare: definire un design system coerente per tutte le schermate prima di applicare modifiche diffuse alla UI.
- Nessuna modifica al codice mobile, nessun asset integrato e nessuna variazione delle percentuali di avanzamento in questa tranche.


## 2026-12-28 — Prima tranche design system Teresia

- Estesa la specifica `VISUAL_IDENTITY.md` con palette, tipografia, spaziatura, raggi, componenti, regole UX e accessibilità.
- Aggiunto `src/theme/tokens.ts` nel mobile con token colore, spaziatura, raggi e tipografia (commit `dd23fe8`).
- Applicata la palette condivisa alla schermata map-first in `App.tsx` (commit UI `637c4ac`, correzione riferimenti token `e17d295`).
- Modifiche limitate alla presentazione; logica API, geolocalizzazione, ricerca, ordinamento e selezione lasciate invariate.
- Avanzamento visuale preliminare 40%; da verificare CI e rendering nativo prima di aumentare la percentuale.
- Asset launcher/splash separati, component library, accessibilità completa e restyling globale restano aperti.

- Mobile CI run 52185738724 sul commit `e17d295` conclusa con esito `success`; TypeScript/Expo Doctor/export Android della pipeline sono superati. Il test manuale su device resta aperto.


## 2026-12-28 — Componenti UI riutilizzabili

- Creato `src/components/ui.tsx` con `ActionButton`, `BrandMark` e `StatusTag`.
- Refactoring di `App.tsx`: pulsanti Cerca prezzi/Negozi, marchio e badge stato ora usano componenti condivisi.
- Aggiunti ruoli/etichette/stati accessibili ai pulsanti.
- Commit mobile: `3066f814726337d87552f4e1270ddf7726c04a2c` e `2c6e186c34874ab3868d64721473ea6bce0aea42`.
- CI relativa ai due commit risultava queued al controllo; nessun esito verde ancora registrato.
- Avanzamento visuale 50%; nessuna modifica a API o flussi dati.


## 2026-12-28 — Verifica CI e componente ordinamento condiviso

- Verificata Mobile CI run `52186039976`: job `verify` concluso `success`; TypeScript, Expo Doctor, export Android e audit dipendenze produzione superati.
- Creato `ChoiceChip` in `src/components/ui.tsx`, con ruolo button, stato selected e stile attivo condiviso.
- Integrato in `App.tsx` per i selettori Prezzo e Distanza.
- Commit: `e345eb9191b42f933fff6ce8a46004a461aab6b0` e `db476f1e4d69b91ca7ff748e9688a3a31d6e6270`.
- La CI dei nuovi commit è in attesa di verifica; nessun test su dispositivo è stato dichiarato superato.


- Mobile CI run `52186654519` completata con esito `success` sui commit della tranche ChoiceChip: TypeScript, Expo Doctor, Android JavaScript export e audit dipendenze produzione superati. Test visivi e touch su dispositivo restano aperti.


## 2026-12-28 — Schede risultati e feedback inline

- Aggiunti `StoreResultCard` e `InlineStatus` a `src/components/ui.tsx`.
- Integrate schede condivise in lista catalogo negozi e risultati prezzi; mantenuti dati, distanze, prezzo e selezione, senza alterare API o logica di ricerca.
- Uniformato feedback loading e stato informativo/empty con componente accessibile e live region.
- Commit: `ca92b865871654d9819db62c8c6a28b0f390a864`, `3ccfb0a8131a54d2a403767377579dec363ec630`, `ee1ac09271d1e0912f442d23f67b8225f801f2a8`.
- CI da verificare; test visivi e touch su device restano aperti.


- La Mobile CI run `52186942862` ha evidenziato `App.tsx(401,49): TS2339 Property 'id' does not exist on type 'never'`, introdotto dal flag selezionato sulla card catalogo. Rimosso il flag non necessario: il pannello dettaglio gestisce già la selezione. Commit correttivo `d6eaf308302551aeef5e9aa839401760ac3ce6a1`; CI da riacquisire.

## 2026-12-28 — Chiusura CI tranche schede risultati

- Verificata Mobile CI run **52187006410** sul commit correttivo `d6eaf308302551aeef5e9aa839401760ac3ce6a1`: job `verify` concluso `success`.
- Installazione dipendenze, TypeScript, Expo Doctor, Android JavaScript export e audit dipendenze di produzione superati.
- La precedente run `52186942862` aveva individuato un errore TypeScript; la correzione `d6eaf30` è ora validata dalla CI.
- Aggiornato Testbook: VIS-005 con CI Superata e verifica manuale Android/iOS ancora Da eseguire.
- Percentuali invariate: design system **55%**, progetto complessivo **35%**.
- Prossima sequenza: test UI su device, smoke test HTTP runtime OPS-007, completamento asset e qualificazione fonti retail G1. Nessun deploy produzione e nessun dato retail non autorizzato.

## 2026-12-28 — Tranche layout mobile e hardening API

- Mobile `218a3718b056e315d065f8ce70c83b93253f8077`: campo ricerca a tutta larghezza, pulsanti Cerca prezzi/Negozi in riga dedicata; pannello risultati trasformato in ScrollView con altezza massima per preservare la mappa.
- Mobile `4dd4cc370d1729ab0691f7bd205c5e48a7f0b8f2`: label accessibili per ChoiceChip e StoreResultCard, hint di azione e live region per InlineStatus.
- Backend `d03b7b975ff55ae29557671e7eaf58509d02809f`: hardening parametri `/api/v1/offers/map` in linea con OpenAPI; aggiunti controlli finitezza numerica, lunghezza query, ordinamento, numero filtri retailer.
- Nessun test manuale eseguito: per decisione utente saranno consolidati a fine Fase 1. La CI automatica resta attiva sui commit.
- Nessuna fonte live attivata, nessun prezzo dimostrativo e nessun deploy produzione.
- Percentuali invariate: progetto **35%**, design system **55%**.

## 2026-12-28 — Integrazione dettaglio punto vendita mobile

- `teresia-mobile` commit `99c81f7f32c08eab09ab1111d39bdf4a68f6baaf`: chiamata a `GET /api/v1/stores/{storeId}` alla selezione di un negozio da mappa/lista; visualizzazione condizionale di telefono e sito.
- `teresia-mobile` commit `14e14e25e652a6c728177952d1e8ec37f76c424f`: protezione da race condition tra selezioni rapide tramite request counter; dati dettaglio associati all'ID del negozio corrente.
- In caso di errore il riepilogo rimane disponibile.
- Verifiche manuali rinviate a fine Fase 1 come richiesto; percentuali non modificate.

## 2026-12-28 — Filtro insegna catalogo mobile

- `teresia-mobile` commit `818fd884c6baf662886f90368ca4e053c0b49474`: introdotti filtri dinamici per insegna nella schermata catalogo, derivati dai dati API e applicati a marker e lista.
- `teresia-mobile` commit `057ba6aef56270bccbfac6220b8e9f20ed947b10`: cambio filtro invalida richieste dettaglio pendenti e resetta la selezione negozio.
- Nessuna opzione statica o negozio dimostrativo aggiunto.
- Verifiche manuali rinviate alla campagna finale Fase 1.

## 2026-12-28 — Ricognizione fonti commerciali e geospatial

- Consultata la documentazione pubblica ufficiale QBerg: QPoint FLYER dichiara monitoraggio continuativo/quasi real-time dei volantini GDO/GDS, con prodotti, prezzi e meccaniche promozionali; non risultano pubblicati nelle pagine esaminate API, licenza downstream consumer, copertura Milano o prezzi.
- Registrato QBerg come lead commerciale da contattare, non come fonte approvata. Aggiornata checklist con richieste tecniche/legali e criteri G1.
- Aggiornata valutazione Geoapify: 3.000 crediti/giorno nel Free, fino a 5 req/s; API 10 a $59/mese per 10.000 crediti/giorno; geocoding 1 credito/richiesta; verificare DPA e endpoint EU-focused `api-eu.geoapify.com`.
- Nessun account o API key creato, nessun contatto commerciale inviato, nessun dato retail acquisito. G1 resta aperto.
- Fonti ufficiali: https://www.qberg.com/soluzioni/monitoraggio-volantini/ ; https://www.geoapify.com/pricing/ ; https://apidocs.geoapify.com/docs/geocoding/ ; https://www.geoapify.com/maps-geocoding-routing-apis-gdpr-compliant-application/.

## 2026-12-28 — Rifiniture accessibilità ricerca

- Mobile commit `6030cb1457d3ca27b0a81529b92726554d347574`: input ricerca limitato a 160 caratteri, autocorrezione disabilitata e hint per screen reader; controlli raggio con label accessibili e stato selezionato.
- Aggiornati Master Plan, Project Status e Testbook; test manuali differiti a fine Fase 1.
- Percentuali invariate (35% complessivo, 55% design system); G1 resta aperto.


## 2026-12-28 — Correttezza dello stato live in mobile

- Rilevata un'incoerenza UX: il badge della ricerca prezzi mostrava sempre "LIVE", anche quando il backend restituiva 503 perché non esistono ancora fonti commerciali autorizzate.
- Corretto in mobile: "LIVE" viene mostrato solo quando una risposta valida contiene il timestamp `checkedAt`; in caso contrario viene mostrato "NON DISPONIBILE". Il catalogo continua a mostrare "CATALOGO".
- Commit mobile: `cd03f4031e3f4579b07040baac65779f5fca3153`.
- Nessun dato, fonte o prezzo simulato aggiunto. CI da verificare; test manuale differito alla campagna finale.

- Backend CI run **52247178309** sul commit `d03b7b9`: **success**. Mobile CI run **52248014089** sul commit `cd03f40`: ancora **in progress** al momento del controllo. La modifica mobile resta in attesa di esito automatico.

- Mobile CI run **52248014089** sul commit `cd03f4031e3f4579b07040baac65779f5fca3153` completata con esito **success**. La correzione di presentazione dello stato offerte è coperta da TypeScript/Expo Doctor/export Android/audit secondo il workflow; test UI nativo ancora differito.


## 2026-12-28 — Diagnostica ricerca e contratto adapter provider-neutral

- Mobile 1b4e7bd3cd4e7d178d1ad1c99f7f38d14a4b0c92: la ricerca offerte ora conserva il codice errore restituito dall'API e il request ID, distinguendo la condizione NO_AUTHORIZED_LIVE_SOURCES dagli errori di rete e dagli altri errori HTTP. La UI presenta l'assenza di fonti autorizzate come avviso, gli errori tecnici come errore e mostra il riferimento diagnostico quando disponibile.
- Il passaggio tra ricerca offerte e catalogo negozi azzera i riferimenti di errore precedenti, evitando diagnostica obsoleta nella schermata.
- Backend be5a2c2ce2591baa56501332c59e9baac3c48689: aggiunto it.teresia.offers.OfferSourceAdapter, con contratto di ricerca normalizzato e record per risposta/offerta. I campi comprendono identificativi fonte, prodotto/EAN, prezzo e prezzo unitario, valuta/unità, periodo di validità, requisito loyalty, condizioni e URL di provenienza.
- Il contratto è solo infrastruttura: non esiste ancora un adapter concreto, non è registrato né invocato, e non cambia la risposta 503 fail-closed dell'API. Nessuna fonte o chiave è stata attivata.
- Backend CI run 52248626893 risultava queued. Il controllo CI per l'ultimo commit mobile non ha ancora restituito una run; da verificare.
- Test manuali non eseguiti per scelta di progetto e restano nella campagna finale. Percentuali invariate: progetto 35%, design system 55%.

- Mobile CI run 52248640601 sul commit 1b4e7bd conclusa con esito success. Backend: aggiunto OfferSourceAdapterTest per verificare la copia difensiva delle liste nel contratto; CI run 52248759994 sul commit c37a71a queued al controllo. Nessun test backend dichiarato superato prima della conclusione della run.


## 2026-12-28 — Orchestrazione offerte multi-fonte

- Backend commit `c8fd51883ea88d3a4ac18de7d49de8b9807041a8`: aggiunto `OfferSearchOrchestrator`. Il coordinatore verifica prima il flag globale e poi che ogni adapter sia configurato e autorizzato all'uso downstream; solo dopo può invocare la fonte.
- La risposta normalizzata distingue `UNAVAILABLE`, `AVAILABLE` e `PARTIAL`, aggrega offerte e timestamp senza persistenza, mantiene l'elenco delle fonti riuscite e scarta risposte con identità fonte incoerente. Un errore di una fonte non annulla i risultati delle altre.
- Backend commit test `627232b10c756b1879ee9a59473813f90926b1e0`: test su gate chiuso, assenza autorizzazione, fonte fallita e mismatch di provenienza.
- L'orchestratore non è collegato a CDI né all'endpoint REST; la configurazione live resta disabilitata e la API pubblica continua a rispondere 503 in assenza di fonti autorizzate.
- CI del commit `627232b` da acquisire. Nessun deploy effettuato.


## 2026-12-28 — Validazione del payload offerta

- Backend commit `d589aaf`: aggiunte invarianti al record Offer: source offer ID, retailer e prodotto obbligatori; prezzo non negativo; currency a tre lettere maiuscole; EAN/GTIN 8, 12, 13 o 14 cifre; fine validità successiva all'inizio.
- Backend test commit `43b7506`: test di accettazione payload valido e rifiuto di prezzo negativo, valuta errata, EAN malformato e date invertite.
- CI del commit `43b7506` da acquisire; nessun esito anticipato. Il gate G1 resta chiuso e nessuna fonte viene interrogata.


## 2026-12-28 — Comparabilità dei prezzi unitari

- Aggiunto `UnitPriceNormalizer` nel backend: conversioni esplicite g/kg, ml/l e pezzi verso unità base confrontabili.
- La normalizzazione rifiuta denominatori ambigui o non validi; non presume quantità per confezioni o unità non dichiarate.
- Aggiunti test automatici per equivalenze, incompatibilità tra dimensioni e input non validi.
- Il componente non è ancora collegato al flusso REST e non modifica il comportamento fail-closed delle offerte. G1 resta aperto; nessun deploy.
- CI dei nuovi commit da verificare. Test manuali rimandati alla campagna finale.


## 2026-12-28 — Regola prezzo confezione e unità di riferimento

- Chiarito il modello funzionale del comparatore: il prezzo della confezione resta sempre un dato autonomo; il prezzo unitario di riferimento è un secondo valore calcolato.
- Esteso `UnitPriceNormalizer` per calcolare il prezzo unitario direttamente dal prezzo confezione e dalla quantità netta dichiarata: kg/g/mg → €/kg; l/cl/ml → €/l; pezzi → €/pz; m/cm → €/m; m²/cm² → €/m².
- La comparabilità richiede stessa unità di riferimento e stessa valuta. Quantità mancanti, zero/negative o unità sconosciute non generano valori stimati.
- Test automatici aggiunti per esempi confezione, equivalenze metriche, unità alternative, valuta e dimensioni incompatibili. Corretto anche un errore sintattico nei nomi delle variabili dei test.
- La logica non è ancora collegata alla REST API o alla UI; nessun provider live attivato e G1 resta aperto. CI da verificare; nessun deploy.


## 2026-12-28 — Integrazione prezzo confezione e prezzo unitario

- Esteso il modello di offerta transitorio backend con quantità netta e unità della confezione, senza sostituire il prezzo confezione.
- Aggiunta la risoluzione del prezzo unitario: preferisce il calcolo dal prezzo confezione e quantità netta; accetta in alternativa solo un denominatore esplicito restituito dalla fonte (ad esempio 0,149 per 100 ml). Unità ambigue o dati incompleti restano non confrontabili.
- Aggiornati i test per quantità esplicita, denominatore quotato e quantità incoerenti. La CI ha evidenziato errori di compilazione in alcuni test; sono stati corretti e la nuova run deve ancora essere acquisita.
- Aggiornato il contratto OpenAPI per distinguere prezzo confezione, quantità netta e prezzo normalizzato per kg/l/pezzo/metro/m².
- Mobile: aggiunti prezzo unitario e quantità alla scheda e alle card, più ordinamento per prezzo unitario limitato a unità di riferimento e valuta identiche.
- La UI continua a distinguere il prezzo confezione dal prezzo unitario e non calcola valori quando la quantità non è esplicita.
- L'endpoint REST non è ancora collegato all'orchestratore: resta 503 fail-closed in assenza di fonti autorizzate. G1 aperto, nessun provider live e nessun deploy.
- CI backend e mobile da verificare; test manuali su dispositivo differiti alla campagna finale.


## 2026-12-28 — Verifica CI e delivery della tranche prezzi unitari

- Backend CI run 52254260099 sul commit 948399744d4800b02cbfac8053dfe6fa5d409540: success; compilazione e test automatici superati.
- Mobile CI run 52254318336 sul commit fbce6e1fea851e425a814af14a805110e8a9c6ec: success; TypeScript, Expo Doctor, Android JavaScript export e audit dipendenze superati.
- Corrette le regressioni emerse nelle prime CI: riferimento variabile nel test dei liquidi, argomenti dei test Offer e stile mancante nella scheda prezzo unitario. Le run correttive finali sono quelle sopra indicate.
- Render teresia-backend ha autoDeploy=yes su main. Il push backend ha avviato automaticamente dep-dcp1jba9lscs73di3p00 (trigger new_commit), non richiesto manualmente; il deploy è poi terminato LIVE in Validation alle 08:12:56Z. L'auto-deploy va disabilitato dal Dashboard prima delle prossime modifiche che non devono essere distribuite.
- I test manuali su dispositivo restano differiti; G1 resta aperto, nessuna fonte autorizzata o attivata, nessun prezzo demo.


- Aggiornamento deploy: Render ha terminato dep-dcp1jba9lscs73di3p00 con stato LIVE alle 08:12:56Z sul commit 9483997. L'evento è stato provocato dall'auto-deploy configurato su main, non da un deploy manuale. L'ambiente Validation è aggiornato; non è stata eseguita promozione Production. Restano da verificare direttamente gli endpoint HTTP e va disabilitato autoDeploy prima delle prossime tranche che non devono essere distribuite.


- Ultima rifinitura mobile commit 82df858: etichette esplicite per prezzo confezione e prezzo unitario, quantità/denominatore non supportati dichiarati correttamente. Mobile CI run 52254641618 completata con esito success (TypeScript, Expo Doctor, export Android e audit dipendenze).
- Log Render del deploy Validation dep-dcp1jba9lscs73di3p00: Quarkus 3.40.2.1 avviato, PostgreSQL 17.12 connesso, Flyway V1 validata e schema aggiornato; servizio LIVE. Un warning Vert.x blocked-thread è apparso durante il binding iniziale del server; da monitorare. Gli endpoint HTTP applicativi non sono stati testati direttamente.


## 2026-12-28 — Proiezione prezzo per il contratto REST

- Aggiunta OfferPriceView come proiezione transitoria del prezzo per la risposta REST: prezzo confezione e valuta rimangono separati dal prezzo unitario normalizzato.
- La proiezione usa Offer.normalizedUnitPrice() e restituisce unitAmount/unit in forma di riferimento (€/kg, €/l, €/pz, €/m o €/m²). Denominatori mancanti/non supportati producono campi null, senza stime.
- Aggiunti test per calcolo da quantità netta, conversione di un denominatore esplicito e assenza di prezzo unitario quando i dati mancano.
- Il DTO non è ancora collegato all'endpoint /api/v1/offers/map; G1 resta aperto e l'endpoint continua a rispondere fail-closed 503. CI backend da acquisire.


- Backend commit fa48925: aggiunta OfferPriceView per proiettare prezzo confezione/currency e prezzo unitario normalizzato senza esporre il denominatore sorgente come prezzo di riferimento. Test OfferPriceViewTest superati nella Backend CI run 52255002761.
- Il DTO non è ancora collegato all'endpoint /api/v1/offers/map; nessuna fonte autorizzata, G1 aperto e risposta 503 fail-closed invariata.

- Render Validation dep-dcp1lji9lscs73di6jvg sul commit fa48925 completato LIVE alle 08:17:31Z tramite auto-deploy su main. Nessuna promozione Production; l'endpoint offerte resta fail-closed perché G1 non è superato.

- Controllo successivo dei log dopo dep-dcp1lji9lscs73di6jvg: non è stata rilevata una nuova occorrenza del warning Vert.x BlockedThreadChecker nella finestra di avvio del deploy più recente.


## 2026-12-28 — Diagnostica per fonte nell'orchestratore

- Aggiornato OfferSearchOrchestrator per produrre SourceStatus per ogni adapter, con sourceId, nome, stato, timestamp, latenza, numero risultati e nota di copertura.
- Distinti i casi non configurato, non autorizzato, risposta completa, risposta parziale, risposta non valida ed errore runtime. I dettagli delle eccezioni non vengono propagati; un errore isolato non elimina i risultati delle altre fonti.
- Rafforzato il gate globale: quando liveSourcesEnabled è false l'orchestratore non ispeziona né invoca gli adapter.
- Aggiunti test per gate OFF, fonti non configurate/non autorizzate, errore parziale, identità fonte errata e risposta incompleta.
- Commit backend 4f72dcb; CI run 52256242122 in corso. Nessun deploy richiesto manualmente; Render auto-deploy su main è ancora attivo e va gestito prima delle prossime modifiche non destinate a Validation.

- Backend CI run 52256242122 sul commit 4f72dcb completata con esito success; job verify e tutti gli step verdi. API-028 registrato Superato.
- Render Validation deploy dep-dcp1pc29lscs73dibabg avviato automaticamente dal commit (trigger new_commit), non manualmente; ancora update_in_progress al momento del controllo. Nessuna promozione Production.

- Render deploy dep-dcp1pc29lscs73dibabg sul commit 4f72dcb terminato LIVE alle 08:25:45Z. I log confermano connessione PostgreSQL 17.12, validazione di una migration Flyway e schema V1 aggiornato; Quarkus 3.40.2.1 avviato.
- Durante il bootstrap sono comparsi due warning Vert.x BlockedThreadChecker per blocchi di circa 3002 ms su entrambi gli event-loop (limite 2000 ms). Una successiva ricerca log nella finestra immediatamente successiva non ha trovato nuove occorrenze. Da monitorare nelle prossime tranche.
- Il deploy non è stato lanciato manualmente: auto-deploy su main. Nessuna promozione Production. Endpoint offerte resta fail-closed 503 finché G1 non è superato.


- Backend commit 63bff75: aggiunto OfferSourceStatusView per convertire SourceStatus interni nei valori REST/OpenAPI previsti. Test per success, not_authorized e unavailable. CI da acquisire.
- Render auto-deploy dep-dcp1qha9lscs73dicmbg avviato automaticamente da new_commit sul commit 63bff75, stato build_in_progress al momento del controllo; nessun deploy Production.

- Backend CI run 52256615417 sul commit 63bff75 completata con esito success; test OfferSourceStatusViewTest superati.
- Render Validation deploy dep-dcp1qha9lscs73dicmbg terminato LIVE alle 08:28:04Z tramite auto-deploy su main. Nessun nuovo warning Vert.x BlockedThreadChecker nella finestra immediatamente successiva al bootstrap.
- Il DTO OfferSourceStatusView è distribuito ma non collegato alla route pubblica; l'endpoint offerte resta fail-closed 503 e nessuna fonte reale è attiva.


## 2026-12-28 — Collegamento end-to-end del contratto offerte REST

- Backend commit `6704843dbd0ffecf95d24cc1835a933fdfe5174e` su `main`.
- `OfferSearchOrchestrator` conserva il sourceId/sourceName/timestamp per ogni offerta aggregata (`SourcedOffer`).
- `StoreCatalogRepository.findVerifiedOfferStore` risolve il negozio solo con retailer key corrispondente, store attivo, coordinate verificate, fonte catalogo abilitata e diritti catalogo approvati; PostGIS applica raggio e distanza.
- `OfferMapSearchService` assembla il contratto REST completo, applica gli ordinamenti per prezzo, prezzo unitario o distanza e scarta le offerte prive di associazione verificata.
- `OfferPriceView` ora espone prezzo confezione, valuta, prezzo unitario normalizzato, unità e requisito loyalty. La risposta include validità, condizioni, fonte, timestamp, distanza e completezza.
- `OffersMapResource` usa il servizio; il gate `teresia.sources.live.enabled=false` resta chiuso. Le risposte 503 includono stati fonte sintetici quando disponibili.
- Aggiunto `OfferMapSearchServiceTest` con adapter e repository sintetici: associazione/mismatch retailer, ordinamento unitario e geografico, prezzo, validità, condizioni e provenienza.
- Aggiornato OpenAPI: la risposta ApiError può includere l'array opzionale `sources`.
- Backend CI run 52258876564: in corso al momento della registrazione. Nessuna CI dichiarata superata e nessun dato retail live/demo aggiunto.
- G1 resta bloccante; nessuna fonte reale abilitata. Percentuali di progetto invariate fino a CI e verifica PostGIS runtime.


- Aggiornamento CI: la prima run backend 52258876564 ha compilato correttamente il progetto e ha eseguito 30 test; un'unica asserzione del test nuovo si aspettava `comparable` invece di `conditional` per un'offerta con condizioni promozionali. Corretta l'aspettativa nel commit backend `36261980bbb1cb77f5d04a6f54bb85ad1f73de83`; nuova CI 52259125430 avviata, esito ancora da verificare. La logica applicativa è coerente: una condizione promozionale rende il confronto `conditional`.


- Backend CI run **52259125430** sul commit `36261980bbb1cb77f5d04a6f54bb85ad1f73de83`: **success** (Maven verify e suite completa). Il primo run 52258876564 aveva una sola asserzione errata nel test sulle condizioni promozionali; corretta l'aspettativa da comparable a conditional.
- API-030–API-034 registrati Superato per i test automatici del servizio/contratto con adapter e repository sintetici. La query PostGIS vera, con catalogo popolato, resta da verificare via test DB/runtime.
- Il deploy Render Validation per il commit 36261980 è stato avviato automaticamente da new_commit; al momento dell'aggiornamento è in corso. Nessuna promozione Production.


- **Deploy Validation verificato:** Render deploy `dep-dcp22961egvs73c86vhg` sul commit `36261980bbb1cb77f5d04a6f54bb85ad1f73de83` terminato **LIVE** alle 08:44:42Z. Log di avvio: connessione Neon PostgreSQL 17.12, Flyway V1 validata e schema aggiornato, Quarkus 3.40.2.1 avviato su `0.0.0.0:10000`. Non è stato possibile eseguire da questa sessione una richiesta HTTP esterna di smoke test; resta nel Testbook. Nessuna promozione Production.

## 2026-12-28 — Prima fonte catalogo Milano e seed retailer

- Verificato il dataset ufficiale Comune di Milano DS49: esercizi di vicinato in sede fissa, ultimo aggiornamento 03/12/2026, distribuzione CSV, licenza CC BY 4.0. Campi disponibili includono insegna, codice ATECO, settore merceologico, indirizzo, CAP e coordinate LONG_X_4326/LAT_Y_4326.
- Documentati i limiti: esercizi fino a 250 m²; non è una lista completa di supermercati e non copre da sola medie/grandi strutture; i dati amministrativi possono non essere omogenei o aggiornati alla stessa data.
- Registrata su Neon la fonte DS49 come APPROVED e enabled=true per l'uso anagrafico, con licenza e URL nei termini di riferimento.
- Inseriti cinque retailer master (Esselunga, Carrefour, Conad, Coop, Tigros), tutti ACTIVE e senza loghi, perché i diritti immagine non sono stati qualificati.
- Conteggi DB verificati: 1 catalog_source, 5 retailers, 0 retail_operators, 0 stores.
- Il download del CSV non è riuscito nell'ambiente di esecuzione; nessun import massivo è stato avviato. Nessun indirizzo/coordinate/store inventato.
- CAT-001 e CAT-002 superati; CAT-003 e CAT-004 restano da eseguire.
- TER-01 passa al 25%; TER-04 resta 50%; avanzamento complessivo indicativo arrotondato al 36%. G1 offerte live non cambia.


## 2026-12-28 — Verifica runtime e accesso DataStore DS49

- Verificato nuovamente lo stato Neon: fonte DS49 APPROVED/enabled, cinque retailer ACTIVE, zero operatori e zero negozi. I loghi restano non disponibili per assenza di diritti verificati.
- Registrato nel Testbook il controllo eseguito dall'utente: `/q/health` UP con database UP; nearby su coordinate centrali di Milano restituisce `items: []`, coerente con stores=0; coordinate mancanti/non valide vengono rifiutate.
- La scheda risorsa DS49 documenta anche il CKAN Data API: `datastore_search` e `datastore_search_sql`, con resource_id `95ef10f2-c825-451d-aa3d-6ff4ed7fd267`. La documentazione pubblica mostra la query di esempio con `limit=5`.
- Tentato il recupero del CSV dalla URL ufficiale: il download non è riuscito nell'ambiente disponibile; anche le richieste HTTP dirette non hanno avuto accesso di rete/DNS. Non sono stati importati dati parziali o non verificati.
- Prossimo blocco circoscritto: ottenere il CSV ufficiale (o una risposta esportata dalla DataStore API) per filtrare e validare record alimentari, insegna, indirizzo e coordinate prima dell'import. Nessun aumento percentuale finché CAT-003 non produce record verificati.


## 2026-12-28 — Acquisizione CSV DS49 e staging non pubblico

- L'utente ha committato il CSV ufficiale nel repository docs su `main`; il file è stato letto da GitHub: 6.263.069 byte, 18 colonne, 28.387 record.
- Profilazione: 8.004 record con settore Alimentare/Alimentare ittico; 2.854 sono anche non alimentari; 7.378 non riportano ATECO; 120 senza coordinate; 1.170 senza CAP.
- ATECO 47.11.20: 14 record, tre insegna di per di, uno gs e dieci senza insegna. ATECO 47.11.40: 164 record, con anomalie di settore/classificazione. Nessun mapping automatico ai cinque retailer seed.
- Introdotta migration backend V2 `store_import_candidates` per conservare i record in staging, con raw_record, fonte, data snapshot, flag qualità e stato PENDING_REVIEW. La tabella è separata da stores e non ha esposizione pubblica.
- Backend CI run 52264968732: success. Render deploy Validation dep-dcp2jp15efls73fhm6v0 avviato automaticamente sul commit 8b004ffd; completamento da verificare.
- Nessun record ancora promosso al catalogo pubblico; nessuna percentuale aumentata.


## 2026-12-28 — DS49 staging import completato

- Render Validation deploy `dep-dcp2jp15efls73fhm6v0` sul commit backend `8b004ffd5b6ae95e8f0635ae2d381369da0b4264` terminato LIVE alle 09:22:11Z.
- Backend CI run `52264968732` conclusa success.
- Verificata su Neon la migration V2 e creata la tabella `store_import_candidates`, separata dal catalogo pubblico.
- Importati 8.004 record con settore Alimentare/Alimentare ittico in 17 batch; tutti 8.004 PENDING_REVIEW. Import idempotente su chiave source_id/source_ref.
- Distribuzione: 14 ATECO supermercati, 161 ATECO minimarkets tra i candidati alimentari, 7.829 altri record alimentari. 7.884 coordinate convertite in geography PostGIS, 120 mancanti. Flag di qualità conservano anomalie; raw_record conserva tutte le 18 colonne.
- Query ST_Distance eseguita con successo sui candidati; verifica sample ha evidenziato anche una farmacia con classificazione settore alimentare, correttamente marcata SPECIAL_CATEGORY e MIXED_SECTOR per revisione.
- Conteggio catalogo pubblico `stores=0` confermato dopo l'import: nessuna attività non verificata è visibile su nearby.
- TER-04 passa al 55%, avanzamento complessivo 37%. CAT-005, CAT-006 e CAT-008 Superati; CAT-003, CAT-004 e CAT-007 ancora aperti.


## 2026-12-28 — Quattro Carrefour Express verificati e attivati nel catalogo

- Riconciliazione con pagine ufficiali Carrefour: Via Cosseria 1, Via Fontana 22, Via Giovanni da Milano 7 e Viale Gran Sasso 3.
- Coordinate aggiornate usando i target lat/lon dei link Google Maps “Calcola il percorso” sulle pagine ufficiali; scarti rispetto alle coordinate DS49 35 m, 19 m, 40 m e 29 m. Coordinate accuracy non dichiarata, quindi NULL.
- Inseriti quattro record in `stores`, retailer Carrefour, fonte catalogo DS49 APPROVED/enabled, stato ACTIVE, `location_verified_at=NOW()`, website ufficiale. Nessuna immagine/logo.
- I relativi candidati DS49 sono stati marcati ACCEPTED con review_notes e data revisione. Restano 8.000 PENDING_REVIEW.
- Verifica SQL PostGIS equivalente alla nearby per 5 km da Piazza Duomo: quattro risultati ordinati a 1,25 / 1,41 / 2,77 / 3,09 km. Totale DB: 4 stores ACTIVE.
- Smoke test HTTP esterno e prova su device non eseguiti dagli strumenti disponibili; CAT-010 resta Da eseguire.
- TER-04 passa al 60%; progetto complessivo 38%.


## 2026-12-28 — Sostituzione Google Maps con MapLibre e OpenFreeMap

- L'utente ha esplicitato il vincolo di non attivare Google Billing e di evitare spese cartografiche.
- Verificata la documentazione ufficiale MapLibre: supporto React Native >=0.80 e setup Expo tramite config plugin; il modulo richiede codice nativo e una nuova build, non funziona in Expo Go.
- Verificata la documentazione/ToS OpenFreeMap: istanza pubblica dichiarata gratuita, senza limiti pubblicati di richieste/visualizzazioni, senza API key/registrazione; uso commerciale consentito; attribution automatica con MapLibre; servizio best-effort, senza SLA e fornito as-is.
- Mobile commit `6af9c5fe8f9c429f8ffc29d952170b30c3d256ea` su main: dependency MapLibre 11.5.2, config plugin, stile Positron, rimozione react-native-maps e Google Maps key, marker nativi MapLibre, gestione centro mappa, marker posizione utente tramite Expo Location, stato errore cartografia e aggiornamento README/.env.example.
- La logica backend, i contratti REST, i dati catalogo, il calcolo distanze e la UX ricerca non sono stati modificati.
- CI GitHub Actions e test APK/device non ancora confermati al momento della registrazione. MOB-011 aperto. Non dichiarare la build pronta finché la CI non è conclusa e il codice non è stato controllato.
- Nessun Google Billing o metodo di pagamento attivato. La gratuità riguarda la cartografia pubblica, non i costi complessivi di hosting/database; OpenFreeMap non fornisce SLA e può modificare/discontinuare il servizio.


- **CI migrazione MapLibre:** GitHub Actions Mobile CI run **52268883228** sul commit `6af9c5fe8f9c429f8ffc29d952170b30c3d256ea` terminata **success**. Install dependencies, TypeScript, Expo Doctor, Android JS export e npm audit production superati. Nessun build Gradle nativo eseguito in CI; la prova APK/device resta a carico della prossima verifica manuale (MOB-011).


## 2026-12-28 — G1: discovery AZ Labs Grocery API

- Ricerca fonti commerciali: individuato AZ Labs Grocery API come candidato per prova gratuita controllata (Free: 250 richieste/mese, 50/giorno, tre store flagship fissi, nessuna carta).
- Verificata la documentazione API: ricerca shopper-initiated per query/paese/retailer e postcode; campi distinti per prezzo, loyalty, promozione, URL prodotto, tipo canale, posizione, data di osservazione/recupero, stato cache e attribuzione.
- Verificata la dichiarazione di utilizzo in app consumer nei piani Free/Starter/Pro, con limiti su scraping massivo, archivi propri, sincronizzazione cataloghi e caching. La documentazione impone di preservare timestamp, attribuzione e link retailer.
- Verificato il limite legale: il provider si descrive come intermediario di normalizzazione, senza accordi con i retailer e senza facoltà di concedere diritti sui contenuti upstream. Occorre quindi qualificare le condizioni dei retailer restituiti e non confondere prezzo online/CAP/nazionale con prezzo di filiale.
- Confronto: Prisy dichiara licenza per pubblicazione consumer solo su Enterprise da €600/mese; non è coerente con il vincolo attuale di non sostenere costi ricorrenti.
- Nessuna API key creata, nessuna richiesta live o spesa, nessuna modifica runtime. Nessun adapter abilitato; G1 resta aperto.
- Testbook aggiornato con SRC-001…SRC-005; i test live restano bloccati finché non sarà disponibile una chiave gratuita e non saranno verificate le condizioni upstream.


## 2026-12-28 — AZ Labs account coverage probe

- Added startup probe `AzLabsStoreCatalogProbe` in backend. It uses the configured secret only in the Authorization header and calls the provider's documented zero-credit Italy retailer directory endpoint.
- Logs are restricted to sanitized retailer IDs/names and plan inclusion flags; no credentials or raw response body are logged.
- The probe does not call `/search`, does not consume product credits, does not persist data and does not enable the source gate.
- Commits `1cb32d5` and `68ce7b1`; Render deploy `dep-dcp3camt77fs73a6ce1g` LIVE at 10:16:04Z. Startup logs confirmed `plan=free`, `retailerCount=7`.
- Free plan includes Esselunga, Lidl and Aldi; excludes Iperal, Conad, Carrefour and Coop. No product search or credits consumed. SRC-006 marked Superato.
- G1 remains open: retailer upstream rights and location granularity still require qualification; no offers are exposed and global source gate remains disabled.


## 2026-12-28 — G1 upstream rights stop condition

- Reviewed official retailer legal/offer pages after verifying AZ Labs Free coverage. Esselunga's official app listing states that copying, publishing or distributing its original content requires written consent. Lidl and ALDI public pages describe their offer content but do not establish a downstream redistribution licence for Teresia.
- AZ Labs terms do not grant rights from retailers. As a result no `latte` product query was issued and no search credit was consumed.
- SRC-001 and SRC-006 Superato. SRC-002 and SRC-003 Bloccato pending written authorization or a provider with adequate documented rights. Global live source gate remains OFF.


## 2026-12-28 — Decisione e avvio Teresia Price Engine proprietario

- Confermata la direzione originaria del prodotto: Teresia possiede il proprio motore di raccolta autorizzata, normalizzazione, matching, ranking e ricerca. Nessun aggregatore esterno è una dipendenza core; eventuali provider terzi possono essere solo fonti opzionali e sostituibili.
- Creato `PRICE_ENGINE_ARCHITECTURE.md` con moduli, flusso di ricerca, schema concettuale, regole geografiche, provenance, sicurezza e roadmap.
- Registrata ADR-016 in `DECISIONS.md`.
- Backend commit `08cd48f268308b856ef9154e620ca08c1955dc3e`: aggiunti `ProductIdentityMatcher` e test JUnit.
- Matching conservativo: GTIN identico; in assenza di GTIN, nome, marca e quantità/unità normalizzate; GTIN discordanti e attributi conflittuali non vengono uniti. Nessun fuzzy matching automatico.
- CI backend run `52275387210` in verifica al momento della registrazione; DAT-008 non è ancora marcato Superato.
- Nessun adapter retailer prezzi attivato, nessuna query commerciale eseguita, nessun prezzo persistito, nessun deploy. Il global gate `teresia.sources.live.enabled=false` resta OFF e G1 resta bloccante.
- TER-05 avviata al 5%; avanzamento complessivo resta 38% secondo il calcolo del Master Plan.


### Correzione CI matcher prodotti — 28/12/2026

- La prima CI backend run `52275387210` ha trovato errori di compilazione relativi ai nomi degli accessor del record prodotto; non è stata dichiarata superata.
- Correzioni successive: commit `5422d59b2424fc45bc75d7298befa28584ada852` e `2ad0a25745e0b3376e38b2a91024fbabc97e6686`.
- Rafforzata la validazione GTIN: oltre al formato (8, 12, 13 o 14 cifre), viene verificata la cifra di controllo. Test aggiornati con GTIN validi e caso di check digit errato.
- Commit corrente `08cd48f268308b856ef9154e620ca08c1955dc3e`; CI finale run `52275784927` queued/in attesa. DAT-008 resta Da eseguire fino al completamento con esito success.


### Hardening configurazione opzionale AZ Labs — 28/12/2026

- La run backend `52275784927` ha eseguito tutti i 7 test di `ProductIdentityMatcherTest` con esito success, ma la suite globale è fallita perché il probe AZ Labs impediva l'avvio Quarkus quando `AZLABS_API_KEY` non era presente nell'ambiente CI.
- Il probe è stato corretto con `Optional<String>`: senza credenziale registra uno skip e non effettua chiamate; con credenziale continua a usare il solo endpoint retailer-directory a zero crediti.
- Commit backend `28f675c57aa4e05c994887839cb06d9f324cce64`; CI run `52275996209` queued/in attesa.
- Aggiunto OPS-008 al Testbook. Il gate prezzi resta OFF e nessuna query prodotto viene eseguita.


### Verifica CI — Teresia Price Engine foundation — 28/12/2026

- Backend CI run `52275996209` sul commit `28f675c57aa4e05c994887839cb06d9f324cce64`: **success**.
- Maven: **37 test, 0 failure, 0 error, 0 skipped**; build success.
- `ProductIdentityMatcherTest`: 7/7 superati, inclusi GTIN esatto, check digit, conflitto GTIN, fallback attributi forti e unità equivalenti.
- La suite `@QuarkusTest` si avvia senza `AZLABS_API_KEY`; OPS-008 superato. Il probe opzionale salta senza credenziale e non chiama la rete.
- DAT-008 e OPS-008 marcati Superato. TER-05 resta al 5%: è una prima fondazione di dominio, non un motore prezzi live completo.
- Render Validation autodeploy del commit `28f675c` in corso al momento della verifica; nessuna modifica al gate offerte, nessun prezzo attivo.


## 2026-12-28 — Catalogo canonico prodotti e schema GTIN

- Aggiunta migration `V3__canonical_product_catalog.sql`: tabelle `products` e `product_identifiers`, identificatori GTIN univoci, stato di revisione, nome/marca normalizzati, variante e quantità/unità confezione. Nessuna tabella prezzi/offerte e nessun seed.
- La migration V3 è stata applicata su Neon Validation dal deploy `dep-dcp3ld942hec73e1v5j0`; log Flyway: schema aggiornato a v3.
- Il primo test DB ha evidenziato una regex GTIN non portabile. Per non alterare il checksum della migration già applicata, V3 è stata ripristinata identica e la correzione della funzione è stata isolata in `V4__fix_gtin_check_digit_function.sql`.
- Backend commit corrente `651a6efa63f58b14ebf2166befe59bd6f44010ff`; CI run `52276896227` **success**, 39 test, 0 failure/error. ProductCatalogSchemaTest 2/2, ProductIdentityMatcherTest 7/7.
- Render Validation autodeploy per V4 ancora in coda/in aggiornamento al momento della registrazione; DAT-009 resta Da eseguire fino a verifica Flyway v4 e stato LIVE.
- Nessun prodotto importato; nessun prezzo persistito; nessun adapter retailer prezzi abilitato.


## 2026-12-28 — Registro granulare dei diritti delle fonti

- Backend commit 46367a23f73df43befa3b535e0aa5487483a2271 su main.
- Migration V5 introduce source_data_rights: scope per fonte, retailer e categoria dati (catalogo negozi/prodotti, prezzi, promozioni, immagini prodotto, loghi e immagini negozio); operazioni, territori, finalità, conferma separata diritti provider/upstream, evidenza, versione termini, validità e revisore.
- Constraint DB impedisce lo stato APPROVED se mancano le prove o una delle due conferme dei diritti.
- SourceRightsPolicy valuta le autorizzazioni in modo fail-closed; test JUnit coprono approvazione, stato, upstream, prove, scadenza, categoria, retailer, operazione, finalità e territorio.
- CI backend run 52278666623 ancora in corso al momento dell'aggiornamento. Non dichiarare i test superati prima dell'esito.
- Render deploy V5 in coda dietro un precedente deploy ancora in aggiornamento; nessuna conferma di applicazione Flyway.
- La policy non è ancora integrata nell'orchestrator; non è stato attivato alcun adapter né il gate offerte. Nessuna raccolta commerciale live eseguita.


## 2026-12-28 — Enforcement runtime autorizzazioni fonte

- Backend commit `b2cdeafba476b6a82b09d8522c26f4de1fe68fde`: aggiunti SourceRightsChecker e SourceRightsAuthorizer con lettura del registro PostgreSQL prima dell'invocazione adapter.
- Le ricerche filtrate richiedono un grant valido per ciascun retailer; le ricerche non filtrate richiedono un grant source-wide. Sono verificati FETCH e DISPLAY, categoria PRICE, territorio IT e finalità PRIVATE_TEST configurabile.
- Migration V6 introduce `catalog_sources.source_key` univoca e nullable; nessuna fonte preesistente viene mappata automaticamente.
- Commit test `01845e5626a5a1332b409808f185ff345931d5ab`: test PostgreSQL dell'autorizzatore e test di blocco dell'adapter in caso di diniego.
- CI run `52279151656` in corso al momento della registrazione. Render Validation resta in coda per un precedente deploy ancora bloccato; V5/V6 non risultano applicate su Neon.
- Nessuna fonte prezzi abilitata, nessun adapter commerciale attivo, nessuna query o raccolta live eseguita.


### Verifica CI — enforcement runtime diritti fonte (28/12/2026)

- Backend CI run `52279151656` sul commit `01845e5626a5a1332b409808f185ff345931d5ab`: **success**, 47 test, 0 failure/error.
- SourceRightsAuthorizerTest 1/1: grant specifico per retailer autorizza solo la ricerca filtrata coperta; ricerca non filtrata e retailer sconosciuto sono negati.
- OfferSearchOrchestratorTest 6/6: il controllo del registro avviene prima dell'adapter; un diniego impedisce l'invocazione.
- SourceRightsPolicyTest 6/6. DAT-011, DAT-012 e DAT-014 Superato.
- Aggiunto un ulteriore test DB negativo nel commit `2ea4043cc911e444155fb0c2d28c3a562c5c16d2` per verificare che PostgreSQL rifiuti APPROVED senza conferma upstream ed evidenza. CI run `52279376685` in corso.
- TER-05 aggiornato al 12%; progetto complessivo indicativo 38%.
- Render Validation: build/deploy del commit `01845e5` in corso; `d850e4c` terminato `update_failed`; commit `2ea4043` in coda. Nessuna conferma di applicazione V5/V6 su Neon.


## 2026-12-28 — Esselunga Digital Grid indicato dal retailer

- Il project owner riferisce che Esselunga ha dato il consenso e ha indicato due endpoint Digital Grid JSON: catalogo promozionale con categoria/codPromo e endpoint totals/facets.
- Creato `ESSELUNGA_SOURCE_INTEGRATION.md` con endpoint, campi osservati, regole di parsing, limiti geografici e questioni di scope da chiudere.
- Il campione contiene `id`, `code`, `title`, `prezzo`, array `promozioni_*`, date promo e `imgUrl`. `code` non è assunto come GTIN; gli array promozionali devono essere allineati e validati per indice.
- Il payload non contiene un ID filiale. Nessun prezzo può essere mappato su un negozio fisico fino a conferma della semantica `abbrev:ADR` e della granularità geografica.
- La richiesta web diretta agli URL non è riuscita nel browser di sviluppo; non è stata eseguita alcuna query prodotto aggiuntiva. Nessun adapter, nessuna query automatica e nessuna persistenza di prezzi sono stati attivati.
- Verificato Render Validation deploy `dep-dcp3tpg3o20c739revp0` LIVE sul backend `2ea4043`; Neon SQL conferma `source_data_rights` e `catalog_sources.source_key`.
- Il gate globale `teresia.sources.live.enabled=false` resta OFF. DAT-010 e DAT-013 possono essere marcati Superato per schema e migrazione; test di autorizzazione Esselunga e integrazione restano aperti.

## 2026-12-28 — prima implementazione Esselunga adapter

- Creati `EsselungaDigitalGridParser` e `EsselungaOfferSourceAdapter` nel backend.
- Parser: prezzo base `prezzo`, promo solo se prezzo e intervallo temporale sono validi; descrizione e percentuale conservate come condizioni. Il campo `code` non viene usato come EAN/GTIN. Il risultato non riceve `storeId`.
- Adapter: usa solo endpoint HTTPS su host/path Esselunga consentiti, timeout HTTP, redirect disabilitati, content-type JSON verificato; ricerca testuale locale sulla pagina ricevuta e incompletezza dichiarata quando il totale upstream supera gli elementi ricevuti.
- Aggiunta configurazione `ESSELUNGA_DIGITAL_GRID_ENDPOINT` default `disabled`. Global gate resta OFF.
- Aggiunto scope retailer dell'adapter e autorizzazione least-privilege per Esselunga anche quando la richiesta mobile non seleziona un'insegna.
- Neon Validation: catalog_sources Esselunga registrata con ID `2ae77614-4b8d-4571-9a24-f3adaef63870`, `enabled=false`, `rights_status=PENDING`; query conferma 0 grant PRICE APPROVED.
- CI ha identificato e isolato un problema di startup Quarkus dovuto a proprietà endpoint stringa vuota. Fix con sentinel `disabled` pushato; run sul commit `7961e94` pending.
- Non è stata eseguita alcuna chiamata all'endpoint Esselunga; nessun dato è stato raccolto o memorizzato. Il connettore non può ancora produrre risultati mappa perché manca l'identità di filiale.


## 2026-12-28 — CI Esselunga superata

- Corretto il problema di avvio Quarkus causato dalla proprietà endpoint vuota: default non vuoto `disabled` sia nel codice sia in application.properties.
- CI backend run `52280997164` sul commit `7961e94ffdbf5090fa262ce44abfa0c46c83c88a`: **53 test, 0 failure, 0 error, 0 skipped; BUILD SUCCESS**.
- 4 test parser Esselunga e 7 test orchestratore/rights scope superati.
- DAT-020, DAT-021 e DAT-022 marcati Superato. DAT-015 (scope scritto), DAT-017 (search/paginazione upstream), DAT-018 (applicabilità geografica) e DAT-019 (test live protetto da grant) restano aperti.
- Render Validation deploy `dep-dcp42nmt77fs73a6oti0`: build completata con BUILD SUCCESS, deployment in corso/health check non ancora confermato; attesa LIVE e smoke health. Il gate globale resta OFF e il grant Esselunga resta PENDING.

- Stato Render aggiornato: build Docker/Quarkus del commit `7961e94` terminata con BUILD SUCCESS; deploy `dep-dcp42nmt77fs73a6oti0` ancora `update_in_progress`, smoke health non ancora verificato.


## 2026-12-28 — Lidl source discovery

- Registrata la fonte Lidl in Neon Validation (ID `2c71cf0c-8040-4815-8955-f3c20470d6c9`) come `PENDING` e disabilitata; nessun grant PRICE approvato.
- Aggiunta configurazione backend `teresia.sources.lidl.search-url` con default `disabled`.
- Analisi web preliminare: l'URL `/q/search?q=latte` è una pagina web di ricerca. Le analisi indipendenti disponibili descrivono il sito come SSR Nuxt, ma la struttura effettiva non è ancora verificata su fixture autorizzata. Non si introduce scraping o dipendenza da provider terzi.
- Nessuna chiamata al sito, nessun dato acquisito e nessun deploy richiesto per la sola discovery.
- Prossimo step: ricevere/archiviare comunicazione scritta e fixture HTML autorizzata, poi implementare parser e adapter diretto Lidl con test.


## 2026-12-28 — Lidl JSON endpoint e adapter preliminare

- Il project owner ha fornito la route diretta `www.lidl.it/q/api/search` con locale/assortment IT, fetchsize 48, offset e versione 2.1.0.
- Il confronto con implementazioni pubbliche indipendenti cross-country ha identificato il contratto preliminare `items[].gridbox.data`, EAN in `gridbox.meta.ean`, prezzi in `data.price` e copertura `numFound`/`offset`. Riferimenti: `fwhite2104/drinks-tracker`, `Brueggy/koerb`, `jgalea/grocery-cli`.
- Creati parser e adapter Java; chiamata diretta Lidl, Accept `application/mindshift.search+json`, parametri IT, max 48 risultati e pacing 1 secondo. Nessun aggregatore terzo.
- Creati test parser su fixture sintetiche. Non è stato possibile acquisire una risposta HTTP live italiana dall'ambiente di lavoro (DNS esterno non disponibile); DAT-031 resta bloccato.
- Il catalogo è considerato nazionale e non viene associato a negozi. Prezzo precedente non esposto nella mappa finché il DTO non supporta un campo dedicato.
- Nessuna chiamata live effettuata; fonte in Neon resta disabilitata/PENDING, nessun grant PRICE APPROVED, gate globale live OFF.
- CI e deploy sono da confermare sul commit finale.


## 2026-12-28 — ALDI Italia product search adapter

- Il project owner ha fornito conferma di ALDI e un endpoint diretto JSON asl.api.aldi.it/commerce/v3/product-search-suggestion, con esempio reale della ricerca latte e servicePoint=H371.
- Registrata fonte Neon Validation aldi (ID b51d5c53-41e5-42ca-893b-1d459c5b3fb4), disabilitata e PENDING, senza grant PRICE APPROVED.
- Implementati parser difensivo, adapter HTTP diretto e test. Prezzi numerici convertiti da centesimi a EUR; SKU non viene trattato come EAN; prezzo unitario e confezione vengono usati solo se espliciti.
- Il project owner chiarisce che notForSale=true significa non acquistabile online. Corretto il parser/adapter: il flag non esclude il prodotto dal potenziale canale fisico; viene conservato come condizione informativa. Prodotti dismessi e astratti restano esclusi.
- Nessuna associazione tra servicePoint=H371 e negozio Teresia: il payload non contiene un identificatore di filiale verificato. Le offerte rimangono fuori dalla mappa finché non viene provata l'applicabilità locale.
- Endpoint e service point hanno default disabled; global gate live resta OFF. Nessuna chiamata live, nessun prezzo acquisito o persistito.
- Backend CI run 52283545708 SUCCESS sul commit 5cc0086. Render Validation deploy dep-dcp49obki81s73aqcfcg LIVE; log verificano Quarkus 3.40.2.1 e 6 migrazioni Flyway validate, schema up to date.
- DAT-033 Superato per registrazione DB; DAT-034/035 in attesa CI; DAT-036/037/038 bloccati da evidenza retailer; DAT-039 da verificare in test runtime protetto.
- TER-05 invariato al 12%, avanzamento complessivo 38%.


### Correzione CI ALDI — 28/12/2026

- La prima Backend CI run 52283193384 sul commit e91d2b8 ha rilevato una sola asserzione errata nel test: il campione con notForSale=false deve risultare acquistabile online. La logica adapter per il canale fisico non era il problema.
- Corretto il test; aggiunta inoltre la distinzione tra flag notForSale esplicitamente presente e flag assente/unknown, per evitare inferenze sul canale online.
- Commit correttivi backend: 74a5cc0 (asserzione) e 55b34f8/328f1ce7/91dcb36/5cc0086 (flag unknown e adapter). CI run 52283545708 sul commit 5cc0086 in progress; nessun esito success dichiarato.
- Render deploy dep-dcp49obki81s73aqcfcg sul commit 5cc0086 queued. Global gate live OFF e fonte ALDI PENDING/disabilitata.


### Validazione CI/deploy ALDI — 28/12/2026

- Backend CI 52283545708 sul commit 5cc0086 SUCCESS; job verify completato.
- Render Validation deploy dep-dcp49obki81s73aqcfcg LIVE alle 11:18:28Z; startup Quarkus confermato dai log, Flyway valida 6 migrazioni e dichiara schema aggiornato.
- Neon confermato: source aldi presente, enabled=false, rights_status=PENDING; retailer aldi presente ACTIVE con logo_rights_status=NOT_AVAILABLE; grant PRICE APPROVED count=0.
- Non è stata eseguita alcuna richiesta ALDI live. La raggiungibilità diretta dell'health URL non è stata verificata dal runtime di analisi; lo stato LIVE e i log di startup sono evidenza deploy, non prova di chiamata API.
- DAT-034 e DAT-035 Superato; DAT-036/037/038 restano Bloccati; DAT-039 resta Da eseguire per una prova negativa specifica del gate.


### Evidenza ufficiale service point H371 — 28/12/2026

- La ricerca sul locator ufficiale ALDI ha identificato il percorso store `/Milano/Via-Cenisio-11/H371`: ALDI Via Cenisio 11, 20154 Milano. Fonte ufficiale: https://www.aldi.it/punti-vendita-e-orari-di-apertura/l/Milano/Via-Cenisio-11/H371
- Il codice `H371` coincide quindi con l'identificativo del punto vendita ALDI di Via Cenisio 11, Milano. La corrispondenza tra il codice e la filiale è verificata dal locator ufficiale; non è ancora una prova sufficiente che il payload del product-search-suggestion sia prezzo specifico per quella filiale o che ogni prodotto sia fisicamente disponibile.
- Il retailer ALDI è già presente in Neon come `brand_key=aldi`, ID `006b55fe-6233-4675-aeb5-e1562042b43b`, ACTIVE; `logo_rights_status=NOT_AVAILABLE`. Non usare logo ALDI finché non autorizzato.
- Non esiste ancora un record in `stores` per Via Cenisio 11. Le coordinate reperite da directory terze non sono state considerate coordinate verificate e non sono state inserite. Nessuna riga negozio creata, nessuna offerta associata.
- Prossimo gate geografico: acquisire coordinate affidabili e verificare la semantica del campo `servicePoint` con ALDI; poi creare il record negozio con provenienza e accuratezza documentate. La fonte prezzi rimane PENDING/disabilitata e il gate globale OFF.


### Qualificazione service point ALDI H371 — 28/12/2026

- Identificato H371 nel locator ufficiale ALDI: Via Cenisio 11, 20154 Milano (pagina ufficiale store con codice H371).
- Retailer ALDI esistente in Neon: 006b55fe-6233-4675-aeb5-e1562042b43b, brand_key aldi, ACTIVE; logo rights NOT_AVAILABLE.
- Nessun record store è stato inserito: le coordinate disponibili da fonti directory non sono considerate sufficientemente affidabili per valorizzare location_verified_at. Nessuna offerta viene mappata.
- La relazione codice H371 -> filiale è verificata; restano da verificare che servicePoint nel feed prezzi applichi effettivamente i prezzi a quella filiale e le coordinate geografiche verificate.


### Test ALDI rights gate — 28/12/2026

- Aggiunto test specifico `aldiSourceRequiresAldiScopedGrantBeforeAnyEndpointInvocation` per verificare lo scope `aldi` inviato al rights checker e l'assenza di invocazione adapter in caso di grant negato.
- Backend CI run 52284359673 SUCCESS sul commit aa7a143ad76a9029699ef90b17484f3441ed86da.
- Nessuna chiamata HTTP ALDI eseguita; test completamente isolato. DAT-039 Superato per il denial gate.


### Finalizzazione test gate ALDI — 28/12/2026

- Backend CI run 52284359673 sul commit `aa7a143ad76a9029699ef90b17484f3441ed86da` conclusa SUCCESS (job verify completato).
- Test `aldiSourceRequiresAldiScopedGrantBeforeAnyEndpointInvocation` prova che l'orchestratore passa il retailer scope `aldi` al rights checker e non invoca il connector quando il grant non è APPROVED.
- Render deploy `dep-dcp4cbbbc2fs73951qg0` per lo stesso commit è LIVE alle 11:22:46Z. Startup log conferma Flyway validate 6 migrations e schema version 6 up to date.
- DAT-039 Superato come test automatico negativo; nessuna richiesta HTTP ALDI è stata eseguita.


### Chiarimento copertura test diritti ALDI

Il test DAT-039 è un test unitario dell'orchestratore con un rights checker stub che nega la richiesta. Dimostra la propagazione dello scope `aldi` e che il connector non viene invocato in caso di denial; non è un test d'integrazione del `SourceRightsAuthorizer` contro Neon/PostgreSQL. Il test d'integrazione reale resta DAT-041 Da eseguire. In ogni caso il registro Neon attuale mostra la fonte PENDING e zero grant PRICE APPROVED.


## 2026-12-28 — Demo map-first e integrazione PostgreSQL dei diritti

- Mobile commit 8c964f91ec54c9c48cab24b7dc678518e1e65674: aggiunto useEffect iniziale che richiama il catalogo nearby se EXPO_PUBLIC_API_BASE_URL è configurato. La schermata si apre direttamente sui negozi verificati; l'utente può comunque avviare manualmente Cerca prezzi. Nessun dato prezzo fittizio introdotto.
- Backend commit 4c7d9a7d199287815854310b172b376770ef188d e rifinitura 075b2cc7f760cb4f8db36ca6fd3b5782899675df: aggiunto SourceRightsAuthorizerPostgresTest con @QuarkusTest, Agroal e PostgreSQL CI.
- Il test usa source_key e retailer_key isolati, crea un grant PRICE PENDING, chiama l'authorizer DB reale, passa il risultato all'orchestrator e asserisce che l'adapter non venga invocato. Poi aggiorna il grant di test a APPROVED con FETCH/DISPLAY, IT, PRIVATE_TEST, validità e prove, e verifica l'autorizzazione e una sola invocazione.
- Backend CI run 52285187418 ancora queued al momento del log; Render deploy automatico per 075b2cc in coda. Nessuna CI viene dichiarata verde prima dell'esito.
- Mobile CI per 8c964f9 non ancora acquisita. Nessuna build Android nativa o verifica fisica eseguita.
- Il test usa un PostgreSQL effimero in GitHub Actions e non cambia Neon Validation. La fonte ALDI in Neon resta PENDING, disabilitata e senza grant PRICE APPROVED. Global gate resta OFF.
- Aggiornato Testbook con DAT-041 (integrazione PostgreSQL) e DAT-042 (startup automatico mappa su device). Nessuna percentuale aumentata.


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


### Correzione icona launcher Android — 29/12/2026

- Diagnosi: il progetto non aveva un asset PNG e `app.config.ts` non dichiarava né `icon` né `android.adaptiveIcon`; la build usava quindi il launcher icon predefinito.
- Creato `assets/icon-mark.svg` con il marchio approvato (carrello bianco, pin verde, accento arancione su navy).
- Aggiunto `scripts/prepare-app-icons.mjs` e dipendenza Sharp: `postinstall` genera il PNG principale e il foreground trasparente adaptive, così gli asset esistono prima di `expo prebuild` sia in CI sia nelle installazioni locali.
- Configurato `icon: ./assets/icon.png` e `android.adaptiveIcon.foregroundImage: ./assets/adaptive-icon.png`, `backgroundColor: #061943`.
- Commit mobile: `cf8e513`, `b3036e8`, `31da70b`, `3e30e7a`. CI run `52482198081` è in corso; verifica Gradle e prova su device ancora pendenti.

- Hardening cross-platform commit `808d250ab4c1697fbdf6ff3219307eb26d765be0`: generazione asset ora usa `fileURLToPath` e `path.join`, compatibili con percorsi Windows e Linux. CI sul commit finale run `52482345491` queued; run `52482212572` ha già superato Expo prebuild con gli asset generati, Gradle ancora in corso.
