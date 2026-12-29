# Teresia — Testbook

## Regole

Il Testbook è il registro unico dei test di progetto. Ogni caso contiene ID, prerequisiti, procedura, risultato atteso, esito, evidenze e versione/commit.

Gli esiti ammessi sono:
- Da eseguire
- Superato
- Fallito
- Bloccato
- Da ripetere

I test automatici e la CI vengono eseguiti durante lo sviluppo. La campagna manuale, mobile e end-to-end viene organizzata per tranche integrate e consolidata prima del pilot. Non segnare un test come superato senza evidenza.

## Convenzione ID

- DOC: documentazione e requisiti
- API: backend/API
- MOB: mobile
- E2E: end-to-end
- DAT: fonti, interrogazioni live e qualità dati
- SEC: sicurezza e privacy
- OPS: ambienti, delivery e osservabilità

## Casi iniziali

| ID | Area | Prerequisiti | Procedura | Risultato atteso | Esito | Evidenza / commit |
|---|---|---|---|---|---|---|
| DOC-001 | Documentazione | Repository docs accessibile | Verificare presenza README, Vision, PRD, Architettura, Piano e Status | Documenti canonici presenti e collegati | Da eseguire | — |
| DOC-002 | Requisiti | PRD disponibile | Verificare che i requisiti MVP siano identificati e le questioni aperte esplicite | Nessun requisito ambiguo viene trattato come approvato | Da eseguire | — |
| DAT-001 | Fonti | Candidati fonte identificati e checklist di qualificazione disponibile | Verificare titolarità, licenza, diritti downstream, copertura, schema dati, freschezza, condizioni e metodo di accesso per Milano e hinterland | Fonte approvata prima dell'interrogazione automatizzata/redistribuzione; copertura geografica documentata | Bloccato | Gate G1 |
| API-001 | API | Contratti API approvati | Eseguire test schema, validazione, paginazione ed errori | Risposte coerenti con il contratto | Da eseguire | — |
| API-002 | Geografia | Dataset punti vendita di test per Milano e hinterland | Cercare entro raggio e verificare distanze/coordinate | Risultati entro il perimetro richiesto; comuni coperti dichiarati | Da eseguire | — |
| DAT-002 | Offerte live | Fonte autorizzata e adapter disponibile | Eseguire la stessa richiesta due volte; verificare che entrambe interroghino la fonte e che il backend non legga offerte da tabelle locali | Risultati derivati dalla fonte per ciascuna richiesta; nessun archivio locale di offerte | Da eseguire | — |
| DAT-003 | Prezzi | Risultati live con quantità/unità note | Verificare normalizzazione e prezzo unitario | Calcoli corretti; casi ambigui non confrontati | Da eseguire | — |
| DAT-004 | Applicabilità promozioni | Campione di offerte con condizioni carta, limiti territoriali e negozi esclusi | Verificare regole di applicabilità e condizioni per ogni offerta | Le offerte sono mostrate solo nel perimetro corretto e con condizioni obbligatorie visibili | Da eseguire | — |
| DAT-005 | Freschezza e indisponibilità | Adapter live con fonte di test controllabile | Verificare timestamp di controllo, timeout, errore fonte e risposta parziale | Freschezza e stato fonte sono espliciti; nessun dato vecchio viene mostrato come aggiornato | Da eseguire | — |
| DAT-006 | Non persistenza | Database e log di test accessibili | Eseguire query offerte e ispezionare DB, cache persistente e log | Nessun payload offerta, prezzo promozionale o snapshot viene persistito o copiato nei log | Da eseguire | — |
| MOB-001 | Mobile | Build installabile | Testare GPS con permesso concesso e negato | Ricerca disponibile anche con località manuale | Da eseguire | — |
| MOB-002 | Mobile | API di ricerca disponibili | Cercare offerte, applicare filtri e aprire dettaglio; eseguire refresh | UI coerente, stati loading/error/empty/partial gestiti; refresh interroga nuovamente il backend | Da eseguire | — |
| API-005 | Fail-closed senza fonti | Backend CI su main | Test automatico RestAssured su /offers/map con parametri validi e assenza di fonti | HTTP 503 esplicito, nessun prezzo inventato o dato di fallback | Superato | GitHub Actions run 52179537529, commit backend 07d5f877 |
| MOB-005 | Distanza dal punto di origine | Posizione GPS concessa oppure area manuale selezionata; risultati con coordinate note | Cercare un prodotto e confrontare le distanze visualizzate e l'ordinamento per distanza | Distanze calcolate dal GPS autorizzato o dal centro manuale dichiarato; valori mancanti non inventati; distanza lineare distinta da distanza stradale; sort price/distance coerente | Da eseguire | — |
| MOB-007 | Catalogo punti vendita su mappa | Backend catalogo disponibile; punti vendita verificati nel catalogo oppure catalogo vuoto | Toccare Negozi; verificare marker, lista, selezione dettaglio sintetico, distanza lineare e stato vuoto; verificare che non compaiano prezzi | I negozi autorizzati sono mostrati con marker e distanza; nessun prezzo viene inventato; catalogo vuoto comunica chiaramente l'assenza di record verificati | Da eseguire | Mobile commit 949953a; CI run 52184187664 superata; test su dispositivo ancora da eseguire |
| MOB-006 | Miniatura punto vendita | Risultati con imageUrl autorizzata e risultati senza immagine | Visualizzare lista e scheda negozio; simulare errore di caricamento immagine | Immagine remota mostrata se disponibile; fallback con iniziale se assente/errore; nessuna immagine non autorizzata | Da eseguire | — |
| API-006 | Distanza e immagine negozio | Contratto OpenAPI aggiornato | Validare distanceMeters e imageUrl in StoreSummary/MapOfferResult | Distanza riferita all'origine della ricerca; URL immagine facoltativo e soggetto a diritti verificati | Da eseguire | — |
| MOB-004 | Nessuna persistenza client | App mobile installata | Eseguire una ricerca, ispezionare storage locale e riavviare l'app | Nessun payload offerta/prezzo salvato; la ricerca successiva interroga nuovamente il backend | Da eseguire | — |
| MOB-003 | Mappa prezzi | GPS o località manuale; risultati live disponibili | Cercare un prodotto e visualizzare la mappa; selezionare marker differenti | Marker posizionati sui negozi corretti e prezzi coerenti con il risultato live; scheda negozio mostra fonte, verifica e condizioni | Da eseguire | — |
| DOC-003 | Flussi UX | UX_FLOWS.md disponibile | Verificare ricerca, posizione manuale/GPS, stati parziali, confronto e navigazione | Flusso map-first coerente e nessun dato non verificato presentato come certo | Da eseguire | — |
| DOC-004 | Modello dati | DATA_DICTIONARY.md disponibile | Verificare separazione dati persistenti e DTO live | Nessuna entità o colonna persistente per offerte/prezzi promozionali | Da eseguire | — |
| API-004 | Contratto OpenAPI | openapi/teresia-v1.yaml disponibile | Validare il file con parser OpenAPI e verificare schema/parametri/errori | Specifica OpenAPI valida e coerente con DTO live e regole di non persistenza | Da eseguire | — |
| API-003 | Ranking mappa | Contratto map API e risultati live | Eseguire ricerca con ordinamento prezzo e distanza; verificare coordinate e prezzi | Ranking corretto sui soli risultati comparabili; nessun prezzo mancante inventato; coordinate associate al negozio corretto | Da eseguire | — |
| E2E-002 | Ricerca map-first | Backend/mobile validation e fonti autorizzate | Cercare un prodotto (generico e marca), confrontare marker sulla mappa, ordinare per prezzo e aprire il negozio più conveniente | L'utente identifica il prezzo verificato più basso tra risultati comparabili e vede condizioni, fonte e distanza | Da eseguire | — |
| E2E-001 | E2E | Backend e mobile su ambiente validation; fonti live autorizzate | Selezionare una zona di Milano/hinterland, trovare negozi, cercare un'offerta e aprirne il dettaglio | Flusso completo con fonte, istante di verifica e condizioni coerenti nell'area del pilot | Da eseguire | — |
| SEC-001 | Sicurezza | Ambiente di test | Verificare segreti, autorizzazioni, rate limiting e log | Nessun segreto o dato personale esposto; nessun payload commerciale integrale nei log | Da eseguire | — |
| OPS-002 | CI applicativa | Workflow backend e mobile su main | Verificare esito Maven verify, TypeScript ed Expo Doctor | Tutti i controlli automatici superati | Superato | Backend run 52182018520 (catalogo PostGIS); mobile run 52180577761 |
| OPS-001 | Operatività | Deploy validation | Verificare health check, log, metriche e recovery | Servizi osservabili e recuperabili | Da eseguire | — |
| OPS-003 | Neon PostGIS | Progetto Neon teresia-fase1 e database teresia | Verificare PostgreSQL 17, ruolo applicativo ed eseguire PostGIS_Full_Version() | Database dedicato raggiungibile e PostGIS disponibile | Superato | Neon project late-star-34855323, PostGIS 3.5.7 verificato 2026-12-27 |
| OPS-004 | Deploy Render Quarkus e collegamento Neon | Servizio teresia-backend, variabili DB configurate | Verificare stato deploy, log startup, connessione PostgreSQL e migrazione Flyway | Servizio LIVE, Quarkus avviato, DB connesso e V1 applicata | Superato | Deploy iniziale dep-dcopcbkipgvc7389t340 e deploy aggiornato dep-dcopeeeu5ums73802u4g LIVE; log 22:57:18–22:57:28Z: PostgreSQL 17.12, schema V1 up-to-date, Quarkus 3.40.2.1 avviato; health check Render configurato su /q/health |

