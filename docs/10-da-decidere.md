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

D1–D10 sono state decise il 10/12 ([07](07-decisioni.md)). Resta una questione, da affrontare solo
insieme alla sua estensione:

| # | Questione | Quando | Documenti che tocca |
|---|---|---|---|
| D11 | **Ritiro di una proposta pubblicata (E3)**: che cosa succede a valutazioni e commenti che ha ricevuto? Restano visibili, si nascondono con la proposta o si cancellano? | quando si sviluppa E3 | [02](02-requisiti-e-casi-d-uso.md) (BR-08), [03](03-modello-dati.md) |

## 3. Da verificare

| # | Che cosa | Chi / come |
|---|---|---|
| V2 | Codici e prezzi del prezzario estratto (`data/prezzario_…json`) e nomi e codici dei comuni (`data/comuni_abruzzo.json`) | confronto a campione con il PDF e con il file ISTAT ([08](08-uso-ai.md)) |
| V3 | I fatti citati nei requisiti non funzionali: la policy d'uso di Nominatim, la sospensione dei progetti Supabase del piano gratuito, i limiti del servizio email integrato di Supabase, i valori di default di Supabase Auth (conferma dell'email attiva, password di almeno 6 caratteri) | rilettura delle pagine ufficiali prima della consegna ([08](08-uso-ai.md)) |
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
| A4 | **Restare autenticati dopo aver ricaricato la pagina** | la sessione andrebbe salvata nel browser (per esempio in `localStorage`), dove qualunque script della pagina può leggerla (RNF-R12) |
