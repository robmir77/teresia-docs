# Teresia — Product Requirements Document (PRD)

- Versione: 0.2 — aggiornamento strategia offerte live
- Stato: Draft da validare
- Mercato iniziale: Italia
- Client: Expo / React Native
- Backend: Quarkus

## 1. Obiettivo MVP

Consentire a un utente di cercare un prodotto e individuare su una mappa i supermercati vicini che lo propongono, confrontando immediatamente i prezzi e identificando i punti vendita più convenienti. L'esperienza principale è ispirata ai navigatori che mostrano i distributori di carburante e i relativi prezzi: ricerca del prodotto, mappa geolocalizzata, prezzi sui punti vendita e ordinamento per convenienza o distanza. L'elenco e il dettaglio delle offerte sono viste di supporto alla mappa, non il punto di ingresso principale.

Il valore dell'MVP dipende dalla disponibilità di dati leciti, aggiornati e sufficientemente localizzati. La strategia di accesso alle fonti è un gate preliminare, non un dettaglio implementativo.

**Requisito architetturale del prodotto:** Teresia non deve costruire né mantenere un catalogo locale di offerte o prezzi promozionali. Le offerte vengono recuperate dalle fonti ufficiali o da provider autorizzati al momento della richiesta e mostrate con la relativa freschezza. Il database Teresia può contenere anagrafiche di retailer e punti vendita, configurazioni delle fonti, dati utente e metadati tecnici, ma non le offerte correnti.

## 2. Attori

- Visitatore: usa le funzioni di consultazione senza necessariamente creare un account.
- Utente registrato: può salvare preferiti e, nelle fasi successive, liste e avvisi.
- Amministratore operativo: monitora stato delle fonti, errori, copertura e qualità tecnica.

Autenticazione e necessità di account per le singole funzioni sono da decidere. La consultazione di base dovrebbe essere valutata come accessibile senza registrazione.

## 3. Requisiti funzionali

### FND-001 — Selezione della posizione
L'utente può:
- concedere il permesso di localizzazione;
- negarlo e inserire manualmente CAP, città o indirizzo;
- modificare la zona di ricerca;
- scegliere un raggio di ricerca, tra valori configurabili.

Il raggio predefinito e i valori disponibili sono da definire. L'app deve spiegare perché richiede la posizione e continuare a funzionare con inserimento manuale.

### FND-002 — Punti vendita vicini
Mostrare punti vendita pertinenti alla zona selezionata, con insegna, indirizzo, distanza ove calcolabile e informazioni essenziali. Distinguere chiaramente insegna, società e singolo punto vendita.

### FND-003 — Offerte attive in interrogazione live
Mostrare offerte recuperate interrogando, al momento della richiesta, le fonti ufficiali o i provider autorizzati. L'offerta deve risultare valida nel periodo e nel perimetro geografico dichiarati dalla fonte. Un'offerta può essere nazionale, regionale, relativa a una selezione di negozi o specifica di un punto vendita.

Teresia non persiste offerte, prezzi promozionali, volantini o snapshot delle risposte. Ogni risultato deve riportare fonte e istante di verifica; validità, condizioni e copertura sono mostrate quando disponibili. L'assenza di una fonte o un errore di interrogazione non deve essere presentato come assenza certa di promozioni.

### FND-004 — Ricerca prodotti
La ricerca prodotto è l'azione primaria dell'app e deve essere immediatamente disponibile dalla schermata iniziale. L'utente può cercare un prodotto generico (es. latte), una marca o una variante specifica. I suggerimenti devono aiutare a disambiguare marca, formato e tipologia senza trattare confezioni diverse come equivalenti.

### FND-011 — Mappa prezzi dei punti vendita
Dopo la ricerca, Teresia mostra una mappa centrata sulla posizione o zona scelta, con marker dei supermercati pertinenti e prezzo associato al prodotto cercato quando disponibile. La mappa deve rendere visibili i prezzi senza obbligare l'utente ad aprire ogni negozio. Se più prodotti/offerte sono disponibili nello stesso punto vendita, il marker mostra il miglior prezzo confrontabile e il dettaglio espone le alternative e le condizioni. Marker e scheda negozio devono mostrare insegna, distanza, prezzo, formato, validità/condizioni e istante di verifica, secondo disponibilità della fonte. Se il prezzo non è verificabile per un negozio, non deve essere inventato né rappresentato come zero.

