# 09 · Glossario

I termini con un significato preciso in Placecraft, nell'ordine alfabetico. Nei documenti e
nell'interfaccia si usano con questo significato.

| Termine | Significato |
|---|---|
| **Aree escluse** | parti interne al perimetro in cui non si può collocare un elemento (per esempio un edificio o uno specchio d'acqua dentro un parco). Vengono da OpenStreetMap insieme al perimetro |
| **Bozza** | una proposta non ancora pubblicata. La vede e la modifica solo il suo autore, che può anche eliminarla; un cittadino ha al massimo una bozza per consultazione |
| **Budget** | la somma massima fissata dal promotore per una consultazione. Copre solo gli elementi nuovi: rimozioni e spostamenti di elementi esistenti non si conteggiano |
| **Catalogo** | l'elenco dei tipi di elemento che si possono aggiungere a una proposta: albero, panchina, cestino, fontanella, rastrelliera, tavolo da pic-nic, lampione, area giochi |
| **Cittadino** | chiunque usi Placecraft. Per leggere consultazioni e proposte non deve autenticarsi; per proporre, valutare e commentare sì |
| **Commento** | un testo scritto da un cittadino su una proposta pubblicata. L'autore può modificarlo o eliminarlo finché la consultazione è aperta |
| **Comune** | uno dei 305 comuni d'Abruzzo dell'elenco ISTAT. Ogni consultazione è in un comune; ogni cittadino può indicare **il suo comune**, di cui la home gli mostra le consultazioni aperte |
| **Composizione** | le voci del prezzario, con le quantità, che formano un tipo di elemento (per esempio un cestino è composto dal cestino e dal palo di sostegno) |
| **Computo metrico** | l'elenco delle voci del prezzario usate da una proposta, con quantità, prezzi e totale. Rimozioni e spostamenti vi compaiono con la nota «non conteggiati nel budget» |
| **Consultazione** | l'invito, aperto da un promotore, a proporre come sistemare uno spazio pubblico reale entro un budget e una scadenza. È **aperta** fino alla scadenza, poi **chiusa**: lo stato si ricava dalla scadenza, senza che nessuno debba chiuderla |
| **Costo** | la somma dei prezzi delle voci degli elementi aggiunti da una proposta, calcolata sul prezzario della consultazione. È una stima indicativa, IVA esclusa |
| **Elemento esistente** | un elemento già presente nello spazio quando la consultazione viene aperta (da OpenStreetMap). Una proposta può spostarlo o rimuoverlo |
| **Elemento nuovo** | un elemento del catalogo aggiunto da una proposta. È l'unico che ha un costo |
| **Estensione** | (1) una funzionalità prevista dopo il nucleo, numerata E1–E13; (2) in un caso d'uso, uno scenario alternativo agganciato a un passo dello scenario principale (`4a`, `*a`) |
| **Nome** | il nome con cui un cittadino compare accanto alle sue proposte e ai suoi commenti; lo sceglie alla registrazione e può cambiarlo. Per un promotore è il nome pubblico (es. «Comune di Celano»), fissato all'abilitazione. L'email non è mai mostrata |
| **Nucleo** | il primo incremento di Placecraft: i casi d'uso UC1–UC4 |
| **Perimetro** | il confine dello spazio della consultazione, ricavato da OpenStreetMap. Gli elementi di una proposta pubblicata devono stare dentro il perimetro e fuori dalle aree escluse |
| **Prezzario** | l'elenco ufficiale dei prezzi delle opere pubbliche pubblicato da una regione per un anno (per ora il Prezzario Regione Abruzzo 2026). Una consultazione usa sempre il prezzario della regione e dell'anno fissati alla sua apertura |
| **Promotore** | chi apre le consultazioni: un Comune, un'associazione, un comitato di quartiere. È un cittadino abilitato a mano; il suo nome pubblico compare sulle consultazioni che apre. Può aprire consultazioni in qualunque comune d'Abruzzo |
| **Proposta** | il disegno di un cittadino per lo spazio di una consultazione: elementi aggiunti, spostati e rimossi, con titolo e descrizione. Prima è una bozza; una volta pubblicata è visibile a tutti e non si modifica né si elimina più |
| **Proposta valida** | una proposta il cui costo, ricalcolato sul prezzario della consultazione, non supera il budget, e i cui elementi aggiunti o spostati stanno tutti nel perimetro e fuori dalle aree escluse. Solo una proposta valida si pubblica (BR-06) |
| **Pubblicazione** | il passaggio di una proposta da bozza a pubblica. Riesce solo se la proposta è valida: il costo non supera il budget e ogni elemento aggiunto o spostato sta nel perimetro e fuori dalle aree escluse |
| **Regola di dominio** | una regola che vale per Placecraft indipendentemente da schermata e caso d'uso (per esempio «una valutazione per proposta»); identificata da `BR-` seguito da un numero, è definita nella sezione «Requisiti non funzionali» di [02](02-requisiti-e-casi-d-uso.md) |
| **Requisito non funzionale** | una qualità che il sistema deve avere o un vincolo che deve rispettare (usabilità, affidabilità, prestazioni, supportabilità, interfacce, aspetti legali e operativi); identificato da `RNF-` seguito da una lettera e un numero, è definito in [02](02-requisiti-e-casi-d-uso.md) |
| **Spazio** | il luogo pubblico reale oggetto di una consultazione: un parco, un giardino o una piazza |
| **Tipo di elemento** | una voce del catalogo (per esempio «panchina»), con la sua composizione in voci del prezzario |
| **Valutazione** | il giudizio di un cittadino su una proposta altrui, da 1 a 5 stelle a passi di mezza stella. Una per cittadino e proposta; si può cambiare o ritirare finché la consultazione è aperta. Nei documenti più vecchi si trova anche «voto» |
| **Voce** | una riga del prezzario: codice, descrizione, unità di misura, prezzo (per esempio `ABR26_U.06.10.170.10`) |