| OPS-007 | Smoke test API runtime | Backend Render LIVE; database catalogo vuoto | Chiamare `/q/health`, `/api/v1/stores/nearby` con coordinate valide/non valide e `/api/v1/stores/{storeId}` con UUID valido/inesistente | Health verde; nearby 200 con `items: []`; coordinate non valide 400; dettaglio inesistente 404 | Da eseguire | HTTP runtime non ancora invocato direttamente; deploy e DB verificati nei log |
| API-007 | Catalogo punti vendita | Database PostgreSQL/PostGIS e fixture controllate | Inserire retailer/store di test e leggere il negozio tramite API | DTO coerente con identità retailer/store, indirizzo, coordinate e provenienza | Superato | CI run 52181870792, commit backend 809832a |
| API-008 | Ricerca geografica negozi | Catalogo di test con coordinate note | Chiamare `/stores/nearby` con origine e raggio; verificare distanza e validazione coordinate | Solo negozi attivi entro raggio; distanza in metri coerente; input non validi HTTP 400 | Superato | CI run 52181870792, commit backend 809832a |
| API-009 | Dettaglio punto vendita | Store di test noto | Chiamare `/stores/{storeId}` | DTO completo; record non esistente non esposto | Superato | CI run 52181870792, commit backend 809832a |
| DAT-007 | Provenienza coordinate e immagini | Record con fonti/diritti e record senza metadati | Verificare catalogo e API | Coordinate pubblicate solo con provenienza; imageUrl solo con diritti verificati; fallback in assenza | Da eseguire | — |

| API-010 | Migrazioni catalogo | PostgreSQL 16 con PostGIS disponibile | Avviare backend con Flyway e verificare schema/indici/vincoli | Migrazione V1 applicata; PostGIS attivo; coordinate vincolate e indice geografico presente | Superato | CI run 52181870792, commit backend 809832a |
| API-011 | Gate fonti catalogo | Catalogo fixture con fonte approvata e fonte rifiutata | Impostare una fonte come non approvata e ripetere la ricerca | I negozi della fonte non approvata non vengono esposti | Superato | CI run 52181870792, commit backend 809832a |

| API-012 | Filtro insegna | Catalogo fixture con almeno un retailer | Chiamare `/stores/nearby` con brand_key noto e sconosciuto | Il filtro restituisce solo i negozi dell'insegna richiesta | Superato | CI run 52182018520, commit backend ec00aa3 |
| API-013 | Fallback logo insegna autorizzato | Retailer con logo_url e diritti VERIFIED; store senza image_url | Verificare che nearby e detail restituiscano il logo retailer solo se rights reference e stato VERIFIED sono presenti | Entrambi gli endpoint espongono il logo autorizzato; nessun URL immagine non verificato viene esposto | Superato | Backend CI run 52184291826, commit 48b87cc |

## Registro esecuzioni

| Data | Test ID | Esito | Versione / commit | Evidenza | Note |
|---|---|---|---|---|---|
| 2026-12-27 | OPS-004 | Superato | Render deploy dep-dcopcbkipgvc7389t340 / backend 8113d6d | Log Render startup + Neon SQL read-only | Quarkus LIVE, connessione DB, Flyway V1, PostGIS 3.5.7 e indici verificati |
| 2026-12-27 | API-013 | Superato | Backend CI run 52184291826 / commit 48b87cc | Test d'integrazione RestAssured | Fallback logo retailer verificato su nearby e detail, subordinato a rights VERIFIED |
| 2026-12-27 | OPS-004 | Superato | Render deploy dep-dcopeeeu5ums73802u4g / backend 48b87cc | Eventi Render + log runtime + Neon SQL read-only | Auto-deploy su main LIVE; PostgreSQL 17.12 connesso; Flyway schema V1 up-to-date; Quarkus avviato in prod |
| — | — | — | — | — | — |

## Gate di chiusura

Il pilot non può essere dichiarato pronto se i casi bloccanti relativi a fonti e diritti, accuratezza dei prezzi, freschezza live, non persistenza, privacy, sicurezza, flussi mobile e affidabilità operativa non sono superati o formalmente risolti.


| VIS-001 | Identità visiva e UI | Design system approvato e asset finali integrati in una build mobile | Verificare icona launcher su Android/iOS, splash screen, palette, tipografia e componenti nelle schermate principali; controllare contrasto, leggibilità, safe area e stati loading/error/empty | Identità coerente con ADR-014; asset corretti su entrambe le piattaforme; schermate leggibili e accessibili senza regressioni | Da eseguire | Design system e asset tecnici non ancora prodotti; nessuna integrazione effettuata |


| VIS-002 | Token e prima applicazione visuale | Mobile main con design tokens | Eseguire TypeScript, Expo Doctor, export Android e verificare la schermata map-first su Android/iOS | Token importati correttamente; nessun errore di build; palette coerente; ricerca, mappa, catalogo, posizione e selezione restano funzionanti | Da eseguire | Mobile CI run 52185738724 superata sul commit e17d295; test manuale Android/iOS ancora da eseguire |


| VIS-003 | Componenti UI riutilizzabili | Mobile main con `src/components/ui.tsx` | Verificare CI, TypeScript, resa dei pulsanti/brand/tag e touch target su Android/iOS | Componenti condivisi renderizzati correttamente; accessibilità base; nessuna regressione di ricerca e catalogo | Da eseguire | CI run 52186039976 superata (verify, TypeScript, Expo Doctor, Android export, audit); revisione visiva e touch su device ancora da eseguire |


| VIS-004 | Chip di ordinamento condivisi | Mobile main con `ChoiceChip` in `src/components/ui.tsx` | Verificare selezione Prezzo/Distanza in modalità prezzi e Distanza in modalità negozi; controllare stato selezionato, touch target e accessibilità su Android/iOS | Il chip attivo è riconoscibile e annunciato come selezionato; l'ordinamento effettivo resta coerente; nessuna regressione | Da eseguire | Mobile commits e345eb9 / db476f1; CI run 52186654519 superata; test device aperto |


| 2026-12-28 | VIS-004 | CI superata; verifica manuale da eseguire | Mobile e345eb9 / db476f1 | GitHub Actions run 52186654519: verify success | TypeScript, Expo Doctor, Android JS export e audit dipendenze superati; selezione/touch da verificare su device |


| VIS-005 | Schede risultati e feedback inline | Mobile main con `StoreResultCard` e `InlineStatus` | Eseguire CI; verificare lista catalogo e lista offerte con e senza immagini/prezzi; verificare caricamento, catalogo vuoto, risultati vuoti, errore backend e selezione; controllare font scaling e touch target su Android/iOS | Schede coerenti, informazioni essenziali leggibili, nessun prezzo inventato, feedback accessibile e nessuna regressione funzionale | Da eseguire | Mobile commits ca92b86 / 3ccfb0a / ee1ac09; run 52186942862 fallita su TS, fix d6eaf30 applicato; CI fix e device test da acquisire |

### Aggiornamento 2026-12-28 — CI schede risultati

- VIS-005: **CI Superata**, verifica manuale su dispositivo ancora **Da eseguire**. La run 52187006410 sul commit mobile `d6eaf308302551aeef5e9aa839401760ac3ce6a1` ha superato installazione dipendenze, TypeScript, Expo Doctor, Android JavaScript export e audit dipendenze produzione.
- VIS-005 non è complessivamente superato finché non vengono verificati su Android/iOS schede negozi/offerte, stati loading/empty/error, selezione, font scaling, touch target e safe area.
- Registro esecuzioni: 2026-12-28 | VIS-005 | CI Superata; device Da eseguire | mobile commit `d6eaf30`, GitHub Actions run `52187006410` | job verify success, tutti gli step di controllo verdi | La CI non sostituisce la verifica UI nativa.

### Nota di pianificazione — 2026-12-28

Su indicazione utente, la campagna di test manuali (VIS-003/004/005, OPS-007 ed E2E) viene consolidata alla fine della Fase 1, anziché eseguita dopo ogni tranche. Gli esiti CI automatici continuano a essere acquisiti dai workflow, ma i casi manuali restano **Da eseguire** fino alla campagna finale.

Modifiche da coprire nella campagna:
- Layout mobile: campo ricerca a larghezza piena, azioni Cerca prezzi/Negozi affiancate e resa su viewport stretti.
- Pannello risultati scrollabile con mappa sempre fruibile.
- Annunci accessibili, label/hint dei controlli, chip ordinamento e schede risultato.
- API offerte: query 2–160 caratteri, coordinate e raggio finiti, sort ammesso, massimo 20 filtri retailer, limit 1–100; risposta 503 fail-closed senza fonti autorizzate.

### Casi da eseguire nella campagna finale — dettaglio negozio

