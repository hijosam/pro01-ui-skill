# pro01-ui e skill collegate

La skill `pro01-ui` e le skill che usa, per Claude Code.

Analizza solo la grafica, l'interfaccia e lo stile di una pagina, propone nuove funzioni di interfaccia e poi, su conferma, rifà la pagina. Non cerca bug e non tocca database, server o logica: per l'analisi completa c'è [`pro01`](https://github.com/hijosam/pro01-skill).

## Installare o aggiornare

Scrivi a Claude Code:

> Clona https://github.com/hijosam/pro01-ui-skill in una cartella temporanea e copia ogni cartella dentro `skills/` in `~/.claude/skills/`. Se una esiste già, chiedimi prima di sovrascriverla.

Poi riavvia Claude Code e scrivi «esegui pro01-ui di <pagina>».

## Autori e licenze

`pro01-ui` è di questo repository. Le altre skill sono dei rispettivi autori, copiate con la loro licenza (testi in `licenze/` o nella cartella della skill).

| Skill | Fonte | Licenza |
|---|---|---|
| `antislop*` | https://github.com/miqdadbadjuber/anti-slop | MIT |
| `awesome-design-md` | https://github.com/VoltAgent/awesome-design-md | MIT |
| `web-design-guidelines` | https://github.com/vercel-labs/agent-skills | MIT (dichiarata nel README della fonte) |
| `frontend-design` | https://github.com/anthropics/skills | Apache 2.0 |
