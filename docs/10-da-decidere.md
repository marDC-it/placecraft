# 10 · Da decidere e possibili aggiunte

Tutto ciò che è ancora aperto, in un solo posto, perché il gruppo abbia una visione chiara di che cosa
resta da stabilire. I requisiti ([02](02-requisiti-e-casi-d-uso.md)) dicono che cosa farà il sistema;
qui stanno le domande a cui non abbiamo ancora risposto.

Come si usa: quando una questione si decide, la decisione si registra in [07](07-decisioni.md) con data
e motivo, si aggiornano i documenti che la riguardano e la riga si toglie da qui.

## 1. Da completare per la consegna del 15 dicembre

| # | Che cosa | Dove |
|---|---|---|
| F1 | Mockup delle schermate del nucleo: apertura di una consultazione (UC2); editor (UC3); elenco delle consultazioni, pagina di una consultazione, pagina di una proposta (UC4); in forma semplice registrazione, accesso e account (UC1) | [02](02-requisiti-e-casi-d-uso.md), sezione Nucleo |

## 2. Da decidere

| # | Questione | Perché conta | Possibili scelte | Dove ricade |
|---|---|---|---|---|
| D1 | **Valori dei requisiti non funzionali** segnati con (\*) | un requisito si può verificare solo con un valore preciso, e all'orale va saputo motivare | proposte attuali: 360 e 768 px CSS (RNF-U01); 200 ms (RNF-P01); 300 elementi (RNF-P02); 2 secondi (RNF-P03); 30 secondi (RNF-P04); 8 caratteri per la password (RNF-R12); da 2 a 60 caratteri per il nome (BR-11); ultime due versioni di Chrome, Firefox, Edge, Safari (RNF-C09) | [02](02-requisiti-e-casi-d-uso.md), requisiti non funzionali |
| D2 | **Contrassegno del promotore** | il nome è libero e non unico: senza un segno che solo il sistema può assegnare, un cittadino può chiamarsi «Comune di Celano» e commentare come se fosse il Comune | (a) contrassegno «Promotore» accanto al nome, su consultazioni e commenti; (b) nessun contrassegno, rischio dichiarato | RNF-U11; UC4; mockup della pagina di una proposta |
| D3 | **Il promotore nelle consultazioni che ha aperto** | una sua valutazione peserebbe sulla classifica che lui stesso deve leggere | (a) può tutto, come un cittadino; (b) non propone e non valuta, ma commenta; (c) solo commenti | eventuale nuova regola di dominio; UC3, UC4; policy in [03](03-modello-dati.md) |
| D4 | **Seconda consultazione sullo stesso spazio** | due consultazioni aperte sullo stesso parco dividerebbero le proposte | (a) permessa; (b) vietata finché la prima è aperta (nuova estensione in UC2 e vincolo nel database) | UC2; [03](03-modello-dati.md) |
| D5 | **Consultazione mai salvata a metà** | consultazione, perimetro ed elementi esistenti stanno in tabelle diverse; con le sole chiamate PostgREST non si salvano in un'unica transazione | (a) perimetro ed elementi nella riga della consultazione; (b) consultazione visibile solo quando gli elementi sono salvati; (c) un terzo trigger, da motivare come gli altri due | RNF-R05; [03](03-modello-dati.md); [04](04-architettura.md) |
| D6 | **Diagramma dei casi d'uso** | il testo dice che UC1 è inclusa da UC2–UC4, ma il diagramma non la mostra | (a) aggiungere UC1 con le relazioni «include»; (b) lasciarlo com'è, come scritto in [02](02-requisiti-e-casi-d-uso.md) | `img/casi-d-uso.svg` |
| D7 | **Come `valida_proposta` comunica il motivo di un rifiuto** | il cittadino deve capire perché la pubblicazione è stata rifiutata, in parole comprensibili | da definire con lo schema del database | UC3 (10c); RNF-U04 |
| D8 | **`fetch` scritto a mano o supabase-js in `src/api.js`** | cambia come si scrivono tutte le chiamate al server, e va motivato nella relazione | (a) `fetch`, come insegnato nel corso; (b) supabase-js, più comodo per l'autenticazione | RNF-S01; [04](04-architettura.md) |
| D9 | **Progetto Supabase per lo sviluppo** | da questo dipendono i dati di prova condivisi e l'avvio da clone pulito | (a) un progetto condiviso; (b) uno per ciascuno, con lo stesso schema da `supabase/migrations/` | RNF-C08, RNF-S04 |
| D10 | **Esclusioni da mostrare nel computo** (es. allaccio idrico, pavimentazione antitrauma) | il computo deve dire che cosa la stima non comprende | da definire voce per voce | UC3; RNF-L03 |

## 3. Da verificare

| # | Che cosa | Chi / come |
|---|---|---|
| V1 | La voce U.07.10.440 del prezzario include la messa a dimora dell'albero? | lettura del PDF del prezzario |
| V2 | Codici e prezzi del prezzario estratto (`data/prezzario_…json`) e nomi e codici dei comuni (`data/comuni_abruzzo.json`) | confronto a campione con il PDF e con il file ISTAT ([08](08-uso-ai.md)) |
| V3 | I fatti citati nei requisiti non funzionali: la policy d'uso di Nominatim, la sospensione dei progetti Supabase del piano gratuito, i limiti del servizio email integrato di Supabase | rilettura delle pagine ufficiali prima della consegna ([08](08-uso-ai.md)) |
| V4 | Il testo esatto dell'attribuzione richiesta da OpenFreeMap | quando scegliamo la libreria della mappa ([06](06-fonti-dati.md)) |
| V5 | Interesse per la CINI Smart City University Challenge: conferma dell'ateneo | manifestazione d'interesse entro il 27/03/2027 |

## 4. Possibili aggiunte future

Non fanno parte del nucleo e non servono per l'esame; si possono valutare dopo, insieme alle estensioni
E1–E13 elencate in [02](02-requisiti-e-casi-d-uso.md).

| # | Aggiunta | Da tenere presente |
|---|---|---|
| A1 | **Conferma dell'email alla registrazione**: dopo la registrazione il sistema invia un link e l'account si attiva solo quando il cittadino lo apre | con il servizio email integrato di Supabase le email arrivano solo ai membri del team del progetto, con un limite molto basso: chi non è nel team non potrebbe registrarsi, contro RNF-C07. Servirebbe un servizio email esterno (SMTP). Oggi, senza conferma, il sistema non verifica che l'email appartenga a chi si registra |
| A2 | **Recupero della password** | anch'esso richiede l'invio di email (vedi A1) |
| A3 | **Cancellazione del proprio account** | va deciso che cosa succede a proposte, valutazioni e commenti dell'utente |