- Selezione da marker, callout e lista: il dettaglio corretto viene caricato da `GET /api/v1/stores/{storeId}`.
- Telefono e sito sono mostrati solo se presenti nel payload; nessun valore di fallback inventato.
- Se il dettaglio restituisce errore o timeout, il riepilogo resta visibile e utilizzabile.
- Se l'utente seleziona rapidamente negozi diversi, una risposta lenta del negozio precedente non deve sostituire i dettagli del negozio corrente.
- Stato attuale di tutti i casi: **Da eseguire** nella campagna finale Fase 1.

### Casi da eseguire nella campagna finale — filtro insegna

- Le opzioni di filtro sono ricavate esclusivamente dalle insegne presenti nella risposta catalogo.
- Il filtro "Tutte" ripristina marker e lista completi.
- La selezione di una singola insegna filtra contemporaneamente marker mappa e risultati lista.
- Cambiando insegna, la scheda del negozio precedentemente selezionato viene chiusa e le risposte dettaglio obsolete non devono riaprire contenuti non pertinenti.
- Con zero o una sola insegna, i filtri non devono mostrare opzioni inutili.
- Stato: **Da eseguire** nella campagna finale.

### Casi aggiuntivi campagna finale — ricerca e accessibilità

- Input ricerca accetta al massimo 160 caratteri, non applica autocorrezione e comunica allo screen reader i requisiti minimi.
- I selettori del raggio annunciano il valore e lo stato selezionato.
- Verificare che il comportamento resti coerente con i limiti OpenAPI e con tastiera/screen reader su entrambe le piattaforme.
- Stato: **Da eseguire** nella campagna finale Fase 1.


### Aggiornamento — correttezza badge disponibilità offerte

- Aggiunta copertura alla campagna finale: senza risposta valida/ `checkedAt`, la schermata offerte deve mostrare "NON DISPONIBILE" e non "LIVE"; dopo una risposta valida con timestamp deve mostrare "LIVE".
- In modalità negozi deve restare visibile "CATALOGO" indipendentemente dallo stato offerte.
- Stato: **Da eseguire** nella campagna manuale finale. CI del commit mobile `cd03f4031e3f4579b07040baac65779f5fca3153` da acquisire.

- Registro CI aggiornato: backend run **52247178309** / commit `d03b7b9` — **Superato**. Mobile run **52248014089** / commit `cd03f40` — **In corso**, non conteggiata come superata. La verifica manuale del badge resta Da eseguire nella campagna finale.

- Chiusura CI: mobile run **52248014089** / commit `cd03f40` — **Superato** (workflow verify completato success). Il caso manuale relativo alla distinzione LIVE/NON DISPONIBILE resta **Da eseguire**.


### Nuovi casi — diagnostica ricerca e contratto adapter

| ID | Area | Prerequisiti | Procedura | Risultato atteso | Esito | Evidenza / commit |
|---|---|---|---|---|---|---|
| MOB-008 | Errori ricerca offerte | Mobile aggiornato; backend che restituisce 503/API error o non raggiungibile | Cercare un prodotto senza fonti autorizzate; ripetere con backend irraggiungibile; verificare codice e request ID | L'assenza fonti è presentata come gate G1; errori rete/API sono distinguibili; request ID mostrato solo se presente; mai mostrato LIVE senza risposta valida | Da eseguire | Mobile 1b4e7bd; test manuale finale |
| API-014 | Contratto provider-neutral offerte | Backend con OfferSourceAdapter | Verificare che il contratto rappresenti query/origine/raggio/filtri e che il payload conservi prezzo, prezzo unitario, validità, loyalty, condizioni e provenienza | Contratto indipendente dal provider; nessun adapter attivo senza autorizzazione downstream G1; endpoint pubblico resta fail-closed | Da eseguire | Backend be5a2c2; CI run 52248626893 queued al controllo |

- La CI automatica del backend era queued al momento dell'aggiornamento; la CI mobile non era ancora reperibile per il commit indicato. Nessun caso viene marcato Superato senza esito.
- MOB-008 e API-014 sono inclusi nella campagna finale/controllo CI; non avviare test manuali intermedi.

- MOB-008: controlli automatici mobile coperti dalla Mobile CI run 52248640601 (success) sul commit 1b4e7bd; il caso manuale resta Da eseguire nella campagna finale.
- API-014: aggiunto OfferSourceAdapterTest con verifiche di copia difensiva/immutabilità di filtri e offerte. Backend CI run 52248759994 è queued sul commit c37a71a; caso non ancora Superato.


### Nuovi casi — orchestrazione multi-fonte

| ID | Area | Prerequisiti | Procedura | Risultato atteso | Esito | Evidenza / commit |
|---|---|---|---|---|---|---|
| API-015 | Gate autorizzazione adapter | OfferSearchOrchestrator e adapter di test | Verificare gate globale disabilitato e adapter non autorizzato | Nessun adapter viene invocato e lo stato è UNAVAILABLE | Da eseguire | Backend `c8fd518`; test `627232b` |
| API-016 | Risposta multi-fonte parziale | Due adapter autorizzati, uno fallisce | Eseguire orchestrazione con una fonte disponibile e una in errore | Risultati validi conservati, stato PARTIAL, timestamp e fonti riuscite valorizzati | Da eseguire | Backend `c8fd518`; test `627232b` |
| API-017 | Integrità provenienza fonte | Adapter di test con sourceId incoerente | Restituire una risposta con sourceId diverso da quello dell'adapter | Risposta scartata, nessun risultato attribuito a fonte errata | Da eseguire | Backend `c8fd518`; test `627232b` |

- I test automatici sono stati aggiunti ma non ancora dichiarati superati: esito CI da acquisire.
- L'orchestratore non è esposto dall'endpoint e non attiva alcuna fonte; G1 resta aperto.


### Nuovi casi — validazione payload offerta

| ID | Area | Prerequisiti | Procedura | Risultato atteso | Esito | Evidenza / commit |
|---|---|---|---|---|---|---|
| API-018 | Validazione payload offerta | Record Offer normalizzato | Costruire payload con identità/prezzo/valuta/EAN/date validi e casi malformati | Payload coerenti accettati; prezzo negativo, valuta/EAN non validi e intervallo invertito rifiutati | Da eseguire | Backend `d589aaf`; test `43b7506`; CI 52254260099 success |


| ID | Area | Caso | Prerequisiti / passi | Risultato atteso | Stato |
|---|---|---|---|---|---|
| API-019 | Prezzi unitari | Normalizzazione denominatori espliciti | Eseguire i test UnitPriceNormalizerTest su g/kg, ml/l e pezzi | Prezzi normalizzati solo all'interno della stessa dimensione fisica | Superato | CI backend 52254260099, commit 9483997 |
| API-020 | Prezzi unitari | Rifiuto unità ambigue | Eseguire test con unità mancanti, negative, zero o non riconosciute | Nessun valore comparabile viene prodotto | Superato | CI backend 52254260099, commit 9483997 |


| ID | Area | Caso | Prerequisiti / passi | Risultato atteso | Stato |
|---|---|---|---|---|---|
| API-021 | Comparatore | Prezzo confezione + prezzo unitario | Fornire prezzo confezione e quantità netta esplicita (es. 500 g, 750 ml) | Conserva il prezzo confezione e calcola €/kg o €/l | Superato | CI backend 52254260099, commit 9483997 |
| API-022 | Comparatore | Confronto unità compatibili | Confrontare g/kg, ml/l, conteggi, m/cm e m² | Normalizza nella stessa unità di riferimento; non confronta dimensioni o valute diverse | Superato | CI backend 52254260099, commit 9483997 |
| API-023 | Comparatore | Quantità sconosciuta | Omettere quantità o fornire unità ambigua | Prezzo confezione disponibile, prezzo unitario non disponibile; nessuna stima | Superato | CI backend 52254260099, commit 9483997 |


### Nuovi casi — quantità confezione, prezzo unitario e UI

| ID | Area | Prerequisiti | Procedura | Risultato atteso | Esito | Evidenza / commit |
|---|---|---|---|---|---|---|
| API-024 | Modello offerta | OfferSourceAdapter aggiornato | Creare un'offerta con prezzo confezione, quantità netta e unità esplicite; verificare la normalizzazione | Prezzo confezione invariato e prezzo unitario calcolato nella dimensione di riferimento corretta | Superato | Backend 51766ef; test fb44442/8f2471f; CI 52254260099 success |
| API-025 | Prezzo quotato da fonte | Fonte di test con denominatore esplicito (es. 0,149 €/100 ml) | Normalizzare il prezzo quotato senza inventare la quantità confezione | Conversione a €/l corretta; denominatore assente o non supportato non confrontabile | Superato | Backend 51766ef; test fb44442; CI 52254260099 success |
| API-026 | Integrità quantità confezione | Payload Offer | Omettere una sola tra quantità e unità oppure fornire quantità nulla/negativa | Payload incoerente rifiutato; nessun prezzo unitario stimato | Superato | Test fb44442/8f2471f; CI 52254260099 success |
| MOB-009 | Prezzo confezione e unitario | Risposta API con packageQuantity/packageUnit e unitAmount/unit | Verificare scheda selezionata e card risultati con e senza quantità; provare ordinamento unitario su unità/valute omogenee ed eterogenee | Prezzo confezione sempre visibile; quantità e prezzo unitario mostrati solo se disponibili; ranking non confronta unità o valute differenti | Da eseguire | Mobile b70e7d6/28eac26/fbce6e1/82df858; Mobile CI 52254641618 success; device test finale |


