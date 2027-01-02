---
name: pro01-ui
description: Analisi solo grafica di una pagina o schermata di qualsiasi progetto (gerarchia, layout, colori, tipografia, componenti, stati, movimento, telefono, stile Hostinger/Apple), con proposte di nuove funzioni di interfaccia, e poi rifacimento visivo su conferma. Non cerca bug e non tocca database, server o logica. Usala SOLO quando l'utente scrive "esegui pro01-ui di [pagina]", "esegui pro01 ui di [pagina]" o "esegui pro01 grafica di [pagina]", oppure chiede di usare pro01-ui. Per l'analisi completa c'è pro01.
---

# Pro01 UI

Si attiva solo con una richiesta esplicita: **"esegui pro01-ui di <pagina>"**, **"esegui pro01 grafica di <pagina>"** o un invito a usare pro01-ui. «Pagina» vale anche per una schermata, un flusso, un componente o l'intera piattaforma. Il lavoro ha due fasi, separate da una conferma dell'utente. Rispondi sempre in italiano.

## Ambito

L'oggetto è ciò che l'utente vede e tocca: aspetto, stile e uso dell'interfaccia. Il codice si legge per capire come è costruita la grafica.

Le **nuove funzioni** si propongono sempre, purché siano di interfaccia: si realizzano con i dati che la pagina riceve già e con le azioni che esistono già, senza toccare database, server, permessi o logica. Per esempio: vista a schede o a tabella, filtri e ordinamento sui dati già caricati per intero, anteprima in un pannello, scorciatoie da tastiera, densità regolabile, preferenze di vista salvate nel browser.

Restano fuori database, server, sicurezza, logica e velocità di caricamento. Non si cercano e non si analizzano: per quelli c'è `pro01`. Se ne noti uno grave mentre lavori, scrivilo in una riga sotto «Fuori ambito», senza approfondirlo.

Un difetto visivo è dentro l'ambito anche quando sembra un bug: testo tagliato, elementi sovrapposti, scorrimento orizzontale, stato mancante, tema scuro illeggibile.

Se il progetto ha una skill `analisi-pro01`, leggila solo per ricavarne le regole di design: le sue fasi coprono tutto il progetto e qui non si seguono.

## Il brief

Il **brief** è il design del progetto: le convenzioni scritte nelle sue istruzioni (`CLAUDE.md`, `AGENTS.md`, `README`, `docs/`), i token del tema e i componenti già presenti. Se non è scritto da nessuna parte, ricavalo dalle schermate meglio riuscite e dichiaralo nel rapporto in poche righe. Ogni skill caricata qui sotto lavora dentro il brief: dove un suo consiglio lo contraddice, vince il brief e il consiglio si scarta.

Il brief si cambia solo se l'utente chiede una nuova direzione visiva. Se il brief stesso è il problema (token incoerenti, contrasto insufficiente), proponi la modifica in «Da decidere».

## Avvio: conosci l'interfaccia

Dai file del progetto, mai a memoria, ricava il **profilo**:

- **Stack visivo**: framework, libreria dei componenti, sistema di stile (Tailwind, CSS Modules…), icone, caratteri, libreria di animazione.
- **Token**: colori, scala tipografica, spaziature, raggi, ombre, durate; dove sono definiti; tema chiaro e scuro.
- **Componenti**: quelli condivisi e dove stanno; il contenitore usato per moduli e dettagli (pannello, pagina, finestra).
- **Comandi**: avvio, controllo dei tipi, lint, test, build.
- **Rilascio**: ramo di partenza, ramo di arrivo delle PR, ambiente di prova, chi autorizza la produzione, changelog.

Una voce che non esiste si segna «non c'è». Una voce che non si capisce dal codice e cambia il lavoro si chiede all'utente, una volta sola.

## Avvio: carica le skill

Prima di leggere il codice della pagina, carica con lo strumento Skill **tutte** quelle della tabella, nell'ordine. Una skill installata come plugin ha il nome del plugin davanti (per esempio `caveman:caveman`): vale lo stesso. Se una non è installata, prosegui, scrivilo in «Skill usate» nel rapporto e indica la fonte: https://github.com/hijosam/pro01-ui-skill.

