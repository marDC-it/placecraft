# 02 · Requisiti e casi d'uso

> Bozza per la consegna del 15 dicembre (requisiti funzionali, non funzionali, mockup). I requisiti
> funzionali sono espressi come **casi d'uso**, in formato fully dressed (Cockburn). I requisiti non
> funzionali, le regole di dominio e i vincoli sono nell'ultima sezione,
> [Requisiti non funzionali](#requisiti-non-funzionali). Adottiamo uno **sviluppo incrementale**: il
> primo incremento è il nucleo, le estensioni vengono dopo. I termini hanno il significato del
> [glossario](09-glossario.md); le questioni ancora da decidere sono raccolte in
> [10](10-da-decidere.md).

Nel nucleo ci sono tre casi d'uso, uno per ciascun obiettivo che un utente porta a Placecraft:
il promotore apre una consultazione, il cittadino propone come sistemare lo spazio, il cittadino dà il
suo parere sulle proposte degli altri. L'autenticazione è una sotto-funzione che i tre includono.
Consultare elenchi, valutare e commentare non sono casi d'uso separati: sono passi di UC4.

Le estensioni dei casi d'uso sono numerate sul passo a cui si agganciano (`4a`, `3-4a`; `*a` in
qualunque momento); al termine, se non è detto altro, lo scenario riprende dal passo successivo.
Le schede richiamano le regole di dominio (`BR-…`) e i requisiti non funzionali (`RNF-…`) con il loro
identificatore.

## I tre requisiti del corso

| Requisito del progetto | Come lo soddisfa Placecraft | Dove |
|---|---|---|
| Una collezione listata, filtrata e ordinata | consultazioni filtrate per comune (di default quello del cittadino) e stato; proposte pubblicate filtrate per costo e ordinate per valutazione media, costo, data. Filtri e ordinamento nell'URL | UC4, passi 1-5 |
| Creare, modificare, eliminare, con persistenza | consultazioni (UC2); bozze create, modificate, eliminate (UC3); valutazioni date, cambiate, ritirate e commenti scritti, modificati, eliminati (UC4) | UC2, UC3, UC4 |
| Dati dall'esterno | Nominatim e Overpass (UC2); prezzario regionale (UC3) | UC2, UC3 |
| Regola che non può stare né nel client né nelle policy | `valida_proposta`: costo ricalcolato dal prezzario e perimetro controllato con PostGIS (BR-06, RNF-R02) | UC3, passo 10 |

## Attori

| Attore | Tipo | Chi è |
|---|---|---|
| **Cittadino** | primario | chiunque usi il sito. Per leggere non deve autenticarsi; per proporre, valutare e commentare sì (UC1) |
| **Promotore** | primario | un cittadino abilitato a mano come promotore (Comune, associazione, comitato di quartiere), senza un sistema di ruoli (BR-02). Il suo nome (es. «Comune di Celano») è fissato all'abilitazione e compare sulle consultazioni che apre (BR-11). Specializza Cittadino |
| **OpenStreetMap** (Nominatim, Overpass) | di supporto | fornisce, in UC2, la ricerca dello spazio, il perimetro e gli elementi esistenti |

Supabase (database, Auth, PostgREST) fa parte del sistema; il prezzario e l'elenco dei comuni sono dati
importati nel nostro database.

## Diagramma dei casi d'uso