- API-019…API-026: test automatici backend Superati nella CI run 52254260099 (commit 9483997). I casi coprono normalizzazione da confezione, denominatore quotato, compatibilità e rifiuto quantità incoerenti.
- MOB-009: Mobile CI run 52254318336 superata (TypeScript, Expo Doctor, Android export e audit); test manuale su dispositivo e verifica con risposta API reale ancora Da eseguire.


- OPS: Render deploy dep-dcp1jba9lscs73di3p00 sul commit 9483997 terminato LIVE in Validation tramite auto-deploy. Questo non chiude gli smoke test HTTP: /q/health e gli endpoint applicativi non sono stati verificati direttamente in questa tranche. Non è stato eseguito alcun deploy Production.

- MOB-009: Mobile CI run 52254641618 sul commit 82df858 Superata; include TypeScript, Expo Doctor, Android JS export e audit dipendenze. Il test manuale su device e con una risposta API reale resta Da eseguire.


### Nuovo caso — proiezione REST del prezzo

| ID | Area | Prerequisiti | Procedura | Risultato atteso | Esito | Evidenza / commit |
|---|---|---|---|---|---|---|
| API-027 | DTO prezzo REST | OfferPriceView e OfferSourceAdapter disponibili | Proiettare offerte con quantità confezione, denominatore fonte esplicito e dati insufficienti | Prezzo confezione/currency sempre mantenuti; unitAmount/unit normalizzati solo se supportati; campi null se non confrontabile | Superato | Backend commit fa48925; CI 52255002761 success |

- API-027: test automatici OfferPriceViewTest Superati nella Backend CI run 52255002761 (commit fa48925). La verifica riguarda la proiezione DTO, non l'invocazione dell'endpoint pubblico.

- OPS: deploy automatico Validation dep-dcp1lji9lscs73di6jvg sul commit fa48925 terminato LIVE. Non considerare questo come test dell'endpoint offerte: G1 è ancora aperto e la route resta 503; smoke test HTTP diretti da eseguire.


| API-028 | Orchestrazione fonti | Adapter mock configurati/non configurati/autorizzati e adapter con risposta parziale/errore | Eseguire la ricerca con gate OFF e ON, verificando la diagnostica per fonte | Gate OFF non invoca adapter; non configurati/non autorizzati esclusi; latenza, timestamp e conteggio registrati per le fonti interrogate; errore isolato e risultato complessivo partial; dettagli interni non esposti | Superato | Backend commit 4f72dcb; CI 52256242122 success |

- API-028: test automatici superati nella Backend CI run 52256242122 (commit 4f72dcb). La prova usa adapter mock; nessuna fonte commerciale reale è stata attivata.

- Deploy Validation dep-dcp1pc29lscs73dibabg LIVE; i test automatici API-028 sono superati. Il deploy non sostituisce test HTTP dell'endpoint né test end-to-end con provider reale. Due warning Vert.x BlockedThreadChecker solo durante bootstrap (circa 3 s); nessuna ricorrenza immediata nei log consultati.


| API-029 | Mapping stato fonti REST | OfferSourceStatusView e SourceStatus dell'orchestratore | Mappare fonti success, partial, unavailable e not_authorized | Valori e campi allineati allo schema OpenAPI SourceStatus; nessun dettaglio eccezione esposto | Superato | Backend commit 63bff75; CI 52256615417 success |

- API-029: test automatici OfferSourceStatusViewTest Superati nella Backend CI run 52256615417 (commit 63bff75). DTO REST non ancora invocato dalla route pubblica.


## API offerte — contratto completo (tranche 28/12/2026)

| ID | Area | Prerequisiti / scenario | Passi automatici | Risultato atteso | Stato | Evidenza |
|---|---|---|---|---|---|---|
| API-030 | Associazione offerta–negozio | Adapter sintetico; store con retailerKey corrispondente e store mismatch | Assemblare risultati con UUID valido, retailer corretto e retailer errato | Solo l'offerta associata a negozio verificato è restituita; mismatch escluso e completezza parziale | Superato | Backend commit 6704843 + 36261980; CI 52259125430 success; OfferMapSearchServiceTest |
| API-031 | Distanza e ordinamenti | Negozi sintetici con distanze PostGIS note | Ordinare per distanza, prezzo e prezzo unitario | Distanza crescente; prezzo per valuta; unit price per unità di riferimento e valuta | Superato | Backend commit 6704843 + 36261980; CI 52259125430 success; OfferMapSearchServiceTest |
| API-032 | Stato e copertura fonti | Adapter successivo/parziale/non autorizzato/non configurato | Verificare mapping SourceStatus e risposta 503 diagnostica | Stati REST ammessi, latenza/checkedAt/resultCount/coverageNote; nessun dettaglio eccezione | Superato | Backend commit 6704843 + 36261980; CI 52259125430 success; OfferSourceStatusViewTest + route |
| API-033 | Prezzo e promozione | Offerta con quantità netta, validità, condizioni e loyalty | Assemblare il DTO REST e verificare i campi | Prezzo confezione distinto dal prezzo unitario; validità/condizioni/loyalty fedeli alla fonte | Superato | Backend commit 6704843 + 36261980; CI 52259125430 success; OfferMapSearchServiceTest |
| API-034 | Contratto completo | Adapter e repository sintetici; gate live attivo solo nel test | Eseguire assemblaggio servizio completo e test route fail-closed | Schema LiveMapResponse coerente; fonte sempre associata; risultati filtrati; gate produzione invariato | Superato | Backend commit 6704843 + 36261980; CI 52259125430 success; OfferMapSearchServiceTest + OffersMapResourceTest |

Nota: i test di assemblaggio usano adapter e negozi sintetici esclusivamente nel test. Non validano ancora la query PostGIS contro un catalogo popolato; lo smoke test DB/runtime e la campagna manuale restano separati. La CI 52258876564 è in corso.


- Aggiornamento CI: la prima run backend 52258876564 ha compilato correttamente il progetto e ha eseguito 30 test; un'unica asserzione del test nuovo si aspettava `comparable` invece di `conditional` per un'offerta con condizioni promozionali. Corretta l'aspettativa nel commit backend `36261980bbb1cb77f5d04a6f54bb85ad1f73de83`; nuova CI 52259125430 avviata, esito ancora da verificare. La logica applicativa è coerente: una condizione promozionale rende il confronto `conditional`.


- API-030–API-034: suite automatica backend completata con esito **Superato** nella CI 52259125430 sul commit correttivo 36261980. Copertura: assemblaggio del servizio con adapter/repository sintetici, mismatch retailer, ordinamento per prezzo unitario e distanza, prezzo confezione/unitario, validità, condizioni e provenienza. La query PostGIS vera è compilata ma resta da verificare con smoke test DB/runtime su catalogo reale; nessun record retail è stato inserito.


- Runtime OPS: deploy Validation `dep-dcp22961egvs73c86vhg` LIVE e bootstrap Quarkus/Neon/Flyway confermato dai log. Smoke test HTTP su `/q/health` e `/api/v1/offers/map` ancora Da eseguire da client esterno; nessuna verifica manuale dichiarata.

## Catalogo retailer e fonte open data Milano — 28/12/2026

| ID | Area | Prerequisiti / scenario | Passi automatici | Risultato atteso | Stato | Evidenza |
|---|---|---|---|---|---|---|
| CAT-001 | Registrazione fonte catalogo DS49 | Dataset Comune di Milano DS49 e licenza CC BY 4.0 verificati | Verificare record catalog_sources per nome, owner, access_mode, terms_reference, rights_status ed enabled | Fonte registrata con attribuzione/licenza esplicita, diritti approvati e abilitazione limitata al catalogo negozi | Superato | Neon project late-star-34855323, DB teresia; source id c093238b-ba00-4345-a806-cc13d6121357; verifica SQL 2026-12-28 |
| CAT-002 | Anagrafica insegne pilot | Fonte regionale/comunale e locator ufficiali confermano le insegne | Verificare retailers per brand_key Esselunga, Carrefour, Conad, Coop e Tigros | Cinque anagrafiche retailer attive, senza loghi non autorizzati | Superato | Neon SQL 2026-12-28; 5 retailer inseriti; logo_rights_status NOT_AVAILABLE |
| CAT-003 | Catalogo negozi effettivi | CSV DS49 acquisito, record filtrati per settore alimentare e classificazione verificata | Importare solo record pertinenti; verificare insegna, indirizzo, coordinate, accuratezza e stato; chiamare nearby | Nessun esercizio non alimentare o record incerto viene attivato; nearby espone solo store verificati | Da eseguire | CSV non ancora acquisito/importato; stores=0 |
| CAT-004 | Attribuzione e copertura fonte | Dataset DS49 CC BY 4.0 | Verificare attribuzione, data rilevazione, copertura e caveat per record importati | Attribuzione Comune di Milano; limite esercizi di vicinato dichiarato; nessuna pretesa di copertura completa | Da eseguire | Metadati ufficiali dataset verificati 2026-12-28 |

### Registro esecuzioni — 28/12/2026

