# pro01-ui e skill collegate

La skill `pro01-ui` e le skill che usa, per Claude Code.

Analizza solo la grafica, l'interfaccia e lo stile di una pagina, propone nuove funzioni di interfaccia e poi, su conferma, rifà la pagina. Non cerca bug e non tocca database, server o logica: per l'analisi completa c'è [`pro01`](https://github.com/hijosam/pro01-skill).

## Installare o aggiornare

Scrivi a Claude Code:

> Clona https://github.com/hijosam/pro01-ui-skill in una cartella temporanea e copia ogni cartella dentro `skills/` in `~/.claude/skills/`. Se una esiste già, chiedimi prima di sovrascriverla.

Per averle in un solo progetto, sostituisci `~/.claude/skills/` con `.claude/skills/` nella cartella del progetto. In alternativa, dal terminale, nella cartella del progetto:

```bash
npx skills add hijosam/pro01-ui-skill --skill '*' --agent claude-code
```

In entrambi i casi arrivano insieme `pro01-ui` e tutte le skill della tabella qui sotto, che `pro01-ui` carica all'avvio.

`agent-browser` ha bisogno anche del suo programma:

```bash
npm i -g agent-browser && agent-browser install
```

Poi riavvia Claude Code e scrivi «esegui pro01-ui di <pagina>».

## Autori e licenze

`pro01-ui` è di questo repository. Le altre skill sono dei rispettivi autori, copiate con la loro licenza (testi in `licenze/` o nella cartella della skill).

| Skill | Fonte | Licenza |
|---|---|---|
| `antislop*` | https://github.com/miqdadbadjuber/anti-slop | MIT |
| `awesome-design-md` | https://github.com/VoltAgent/awesome-design-md | MIT |
| `web-design-guidelines` | https://github.com/vercel-labs/agent-skills | MIT (dichiarata nel README della fonte) |
| `frontend-design`, `canvas-design` | https://github.com/anthropics/skills | Apache 2.0 (caratteri di `canvas-design`: OFL, testi nella sua cartella) |
| `caveman` | https://github.com/JuliusBrussee/caveman | Apache 2.0 (parti precedenti alla 3.0.0: MIT) |
| `agent-browser` | https://github.com/vercel-labs/agent-browser | Apache 2.0 |
| `find-skills` | https://github.com/vercel-labs/skills | MIT |
| `no-ai-slop` | https://github.com/petergyang/no-ai-slop | MIT |
| `seo-audit`, `ai-seo` | https://github.com/coreyhaines31/marketingskills | MIT |
