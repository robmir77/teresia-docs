# Teresia — UX Flows MVP

- Versione: 0.1
- Stato: baseline funzionale da validare con prototipo
- Piattaforma: Expo / React Native
- Pilot: Milano e hinterland

## Principio

La mappa prezzi è la schermata principale. L'utente parte dalla ricerca di un prodotto, non dalla consultazione di volantini o da un elenco di supermercati. Ogni prezzo mostrato deve provenire da una risposta live di una fonte autorizzata; nessun risultato commerciale viene conservato come snapshot.

## Flusso primario — ricerca e confronto su mappa

1. **Apertura** — mostrare campo di ricerca prominente, posizione corrente (se autorizzata) o località manuale e mappa. Non richiedere il GPS prima che l'utente avvii una ricerca geografica.
2. **Ricerca** — l'utente inserisce un prodotto generico, marca o variante. Suggerimenti e disambiguazione consentono di scegliere formato, quantità e variante; non fondere prodotti non equivalenti.
3. **Area** — usare la posizione autorizzata oppure una località inserita manualmente. Applicare raggio selezionabile e mostrare chiaramente l'area coperta.
4. **Interrogazione live** — il client invia query e area al backend. Il backend interroga in parallelo solo adapter autorizzati e restituisce risultati normalizzati transitori.
5. **Mappa** — mostrare marker dei punti vendita con prezzo confrontabile. Calcolare la distanza rispetto alla posizione GPS autorizzata; se il GPS non è disponibile, usare il centro dell'area selezionata e dichiararlo chiaramente. Evidenziare il miglior prezzo verificato, senza suggerire che sia il più conveniente in assoluto se le fonti o la copertura sono parziali.
6. **Confronto** — ordinare per prezzo unitario comparabile, prezzo confezione o distanza. La lista sincronizzata mostra prezzo, distanza e miniatura del punto vendita; il logo/immagine è caricato solo da URL autorizzati, con fallback grafico se assente. Rendere esplicito il criterio attivo. Filtrare per insegna e raggio.
7. **Scheda negozio** — selezionando un marker, mostrare insegna, indirizzo, distanza, prezzo, prodotto/formato, condizioni, validità, fonte e ora di verifica.
8. **Dettaglio** — mostrare tutte le informazioni disponibili e un collegamento alla fonte originale, se consentito.
9. **Navigazione** — aprire l'app cartografica scelta dall'utente o le indicazioni stradali disponibili sul dispositivo.
10. **Aggiornamento** — un refresh esplicito ripete la richiesta al backend e alle fonti. Nessun fallback silenzioso a risultati precedenti.

## Stati UX obbligatori

- Posizione non concessa: richiesta di città/CAP/indirizzo o scelta manuale sulla mappa.
- Ricerca in corso: indicatore di caricamento e feedback che le fonti vengono interrogate.
- Risultati completi: mostrare numero di fonti consultate e ora di verifica.
- Risultati parziali: indicare quali fonti non hanno risposto e non dichiarare copertura completa.
- Nessun prezzo verificabile: distinguere tra prodotto non trovato, nessun risultato nell'area e fonte indisponibile.
- Errore di rete: consentire retry; non mostrare offerte memorizzate localmente.
- Prodotto ambiguo: chiedere di scegliere marca/formato/variante.
- Prezzi non comparabili: non ordinarli come equivalenti; mostrare il motivo.
- Offerta condizionata: esporre in modo visibile carta fedeltà, coupon, quantità minima, limiti e negozi inclusi/esclusi.
- Fonte non aggiornata o validità incerta: indicare l'incertezza e non presentare il dato come confermato.

## Gerarchia della schermata mappa

1. Ricerca prodotto.
2. Posizione/area e controllo raggio.
3. Mappa con marker prezzo.
4. Ordinamento: prezzo / prezzo unitario / distanza.
5. Filtri: insegna, raggio, condizioni promozionali.
6. Scheda sintetica del negozio selezionato.
7. Accesso a dettaglio e navigazione.

La lista risultati è una vista alternativa sincronizzata con la mappa, non la schermata iniziale. Ogni riga presenta miniatura/logo del supermercato, insegna, indirizzo, distanza e prezzo; se l'immagine manca o non è autorizzata si usa un avatar neutro con iniziale.

## Regole di presentazione dei prezzi

- Specificare sempre la confezione (es. 1 L, 500 g, 6 pezzi).
- Mostrare il prezzo unitario normalizzato solo se quantità e unità sono interpretabili.
- Separare prezzo standard, prezzo promozionale e prezzo riservato ai titolari di carta/coupon.
- Il prezzo più basso va evidenziato solo tra prodotti equivalenti e condizioni confrontabili.
- Mostrare la distanza lineare come tale quando calcolata dalle coordinate (Haversine); non chiamarla distanza stradale. Mostrare distanza su percorso e tempo di percorrenza solo se calcolati da un provider routing disponibile; non stimarli arbitrariamente.
- Visualizzare fonte e timestamp di verifica; distinguere il timestamp Teresia dalla validità/aggiornamento dichiarati dalla fonte.

## Ambito non incluso nel primo flusso

Liste della spesa multi-prodotto, ottimizzazione del carrello su più supermercati, storico prezzi, alert automatici e acquisto online. Potranno essere valutati dopo la validazione del flusso prodotto singolo.
