# 05 · API REST

Le API di Placecraft sono quelle che **Supabase genera automaticamente** dalle tabelle e dalle funzioni
del database (PostgREST). Non sono API progettate e scritte da noi: le documentiamo perché altri possano
usarle, nient'altro. Con la chiave publishable, le policy mostrano solo i dati pubblici: consultazioni,
proposte pubblicate con i loro elementi, valutazioni, commenti, nome e comune dei profili, catalogo,
prezzario e comuni. Le bozze le vede solo il loro autore (BR-07); l'email non è mai esposta (RNF-R10).
Le scritture richiedono un utente autenticato e passano dalle policy ([03](03-modello-dati.md)).

## Lettura

| Metodo e percorso | Che cosa restituisce |
|---|---|
| `GET /rest/v1/consultazioni` | le consultazioni; filtri e ordinamenti dall'URL. Lo stato non è una colonna (BR-01, RNF-R04): le aperte sono quelle con la scadenza nel futuro, es. `?scadenza=gt.2026-12-10T10:00:00Z&order=scadenza` (l'istante è quello corrente, calcolato dal browser); le chiuse con `scadenza=lte.…`; per comune `&comune=eq.<codice ISTAT>` |
| `GET /rest/v1/proposte?consultazione_id=eq.ID&stato=eq.pubblicata` | le proposte pubblicate di una consultazione |
| `GET /rest/v1/elementi_proposta?proposta_id=eq.ID` | gli elementi di una proposta, con posizione e tipo |
| `GET /rest/v1/valutazioni?proposta_id=eq.ID` | le valutazioni di una proposta; media e numero si calcolano nel front end |
| `GET /rest/v1/commenti?proposta_id=eq.ID&order=creato_il` | i commenti di una proposta, in ordine di data |
| `GET /rest/v1/tipi_elemento` | il catalogo |
| `GET /rest/v1/comuni?order=nome` | l'elenco dei comuni d'Abruzzo |
| `GET /rest/v1/profiles?select=id,nome,is_promoter,comune` | i profili: il nome mostrato accanto a proposte, commenti e consultazioni; l'email resta in `auth.users` e non è esposta |
| `GET /rest/v1/voci_prezzario?codice=like.ABR26_U.06*` | le voci del prezzario caricate |

## Scrittura

| Metodo e percorso | Che cosa fa | Caso d'uso |
|---|---|---|
| `POST /rest/v1/consultazioni` (poi gli elementi esistenti) | apre una consultazione (solo un promotore, BR-02) | UC2 |
| `POST /rest/v1/proposte`, `POST /rest/v1/elementi_proposta` | crea la bozza e i suoi elementi | UC3 |
| `PATCH /rest/v1/proposte?id=eq.ID` | modifica la bozza; con `stato` = `pubblicata` la pubblica, e il trigger `valida_proposta` la accetta o la rifiuta (BR-06) | UC3 |
| `DELETE /rest/v1/proposte?id=eq.ID` | elimina la bozza (solo una bozza, solo l'autore: BR-07, BR-08) | UC3 |
| `POST`, `PATCH`, `DELETE /rest/v1/valutazioni` | dà, cambia, ritira una valutazione (BR-09, BR-10) | UC4 |
| `POST`, `PATCH`, `DELETE /rest/v1/commenti` | scrive, modifica, elimina un commento (BR-10) | UC4 |
| `PATCH /rest/v1/profiles?id=eq.ID` | cambia nome e comune del proprio profilo (BR-11, BR-12) | UC1 |

Registrazione, accesso e uscita usano le API di autenticazione di Supabase (`/auth/v1/…`), non PostgREST.

I nomi delle tabelle e delle colonne sono provvisori.

## Niente funzioni RPC

Non scriviamo funzioni SQL da chiamare come `/rest/v1/rpc/…`. Il costo di una proposta, la media delle
valutazioni con l'ordinamento delle proposte e la sintesi per il promotore (estensione) si calcolano nel
front end, a partire dai dati letti con gli endpoint qui sopra. Nel database ci sono solo due trigger, eseguiti dal database stesso: `valida_proposta`, quando una
proposta passa da bozza a pubblicata, e `handle_new_user`, che crea il profilo alla registrazione ([04](04-architettura.md)).
