# Teresia — Product Requirements Document (PRD)

- Versione: 0.1 — baseline iniziale
- Stato: Draft da validare
- Mercato iniziale: Italia
- Client: Expo / React Native
- Backend: Quarkus

## 1. Obiettivo MVP

Consentire a un utente di scegliere una zona, trovare supermercati vicini e consultare le offerte associate ai relativi punti vendita, potendo cercare prodotti e filtrare i risultati.

Il valore dell'MVP dipende dalla disponibilità di dati leciti, aggiornati e sufficientemente localizzati. La strategia di acquisizione dati è un gate preliminare, non un dettaglio implementativo.

## 2. Attori

- Visitatore: usa le funzioni di consultazione senza necessariamente creare un account.
- Utente registrato: può salvare preferiti e, nelle fasi successive, liste e avvisi.
- Amministratore operativo: monitora fonti, importazioni, anomalie e qualità dei dati.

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

### FND-003 — Offerte attive
Mostrare offerte valide nel periodo e nel perimetro geografico dichiarati dalla fonte. Un'offerta può essere nazionale, regionale, relativa a una selezione di negozi o specifica di un punto vendita.

### FND-004 — Ricerca prodotti
Ricerca testuale per nome e, quando disponibile, marca, categoria o codice prodotto. Gestire sinonimi e varianti in modo incrementale.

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
- fonte e ultimo aggiornamento.

Non inventare prezzo barrato, percentuale di sconto, disponibilità o condizioni.

### FND-007 — Preferiti
L'utente registrato può salvare offerte e punti vendita. Il comportamento per offerte scadute è da definire.

### FND-008 — Qualità e segnalazioni
Prevedere un flusso per segnalare prezzo errato, offerta scaduta o prodotto non corrispondente. Le segnalazioni devono essere tracciabili e non modificare automaticamente dati verificati senza regole.

### FND-009 — Aggiornamento dati
Le offerte devono essere importate/aggiornate attraverso processi tracciabili, idempotenti e monitorabili. Frequenza e SLA dipendono dagli accordi e dalle fonti disponibili.

### FND-010 — Amministrazione fonti
In una fase operativa dedicata, amministratori autorizzati potranno vedere stato delle fonti, esiti importazione, errori, duplicati e freschezza dei dati.

## 4. Requisiti non funzionali

- NFR-001 Sicurezza: validazione input, autorizzazioni server-side, gestione sicura dei segreti.
- NFR-002 Privacy: minimizzazione dei dati personali; la posizione precisa non deve essere conservata se non necessaria.
- NFR-003 Trasparenza: provenienza e freschezza dei dati esposte all'utente.
- NFR-004 Performance: paginazione, filtri lato server e indici per ricerca geografica e testuale.
- NFR-005 Affidabilità: importazioni idempotenti, retry controllati e gestione dei dati parziali.
- NFR-006 Accessibilità: contrasto, dimensioni testo, etichette e supporto screen reader.
- NFR-007 Osservabilità: log strutturati, metriche, health check e tracciamento delle importazioni.
- NFR-008 Manutenibilità: API versionate/documentate e contratti condivisi.
- NFR-009 Compatibilità: supporto alle versioni iOS/Android definite in fase di bootstrap tecnico.
- NFR-010 Conformità: rispetto di licenze, condizioni d'uso, diritti su volantini/immagini e normativa applicabile.

## 5. Regole di dominio iniziali

1. Un retailer/insegna può avere molti punti vendita.
2. Un'offerta è associata a una fonte e può essere applicabile a uno o più punti vendita oppure a un'area più ampia.
3. Un'offerta ha un periodo di validità dichiarato, che può essere sconosciuto o incompleto nella fonte.
4. Prodotto e offerta sono entità distinte: lo stesso prodotto può avere più offerte.
5. Le varianti di confezione non devono essere considerate equivalenti senza una regola esplicita.
6. Il prezzo unitario è calcolato solo se quantità e unità sono interpretabili.
7. Dati non verificati devono essere identificabili e non confusi con dati confermati.

## 6. Criteri di accettazione MVP

- L'utente può impostare una zona senza concedere il GPS.
- I punti vendita restituiti rispettano il raggio scelto.
- Le offerte mostrate riportano fonte e validità quando disponibili.
- Le offerte scadute non appaiono tra quelle attive.
- La ricerca e i filtri non mescolano prodotti o formati non equivalenti.
- Errori, assenza di risultati e dati non disponibili sono comunicati chiaramente.
- Nessun prezzo o sconto viene generato per inferenza non supportata.
- Le API sono documentate e coperte da test automatici.
- Le operazioni di importazione sono tracciabili e ripetibili senza duplicare i record.

## 7. Questioni aperte bloccanti

- Quali fonti di volantini/offerte sono disponibili e con quali diritti di utilizzo?
- Le fonti forniscono dati strutturati, feed, API, PDF o pagine web?
- Quali insegne coprire nel pilot Milano e hinterland, e con quale copertura effettiva per comune/punto vendita?
- Come rappresentare offerte nazionali rispetto a quelle di singoli negozi?
- È richiesto un account per preferiti e sincronizzazione?
- Quale provider cartografico/geocoding usare e con quali costi/limiti?
- Quali lingue e valute oltre all'italiano/euro sono previste?
- Quale politica applicare a immagini e loghi dei retailer?

## 8. Ambito geografico del pilot iniziale

Il primo pilot geografico è Milano e hinterland. La delimitazione operativa dei comuni e del raggio di ricerca sarà definita nella discovery, sulla base della copertura verificata delle fonti e dei punti vendita. Non si presume copertura uniforme dell'area né disponibilità di tutte le insegne. La matrice del pilot dovrà riportare per ogni fonte/insegna: comuni o negozi coperti, tipologia di dato, frequenza di aggiornamento, validità, condizioni d'uso e lacune note.

## 9. Dipendenze e gate

Non avviare un sistema di scraping o redistribuzione di contenuti prima di aver verificato condizioni d'uso, licenze, diritti e sostenibilità tecnica. La selezione delle fonti e la relativa matrice di conformità devono essere approvate prima del caricamento su larga scala.
