# Teresia — Valutazione provider mappe, geocoding e routing

Data verifica: 27 dicembre 2026  
Ambito: pilot Milano e hinterland, app commerciale in Italia (SEE).

## Sintesi

- **Rendering mappa nel prototipo:** mantenere per ora `react-native-maps` (Google Maps su Android, Apple Maps su iOS), senza introdurre una migrazione SDK mentre si completa il catalogo.
- **Geocoding e routing:** Geoapify è il candidato prioritario per una prova tecnica controllata, non ancora un provider approvato per il pilot.
- **Map tiles/vector map:** rinviare la decisione; valutare Geoapify Maps/MapLibre solo se si decide di migrare dal rendering nativo attuale.
- **Nessun provider è ancora stato collegato, nessuna API key è stata creata e nessun dato è stato geocodificato o caricato nel catalogo.**

## Requisiti non negoziabili

1. Uso commerciale consentito per l'app.
2. Coordinate e indirizzi ottenuti dal provider utilizzabili per l'anagrafica persistente dei negozi, con diritti chiari di conservazione e visualizzazione agli utenti.
3. Possibilità di mostrare percorso e distanza senza vincoli incompatibili con la mappa scelta.
4. Copertura e accuratezza adeguate a indirizzi di punti vendita in Italia, in particolare Milano e hinterland.
5. Attribution visibile, limiti d'uso, rate limit, SLA, costi e trattamento dati documentati.
6. Nessun geocoding massivo su servizi pubblici OSM senza autorizzazione e capacità adeguate.

## Confronto

| Provider / servizio | Evidenze pubbliche rilevanti | Valutazione per Teresia |
|---|---|---|
| **Geoapify** | Il provider dichiara che i risultati possono essere memorizzati e redistribuiti secondo i propri termini e che si può mantenere un database indirizzi riutilizzabile. Il piano Free consente uso commerciale in produzione entro quota/limiti, con attribution; 3.000 crediti/giorno, fino a 5 req/s. Il piano API 10 pubblicato è $59/mese per 10.000 crediti/giorno. I piani a pagamento includono SLA standard dichiarato 99,5%. | **Candidato prioritario per geocoding e routing.** Da verificare qualità/precisione reale a Milano, regole puntuali di licenza, attribution, consumo crediti, copertura e condizioni del piano prima dell'uso su catalogo reale. |
| Google Maps Platform | Le quote gratuite dipendono dallo SKU: Maps SDK mobile è indicato come senza costo; Geocoding Essentials e Routes Compute Essentials hanno ciascuno 10.000 eventi gratuiti/mese nel listino globale. Per account SEE, i termini specifici limitano l'uso dei contenuti Geocoding/Places/Routes con mappe; coordinate da Geocoding possono essere conservate temporaneamente per 30 giorni e, in alcuni casi, indefinitamente solo per la funzionalità diretta dell'utente che ha originato la richiesta e con isolamento per utente. Per percorsi terzi mostrati su Google Map è richiesta attribution esplicita del provider. | **Non usare come fonte del catalogo persistente condiviso** senza una revisione legale/contrattuale specifica. Il rendering SDK già presente può restare nel prototipo; non assumere che le API Google siano intercambiabili con provider terzi. |
| Mapbox | Maps SDK mobile: fino a 25.000 MAU gratuiti; Directions API: fino a 100.000 richieste gratuite/mese. Temporary Geocoding: fino a 100.000 richieste gratuite ma risultati non memorizzabili. Permanent Geocoding: $5/1.000 richieste, senza free tier; i risultati sono dichiarati per uso personale/business proprio e non distribuibili o sublicenziabili. | Buono per SDK/routing se si usa lo stack Mapbox; **meno adatto al catalogo condiviso persistente** per le condizioni del Permanent Geocoding. |
| OpenStreetMap Foundation — tile pubblici | I tile pubblici sono best-effort, senza SLA; attribution obbligatoria, identificazione app/User-Agent, cache secondo header o almeno 7 giorni; vietati bulk download, prefetch e archivi offline. | Non usare `tile.openstreetmap.org` come infrastruttura commerciale di Teresia. OSM resta una fonte dati aperta, da usare tramite provider adeguato o infrastruttura propria. |
| Nominatim pubblico | Massimo assoluto 1 richiesta/secondo; richieste utente moderate ammesse, geocoding periodico/bulk fortemente scoraggiato; attribution OSM/ODbL e possibilità di dover cambiare servizio. | Non adatto alla geocodifica massiva del catalogo. Non inviare batch automatici al servizio pubblico. |
| MapTiler | Piano Free dichiarato per test, PoC, uso personale/non commerciale; Flex pubblicato a $30/mese. | Alternativa per tile/map display commerciale a pagamento; non prioritaria finché il prototipo usa mappe native. |

