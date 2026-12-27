# Teresia — Architecture Baseline

- Stato: baseline logica, da dettagliare con ADR
- Mobile: Expo / React Native
- Backend: Quarkus
- Repository separati: docs, backend, mobile

## 1. Principi

- Il backend è la fonte autorevole per catalogo, retailer, punti vendita, offerte, fonti e regole di validità.
- Il client mobile non accede direttamente al database né contiene credenziali di fonti esterne.
- I contratti API sono espliciti, versionati e documentati.
- I processi di acquisizione dati sono separati dalle API interattive.
- La posizione dell'utente viene usata per la ricerca; conservarla lato server non è un requisito predefinito.
- Ogni dato commerciale mantiene provenienza, timestamp e qualità.
- Infrastruttura e provider esterni restano sostituibili tramite adapter.

## 2. Vista logica

```mermaid
flowchart LR
  M[Expo Mobile] --> API[Quarkus REST API]
  API --> DB[(Relational Database)]
  API --> GEO[Geo search]
  ING[Ingestion jobs] --> AD[Source adapters]
  AD --> SRC[Approved data sources]
  ING --> DB
  API --> OBS[Logs and metrics]
  ING --> OBS
```

## 3. Mobile

Responsabilità:
- onboarding leggero e scelta località;
- richiesta permesso GPS solo nel contesto in cui serve;
- ricerca punti vendita e offerte;
- dettaglio offerta e filtri;
- preferiti e account, se previsti;
- gestione cache, paginazione, errori e stati offline/parziali.

Linee guida:
- separare schermate, componenti, logica di dominio e client API;
- centralizzare configurazione ambiente e URL backend;
- non incorporare chiavi private o segreti;
- gestire deep link e notifiche solo quando le relative feature saranno definite;
- mantenere accessibilità e design system coerenti.

## 4. Backend Quarkus

Moduli logici suggeriti:
- Catalog: prodotti, marche, categorie e unità.
- Retailers: insegne e punti vendita.
- Offers: offerte, condizioni, validità e applicabilità.
- Search: ricerca testuale, filtri e ordinamento.
- Geo: ricerca per coordinate/località/raggio.
- Sources & Ingestion: adapter, importazioni, normalizzazione e riconciliazione.
- User Preferences: preferiti e impostazioni, se account previsto.
- Admin & Quality: monitoraggio fonti, segnalazioni e correzioni.
- Observability: health, metriche e audit tecnico.

La separazione iniziale può essere modulare nello stesso servizio Quarkus; non introdurre microservizi senza necessità dimostrata.

## 5. Persistenza e geografia

Il database relazionale e la tecnologia di supporto alle query geografiche saranno decisi con ADR dopo aver verificato l'ambiente di hosting. Requisiti minimi:
- coordinate e indirizzi dei punti vendita;
- ricerca entro raggio;
- indici su retailer, categoria, validità e chiavi di ricerca;
- vincoli di unicità per identificatori esterni e deduplicazione;
- timestamp UTC per acquisizione e aggiornamento.

Non fissare ora uno specifico provider database o mapping geografico senza una decisione architetturale motivata.

## 6. Modello dati concettuale

Entità candidate:
- Retailer
- Store
- Product
- Brand
- Category
- UnitOfMeasure
- Offer
- OfferStoreApplicability / OfferArea
- DataSource
- ImportBatch
- OfferObservation / PriceObservation
- User
- UserFavorite
- UserReport

I dettagli relazionali, cardinalità, vincoli e strategia di storicizzazione saranno definiti nella specifica dati.

## 7. API candidate

Prefisso iniziale proposto: `/api/v1`.

- `GET /stores/nearby?lat=&lon=&radiusKm=`
- `GET /offers/nearby?lat=&lon=&radiusKm=&category=&retailer=`
- `GET /offers/{offerId}`
- `GET /offers/search?q=&lat=&lon=&radiusKm=`
- `GET /retailers`
- `GET /stores/{storeId}`
- `GET /categories`

Sono endpoint candidati, non contratti approvati. Parametri, response DTO, paginazione, error model, privacy e limiti vanno formalizzati prima dell'implementazione.

## 8. Ingestion e normalizzazione

Pipeline logica:
1. acquisizione da fonte autorizzata;
2. registrazione batch e metadati;
3. parsing e validazione;
4. normalizzazione prodotto, prezzo, quantità e validità;
5. associazione a retailer/negozi/area;
6. deduplicazione e riconciliazione;
7. pubblicazione dei record idonei;
8. metriche, errori e audit.

Un errore di parsing non deve cancellare automaticamente l'ultima versione valida. Ogni batch deve poter essere riesaminato.

## 9. Sicurezza e privacy

- HTTPS per tutte le comunicazioni.
- Segreti solo in secret manager/environment protette.
- Validazione e rate limiting sugli endpoint pubblici.
- Autorizzazione server-side per funzioni amministrative e dati personali.
- Minimizzazione e retention documentata dei dati utente.
- Nessuna memorizzazione predefinita della posizione precisa.
- Log senza token, credenziali o coordinate personali non necessarie.

## 10. Ambienti e delivery

La strategia ambienti, CI/CD, hosting, database e servizi terzi sarà definita in una fase dedicata. Prima del rilascio pubblico sono richiesti:
- build riproducibili;
- CI verde;
- health check e osservabilità;
- migrazioni versionate;
- backup/restore verificati;
- test API e mobile;
- gate privacy, sicurezza e licenze delle fonti.

## 11. Decisioni ancora da assumere

Vedere [DECISIONS.md](DECISIONS.md). Ogni scelta che vincola costi, provider, dati o sicurezza deve essere registrata con contesto, alternative, decisione e conseguenze.
