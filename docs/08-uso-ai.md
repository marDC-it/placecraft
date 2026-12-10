# 08 · Come abbiamo usato l'AI (dossier)

Il corso chiede un dossier tenuto mentre si lavora, non ricostruito alla fine. Non è un elenco dei
prompt: registra i punti di decisione, cioè dove l'assistente ha proposto qualcosa e noi l'abbiamo
rifiutato, dove ha sbagliato e come ce ne siamo accorti, dove non potevamo verificare il suo lavoro e
che cosa abbiamo fatto.

Strumento usato finora: Claude.

## A che cosa è servito

| Data | Per che cosa |
|---|---|
| nov 2026 | analisi delle idee di progetto e dei concorrenti; stesura della proposta e della versione definitiva |
| nov 2026 | script `scripts/estrai-prezzario.mjs` (generato) e i JSON in `data/` |
| nov 2026 | prima stesura di questa documentazione e del repository |
| 25/11/2026 | ricerca sulle condizioni di riuso del prezzario |
| 09/12/2026 | revisione dei casi d'uso: raggruppamento in tre obiettivi, schede fully dressed, diagramma UML, stile a scatola nera; verifica della coerenza del repository; glossario; `data/comuni_abruzzo.json` estratto dall'elenco ISTAT (generato) |
| 10/12/2026 | come raccogliere il nome alla registrazione con Supabase: dati aggiuntivi della registrazione e trigger `handle_new_user` (schema dalla documentazione di Supabase), permessi per colonna su `profiles`; aggiornamento di UC1 e dei documenti collegati |
| 10/12/2026 | requisiti non funzionali: prima stesura della sezione in [02](02-requisiti-e-casi-d-uso.md) (FURPS+, regole di dominio con identificatore, tabella di tracciabilità), poi revisione; riferimenti `BR-…` e `RNF-…` nelle schede; revisione di coerenza di tutta la cartella `docs/` (stato della consultazione derivato dalla scadenza, rotte di UC1, endpoint di valutazioni e commenti, glossario) |
| 10/12/2026 | revisione del lavoro sui requisiti rispetto al documento del professore, alle slide «Context, login and deploy» e alla checklist dei casi d'uso; elenco delle decisioni aperte con pro e contro (le scelte sono nostre: [07](07-decisioni.md)); applicazione delle decisioni ai documenti |

## Dove l'assistente ha sbagliato, e come ce ne siamo accorti

| Data | Che cosa | Come ce ne siamo accorti | Che cosa abbiamo fatto |
|---|---|---|---|
| 25/11/2026 | Ha consigliato di mettere annulla/ripeti nel nucleo, sostenendo che il professore non lo nominasse | rileggendo il giudizio: il rilievo sul perimetro cita proprio «annulla/ripeti» | spostato fra le estensioni, nella proposta e in [02](02-requisiti-e-casi-d-uso.md) |
| 25/11/2026 | Sul riuso del prezzario aveva concluso «nessuna licenza, quindi dati aperti (CAD, art. 52)» | abbiamo letto noi le note legali del sito della Regione: dicono «diritti riservati» | ricerca ripresa: la base è il D.Lgs. 36/2023, All. I.14 ([06](06-fonti-dati.md)) |
| nov 2026 | Nella prima versione del repository aveva messo le matricole, che non vanno in un repository pubblico | controllo nostro prima di pubblicare | tolte |
| nov 2026 | Nella prima versione del `.gitignore` aveva escluso tutti i PDF, che avrebbe nascosto anche quelli della documentazione | rilettura del repository | esclusa solo la cartella dei PDF del prezzario |
| nov 2026 | Nella prima versione di questo file aveva scritto come fatte da noi verifiche che non avevamo ancora fatto | rilettura del file | riscritto: le verifiche si scrivono solo dopo averle fatte |
| 10/12/2026 | Nella prima stesura dei requisiti non funzionali aveva scritto che l'apertura di una consultazione è «atomica»: con le sole chiamate PostgREST e senza altre funzioni nel database, consultazione ed elementi non si salvano in un'unica transazione | revisione della stesura, chiesta da noi | riscritto come garanzia osservabile (RNF-R04: nessuna consultazione incompleta visibile); il modo di ottenerla è fra le decisioni aperte |
| 10/12/2026 | La sezione delle regole di dominio diceva che «le schede dei casi d'uso le richiamano con il loro identificatore», ma nelle schede non c'era ancora nessun riferimento | rileggendo noi la sezione | aggiunti i riferimenti `BR-…` e `RNF-…` nelle schede di [02](02-requisiti-e-casi-d-uso.md) |
| 10/12/2026 | Per togliere da UC2 l'estensione sulla sessione scaduta aveva scritto che Supabase rinnova la sessione da solo: è vero solo con supabase-js; con `fetch` il token scade dopo un'ora e va rinnovato da `src/api.js` | se n'è accorto rileggendo le slide «Context, login and deploy», dopo che avevamo scelto `fetch` | il rinnovo con il refresh token è scritto in [04](04-architettura.md) e in RNF-R12 |
| 10/12/2026 | Nella prima versione della nota sotto il computo aveva escluso «gli oneri della sicurezza», che invece sono compresi nei prezzi (colonna «SIC. €» del prezzario) | leggendo noi le Avvertenze generali del prezzario (pp. 11-12), che l'assistente non aveva trovato nel PDF delle voci | nota corretta in RNF-L03 e in [06](06-fonti-dati.md): esclusi solo i costi aggiuntivi per la sicurezza del cantiere |