## Direzione proposta

1. Tenere il rendering mappa attuale durante il pilot tecnico.
2. Preparare una prova Geoapify con un piccolo campione di indirizzi di negozi raccolti da fonti autorizzate o inseriti manualmente; non caricare dati retail presi da fonti non qualificate.
3. Misurare: successo geocoding, precisione del pin rispetto all'ingresso/area negozio, qualità del match, latenza, crediti per richiesta, route distance/time e attribution.
4. Verificare che i termini vigenti consentano effettivamente a Teresia di conservare e mostrare coordinate e dati risultanti nel proprio catalogo multiutente; ottenere conferma scritta se necessario.
5. Se la prova è positiva, proporre ADR di adozione e configurare chiave server-side in Render; non inserire chiavi nel repository o nel bundle mobile.
6. Valutare MapLibre/Geoapify Maps separatamente solo quando i requisiti di stile, attribution o costi lo giustificano.

## Fonti ufficiali consultate

- Geoapify pricing: https://www.geoapify.com/pricing/
- Geoapify platform e dichiarazioni su storage/riuso: https://www.geoapify.com/
- Geoapify geocoding API: https://apidocs.geoapify.com/docs/geocoding/
- Google Maps Platform global pricing: https://developers.google.com/maps/billing-and-pricing/pricing
- Google Maps Platform EEA Service Specific Terms: https://cloud.google.com/terms/maps-platform/eea/maps-service-terms
- Mapbox pricing: https://www.mapbox.com/pricing
- Mapbox temporary vs permanent geocoding: https://docs.mapbox.com/help/dive-deeper/understand-temporary-vs-permanent-geocoding/
- OSM tile usage policy: https://operations.osmfoundation.org/policies/tiles/
- Nominatim usage policy: https://operations.osmfoundation.org/policies/nominatim/

## Limiti della valutazione

Questa è una ricognizione tecnica/commerciale basata su pagine pubbliche, non un parere legale né una conferma contrattuale. Quote e prezzi possono cambiare. Prima di produzione occorre rileggere i termini applicabili al contratto/account effettivo, verificare la copertura sul campo e documentare la base giuridica e i diritti sui dati del catalogo.

## Addendum verifica 28 dicembre 2026

- Geoapify conferma nella pagina pricing il piano Free a 3.000 crediti/giorno, fino a 5 richieste/secondo e uso commerciale anche in produzione entro quote, funzionalità e attribution richieste. Il piano API 10 è pubblicato a $59/mese per 10.000 crediti/giorno; i piani a pagamento dichiarano SLA standard 99,5%. Fonte: https://www.geoapify.com/pricing/
- La documentazione ufficiale indica che una richiesta Geocoding/Reverse Geocoding/Autocomplete costa 1 credito. Fonte: https://apidocs.geoapify.com/docs/geocoding/
- Geoapify pubblica informazioni su una configurazione EU-focused con endpoint `api-eu.geoapify.com`; l'uso dell'endpoint EU va concordato/verificato nel DPA e nella configurazione effettiva, non è automatico. Fonte: https://www.geoapify.com/maps-geocoding-routing-apis-gdpr-compliant-application/
- Prima di un'adozione commerciale occorre verificare il DPA applicabile, sub-responsabili, retention e region/endpoint effettivo, oltre all'attribution OpenStreetMap e Geoapify.

Nessuna registrazione, API key o richiesta API è stata effettuata. La prova tecnica resta subordinata all'approvazione dell'utente e alla verifica dei termini applicabili.


## Aggiornamento 2026-12-28 — condizioni pubbliche Geoapify

