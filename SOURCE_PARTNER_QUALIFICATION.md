# Teresia — Source Partner Qualification

## Scopo

Checklist operativa per qualificare retailer, cooperative, fornitori dati o aggregatori come fonti autorizzate per il pilot Milano e hinterland. La checklist non sostituisce la revisione legale dei contratti.

## Dati da raccogliere per ogni candidato

### Identità e titolarità
- Ragione sociale e ruolo (retailer, cooperativa, affiliato, editore, fornitore dati).
- Soggetto titolare dei dati, dei testi, delle immagini e dei volantini.
- Referente business e referente tecnico.
- Insegne, punti vendita e territori coperti.

### Accesso e licenza
- API, feed, export periodico, SFTP o altro canale autorizzato.
- Documentazione tecnica, ambiente sandbox e credenziali di test.
- Diritti espliciti di acquisizione, trasformazione, normalizzazione, conservazione, visualizzazione e redistribuzione nell'app Teresia.
- Diritti separati per immagini, loghi, testi promozionali e creatività.
- Attribuzione richiesta, link obbligatori, limiti di caching e retention.
- Restrizioni territoriali, commerciali, di volume o di canale.
- Durata, recesso, revoca, audit e gestione dei contenuti rimossi.

### Schema e qualità
- Identificativo stabile di retailer, punto vendita, prodotto e offerta.
- Nome prodotto, brand, EAN/GTIN se disponibile, formato, quantità e unità.
- Prezzo promozionale, prezzo di riferimento e tipo di sconto con definizione semantica.
- Date/ore di inizio e fine, timezone, condizioni e limiti per cliente.
- Applicabilità per negozio, cluster, regione o nazionale.
- Condizioni loyalty/coupon, quantità massime e negozi esclusi.
- Immagini e relative licenze.
- Data di pubblicazione, ultimo aggiornamento e timestamp di estrazione.
- Politica per annullamenti, correzioni, indisponibilità e scadenza.

### Operatività e costi
- Frequenza aggiornamento e latenza massima dichiarata.
- SLA, supporto, finestre manutenzione e contatto escalation.
- Limiti API, quote, paginazione e versioning.
- Costi setup, licenza, chiamate, volume o copertura.
- Possibilità di uso commerciale e crescita oltre il pilot.

## Criteri minimi per superare G1

Una fonte può essere approvata solo se:
1. il soggetto titolare e la controparte sono identificati;
2. il contratto/licenza autorizza esplicitamente gli usi previsti da Teresia;
3. il perimetro geografico e i punti vendita coperti sono documentati;
4. validità e applicabilità locale delle offerte sono rappresentabili;
5. condizioni loyalty, coupon e restrizioni sono disponibili o chiaramente dichiarate;
6. freschezza, correzioni e rimozione dei dati hanno una procedura;
7. costi e limiti sono compatibili con il pilot;
8. il responsabile interno approva la fonte e registra l'evidenza.

Il superamento tecnico non sostituisce l'approvazione dei diritti. In caso di licenza limitata alla sola visualizzazione/link-out, Teresia dovrà usare quel modello e non copiare il contenuto.

## Priorità di contatto suggerita

1. Retailer con selezione negozio e offerte locali (Esselunga, Carrefour, Lidl, MD, ALDI, Conad, PAM, Tigros).
2. Cooperative/operatori territoriali identificati per singolo negozio, soprattutto dove l'insegna è gestita da soggetti diversi.
3. Fornitori professionali di dati promozionali, con richiesta di copertura, licenze downstream e costi per un pilot Milano.

## Esito e tracciabilità

Registrare per ogni candidato: data contatto, referente, risposta, documenti ricevuti, stato legale, stato tecnico, copertura, costi, decisione e commit della documentazione. Nessuna fonte è approvata finché non esistono evidenze documentali.

## Aggiornamento ricognizione QBerg — 28 dicembre 2026

