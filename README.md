# Claude Opus 5.5 â€” Pesquisa e Plano de AtualizaÃ§Ã£o

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![Claude Opus 5.5](guia/assets/banner.jpg)](https://inematds.github.io/claude-opus55/guia/)

Pesquisa sobre o **Claude Opus 5.5** (Anthropic, lanÃ§ado em 22/09/2026): preÃ§os, benchmarks em grÃ¡ficos, as mudanÃ§as de API e o plano de atualizaÃ§Ã£o dos sistemas INEMA.

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/claude-opus55/guia/**

- ðŸ‡§ðŸ‡· PortuguÃªs: https://inematds.github.io/claude-opus55/guia/
- ðŸ‡ºðŸ‡¸ English: https://inematds.github.io/claude-opus55/guia/en/
- ðŸ‡ªðŸ‡¸ EspaÃ±ol: https://inematds.github.io/claude-opus55/guia/es/

## Resumo

| | |
|---|---|
| **API ID** | `claude-opus-5-5` (Bedrock: `anthropic.claude-opus-5-5`) |
| **Contexto / saÃ­da** | 1M / 128K tokens |
| **PreÃ§o** | US$ 4 entrada Â· US$ 20 saÃ­da Â· cache read US$ 0,20 (por milhÃ£o) |
| **Effort padrÃ£o** | `medium` (no Opus 5 era `high`) |
| **Breaking changes** | thinking nÃ£o desliga Â· sem `tool_choice` forÃ§ado Â· preserved thinking Â· computer use sÃ³ via `computer_toolset_20260801` |

## Como o guia Ã© gerado

Os trÃªs idiomas saem de uma fonte Ãºnica. NÃ£o edite o HTML gerado.

```text
src/guia.template.html   estrutura da pÃ¡gina (textos como {{t:chave}})
src/template.css         CSS do padrÃ£o projetos-landing-guia (intacto)
src/extra.css            grÃ¡ficos, tabelas, seletor de idioma
src/charts.js            grÃ¡ficos (textos vÃªm de i18n/<idioma>.json â†’ "charts")
i18n/pt.json             textos-fonte em portuguÃªs
i18n/en.json, es.json    traduÃ§Ãµes
scripts/build.py         gera guia/index.html, guia/en/ e guia/es/
```

```bash
python3 scripts/build.py
```

O build para com erro se um idioma tiver chave faltando ou sobrando, se as tags HTML ou os trechos `<code>` de uma traduÃ§Ã£o diferirem do portuguÃªs, ou se sobrar algum `{{placeholder}}`.

## Fontes

DocumentaÃ§Ã£o oficial da Anthropic (anÃºncio, docs, preÃ§os, guia de migraÃ§Ã£o, system card), cobertura de terceiros e inventÃ¡rio local somente leitura, em 22/09/2026. Notas de pesquisa em [`docs/`](docs/). Benchmarks oficiais sÃ£o auto-reportados; as fontes completas estÃ£o no fim do guia.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>