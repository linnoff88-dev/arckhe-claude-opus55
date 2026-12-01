# CLAUDE.md ê¢â¬â claude-opus55

Pesquisa + plano de atualizaêÂ§êÂ£o do Claude Opus 5.5, publicada como guia trilêÂ­ngue (PT/EN/ES) no GitHub Pages: https://linnoff88-dev.github.io/arckhe-claude-opus55/

- Conta/autor: `linnoff88-dev <linnoff88-dev@gmail.com>`. Deploy via GitHub Actions (`.github/workflows/pages.yml`); push por SSH (o token `gh` da linnoff88-dev nêÂ£o tem escopo `workflow`).
- **Nunca editar `guia/index.html`, `guia/en/` ou `guia/es/` êÂ  mêÂ£o.** Editar `src/` ou `i18n/*.json` e rodar `python3 scripts/build.py`. O PT (`i18n/pt.json`) êÂ© a fonte; EN/ES precisam ter as mesmas chaves, tags e trechos `<code>`.
- NêÂºmeros: cada grêÂ¡fico usa uma êÂºnica tabela-fonte (ver `docs/pesquisa-web.md`). NêÂ£o misturar nêÂºmeros de system cards diferentes.
- Portal: card em `communityProjects` apontando para `/guia/`; versêÂµes EN/ES em `portal/src/data/translated-courses.ts`.

## Self-learning

When I correct you, or you catch yourself making a mistake: before continuing, add the lesson as a one-line rule under ## Lessons, so it never happens again.

## Lessons

- Filhos de grid com tabela/`pre` precisam de `min-width:0`, senêÂ£o estouram a largura no celular mesmo com `overflow-x:auto` no contêÂªiner. (23/09/2026)
- Nav do padrêÂ£o ARCKHê: ARCKHê AI, PRO, tema e GitHub sêÂ£o obrigatêÂ³rios; no celular, quebrar o nav em duas linhas em vez de esconder itens. (23/09/2026)