![Diagramma UML dei casi d'uso del nucleo](img/casi-d-uso.svg)

UC1, sotto-funzione inclusa da UC2, UC3 e UC4, non è disegnata nel diagramma; le inclusioni sono
descritte nelle schede.

## Nucleo

| ID | Caso d'uso | Attore primario | Livello |
|---|---|---|---|
| UC1 | Autenticarsi | Cittadino | sotto-funzione (brief) |
| UC2 | Aprire una consultazione | Promotore | user-goal |
| UC3 | Proporre una sistemazione dello spazio | Cittadino | user-goal |
| UC4 | Esprimere un parere sulle proposte | Cittadino | user-goal |

I mockup coprono le schermate dei tre casi d'uso: apertura di una consultazione (UC2); editor (UC3); elenco delle consultazioni, pagina di una consultazione, pagina di una proposta (UC4); più, in forma semplice, registrazione, accesso e account (UC1).

**Regole comuni.** Valgono per tutti i casi d'uso e sono definite nella sezione finale: una consultazione
è aperta fino alla scadenza, poi è chiusa (BR-01); ogni costo è una «stima indicativa, IVA esclusa», con
la fonte del prezzario (RNF-L03); ogni mappa riporta l'attribuzione di OpenStreetMap (RNF-L01).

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

Inclusa da UC2, UC3 e UC4 quando il cittadino deve essere riconosciuto; al termine, lo scenario che l'ha
inclusa riprende dal punto in cui si era interrotto, senza perdere i dati inseriti (RNF-U10, RNF-R01).
Il cittadino si **registra** con **nome**, email e password e, se vuole, indica **il suo comune**,
scelto dall'elenco dei comuni d'Abruzzo (BR-12); prima che li inserisca, il sistema gli dice che nome e
comune saranno visibili a tutti (RNF-L05). Oppure **accede** con email e password di un account
esistente; il sistema lo riconosce e, se è un promotore, gli mostra anche le funzioni del promotore. Il
cittadino resta autenticato, anche se ricarica la pagina, finché non esce. Il nome è quello che gli altri
vedono accanto alle sue proposte, valutazioni e commenti; l'email non è mai mostrata (BR-11, RNF-R10).
In qualunque momento può **uscire**. Se le credenziali sono sbagliate, l'email è già registrata, il nome
manca o è troppo lungo, o la password è troppo corta (RNF-R12), il sistema lo dice senza svuotare il
modulo. Non c'è recupero della password. Una volta autenticato, il cittadino può cambiare il suo nome e
cambiare o togliere il suo comune; un promotore cambia solo il comune, perché il suo nome è fissato
all'abilitazione (BR-02, BR-11).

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

**Precondizioni:** il cittadino è autenticato (UC1) ed è abilitato come promotore (BR-02).

**Garanzia minima:** se il caso d'uso non termina con successo, non resta nessuna consultazione, nemmeno
incompleta (RNF-R05).

**Garanzia di successo:** la consultazione è salvata e aperta, visibile a tutti, con il nome del
promotore, nome, descrizione, comune, perimetro (aree escluse comprese), elementi esistenti, budget,
scadenza, regione e anno del prezzario (BR-04). Il sistema conserva una propria copia di perimetro ed
elementi: da qui in poi non chiede più nulla a OpenStreetMap (RNF-R06).

**Scenario principale di successo**

1. Il promotore sceglie di aprire una consultazione.
2. Il sistema chiede quale spazio cercare.
3. Il promotore indica il nome dello spazio (es. «Parco del Castello») e chiede di cercarlo.
4. Il sistema cerca lo spazio con OpenStreetMap e mostra i parchi, i giardini e le piazze trovati in una
   regione di cui ha il prezzario (BR-03), ciascuno con comune e provincia.
5. Il promotore sceglie lo spazio.
6. Il sistema ottiene da OpenStreetMap il perimetro, le aree escluse e gli elementi esistenti, e li mostra
   sulla mappa con il numero di elementi per tipo.
7. Il promotore conferma o corregge il nome e il comune proposti dal sistema (BR-12), scrive la
   descrizione e inserisce budget e scadenza.
8. Il sistema valida i dati e mostra il riepilogo, con la regione e l'anno del prezzario che saranno
   fissati (BR-04).
9. Il promotore conferma.
10. Il sistema salva la consultazione e mostra la sua pagina.

**Estensioni**

- **4a. Nessun risultato è un parco, un giardino o una piazza:**
  1. Il sistema lo dice e suggerisce di aggiungere il comune alla ricerca; il promotore torna al passo 3.
- **4b. Ci sono spazi, ma nessuno in una regione disponibile** (BR-03):
  1. Il sistema spiega che per ora sono disponibili solo gli spazi in Abruzzo; il promotore torna al
     passo 3.
- **4-6a. OpenStreetMap non risponde** (errore o tempo scaduto, RNF-P04):
  1. Il sistema lo segnala e offre di riprovare; i dati già inseriti restano.
- **6a. Lo spazio scelto non ha un perimetro chiuso** (per esempio una piazza mappata solo come strada,
  BR-03):
  1. Il sistema lo dice; il promotore torna al passo 5 e sceglie un altro risultato.
- **6b. Alcuni elementi esistenti non corrispondono a nessun tipo del catalogo:**
  1. Il sistema non li importa e indica quanti sono.
- **8a. Nome o descrizione mancanti, budget non positivo o scadenza non futura:**
  1. Il sistema indica i dati da correggere e non permette di proseguire; il promotore torna al passo 7.
- **10a. Errore di rete al salvataggio:**
  1. Il sistema lo segnala e offre di riprovare; i dati inseriti restano (RNF-R01).
- **10b. Il cittadino non è più abilitato come promotore:**
  1. Il sistema rifiuta il salvataggio e lo spiega (BR-02). Il caso d'uso termina.
- **\*a. Il promotore annulla prima del passo 9:**
  1. Il sistema non salva nulla.
- **\*b. La sessione del promotore è scaduta:**
  1. Il sistema chiede di accedere di nuovo (UC1); i dati inseriti restano e lo scenario riprende dal punto
     in cui si era interrotto (RNF-U10, RNF-R01).

**Requisiti speciali:** RNF-U03, RNF-I02, RNF-I03, RNF-P04.

**Varianti tecnologiche e dei dati**

- 4, 6. La ricerca usa Nominatim, il perimetro e gli elementi Overpass; parametri, criteri di filtro e
  conversione dei dati sono in [06](06-fonti-dati.md).

**Frequenza:** rara; poche volte per promotore.

**Questioni aperte**

- Correzione dell'inventario e modifica della consultazione dopo l'apertura sono le estensioni E7 ed E8.
- Si può aprire una seconda consultazione su uno spazio che ne ha già una aperta? (vedi
  [10](10-da-decidere.md))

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

**Precondizioni:** la consultazione è aperta (BR-01).

**Garanzia minima:** una proposta non valida non viene mai pubblicata (BR-06); una bozza salvata non va
persa, a meno che il cittadino non la elimini.

**Garanzia di successo:** la proposta è pubblicata e visibile a tutti, con titolo, descrizione e i suoi
elementi (aggiunti, spostati, rimossi, ciascuno con la posizione). Il costo, ricalcolato dal sistema sui
prezzi del prezzario, non supera il budget; ogni elemento aggiunto o spostato sta dentro il perimetro e
fuori dalle aree escluse (BR-06). La proposta non si può più modificare né eliminare (BR-08).

**Ipotesi di progetto:** il budget fissato dal promotore copre solo gli **elementi nuovi** (BR-05).
Rimuovere o spostare elementi esistenti non costa nulla: si intende che il promotore abbia riservato a
parte una somma per questi lavori. Nel computo metrico rimozioni e spostamenti compaiono con la nota
«non conteggiati nel budget».

**Scenario principale di successo**

1. Il cittadino sceglie di fare una proposta.
2. Il sistema apre l'editor: la mappa con il perimetro, le aree escluse e gli elementi esistenti; il
   catalogo degli elementi; budget, costo (0 €) e computo metrico.
3. Il cittadino sceglie un tipo di elemento dal catalogo e indica un punto della mappa.
4. Il sistema aggiunge l'elemento e aggiorna costo e computo metrico (RNF-P01).

   *Il cittadino ripete i passi 3 e 4 finché la proposta non lo soddisfa.*
5. Il cittadino scrive titolo e descrizione e salva la bozza.
6. Il sistema controlla che titolo e descrizione ci siano, salva la bozza, visibile solo all'autore
   (BR-07), e lo conferma.
7. Il cittadino chiede di pubblicare la proposta.
8. Il sistema mostra un riepilogo (titolo, costo, numero di elementi) e avvisa che una proposta
   pubblicata non si potrà più modificare né eliminare (BR-08, RNF-U05).
9. Il cittadino conferma.
10. Il sistema verifica che la proposta sia valida (BR-06, RNF-R02): che il costo, ricalcolato sui
    prezzi del prezzario della consultazione, non superi il budget e che ogni elemento aggiunto o
    spostato stia nel perimetro e fuori dalle aree escluse; registra la proposta come pubblicata e ne
    mostra la pagina.

**Estensioni**

- **1a. Il cittadino non è autenticato:**
  1. Il sistema include UC1; poi lo scenario prosegue.
- **1b. Il cittadino ha già una bozza su questa consultazione** (una sola bozza per consultazione, BR-07):
  1. Invece di crearne una nuova, il sistema apre l'editor con gli elementi, il titolo e la descrizione
     della bozza salvata, e il costo ricalcolato. La bozza si può riprendere anche dalla pagina della
     consultazione, dove è visibile solo al suo autore.
- **3-4a. Il cittadino sposta un elemento**, nuovo o esistente, in un altro punto:
  1. Il sistema aggiorna la posizione. Il costo non cambia.
- **3-4b. Il cittadino rimuove un elemento nuovo:**
  1. Il sistema lo toglie dalla mappa e dal computo; il costo scende.
- **3-4c. Il cittadino rimuove un elemento esistente:**
  1. Il sistema lo lascia visibile come «da rimuovere», senza costo, e lo aggiunge al computo con la
     nota «non conteggiato nel budget» (BR-05).
- **4a. Il punto è fuori dal perimetro o in un'area esclusa** (vale anche per uno spostamento):
  1. Il sistema mostra l'elemento con un avviso. La bozza si può salvare, ma non pubblicare (BR-06).
- **4b. Il costo supera il budget:**
  1. Il sistema evidenzia il costo come fuori budget, con lo sforamento (es. «+500 €»). La bozza si può
     salvare, ma non pubblicare (BR-06).
- **6a. Titolo o descrizione mancanti:**
  1. Il sistema non salva e segnala i campi vuoti.
- **6b, 10a. Errore di rete:**
  1. Il sistema lo segnala e offre di riprovare; le modifiche restano nell'editor e la proposta resta una
     bozza (RNF-R01).
- **6c, 10b. La consultazione è scaduta nel frattempo** (BR-01):
  1. Il sistema rifiuta l'operazione e lo spiega; la bozza resta, ma non si può più pubblicare. Il caso
     d'uso termina.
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
  1. Il sistema mostra il motivo in parole comprensibili (RNF-U04); la proposta resta una bozza e il
     cittadino torna al passo 3.
- **\*a. Il cittadino elimina la bozza salvata:**
  1. Il sistema chiede conferma (RNF-U05).
  2. Il cittadino conferma; il sistema elimina la bozza e torna alla pagina della consultazione. Il caso
     d'uso termina.
- **\*b. Il cittadino lascia l'editor con modifiche non salvate:**
  1. Il sistema chiede conferma prima di uscire; se il cittadino annulla, resta nell'editor.

**Requisiti speciali:** RNF-P01, RNF-P02, RNF-R02, RNF-U04, RNF-U06, RNF-U07.

**Varianti tecnologiche e dei dati**

- 3. Il punto si indica con un clic sulla mappa; lo spostamento si fa trascinando l'elemento.
- 4. I prezzi sono quelli della regione e dell'anno di prezzario fissati all'apertura della consultazione
  (BR-04).

**Frequenza:** ogni cittadino una o poche proposte per consultazione, spesso in più sessioni.

**Questioni aperte**

- Esclusioni da mostrare nel computo (es. allaccio idrico, pavimentazione antitrauma).
- Voce U.07.10.440: include la messa a dimora?
- Il promotore può fare proposte nelle consultazioni che ha aperto? (vedi [10](10-da-decidere.md))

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

**Garanzia minima:** una valutazione o un commento non salvati non risultano mai salvati (RNF-R08); ogni
cittadino ha al massimo una valutazione per proposta (BR-09).

**Garanzia di successo:** il cittadino ha trovato e consultato le proposte che gli interessano; se ha
espresso un parere, la valutazione e il commento sono salvati e visibili a tutti, e la valutazione media
e il numero di valutazioni della proposta sono aggiornati.

**Scenario principale di successo**

1. Il cittadino apre l'elenco delle consultazioni.
2. Il sistema mostra le consultazioni aperte del comune del cittadino (BR-12), ordinate per scadenza,
   ciascuna con nome dello spazio, comune, nome del promotore, budget e scadenza.
3. Il cittadino, se vuole, cambia i filtri (comune, scelto dall'elenco, e stato aperta o chiusa) e sceglie
   una consultazione.
4. Il sistema mostra la consultazione: la mappa con perimetro, aree escluse ed elementi esistenti; il nome
   del promotore, il budget e la scadenza; le proposte pubblicate, ciascuna con titolo, autore, costo,
   valutazione media e numero di valutazioni.
5. Il cittadino filtra le proposte per costo (fino a un importo), le ordina per valutazione media, costo o
   data, e ne apre una.
6. Il sistema mostra la proposta: il disegno sulla mappa (elementi aggiunti, spostati e da rimuovere,
   distinti da quelli che restano, RNF-U07), il computo metrico voce per voce con il totale, la
   valutazione media con il numero di valutazioni, i commenti in ordine di data.
7. Il cittadino dà una valutazione da 1 a 5 stelle, a passi di mezza stella (BR-09).
8. Il sistema registra la valutazione e aggiorna media e numero.
9. Il cittadino scrive un commento e lo invia.
10. Il sistema registra il commento e lo mostra con autore e data.

    *Il cittadino ripete i passi 5-10 per le altre proposte che vuole esaminare.*

**Estensioni**

- **2a. Il cittadino non è autenticato, o non ha indicato un comune:**
  1. Il sistema mostra tutte le consultazioni aperte, ordinate per scadenza.
- **2b. Nel comune del cittadino non ci sono consultazioni aperte:**
  1. Il sistema lo dice e mostra le consultazioni aperte degli altri comuni, ordinate per scadenza.
- **2-6a. I dati non arrivano:**
  1. Il sistema lo segnala e offre di riprovare.
- **3a. Nessuna consultazione corrisponde ai filtri:**
  1. Il sistema lo dice; il cittadino cambia i filtri.
- **4a. La consultazione non ha proposte:**
  1. Il sistema lo dice e, se la consultazione è aperta, offre di farne una (UC3). Il caso d'uso termina.
- **6a. La proposta non esiste, o è la bozza di un altro utente:**
  1. Il sistema mostra «Proposta non trovata».
- **7-10a. Il cittadino vuole solo leggere:**
  1. Salta i passi di valutazione o di commento.
- **7-10b. La consultazione è chiusa** (BR-01):
  1. Il sistema indica che non si possono più dare, cambiare o ritirare valutazioni, né scrivere,
     modificare o eliminare commenti; il cittadino può solo leggere.
- **7a, 9a. Il cittadino non è autenticato:**
  1. Il sistema propone UC1; dopo l'accesso il cittadino torna alla proposta che stava guardando
     (RNF-U10). Se rinuncia, può continuare a leggere ma non valutare né commentare.
- **7b. La proposta è del cittadino:**
  1. Il sistema non permette di valutarla (BR-09); il cittadino può commentare (passo 9).
- **7c. Il cittadino ha già valutato la proposta:**
  1. Il sistema mostra la sua valutazione; il cittadino la cambia o la ritira (BR-10), e il sistema
     aggiorna media e numero.
- **8a. Il salvataggio della valutazione non riesce:**
  1. Il sistema rimette la valutazione precedente, lo segnala e offre di riprovare (RNF-R08).
- **9b. Il commento è vuoto:**
  1. Il sistema non permette l'invio.
- **10a. L'invio del commento non riesce:**
  1. Il testo resta nel campo; il sistema lo segnala e offre di riprovare (RNF-R01).
- **\*a. Il cittadino modifica o elimina un proprio commento** (consultazione aperta, BR-10):
  1. Il sistema mostra il commento modificabile, oppure chiede conferma dell'eliminazione (RNF-U05); poi
     lo aggiorna o lo toglie.

**Requisiti speciali**

- L'ordinamento per valutazione usa la media; a parità di media, prima la proposta con più valutazioni.
- Vedi anche RNF-U07, RNF-U08, RNF-U09, RNF-P03.

**Frequenza:** alta; più volte per ogni consultazione aperta.

**Questioni aperte**

- Il promotore può valutare le proposte delle consultazioni che ha aperto? Il suo nome va distinto da
  quello di un cittadino qualsiasi? (vedi [10](10-da-decidere.md))

---

## Requisiti non funzionali

Raccoglie ciò che i casi d'uso non dicono (la *Specifica supplementare* del modello FURPS+): le
**regole di dominio**, le **qualità** del sistema (usabilità, affidabilità, prestazioni, supportabilità)
e i **vincoli** (progettazione, interfacce con sistemi esterni, aspetti legali e operativi).

Ogni requisito ha un identificatore, dice **che cosa** deve valere (non come realizzarlo), è scritto in
modo **verificabile** e indica la sua **fonte**: un caso d'uso, il documento del professore («Details on
the final project», 4/11/2026) o un nostro documento.

| Prefisso | Significato |
|---|---|
| **BR** | *Business rule*, regola di dominio: vale per Placecraft indipendentemente da schermata e caso d'uso |
| **RNF-U** | requisito non funzionale di **u**sabilità |
| **RNF-R** | requisito non funzionale di affidabilità (***r**eliability*) e sicurezza |
| **RNF-P** | requisito non funzionale di **p**restazioni |
| **RNF-S** | requisito non funzionale di **s**upportabilità |
| **RNF-C** | vincolo di progettazione e implementazione (***c**onstraint*) |
| **RNF-I** | requisito sulle **i**nterfacce con sistemi esterni |
| **RNF-L** | requisito **l**egale |
| **RNF-O** | requisito **o**perativo |

I valori segnati con **(\*)** sono proposte da confermare; i requisiti segnati **(da decidere)**
dipendono da una scelta ancora aperta. Gli uni e gli altri sono raccolti in [10](10-da-decidere.md).

### Regole di dominio

| ID | Regola | Fonte |
|---|---|---|
| BR-01 | Una consultazione è **aperta** finché non è trascorsa la scadenza fissata dal promotore, poi è **chiusa**. Il passaggio avviene da sé, alla scadenza, senza l'intervento di nessuno. A consultazione chiusa non si pubblicano proposte, non si danno valutazioni e non si scrivono commenti, né si modificano o eliminano valutazioni e commenti. | UC3, UC4; [07](07-decisioni.md) (25/11) |
| BR-02 | Solo un promotore apre una consultazione. Un promotore è un cittadino **abilitato a mano**, fuori dall'applicazione; insieme all'abilitazione riceve il suo **nome** di ente (es. «Comune di Celano»), che compare sulle consultazioni che apre. | UC1, UC2; rilievi del professore del 24/11 |
| BR-03 | Si aprono consultazioni solo su parchi, giardini e piazze con un perimetro chiuso, che si trovano in una regione di cui il sistema ha il prezzario (oggi l'Abruzzo). | UC2; [07](07-decisioni.md) (09/12) |
| BR-04 | Regione e anno del prezzario di una consultazione si fissano alla sua apertura e non cambiano più: tutti i costi della consultazione si calcolano con quell'edizione. | UC2, UC3 |
| BR-05 | Il budget copre solo gli **elementi nuovi**. Spostare o rimuovere un elemento esistente ha costo zero; nel computo metrico compare con la nota «non conteggiato nel budget». | UC3 (ipotesi di progetto) |
| BR-06 | Una proposta è **valida** se il suo costo, ricalcolato sui prezzi del prezzario della consultazione, non supera il budget, e se ogni elemento aggiunto o spostato sta dentro il perimetro e fuori dalle aree escluse. Si pubblica solo una proposta valida, e solo nella versione salvata. | UC3; [07](07-decisioni.md) (09/12) |
| BR-07 | Ogni cittadino ha al massimo **una bozza** per consultazione, visibile, modificabile ed eliminabile solo da lui. | UC3 |
| BR-08 | Una proposta pubblicata non si modifica e non si elimina. | UC3 |
| BR-09 | Ogni cittadino dà al massimo **una valutazione** per proposta, da 1 a 5 stelle a passi di mezza stella, e non può valutare le proprie proposte. | UC4 |
| BR-10 | Valutazioni e commenti si cambiano, si ritirano o si eliminano solo dal loro autore, e solo a consultazione aperta (BR-01). | UC4 |
| BR-11 | Ogni utente ha un **nome**, obbligatorio, lungo da 2 a 60 caratteri (\*), non necessariamente unico: è l'unico dato che gli altri vedono accanto alle sue proposte, valutazioni e commenti. Un cittadino può cambiarlo; un promotore no, perché il suo nome è fissato all'abilitazione (BR-02). | UC1; [03](03-modello-dati.md) |
| BR-12 | Il **comune** di un cittadino (facoltativo) e quello di una consultazione (obbligatorio) sono uno dei comuni d'Abruzzo dell'elenco ISTAT, identificati dal codice ISTAT. Il comune di una consultazione lo propone il sistema e lo conferma il promotore. | UC1, UC2, UC4; [06](06-fonti-dati.md) |

### Usabilità

| ID | Requisito | Fonte |
|---|---|---|
| RNF-U01 | Elenco delle consultazioni, pagina di una consultazione, pagina di una proposta, registrazione, accesso e account sono utilizzabili con un viewport largo almeno **360 px CSS** (\*); l'editor e l'apertura di una consultazione con un viewport largo almeno **768 px CSS** (\*). «Utilizzabile» significa: nessuno scorrimento orizzontale e nessun contenuto tagliato. Sotto queste larghezze il sistema invita a usare uno schermo più grande. Si verifica con la modalità dispositivo degli strumenti per sviluppatori del browser. | UC1–UC4; statistiche sulle risoluzioni dei dispositivi (StatCounter, 2026) |
| RNF-U02 | L'interfaccia è in italiano. Gli importi sono in euro, con il punto per le migliaia e la virgola per i decimali (es. «1.250,00 €»); le date sono nel formato gg/mm/aaaa. | — |
| RNF-U03 | Durante ogni attesa di dati da un servizio remoto, il sistema mostra che sta caricando. | UC2; documento del professore, §1 |
| RNF-U04 | I messaggi di errore e di rifiuto spiegano il motivo in parole comprensibili e, quando ha senso, dicono che cosa fare; non mostrano il testo tecnico dell'errore. Vale anche per il rifiuto di una pubblicazione da parte del server (UC3, 10c). | UC3 |
| RNF-U05 | Ogni azione irreversibile (pubblicare una proposta, eliminare una bozza, eliminare un commento) chiede una conferma esplicita, che dice che l'azione non si può annullare. | UC3, UC4 |
| RNF-U06 | Nell'editor, budget, costo, eventuale sforamento e avvisi sono sempre visibili senza scorrere la pagina. | UC3 |
| RNF-U07 | Sulla mappa, gli elementi esistenti che restano, gli elementi aggiunti, quelli spostati e quelli da rimuovere sono distinguibili anche senza fare affidamento solo sul colore (per esempio con icone o forme diverse) e sono spiegati da una legenda. Il perimetro e le aree escluse sono distinguibili dal resto della mappa. | UC3, UC4 |
| RNF-U08 | Accanto a ogni valutazione media si mostra il numero di valutazioni (es. «4,5 ★ (12)»). | UC4 |
| RNF-U09 | Una ricerca con filtri e ordinamento si può ricaricare o condividere come link, ottenendo lo stesso risultato. | UC4 |
| RNF-U10 | Quando un'operazione richiede l'accesso (UC1 incluso da UC2, UC3, UC4), dopo l'accesso il cittadino torna al punto in cui si era interrotto, senza perdere ciò che aveva inserito. | UC1; UC2 (\*b); UC3 (1a); UC4 (7a, 9a) |
| RNF-U11 | Il nome di un promotore è sempre accompagnato da un **contrassegno** «Promotore», che solo il sistema può assegnare: sulle consultazioni, sulle loro pagine e accanto ai suoi commenti. **(da decidere: D2 in [10](10-da-decidere.md))** | UC2, UC4; rischio di imitazione del nome di un ente (BR-11) |
| RNF-U12 | Tutti i moduli (registrazione, accesso, account, apertura di una consultazione, titolo e descrizione della proposta, commenti) hanno etichette visibili, segnalano accanto a ciascun campo l'errore che lo riguarda e sono compilabili da tastiera; il testo ha un contrasto conforme al livello AA delle WCAG 2.1. | UC1–UC4 |

### Affidabilità e sicurezza

| ID | Requisito | Fonte |
|---|---|---|
| RNF-R01 | Se un salvataggio non riesce (errore di rete, errore del server, sessione scaduta), il sistema non perde i dati inseriti: le modifiche dell'editor, i dati di una consultazione in apertura, una valutazione o il testo di un commento restano dove sono, e il cittadino può riprovare, se serve dopo aver effettuato di nuovo l'accesso. | UC2 (10a, \*b), UC3 (6b, 10a), UC4 (8a, 10a) |
| RNF-R02 | La validità di una proposta (BR-06) la verifica il server al momento della pubblicazione, senza fidarsi del costo o degli avvisi calcolati nel browser. Il calcolo nel browser serve solo alla risposta immediata dell'editor. | UC3; proposta; [04](04-architettura.md) |
| RNF-R03 | Le regole BR-01, BR-02, BR-07, BR-08, BR-09, BR-10, BR-11 e BR-12 sono applicate dal database (policy di Row Level Security, vincoli e permessi sulle colonne) e valgono anche per le richieste che non passano dall'interfaccia. | documento del professore, §2; [03](03-modello-dati.md) |
| RNF-R04 | Lo stato di una consultazione (aperta o chiusa) si ricava sempre dalla scadenza confrontata con l'ora corrente; non esiste un valore salvato che possa contraddirla. | BR-01 |
| RNF-R05 | Se l'apertura di una consultazione non va a buon fine, non resta visibile nessuna consultazione incompleta (senza perimetro o senza elementi esistenti). | UC2 (garanzia minima) |
| RNF-R06 | Dopo l'apertura, una consultazione non dipende più da OpenStreetMap: perimetro ed elementi esistenti si leggono dalla copia salvata nel database. | UC2 (garanzia di successo) |
| RNF-R07 | Ogni account ha il suo profilo, con il nome (e l'eventuale comune) dati alla registrazione: non esiste un account senza profilo. | UC1; [07](07-decisioni.md) (10/12) |
| RNF-R08 | Se il salvataggio di una valutazione non riesce, l'interfaccia torna alla valutazione precedente: ciò che è mostrato coincide sempre con ciò che è salvato. | UC4 (8a) |
| RNF-R09 | I testi inseriti dagli utenti (nomi, titoli, descrizioni, commenti) sono sempre mostrati come testo, mai interpretati come HTML. | UC1–UC4 |
| RNF-R10 | L'email di un utente non è mai mostrata ad altri utenti né restituita dalle API pubbliche: resta nel servizio di autenticazione. | UC1; [05](05-api-rest.md) |
| RNF-R11 | L'abilitazione a promotore e il nome di un promotore non si modificano dall'applicazione, nemmeno con richieste costruite a mano. | BR-02, BR-11; [03](03-modello-dati.md) |
| RNF-R12 | Le password sono gestite solo dal servizio di autenticazione e hanno almeno 8 caratteri (\*). | UC1 |
| RNF-R13 | Nel bundle dell'applicazione compare solo la chiave pubblica (*publishable*) di Supabase; nessuna chiave con privilegi amministrativi, né il file `.env.local`, finisce nel repository. | documento del professore, §2 |

### Prestazioni

Si misurano con gli strumenti per sviluppatori del browser, su un portatile di fascia media con una
connessione domestica e sui dati della demo (gli spazi pubblici dell'Aquila).

| ID | Requisito | Fonte |
|---|---|---|
| RNF-P01 | Dopo ogni aggiunta, spostamento o rimozione di un elemento, l'editor aggiorna costo, avvisi e computo metrico entro 200 ms (\*), senza attendere risposte dal server. | UC3 |
| RNF-P02 | L'editor rispetta il limite di RNF-P01 anche con 300 elementi (\*) sulla mappa, tra esistenti e nuovi. | UC3 |
| RNF-P03 | I dati dell'elenco delle consultazioni, della pagina di una consultazione e della pagina di una proposta compaiono entro 2 secondi (\*) dalla richiesta; lo sfondo della mappa può completarsi dopo. | UC4 |
| RNF-P04 | Se una richiesta a OpenStreetMap non risponde entro 30 secondi (\*), o risponde con un errore (il servizio pubblico a volte risponde 503 per sovraccarico), il sistema la considera fallita e offre di riprovare. | UC2 (4-6a); [06](06-fonti-dati.md) |

### Supportabilità

| ID | Requisito | Fonte |
|---|---|---|
| RNF-S01 | Tutte le chiamate al server stanno in un solo modulo, `src/api.js`; i component non chiamano mai `fetch` direttamente. Cambiare server richiede di modificare solo quel modulo. | documento del professore, §2 |
| RNF-S02 | Aggiungere una regione richiede solo di importarne il prezzario e associarne le voci ai tipi del catalogo, senza modificare il codice dell'applicazione. | estensione E12; [06](06-fonti-dati.md) |
| RNF-S03 | Ogni voce di prezzo porta regione e anno; un nuovo prezzario annuale si importa accanto ai precedenti senza cambiare i costi delle consultazioni già aperte (BR-04). | UC2, UC3 |
| RNF-S04 | Lo schema del database, i vincoli, le policy e i trigger sono definiti in file SQL versionati in `supabase/migrations/`, da cui il database si ricrea da zero. | README del repository |
| RNF-S05 | I dati importati (prezzario, catalogo, comuni) sono nel repository, in `data/`, ciascuno con la sua fonte; il prezzario si rigenera dal PDF ufficiale con `scripts/estrai-prezzario.mjs`. | [06](06-fonti-dati.md) |
| RNF-S06 | Il codice non dà errori con la configurazione ESLint del progetto (`npm run lint`). | configurazione del progetto |

### Vincoli di progettazione e implementazione

| ID | Vincolo | Fonte |
|---|---|---|
| RNF-C01 | Front end in React 19 su Vite, con i component in file `.jsx`. | documento del professore, §2 |
| RNF-C02 | Una sola tecnologia di stile, usata in modo coerente in tutta l'applicazione. | documento del professore, §2 |
| RNF-C03 | Navigazione con React Router: ogni vista ha il suo URL. | documento del professore, §1–2; [04](04-architettura.md) |
| RNF-C04 | Server: Supabase (PostgreSQL con PostGIS, PostgREST, Auth), usato anche in sviluppo al posto di json-server. Nel database, oltre a tabelle, vincoli e policy, ci sono solo due trigger scritti da noi: `valida_proposta` (BR-06) e `handle_new_user` (RNF-R07). Nessuna funzione RPC: costo, computo, medie delle valutazioni e ordinamenti si calcolano nel front end. | rilievi del professore del 24/11; [04](04-architettura.md), [05](05-api-rest.md) |
| RNF-C05 | Esclusi: un server proprio su una PaaS gratuita, framework con rendering lato server (Next.js, Remix), Docker. | documento del professore, §2 |
| RNF-C06 | Il front end è pubblicato su Vercel; URL e chiave pubblica di Supabase sono impostati nelle variabili d'ambiente di Vercel. | documento del professore, §2 |
| RNF-C07 | Chiunque abbia il link dell'applicazione pubblicata può registrarsi e usarla, senza passaggi che dipendano da noi. | documento del professore, §2 |
| RNF-C08 | L'applicazione parte da un clone pulito con `npm install` e `npm run dev`, seguendo il README, che spiega come creare `.env.local` a partire da `.env.example`. | documento del professore, §2 |
| RNF-C09 | L'applicazione funziona nelle ultime due versioni di Chrome, Firefox, Edge e Safari (\*). | — |

### Interfacce con sistemi esterni

| ID | Requisito | Fonte |
|---|---|---|
| RNF-I01 | **Supabase** (database e autenticazione con email e password): tutte le comunicazioni avvengono via HTTPS, attraverso `src/api.js` (RNF-S01). | documento del professore, §2 |
| RNF-I02 | **Nominatim**: il sistema rispetta la policy d'uso del servizio pubblico, cioè al massimo una richiesta al secondo per l'intera applicazione, nessuna ricerca automatica mentre si digita, richieste che identificano l'applicazione, attribuzione di OpenStreetMap sui risultati (RNF-L01). In Placecraft la ricerca parte solo su richiesta del promotore. | UC2; Nominatim Usage Policy; [06](06-fonti-dati.md) |
| RNF-I03 | **Overpass**: interrogato solo durante l'apertura di una consultazione, una volta per lo spazio scelto; il risultato è copiato nel database (RNF-R06). | UC2; [06](06-fonti-dati.md) |
| RNF-I04 | **Tile della mappa (OpenFreeMap)**: usate solo per lo sfondo della mappa, con l'attribuzione richiesta dal servizio (RNF-L02). | [06](06-fonti-dati.md) |
| RNF-I05 | **Elenco dei comuni (ISTAT)**: importato una volta nel database da `data/comuni_abruzzo.json`; l'applicazione non lo richiede all'ISTAT durante l'uso. | [06](06-fonti-dati.md) |

### Aspetti legali

| ID | Requisito | Fonte |
|---|---|---|
| RNF-L01 | Ogni mappa, e la lista dei risultati della ricerca dello spazio, mostra senza che l'utente debba interagire l'attribuzione «© OpenStreetMap contributors» con il collegamento alla pagina del copyright. Vale anche per perimetri ed elementi copiati nel database (licenza ODbL). | [06](06-fonti-dati.md); Nominatim Usage Policy |
| RNF-L02 | Ogni mappa mostra anche l'attribuzione delle tile richiesta da OpenFreeMap. | [06](06-fonti-dati.md) |
| RNF-L03 | Ogni costo mostrato è accompagnato dalla dicitura «stima indicativa, IVA esclusa»; il computo metrico riporta la fonte: «Prezzi: Prezzario Regione Abruzzo 2026 (DGR 434/2026)». La fonte si cita senza link diretto al sito della Regione. | [06](06-fonti-dati.md) |
| RNF-L04 | L'applicazione riporta la fonte dell'elenco dei comuni come chiede la licenza CC BY 4.0: «Elenco dei comuni: ISTAT, 21/02/2026, CC BY 4.0; estratti i comuni d'Abruzzo», con il link alla licenza. | [06](06-fonti-dati.md) |
| RNF-L05 | Il sistema raccoglie solo i dati personali necessari: email e password per l'accesso, il nome e, facoltativamente, il comune. Nome e comune sono **pubblici**, e la registrazione lo dice al cittadino prima che li inserisca. | UC1; [07](07-decisioni.md) (10/12) |
| RNF-L06 | Il README e l'applicazione dichiarano che Placecraft è un progetto didattico e non commerciale. | — |

### Aspetti operativi

| ID | Requisito | Fonte |
|---|---|---|
| RNF-O01 | Il progetto Supabase della demo è attivo durante le sessioni d'esame. Nel piano gratuito i progetti con poca attività per una settimana vengono sospesi: va controllato, e se serve riattivato, prima di ogni consegna e di ogni appello. | documentazione di Supabase |
| RNF-O02 | L'abilitazione di un promotore (BR-02) segue una procedura scritta nel README: chi la esegue, dove (editor delle tabelle di Supabase), quali campi imposta (abilitazione e nome dell'ente). | BR-02 |

### Tracciabilità dei requisiti speciali

I «Requisiti speciali» delle schede sono stati spostati in questa sezione; nelle schede resta il
riferimento.

| Scheda | Requisito speciale (testo originale) | Ora |
|---|---|---|
| UC2 | Mentre attende OpenStreetMap, il sistema mostra che sta caricando. | RNF-U03 |
| UC2 | La ricerca parte su richiesta del promotore, non a ogni tasto. | RNF-I02 |
| UC3 | Costo, avvisi e computo si aggiornano subito a ogni mossa. | RNF-P01 |
| UC3 | La verifica del passo 10 non si fida dei calcoli fatti nel browser del cittadino. | RNF-R02 |
| UC3 | I messaggi di rifiuto spiegano il motivo in parole comprensibili. | RNF-U04 |
| UC4 | Accanto alla valutazione media si mostra sempre il numero di valutazioni. | RNF-U08 |
| UC4 | L'ordinamento per valutazione usa la media; a parità, prima la proposta con più valutazioni. | resta in UC4: è un requisito funzionale, perché dice *che cosa* fa l'ordinamento |
| UC4 | Una ricerca con filtri e ordinamento si può ricaricare o condividere come link. | RNF-U09 |

Anche le «Regole comuni» della sezione [Nucleo](#nucleo) rimandano qui: scadenza (BR-01), stima e fonte
dei costi (RNF-L03), attribuzione di OpenStreetMap (RNF-L01).
