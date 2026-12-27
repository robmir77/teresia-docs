# Teresia — Product Vision

## 1. Visione

Teresia aiuta le persone a risparmiare sulla spesa quotidiana mostrando le offerte dei supermercati vicini, in modo semplice, affidabile e geograficamente rilevante.

Il prodotto nasce dall'idea di Teresa. Il nome Teresia ne raccoglie l'identità e diventa il brand del servizio.

**Promessa:** trovare più facilmente le offerte utili vicino a casa, senza dover consultare manualmente tanti volantini.

## 2. Problema

Le promozioni sono distribuite tra volantini, siti e app di catene diverse. Per capire dove conviene acquistare, una persona deve:
- cercare le offerte su più fonti;
- verificare quali punti vendita siano raggiungibili;
- controllare prezzo, formato e periodo di validità;
- confrontare informazioni presentate in modi differenti.

Teresia vuole ridurre questo lavoro, aggregando e organizzando le informazioni.

## 3. Utenti e contesto

### Utente principale
Persona che fa la spesa per sé o per la famiglia e vuole:
- scoprire le offerte disponibili nella propria zona;
- cercare un prodotto o una categoria;
- capire in quale supermercato si trova l'offerta;
- verificare prezzo, formato e validità prima di recarsi in negozio.

### Contesto iniziale
- Mercato iniziale: Italia.
- Piattaforma: app mobile iOS e Android tramite Expo / React Native.
- Localizzazione: ricerca per posizione, con possibilità di usare una località o un CAP inseriti manualmente.

## 4. Proposta di valore e differenziazione

- Ricerca locale prima di tutto: le offerte devono essere pertinenti ai punti vendita raggiungibili.
- Informazioni leggibili e confrontabili: prezzo, quantità, prezzo unitario quando disponibile, validità e fonte.
- Trasparenza: data di aggiornamento e provenienza dei dati devono essere visibili.
- Evoluzione graduale: partire dalle offerte e costruire una base dati che consenta in seguito il confronto più ampio dei prezzi.

## 5. Ambito per fasi

### MVP — Offerte vicino a me
1. Selezione della zona tramite GPS oppure località/CAP.
2. Elenco dei supermercati e punti vendita nell'area.
3. Consultazione delle offerte attive.
4. Ricerca per nome prodotto e categoria.
5. Scheda offerta con prezzo, formato, validità, insegna/punto vendita e fonte.
6. Filtri per distanza, categoria, supermercato e periodo, dove i dati lo consentono.
7. Preferiti per offerte e punti vendita.
8. Gestione degli stati vuoti, caricamento, errori e permessi di localizzazione.

### Evoluzione — Comparatore
- Confronto dello stesso prodotto tra più insegne e punti vendita.
- Normalizzazione di confezioni, unità di misura e prezzo al kg/litro/pezzo.
- Liste della spesa e stima del totale per negozio.
- Avvisi su variazioni di prezzo e nuove offerte.
- Storico dei prezzi, solo quando la copertura e la qualità dei dati sono sufficienti.

## 6. Fuori ambito iniziale

- E-commerce e pagamento della spesa.
- Gestione di consegne e corrieri.
- Programmi fedeltà e integrazione di account dei supermercati.
- Garanzia che ogni prezzo pubblicizzato sia disponibile in ogni singolo punto vendita.
- Comparazione universale di tutti i prodotti e di tutti i supermercati sin dal primo rilascio.

## 7. Principi di fiducia e qualità

Ogni informazione commerciale deve, quando disponibile, conservare:
- fonte originale;
- data/ora di acquisizione;
- periodo di validità dichiarato;
- ambito geografico o punti vendita applicabili;
- eventuali condizioni, limiti o note;
- stato di verifica e data dell'ultima conferma.

Un'offerta scaduta o non più verificabile non deve essere presentata come sicuramente attiva.

## 8. Modello di sostenibilità — da definire

Possibili modelli futuri: affiliazione, partnership con retailer, promozioni sponsorizzate chiaramente etichettate o servizi premium. Nessun modello commerciale viene assunto come requisito dell'MVP.

## 9. Metriche di successo da definire

- copertura geografica dei punti vendita;
- numero e freschezza delle offerte utilizzabili;
- percentuale di offerte con prezzo, formato e validità completi;
- successo delle ricerche;
- utenti che salvano o consultano offerte;
- segnalazioni di offerte non valide;
- tempo necessario per trovare un'offerta pertinente.

Target numerici da stabilire dopo aver validato disponibilità e qualità delle fonti dati.
