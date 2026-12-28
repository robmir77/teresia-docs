# Piano richieste autorizzazioni retailer — Teresia

- **Ultimo aggiornamento:** 28 dicembre 2026
- **Stato del prodotto:** prototipo privato, installato sullo smartphone del proprietario; non pubblicato su App Store o Google Play.
- **Area iniziale:** Milano e hinterland.
- **Repository:** `teresia-docs`, branch `main`.

## 1. Obiettivo

Ottenere dai retailer un canale ufficiale e un'autorizzazione chiara per utilizzare in Teresia dati di catalogo, prezzi e promozioni. Teresia svilupperà il proprio motore di ricerca, normalizzazione, matching, confronto e visualizzazione geografica; non vuole dipendere da un aggregatore esterno come motore di ricerca.

Questa attività serve a:
1. ottenere accesso tecnico consentito (API, feed, sandbox o altro canale concordato);
2. definire quali dati possono essere acquisiti e mostrati;
3. distinguere prezzo di singolo negozio, prezzo di zona e prezzo online;
4. concordare frequenza, aggiornamento, attribuzione, caching e conservazione;
5. chiarire separatamente i diritti su immagini, loghi e marchi;
6. ottenere condizioni per l'attuale test privato e, separatamente, per un eventuale pilot e una futura pubblicazione.

## 2. Perimetro attuale: prototipo privato

Teresia non è pubblicata e viene utilizzata privatamente dal proprietario. Questo riduce l'esposizione e consente di concentrare le prime interlocuzioni su documentazione, sandbox e test tecnici limitati.

Attenzione: il backend di Validation è ospitato su Render e il database su Neon. Il fatto che l'app mobile sia installata su un solo telefono non significa che le chiamate server-side siano locali o offline.

Per lo sviluppo immediato:
- utilizzare fixture sintetiche chiaramente marcate `SYNTHETIC`;
- utilizzare open data nei limiti della relativa licenza e con attribuzione;
- consentire inserimenti manuali singoli per verificare UX e calcoli, marcati `USER_ENTERED`;
- utilizzare sandbox/API di test solo quando il titolare ne consente l'accesso e l'uso;
- non avviare scraping, crawling sistematico, bypass di protezioni o raccolta/redistribuzione di contenuti senza un perimetro di accesso e uso verificato.

La mancata pubblicazione non equivale automaticamente a una licenza sui dati, né rende irrilevanti condizioni contrattuali, diritti sulle banche dati, copyright, privacy o misure tecniche.

## 3. Principi del gate fonti

Il gate è selettivo per **fonte, soggetto, categoria dati, finalità, ambiente e canale**. Default: deny.

Stati:
- `DISCOVERY`: ricerca del referente e lettura della documentazione pubblica.
- `REQUESTED`: richiesta inviata, in attesa di risposta.
- `UNDER_REVIEW`: chiarimenti o negoziazione in corso.
- `SANDBOX_ALLOWED`: sandbox ufficiale consentita, limitata al perimetro documentato.
- `PRIVATE_TEST_ALLOWED`: test privato consentito esplicitamente, con limiti documentati.
- `AUTHORIZED_LIMITED`: autorizzazione scritta per un sottoinsieme di dati/finalità/canali.
- `AUTHORIZED`: autorizzazione verificata per il perimetro registrato.
- `REJECTED`, `SUSPENDED`, `EXPIRED`: fonte bloccata.

Solo `SANDBOX_ALLOWED`, `PRIVATE_TEST_ALLOWED`, `AUTHORIZED_LIMITED` e `AUTHORIZED` possono abilitare l'uso previsto, e solo entro i limiti documentati. Una sandbox non autorizza automaticamente un pilot commerciale o la pubblicazione. Il silenzio non costituisce consenso.

L'autorizzazione di un intermediario non sostituisce i diritti del retailer o del titolare dei contenuti. La presenza di un endpoint o di una chiave API non è prova sufficiente di diritti downstream.

## 4. Lista retailer e priorità

