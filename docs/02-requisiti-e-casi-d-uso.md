# 02 · Requisiti e casi d'uso

> Bozza per la consegna del 15 dicembre (requisiti funzionali, non funzionali, mockup). I requisiti
> funzionali sono espressi come **casi d'uso**, in formato fully dressed (Cockburn). Adottiamo uno
> **sviluppo incrementale**: il primo incremento è il nucleo, le estensioni vengono dopo.

Nel nucleo ci sono tre casi d'uso, uno per ciascun obiettivo che un utente porta a Placecraft:
il promotore apre una consultazione, il cittadino propone come sistemare lo spazio, il cittadino dà il
suo parere sulle proposte degli altri. L'autenticazione è una sotto-funzione che i tre includono.
Consultare elenchi, valutare e commentare non sono casi d'uso separati: sono passi di UC4.

Le estensioni dei casi d'uso sono numerate sul passo a cui si agganciano (`4a`, `3-4a`; `*a` in
qualunque momento); al termine, se non è detto altro, lo scenario riprende dal passo successivo.

## I tre requisiti del corso

| Requisito del progetto | Come lo soddisfa Placecraft | Dove |
|---|---|---|
| Una collezione listata, filtrata e ordinata | consultazioni filtrate per comune (di default quello del cittadino) e stato; proposte pubblicate filtrate per costo e ordinate per valutazione media, costo, data. Filtri e ordinamento nell'URL | UC4, passi 1-5 |
| Creare, modificare, eliminare, con persistenza | consultazioni (UC2); bozze create, modificate, eliminate (UC3); valutazioni date, cambiate, ritirate e commenti scritti, modificati, eliminati (UC4) | UC2, UC3, UC4 |
| Dati dall'esterno | Nominatim e Overpass (UC2); prezzario regionale (UC3) | UC2, UC3 |
| Regola che non può stare né nel client né nelle policy | `valida_proposta`: costo ricalcolato dal prezzario e perimetro controllato con PostGIS | UC3, passo 10 |

## Attori

| Attore | Tipo | Chi è |
|---|---|---|
| **Cittadino** | primario | chiunque usi il sito. Per leggere non deve autenticarsi; per proporre, valutare e commentare sì (UC1) |
| **Promotore** | primario | un cittadino riconosciuto come promotore (Comune, associazione, comitato di quartiere); l'abilitazione si fa a mano, senza un sistema di ruoli. Il suo nome pubblico (es. «Comune di Celano»), fissato all'abilitazione, compare sulle consultazioni che apre. Specializza Cittadino |
| **OpenStreetMap** (Nominatim, Overpass) | di supporto | fornisce, in UC2, la ricerca dello spazio, il perimetro e gli elementi esistenti |

Supabase (database, Auth, PostgREST) fa parte del sistema; il prezzario è un dato importato nel nostro
database.

## Diagramma dei casi d'uso

