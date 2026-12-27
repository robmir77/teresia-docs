# Teresia — Architecture Baseline

- Stato: baseline logica, da dettagliare con ADR
- Mobile: Expo SDK 58 / React Native 0.88, react-native-maps
- Backend: Quarkus 3.40 LTS / Java 21
- Repository separati: docs, backend, mobile

## 1. Principi

- Il backend è il punto di accesso applicativo per catalogo, retailer, punti vendita, fonti e regole di dominio.
- **Le offerte e i prezzi promozionali non vengono persistiti nel database Teresia**: vengono interrogati dalle fonti ufficiali o dai provider autorizzati al momento della richiesta e restituiti come risultati transitori.
- Il client mobile non accede direttamente alle fonti esterne, al database né contiene credenziali di fonti esterne.
- I contratti API sono espliciti, versionati e documentati.
- Gli adapter delle fonti sono separati e sostituibili.
- La posizione dell'utente viene usata per la ricerca; conservarla lato server non è un requisito predefinito.
- Ogni risultato commerciale espone provenienza, istante di verifica, validità e condizioni quando disponibili.
- Non dichiarare un risultato "real time" oltre la freschezza effettivamente garantita dalla fonte.

## 2. Vista logica

```mermaid
flowchart LR
  M[Expo Mobile] --> API[Quarkus REST API]
  API --> META[(DB metadati: retailer, store, fonti, configurazioni)]
  API --> ORCH[Offer query orchestrator]
  ORCH --> AD[Source adapters]
  AD --> SRC[Approved live APIs / feeds / providers]
  ORCH --> DTO[Normalize transient response]
  DTO --> API
  API --> OBS[Logs and metrics]
```

Le risposte delle fonti sono elaborate in memoria per la singola richiesta e non vengono inserite in tabelle di offerte. Non è prevista cache persistente delle offerte. Eventuali cache tecniche a durata molto breve potranno essere introdotte solo con una decisione esplicita, TTL dichiarato e indicazione della freschezza all'utente.

## 3. Mobile

Responsabilità:
- schermata iniziale map-first con campo di ricerca prodotto ben visibile;
- richiesta permesso GPS solo nel contesto in cui serve e possibilità di località manuale;
- visualizzazione dei supermercati su mappa con marker che espongono il prezzo live del prodotto cercato;
- selezione marker, scheda negozio, confronto prezzi e accesso alle indicazioni stradali;
- ricerca punti vendita e offerte;
- dettaglio offerta e filtri;
- preferiti e account, se previsti;
- gestione cache client-side disabilitata per i payload delle offerte, paginazione, errori e stati offline/parziali.

Linee guida:
- separare schermate, componenti, logica di dominio e client API;
- centralizzare configurazione ambiente e URL backend;
- non incorporare chiavi private o segreti;
- gestire deep link e notifiche solo quando le relative feature saranno definite;
- mantenere accessibilità e design system coerenti;
- non conservare localmente offerte o prezzi promozionali; una schermata già aperta deve poter richiedere un aggiornamento esplicito.

## 4. Backend Quarkus

Moduli logici suggeriti:
- Catalog: tassonomie, marche e unità di misura di riferimento, se necessarie.
- Retailers: insegne e punti vendita.
- Offers Query: orchestrazione delle interrogazioni live, normalizzazione transitoria, filtri e aggregazione.
- Search: ricerca testuale e ordinamento sui risultati ottenuti dalle fonti.
- Geo: ricerca per coordinate/località/raggio.
- Source Adapters: integrazione con API, feed o provider autorizzati.
- User Preferences: preferiti e impostazioni, se account previsto.
- Admin & Quality: monitoraggio fonti, segnalazioni e correzioni.
- Observability: health, metriche e audit tecnico.

La separazione iniziale può essere modulare nello stesso servizio Quarkus; non introdurre microservizi senza necessità dimostrata.

## 5. Persistenza e geografia

Il database relazionale e la tecnologia di supporto alle query geografiche saranno decisi con ADR dopo aver verificato l'ambiente di hosting. Requisiti minimi:
- coordinate e indirizzi dei punti vendita;
- anagrafiche retailer/store e configurazione degli adapter;
- riferimenti alle fonti, modalità di accesso, stato e limiti noti;
- ricerca entro raggio;
- indici su retailer, categoria e chiavi di ricerca per i metadati persistenti;
- timestamp UTC per audit tecnico e stato delle fonti.

**Esclusione esplicita:** nessuna tabella persistente per offerte correnti, prezzi promozionali, payload dei volantini o snapshot delle risposte live. I log non devono copiare payload commerciali completi né segreti.

## 6. Modello dati concettuale