| Data | Test ID | Esito | Versione / commit | Evidenza | Note |
|---|---|---|---|---|---|
| 2026-12-28 | CAT-001 | Superato | DB Neon teresia | Query SQL: fonte DS49 presente, rights_status=APPROVED, enabled=true | Abilitazione limitata al catalogo anagrafico; non autorizza offerte live |
| 2026-12-28 | CAT-002 | Superato | DB Neon teresia | Query SQL: 5 retailer ACTIVE | Nessun logo pubblicato |


### Verifica runtime catalogo — 28/12/2026

- Health endpoint `GET /q/health`: risposta osservata dall'utente con `status=UP` e controllo connessione database `UP`.
- Ricerca `GET /api/v1/stores/nearby?lat=45.4642&lon=9.1900`: risposta `{"items":[]}`, coerente con il conteggio Neon verificato `stores=0`. Non è un errore della query: non sono ancora stati importati punti vendita.
- Validazione coordinate: richiesta senza coordinate valide restituisce `INVALID_COORDINATES`; il controllo rifiuta input non WGS84 valido.
- Verifica SQL aggiuntiva su Neon: 1 fonte DS49 (APPROVED, enabled=true), 5 retailer ACTIVE (Carrefour, Conad, Coop, Esselunga, Tigros), 0 retail_operators, 0 stores. Logo rights per i cinque retailer: NOT_AVAILABLE.
- La fonte DS49 è registrata esclusivamente per il catalogo anagrafico; non abilita prezzi/offerte né immagini. Il CSV/endpoint dati non è stato acquisito in questa sessione e CAT-003 resta Da eseguire.


## DS49 — acquisizione e profilazione CSV — 28/12/2026

| ID | Area | Prerequisiti / scenario | Passi automatici | Risultato atteso | Stato | Evidenza |
|---|---|---|---|---|---|---|
| CAT-005 | Integrità e profilazione DS49 | CSV ufficiale committato in teresia-docs/main | Leggere intestazioni, contare record, classificare settore/ATECO, verificare coordinate e campi obbligatori | Profilo riproducibile; record alimentari distinti da supermercati/minimarket; anomalie documentate | Superato | teresia-docs/main download/ds49_commercio_esercizi_vicinato_sede_fissa.csv; 28.387 righe dati; profilazione 28/12/2026 |
| CAT-006 | Migrazione staging candidati | Backend migration V2 e deploy Validation | Verificare tabella store_import_candidates e vincoli; importare candidati alimentari con raw_record e data-quality flags | Record in sola staging, tutti PENDING_REVIEW; nessuna pubblicazione nella ricerca nearby | Da eseguire | Backend commit 8b004ffd; CI 52264968732 success; Render deploy dep-dcp2jp15efls73fhm6v0 in aggiornamento al momento della registrazione |
| CAT-007 | Riconciliazione candidati retailer | Candidati DS49 con insegna/ATECO/indirizzo | Confrontare con master retailer e fonti ufficiali | Match documentati per insegna/operatore; nessuna associazione ambigua | Da eseguire | Quattro Carrefour Express riconciliati e promossi (CAT-009); altri candidati e insegne restano da verificare |

### Esito profilazione CSV

- File acquisito dal repository: 6.263.069 byte, 18 colonne, 28.387 record dati.
- 8.004 record hanno il token di settore `Alimentare` o `Alimentare ittico`; non sono sinonimo di supermercato.
- 7.378 record del gruppo alimentare non riportano codice ATECO; 120 non hanno entrambe le coordinate; 1.170 non riportano CAP.
- 2.854 record alimentari hanno anche il settore non alimentare.
- ATECO `47.11.20 - Supermercati`: 14 record, coordinate presenti; 3 insegna `di per di`, 1 `gs`, 10 senza insegna. Nessun match automatico con Esselunga, Carrefour, Conad, Coop o Tigros.
- ATECO `47.11.40 - Minimercati`: 164 record, 3 senza coordinate; le descrizioni/settorI includono casi non coerenti con un minimarket, quindi non sono attivabili in blocco.
- I controlli di indirizzo/coordinate rilevano numerose co-occorrenze; non vengono eliminate automaticamente perché più unità possono condividere civico o punto cartografico.
- Nessun record DS49 viene inserito direttamente in `stores` finché insegna, operatività, coordinate e pertinenza commerciale non sono verificate.


### Esecuzione CAT-006 / CAT-008 — 28/12/2026

| ID | Area | Prerequisiti / scenario | Passi automatici | Risultato atteso | Stato | Evidenza |
|---|---|---|---|---|---|---|
| CAT-006 | Migration e import staging DS49 | Backend V2 deployata e CSV ufficiale disponibile su docs/main | Verificare tabella; importare record alimentari con source_ref univoco, raw_record e flag; controllare conteggi | 8.004 candidati conservati solo in staging, tutti PENDING_REVIEW; nessuna promozione automatica | Superato | Neon SQL 28/12/2026; 8.004 inseriti; source id c093238b-ba00-4345-a806-cc13d6121357; Render dep-dcp2jp15efls73fhm6v0 LIVE; CI 52264968732 success |
| CAT-008 | Geografia PostGIS dei candidati | Staging DS49 popolato; coordinate originali valide o mancanti | Verificare trigger geography, conteggio location e calcolo ST_Distance da Piazza Duomo | 7.884 location valorizzate, 120 NULL per coordinate mancanti; ST_Distance restituisce distanze coerenti; nessun record promosso | Superato | Neon SQL 28/12/2026; 7.884 spatial_candidates; query nearest 5 eseguita |

Registro esecuzioni:
| Data | Test ID | Esito | Versione / commit | Evidenza | Note |
|---|---|---|---|---|---|
| 2026-12-28 | CAT-005 | Superato | CSV DS49 in teresia-docs/main | 28.387 righe; 8.004 candidati alimentari profilati | Non equivale a supermercati verificati |
| 2026-12-28 | CAT-006 | Superato | Backend 8b004ffd; Render dep-dcp2jp15efls73fhm6v0 | 8.004 righe inserite in store_import_candidates; tutte PENDING_REVIEW | stores resta 0 |
| 2026-12-28 | CAT-008 | Superato | Neon DB teresia | 7.884 geography valorizzate; 120 senza coordinate; ST_Distance eseguita | Verifica solo staging, non nearby pubblico |



### Primo lotto Carrefour Express verificato — 28/12/2026

| ID | Area | Prerequisiti / scenario | Passi automatici | Risultato atteso | Stato | Evidenza |
|---|---|---|---|---|---|---|
| CAT-009 | Promozione controllata candidati a catalogo | DS49 candidate; pagina ufficiale Carrefour attiva e indirizzo corrispondente; coordinate dal link mappa ufficiale | Riconciliare retailer; promuovere 4 record in stores; eseguire query PostGIS nearby equivalente | Quattro store ACTIVE associati a Carrefour e fonte approvata; distanza calcolata; nessun logo non autorizzato | Superato | Neon SQL 28/12/2026; 4 stores; 4 candidates ACCEPTED; coordinate ufficiali store locator; query PostGIS 5 km |
| CAT-010 | Smoke test HTTP nearby con catalogo reale | Render Validation LIVE; quattro store attivi | Chiamare GET /api/v1/stores/nearby?lat=45.4642&lon=9.1900&radiusKm=5 | HTTP 200 con quattro store e distanze coerenti con query DB | Superato | Risposta HTTP reale fornita dall'utente il 28/12/2026: Via Fontana 1.246 m; Via Cosseria 1.413 m; Via Giovanni da Milano 2.774 m; Viale Gran Sasso 3.089 m; coordinate e locationVerifiedAt presenti; distanceType=straight_line |

Fonti ufficiali di verifica:
- Carrefour Express Via Cosseria 1: https://www.carrefour.it/punti-vendita/carrefour-express-milano-via-cosseria-n1-5298.html
- Carrefour Express Via Fontana 22: https://www.carrefour.it/punti-vendita/carrefour-express-milano-via-fontana-22-4922.html
- Carrefour Express Via Giovanni da Milano 7: https://www.carrefour.it/punti-vendita/carrefour-express-milano-via-giovanni-da-milano-7-5070.html
- Carrefour Express Viale Gran Sasso 3: https://www.carrefour.it/punti-vendita/carrefour-express-milano-viale-gran-sasso-3-5252.html

Le coordinate salvate sono quelle del link Google Maps “Calcola il percorso” delle pagine ufficiali, non un'approssimazione generata. Il campo di accuratezza metrica resta NULL perché Carrefour non dichiara un raggio di precisione.


## Cartografia MapLibre / OpenFreeMap — 2026-12-28

| ID | Area | Prerequisiti / scenario | Passi | Risultato atteso | Stato | Evidenza |
|---|---|---|---|---|---|---|
| MOB-011 | Mappa nativa MapLibre e cartografia OpenFreeMap | APK Android rigenerato dopo il commit mobile `6af9c5fe`; connessione Internet; backend Validation disponibile | Installare APK; aprire la schermata; verificare rendering e attribution; spostare/zoomare la mappa; caricare Negozi; selezionare marker e card; concedere/negare posizione e riprovare; ripetere con rete disattivata/riattivata | Stile Positron visibile; marker negozi/prezzi interattivi; centro mappa aggiornato dopo pan; posizione utente visibile solo dopo consenso; API e distanze invariate; in errore tile messaggio chiaro e lista ancora consultabile; nessuna chiave Google richiesta | Da eseguire | Implementazione mobile su main commit 6af9c5fe; CI e prova device da verificare |


