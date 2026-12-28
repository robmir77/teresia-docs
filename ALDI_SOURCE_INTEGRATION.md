# ALDI Italia — integrazione fonte diretta

## Stato

- Fonte registrata in Neon Validation: source_key `aldi`, ID `b51d5c53-41e5-42ca-893b-1d459c5b3fb4`.
- Stato: `enabled=false`, `rights_status=PENDING`, nessun grant PRICE APPROVED.
- Il project owner riferisce conferma da ALDI. La comunicazione scritta originale e il perimetro di utilizzo downstream devono essere archiviati prima dell'approvazione nel registro diritti.
- Configurazione backend disabilitata per default; global gate `teresia.sources.live.enabled=false`.
- Nessuna chiamata prezzi live effettuata dal backend, nessuna offerta persistita o pubblicata.

## Endpoint comunicato

```text
https://asl.api.aldi.it/commerce/v3/product-search-suggestion
  ?serviceType=walk-in
  &q={query}
  &servicePoint={servicePoint}
```

Campione fornito per `q=latte`, `servicePoint=H371`. Il payload restituisce `data.completions`, `data.products` e `data.categories`.

## Campi osservati

- Identità fonte: `sku`, `name`, `brandName`, `urlSlugText`.
- Canale e disponibilità: `notForSale`, `notForSaleReason`, `discontinued`, `isAbstract`, `onSaleDate`.
- Prezzo: `price.amount`, `price.amountRelevant`, `price.currencyCode`, `price.wasPriceDisplay`.
- Prezzo unitario: `price.comparison`, `price.comparisonDisplay`.
- Confezione: `sellingSize`, `contentUnit`, `sellingUnitDisplay`.
- Classificazione: `categories[]`.
- Media: `assets[]`; non mostrati né scaricati finché i diritti immagini non sono esplicitamente autorizzati.

Gli importi numerici sono interpretati in centesimi (ad esempio 85 = 0,85 EUR). Il parser usa `amountRelevant` se presente, altrimenti `amount`. La stringa visualizzata del prezzo precedente viene conservata solo come dato descrittivo, senza essere usata per dedurre promozioni o validità.

## Interpretazione del flag notForSale

Il project owner ha chiarito che `notForSale=true` significa **non acquistabile online**, non non vendibile nei punti vendita fisici.

Regole implementate:
- il flag viene conservato nel modello parser;
- `notForSale=true` non esclude il prodotto dal potenziale prezzo del canale fisico;
- il flag viene riportato come condizione informativa, non come indisponibilità in negozio;
- prodotti `discontinued=true` o `isAbstract=true` vengono esclusi dalla proiezione prezzo;
- il fatto che un prodotto sia candidato alla visualizzazione non dimostra che sia effettivamente disponibile in una filiale.

## Identità prodotto e unit price

- `sku` è un identificativo ALDI, non un GTIN/EAN. Non viene passato al matcher GTIN.
- Il prezzo unitario è convertito da centesimi solo quando `comparison` e il denominatore esplicito in `comparisonDisplay` sono presenti.
- `sellingSize` viene interpretato solo per quantità/unità esplicite; nessuna quantità viene dedotta dal nome.
- Il prezzo confezione resta distinto dal prezzo unitario normalizzato.

## Applicabilità geografica e service point

Il campione non contiene un identificatore di negozio Teresia. `servicePoint=H371` è un contesto di servizio ALDI, ma non è ancora stato collegato a un punto vendita verificato. L'adapter mantiene `storeId=null`; `OfferMapSearchService` non deve pubblicare queste offerte sulla mappa finché non esiste prova ufficiale della corrispondenza e dell'applicabilità del prezzo.

Da verificare con ALDI:
1. significato esatto di H371 e relazione con una filiale fisica;
2. se il prezzo è specifico per quel service point, area, regione o nazionale;
3. disponibilità effettiva in negozio e semantica di `notForSale`;
4. limiti, paginazione, ordinamento e copertura del product-search-suggestion;
5. frequenza di aggiornamento e validità dei prezzi.

Il parser marca sempre la risposta come incompleta: l'endpoint è un suggerimento/ricerca e non è dimostrato che restituisca l'intero catalogo.

## Diritti e sicurezza

Prima di creare un grant DB APPROVED occorre archiviare l'autorizzazione scritta e confermare esplicitamente:
- FETCH automatizzato e frequenza/rate limit;
- DISPLAY in Teresia e uso commerciale downstream;
- territori e finalità;
- conservazione/cache, log e retention;
- uso/derivazione di immagini, asset, loghi e descrizioni;
- attribuzione, link, durata, revoca e versioni dei termini.

Il provider endpoint non viene considerato autorizzazione sufficiente in assenza della conferma del titolare dei dati. Il gate globale e il rights registry PostgreSQL restano autoritativi. Endpoint e service point sono entrambi `disabled` di default.

## Implementazione backend

- `AldiProductSearchParser`: parsing difensivo del JSON, importi centesimi, SKU distinto da GTIN, confronto unitario esplicito, flag canale.
- `AldiOfferSourceAdapter`: HTTPS host/path allowlist, redirect disabilitati, timeout, content-type JSON, pacing per processo, retailer scope `aldi`.
- Variabili: `ALDI_SEARCH_URL` e `ALDI_SERVICE_POINT`, entrambe non configurate per default.
- I risultati non contengono storeId e pertanto non devono apparire sulla mappa.
- Nessun prezzo viene scritto nel database.

## Testbook

- DAT-033: registrazione fonte — Superato.
- DAT-034: parser JSON su fixture — Superato (Backend CI 52283545708 SUCCESS).
- DAT-035: semantica notForSale online-only e flag assente unknown — Superato (Backend CI 52283545708 SUCCESS).
- DAT-036: mapping servicePoint/store — Bloccato.
- DAT-037: autorizzazione downstream documentata — Bloccato.
- DAT-038: copertura e paginazione — Bloccato.
- DAT-039: prova negativa del rights gate con retailer scope ALDI — Superato (Backend CI 52284359673 SUCCESS; nessuna chiamata HTTP eseguita).

## Avanzamento

Backend CI 52283545708 SUCCESS e Render deploy dep-dcp49obki81s73aqcfcg LIVE. Log startup confermano Quarkus 3.40.2.1 e Flyway schema version 6 validata. Neon source resta enabled=false/PENDING, grant PRICE APPROVED=0. Nessuna chiamata ALDI live effettuata. TER-05 resta al 12%, avanzamento complessivo 38%: codice, CI e deploy non equivalgono a fonte autorizzata o prezzi utilizzabili.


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


### Chiarimento copertura test diritti ALDI

Il test DAT-039 è un test unitario dell'orchestratore con un rights checker stub che nega la richiesta. Dimostra la propagazione dello scope `aldi` e che il connector non viene invocato in caso di denial; non è un test d'integrazione del `SourceRightsAuthorizer` contro Neon/PostgreSQL. Il test d'integrazione reale resta DAT-041 Da eseguire. In ogni caso il registro Neon attuale mostra la fonte PENDING e zero grant PRICE APPROVED.
