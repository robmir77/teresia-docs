# Teresia Price Engine — Architettura proprietaria

## 1. Decisione e obiettivo

Teresia sviluppa e possiede il proprio motore di ricerca, normalizzazione e confronto dei prezzi. Non adotta un aggregatore commerciale esterno come componente centrale o dipendenza obbligatoria del prodotto.

Il backend Teresia governa:
- identità di prodotti e punti vendita;
- connettori specifici per retailer e operatori;
- normalizzazione e matching tra cataloghi;
- semantica del prezzo e delle condizioni;
- freschezza, provenienza e applicabilità geografica;
- ricerca, ranking e risposta API consumata dall'app.

Un fornitore terzo può essere valutato solo come fonte opzionale, sostituibile, e solo se i diritti downstream sono documentati. Non diventa il motore né il proprietario del modello dati Teresia.

## 2. Principio di acquisizione lecita

Ogni connettore deve usare esclusivamente un canale autorizzato dal titolare o da un soggetto che possa concedere i diritti necessari:
- API ufficiale o partner;
- feed, export o SFTP fornito con licenza;
- webhook o integrazione concordata;
- importazione manuale/amministrativa di dati per cui Teresia ha diritti sufficienti.

Non sono previsti crawler o scraper generici, aggiramento di autenticazioni o protezioni, reverse engineering di endpoint privati, raccolta massiva di volantini o riutilizzo di contenuti solo perché pubblicamente visibili.

Per ogni fonte il registro di qualificazione deve descrivere almeno: titolare, soggetto autorizzante, insegne e negozi coperti, territorio, canale tecnico, finalità consentite, acquisizione/trasformazione/visualizzazione/redistribuzione, diritti immagini separati, attribuzione, retention, freschezza, costi, SLA e revoca.

Il gate G1 resta fail-closed. Nessun connettore viene interrogato o pubblicato finché la fonte non è configurata e autorizzata per gli specifici usi Teresia.

## 3. Architettura logica

```text
Retailer / cooperativa / fonte autorizzata
                 |
       Retailer-specific connector
                 |
       Source rights & policy gate
                 |
      Parse + validate + provenance
                 |
       Product identity / matching
                 |
      Price & condition normalization
                 |
     Store / geography applicability
                 |
          Teresia Search Engine
                 |
        REST API / map-first mobile
```

I connettori sono plugin interni al backend e implementano un contratto provider-neutral. Le differenze di protocollo e formato rimangono nel singolo adapter; il dominio Teresia non deve dipendere da DTO o nomi campo di un fornitore.

## 4. Moduli

### 4.1 Source Registry e Rights Gate
Configurazione versionata della fonte: identificativo, stato, insegne, territori, modalità di accesso, permessi, scadenze e condizioni. Il runtime deve rifiutare per default fonti non configurate, scadute o non autorizzate. La presenza di una credenziale non costituisce autorizzazione.

### 4.2 Retailer Connectors
Un adapter per insegna/operatore e, quando necessario, per canale (volantino, feed negozio, e-commerce). Gestisce autenticazione, paginazione, timeout, rate limit, parsing, errori e mapping al contratto comune. Segreti esclusivamente in variabili protette del runtime; mai nel repository o nei log.

### 4.3 Product Catalog e Identity Matching

Il catalogo persistente contiene esclusivamente identità canoniche di prodotto e identificatori GTIN; non contiene offerte o prezzi. Schema iniziale: `products` (nome canonico/normalizzato, marca, variante, quantità/unità, paese e stato) e `product_identifiers` (GTIN univoco con check digit). Il catalogo resta vuoto fino a una fonte/curatela autorizzata. La provenienza dei singoli alias e mapping fonte-prodotto sarà introdotta solo con il registro diritti per dominio.
L'identità canonica di prodotto non coincide con la descrizione commerciale. Chiavi e attributi:
- GTIN/EAN quando valido e disponibile;
- nome normalizzato;
- marca;
- quantità e unità di confezione;
- variante, gusto, formato e attributi distintivi quando disponibili.

Regole iniziali conservative:
1. GTIN identico → corrispondenza esatta;
2. GTIN diversi → conflitto, mai unione automatica;
3. senza GTIN, nome + marca + quantità/unità normalizzate devono coincidere;
4. nome simile da solo non è sufficiente;
5. corrispondenze incomplete o ambigue restano non risolte e possono essere sottoposte a revisione.

Il matcher iniziale è deterministico, senza fuzzy matching automatico. Evoluzioni probabilistiche dovranno produrre candidati con punteggio e revisione, non unire prodotti silenziosamente.

### 4.4 Price & Offer Normalizer
Rappresenta separatamente prezzo di confezione, prezzo unitario, prezzo precedente, promozione, loyalty/coupon, quantità massima, condizioni e validità. Valuta sempre valuta, unità e denominatore. Prezzi condizionati non vengono presentati come prezzi universali.

