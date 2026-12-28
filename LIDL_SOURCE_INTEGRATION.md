# Lidl Italia — integrazione fonte

Data aggiornamento: 28/12/2026  
Stato: **DISCOVERY / PENDING** — nessuna raccolta live abilitata.

## Fonte indicata dal project owner

- Ricerca: https://www.lidl.it/q/search?q=latte
- Pattern: `https://www.lidl.it/q/search?q={query}`
- Source key in Neon Validation: `lidl`
- Source ID: `2c71cf0c-8040-4815-8955-f3c20470d6c9`
- `enabled=false`, `rights_status=PENDING`
- Grant PRICE APPROVED: 0.

## Valutazione tecnica preliminare

L'URL fornito è una route di ricerca del sito ufficiale Lidl Italia, non una API JSON pubblicamente documentata. La consultazione tecnica disponibile descrive la ricerca del negozio online Lidl come pagina HTML con payload SSR Nuxt (`__NUXT_DATA__`); la pagina risultati non espone necessariamente JSON-LD Product. I dati strutturati del singolo prodotto possono essere diversi da quelli della pagina di ricerca. Riferimenti esplorativi:
- https://github.com/2scraper/lidl-scraper (analisi tecnica indipendente della pagina Nuxt e del formato SSR)
- https://www.piloterr.com/library/lidl-search (documentazione di un servizio terzo che dichiara di estrarre il payload SSR; non è una API ufficiale Lidl e non viene adottato da Teresia).

Questi riferimenti sono soltanto indicazioni tecniche, non autorizzazioni e non vengono usati come provider o intermediari.

## Regole di implementazione

1. Teresia deve chiamare direttamente il dominio ufficiale Lidl, senza dipendere da aggregatori o scraper terzi.
2. Prima del parser serve un campione HTML reale autorizzato, salvato come fixture non contenente dati personali.
3. Il parser deve essere versionato e testato su fixture; nessuna assunzione sul formato Nuxt/devalue senza verifica.
4. La ricerca deve codificare correttamente il parametro `q`; paginazione e conteggi devono essere verificati.
5. Il prezzo visualizzato deve essere distinto da prezzo precedente, prezzo promozionale e prezzo Lidl Plus. Le condizioni loyalty non vanno inferite.
6. Nessun EAN, formato confezione, data di validità o prezzo unitario va inventato se assente.
7. L'endpoint di ricerca nazionale non prova l'applicabilità a una filiale specifica. `storeId` resta null fino a evidenza esplicita di prezzo/store scope.
8. Le immagini non vengono redistribuite finché il consenso non include esplicitamente le immagini e i diritti downstream.
9. Il connettore deve restare fail-closed e non registrato nel flusso live finché il grant DB PRICE/FETCH/DISPLAY non è approvato.

## Evidenze autorizzative da archiviare

La dichiarazione del project owner che Lidl ha dato il consenso viene registrata come segnalazione iniziale, ma il grant non viene marcato APPROVED finché non è archiviata la comunicazione Lidl e non sono chiari:
- uso commerciale e redistribuzione dei dati prezzo in Teresia;
- modalità/limiti di chiamata dell'endpoint e User-Agent/rate limit;
- visualizzazione di prezzo, prezzo precedente e sconti;
- immagini/loghi e attribuzione;
- ambito geografico (nazionale, regionale, negozio specifico);
- conservazione/cache, frequenza di aggiornamento e durata autorizzazione;
- uso per test privato e successivo uso pubblico.

## Prossimi passi

- [x] Registrare la fonte in Neon Validation come PENDING/disabilitata.
- [ ] Archiviare comunicazione scritta e ambito dei diritti.
- [ ] Acquisire fixture HTML autorizzata per `q=latte`.
- [ ] Identificare struttura SSR e campi prezzo/prodotto/paginazione.
- [ ] Implementare parser Lidl con test deterministici.
- [ ] Implementare adapter HTTP diretto Lidl con rate limit/timeout e fail-closed.
- [ ] Verificare copertura geografica e associazione negozio.
- [ ] Eseguire CI e deploy Validation.
- [ ] Creare grant DB solo dopo evidenza documentale completa; poi test live controllato.


## Endpoint JSON individuato — 28/12/2026

Il project owner ha fornito l'endpoint diretto:

`https://www.lidl.it/q/api/search?q=latte&price=0+-+10&lastSelectedFilter=price:0+-+10&fetchsize=48&locale=it_IT&assortment=IT&offset=0&version=2.1.0`

Confrontando l'endpoint con implementazioni pubbliche indipendenti della stessa API storefront Lidl in altri mercati, il contratto preliminare risulta:
- Header `Accept: application/mindshift.search+json` (non forzare `application/json`).
- `items[]`, dati prodotto in `items[].gridbox.data`.
- EAN in `items[].gridbox.meta.ean`.
- Identificativo in `productId` o `erpNumber`.
- Titolo in `keyfacts.title` / `keyfacts.fullTitle` o campi titolo di `data`.
- Prezzo corrente in `data.price.price`, prezzo precedente in `data.price.oldPrice`.
- Prezzo base e confezione, se presenti, in `data.price.basePrice.text` e `data.price.packaging.text`.
- `numFound` e `offset` per determinare la copertura della pagina.

Riferimenti tecnici cross-country, non provider adottati:
- https://github.com/fwhite2104/drinks-tracker/blob/c08e8b823decf5996d423b13bb8fcd30e784bc67/beverage_feed/lidl.py
- https://github.com/Brueggy/koerb/blob/54b6166d676774d8cd48df942574458a08c7806e/PLAN.md
- https://pkg.go.dev/github.com/jgalea/grocery-cli%40v0.0.0-20261204230049-4c6a270168b2/internal/lidl

Questa struttura è riscontrata da implementazioni per altri mercati, ma non è ancora stata confermata su una risposta HTTP live italiana. Il parser Teresia è difensivo e la fixture italiana resta un gate aperto.

## Prima tranche backend implementata

- Creato `LidlSearchParser` con estrazione difensiva di gridbox data, EAN, prezzo, old price, base price text, packaging e canonical path.
- Creato `LidlOfferSourceAdapter`, che chiama direttamente `www.lidl.it/q/api/search`, imposta `Accept: application/mindshift.search+json`, `locale=it_IT`, `assortment=IT`, `version=2.1.0`, `fetchsize` massimo 48 e `offset=0`.
- Inserito pacing di almeno 1 secondo tra le richieste nel processo backend.
- Il prezzo precedente viene conservato nel parser, ma non viene confuso con una condizione promozionale: il DTO pubblico attuale non ha ancora un campo per il prezzo barrato.
- Nessuna paginazione oltre la prima pagina nella prima tranche; `complete=false` quando `numFound` dimostra che la prima pagina è incompleta.
- Il catalogo è trattato come nazionale: `storeId=null`. Le offerte non vengono mostrate sulla mappa finché non è dimostrata l'applicabilità a una filiale.
- Il connettore è rilevato dal runtime ma l'orchestratore lo blocca: gate globale live OFF e rights registry senza grant APPROVED.

## Stato aggiornato

- [x] Registrare la fonte in Neon Validation come PENDING/disabilitata.
- [x] Implementare parser e adapter diretto preliminare.
- [ ] Confermare schema su fixture JSON italiana autorizzata.
- [ ] Archiviare comunicazione scritta e ambito dei diritti.
- [ ] Verificare paginazione, prezzi e validità.
- [ ] Verificare scope geografico e associazione negozio.
- [ ] CI e deploy Validation della tranche adapter.
- [ ] Creare grant DB solo dopo evidenza documentale completa; poi test live controllato.
