# 04 · Architettura

> Bozza da completare man mano che il codice prende forma. I vincoli e i requisiti non funzionali che
> l'architettura deve rispettare (`RNF-…`) sono in [02](02-requisiti-e-casi-d-uso.md#requisiti-non-funzionali).

## Stack (vincoli del corso)

- **React 19 + Vite**, React Router per le viste.
- **Stato**: Context + `useReducer` (niente Redux). L'editor usa `useReducer`; come estensione, `{ past, present, future }` per annulla/ripeti.
- **Dati**: tutte le chiamate passano da `src/api.js` (RNF-S01), verso **Supabase fin dallo sviluppo** (PostgREST, Auth, policy RLS, PostGIS). Niente json-server: `valida_proposta` esiste solo nel database (indicazione del professore).
- **Deploy**: Vercel per il front end, Supabase per i dati (RNF-C06).
- **Non usati** (esclusi dal corso): server nostro, Next.js, Docker, realtime multiplayer.

## Viste (prima ipotesi)

| Percorso | Vista |
|---|---|
| `/` | elenco delle consultazioni |
| `/consultazioni/:id` | una consultazione e le sue proposte |
| `/consultazioni/:id/proponi` | editor, nuova proposta |
| `/proposte/:id` | dettaglio di una proposta |
| `/proposte/:id/rielabora` | editor, rielaborazione (estensione) |
| `/nuova` | apertura di una consultazione (solo per un promotore) |
| `/registrati` | registrazione: nome, email, password, comune facoltativo (UC1) |
| `/accedi` | accesso con email e password (UC1); dopo l'accesso si torna alla pagina di partenza (RNF-U10) |
| `/account` | il proprio nome (non per un promotore) e il proprio comune (cambiarlo o toglierlo); uscita |
| `/profilo` | il proprio profilo (estensione) |

## Stato

- **Stato dell'applicazione** (Context): utente corrente (`AuthProvider`), con nome, `is_promoter` e comune letti dalla tabella `profiles` e aggiornati dopo una modifica dall'account. La sessione resta attiva se si ricarica la pagina, finché l'utente non esce (UC1). Se l'URL della home non ha filtri, il filtro iniziale è il comune dell'utente (o nessun comune), con le sole consultazioni aperte.
- **Stato del componente**: l'editor (`useReducer`), i filtri (nell'URL, non nello stato).
- **Stato derivato** (calcolato, non salvato): costo, avvisi, computo metrico, media delle valutazioni, stato aperta/chiusa di una consultazione (dalla scadenza: BR-01, RNF-R04); nelle estensioni anche le differenze tra originale e rielaborazione e la sintesi per il promotore.

## La regola lato database

`valida_proposta` è una funzione PostgreSQL (trigger sul passaggio da bozza a pubblicata) che fa
rispettare BR-06 (RNF-R02). Ricalcola il
costo da elementi → composizioni → voci del prezzario (regione e anno della consultazione) e controlla
con PostGIS che ogni elemento stia nel perimetro, aree escluse comprese. Il browser fa lo stesso
calcolo per la risposta immediata; il database è l'unico che conta.

Accanto a `valida_proposta` c'è solo `handle_new_user`, il trigger che crea il profilo alla registrazione
([03](03-modello-dati.md)). Sono due trigger: niente funzioni RPC (RNF-C04). Il costo e la sintesi per il
promotore si calcolano nel front end, a partire dai dati letti con PostgREST.
