# Teresia — Visual Identity & Design System

## Direzione di marca

- Personalità: fresca, giocosa, accessibile, affidabile.
- Principio UX: ricerca prodotto e confronto geografico restano al centro.
- Simbolo approvato: carrello della spesa integrato con pin geografico.
- Wordmark: Teresia. Slogan: “Trova. Confronta. Risparmia.”
- Non sostituire il concept con simboli generici di supermercato o mappe.

## Palette

| Token | Valore | Uso |
|---|---|---|
| Navy | #12345A | Brand, titoli, navigazione e testi primari |
| Navy deep | #0B2948 | Enfasi e superfici brand scure |
| Green | #18A96B | Azioni primarie, selezioni, distanza e stati positivi |
| Green dark | #147A52 | Testo su superfici verdi chiare |
| Green soft | #E8F7EF | Chip, badge e superfici secondarie |
| Orange | #FF8A00 | Accento e prezzo selezionato |
| Orange soft | #FFF3E5 | Avvisi informativi non critici |
| Background | #F7F9FC | Sfondo principale |
| Surface | #FFFFFF | Schede e campi |
| Surface soft | #F0F5F8 | Controlli secondari |
| Text | #19324B | Testo principale |
| Text secondary | #526579 | Testo secondario |
| Muted | #718196 | Metadati |
| Border | #E2EAF0 | Separazioni e contorni |

Non usare arancione o verde chiaro per testo piccolo su bianco. Verificare WCAG 2.2 AA.

## Tipografia

- Font di sistema nativo.
- Titoli pagina 24–26 pt, peso 800/900.
- Titoli sezione 16–18 pt, peso 700/800.
- Corpo 14–16 pt, peso 400/500.
- Etichette operative almeno 11–12 pt.
- Prezzi 20–26 pt, peso 800/900, valuta esplicita.
- Maiuscolo solo per badge brevi.

## Spaziature e forme

- Scala base multipli di 4 pt: 4, 8, 12, 16, 20, 24, 32.
- Raggi: 10 pt controlli piccoli, 14–18 pt input/pulsanti, 24–26 pt pannelli.
- Touch target minimo 44×44 pt, preferibile 48×48 pt.
- Schede bianche su sfondo chiaro, bordi sottili; ombre leggere solo per sovrapposizioni.
- Layout arioso, senza eccesso di pill/chip o superfici colorate simultanee.

## Componenti condivisi da standardizzare

AppHeader/brand mark; ProductSearchField; PrimaryButton, SecondaryButton e IconButton; LocationButton; FilterChip e SortSelector; StoreCard e OfferCard; MapPriceMarker e StoreMarker; BottomSheet/ResultsPanel; InlineStatus per loading, empty, partial, error, disabled e success; StoreAvatar con fallback neutro.

## Regole UX e contenuto

- Schermata principale map-first: ricerca prodotto in alto, mappa come area primaria, risultati nel pannello inferiore.
- Prezzo e distanza restano entrambi visibili.
- Distinguere distanza in linea d'aria e su percorso.
- Mostrare fonte e istante di verifica; mai prezzi dimostrativi.
- Il catalogo negozi non mostra prezzi.
- Posizione richiesta solo su azione esplicita dell'utente.
- Immagini/loghi solo con diritti verificati; altrimenti fallback neutro.
- Fase 1 senza login o registrazione.

## Accessibilità e responsive

Supportare font scaling, non affidare significati solo al colore, mantenere touch target di almeno 44×44 pt, gestire safe area/tastiera/schermi piccoli e verificare contrasto WCAG 2.2 AA.

## Implementazione iniziale

- Mobile: `src/theme/tokens.ts` contiene palette, spaziatura, raggi e scala tipografica.
- `App.tsx` applica la palette condivisa alla schermata map-first.
- La logica di ricerca, geolocalizzazione, API, ordinamento e selezione non è stata modificata intenzionalmente.
- Componenti riutilizzabili, safe area, accessibilità e restyling completo restano aperti.
- Il mockup iniziale non è un launcher asset.

## Roadmap visuale

1. Direzione creativa approvata — completata.
2. Token e prima applicazione map-first — implementati, CI da verificare.
3. Componenti condivisi e accessibilità — da completare.
4. Asset separati icona/splash e integrazione Expo — da completare.
5. Restyling progressivo e verifica device — da eseguire.

## Criteri di accettazione

- Componenti e nuove schermate usano i token condivisi.
- Nessuna regressione in ricerca, mappa, catalogo, posizione e selezione.
- Loading/error/empty leggibili e coerenti.
- Test automatici verdi e test Android/iOS registrati nel Testbook.


### Componenti condivisi — tranche successiva

- `ChoiceChip`: selettore accessibile con stato selezionato.
- `StoreResultCard`: scheda riutilizzabile per negozio e offerta, con leading visuale, titolo, indirizzo/descrizione, distanza, prezzo opzionale e selezione accessibile.
- `InlineStatus`: messaggio compatto per caricamento, stato informativo, avviso ed errore; supporta indicatore di attività e annuncio live.
- La schermata principale usa StoreResultCard sia nel catalogo sia nei risultati prezzo e usa InlineStatus per feedback di caricamento e stato vuoto/informativo.
- Commit mobile: `ca92b86`, `3ccfb0a`, `ee1ac09`. CI di questa tranche non ancora verificata.


### Asset launcher Android — 29/12/2026

- La precedente build mostrava l'icona Expo predefinita perché `app.config.ts` non dichiarava `icon` né `android.adaptiveIcon` e nel repository mancavano i PNG richiesti.
- Mobile main: `cf8e513` aggiunge il master SVG del marchio; `b3036e8` aggiunge lo script di generazione PNG; `31da70b` configura `icon` e `android.adaptiveIcon`; `3e30e7a` esegue la generazione al `postinstall` tramite Sharp.
- Asset generati in installazione: `assets/icon.png` (icona app) e `assets/adaptive-icon.png` (foreground trasparente per Android); sfondo adaptive navy `#061943`. Il marchio conserva carrello bianco, pin verde e accento arancione.
- CI mobile run `52482198081` in corso sul commit `3e30e7a`; la build Gradle e la verifica visiva sul device non sono ancora superate. Occorre reinstallare l'APK, non basta riaprire la vecchia app.

- Hardening cross-platform del generatore PNG (Windows/Linux): commit mobile `808d250ab4c1697fbdf6ff3219307eb26d765be0`. La pipeline `52482212572` ha superato Expo prebuild con asset generati; build Gradle e verifica device restano aperte. Run CI sul commit finale `52482345491` queued.