La pagina ufficiale QBerg descrive **QPoint FLYER** come servizio di monitoraggio continuativo e quasi in tempo reale dei volantini GDO/GDS, con dati su prodotti in promozione, prezzi e meccaniche promozionali. QBerg dichiara che il proprio backoffice aggiorna il sistema all'attivazione di una promozione. La piattaforma QPoint comprende anche moduli separati per dati in-store e web/e-commerce.

Fonti pubbliche:
- QPoint FLYER: https://www.qberg.com/soluzioni/monitoraggio-volantini/
- Panoramica QPoint: https://www.qberg.com/soluzioni/
- QPoint STORE: https://www.qberg.com/soluzioni/monitoraggio-punti-vendita/

**Valutazione:** candidato commerciale prioritario da contattare per una proposta di fornitura downstream, ma nessuna API pubblica, schema di integrazione, licenza di redistribuzione per app consumer, copertura italiana per insegna/punto vendita o listino sono confermati dalle pagine consultate. Il claim "quasi in tempo reale" descrive il servizio QBerg, non costituisce uno SLA per Teresia.

Richiesta da sottoporre a QBerg:
1. disponibilità di API/feed per app consumer e uso downstream/redistribuzione;
2. copertura attuale di Milano e hinterland, elenco insegne e granularità negozio;
3. campi offerta disponibili (EAN, formato, prezzo, periodo, loyalty, condizioni, negozi coperti);
4. frequenza/latency e gestione rettifiche o rimozioni;
5. immagini/creatività e diritti separati;
6. sandbox, rate limit, SLA, supporto e listino pilot;
7. limiti di retention e divieto/permesso di persistenza dei payload commerciali.

Stato G1 QBerg: **Da contattare / non qualificato**. Nessuna fonte abilitata e nessun dato acquisito.

## Fonte catalogo pubblico — Comune di Milano DS49 (28 dicembre 2026)

- Dataset: https://dati.comune.milano.it/dataset/ds49-economia-esercizi-vicinato-sede-fissa
- Risorsa CSV: https://dati.comune.milano.it/dataset/f6764e63-4a8c-46f0-9dc8-7a671e0a3950/resource/95ef10f2-c825-451d-aa3d-6ff4ed7fd267/download/ds49_commercio_esercizi_vicinato_sede_fissa.csv
- Licenza della risorsa: CC BY 4.0; attribuzione obbligatoria.
- Copertura: esercizi di vicinato nel solo Comune di Milano, superficie non superiore a 250 m²; non sostituisce le fonti per medie/grandi strutture.
- Qualità: archivio amministrativo con aggiornamento eterogeneo; la presenza del record non prova da sola che l'attività sia tuttora aperta né che sia un supermercato.
- Campi: insegna, codice ATECO, settore merceologico, indirizzo, CAP, superficie e coordinate WGS84.
- Decisione: approvata la licenza per riutilizzo anagrafico con attribuzione; importazione e attivazione dei singoli store subordinate a filtro alimentare, classificazione, verifica indirizzo/coordinate e controllo di attività. Nessun contenuto promozionale o immagine retailer è incluso nell'autorizzazione.
- Neon source id: c093238b-ba00-4345-a806-cc13d6121357; status APPROVED, enabled true. CSV non ancora acquisito; nessun record store caricato.


## Candidato API prezzi — AZ Labs Grocery API (28 dicembre 2026)

**Stato: candidato tecnico-commerciale da qualificare; NON approvato G1 e NON abilitato in Teresia.**

Fonti ufficiali consultate:
- Prodotto Italia e copertura: https://azlabs.ai/products/grocery-api/it
- Documentazione API: https://azlabs.ai/groceries/docs?country=IT
- OpenAPI: https://azlabs.ai/api/v1/grocery/openapi.json
- Termini: https://azlabs.ai/terms