### Evidenza CI migrazione cartografica — 28/12/2026

- Mobile CI run **52268883228**, commit `6af9c5fe8f9c429f8ffc29d952170b30c3d256ea`: **Superato** per installazione dipendenze, TypeScript, Expo Doctor, export Android e audit dipendenze production.
- La CI non ha eseguito il build Gradle nativo. MOB-011 resta Da eseguire fino alla build APK e alla prova su dispositivo: rendering, attribution, pan/zoom, marker, posizione, gestione errore/rete.


## G1 — Qualificazione AZ Labs Grocery API (2026-12-28)

| ID | Area | Prerequisiti / scenario | Passi | Risultato atteso | Stato | Evidenza |
|---|---|---|---|---|---|---|
| SRC-001 | Quota gratuita e copertura Italia | Account AZ Labs Free; secret configurato su Render Validation | Leggere `/api/v1/grocery/stores?country=it`; registrare piano e insegne incluse senza eseguire upgrade | Piano Free confermato; Esselunga, Lidl e Aldi incluse; Iperal, Conad, Carrefour e Coop escluse; nessuna spesa o ricerca prodotto | Superato | Probe startup Render LIVE; HTTP 200, plan=free, 7 retailer. Nessuna chiamata a `/usage` necessaria per questa verifica |
| SRC-002 | Ricerca reale shopper-initiated | SRC-001 completato e diritti upstream preliminarmente autorizzati | Eseguire una singola ricerca `latte` via backend/API di prova; esaminare risposta e header; non persistere payload/prezzi | Risposta live con sourceKind, priceChannel, locationStatus, priceLocation, observedAt, fetchedAt, cacheStatus, attribuzione e URL retailer; quota contabilizzata; nessun dato di esempio trattato come live | Bloccato | Nessuna ricerca prodotto eseguita: AZ Labs non concede diritti upstream; attendere autorizzazione retailer o fonte alternativa autorizzata |
| SRC-003 | Diritti upstream per retailer | Copertura Free verificata: Esselunga, Lidl, Aldi | Verificare termini e restrizioni ufficiali per ogni insegna; ottenere autorizzazione scritta dove richiesta | Per ogni retailer esiste evidenza che consente la visualizzazione prevista; contenuti non autorizzati esclusi | Bloccato | AZ Labs non ha accordi upstream. Esselunga dichiara che la riproduzione/pubblicazione/distribuzione dei contenuti richiede consenso scritto; per Lidl e ALDI non è stata individuata evidenza sufficiente di licenza per redistribuzione da parte di Teresia |
| SRC-004 | Corrispondenza geografica | SRC-002 completato | Confrontare priceLocation/locationStatus/priceChannel e identificativi retailer con store Teresia verificati | Prezzo associato a una filiale solo se la corrispondenza è esatta e documentata; altrimenti mostrato come prezzo online/di zona o escluso dalla mappa negozi | Da eseguire | La documentazione distingue prezzi online, zona postale e filiale; mapping non ancora dimostrato |
| SRC-005 | Freschezza e non persistenza | Adapter implementato e testato | Verificare timestamp, cache provider, header no-store e assenza di persistenza lato Teresia | Nessun archivio prezzi locale; attribuzione, timestamp e link preservati; dati scaduti/di osservazione non confusi con offerte attuali | Da eseguire | Requisiti ricavati dalla documentazione provider; implementazione non avviata |


| SRC-006 | AZ Labs account retailer coverage probe | `AZLABS_API_KEY` configured on Render Validation | Observe backend startup logs after deployment; verify HTTP 200 retailer directory, plan name and exact `includedInPlan` flags | Only zero-credit `/stores?country=it` called; no API key or raw payload logged; plan coverage recorded | Superato | Render deploy `dep-dcp3camt77fs73a6ce1g` LIVE; `plan=free`; included: Esselunga, Lidl, Aldi; excluded: Iperal, Conad, Carrefour, Coop |


## Teresia Price Engine — matching identità prodotto (28/12/2026)

| ID | Area | Prerequisiti / scenario | Passi | Risultato atteso | Stato | Evidenza |
|---|---|---|---|---|---|---|
| DAT-008 | Matching deterministico identità prodotto | Backend commit `08cd48f268308b856ef9154e620ca08c1955dc3e`; JUnit `ProductIdentityMatcherTest` | Eseguire CI backend; verificare GTIN identico, check digit, GTIN discordante, fallback nome+marca+quantità con unità equivalenti, conflitto marca/formato, dati insufficienti e GTIN invalido | Match solo su GTIN valido esatto o attributi forti completi; nessun merge su solo nome o su GTIN conflittuale; unità equivalenti normalizzate correttamente | Superato | CI backend run `52275996209` sul commit `28f675c57aa4e05c994887839cb06d9f324cce64` success; 37 test totali, 7/7 matcher |

Nota: DAT-008 verifica solo la logica di identità in memoria. Non dimostra ancora catalogo persistente, matching su dati reali, qualità EAN delle fonti o integrazione con offerte/store. I test manuali e la campagna E2E restano consolidati alla fine della Fase 1.


| OPS-008 | Avvio backend senza credenziali provider opzionali | Nessuna variabile `AZLABS_API_KEY` nell'ambiente CI/dev | Avviare Quarkus tramite la suite `@QuarkusTest` e osservare il probe | Backend avviabile; probe AZ Labs salta in modo sicuro senza chiave; nessun errore di configurazione e nessuna chiamata di rete | Superato | Fix `Optional<String>` commit `28f675c57aa4e05c994887839cb06d9f324cce64`; CI run `52275996209` success, suite Quarkus avviata senza credenziale |


| DAT-009 | Schema catalogo canonico prodotti e validazione GTIN DB | Backend commit `651a6efa63f58b14ebf2166befe59bd6f44010ff`; migration V3/V4; Neon Validation | Eseguire CI; verificare tabelle `products` e `product_identifiers`, vincolo GTIN con check digit, assenza di dati seed; verificare deploy Render e log Flyway fino a V4 | Catalogo prodotto vuoto e pronto per identità canoniche; GTIN validi accettati, check digit errati rifiutati; nessuna tabella o persistenza di prezzi/offerte; servizio LIVE | Da eseguire | CI run `52276896227` success, 39 test (schema 2/2); V3 applicata su Validation; deploy V4 Render in attesa |


## Autorizzazioni retailer — discovery canali ufficiali (28/12/2026)

| ID | Area | Prerequisiti / scenario | Passi | Risultato atteso | Stato | Evidenza |
|---|---|---|---|---|---|---|
| AUTH-001 | Canale partnership Esselunga | Ricognizione su pagine ufficiali | Verificare pagina partnership e contatti societari; distinguere da ufficio stampa | Canale ufficiale di instradamento individuato; nessun invio implicito | Superato | Area stampa ufficiale rinvia le partnership a modulo dedicato; sede amministrativa e centralino identificati |
| AUTH-002 | Canale corporate Lidl Italia | Ricognizione su pagine ufficiali | Verificare Direzione Generale, centralino, PEC e ufficio comunicazione | Contatti ufficiali distinti per instradamento, senza confondere stampa con partnership | Superato | Direzione Generale, centralino e PEC societaria pubblicati; stampa@lidl.it classificata come Ufficio Comunicazione |
| AUTH-003 | Canale corporate ALDI Italia | Ricognizione su pagine ufficiali | Verificare sede societaria, PEC e contatto ufficio stampa | Contatti ufficiali individuati; assenza di recapito diretto data partnership esplicitata | Superato | Sede e PEC societaria pubblicate; ufficio stampa identificato solo come possibile instradamento |
| AUTH-004 | Invio delle prime richieste | AUTH-001…003 completati; destinatario business corretto identificato | Inviare messaggi personalizzati solo dopo avere individuato il destinatario competente; registrare data e ricevuta | Invio tracciato e stato REQUESTED; nessun invio a caselle stampa generiche per finalità non pertinenti | Da eseguire | Nessuna richiesta inviata in questa tranche |
| AUTH-005 | Autorizzazione test privato | Risposta scritta del titolare competente | Verificare soggetto concedente, categorie dati, ambiente, finalità, accesso, territorio, conservazione, attribuzione e revoca | Perimetro scritto verificato e registrato prima di qualsiasi raccolta | Bloccato | In attesa di riscontro dei retailer |


## Registro granulare autorizzazioni fonti — 28/12/2026

