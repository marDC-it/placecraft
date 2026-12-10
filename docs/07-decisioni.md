# 07 · Decisioni e punti aperti

## Condizioni del professore

La proposta è stata **accettata con condizioni** il 24 novembre 2026 (sintesi dei rilievi in
[01-proposta.md](01-proposta.md)).

| Rilievo / condizione | Come lo recepiamo |
|---|---|
| Perimetro molto ampio | requisiti divisi in nucleo ed estensioni ([02](02-requisiti-e-casi-d-uso.md)) |
| `valida_proposta` esiste solo su Supabase | Supabase da subito, niente json-server |
| Autenticazione piccola, niente ruoli | email e password (più il nome da mostrare); `is_promoter` in `profiles`, impostato a mano, letto dalle policy |
| Riuso del prezzario | verificato il 25/11: dato aperto per D.Lgs. 36/2023, All. I.14; fonte citata ([06](06-fonti-dati.md)) |
| API: solo quelle di PostgREST | [05](05-api-rest.md) riscritto; nessuna funzione RPC: costo e sintesi nel front end |
| **Condizione**: nucleo separato dalle estensioni nei requisiti del 15/12 | divisione fatta in [02](02-requisiti-e-casi-d-uso.md) e nella proposta definitiva (25/11); casi d'uso riscritti il 09/12, requisiti non funzionali aggiunti il 10/12; mancano i mockup |

## Decisioni prese

