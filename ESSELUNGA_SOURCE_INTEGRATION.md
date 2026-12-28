# Esselunga — specifica preliminare connettore Teresia

Data: 2026-12-28  
Stato: **candidate source — authorization reported by project owner; documentary scope review pending**  
Source key proposta: `esselunga`  
Retailer key proposta: `esselunga`

## Evidenza ricevuta dal progetto

Il project owner riferisce che Esselunga ha dato il consenso all'utilizzo dell'endpoint Digital Grid e ha indicato i due endpoint riportati sotto. Questa informazione viene registrata come comunicazione ricevuta, ma il testo originale dell'autorizzazione, il soggetto concedente e il perimetro di riuso non sono ancora allegati al registro diritti. Non viene quindi creato un grant `APPROVED` nel database e non viene abilitata alcuna chiamata automatica.

## Endpoint indicati

1. Catalogo prodotti/promozioni per categoria e promozione:
   `https://www.esselunga.it/services/istituzionale35/digital-grid.condition:nav_menu.abbrev:ADR.page:0.rows:4.category:67543_67544.codPromo:9960.json`
2. Totali e faccette:
   `https://www.esselunga.it/services/istituzionale35/digital-grid.condition:totals.abbrev:ADR.codPromo:9960.category:67543%7C67551%7C67561.json`

La consultazione diretta tramite il browser di sviluppo non è riuscita; gli esempi di request/response sono quelli forniti dal project owner. Non sono stati eseguiti fetch di prodotti o chiamate a endpoint non indicati.

## Campi osservati nel payload prodotto

| Campo | Interpretazione preliminare | Regola |
|---|---|---|
| `id` | identificativo item nel catalogo/promozione | conservare come source offer ID |
| `code` | codice articolo Esselunga | non interpretare come EAN/GTIN |
| `title` | nome descrittivo articolo | normalizzazione conservativa; nessun fuzzy match |
| `prezzo` | prezzo ordinario mostrato | prezzo base, non prezzo promo |
| `promozioni_prezzoPromo[]` | prezzi promozionali | allineare per indice agli altri array promo; non assumere il primo elemento senza validazione |
| `promozioni_scontoPercentuale[]` | sconto percentuale | dato informativo, non ricalcolare il prezzo da questo campo |
| `promozioni_dataInizioPromoArticolo[]`, `promozioni_dataFinePromoArticolo[]` | validità della promozione | interpretare ISO-8601 UTC; escludere promozioni non valide all'istante di consultazione |
| `promozioni_desMeccanica[]`, `promozioni_codMeccanica[]` | meccanica promozionale | preservare come condizione leggibile/codificata |
| `imgUrl` | immagine articolo | non esporre finché il consenso non copre espressamente la ripubblicazione delle immagini |
| `item_found`, `facet` | totale e aggregazioni di catalogo | metadati di navigazione, non numero di offerte effettivamente restituite |

I campi promo sono array paralleli: il parser dovrà verificare la coerenza delle cardinalità e non accoppiare valori per indice quando la struttura è incompleta o incoerente. I valori vuoti/zero non devono essere trasformati in sconti o condizioni non dichiarate. Il campione contiene prezzi promozionali e date, ma non dimostra l'applicabilità a una filiale specifica.

## Vincolo geografico

Il payload mostrato non contiene un identificativo di negozio né una prova di applicabilità alla singola filiale. Per ADR-016 e per il contratto attuale di `/api/v1/offers/map`, una quotazione non può essere associata ai quattro Carrefour o a un punto vendita Esselunga solo in base al retailer o all'area `ADR`.

Fino a quando Esselunga non documenta la semantica di `abbrev:ADR` e la copertura/applicabilità territoriale:
- i risultati possono essere qualificati solo come catalogo/promozione non ancora associata a una filiale;
- non devono apparire come marker di prezzo su un negozio;
- non devono essere presentati come prezzo garantito in ogni Esselunga di Milano;
- il connettore non deve inventare uno storeId.

## Questioni da chiudere prima dell'attivazione

1. Conservare la comunicazione scritta originale e identificare il soggetto Esselunga che ha autorizzato l'accesso.
2. Confermare che il consenso copra l'uso in un'app consumer Teresia, inclusa la visualizzazione commerciale/pubblica dei prezzi e delle promozioni.
3. Confermare se `imgUrl` e le immagini prodotto sono incluse nel consenso e con quali attribution.
4. Chiarire se il payload può essere mostrato solo live o anche temporaneamente memorizzato; ADR-008 mantiene comunque Teresia senza persistenza di prezzi/offerte.
5. Chiarire rate limit, paginazione massima, parametri di ricerca testuale e semantica di `abbrev:ADR` / `codPromo:9960`.
6. Chiarire la geografia: nazionale, area, CAP, canale online o filiale; ottenere un identificativo di punto vendita se il prezzo è store-specific.
7. Chiarire se i prezzi sono soggetti a Carta Fìdaty, limiti quantità, condizioni o esclusioni ulteriori.

## Piano tecnico

- Implementare un adapter `EsselungaOfferSourceAdapter` provider-specific dietro `OfferSourceAdapter`.
- Parser tipizzato e testato su fixture anonimizzata derivata dagli esempi forniti; verificare array promo, date, prezzi nulli/zero, payload parziali e codici item.
- Tenere `teresia.sources.live.enabled=false` finché il grant DB non è approvato e la configurazione runtime non è autorizzata.
- Non invocare endpoint non documentati né dedurre parametri di ricerca.
- Separare catalogo e promozione dal mapping a negozio fisico; attivare il mapping mappa solo dopo evidenza di applicabilità a filiale.

## Stato

- Schema V5/V6 del registro diritti: presente su Neon Validation.
- Source registrata in Neon Validation: `catalog_sources.id=2ae77614-4b8d-4571-9a24-f3adaef63870`, `source_key=esselunga`, `enabled=false`, `rights_status=PENDING`.
- Nessun grant PRICE APPROVED (verifica SQL 28/12/2026: 0 grant approvati).
- Implementati `EsselungaDigitalGridParser` e `EsselungaOfferSourceAdapter` su backend `main`; il parser gestisce prezzo base/promozionale, validità, array promozionali e payload incompleti.
- Il connettore usa solo l'endpoint esatto configurato; il filtro testuale è locale sui record restituiti da quella pagina. La pagina di esempio è limitata a `rows:4`; se `item_found` supera gli item ricevuti il risultato è marcato partial. Paginazione e query search upstream non sono ancora implementate perché la semantica non è stata verificata.
- Adapter retailer-scoped: l'autorizzazione per una ricerca senza filtro insegna viene valutata come richiesta Esselunga, senza richiedere un grant source-wide. Il rights registry resta il gate effettivo.
- `ESSELUNGA_DIGITAL_GRID_ENDPOINT` ha default `disabled`; `teresia.sources.live.enabled=false` resta invariato.
- Nessuna query live eseguita; nessuna offerta persistita; `storeId=null` per ogni risultato fino a prova di applicabilità alla filiale.


## Verifica CI — 28/12/2026

- Backend CI run `52280997164`, commit `7961e94ffdbf5090fa262ce44abfa0c46c83c88a`: **53 test, 0 failure, 0 error, 0 skipped; BUILD SUCCESS**.
- I test del parser (4) e dell'orchestratore (7) sono superati.
- Render Validation deploy del commit `7961e94`: build in corso al momento dell'aggiornamento; nessuna attivazione live. Il deploy precedente del parser isolato non abilita la fonte.