| ID | Area | Prerequisiti / scenario | Passi | Risultato atteso | Stato | Evidenza |
|---|---|---|---|---|---|---|
| DAT-010 | Schema registro diritti per categoria | Backend V5 migration applicata su PostgreSQL | Verificare tabella, FK fonte/retailer, categorie, status, scope e vincoli APPROVED | Una fonte non può risultare APPROVED senza operazioni, territorio, finalità, conferma diritti provider/upstream, evidenza, versione termini e revisione | Superato | Neon Validation SQL 28/12/2026: `source_data_rights` presente; commit `2ea4043cc911e444155fb0c2d28c3a562c5c16d2`; Render deploy `dep-dcp3tpg3o20c739revp0` LIVE |
| DAT-011 | Policy autorizzazione fail-closed | JUnit SourceRightsPolicyTest | Verificare fonte pending, evidenze mancanti, diritti upstream mancanti, categoria, retailer, operazione, finalità, territorio e scadenza | Solo grant completo, approvato, attivo e coerente con la richiesta è ammesso | Superato | CI backend run 52278666623: 45 test, 0 failure/error; SourceRightsPolicyTest 6/6 |
| DAT-012 | Integrazione runtime del registro | DAT-010 e DAT-011 superati | Verificare che OfferSearchOrchestrator consulti SourceRightsChecker prima di chiamare l'adapter | Nessun adapter viene invocato senza grant valido per il perimetro richiesto | Superato | CI backend run 52279151656: 47 test, 0 failure/error; test rights denial prevents adapter invocation |


| DAT-013 | Chiave stabile fonte-adapter | Migration V6 applicata | Verificare source_key univoca, formato e comportamento null per fonti non onboarded | Solo fonti esplicitamente mappate possono essere cercate nel registro | Superato | Neon Validation SQL 28/12/2026: `catalog_sources.source_key` presente e nullable; deploy `dep-dcp3tpg3o20c739revp0` LIVE |
| DAT-014 | Autorizzazione runtime per retailer | DAT-010…013 e CI superati | Verificare grant per ogni retailer selezionato, grant source-wide per ricerca non filtrata, FETCH+DISPLAY, territorio e finalità | Scope incompleto o fonte non mappata non invoca l'adapter | Superato | CI backend run 52279151656: SourceRightsAuthorizerTest e test orchestrator superati |


## Fonte Esselunga — qualificazione e adapter (28/12/2026)

| ID | Area | Prerequisiti / scenario | Procedura | Risultato atteso | Esito | Evidenza / commit |
|---|---|---|---|---|---|---|
| DAT-015 | Evidenza autorizzazione Esselunga | Comunicazione del titolare competente ricevuta dal project owner | Archiviare testo originale; verificare soggetto, app consumer, finalità commerciali, prezzi/promozioni, immagini, attribution, territorio, durata/revoca e rate limit | Grant DB APPROVED solo per scope esplicitamente concesso; scope non coperto negato | Bloccato | Il project owner riferisce consenso e indicazione endpoint il 28/12/2026; testo originale e scope completo non ancora allegati |
| DAT-016 | Parser Digital Grid Esselunga | Fixture JSON rappresentativa fornita dal project owner | Testare mapping code/id/title/prezzo, array promozionali allineati, date ISO-8601, valori vuoti/zero, percentuali e payload incompleti | Parsing deterministico; nessun EAN inventato; nessun prezzo promo non valido; nessuna immagine esposta senza diritto | Da eseguire | Specifica `ESSELUNGA_SOURCE_INTEGRATION.md`; adapter non ancora implementato |
| DAT-017 | Ricerca e paginazione Digital Grid | Parametri di ricerca e paginazione confermati da Esselunga | Verificare ricerca testuale, categorie, codPromo, page/rows, limite massimo e gestione item_found | Risultati completi per query senza scansioni arbitrarie o parametri dedotti | Bloccato | Gli esempi mostrano `page`, `rows`, `category`, `codPromo`; semantica ricerca/paginazione non ancora verificata |
| DAT-018 | Applicabilità geografica Esselunga | Definizione ufficiale di `abbrev:ADR` e scope territoriale/prezzo | Verificare se il prezzo è nazionale, area, CAP, online o filiale; cercare un identificativo store affidabile | Prezzo su mappa solo con corrispondenza filiale esatta; altrimenti non viene associato a un negozio | Bloccato | Payload esempio non contiene storeId né prova di applicabilità a filiale |
| DAT-019 | Adapter live Esselunga con rights gate | DAT-015…018 completati; source registry approvato; adapter testato | Abilitare in ambiente controllato una query autorizzata, verificare rights checker prima dell'HTTP e spegnere in caso di revoca/errore | Nessuna chiamata senza grant; nessuna persistenza prezzi; provenienza e checkedAt presenti | Da eseguire | Gate globale live OFF; nessuna query automatica eseguita |

### Verifiche infrastrutturali diritti — 28/12/2026

DAT-010 e DAT-013 sono Superati per schema e migrazione: le verifiche Neon sono riportate nelle rispettive righe del registro. La presenza delle tabelle non equivale a un'autorizzazione commerciale per una fonte.



### Implementazione parser Esselunga — 28/12/2026

| ID | Area | Prerequisiti / scenario | Procedura | Risultato atteso | Esito | Evidenza / commit |
|---|---|---|---|---|---|---|
| DAT-020 | Parser prezzi e promozioni Esselunga | Fixture JSON rappresentativa | Verificare prezzo base, promo attiva, promo scaduta, date, campi mancanti, code/id, limite e item_found | Prezzo promo solo nel periodo valido; base price altrimenti; code non diventa GTIN; payload incompleto segnalato | Superato | 4 test dedicati; CI `52280997164`, commit `7961e94`, 53/53 test successivi |
| DAT-021 | Rights check retailer-scoped | Adapter Esselunga e ricerca senza filtro retailer | Verificare che il checker riceva retailerKeys=[esselunga] per il grant e che un filtro che esclude Esselunga salti l'adapter | Grant Esselunga sufficiente solo per l'adapter Esselunga; nessun grant source-wide implicito | Superato | Test orchestrator; CI `52280997164`, commit `7961e94`, 53/53 test successivi |
| DAT-022 | Endpoint config fail-closed | Nessuna variabile endpoint configurata | Avviare Quarkus e verificare adapter non configurato senza errori di startup o HTTP | Default `disabled`; nessuna chiamata; global gate OFF | Superato | Quarkus startup e test suite completi; CI `52280997164`, commit `7961e94`, 53/53 test successivi |
| DAT-023 | Ricerca e paginazione Esselunga | Specifica API confermata dal retailer | Cercare prodotti con query testuale, attraversare pagine e verificare conteggi | Risultati completi e correttamente filtrati, partial esplicito quando non completo | Bloccato | Semantica query/paginazione upstream non ancora documentata |
| DAT-024 | Mapping store Esselunga | Evidenza ufficiale di granularità prezzo e store ID | Associare risultati a store verificato | Solo storeId confermato; nessun mapping dedotto da area ADR | Bloccato | Payload esempio non contiene storeId |


### Lidl source discovery — 28/12/2026

| ID | Area | Prerequisiti / scenario | Procedura | Risultato atteso | Esito | Evidenza |
|---|---|---|---|---|---|---|
| DAT-025 | Registrazione fonte Lidl | Neon Validation | Verificare source key, stato e grants | Fonte presente, disabilitata e senza grant APPROVED | Superato | Neon source ID `2c71cf0c-8040-4815-8955-f3c20470d6c9`, `enabled=false`, `rights_status=PENDING`, 0 grant PRICE APPROVED |
| DAT-026 | Contratto risposta Lidl | Fixture HTML autorizzata della route di ricerca | Analizzare payload prodotto, prezzo, promozione, EAN, immagini e paginazione | Parser basato su struttura reale verificata, senza inferenze | Bloccato | URL comunicato `/q/search?q=latte`; fixture non ancora acquisita |
| DAT-027 | Scope geografico Lidl | Comunicazione Lidl e dati ufficiali | Verificare se prezzo è nazionale/regionale/per negozio | Nessuna associazione a store non dimostrata | Bloccato | La route di ricerca non fornisce ancora evidenza di store scope |
| DAT-028 | Autorizzazione downstream Lidl | Comunicazione scritta Lidl archiviata | Verificare fetch/display/redistribuzione, immagini, retention e territorio | Grant DB PRICE/FETCH/DISPLAY approvato solo per scope esplicito | Bloccato | Consenso riferito dal project owner, documento da archiviare |


### Lidl JSON adapter — 28/12/2026

| ID | Area | Prerequisiti / scenario | Procedura | Risultato atteso | Esito | Evidenza |
|---|---|---|---|---|---|---|
| DAT-029 | Parser Lidl JSON | Fixture sintetica cross-country basata su struttura `gridbox` | Test nested data, EAN, prezzo, old price, base price, empty result, paginazione incompleta e URL safe | Parsing deterministico, nessun campo inventato | Superato | CI run `52282068525` success sul commit `c33dc820`; test parser incluso |
| DAT-030 | Adapter diretto Lidl | Fonte registrata ma grant non approvato; gate live OFF | Verificare che il bean resti bloccato dai gate e non effettui chiamate | Nessuna chiamata prima dell'autorizzazione; dominio ufficiale only | Da eseguire | `LidlOfferSourceAdapter`; commit `dc0239c8` |
| DAT-031 | Schema Lidl Italia | Risposta live autorizzata / fixture del dominio IT | Confrontare `items[].gridbox.data`, EAN, price, numFound e offset con parser | Contratto italiano confermato o parser corretto | Bloccato | Evidenza disponibile solo da implementazioni cross-country; no live response |
| DAT-032 | Scope geografico Lidl | Evidenza ufficiale Lidl | Verificare se prezzo nazionale/regionale/per negozio | Nessuna associazione a store non dimostrata | Bloccato | Nessuno storeId nella prima risposta/contratto disponibile |