| Data | Decisione | Motivo |
|---|---|---|
| 20/11/2026 | Nome: **Placecraft** (una maiuscola; `placecraft` nei percorsi) | nome libero su GitHub, Play Store, dominio `.it` |
| 20/11/2026 | Demo sull'Aquila, funziona in tutto l'Abruzzo, estendibile ad altre regioni | dati OSM ovunque; prezzario per regione |
| 20/11/2026 | Il budget lo fissa il promotore; il cittadino sceglie che cosa e dove | — |
| 20/11/2026 | Voto all'intera proposta | — |
| 20/11/2026 | Una proposta pubblicata non si modifica: si rielabora | voti e commenti si riferiscono a quel disegno |
| 20/11/2026 | La validità di una proposta la controlla il database (`valida_proposta`) | il client si può falsificare; le policy vedono una riga alla volta |
| 20/11/2026 | Prezzi dal prezzario ufficiale, non indicativi | credibilità del computo |
| 20/11/2026 | Script di estrazione del prezzario in JavaScript | coerenza con le tecnologie del corso |
| 25/11/2026 | Commento sulla proposta nel nucleo; commento ancorato a un elemento come estensione | condizione del professore |
| 25/11/2026 | Annulla/ripeti fra le estensioni | il professore lo cita fra le cose che allargano il perimetro |
| 25/11/2026 | Nessuna funzione RPC; costo e sintesi calcolati nel front end | rilievo sulle API; più lavoro sugli argomenti del corso |
| 25/11/2026 | Nucleo: consultazione, liste, editor, bozze, pubblicazione validata, voto, commento sulla proposta; il resto è estensione | rilievo sul perimetro troppo ampio |
| 25/11/2026 | Proposta definitiva aggiornata e ricaricata | coerenza con i rilievi |
| 25/11/2026 | Registrazione, accesso e logout nel nucleo (email e password); niente recupero password | autenticazione piccola, come chiesto |
| 25/11/2026 | Voto come valutazione da 1 a 5 stelle, a passi di mezza stella; una per proposta, modificabile o ritirabile finché la consultazione è aperta; ordinamento per media, a parità per numero di valutazioni; media calcolata nel front end | niente funzioni nel database |
| 25/11/2026 | Commenti: modificabili ed eliminabili dal proprio autore finché la consultazione è aperta; moderazione del promotore come estensione | perimetro |
| 25/11/2026 | Si eliminano solo le bozze; una proposta pubblicata non si elimina (ritiro come estensione) | perimetro; voti e commenti ricevuti |
| 25/11/2026 | Consultazione chiusa automaticamente alla scadenza | la chiusura anticipata è un'estensione |
| 25/11/2026 | Editor e bozze in un solo caso d'uso; casi d'uso rinumerati: UC1–UC9 nucleo, E1–E12 estensioni (superata il 09/12) | requisiti del 15/12 |
| 25/11/2026 | Una sola bozza per consultazione; sezione «Le tue bozze» nella pagina della consultazione; salvataggio con il pulsante «Salva bozza»; titolo e descrizione obbligatori | il profilo è un'estensione |
| 25/11/2026 | Elementi esistenti: rimuovibili e spostabili a costo zero; il budget copre solo gli elementi nuovi (ipotesi: il promotore riserva a parte una somma per rimozioni e spostamenti) | evita di modellare i costi di rimozione e spostamento |
| 25/11/2026 | Prezzario usato come dato aperto, con la fonte citata; costo mostrato come «stima indicativa, IVA esclusa» | D.Lgs. 36/2023, All. I.14, art. 1 c. 2; verifica in [06](06-fonti-dati.md) |
| 09/12/2026 | Casi d'uso in formato fully dressed (Cockburn), al livello degli obiettivi dell'utente: UC2 Aprire una consultazione, UC3 Proporre una sistemazione dello spazio, UC4 Esprimere un parere sulle proposte; UC1 Autenticarsi come sotto-funzione inclusa dai tre | i vecchi UC2–UC4, UC7 e UC8 (vedere, valutare, commentare) erano singole azioni: diventano passi di UC4; editor e pubblicazione (vecchi UC5 e UC6) sono un solo obiettivo, UC3 |
| 09/12/2026 | Attori: Cittadino e Promotore (che lo specializza); OpenStreetMap attore di supporto. Niente attore «Visitatore» | essere autenticati è uno stato, non un ruolo: per leggere non serve, per proporre, valutare e commentare sì |
| 09/12/2026 | Si pubblica solo una bozza salvata: con modifiche non salvate, il sistema chiede di salvarle prima (UC3 7a) | la proposta pubblicata è quella salvata e validata |
| 09/12/2026 | Consultazioni solo su spazi in Abruzzo, finché c'è un solo prezzario; la lista dei risultati della ricerca mostra solo gli spazi in Abruzzo (UC2 4, 4b) | senza prezzario non c'è costo; il promotore non sceglie uno spazio che poi verrebbe rifiutato |
| 09/12/2026 | Spazi ammessi: parchi, giardini e piazze; una piazza mappata solo come strada, senza perimetro chiuso, non si può usare (UC2 4, 6a) | sono gli spazi pubblici che il catalogo può arredare |
| 09/12/2026 | Gli elementi di OpenStreetMap senza un tipo nel catalogo non si importano; il sistema dice quanti sono (UC2 6b) | non hanno un costo né un simbolo nell'editor |
| 09/12/2026 | Niente criteri di accettazione nei casi d'uso: il formato non li prevede e il professore non li chiede; le estensioni descrivono già i casi limite e saranno la lista delle prove | documento breve, senza doppioni |
| 09/12/2026 | Casi d'uso scritti «a scatola nera»: niente database, trigger, PostgREST o calcoli nel browser nei passi; i dettagli di progetto restano in [04](04-architettura.md), [05](05-api-rest.md) e [06](06-fonti-dati.md) | i requisiti dicono che cosa fa il sistema, non come |
| 09/12/2026 | Home personalizzata: il cittadino indica alla registrazione «il suo comune» (facoltativo) e la home mostra le consultazioni aperte di quel comune; senza comune, tutte le aperte per scadenza; il comune si cambia dall'account, già nel nucleo (UC1, UC4 2a-2b) | il cittadino trova subito ciò che lo riguarda; con i filtri vede il resto |
| 09/12/2026 | Comuni scelti da un elenco: i 305 comuni d'Abruzzo dall'elenco ISTAT (CC BY 4.0), in `data/comuni_abruzzo.json`; il comune di una consultazione lo propone il sistema e lo conferma il promotore (UC2, passo 7) | nomi scritti sempre allo stesso modo; il filtro confronta codici, non testi |
| 09/12/2026 | Nessun vincolo fra promotore e comune: la consultazione mostra chi l'ha promossa (UC4, passi 2 e 4); il vincolo è l'estensione E13 | i promotori sono abilitati a mano; un'associazione o un comitato può operare in più comuni; un vincolo richiederebbe di gestire per ogni promotore i comuni assegnati |
| 10/12/2026 | Il nome si chiede alla registrazione, è obbligatorio ed è l'unico dato mostrato agli altri (mai l'email); il cittadino lo cambia dall'account, il promotore no (UC1) | proposte, commenti e consultazioni devono mostrare un autore; il nome pubblico di un promotore è ciò che garantisce chi ha aperto la consultazione, e non deve poter diventare quello di un altro ente |
| 10/12/2026 | Il profilo lo crea un trigger alla registrazione (`handle_new_user`), che legge nome e comune passati con la registrazione ([03](03-modello-dati.md)) | è la soluzione indicata da Supabase; funziona anche con la conferma dell'email attiva, quando il browser non ha ancora una sessione e non potrebbe inserire la riga; un account non resta mai senza profilo |
| 10/12/2026 | Il comune di un utente è leggibile da tutti, come il nome | non è un dato riservato; tiene semplici le policy di lettura |
| 10/12/2026 | Requisiti non funzionali come ultima sezione di [02](02-requisiti-e-casi-d-uso.md), secondo FURPS+: regole di dominio (BR-01…BR-12), usabilità, affidabilità e sicurezza, prestazioni, supportabilità, vincoli, interfacce, aspetti legali e operativi; ogni requisito con identificatore, fonte e, dove serve, un valore misurabile | il professore chiede i requisiti non funzionali per il 15/12; un solo documento da consegnare; identificatori per poterli citare dalle schede e dal codice |
| 10/12/2026 | I «Requisiti speciali» delle schede e le «Regole comuni» sono stati spostati nei requisiti non funzionali; nelle schede restano i riferimenti (`BR-…`, `RNF-…`) | ogni requisito scritto in un solo posto, senza doppioni |
| 10/12/2026 | Lo stato di una consultazione (aperta o chiusa) non si salva: si ricava dalla scadenza (BR-01, RNF-R04); tolta la colonna `stato` da `consultazioni` ([03](03-modello-dati.md), [05](05-api-rest.md)) | la consultazione si chiude da sé alla scadenza (decisione del 25/11): una colonna salvata non cambierebbe senza un processo programmato, che non abbiamo |
| 10/12/2026 | Schede dei casi d'uso completate con la garanzia minima (UC2, UC3, UC4); UC2: il passo 8 valida i dati, nuove estensioni 10b (promotore non più abilitato) e \*b (sessione scaduta); UC3: precondizione senza riferimenti alla pagina, estensione 1b riscritta; UC4: garanzia di successo valida anche per chi legge soltanto | formato di Cockburn completo; ogni caso d'uso dice anche che cosa garantisce quando non va a buon fine |
| 10/12/2026 | Il nome e il comune di un utente sono pubblici, e la registrazione lo dice prima che vengano inseriti (RNF-L05) | coerenza con la decisione del 10/12 sul comune leggibile da tutti; trasparenza verso chi si registra |
| 10/12/2026 | Le questioni da decidere, quelle da verificare e le possibili aggiunte future stanno in un file a parte, [10](10-da-decidere.md), non nei requisiti | i requisiti dicono che cosa farà il sistema; le domande ancora aperte, in un solo posto, sono più facili da seguire per tutto il gruppo |
| 10/12/2026 | La conferma dell'email alla registrazione non è nel nucleo: è una possibile aggiunta ([10](10-da-decidere.md)) | non serve per l'esame; con il servizio email integrato di Supabase impedirebbe di registrarsi a chi non è nel team (RNF-C07) |
| 10/12/2026 | Le estensioni E1–E13 restano un elenco: non diciamo ancora a quale caso d'uso si agganciano né se diventeranno casi d'uso a sé | si decide quando si affronta ciascuna estensione, applicando gli stessi test usati per il nucleo (obiettivo dell'utente, dimensione) |

## Punti aperti

Le questioni ancora da decidere, quelle da verificare e le possibili aggiunte future sono raccolte in
[10-da-decidere.md](10-da-decidere.md). Quando una questione si decide, la decisione va nella tabella
qui sopra e la questione si toglie da 10.

Risolti:

- [x] Licenza del prezzario (25/11, vedi [06](06-fonti-dati.md)); conferma della Regione solo se la chiede il professore
- [x] Annulla/ripeti e Wikidata/Commons fra le estensioni (25/11)
- [x] Una proposta pubblicata non si elimina; ritiro come estensione E3 (25/11)
- [x] Rimozioni e spostamenti di elementi esistenti: costo zero, fuori budget (25/11)
- [x] Requisiti non funzionali per la consegna del 15/12: aggiunti in [02](02-requisiti-e-casi-d-uso.md) (10/12)
