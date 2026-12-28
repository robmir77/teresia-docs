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
