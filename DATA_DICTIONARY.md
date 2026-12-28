# Teresia — Data Dictionary MVP

- Versione: 0.1
- Stato: modello concettuale; da tradurre in schema SQL e DTO dopo ADR tecnologiche e gate fonti
- Principio: i dati commerciali delle offerte sono transitori e non persistiti.

## Entità persistenti ammesse

| Entità | Scopo | Campi concettuali | Note |
|---|---|---|---|
| Retailer | Insegna commerciale | id, name, brandName, website, logoUrl?, logoRightsReference?, status | Identità dell'insegna separata dalla società/operatore che gestisce il singolo negozio. Logo solo con diritti verificati. |
| RetailOperator | Operatore legale/locale | id, legalName, website, status | Cooperativa, società o gestore; non dedurre dall'insegna. Un operatore può gestire più negozi. |
| Store | Punto vendita fisico | id, retailerId, operatorName?, name, addressLine, postalCode, municipality, province, region, countryCode, latitude, longitude, locationSourceId, locationVerifiedAt, coordinateAccuracyMeters?, imageUrl?, imageRightsReference?, status, sourceRef, createdAt, updatedAt | Un record per sede fisica; indirizzo e coordinate devono avere provenienza e verifica. `sourceRef` è un riferimento esterno stabile se disponibile. Immagini/loghi solo con diritti verificati e URL remoto, mai copiati in archivio. |
| DataSource | Fonte autorizzata | id, name, owner, accessMode, termsReference, rightsStatus, enabled, rateLimitProfile | Nessuna fonte abilitata finché diritti e modalità non sono verificati. |
| SourceCoverage | Copertura dichiarata/validata | id, dataSourceId, retailerId, geographicScope, storeRefs, verifiedAt, coverageNotes | Memorizza metadati di copertura, non contenuti di offerte. |
| SourceAdapterConfig | Configurazione tecnica | id, dataSourceId, base configuration reference, timeout, limits, secret reference, enabled | Segreti solo in secret manager/env; mai in chiaro nel DB o log. |
| User | Account, se previsto | id, identity reference, createdAt, status | Minimizzare dati personali. |
| UserPreference | Preferenze utente | id, userId, radius, preferredSort, locationMode | Non salvare coordinate precise senza necessità e consenso. |
| UserFavorite | Preferiti | id, userId, storeId o stable product/source reference | Non copiare prezzi, payload o snapshot di offerte. |
| SourceHealthEvent | Telemetria tecnica minimizzata | id, sourceId, checkedAt, latencyMs, statusCodeClass, outcome | No payload commerciale completo, query personale o segreti. |

## Regole catalogo punti vendita

- `Retailer` rappresenta l'insegna; `operatorName` sullo Store identifica il gestore/operatore locale quando diverso o noto.
- Un negozio ha coordinate WGS84 (`latitude`, `longitude`) e un riferimento alla fonte della geolocalizzazione; `locationVerifiedAt` indica quando sono state verificate.
- L'accuratezza delle coordinate, se nota, è espressa in metri. Non confondere coordinate derivate da geocoding approssimativo con coordinate verificate dal gestore.
- `status` distingue almeno `ACTIVE`, `TEMPORARILY_CLOSED`, `PERMANENTLY_CLOSED`, `PENDING_VERIFICATION`.
- L'identità esterna è unica solo nel contesto della fonte (`sourceId + sourceRef`); non deduplicare negozi solo per nome.
- Il catalogo non viene popolato con seed inventati. Ogni import deve conservare provenienza, data di verifica e diritti d'uso.

## Modelli transitori — mai persistiti