## Dove abbiamo rifiutato o cambiato una sua proposta

| Data | Proposta | Decisione nostra e motivo |
|---|---|---|
| nov 2026 | Dati precisi sui parchi dell'Aquila (quanti mappati, con nome, quali) | basta dire che i dati ci sono e sono verificati, senza numeri |
| 25/11/2026 | Funzioni RPC nel database (calcolo del costo, sintesi, GeoJSON) | niente RPC: costo e sintesi nel front end, come chiesto dal professore sulle API |
| 09/12/2026 | Nove casi d'uso (sei nel nucleo, tre fra le estensioni), con valutare e commentare in un caso d'uso a sé | quattro casi d'uso, uno per obiettivo dell'utente: consultare, valutare e commentare sono passi di UC4, editor e pubblicazione sono UC3 |
| 10/12/2026 | Un campo «nome dell'ente» distinto dal nome pubblico, per i promotori | un solo campo, il nome, fissato all'abilitazione per i promotori: più semplice e già protetto dai permessi sulle colonne. Il contrassegno del promotore (RNF-U11) l'abbiamo deciso dopo |
| 10/12/2026 | Requisiti non funzionali in un file separato | li abbiamo messi in fondo a [02](02-requisiti-e-casi-d-uso.md): un solo documento per la consegna del 15/12 |
| 10/12/2026 | Una colonna «Si aggancia a» nella tabella delle estensioni, che indicava per alcune «nuovo caso d'uso» | tolta: per E3, E6, E7, E8 ed E11 non è detto che siano casi d'uso (alcune, da sole, sono singole azioni); lo decideremo quando le affronteremo |
| 10/12/2026 | La conferma dell'email come questione aperta del nucleo (UC1) | rimandata fra le possibili aggiunte in [10](10-da-decidere.md): non serve per l'esame |
| 10/12/2026 | supabase-js in `src/api.js`, per avere sessione e rinnovo del token già pronti | `fetch`, come nel corso: ogni richiesta resta visibile e spiegabile all'orale; il rinnovo del token lo scriviamo noi ([07](07-decisioni.md)) |

## Dove non potevamo verificare, e che cosa abbiamo fatto

| Data | Che cosa | Che cosa abbiamo fatto |
|---|---|---|
| nov 2026 | Lo script di estrazione del prezzario | l'assistente ha controllato che le voci estratte (490) siano quante le righe di prezzo del PDF. _Da fare da noi: confrontare a campione codici e prezzi con il PDF._ |
| 25/11/2026 | L'interpretazione di «formato open data» nell'All. I.14: è una questione giuridica | citiamo la norma da Normattiva; se il professore vuole una conferma ufficiale scriviamo alla Regione |
| 25/11/2026 | Le note legali del sito del BURA: l'assistente non riusciva ad aprire la pagina | non bloccano la conclusione, che si basa sulla legge |
| 09/12/2026 | `data/comuni_abruzzo.json`, estratto dall'assistente dal file ISTAT | l'assistente ha contato 305 comuni (108+104+47+46 per provincia); la licenza l'abbiamo letta noi nelle note legali dell'ISTAT. _Da fare da noi: confrontare a campione nomi e codici con il file ISTAT._ |
| 10/12/2026 | Tre fatti citati nei requisiti non funzionali e nelle decisioni aperte: la policy d'uso di Nominatim (una richiesta al secondo, niente ricerca a ogni tasto, applicazione identificabile), la sospensione dei progetti Supabase del piano gratuito dopo una settimana di poca attività, i limiti del servizio email integrato di Supabase (consegna solo ai membri del team) | l'assistente li ha presi dalle pagine ufficiali (OSM Foundation, documentazione di Supabase). _Da fare da noi: rileggere quelle pagine prima della consegna._ |
| 10/12/2026 | I valori numerici dei requisiti non funzionali (360 e 768 px, 200 ms, 300 elementi, 2 e 30 secondi, 8 caratteri) | proposti dall'assistente, segnati con (\*) come da confermare; la larghezza di 360 px si basa sulle statistiche StatCounter sulle risoluzioni. Decisi da noi il 10/12. _Da fare da noi: misurarli quando c'è il codice._ |

## Regole che ci diamo

- Il codice generato si legge e si capisce prima di entrare nel repository
- Ogni dato (prezzi, codici, fonti, norme) si verifica sulla fonte originale.
- Credenziali, chiavi e dati personali non si incollano mai nell'assistente.
- Restano nostri: il disegno dello stato dell'applicazione, dove vive lo stato, il modello dei
  guasti.