Elementi verificati nella documentazione pubblica:
- Piano Free: 250 richieste/mese, fino a 50/giorno, senza carta; copertura limitata a tre store flagship fissi per paese, non selezionabili.
- Italia: sette insegne dichiarate (Esselunga, Lidl, Aldi, Iperal, Conad, Carrefour, Coop); la copertura effettiva dipende dal piano e dal singolo retailer. Starter indicato a €22/mese e Pro a €75/mese; nessun costo verrà attivato senza approvazione esplicita.
- Endpoint shopper-initiated `GET /api/v1/grocery/search` e `GET /api/v1/grocery/compare`; ricerca per query e paese, filtro retailer, postcode opzionale.
- Campi documentati: prezzo, prezzo loyalty separato, promozioni, dimensione confezione, unit price, URL prodotto, sourceKind, sourceAttribution, observedAt, fetchedAt, cacheStatus, priceLocation, locationStatus e priceChannel.
- La documentazione distingue prezzi online, pubblicità promozionale e prezzo a scaffale; non tutti i retailer espongono disponibilità o prezzo per singola filiale.
- Per app commerciali shopper-initiated il provider dichiara che i piani Free/Starter/Pro non richiedono una licenza commerciale separata. Tuttavia dichiara esplicitamente di non avere accordi con i retailer e di non poter concedere diritti sui contenuti di terzi: Teresia resta responsabile della verifica dei termini di ogni retailer e delle regole locali.
- È vietato usare l'API per bulk harvesting, archivi storici propri, sincronizzazione massiva o conservazione oltre la finestra consentita; la risposta indica `Cache-Control: no-store`. Vanno mantenuti timestamp, attribuzione, localizzazione del prezzo e link retailer.
- Nessuno SLA pubblicato per Free/Starter/Pro. I prezzi possono provenire da cataloghi online, promozioni o osservazioni passate; i valori `locationStatus` non esatti non devono essere presentati come prezzo verificato di una filiale.

Valutazione per Teresia:
1. Potenziale vantaggio: prova tecnica senza carta e senza costo ricorrente, purché il volume resti entro la quota gratuita.
2. Blocco giuridico: la licenza AZ Labs non sostituisce le condizioni d'uso dei singoli retailer. Prima di mostrare prezzi provenienti da ciascuna insegna occorre verificare le condizioni applicabili e l'eventuale possibilità di visualizzare link, immagini e contenuti.
3. Blocco funzionale: non è ancora dimostrato che i prezzi siano associabili ai quattro Carrefour Express già presenti nel catalogo Teresia o a singole filiali di Milano. Un prezzo di un superstore online o di un CAP non va associato a una filiale fisica.
4. Blocco copertura: occorre interrogare senza costi l'endpoint `/stores?country=it` dopo la creazione della chiave e verificare quali tre store sono inclusi nel Free, le aree postali e le capacità per ciascuna insegna.
5. Blocco freschezza: conservare e mostrare `sourceKind`, `priceChannel`, `observedAt`, `fetchedAt`, `cacheStatus`, `priceLocation`, `locationStatus` e `sourceAttribution`; escludere osservazioni storiche dalla vista delle offerte correnti oppure etichettarle in modo inequivocabile.

Prossime verifiche G1:
- ottenere una chiave Free (nessuna carta, nessun upgrade) e verificare l'elenco store/quote;
- testare una ricerca shopper-initiated per latte e registrare la risposta reale senza salvarne i prezzi;
- verificare per ogni retailer restituito i termini upstream e l'uso consentito dei contenuti;
- verificare se i risultati hanno localizzazione di filiale esatta o solo online/CAP/nazionale;
- decidere se la prima integrazione può essere limitata a prezzi online o promozioni chiaramente etichettate, separati dal confronto fisico per negozio.

**Decisione corrente:** chiave gratuita configurata, copertura account verificata; nessun adapter attivato e nessuna ricerca prodotto ancora eseguita. G1 resta aperto, subordinato alle verifiche upstream e di granularità geografica.


## Aggiornamento verifica account AZ Labs — 28/12/2026