| DTO | Campi concettuali | Regole |
|---|---|---|
| ProductQuery | queryText, selectedProductRef, brand, category, package/variant, location, radius, sort, filters | La query vive nella richiesta; non viene archiviata come offerta. |
| ProductMatch | externalProductRef, name, brand, variant, quantity, unit, matchConfidence | Il riferimento esterno può essere opaco; non assumere equivalenza in base al solo nome. |
| OfferResult | sourceId, externalOfferId, productMatch, promotionalPrice, regularPrice, currency, validFrom, validTo, conditions, applicability, checkedAt, sourceUpdatedAt, sourceUrl | Solo in memoria e nella risposta HTTP. |
| StoreOfferResult | storeRef, retailer, storeName, address, latitude, longitude, distanceMeters, distanceType, imageUrl?, offerResult, comparability | Il marker mappa si basa su questo DTO. distanceMeters è riferita alle coordinate d'origine della ricerca; distanceType distingue straight_line da route e la UI deve etichettare correttamente la misura. imageUrl è facoltativo e soggetto a diritti verificati. |
| PriceComparison | comparisonGroup, unitPrice, unit, rank, comparisonStatus, exclusionReason | Rank solo tra prodotti/formati e condizioni comparabili. |
| SourceQueryStatus | sourceId, status, checkedAt, latencyMs, resultCount, errorCode, coverageNote | Stato fonte e completezza visibili al client; niente payload d'errore sensibile. |
| LiveMapResponse | requestId, checkedAt, querySummary, searchArea, sort, results, sourceStatuses, completeness | Una risposta per richiesta; nessuno snapshot persistente. |

## Regole di integrità e confronto

1. Retailer e Store sono distinti; un'insegna può avere molti punti vendita e operatori differenti.
2. L'applicabilità di un'offerta a un negozio deve essere esplicita o dichiarata incerta.
3. Due prezzi sono confrontabili solo se prodotto, variante, quantità e unità sono compatibili.
4. Prezzo confezione e prezzo unitario normalizzato sono campi distinti.
5. Coupon, carte fedeltà, quantità minime, limiti e date sono condizioni strutturate, non testo da omettere.
6. checkedAt è l'istante in cui Teresia ha interrogato la fonte; sourceUpdatedAt è l'aggiornamento dichiarato dalla fonte. Non confonderli.
7. Risultati parziali e fonti indisponibili devono essere rappresentati esplicitamente.
8. Le risposte live non vengono scritte in DB, cache persistente, analytics con payload, crash report o log.
9. Le metriche possono conservare conteggi, latenza e codici di esito minimizzati senza identificativi commerciali o contenuto dell'offerta.
10. La cancellazione della risposta dalla memoria applicativa avviene al termine della richiesta secondo il normale ciclo di vita del processo.

## API candidate per il primo verticale

### GET /api/v1/stores/nearby
Ricerca punti vendita per lat, lon, radiusKm e filtri opzionali.

### GET /api/v1/offers/map
Parametri candidati: query, lat, lon, radiusKm, sort, retailer, limit.

Risposta concettuale:
- requestId, checkedAt, querySummary, searchArea;
- results[]: store, productMatch, price, unitPrice, validity, conditions, source, checkedAt, comparability;
- sourceStatuses[]: stato, latenza, esito, copertura e motivo di incompletezza.

La response schema OpenAPI definitiva dovrà precisare tipi, nullabilità, paginazione, error model, limiti e identificativi stabili. Gli endpoint sono candidati e non devono essere considerati contratti già implementati.

## Esclusioni esplicite dallo schema persistente

Non creare tabelle Offer, CurrentOffer, Flyer, OfferSnapshot, OfferObservation o PriceObservation per conservare le promozioni correnti/storiche. Non salvare payload live in JSONB, object storage, analytics o cache persistente. Qualsiasi eccezione richiede ADR esplicita e revisione del requisito di prodotto.


## Catalogo persistente identità prodotto — V3/V4 (28/12/2026)

| Entità | Campi persistenti | Regole |
|---|---|---|
| Product | id, canonicalName, normalizedName, brand, normalizedBrand, variant, packageQuantity, packageUnit, countryCode, status, createdAt, updatedAt | Identità canonica, senza prezzo/offerta; stato iniziale PENDING_REVIEW; nessun seed inventato. |
| ProductIdentifier | id, productId, identifierType, identifierValue, isPrimary, createdAt | In V1 solo GTIN; valore univoco globalmente; checksum verificato dal database; un solo identificatore primario per prodotto. |

Il catalogo prodotti è distinto dal modello transitorio `ProductMatch`: i risultati live delle fonti restano transitori, mentre l'identità canonica può essere persistita. Nessun alias o mapping retailer-prodotto viene conservato finché non è definita la provenienza e la licenza per quel dominio. Nessun dato prodotto è stato caricato in questa tranche.

La migration V3 crea solo `products`, `product_identifiers` e la funzione di validazione GTIN; V4 corregge la funzione con una nuova migration senza modificare V3 già applicata. Non sono state create tabelle Offer/Price e ADR-008 resta invariata.