Caricarle non allarga l'*Ambito* e non salta la conferma fra le due fasi: ognuna si usa solo per ciò che dice la tabella.

| Skill | A cosa serve qui |
|---|---|
| `caveman` | Messaggi brevi in chat durante il lavoro. Il rapporto della fase 1, le domande all'utente e tutto ciò che si scrive nei file restano in italiano normale e completo. |
| `find-skills` | Solo se la pagina richiede una competenza che nessuna skill qui copre: cerca e proponi. Non si installa nulla senza conferma. |
| `agent-browser` | Aprire la pagina vera, fotografarla e provarla. Richiede il programma `agent-browser`: se manca, chiedi all'utente se installarlo (`npm i -g agent-browser && agent-browser install`); se non vuole, usa gli altri strumenti disponibili. |
| `antislop` | Il filtro di base: va caricata prima delle altre `antislop-*`. |
| `antislop-ui` | Gerarchia, colore, layout, componenti, movimento. |
| `antislop-human` | Contrasto (ha lo script di controllo), focus visibile, stati, segnali di interazione. |
| `antislop-layoutmobile` | Telefono, overflow, aree di tocco. |
| `antislop-copywriting` | Solo i testi dell'interfaccia: titoli, etichette, pulsanti, stati vuoti, messaggi di errore. |
| `no-ai-slop` | Seconda passata sui testi dell'interfaccia, in modalità «detect» nella fase 1: segnala le formule da IA senza riscriverle. I termini della piattaforma restano. |
| `web-design-guidelines` | Controllo dei file della pagina contro le Web Interface Guidelines. Si tengono solo le voci su aspetto e interazione. |
| `frontend-design` | **Solo come metodo**: piano e autocritica contro le soluzioni da template, una sola cosa memorabile con il resto sobrio. Palette, caratteri, raggi e token restano quelli del brief. |
| `awesome-design-md` | Uno o due riferimenti (`apple` più uno vicino al settore del progetto: `mercury`, `stripe`, `wise`, `linear.app`…). Solo il metodo: colori, caratteri, raggi e ombre restano del brief. |
| `canvas-design` | **Solo come metodo** per composizione, spazio e cura del dettaglio. Crea file PNG o PDF (locandina, copertina, illustrazione) soltanto se l'utente lo chiede. |
| `seo-audit` | Solo pagine pubbliche: ciò che si vede nella pagina, cioè titoli, ordine delle intestazioni, testi, testo alternativo delle immagini, link interni. |
| `ai-seo` | Solo pagine pubbliche: testi e struttura chiari e citabili dalle ricerche con IA. |

## Fase 1 — Analisi (niente modifiche al codice)

1. **Leggi la parte visiva della pagina**: la pagina, i suoi componenti, gli stili e i token che usa. Fatto quando sai nominare ogni componente visibile e ogni stato che può mostrare.
2. **Guarda la pagina vera.** Avvia l'app con la skill `run` e, con `agent-browser` se è disponibile, fotografala su computer (1440px), tablet (768px) e telefono (390px), negli stati principali: con dati, vuota, in caricamento, con errore, con un pannello aperto; in chiaro e in scuro se ci sono entrambi. Fotografa anche una o due pagine vicine: servono per la coerenza. Prima di salvare o eliminare qualcosa controlla a quale database è collegata l'app: su quello di produzione solo letture. Se la pagina chiede l'accesso e non hai un account di prova, chiedi le credenziali all'utente una volta; se non le dà, prosegui senza foto e scrivi nel rapporto che l'analisi viene solo dal codice.
3. **Applica i controlli visivi** della sezione qui sotto, sulle foto e sul codice.
4. **Scrivi l'analisi**, dai punti più gravi ai minori:
   - **Giudizio in breve** — due o tre frasi: cosa funziona, cosa la fa sembrare poco curata, qual è l'intervento che cambia di più.
   - **Problemi visivi** — numerati e raggruppati per controllo. Per ognuno: cosa si vede e in quale foto, perché disturba, come si corregge, file e riga, **impatto** (alto / medio / basso) e **lavoro** (S / M / L).
   - **Proposta di rifacimento** — come diventa la pagina, dall'alto in basso, su computer e telefono: ordine dei blocchi, azione principale, cosa si unisce, si sposta o si toglie dalla vista. Usa i componenti e i token che ci sono; un componente nuovo va motivato.
   - **Nuove funzioni proposte** — sempre presente, numerate, dentro i limiti dell'*Ambito*. Per ognuna: quale difficoltà toglie a chi usa la pagina, come appare e dove sta, quali dati e azioni già presenti usa (file e riga), impatto e lavoro. Un'idea che richiede dati, endpoint o permessi nuovi non si propone qui. Se nessuna vale la pena, scrivilo invece di riempire l'elenco.
   - **Da decidere** — le scelte di stile che spettano all'utente, con opzioni (a)/(b) e quella consigliata.
   - **Fuori ambito** — solo se c'è qualcosa di grave, una riga per voce.
   - **Skill usate** — quali hai caricato, per quali punti, quali mancavano.