- La chiave gratuita è stata configurata dall'utente in Render Validation; il segreto non è riportato nella documentazione.
- Il probe di sola lettura `GET /api/v1/grocery/stores?country=it` ha risposto HTTP 200 e ha restituito `plan=free`, 7 insegne.
- Insegne incluse: Esselunga (`it_esselunga`), Lidl (`it_lidl`), Aldi (`it_aldi`). Escluse: Iperal, Conad, Carrefour e Coop.
- Deploy verificato LIVE: `dep-dcp3camt77fs73a6ce1g`. La chiamata al catalogo non consuma crediti; non è stata effettuata alcuna ricerca prodotto.
- G1 resta aperto: il provider non concede diritti retailer upstream. Occorre qualificare i termini delle tre insegne incluse e la semantica dei singoli prezzi (`sourceKind`, `locationStatus`, `priceChannel`, `pricingScope`) prima di esporre offerte. Prezzi online/CAP/zone/nazionali non vanno associati a una filiale fisica.
- Prossimo step: implementare adapter con query esclusivamente shopper-initiated, `require_exact` dove supportato, nessuna persistenza prezzi, filtro anti-sample e provenance completa. La prima ricerca controllata `latte` è pianificata nel test SRC-002 e consumerà un credito del piano gratuito.


## Gate upstream — verifica preliminare (28/12/2026)

La copertura Free è limitata a Esselunga, Lidl e Aldi, ma la disponibilità tecnica non equivale a una licenza di redistribuzione. AZ Labs dichiara di non avere accordi con i retailer e di non poter trasferire i relativi diritti.

- **Esselunga:** la descrizione ufficiale dell'app Esselunga OnLine pubblicata sull'App Store dichiara che riproduzione, pubblicazione e distribuzione dei contenuti originali sono vietate senza consenso scritto. Considerare la fonte bloccata fino a consenso scritto esplicito per l'uso Teresia.
- **Lidl:** la pagina legale identifica Lidl Italia come gestore del sito e responsabile delle promozioni; non è stata individuata in questa verifica una licenza che autorizzi Teresia a riprodurre/redistribuire i dati. Stato: non verificato, quindi bloccato.
- **ALDI:** le pagine ufficiali espongono volantini e promozioni e precisano che disponibilità e validità possono variare per punto vendita; non è stata individuata in questa verifica una licenza che autorizzi Teresia a redistribuire il feed. Stato: non verificato, quindi bloccato.

**Decisione tecnica:** non eseguire la ricerca prodotto `latte` e non consumare crediti finché il gate upstream non è risolto. Non abilitare l'adapter e mantenere `teresia.sources.live.enabled=false`. Percorso prioritario: richiesta di autorizzazione scritta ai retailer oppure selezione di una fonte che documenti diritti downstream sufficienti. La prova tecnica AZ Labs resta utile ma non abilita la pubblicazione.


## Decisione architetturale Teresia — fonte vs motore (28/12/2026)

Il prodotto non dipenderà da un aggregatore prezzi esterno. Teresia svilupperà e manterrà:
- modello prodotto canonico e matching;
- normalizzazione prezzo/promozione/condizioni;
- motore di ricerca, ranking e applicabilità geografica;
- API e presentazione mobile;
- connettori interni specifici per ogni retailer/operatore.

Le fonti devono comunque autorizzare il canale di accesso e gli usi previsti. La strategia preferita è l'integrazione diretta con retailer, cooperative o operatori; feed professionali di terzi sono ammessi solo come input opzionali, sostituibili e con diritti downstream espliciti. La tecnologia proprietaria non rende lecito acquisire contenuti senza autorizzazione.

Non sviluppare scraping generico, crawler non autorizzati o bypass di protezioni. Il gate G1 resta chiuso finché non sono documentati titolarità, autorizzazioni, copertura, granularità negozio, freschezza, costi, retention e diritti di visualizzazione.

Per l'architettura tecnica fare riferimento a `PRICE_ENGINE_ARCHITECTURE.md`.