- La pagina ufficiale prezzi dichiara un piano Free da 3.000 crediti/giorno e fino a 5 richieste/secondo; il FAQ ammette l'uso commerciale anche in produzione entro quote, limiti funzionali e attribuzioni richieste. Geocoding, reverse geocoding e autocomplete consumano 1 credito per richiesta.
- Il piano Free richiede attribuzione OpenStreetMap e Geoapify; per Geoapify è indicato un link "Powered by Geoapify" vicino alla mappa o alle informazioni fornite dal servizio.
- Geoapify documenta l'endpoint EU `api-eu.geoapify.com`, con processing lato servizio nell'infrastruttura EU e rete BunnyCDN; non garantisce che tutto il traffico Internet resti nell'UE e non rende automaticamente conforme l'intera app.
- Valutazione aggiornata: Geoapify è il candidato raccomandato per un PoC limitato di geocoding/autocomplete, non ancora approvato per integrazione. Prima del PoC: esaminare DPA e sub-responsabili, finalità/categorie dati, retention, endpoint, attribuzione, limiti e gestione della chiave.
- Fonti ufficiali: https://www.geoapify.com/pricing/ ; https://apidocs.geoapify.com/docs/geocoding/ ; https://www.geoapify.com/maps-geocoding-routing-apis-gdpr-compliant-application/ ; https://www.geoapify.com/terms-and-conditions/ . Consultate il 28 dicembre 2026.
- Nessun account o API key creato e nessuna chiamata effettuata.


## Addendum 2026-12-28 — MapLibre + OpenFreeMap per rendering Fase 1

### Decisione tecnica per il pilot

- Rendering mobile: `@maplibre/maplibre-react-native` 11.5.2, licenza MIT, nativo Android/iOS e compatibile con React Native >=0.80 secondo la documentazione del progetto.
- Tile/style: OpenFreeMap pubblico, stile Positron: `https://tiles.openfreemap.org/styles/positron`.
- La pagina ufficiale OpenFreeMap dichiara istanza pubblica gratuita, nessun limite pubblicato a visualizzazioni/richieste, nessuna registrazione/API key/cookie e uso commerciale consentito. Attribution MapLibre/OpenMapTiles/OpenStreetMap gestita dal renderer.
- Limiti: servizio pubblico as-is/best-effort, nessun SLA o supporto personalizzato, nessuna garanzia di disponibilità o continuità; i termini possono cambiare. Non è una garanzia di costo zero per backend, database, geocoding o l'intero prodotto.
- Nessuna chiamata a Google Maps Platform e nessuna fatturazione Google attivata. Nessuna API key Google richiesta dalla build mobile dopo il commit di migrazione.
- Il servizio pubblico OSM standard `tile.openstreetmap.org` non viene usato come fallback: resta soggetto a policy separata e restrittiva.

### Stato implementazione

- Mobile `main` commit `6af9c5fe8f9c429f8ffc29d952170b30c3d256ea`: MapLibre plugin Expo, rimozione `react-native-maps`/Google key, marker negozi/prezzi e posizione, centro mappa aggiornato, messaggio di errore cartografia.
- Necessaria nuova build nativa Android; Expo Go non supportato.
- CI e verifica su dispositivo ancora da eseguire; Testbook MOB-011 aperto.

### Fonti ufficiali

- MapLibre Expo setup: https://maplibre.org/maplibre-react-native/docs/setup/expo/
- MapLibre getting started: https://maplibre.org/maplibre-react-native/docs/setup/getting-started/
- MapLibre API Map/Camera/Marker: https://maplibre.org/maplibre-react-native/docs/components/map/ ; https://maplibre.org/maplibre-react-native/docs/components/camera/ ; https://maplibre.org/maplibre-react-native/docs/components/annotations/marker/
- OpenFreeMap: https://openfreemap.org/
- OpenFreeMap quick start: https://openfreemap.org/quick_start/
- OpenFreeMap ToS (19/12/2026): https://openfreemap.org/tos/

Questa scelta riguarda esclusivamente il rendering della cartografia. Geocoding e routing restano separati e continuano a richiedere qualificazione specifica; nessun nuovo provider di geocoding è stato attivato.
