# 03 · Modello dei dati

> Bozza: nomi delle tabelle e delle colonne da confermare quando scriviamo lo schema in
> `supabase/migrations/`.

## Entità

| Entità | Che cos'è | Relazioni |
|---|---|---|
| **Utente** | account di Supabase Auth (`auth.users`); in `profiles` il **nome** mostrato agli altri (obbligatorio; per un promotore, il nome pubblico mostrato sulle sue consultazioni, es. «Comune di Celano»), il campo **`is_promoter`** (boolean, impostato a mano) e il **comune** (facoltativo) | promuove consultazioni (se `is_promoter`); scrive proposte, valutazioni, commenti |
| **Comune** | un comune d'Abruzzo dall'elenco ISTAT: codice ISTAT (chiave), nome, sigla della provincia; caricato una volta da `data/comuni_abruzzo.json` | scelto dagli utenti come «il tuo comune»; ogni consultazione è in un comune |
| **Consultazione** | uno spazio reale: comune, perimetro (poligono PostGIS, con le aree escluse), budget, scadenza, stato, **regione e anno del prezzario**, fissati alla creazione | ha un promotore, un inventario, molte proposte |
| **Tipo di elemento** | il catalogo: albero, panchina, cestino, fontanella, rastrelliera, tavolo pic-nic, lampione, area giochi | composto da voci del prezzario |
| **Voce del prezzario** | codice, descrizione, unità, prezzo, regione, anno | entra nei tipi tramite la Composizione |
| **Composizione** | quante unità di una voce servono per un tipo (es. cestino = 2 voci) | molti a molti tra tipo e voce, con quantità |
| **Elemento esistente** | elemento già presente nello spazio (da OSM; corretto dal promotore come estensione), con posizione | appartiene a una consultazione; ha un tipo |
| **Proposta** | titolo e descrizione (obbligatori); bozza o pubblicata; una sola bozza per utente e consultazione; estensione: può rielaborarne un'altra (`rielabora_id`) | di un utente e di una consultazione; ha elementi, valutazioni, commenti |
| **Elemento della proposta** | un'azione con posizione: `aggiunto` (elemento nuovo, ha un costo), `spostato` o `rimosso` (riferito a un elemento esistente, costo zero) | appartiene a una proposta; ha un tipo; ha commenti |
| **Valutazione** | da 1 a 5 stelle a passi di 0,5 (`valore`), sull'intera proposta; si cambia o si ritira finché la consultazione è aperta | utente ↔ proposta, unico per coppia |
| **Commento** | nucleo: testo su una proposta; estensione: ancorato a un elemento | utente ↔ proposta; estensione: `elemento_id` facoltativo |

## Regole

| Regola | Dove si fa rispettare |
|---|---|
| Una valutazione per utente per proposta | vincolo `unique (utente_id, proposta_id)` |
| Valore da 1 a 5, a passi di 0,5 | `check (valore between 1 and 5 and valore * 2 = floor(valore * 2))` |
| Non si valuta la propria proposta | policy |
| Si valuta solo a consultazione aperta | policy |
| Solo un promotore apre una consultazione | policy: `exists (select 1 from profiles where id = auth.uid() and is_promoter)` |
| Solo il promotore della consultazione modifica l'inventario (estensione) | policy |
| Inventario bloccato dopo la prima proposta pubblicata (estensione) | policy / trigger |
| Una proposta si modifica solo da bozza, e solo dall'autore | policy di `update`: `autore = auth.uid() and stato = 'bozza'` |
| Si elimina solo una bozza, e solo dall'autore; una proposta pubblicata non si elimina | policy di `delete`: `autore = auth.uid() and stato = 'bozza'` |
| Una sola bozza per utente e consultazione | indice unico parziale su `(autore, consultazione_id) where stato = 'bozza'` |
| Titolo e descrizione obbligatori | `not null` e `check (length(trim(...)) > 0)` |
| Una valutazione si cambia o si ritira solo dal suo autore e a consultazione aperta | policy di `update` e `delete` sulle valutazioni |
| Un commento si modifica o elimina solo dal suo autore e a consultazione aperta | policy di `update` e `delete` su commenti |
| Dopo la scadenza: niente pubblicazioni, valutazioni, commenti | policy: `now() < scadenza` della consultazione |
| Il comune di un utente o di una consultazione è uno dei comuni dell'elenco | chiave esterna verso `comuni` |
| Ogni account ha il suo profilo, con il nome dato alla registrazione | trigger **`handle_new_user`** su `auth.users`: crea la riga di `profiles` con nome e comune passati alla registrazione; `is_promoter` resta `false` |
| Il nome non è vuoto | `check (length(trim(nome)) between 2 and 60)` |
| Un utente modifica solo il proprio profilo, e solo nome e comune | policy di `update` su `profiles` (`id = auth.uid()`); `grant update (nome, comune) on profiles to authenticated`, nessun'altra colonna |
| Un promotore non cambia il proprio nome | nella stessa policy, `with check`: `not is_promoter or nome = (select p.nome from profiles p where p.id = auth.uid())` |
| `is_promoter` non si modifica dall'app | escluso dal `grant` qui sopra; lo impostiamo a mano, insieme al nome pubblico |
| Bozze visibili solo all'autore | policy di `select` |
| Una proposta pubblicata è dentro il budget e dentro il perimetro | **`valida_proposta`** (funzione del database): ricalcola il costo da composizioni e prezzario e controlla con `ST_Contains` ogni elemento, compresi gli esistenti spostati; nel costo entrano solo gli elementi `aggiunto` |

## Decisioni aperte

- Ritirare una proposta pubblicata (estensione E3): che cosa succede a valutazioni e commenti.
- Voci da confermare nel PDF (es. U.07.10.440: include la messa a dimora?).
