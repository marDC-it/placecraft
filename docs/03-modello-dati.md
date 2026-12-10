# 03 · Modello dei dati

> Bozza: nomi delle tabelle e delle colonne da confermare quando scriviamo lo schema in
> `supabase/migrations/`. Le regole di dominio (`BR-…`) e i requisiti non funzionali (`RNF-…`) citati
> qui sono definiti in [02](02-requisiti-e-casi-d-uso.md#requisiti-non-funzionali).

## Entità

| Entità | Che cos'è | Relazioni |
|---|---|---|
| **Utente** | account di Supabase Auth (`auth.users`, dove resta l'email, mai esposta: RNF-R09); in `profiles` il **nome** mostrato agli altri (obbligatorio, BR-11; per un promotore, il nome dell'ente mostrato sulle sue consultazioni, es. «Comune di Celano», fissato all'abilitazione), il campo **`is_promoter`** (boolean, impostato a mano, BR-02) e il **comune** (facoltativo, BR-12) | promuove consultazioni (se `is_promoter`); scrive proposte, valutazioni, commenti |
| **Comune** | un comune d'Abruzzo dall'elenco ISTAT: codice ISTAT (chiave), nome, sigla della provincia; caricato una volta da `data/comuni_abruzzo.json` | scelto dagli utenti come «il tuo comune»; ogni consultazione è in un comune |
| **Consultazione** | uno spazio reale: nome, descrizione, comune, perimetro (poligono PostGIS, con le aree escluse), budget, scadenza, **regione e anno del prezzario**, fissati alla creazione (BR-04). Lo stato (aperta o chiusa) **non si salva**: si ricava dalla scadenza (BR-01). Il campo **`completa`** (boolean, falso alla creazione) diventa vero quando perimetro ed elementi esistenti sono salvati (RNF-R04) | ha un promotore, un inventario, molte proposte |
| **Tipo di elemento** | il catalogo: albero, panchina, cestino, fontanella, rastrelliera, tavolo pic-nic, lampione, area giochi | composto da voci del prezzario |
| **Voce del prezzario** | codice, descrizione, unità, prezzo, regione, anno | entra nei tipi tramite la Composizione |
| **Composizione** | quante unità di una voce servono per un tipo (es. cestino = 2 voci) | molti a molti tra tipo e voce, con quantità |
| **Elemento esistente** | elemento già presente nello spazio (da OSM; corretto dal promotore come estensione), con posizione | appartiene a una consultazione; ha un tipo |
| **Proposta** | titolo e descrizione (obbligatori); bozza o pubblicata; una sola bozza per utente e consultazione; estensione: può rielaborarne un'altra (`rielabora_id`) | di un utente e di una consultazione; ha elementi, valutazioni, commenti |
| **Elemento della proposta** | un'azione con posizione: `aggiunto` (elemento nuovo, ha un costo), `spostato` o `rimosso` (riferito a un elemento esistente, costo zero) | appartiene a una proposta; ha un tipo; estensione E5: può avere commenti ancorati |
| **Valutazione** | da 1 a 5 stelle a passi di 0,5 (`valore`), sull'intera proposta; si cambia o si ritira finché la consultazione è aperta | utente ↔ proposta, unico per coppia |
| **Commento** | nucleo: testo su una proposta; estensione: ancorato a un elemento | utente ↔ proposta; estensione: `elemento_id` facoltativo |

## Regole

Come il database fa rispettare le regole di dominio (RNF-R03). La colonna «Rif.» rimanda alla regola o al
requisito in [02](02-requisiti-e-casi-d-uso.md#requisiti-non-funzionali).

| Regola | Rif. | Dove si fa rispettare |
|---|---|---|
| Una valutazione per utente per proposta | BR-09 | vincolo `unique (utente_id, proposta_id)` |
| Valore da 1 a 5, a passi di 0,5 | BR-09 | `check (valore between 1 and 5 and valore * 2 = floor(valore * 2))` |
| Non si valuta la propria proposta | BR-09 | policy |
| Si valuta solo a consultazione aperta | BR-01 | policy |
| Solo un promotore apre una consultazione | BR-02 | policy: `exists (select 1 from profiles where id = auth.uid() and is_promoter)` |
| Solo il promotore della consultazione modifica l'inventario (estensione E7) | — | policy |
| Inventario bloccato dopo la prima proposta pubblicata (estensione E7) | — | policy / trigger |
| Una proposta si modifica solo da bozza, e solo dall'autore | BR-07, BR-08 | policy di `update`: `autore = auth.uid() and stato = 'bozza'` |
| Si elimina solo una bozza, e solo dall'autore; una proposta pubblicata non si elimina | BR-07, BR-08 | policy di `delete`: `autore = auth.uid() and stato = 'bozza'` |
| Una sola bozza per utente e consultazione | BR-07 | indice unico parziale su `(autore, consultazione_id) where stato = 'bozza'` |
| Bozze visibili solo all'autore | BR-07 | policy di `select` |
| Titolo e descrizione obbligatori | UC3 | `not null` e `check (length(trim(...)) > 0)` |
| Una valutazione si cambia o si ritira solo dal suo autore e a consultazione aperta | BR-10 | policy di `update` e `delete` sulle valutazioni |
| Un commento si modifica o elimina solo dal suo autore e a consultazione aperta | BR-10 | policy di `update` e `delete` su commenti |
| Dopo la scadenza: niente pubblicazioni, valutazioni, commenti | BR-01 | policy: `now() < scadenza` della consultazione |
| Lo stato di una consultazione non si salva | BR-01 | nessuna colonna `stato` in `consultazioni`: filtri e policy confrontano `scadenza` con l'ora corrente. (La colonna `stato` di `proposte`, bozza o pubblicata, resta: lì lo stato cambia per un'azione del cittadino, non per il tempo) |
| Una consultazione è visibile a tutti solo quando è completa | RNF-R04 | colonna `completa` (`default false`); policy di `select`: `completa or promotore = auth.uid()`; il promotore modifica solo `completa` della propria consultazione (`grant update (completa)`, policy `promotore = auth.uid()`). L'app la segna completa dopo aver salvato gli elementi esistenti; gli elenchi filtrano `completa = true` |
| Il promotore non propone e non valuta nelle proprie consultazioni | BR-13 | policy di `insert` su proposte e valutazioni: la consultazione della proposta non ha `promotore = auth.uid()` |
| Il comune di un utente o di una consultazione è uno dei comuni dell'elenco | BR-12 | chiave esterna verso `comuni` |
| Ogni account ha il suo profilo, con il nome dato alla registrazione | RNF-R06 | trigger **`handle_new_user`** su `auth.users`: crea la riga di `profiles` con nome e comune passati alla registrazione; `is_promoter` resta `false` |
| Il nome non è vuoto e non è troppo lungo | BR-11 | `check (length(trim(nome)) between 2 and 60)` |
| Un utente modifica solo il proprio profilo, e solo nome e comune | BR-11, BR-12 | policy di `update` su `profiles` (`id = auth.uid()`); `grant update (nome, comune) on profiles to authenticated`, nessun'altra colonna |
| Un promotore non cambia il proprio nome | BR-11, RNF-R10 | nella stessa policy, `with check`: `not is_promoter or nome = (select p.nome from profiles p where p.id = auth.uid())` (da provare con un test) |
| `is_promoter` non si modifica dall'app | BR-02, RNF-R10 | escluso dal `grant` qui sopra; lo impostiamo a mano, insieme al nome dell'ente (RNF-O02) |
| Una proposta pubblicata è dentro il budget e dentro il perimetro | BR-06, RNF-R02 | **`valida_proposta`** (trigger sul passaggio da bozza a pubblicata): ricalcola il costo da composizioni e prezzario e controlla con `ST_Contains` ogni elemento aggiunto o spostato, aree escluse comprese; nel costo entrano solo gli elementi `aggiunto` (BR-05). Se rifiuta, solleva un errore con un codice (`fuori_budget`, `fuori_perimetro`) e i dettagli, che il front end traduce in un messaggio ([04](04-architettura.md)) |

## Decisioni aperte

- Ritirare una proposta pubblicata (estensione E3): che cosa succede a valutazioni e commenti.
- Voci da confermare nel PDF (es. U.07.10.440: include la messa a dimora?).
