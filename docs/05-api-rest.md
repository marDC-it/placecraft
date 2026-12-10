# 05 · API REST

Le API di Placecraft sono quelle che **Supabase genera automaticamente** dalle tabelle e dalle funzioni
del database (PostgREST). Non sono API progettate e scritte da noi: le documentiamo perché altri possano
usarle, nient'altro. Con la chiave publishable, le policy mostrano solo i dati pubblici (consultazioni,
proposte pubblicate).

| Metodo e percorso | Che cosa restituisce |
|---|---|
| `GET /rest/v1/consultazioni` | le consultazioni; filtri e ordinamenti dall'URL, es. `?stato=eq.aperta&order=scadenza` |
| `GET /rest/v1/proposte?consultazione_id=eq.ID&stato=eq.pubblicata` | le proposte pubblicate di una consultazione |
| `GET /rest/v1/elementi_proposta?proposta_id=eq.ID` | gli elementi di una proposta, con posizione e tipo |
| `GET /rest/v1/tipi_elemento` | il catalogo |
| `GET /rest/v1/comuni?order=nome` | l'elenco dei comuni d'Abruzzo |
| `GET /rest/v1/profiles?select=id,nome,is_promoter,comune` | i profili: il nome mostrato accanto a proposte, commenti e consultazioni; l'email resta in `auth.users` e non è esposta |
| `GET /rest/v1/voci_prezzario?codice=like.ABR26_U.06*` | le voci del prezzario caricate |

I nomi delle tabelle sono provvisori.

## Niente funzioni RPC

Non scriviamo funzioni SQL da chiamare come `/rest/v1/rpc/…`. Il costo di una proposta, la media delle
valutazioni con l'ordinamento delle proposte e la sintesi per il promotore (estensione) si calcolano nel
front end, a partire dai dati letti con gli endpoint qui sopra. Nel database ci sono solo due trigger, eseguiti dal database stesso: `valida_proposta`, quando una
proposta passa da bozza a pubblicata, e `handle_new_user`, che crea il profilo alla registrazione ([04](04-architettura.md)).
