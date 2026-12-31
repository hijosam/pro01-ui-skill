# Pro01 UI — Fase 2: implementazione

Si arriva qui solo dopo la conferma dell'utente sul rapporto della fase 1. Rispetta le sue decisioni sui punti «Da decidere», il **brief**, il **profilo** e l'**ambito** di `SKILL.md`.

## 1. Branch

Parti dal ramo di partenza del profilo, aggiornato, e crea `feat/<pagina>-pro01-ui` o il nome che seguono i rami del progetto. Se ci sono modifiche non salvate in un commit, non toccarle: chiedi all'utente. Senza Git, dillo e chiedi se inizializzarlo prima di modificare i file.

## 2. Cosa si tocca

Solo la presentazione: markup, stili, token, componenti visivi, testi dell'interfaccia, animazioni e lo stato che serve soltanto alla vista (menu aperto, scheda attiva, filtri sui dati già caricati, preferenze di vista salvate nel browser). Le nuove funzioni scelte dall'utente stanno dentro questi limiti.

Il comportamento che c'è resta identico: stessi dati, stesse chiamate, stessi permessi, stesse convalide, nessuna azione tolta. Migration, endpoint, query e regole di accesso non si modificano. Se un punto confermato lo richiede, fermati su quel punto, spiega cosa servirebbe e lascia decidere all'utente.

## 3. Ordine del lavoro

1. **Token e componenti condivisi**, solo se un punto confermato li riguarda. Cerca prima dove sono usati: una modifica qui cambia altre pagine, che vanno riguardate alla fine.
2. **Struttura della pagina**: ordine dei blocchi, gerarchia, griglia.
3. **Componenti e stati**: caricamento, vuoto, errore, focus, disabilitato.
4. **Telefono e tablet.**
5. **Nuove funzioni di interfaccia** scelte dall'utente, tutte e solo quelle, con i loro stati e la resa sul telefono.
6. **Rifiniture**: testi, movimento, tema scuro.

Usa i componenti e i token che ci sono, con la modifica più piccola che risolve per intero il punto. Una dipendenza nuova si chiede prima. Fatto quando ogni punto confermato è chiuso o rimandato con un motivo scritto.

## 4. Verifiche

Rileggi il diff e controlla che non sia cambiato nulla fuori dai limiti del punto 2.

Poi, con i comandi del profilo: controllo dei tipi, lint dei file toccati, test, build di produzione. Un controllo che il progetto non ha, o che qui non parte, si scrive nel riepilogo: non si dà per passato. Un errore che c'era già prima si distingue da quelli nuovi.

Infine riguarda la pagina vera:

- ripeti tutte le foto della fase 1, stesse larghezze e stessi stati, e confrontale con quelle di prima;
- rifai i *Controlli visivi* di `SKILL.md` che avevano trovato problemi, contrasto compreso;
- percorri la pagina con la tastiera e prova ogni azione che hai aggiunto, spostato o ridisegnato (sul database di produzione solo letture);
- fotografa le altre pagine che usano i componenti condivisi modificati.

Correggi ciò che non convince prima di consegnare.

## 5. Riepilogo

Se il progetto tiene un changelog o descrive il design nelle sue istruzioni, aggiornali. Poi scrivi: cosa è cambiato, punto per punto; nuove funzioni aggiunte; foto prima / dopo; componenti condivisi toccati e pagine coinvolte; cosa è rimandato; cosa l'utente deve sapere.

Poi porta il lavoro nell'ambiente di prova come dicono le istruzioni del progetto, e dai l'indirizzo dove l'utente lo prova. Se le istruzioni non lo dicono, fermati al commit sul ramo, spiega come provarlo in locale e chiedi se aprire una PR.

## «invia modifiche»

Porta in produzione come dicono le istruzioni del progetto, con il riepilogo della pagina nel corpo della PR. Vale per un solo rilascio. Se le istruzioni non descrivono il rilascio, di' cosa faresti (ramo di arrivo, cosa parte in automatico dopo il merge) e aspetta la conferma.