![Diagramma UML dei casi d'uso del nucleo](img/casi-d-uso.svg)

UC1, sotto-funzione, non è nel diagramma.

## Nucleo

| ID | Caso d'uso | Attore primario | Livello |
|---|---|---|---|
| UC1 | Autenticarsi | Cittadino | sotto-funzione (brief) |
| UC2 | Aprire una consultazione | Promotore | user-goal |
| UC3 | Proporre una sistemazione dello spazio | Cittadino | user-goal |
| UC4 | Esprimere un parere sulle proposte | Cittadino | user-goal |

I mockup coprono le schermate dei tre casi d'uso: apertura di una consultazione (UC2); editor (UC3); elenco delle consultazioni, pagina di una consultazione, pagina di una proposta (UC4); più, in forma semplice, registrazione e account (UC1).

**Regole comuni.** Una consultazione è **aperta** fino alla scadenza fissata dal promotore; dopo, il
sistema rifiuta pubblicazioni, valutazioni e commenti, e la modifica o eliminazione di valutazioni e
commenti. Ogni costo è una «stima indicativa, IVA esclusa», con la fonte del prezzario. Ogni mappa
riporta l'attribuzione di OpenStreetMap.

## Estensioni

| ID | Estensione |
|---|---|
| E1 | Annulla/ripeti nell'editor |
| E2 | Moderazione: il promotore elimina i commenti inopportuni sulle proposte della propria consultazione |
| E3 | Ritirare una proposta pubblicata |
| E4 | Rielaborare una proposta altrui, con la differenza elemento per elemento |
| E5 | Commento ancorato a un elemento della proposta |
| E6 | Sintesi per il promotore (elementi più richiesti e dove, costo medio, proposte meglio valutate) |
| E7 | Correzione dell'inventario da parte del promotore, bloccata dopo la prima proposta pubblicata |
| E8 | Gestione della consultazione: modificare descrizione e scadenza, chiudere in anticipo |
| E9 | Descrizione e foto dello spazio da Wikidata e Wikimedia Commons |
| E10 | Proposte mostrate sulla mappa; filtri per elementi e autore |
| E11 | Profilo: le proprie bozze, proposte, valutazioni ricevute, commenti |
| E12 | Altre regioni (importazione di un altro prezzario) |
| E13 | Ambito territoriale del promotore: un promotore apre consultazioni solo nei comuni che gli sono assegnati |

La divisione segue la condizione del professore. Annulla/ripeti è un'estensione perché il professore
lo cita fra le cose che allargano il perimetro. Nel nucleo ci sono due cose che lui non nomina: la
collezione filtrata e ordinata (UC4, passi 1-5), perché è un requisito del corso, con pochi filtri; e
l'autenticazione (UC1), perché proposte, valutazioni e commenti richiedono un utente.

---

## UC1 · Autenticarsi (sotto-funzione, brief)

Inclusa da UC2, UC3 e UC4 quando il cittadino deve essere riconosciuto. Il cittadino si **registra** con
**nome**, email e password e, se vuole, indica **il suo comune**, scelto dall'elenco dei comuni d'Abruzzo;
oppure **accede** con le credenziali di un account esistente; il sistema lo riconosce e, se è un promotore,
gli mostra anche le funzioni del promotore. Il nome è quello che gli altri vedono accanto alle sue proposte
e ai suoi commenti; l'email non è mai mostrata. In qualunque momento può **uscire**. Se le credenziali
sono sbagliate, l'email è già registrata o il nome manca, il sistema lo dice senza svuotare il modulo.
Non c'è recupero della password. Una volta autenticato, il cittadino può cambiare il suo nome e cambiare
o togliere il suo comune; un promotore cambia solo il comune, perché il suo nome pubblico è fissato
all'abilitazione.

---

## UC2 · Aprire una consultazione

| | |
|---|---|
| **Portata** | Placecraft |
| **Livello** | user-goal |
| **Attore primario** | Promotore |
| **Attore di supporto** | OpenStreetMap (Nominatim, Overpass) |

**Parti interessate e interessi**

- **Promotore**: aprire una consultazione su uno spazio reale in pochi passi, senza ridisegnarlo a mano.
- **Cittadini**: trovare lo spazio con il suo perimetro e gli elementi che contiene davvero, e sapere chi
  ha aperto la consultazione.
- **OpenStreetMap**: essere citato come fonte e usato secondo le sue regole (licenza ODbL; per
  Nominatim, poche richieste e nessuna ricerca a ogni tasto premuto).

**Precondizioni:** il promotore è autenticato (UC1).

**Garanzia di successo:** la consultazione è salvata e aperta, visibile a tutti, con il promotore, nome,
descrizione, comune, perimetro (aree escluse comprese), elementi esistenti, budget, scadenza, regione e anno del
prezzario.
Il sistema conserva una propria copia di perimetro ed elementi: da qui in poi non chiede più nulla a
OpenStreetMap.

**Scenario principale di successo**

1. Il promotore sceglie di aprire una consultazione.
2. Il sistema mostra la ricerca dello spazio.
3. Il promotore scrive il nome dello spazio (es. «Parco del Castello») e avvia la ricerca.
4. Il sistema cerca lo spazio con OpenStreetMap e mostra i parchi, i giardini e le piazze trovati in una
   regione di cui ha il prezzario (per ora l'Abruzzo), ciascuno con comune e provincia.
5. Il promotore sceglie lo spazio.
6. Il sistema ottiene da OpenStreetMap il perimetro, le aree escluse e gli elementi esistenti, e li mostra
   sulla mappa con il numero di elementi per tipo.
7. Il promotore conferma o corregge il nome e il comune proposti dal sistema, scrive la descrizione e
   inserisce budget e scadenza.
8. Il sistema mostra il riepilogo, con la regione e l'anno del prezzario che saranno fissati.
9. Il promotore conferma.
10. Il sistema salva la consultazione e mostra la sua pagina.

**Estensioni**

- **4a. Nessun risultato è un parco, un giardino o una piazza:**
  1. Il sistema lo dice e suggerisce di aggiungere il comune alla ricerca; il promotore torna al passo 3.
- **4b. Ci sono spazi, ma nessuno in una regione disponibile:**
  1. Il sistema spiega che per ora sono disponibili solo gli spazi in Abruzzo; il promotore torna al
     passo 3.
- **4-6a. OpenStreetMap non risponde** (errore o tempo scaduto):
  1. Il sistema lo segnala e offre di riprovare; i dati già inseriti restano.
- **6a. Lo spazio scelto non ha un perimetro chiuso** (per esempio una piazza mappata solo come strada):
  1. Il sistema lo dice; il promotore torna al passo 5 e sceglie un altro risultato.
- **6b. Alcuni elementi esistenti non corrispondono a nessun tipo del catalogo:**
  1. Il sistema non li importa e indica quanti sono.
- **7a. Budget non positivo o scadenza non futura:**
  1. Il sistema segnala il campo e non permette di proseguire.
- **\*a. Il promotore annulla prima del passo 9:**
  1. Il sistema non salva nulla.
- **10a. Errore di rete al salvataggio:**
  1. Il sistema lo segnala e offre di riprovare; i dati inseriti restano.

**Requisiti speciali**

- Mentre attende OpenStreetMap, il sistema mostra che sta caricando.
- La ricerca parte su richiesta del promotore, non a ogni tasto.

**Varianti tecnologiche e dei dati**

- 4, 6. La ricerca usa Nominatim, il perimetro e gli elementi Overpass; parametri, criteri di filtro e
  conversione dei dati sono in [06](06-fonti-dati.md).

**Frequenza:** rara; poche volte per promotore.

**Questioni aperte**

- Correzione dell'inventario e modifica della consultazione dopo l'apertura sono le estensioni E7 ed E8.

---

## UC3 · Proporre una sistemazione dello spazio

| | |
|---|---|
| **Portata** | Placecraft |
| **Livello** | user-goal |
| **Attore primario** | Cittadino |

**Parti interessate e interessi**

- **Cittadino (autore)**: comporre la proposta direttamente sulla mappa, vedere subito quanto costa ogni
  scelta, non perdere il lavoro e poterlo riprendere; se la pubblicazione viene rifiutata, capire perché.
- **Promotore**: ricevere solo proposte dentro il perimetro e dentro il budget, con costi credibili,
  anche se qualcuno manomette il client.
- **Altri cittadini**: confrontare proposte i cui costi sono calcolati tutti nello stesso modo e che,
  una volta pubblicate, non cambiano più.

**Precondizioni:** la consultazione è aperta; il cittadino è nella sua pagina.

**Garanzia di successo:** la proposta è pubblicata e visibile a tutti, con titolo, descrizione e i suoi
elementi (aggiunti, spostati, rimossi, ciascuno con la posizione). Il costo, ricalcolato dal sistema sui
prezzi del prezzario, non supera il budget; ogni elemento aggiunto o spostato sta dentro il perimetro e fuori dalle
aree escluse. La proposta non si può più modificare né eliminare.

**Ipotesi di progetto:** il budget fissato dal promotore copre solo gli **elementi nuovi**. Rimuovere o
spostare elementi esistenti non costa nulla: si intende che il promotore abbia riservato a parte una
somma per questi lavori. Nel computo metrico rimozioni e spostamenti compaiono con la nota «non
conteggiati nel budget».

**Scenario principale di successo**

1. Il cittadino sceglie di fare una proposta.
2. Il sistema apre l'editor: la mappa con il perimetro, le aree escluse e gli elementi esistenti; il
   catalogo degli elementi; budget, costo (0 €) e computo metrico.
3. Il cittadino sceglie un tipo di elemento dal catalogo e indica un punto della mappa.
4. Il sistema aggiunge l'elemento e aggiorna costo e computo metrico.

   *Il cittadino ripete i passi 3 e 4 finché la proposta non lo soddisfa.*
5. Il cittadino scrive titolo e descrizione e salva la bozza.
6. Il sistema controlla che titolo e descrizione ci siano, salva la bozza, visibile solo all'autore, e lo
   conferma.
7. Il cittadino chiede di pubblicare la proposta.
8. Il sistema mostra un riepilogo (titolo, costo, numero di elementi) e avvisa che una proposta
   pubblicata non si potrà più modificare né eliminare.
9. Il cittadino conferma.
10. Il sistema verifica che il costo, ricalcolato sui prezzi del prezzario della consultazione, non
    superi il budget e che ogni elemento aggiunto o spostato stia nel perimetro e fuori dalle aree
    escluse; registra la proposta come pubblicata e ne mostra la pagina.

**Estensioni**

- **1a. Il cittadino non è autenticato:**
  1. Il sistema include UC1; poi lo scenario prosegue.
- **1b. Il cittadino ha già una bozza su questa consultazione** (una sola bozza per consultazione):
  1. Il sistema offre di riprenderla invece di crearne una nuova; la bozza si può riprendere anche dalla
     pagina della consultazione, dove è visibile solo a lui.
  2. Il cittadino la riprende; il sistema apre l'editor con gli elementi, il titolo e la descrizione
     salvati, e il costo ricalcolato.
- **3-4a. Il cittadino sposta un elemento**, nuovo o esistente, trascinandolo in un altro punto:
  1. Il sistema aggiorna la posizione. Il costo non cambia.
- **3-4b. Il cittadino rimuove un elemento nuovo:**
  1. Il sistema lo toglie dalla mappa e dal computo; il costo scende.
- **3-4c. Il cittadino rimuove un elemento esistente:**
  1. Il sistema lo lascia visibile come «da rimuovere», senza costo, e lo aggiunge al computo con la
     nota «non conteggiato nel budget».
- **4a. Il punto è fuori dal perimetro o in un'area esclusa** (vale anche per uno spostamento):
  1. Il sistema mostra l'elemento con un avviso. La bozza si può salvare, ma non pubblicare.
- **4b. Il costo supera il budget:**
  1. Il sistema evidenzia il costo come fuori budget, con lo sforamento (es. «+500 €»). La bozza si può
     salvare, ma non pubblicare.
- **6a. Titolo o descrizione mancanti:**
  1. Il sistema non salva e segnala i campi vuoti.
- **6b, 10a. Errore di rete:**
  1. Il sistema lo segnala e offre di riprovare; le modifiche restano nell'editor e la proposta resta una
     bozza.
- **6c, 10b. La consultazione è scaduta nel frattempo:**
  1. Il sistema rifiuta l'operazione e lo spiega; la bozza resta, ma non si può più pubblicare. Il caso d'uso termina.
- **7a. Ci sono modifiche non salvate:**
  1. Il sistema chiede di salvarle prima di pubblicare (passi 5-6).
- **7b. La proposta ha avvisi aperti** (4a o 4b):
  1. Il sistema non permette la pubblicazione e indica il motivo; il cittadino torna al passo 3.
- **7c. Il cittadino vuole continuare in un altro momento:**
  1. Il cittadino lascia l'editor; la bozza resta salvata e la riprenderà come in 1b. Il caso d'uso
     termina.
- **9a. Il cittadino annulla:**
  1. Il sistema torna all'editor; la bozza resta com'era.
- **10c. La verifica fallisce** (costo oltre il budget o elemento fuori perimetro, anche se l'editor non
  aveva segnalato avvisi, per esempio perché l'applicazione nel browser è stata manomessa):
  1. Il sistema mostra il motivo in parole comprensibili; la proposta resta una bozza e il cittadino
     torna al passo 3.
- **\*a. Il cittadino elimina la bozza salvata:**
  1. Il sistema chiede conferma.
  2. Il cittadino conferma; il sistema elimina la bozza e torna alla pagina della consultazione. Il caso
     d'uso termina.
- **\*b. Il cittadino lascia l'editor con modifiche non salvate:**
  1. Il sistema chiede conferma prima di uscire; se il cittadino annulla, resta nell'editor.

**Requisiti speciali**

- Costo, avvisi e computo si aggiornano subito a ogni mossa.
- La verifica del passo 10 non si fida dei calcoli fatti nel browser del cittadino.
- I messaggi di rifiuto spiegano il motivo in parole comprensibili, senza il testo tecnico dell'errore.

**Varianti tecnologiche e dei dati**

- 3. Il punto si indica con un clic sulla mappa; lo spostamento si fa trascinando l'elemento.
- 4. I prezzi sono quelli della regione e dell'anno di prezzario fissati all'apertura della consultazione.

**Frequenza:** ogni cittadino una o poche proposte per consultazione, spesso in più sessioni.

**Questioni aperte**

- Esclusioni da mostrare nel computo (es. allaccio idrico, pavimentazione antitrauma).
- Voce U.07.10.440: include la messa a dimora?

---

## UC4 · Esprimere un parere sulle proposte

| | |
|---|---|
| **Portata** | Placecraft |
| **Livello** | user-goal |
| **Attore primario** | Cittadino |

**Parti interessate e interessi**

- **Cittadino**: trovare subito le consultazioni del suo comune, confrontare le proposte e dire la sua.
- **Autore di una proposta**: ricevere valutazioni e commenti, al massimo una valutazione per persona.
- **Promotore**: capire quali proposte sono preferite e perché.

**Precondizioni:** nessuna per leggere; per valutare e commentare il cittadino deve essere autenticato
(7a, 9a).

**Garanzia di successo:** la valutazione e il commento del cittadino sono salvati e visibili a tutti; la
valutazione media e il numero di valutazioni della proposta sono aggiornati.

**Scenario principale di successo**

1. Il cittadino apre l'elenco delle consultazioni.
2. Il sistema mostra le consultazioni aperte del comune del cittadino, ordinate per scadenza, ciascuna con
   nome dello spazio, comune, promotore, budget e scadenza.
3. Il cittadino, se vuole, cambia i filtri (comune, scelto dall'elenco, e stato aperta o chiusa) e sceglie
   una consultazione.
4. Il sistema mostra la consultazione: la mappa con perimetro, aree escluse ed elementi esistenti; il
   promotore, il budget e la scadenza; le proposte pubblicate, ciascuna con titolo, autore, costo, valutazione media e numero di
   valutazioni.
5. Il cittadino filtra le proposte per costo (fino a un importo), le ordina per valutazione media, costo o
   data, e ne apre una.
6. Il sistema mostra la proposta: il disegno sulla mappa (elementi aggiunti, spostati e da rimuovere,
   distinti da quelli che restano), il computo metrico voce per voce con il totale, la valutazione media
   con il numero di valutazioni, i commenti in ordine di data.
7. Il cittadino dà una valutazione da 1 a 5 stelle, a passi di mezza stella.
8. Il sistema registra la valutazione e aggiorna media e numero.
9. Il cittadino scrive un commento e lo invia.
10. Il sistema registra il commento e lo mostra con autore e data.

    *Il cittadino ripete i passi 5-10 per le altre proposte che vuole esaminare.*

**Estensioni**

- **2a. Il cittadino non è autenticato, o non ha indicato un comune:**
  1. Il sistema mostra tutte le consultazioni aperte, ordinate per scadenza.
- **2b. Nel comune del cittadino non ci sono consultazioni aperte:**
  1. Il sistema lo dice e mostra le consultazioni aperte degli altri comuni, ordinate per scadenza.
- **3a. Nessuna consultazione corrisponde ai filtri:**
  1. Il sistema lo dice; il cittadino cambia i filtri.
- **4a. La consultazione non ha proposte:**
  1. Il sistema lo dice e, se la consultazione è aperta, offre di farne una (UC3). Il caso d'uso termina.
- **2-6a. I dati non arrivano:**
  1. Il sistema lo segnala e offre di riprovare.
- **6a. La proposta non esiste, o è la bozza di un altro utente:**
  1. Il sistema mostra «Proposta non trovata».
- **7-10a. Il cittadino vuole solo leggere:**
  1. Salta i passi di valutazione o di commento.
- **7a, 9a. Il cittadino non è autenticato:**
  1. Il sistema propone UC1; se il cittadino rinuncia, può continuare a leggere ma non valutare né
     commentare.
- **7b. La proposta è del cittadino:**
  1. Il sistema non permette di valutarla; il cittadino può commentare (passo 9).
- **7c. Il cittadino ha già valutato la proposta:**
  1. Il sistema mostra la sua valutazione; il cittadino la cambia o la ritira, e il sistema aggiorna media e
     numero.
- **7-10b. La consultazione è chiusa:**
  1. Il sistema indica che non si possono più dare, cambiare o ritirare valutazioni, né scrivere,
     modificare o eliminare commenti; il cittadino può solo leggere.
- **8a. Il salvataggio della valutazione non riesce:**
  1. Il sistema rimette la valutazione precedente, lo segnala e offre di riprovare.
- **9b. Il commento è vuoto:**
  1. Il sistema non permette l'invio.
- **10a. L'invio del commento non riesce:**
  1. Il testo resta nel campo; il sistema lo segnala e offre di riprovare.
- **\*a. Il cittadino modifica o elimina un proprio commento** (consultazione aperta):
  1. Il sistema mostra il commento modificabile, oppure chiede conferma dell'eliminazione; poi lo aggiorna o
     lo toglie.

**Requisiti speciali**

- Accanto alla valutazione media si mostra sempre il numero di valutazioni (es. «4,5 ★ (12)»).
- L'ordinamento per valutazione usa la media; a parità di media, prima la proposta con più valutazioni.
- Una ricerca con filtri e ordinamento si può ricaricare o condividere come link (3, 5).

**Frequenza:** alta; più volte per ogni consultazione aperta.