### ALDI Italia — adapter e canale fisico (28/12/2026)

| ID | Area | Prerequisiti / scenario | Procedura | Risultato atteso | Esito | Evidenza |
|---|---|---|---|---|---|---|
| DAT-033 | Registrazione fonte ALDI | Neon Validation | Verificare source key, stato e grants | Fonte presente, disabilitata e senza grant PRICE APPROVED | Superato | Source ID b51d5c53-41e5-42ca-893b-1d459c5b3fb4, enabled=false, rights_status=PENDING |
| DAT-034 | Parser ALDI JSON | Payload reale fornito dal project owner | Verificare SKU, brand, importi centesimi, prezzo precedente, comparison, sellingSize e categorie | Parsing deterministico; SKU non diventa GTIN; nessuna inferenza di store | Superato | Backend CI 52283545708 SUCCESS sul commit 5cc0086 |
| DAT-035 | Semantica notForSale | Chiarimento project owner: flag relativo all'acquisto online | Verificare che notForSale=true non escluda prezzo/candidato fisico e sia conservato come condizione canale | Il flag non blocca il canale fisico; dismessi/abstract restano esclusi; flag assente resta unknown | Superato | Backend CI 52283545708 SUCCESS sul commit 5cc0086 |
| DAT-036 | Applicabilità servicePoint ALDI | Evidenza ALDI ufficiale su H371 | Risolvere servicePoint in punto vendita e verificare prezzo fisico locale | Nessun mapping a store senza evidenza ufficiale | Bloccato | Payload non include store ID Teresia; servicePoint non ancora qualificato |
| DAT-037 | Autorizzazione downstream ALDI | Comunicazione scritta archiviata e scope completo | Verificare FETCH, DISPLAY, uso commerciale, cache/retention, immagini, territorio, attribuzione e durata | Grant DB PRICE approvato solo per scope documentato | Bloccato | Conferma riferita dal project owner; documento originale e scope da archiviare |
| DAT-038 | Copertura/paginazione ALDI | Contratto endpoint documentato o fixture multi-page autorizzata | Verificare limiti, offset/cursor, conteggio totale e copertura query | Risultati completi o partial esplicito; nessuna copertura inventata | Bloccato | Endpoint suggestion; parser sempre complete=false |
| DAT-039 | Unit test orchestratore ALDI | Adapter fittizio configurato e rights checker che nega | Verificare scope retailer aldi e zero invocazioni adapter | Orchestratore non invoca il connector senza grant APPROVED | Superato | OfferSearchOrchestratorTest.aldiSourceRequiresAldiScopedGrantBeforeAnyEndpointInvocation; Backend CI 52284359673 SUCCESS sul commit aa7a143 |

| DAT-040 | Identità service point H371 | Locator ufficiale ALDI | Aprire la pagina ufficiale store H371 e confrontare indirizzo/codice | H371 identifica ALDI Via Cenisio 11, 20154 Milano | Superato | Locator ufficiale: https://www.aldi.it/punti-vendita-e-orari-di-apertura/l/Milano/Via-Cenisio-11/H371 |


### Evidenza ufficiale service point H371 — 28/12/2026

- La ricerca sul locator ufficiale ALDI ha identificato il percorso store `/Milano/Via-Cenisio-11/H371`: ALDI Via Cenisio 11, 20154 Milano. Fonte ufficiale: https://www.aldi.it/punti-vendita-e-orari-di-apertura/l/Milano/Via-Cenisio-11/H371
- Il codice `H371` coincide quindi con l'identificativo del punto vendita ALDI di Via Cenisio 11, Milano. La corrispondenza tra il codice e la filiale è verificata dal locator ufficiale; non è ancora una prova sufficiente che il payload del product-search-suggestion sia prezzo specifico per quella filiale o che ogni prodotto sia fisicamente disponibile.
- Il retailer ALDI è già presente in Neon come `brand_key=aldi`, ID `006b55fe-6233-4675-aeb5-e1562042b43b`, ACTIVE; `logo_rights_status=NOT_AVAILABLE`. Non usare logo ALDI finché non autorizzato.
- Non esiste ancora un record in `stores` per Via Cenisio 11. Le coordinate reperite da directory terze non sono state considerate coordinate verificate e non sono state inserite. Nessuna riga negozio creata, nessuna offerta associata.
- Prossimo gate geografico: acquisire coordinate affidabili e verificare la semantica del campo `servicePoint` con ALDI; poi creare il record negozio con provenienza e accuratezza documentate. La fonte prezzi rimane PENDING/disabilitata e il gate globale OFF.

| DAT-041 | Integrazione SourceRightsAuthorizer + PostgreSQL CI | Backend CI con PostgreSQL PostGIS reale | Eseguire SourceRightsAuthorizerPostgresTest: grant PRICE PENDING e poi APPROVED, richiesta retailer-scoped, orchestrator collegato all'authorizer DB | PENDING nega e non invoca adapter; APPROVED completo autorizza FETCH/DISPLAY e consente una sola invocazione | Superato | Backend CI run 52285187418 SUCCESS, 63 test totali, 0 failure/error; SourceRightsAuthorizerPostgresTest 1/1. Render deploy dep-dcp4eog2206s73bl72gg LIVE; Flyway 6/6 validate, schema v6 up to date. PostgreSQL effimero CI, non Neon Validation e non autorizza ALDI |

| DAT-042 | Avvio demo map-first | Build mobile con EXPO_PUBLIC_API_BASE_URL configurato e backend Validation disponibile | Installare la build, avviare l'app senza toccare Negozi e verificare caricamento nearby | La schermata apre la mappa con i negozi verificati restituiti dall'API; loading/error gestiti; nessun prezzo simulato | Da eseguire | Mobile commit 8c964f91ec54c9c48cab24b7dc678518e1e65674; Mobile CI run 52285218405 SUCCESS; verifica nativa su device ancora da eseguire |


### Mobile Android native build gate — 28/12/2026

| ID | Area | Prerequisiti / scenario | Procedura | Risultato atteso | Esito | Evidenza |
|---|---|---|---|---|---|---|
| MOB-012 | Build Android nativa in CI | Mobile main e workflow aggiornato | Expo prebuild Android e Gradle assembleRelease su GitHub Actions | Progetto nativo generato e APK release compilato senza errori | Da eseguire | Workflow commit d4dd12745768ae32fc49a13eeacb4a37ad483cec; Mobile CI run 52285800196 queued |


### Correzione bootstrap Android CI — 28/12/2026

- La prima esecuzione del nuovo step Android CI (run 52285800196) è fallita prima dell'installazione dipendenze: android-actions/setup-android@v3 ha invocato il vecchio package SDK 'tools', non più disponibile con il cmdline-tools preinstallato sul runner.
- Correzione applicata sul mobile main commit 2085bb9ae23c13bebd18b3095737caa8ecbbe53f: rimosso lo step incompatibile e mantenuto l'SDK Android preinstallato nel runner GitHub, con JDK 17.
- La nuova run sul commit correttivo deve ancora essere acquisita; MOB-012 resta Da eseguire. Non si dichiara superata la build Gradle.


| MOB-013 | APK release scaricabile da CI | Mobile CI run 52290886906 | Attendere esito SUCCESS; scaricare artifact teresia-android-release; estrarre app-release.apk e installare su Android | APK presente, backend Validation incorporato, app si apre e carica negozi verificati | Da eseguire | Workflow commit 6b4908f390b4676a8ac30a92125de2c95e20f2b4; artifact upload retention 14 giorni |


| MOB-014 | Errori caricamento catalogo negozi | Backend non raggiungibile o risposta HTTP non-2xx | Provare catalogo con rete disconnessa e con backend indisponibile | UI mostra stato errore, codice e request ID se restituiti; non confonde errore con catalogo vuoto | Da eseguire | Mobile commit 4a1a31af67e15993a084183973e18efe50854430; CI in attesa |


### Launcher icon Android — 29/12/2026

| ID | Area | Prerequisiti / scenario | Procedura | Risultato atteso | Esito | Evidenza |
|---|---|---|---|---|---|---|
| MOB-015 | Generazione asset launcher | `npm install` sul commit mobile `3e30e7a` | Verificare che il postinstall generi `assets/icon.png` e `assets/adaptive-icon.png` e che Expo config li risolva | PNG presenti, icona principale e foreground adaptive validi, sfondo navy configurato | Da eseguire | Script `scripts/prepare-app-icons.mjs`; CI run 52482198081 in corso |
| MOB-016 | Icona launcher visibile su Android | APK release costruito con commit `3e30e7a` o successivo | Installare/aggiornare APK su device e controllare launcher, drawer e schermata recenti | Si vede il marchio Teresia (carrello bianco, pin verde, dettaglio arancione), senza icona Expo predefinita o ritagli | Da eseguire | Test manuale device; richiede nuova installazione APK |

- Aggiornamento MOB-015: lo script usa `fileURLToPath` e `path.join` per compatibilità Windows/Linux (mobile commit `808d250ab4c1697fbdf6ff3219307eb26d765be0`). Run `52482212572` ha superato installazione, typecheck, Expo Doctor, export e prebuild; `assembleRelease` ancora in corso. Verifica device MOB-016 sempre Da eseguire.
