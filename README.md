# progetto_CdT_floris_valenti
Repository contenente tutti i file del progetto delle alunne Rebecca Floris e Diletta Valenti per l'esame di Codifica di Testi del Professor Angelo Mario Del Grosso, nel corso di Informatica Umanistica (Università di Pisa). Appello di Dicembre 2026.
Il progetto è un'edizione digitale di una selezione di articoli de *La Rassegna Settimanale*. Il corpus è trasformato in HTML con XSLT (Saxon) ed è validato con xmllint: well-formed ed è valido secondo la grammatica RelaxNG `schema.rng`.
Elenco dei file:
- `codifica_floris_valenti.xml`: corpus TEI-XML
- `schema.rng`: grammatica RelaxNG usata per la validazione
- `trasformazione.xsl`: foglio di stile XSLT
- `output.html`, `script.js`, `style.css`: edizione HTML generata, script e stili
- `images/`: facsimili delle pagine
- `saxon-he-13.0.jar`, `xmlresolver-6.0.23.jar`, `xmlresolver-6.0.23-data.jar`: librerie per Saxon
- `comandi_terminale.txt`: file di testo contenente i comandi come sono stati lanciati da terminale per trasformazione e validazione