### FND-013 — Distanza dalla persona e ordinamento geografico
La ricerca usa la posizione corrente solo dopo consenso esplicito. La distanza di ogni punto vendita è calcolata rispetto alla posizione autorizzata; se il GPS è negato o non disponibile, l'utente può usare una località/centro mappa manuale e l'interfaccia deve dichiarare l'origine alternativa. L'utente può ordinare per distanza o prezzo mantenendo entrambi i valori visibili. La distanza in linea d'aria deve essere distinta dalla distanza stradale; distanza su percorso e tempo di percorrenza possono essere mostrati solo tramite un provider di routing.

### FND-014 — Immagine del punto vendita
La lista risultati e la scheda del negozio mostrano una miniatura o logo dell'insegna/punto vendita quando disponibile e autorizzato. L'immagine deve provenire da una fonte con diritti verificati; in assenza di URL o autorizzazione si mostra un avatar neutro. Teresia non scarica né conserva localmente immagini non autorizzate.

### FND-012 — Confronto e ordinamento sulla mappa
L'utente può ordinare i risultati per prezzo più basso, distanza o pertinenza e applicare filtri per raggio, insegna e disponibilità del prodotto. La selezione di un marker apre una scheda sintetica del punto vendita con prezzo e condizioni; da lì si accede al dettaglio dell'offerta e alle indicazioni per raggiungere il negozio. Il confronto deve normalizzare il prezzo per kg/litro/pezzo solo quando quantità e unità sono interpretabili. Prezzi e offerte confrontati devono riferirsi a prodotti/varianti equivalenti.

Ricerca testuale per nome e, quando disponibile, marca, categoria o codice prodotto. Gestire sinonimi e varianti in modo incrementale. La ricerca viene applicata ai risultati live e/o delegata alla fonte, in base alle capacità dell'integrazione.

### FND-005 — Categorie e filtri
Filtrare per categoria, insegna/punto vendita, distanza e altri attributi solo se disponibili e attendibili.

### FND-006 — Dettaglio offerta
Mostrare almeno i dati disponibili tra:
- nome prodotto e marca;
- immagine, se utilizzabile e autorizzata;
- prezzo promozionale;
- prezzo precedente o sconto, solo se la fonte li dichiara;
- quantità/formato e unità di misura;
- prezzo unitario normalizzato, se calcolabile senza ambiguità;
- validità;
- condizioni e limiti;
- insegna e punti vendita coperti;
- fonte e ultimo aggiornamento/verifica.

Non inventare prezzo barrato, percentuale di sconto, disponibilità o condizioni. Il dettaglio deve essere ricaricabile dalla fonte; se non più disponibile, comunicarlo chiaramente.

### FND-007 — Preferiti
L'utente registrato può salvare punti vendita e, se supportato, riferimenti stabili a prodotti/offerte. Un preferito a un'offerta non deve comportare la copia o persistenza dei dati dell'offerta: al successivo accesso il riferimento viene risolto nuovamente sulla fonte. Se il riferimento non è stabile, il prodotto deve limitarsi a salvare il prodotto o la ricerca, non uno snapshot dell'offerta.

### FND-008 — Qualità e segnalazioni
Prevedere un flusso per segnalare prezzo errato, offerta scaduta o prodotto non corrispondente. Le segnalazioni devono essere tracciabili e non modificare automaticamente dati verificati senza regole. Evitare di conservare payload completi o immagini delle offerte nella segnalazione, salvo base giuridica e necessità approvate.

### FND-009 — Aggiornamento dati live
Le offerte vengono recuperate al momento della richiesta attraverso adapter per fonti autorizzate. Non è previsto un processo di importazione che alimenti un catalogo locale di offerte. Frequenza di aggiornamento, latenza e SLA effettivi dipendono dalle fonti e devono essere dichiarati senza promettere una freschezza superiore a quella disponibile alla fonte.

### FND-010 — Amministrazione fonti
In una fase operativa dedicata, amministratori autorizzati potranno vedere stato delle fonti, tempi di risposta, errori, copertura, limiti, ultimo controllo tecnico e freschezza dichiarata. Non è necessario archiviare il contenuto commerciale per monitorare il funzionamento.

## 4. Requisiti non funzionali