| Retailer | Copertura tecnica AZ Labs Free già verificata | Stato Teresia | Priorità | Destinatario da individuare |
|---|---|---|---|---|
| Esselunga | Inclusa | Non autorizzata; consenso scritto necessario per usi dei contenuti rilevanti | P1 | Partnership/sponsorizzazioni via canale ufficiale; chiedere inoltro a Digital/Data Partnerships e Legal |
| Lidl Italia | Inclusa | Diritti downstream non verificati | P1 | Direzione Generale tramite centralino; chiedere inoltro a Digital/Data Partnerships e Legal (non usare l'ufficio stampa come destinatario primario) |
| ALDI Italia | Inclusa | Diritti downstream non verificati | P1 | Sede societaria/PEC per instradamento formale; ufficio stampa solo come canale di smistamento se necessario |
| Carrefour Italia | Esclusa | Da contattare direttamente | P1 | Digital/e-commerce o partnership |
| Conad | Esclusa | Da individuare la cooperativa/centrale competente per l'area | P1 | Centrale/cooperativa territoriale e relativo Legal |
| Iperal | Esclusa | Da contattare direttamente | P2 | Digital, marketing o direzione commerciale |
| Coop | Esclusa | Da individuare il soggetto titolare per l'area | P2 | Cooperativa/centrale competente |

La copertura AZ Labs è una semplice informazione tecnica e non conferisce diritti. Nessuna ricerca prodotto è stata eseguita tramite AZ Labs e nessun adapter prezzi è attivo.

## 5. Cosa chiedere

Richiedere un riscontro separato per ciascuna categoria:

### Dati prodotto
- nome, marca, variante, formato, GTIN/EAN;
- immagini prodotto e relative condizioni di utilizzo;
- frequenza di aggiornamento e identificativi stabili.

### Prezzi e promozioni
- prezzo ordinario e promozionale;
- prezzo unitario e unità di misura;
- condizioni, tessera fedeltà, coupon, limiti quantità;
- validità temporale;
- disponibilità, se fornita e attendibile.

### Localizzazione e canale
- prezzo riferito a singola filiale;
- prezzo valido per area/CAP;
- prezzo e-commerce/consegna;
- copertura territoriale e regole per filiale;
- come rappresentare correttamente prezzi non riferibili a un singolo negozio.

### Diritti e condizioni
- accesso API/feed e licenza d'uso;
- visualizzazione in app consumer di terzi;
- uso commerciale e futura pubblicazione;
- trasformazione/normalizzazione e matching;
- attribuzione e link alla fonte;
- caching, retention, cancellazione e frequenza;
- immagini, loghi e marchi (permesso distinto);
- costi, quote, SLA, supporto e sicurezza;
- durata, recesso, revoca e gestione delle correzioni;
- eventuali DPA e ruoli privacy, se si trattano dati personali.

Non chiedere dati personali degli acquirenti: non sono necessari al confronto prezzi di Fase 1.

## 6. Piano operativo e follow-up

| Passo | Attività | Output |
|---|---|---|
| 1 | Identificare ragione sociale e referente corretto | Scheda retailer |
| 2 | Preparare presentazione breve e mockup non pubblici | Allegato progetto |
| 3 | Inviare e-mail personalizzata | Data invio e destinatario registrati |
| 4 | Primo follow-up dopo 7 giorni lavorativi | Promemoria e risposta |
| 5 | Secondo follow-up dopo ulteriori 7 giorni lavorativi | Escalation gentile |
| 6 | A 30 giorni senza riscontro, archiviare come non risposto | Stato `NO_RESPONSE`, senza considerarlo rifiuto o consenso |
| 7 | Valutare proposta tecnica/contrattuale | Matrice diritti e vincoli |
| 8 | Verificare documenti e approvazioni | Evidenza archiviata in luogo riservato |
| 9 | Implementare adapter isolato e test limitato | Test tecnico con provenance |
| 10 | Attivare il perimetro approvato | Gate selettivo abilitato |

Non inviare solleciti automatici senza revisione. Ogni contatto deve essere personalizzato e tracciato.

## 7. Registro contatti

Aggiornare questa tabella dopo ogni attività. Non inserire dati personali non necessari o credenziali.

| Retailer | Referente/ufficio | Canale ufficiale | Data primo invio | Follow-up 1 | Follow-up 2 | Stato | Note / evidenza |
|---|---|---|---|---|---|---|---|
| Esselunga | Partnership / sponsorizzazioni; chiedere inoltro a Digital/Data Partnerships e Legal | Modulo ufficiale partnership: https://www.esselunga.it/it-it/area-stampa/cartella-stampa.html (non ufficio stampa per questa richiesta) | — | — | — | DISCOVERY | Pagina ufficiale indirizza le partnership a un modulo dedicato; sede: Via Giambologna 1, Limito di Pioltello; tel. 02 92931 |
| Lidl Italia | Direzione Generale; chiedere referente Digital/Data Partnerships e Legal | Via Augusto Ruffo 36, 37040 Arcole (VR); centralino 045 6135111; PEC societaria lidl_italia@legalmail.it | — | — | — | DISCOVERY | Pagina ufficiale indirizzi; stampa@lidl.it è ufficio comunicazione e non destinatario primario |
| ALDI Italia | Sede societaria; chiedere referente Digital/Data Partnerships e Legal | PEC ufficiale aldi.srl@pec.it; sede Via Cassa di Risparmio 18, 39100 Bolzano; ufficio.stampa@aldi.it / 02 624119.11 solo per chiedere il corretto instradamento | — | — | — | DISCOVERY | I canali pubblici individuati non dichiarano un contatto data partnership diretto |
| Carrefour Italia | Da identificare | Da verificare | — | — | — | DISCOVERY | — |
| Conad | Da identificare | Da verificare | — | — | — | DISCOVERY | Individuare cooperativa competente |
| Iperal | Da identificare | Da verificare | — | — | — | DISCOVERY | — |
| Coop | Da identificare | Da verificare | — | — | — | DISCOVERY | Individuare cooperativa competente |

## 8. Registro autorizzazioni

Per ogni fonte autorizzata registrare:
- ragione sociale e soggetto che concede i diritti;
- documento/contratto e versione dei termini;
- prova che il concedente possa autorizzare l'uso;
- categorie dati e finalità autorizzate;
- ambiente: sandbox, test privato, pilot o pubblicazione;
- canale: negozio, zona, e-commerce;
- territorio, granularità geografica e retailer/filiali incluse;
- metodo accesso, endpoint/feed e quote;
- attribuzione richiesta;
- caching, retention, cancellazione;
- diritti su immagini/loghi;
- decorrenza, scadenza, rinnovo e revoca;
- responsabile revisione e data ultima verifica.

Conservare il contratto o la corrispondenza integrale in archivio privato ad accesso limitato. Nel repository documentare solo identificativo, stato, sintesi e riferimento non pubblico.

## 9. Template e-mail

**Oggetto:** Richiesta informazioni per accesso autorizzato a dati prodotto, prezzi e promozioni — progetto Teresia

Gentili [Team/Referente],

stiamo sviluppando **Teresia**, un progetto software italiano per la ricerca di prodotti e il confronto di prezzi e promozioni dei punti vendita. In questa fase Teresia è un prototipo in sviluppo, installato privatamente su un dispositivo di test e non pubblicato sugli store.

Vorremmo conoscere le modalità con cui [Società/Retailer] consente a progetti terzi di accedere in modo autorizzato ai dati commerciali, tramite API, feed, sandbox o altro canale ufficiale.

In particolare, saremmo interessati a verificare la disponibilità e le condizioni d'uso di:
- anagrafica prodotto e identificativi GTIN/EAN;
- prezzi ordinari e promozionali, prezzi unitari e condizioni;
- validità temporale e, se disponibile, disponibilità;
- associazione del prezzo a filiale, area geografica o canale online;
- eventuali immagini e materiali del brand, solo se concessi separatamente.

Nella fase attuale vorremmo effettuare esclusivamente verifiche tecniche private e limitate, nel rispetto delle vostre condizioni. Un eventuale pilot con terzi o una futura pubblicazione sarebbe sottoposto a una distinta verifica e agli accordi necessari.

Potreste indicarci:
1. il referente per API, data partnership o collaborazioni digitali;
2. la disponibilità di documentazione, sandbox o feed di prova;
3. quali dati e finalità sono consentiti in test privato, pilot e futura app pubblica;
4. i limiti di frequenza, aggiornamento, caching, conservazione e attribuzione;
5. la granularità geografica dei prezzi e la distinzione tra prezzo online e prezzo in negozio;
6. le condizioni economiche, tecniche e contrattuali, inclusi eventuali diritti su immagini e marchi.

Siamo lieti di inviare una breve presentazione e i flussi del prototipo. Prima di effettuare raccolte automatizzate o mostrare i vostri dati, desideriamo concordare il perimetro consentito.

Grazie per l'attenzione.

Cordiali saluti,

[Nome e Cognome]  
Teresia — progetto in fase di sviluppo  
[E-mail]  
[Telefono, facoltativo]

## 10. Criteri per procedere

- Una risposta generica o il semplice invio di documentazione non equivale a concessione dei diritti.
- Le autorizzazioni devono coprire espressamente la finalità e il canale d'uso.
- Prezzi online o di zona non devono essere presentati come prezzi verificati di una filiale.
- Immagini e loghi richiedono verifica separata.
- La revoca o la scadenza deve disattivare il connettore.
- Il gate per pilot e pubblicazione rimane distinto da quello per test privato.
- Nessun upgrade a piani a pagamento o acquisto di servizi senza approvazione esplicita.

## 11. Avanzamento

- [x] Definito il perimetro di prototipo privato.
- [x] Definiti gli stati del gate e il principio deny-by-default.
- [x] Preparata la lista iniziale di retailer.
- [x] Preparato il template e-mail.
- [ ] Identificati i referenti ufficiali per tutte le insegne.
- [ ] Inviate le prime richieste.
- [ ] Ricevute e valutate le prime risposte.
- [ ] Ottenuta almeno un'autorizzazione per test privato.
- [ ] Implementato il gate runtime selettivo e verificato con test.
- [ ] Attivato il primo connettore autorizzato.


## 12. Prima ricognizione dei canali ufficiali — 28/12/2026

La ricognizione identifica canali ufficiali utilizzabili per chiedere l'instradamento della richiesta. **Non equivale a conferma che il destinatario sia il titolare competente né a un'autorizzazione.**

### Esselunga
- Pagina ufficiale area stampa: https://www.esselunga.it/it-it/area-stampa/cartella-stampa.html
- La pagina distingue esplicitamente le richieste di partnership/sponsorizzazioni (modulo dedicato) dalle richieste stampa; non usare `ufficiostampa@esselunga.it` per questa richiesta.
- Dati societari ufficiali: https://www.esselunga.it/it-it/corporate-e-legal/dati-societari.html
- Sede amministrativa: Via Giambologna 1, 20096 Limito di Pioltello (MI); centralino 02 92931.
- Azione: utilizzare il modulo partnership per chiedere il referente corretto per una partnership dati/API, precisando che non si tratta di sponsorizzazione.

### Lidl Italia
- Indirizzi ufficiali: https://www.lidl.it/c/i-nostri-indirizzi/s10018359
- Direzione Generale: Via Augusto Ruffo 36, 37040 Arcole (VR); centralino 045 6135111.
- PEC societaria riportata nelle note legali: `lidl_italia@legalmail.it`; note legali: https://www.lidl.it/c/informazioni-legali/s10018358
- `stampa@lidl.it` è il contatto Ufficio Comunicazione: non è il destinatario primario per autorizzazioni dati. Può essere usato solo per chiedere l'instradamento se non esiste un canale business accessibile.
- Azione: telefonare al centralino e chiedere la funzione Digital/Data Partnerships o Legal; inviare successivamente la richiesta all'indirizzo indicato dal referente. PEC solo se necessario per formalizzare la richiesta, non presumere che sia la casella operativa del team.

### ALDI Italia
- Dati societari ufficiali: https://www.aldi.it/azienda/chi-siamo
- ALDI S.r.l., sede legale Via Cassa di Risparmio 18, 39100 Bolzano; PEC societaria `aldi.srl@pec.it`.
- Ufficio stampa: https://www.aldi.it/azienda/ufficio-stampa — `ufficio.stampa@aldi.it`, tel. 02 624119.11.
- Il sito non pubblica un contatto diretto per data partnership/API. `compliance@aldi.it` è indicato per temi di compliance/segnalazioni e non va usato come canale commerciale ordinario.
- Azione: chiedere all'ufficio stampa il corretto recapito Digital/Commercial Partnerships, oppure usare la PEC societaria per una richiesta di instradamento formale.

### Stato e prossime azioni
- I tre retailer restano `DISCOVERY`; nessuna richiesta è stata inviata.
- Nessun indirizzo di ufficio stampa è stato presentato come autorizzazione o come titolare dei dati.
- Preparare una presentazione di una pagina e tre messaggi personalizzati, quindi contattare i canali di instradamento sopra descritti.
- Registrare data, destinatario effettivo e protocollo solo dopo un invio reale.