Entità persistenti candidate:
- Retailer
- Store
- Brand / Category / UnitOfMeasure (solo se necessari come tassonomie di riferimento)
- DataSource / SourceAdapterConfig
- User
- UserFavorite (preferiti da modellare con riferimento esterno stabile o regola di scadenza, senza creare un archivio locale dell'offerta)

Modelli transitori, non persistiti:
- OfferResult
- OfferCondition
- OfferApplicability
- PriceInformation
- SourceFreshness

ImportBatch, OfferObservation e PriceObservation non fanno parte del modello operativo predefinito, perché implicherebbero persistenza delle offerte o dei prezzi. Potranno essere rivalutati solo per esigenze tecniche/legali specifiche e con una decisione esplicita, non per costruire uno storico commerciale.

## 7. API candidate

Prefisso iniziale proposto: `/api/v1`.

- `GET /stores/nearby?lat=&lon=&radiusKm=`
- `GET /offers/nearby?lat=&lon=&radiusKm=&category=&retailer=`
- `GET /offers/{sourceId}/{externalOfferId}` (solo se la fonte espone un identificatore stabile)
- `GET /offers/search?q=&lat=&lon=&radiusKm=` — ricerca prodotto e aggregazione dei risultati live geolocalizzati;
- `GET /offers/map?query=&lat=&lon=&radiusKm=&sort=price|distance` — risultati compatti per marker mappa, con prezzo, punto vendita, coordinate, fonte e freschezza;
- `GET /retailers`
- `GET /stores/{storeId}`
- `GET /categories`

Sono endpoint candidati, non contratti approvati. Parametri, response DTO, paginazione, error model, privacy, rate limit e comportamento in caso di indisponibilità delle fonti vanno formalizzati prima dell'implementazione. Le API offerte interrogano le fonti al momento della richiesta e non leggono un catalogo promozionale interno.

## 8. Interrogazione live e normalizzazione

Pipeline per ogni richiesta:
1. validare posizione, filtri e ambito;
2. selezionare le fonti autorizzate pertinenti a retailer e area;
3. interrogare le fonti secondo i rispettivi contratti e limiti;
4. normalizzare in memoria prodotto, prezzo, quantità, validità, condizioni e applicabilità;
5. associare il risultato a retailer/store quando la fonte lo consente;
6. deduplicare solo all'interno della risposta, senza creare record persistenti;
7. restituire risultati con fonte, `checkedAt`, validità, livello di copertura e stato di eventuale incompletezza;
8. registrare solo metriche e metadati tecnici minimizzati;
9. restituire un modello di risposta adatto alla mappa, con coordinate del punto vendita, prezzo comparabile, distanza e identificativo del dettaglio; il ranking prezzo/distanza è calcolato sui soli risultati live della richiesta.

Timeout, retry e circuit breaker devono impedire che una fonte lenta blocchi tutte le altre. Se una fonte fallisce, restituire risultati parziali chiaramente etichettati; non sostituirli silenziosamente con dati precedenti. Nessuna fonte può essere interrogata prima della verifica dei diritti e delle condizioni d'uso.

## 9. Fondazioni del prototipo

- Backend iniziale: Quarkus REST + Jackson e SmallRye Health; route di ricerca fail-closed fino a configurazione di fonti autorizzate.
- Mobile iniziale: schermata map-first con ricerca, mappa, richiesta esplicita di posizione e stato della risposta API.
- La chiave Google Maps Android è configurata solo tramite variabile d'ambiente protetta e deve essere limitata per package e certificato di firma.
- Le scelte di versione sono documentate in ADR-011; il provider di geocoding resta aperto.

## 10. Sicurezza e privacy

- HTTPS per tutte le comunicazioni.
- Segreti solo in secret manager/environment protette.
- Validazione e rate limiting sugli endpoint pubblici.
- Autorizzazione server-side per funzioni amministrative e dati personali.
- Minimizzazione e retention documentata dei dati utente.
- Nessuna memorizzazione predefinita della posizione precisa.
- Log senza token, credenziali, coordinate personali non necessarie o payload integrali delle offerte.

## 10. Ambienti e delivery

La strategia ambienti, CI/CD, hosting, database e servizi terzi sarà definita in una fase dedicata. Prima del rilascio pubblico sono richiesti:
- build riproducibili;
- CI verde;
- health check e osservabilità;
- migrazioni versionate per i soli dati persistenti ammessi;
- backup/restore verificati per metadati e dati utente;
- test API e mobile;
- gate privacy, sicurezza e licenze delle fonti;
- test di latenza, disponibilità e rate limit delle fonti live.

## 11. Decisioni ancora da assumere

Vedere [DECISIONS.md](DECISIONS.md). Ogni scelta che vincola costi, provider, dati o sicurezza deve essere registrata con contesto, alternative, decisione e conseguenze.