5. Chiudi chiedendo da dove partire, quali nuove funzioni fare e le scelte sui punti da decidere. La fase 1 finisce qui: aspetta la conferma.

### Controlli visivi

Applicali tutti. Scrivi «nessun problema» per quelli che passano e «non si applica» per quelli che la pagina non ha.

- **Gerarchia**: si capisce in pochi secondi dove si è, cosa conta e qual è l'azione principale; una sola azione primaria per vista, le secondarie raccolte in un menu.
- **Layout e spazi**: griglia e allineamenti coerenti, spaziature dalla scala del tema, densità adatta al contenuto, niente riquadri dentro riquadri senza motivo.
- **Tipografia**: scala e pesi del tema, lunghezza delle righe, numeri incolonnati nelle tabelle, testi lunghi troncati con criterio.
- **Colore**: solo token, colore usato per dare significato e mai da solo, accento con misura; tema scuro curato quanto il chiaro.
- **Contrasto**: testi, icone e bordi dei campi misurati con lo script di `antislop-human`, non a occhio.
- **Componenti**: stesso elemento, stesso aspetto in tutta la piattaforma; raggi, ombre, bordi e icone di una sola famiglia; valori scritti a mano al posto dei token.
- **Stati**: hover, focus, attivo, disabilitato, selezionato, caricamento (skeleton con la forma del contenuto), vuoto, errore, successo.
- **Moduli**: etichetta sempre visibile, raggruppamento, larghezza dei campi adatta al dato, errore vicino al campo; testo a 16px sul telefono (sotto, Safari su iOS ingrandisce la pagina).
- **Tabelle, liste e grafici**: allineamento, intestazioni leggibili, azioni di riga, resa sul telefono; colori e legende dei grafici.
- **Movimento**: breve e con uno scopo, coerente nelle durate, rispettoso di `prefers-reduced-motion`; niente salti del layout.
- **Telefono e tablet**: nessuno scorrimento orizzontale, aree di tocco di almeno 44px, azione principale raggiungibile, pannelli e menu adatti allo schermo, aree sicure.
- **Testi dell'interfaccia**: brevi, nella lingua e con i termini della piattaforma; i pulsanti dicono cosa succede.
- **SEO visibile** (solo pagine pubbliche): un solo titolo principale, intestazioni in ordine, testo alternativo, link che dicono dove portano, risposte chiare in testa alle sezioni. Sitemap, robots, canonical, dati strutturati e velocità vanno in «Fuori ambito».
- **Coerenza**: confronto con le pagine vicine fotografate al passo 2.
- **Segni da template**: gradienti, emoji, riquadri tutti uguali, decorazioni senza funzione.

## Fase 2 — Implementazione

Dopo la conferma dell'utente, leggi [`implementazione.md`](implementazione.md) e seguilo. Lo stesso file dice cosa fare quando l'utente scrive «invia modifiche».
