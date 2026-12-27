# Teresia — Source Discovery (Pilot Milano)

- Data ricognizione: 2026-12-27
- Area: Milano e hinterland
- Stato: prima ricognizione esplorativa; nessuna fonte approvata per ingestion
- Gate: G1 — Fonti

## 1. Obiettivo

Individuare fonti di informazioni su punti vendita e offerte che possano sostenere il pilot. La presenza pubblica di pagine web o volantini non equivale a un'autorizzazione al riuso, all'estrazione automatizzata, alla memorizzazione o alla redistribuzione dei contenuti.

## 2. Candidati ufficiali individuati

| Fonte | Evidenza osservata | Potenziale utilizzo | Stato G1 |
|---|---|---|---|
| Esselunga | Pagine promozioni selezionate per negozio a Milano; promozioni con periodi, condizioni Fìdaty e note di disponibilità | Verifica copertura negozi/offerte e richiesta di accesso strutturato o partnership | Da verificare |
| Carrefour | Pagine volantino associate a singoli negozi di Milano; periodi di validità e categorie promozionali | Verifica copertura locale e possibilità di feed/licenza | Da verificare |
| Lidl | Store locator e pagine volantini; volantini correnti e futuri collegati al negozio selezionato | Verifica copertura punti vendita e disponibilità di dati riutilizzabili | Da verificare |
| MD | Pagine ufficiali dei singoli punti vendita milanesi con offerte in corso e volantini scaricabili; pagina elenco negozi | Verifica copertura per negozio e possibilità di feed/licenza | Da verificare |
| ALDI | Store locator ufficiale con punti vendita milanesi e pagina offerte settimanali; alcune offerte possono variare per negozio | Verifica quali offerte sono nazionali/locali e disponibilità di dati riutilizzabili | Da verificare |

### Riferimenti ufficiali consultati

- Esselunga, promozioni del negozio di via dei Missaglia, Milano: https://www.esselunga.it/it-it/promozioni/volantini.mis.html
- Esselunga, promozioni del negozio di Porta Nuova, Milano: https://www.esselunga.it/it-it/promozioni/volantini.pon.html
- Carrefour Market, volantino del punto vendita di via Cicognara 2, Milano: https://www.carrefour.it/volantino/supermercato-carrefour-market-milano-via-cicognara-2/3566/-volantino-supermercato-carrefour-market-milano-via-cicognara-2-3566-buone-feste-carrefour-market-57856-carrefour-market/57856
- Carrefour Market, punto vendita di via Maffucci 18, Milano: https://www.carrefour.it/volantino/supermercato-carrefour-market-milano-via-maffucci-18/2994
- Lidl, pagina ufficiale volantini: https://www.lidl.it/c/volantino-lidl/s10018048
- Lidl, punto vendita di via Medici del Vascello 27, Milano: https://www.lidl.it/s/it-IT/ricerca-negozio/milano-mi/via-medici-del-vascello-27/
- MD, elenco punti vendita di Milano: https://www.mdspa.it/punti-vendita/lombardia/mi-milano/
- MD, punto vendita di via Rubens 8, Milano: https://www.mdspa.it/punti-vendita/Lombardia/MI-Milano/151-Milano/
- ALDI, punto vendita di via Valtellina 29, Milano: https://www.aldi.it/punti-vendita-e-orari-di-apertura/l/Milano/Via-Valtellina-29/H355
- ALDI, offerte settimanali: https://www.aldi.it/offerte-settimanali/offerte-di-questa-settimana

## 3. Piste secondarie

- QPoint FLYER di Qberg si presenta come servizio commerciale di monitoraggio volantini e promozioni per GDO/GDS. Da contattare per verificare copertura, licenza, granularità, formati di consegna, SLA e costi: https://www.qberg.com/soluzioni/monitoraggio-volantini/
- Siti aggregatori di volantini possono aiutare a scoprire insegne e territori, ma non sono considerati fonti autorizzate né dataset riutilizzabili in assenza di accordo e verifica dei diritti.

## 4. Osservazioni e vincoli

1. Le pagine ufficiali confermano la presenza di offerte digitali e contenuti localizzati per alcuni punti vendita milanesi.
2. La granularità varia: alcune promozioni sono legate al negozio, altre possono essere nazionali o territoriali.
3. Per Esselunga sono esplicitate condizioni riservate ai titolari di carta e disponibilità fino a esaurimento scorte; Teresia dovrà mostrare queste condizioni quando applicabili.
4. Le date e i contenuti dei volantini cambiano frequentemente: serve una strategia di aggiornamento e verifica della scadenza.
5. Le pagine pubbliche non costituiscono prova di licenza per scraping, estrazione sistematica, copia di immagini/testi o redistribuzione in Teresia.

## 5. Checklist G1 per ogni fonte

- [ ] Identità della controparte e titolare dei contenuti verificati.
- [ ] Condizioni d'uso e licenza per acquisizione, trasformazione, conservazione e redistribuzione verificate.
- [ ] Disponibilità di API, feed, export o accordo commerciale verificata.
- [ ] Copertura per comune e punto vendita nell'area Milano/hinterland misurata.
- [ ] Campi disponibili documentati: prodotto, marca, formato, prezzo, prezzo unitario, validità, condizioni, negozio.
- [ ] Frequenza aggiornamento, latenza e gestione rettifiche/scadenze definite.
- [ ] Diritti su immagini, loghi e creatività promozionali chiariti.
- [ ] Costi, limiti tecnici, SLA e contatto operativo registrati.
- [ ] Fonte approvata formalmente prima di ogni ingestion.

## 6. Prossimi passi

1. Contattare Esselunga, Carrefour e Lidl tramite i canali ufficiali per chiedere disponibilità di feed/API o condizioni di partnership.
2. Contattare Qberg per una valutazione commerciale comparativa, senza assumere che il servizio consenta la redistribuzione consumer.
3. Estendere la mappatura alle insegne rilevanti per Milano e hinterland (ad esempio Coop Lombardia, Conad, Eurospin, Pam e Tigros), verificando una per una le fonti ufficiali.
4. Definire un perimetro iniziale di comuni e punti vendita solo dopo aver misurato copertura e diritti.
5. Non avviare crawler, scraping o ingestion automatizzata finché il gate G1 non è superato.

## 7. Esito della ricognizione

Esistono almeno cinque fonti ufficiali con contenuti promozionali o pagine di offerta localizzate consultabili per Milano (Esselunga, Carrefour, Lidl, MD e ALDI). La fattibilità di riuso dei dati rimane **non verificata**. G1 resta aperto e bloccante.