- NFR-001 Sicurezza: validazione input, autorizzazioni server-side, gestione sicura dei segreti.
- NFR-002 Privacy: minimizzazione dei dati personali; la posizione precisa non deve essere conservata se non necessaria.
- NFR-003 Trasparenza: provenienza, istante di verifica e freschezza effettiva dei dati esposti all'utente.
- NFR-004 Performance: parallelizzazione controllata delle fonti, timeout, circuit breaker, paginazione e limiti per provider.
- NFR-005 Affidabilità: risultati parziali espliciti; nessun fallback silenzioso a offerte persistite o stale.
- NFR-006 Accessibilità: contrasto, dimensioni testo, etichette e supporto screen reader.
- NFR-007 Osservabilità: log strutturati, metriche, health check e tracciamento delle interrogazioni senza registrare payload commerciali completi.
- NFR-008 Manutenibilità: API versionate/documentate e adapter indipendenti dai provider.
- NFR-009 Compatibilità: supporto alle versioni iOS/Android definite in fase di bootstrap tecnico.
- NFR-010 Conformità: rispetto di licenze, condizioni d'uso, diritti su volantini/immagini e normativa applicabile.

## 5. Regole di dominio iniziali

1. Un retailer/insegna può avere molti punti vendita.
2. Un'offerta è un risultato transitorio associato a una fonte e può essere applicabile a uno o più punti vendita oppure a un'area più ampia.
3. Un'offerta ha un periodo di validità dichiarato, che può essere sconosciuto o incompleto nella fonte.
4. Prodotto e offerta sono concetti distinti: lo stesso prodotto può avere più offerte.
5. Le varianti di confezione non devono essere considerate equivalenti senza una regola esplicita.
6. Il prezzo unitario è calcolato solo se quantità e unità sono interpretabili.
7. Dati non verificati devono essere identificabili e non confusi con dati confermati.
8. Il payload dell'offerta è transitorio e non viene persistito da Teresia.
9. L'istante di verifica Teresia e la data di aggiornamento dichiarata dalla fonte sono due informazioni distinte.

## 6. Criteri di accettazione MVP

- L'utente può impostare una zona senza concedere il GPS.
- La ricerca di un prodotto conduce a una mappa con i punti vendita pertinenti e i prezzi verificati disponibili.
- L'utente può confrontare i punti vendita e ordinare per prezzo e distanza; ogni risultato mostra distanza e prezzo insieme. La distanza lineare è etichettata come tale, mentre percorso e tempo sono mostrati solo con provider routing.
- La selezione di un marker mostra prezzo, formato, condizioni, validità, fonte, distanza e miniatura/logo autorizzato disponibili.
- I punti vendita restituiti rispettano il raggio scelto.
- Le offerte mostrate provengono da una richiesta live alla fonte/provider autorizzato e riportano fonte e istante di verifica.
- Le offerte scadute non appaiono tra quelle attive quando la fonte fornisce dati sufficienti per verificarne la validità.
- La ricerca e i filtri non mescolano prodotti o formati non equivalenti.
- Errori, assenza di risultati e dati non disponibili sono comunicati chiaramente e distintamente.
- Nessun prezzo o sconto viene generato per inferenza non supportata.
- Nessun payload di offerta o prezzo promozionale viene scritto nel database Teresia o in cache persistente.
- Una riapertura/refresh richiede nuovamente i dati alla fonte, rispettando rate limit e condizioni contrattuali.
- Le API sono documentate e coperte da test automatici.

## 7. Questioni aperte bloccanti

- Quali fonti di volantini/offerte consentono interrogazione live e con quali diritti di utilizzo?
- Le fonti forniscono API, feed interrogabili, endpoint partner o altri canali strutturati?
- Quali limiti di rate, latenza, autenticazione e SLA si applicano?
- Quali insegne coprire nel pilot Milano e hinterland, e con quale copertura effettiva per comune/punto vendita?
- Come rappresentare offerte nazionali rispetto a quelle di singoli negozi?
- È richiesto un account per preferiti e sincronizzazione?
- Quale provider cartografico/geocoding usare e con quali costi/limiti?
- Quali lingue e valute oltre all'italiano/euro sono previste?
- Quale politica applicare a immagini e loghi dei retailer?

## 8. Ambito geografico del pilot iniziale

Il primo pilot geografico è Milano e hinterland. La delimitazione operativa dei comuni e del raggio di ricerca sarà definita nella discovery, sulla base della copertura verificata delle fonti e dei punti vendita. Non si presume copertura uniforme dell'area né disponibilità di tutte le insegne. La matrice del pilot dovrà riportare per ogni fonte/insegna: comuni o negozi coperti, tipologia di accesso live, frequenza/aggiornamento dichiarato, latenza, limiti, validità, condizioni d'uso e lacune note.

## 9. Dipendenze e gate

Non avviare scraping, interrogazioni automatizzate o redistribuzione di contenuti prima di aver verificato condizioni d'uso, licenze, diritti e sostenibilità tecnica. La selezione delle fonti e la relativa matrice di conformità devono essere approvate prima dell'integrazione.