### 4.5 Applicabilità geografica
Ogni quotazione dichiara il proprio ambito: singola filiale, cluster di filiali, CAP/zona, regione, nazionale o online. Il canale è distinto dall'ambito: prezzo a scaffale, prezzo pubblicizzato in negozio o prezzo e-commerce.

Solo un prezzo con associazione esatta e verificata a uno store Teresia può diventare marker di quella filiale. Prezzi online, nazionali o di zona non vengono attribuiti a un negozio fisico. I negozi continuano a essere verificati tramite il catalogo PostGIS.

### 4.6 Freshness, provenance e policy di conservazione
Ogni risultato mantiene sourceId, sourceOfferId, URL, timestamp di osservazione/pubblicazione/recupero, validità, attribuzione, canale e ambito geografico. La freschezza è calcolata secondo policy specifica della fonte; dati scaduti o storici non sono offerte correnti.

ADR-008 resta il default Fase 1: interrogazione live e nessuna persistenza locale di prezzi/offerte promozionali. Payload e risultati sono transitori e non devono finire in cache, log o analytics. Qualunque futura persistenza, feed periodico o cache richiede diritti espliciti e modifica formale della decisione di prodotto, con retention e cancellazione documentate.

## 5. Flusso di ricerca

1. Il client invia query, posizione/raggio, ordinamento e filtri.
2. Teresia risolve il prodotto o propone candidati non ambigui.
3. Il Rights Gate seleziona solo fonti autorizzate e configurate per retailer/territorio/canale.
4. I connettori interrogano i canali consentiti con limiti e timeout.
5. Le risposte sono validate, normalizzate e arricchite con provenienza.
6. Il matcher collega l'offerta al prodotto canonico; le ambiguità sono escluse dal confronto automatico.
7. La regola geografica collega l'offerta a uno store solo se l'identificativo e il perimetro sono verificati.
8. Il motore filtra validità/freschezza e ordina per prezzo confezione, prezzo unitario o distanza.
9. L'API restituisce risultati e stato fonte; la mobile app mostra chiaramente condizioni, aggiornamento e natura della distanza.

## 6. Modello di offerta comune

Campi concettuali minimi:
- identità: sourceId, sourceOfferId, retailerKey, storeId opzionale, productId/GTIN;
- prodotto: nome, marca, variante, quantità e unità confezione;
- prezzo: amount, currency, unitAmount e unit;
- promozione: tipo, prezzo precedente, loyalty/coupon, condizioni e limiti;
- validità: validFrom, validUntil, observedAt, fetchedAt;
- provenienza: sourceUrl, attribution, sourceKind;
- geografia: priceScope, priceChannel, locationStatus e store reference.

Un campo sconosciuto resta null/unknown: non si deducono filiale, prezzo a scaffale, disponibilità o condizioni.

## 7. Sicurezza e resilienza

- allowlist di host per ogni adapter; niente URL arbitrarie fornite dal client;
- timeout, rate limit, circuit breaker e limiti di risposta;
- validazione schema e dimensione payload;
- redazione di token, cookie, dati personali e contenuti commerciali dai log;
- nessuna credenziale nel mobile;
- request ID e diagnostica per fonte senza esporre payload;
- errori parziali isolati: una fonte guasta non interrompe le altre;
- global kill switch e gate G1 sempre prioritario.

## 8. Roadmap di implementazione

1. Contratto comune, registro diritti e policy per fonte.
2. Catalogo prodotto canonico e matching deterministico conservativo.
3. Normalizzazione offerte, validità, loyalty e provenienza.
4. Regole di applicabilità geografica e collegamento allo store verificato.
5. Framework connettori e prima integrazione diretta autorizzata.
6. Ricerca aggregata, ranking e integrazione mobile.
7. Monitoraggio copertura/freschezza e campagna di test.

## 9. Stato iniziale (28/12/2026)

- Contratto `OfferSourceAdapter`, orchestratore multi-fonte, gate globale e normalizzazione prezzo unitario già presenti nel backend.
- `ProductIdentityMatcher` (GTIN con checksum e fallback attributi forti) e schema persistente `products` / `product_identifiers` introdotti; CI backend run `52276896227` superata: 39/39 test complessivi. Migration V3 applicata su Validation; correzione GTIN isolata in V4 per preservare il checksum Flyway.
- Nessun connettore retailer prezzi è ancora abilitato.
- AZ Labs resta soltanto un probe opzionale di copertura catalogo gratuito; la credenziale è opzionale e, se assente, il probe viene saltato senza bloccare il backend. Non è il motore Teresia e non vengono interrogati prezzi.
- `teresia.sources.live.enabled=false`; G1 non superato.
