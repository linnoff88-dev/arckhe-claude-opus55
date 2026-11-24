# CLAUDE.md â€” claude-opus55

Pesquisa + plano de atualizaÃ§Ã£o do Claude Opus 5.5, publicada como guia trilÃ­ngue (PT/EN/ES) no GitHub Pages: https://linnoff88-dev.github.io/

- Conta/autor: `linnoff88-dev <linnoff88-dev@gmail.com>`. Deploy via GitHub Actions (`.github/workflows/pages.yml`); push por SSH (o token `gh` da linnoff88-dev nÃ£o tem escopo `workflow`).
- **Nunca editar `guia/index.html`, `guia/en/` ou `guia/es/` Ã  mÃ£o.** Editar `src/` ou `i18n/*.json` e rodar `python3 scripts/build.py`. O PT (`i18n/pt.json`) Ã© a fonte; EN/ES precisam ter as mesmas chaves, tags e trechos `<code>`.
- NÃºmeros: cada grÃ¡fico usa uma Ãºnica tabela-fonte (ver `docs/pesquisa-web.md`). NÃ£o misturar nÃºmeros de system cards diferentes.
- Portal: card em `communityProjects` apontando para `/guia/`; versÃµes EN/ES em `portal/src/data/translated-courses.ts`.

## Self-learning

When I correct you, or you catch yourself making a mistake: before continuing, add the lesson as a one-line rule under ## Lessons, so it never happens again.

## Lessons

- Filhos de grid com tabela/`pre` precisam de `min-width:0`, senÃ£o estouram a largura no celular mesmo com `overflow-x:auto` no contÃªiner. (23/09/2026)
- Nav do padrÃ£o ARCKHÉ: ARCKHÉ AI, PRO, tema e GitHub sÃ£o obrigatÃ³rios; no celular, quebrar o nav em duas linhas em vez de esconder itens. (23/09/2026)
