# Claude Opus 5.5 ê¢â¬â Pesquisa e Plano de AtualizaêÂ§êÂ£o

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![Claude Opus 5.5](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/

Pesquisa sobre o **Claude Opus 5.5** (Anthropic, lanêÂ§ado em 22/09/2026): preêÂ§os, benchmarks em grêÂ¡ficos, as mudanêÂ§as de API e o plano de atualizaêÂ§êÂ£o dos sistemas ARCKHê.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/

- ê°Å¸â¡Â§ê°Å¸â¡Â· PortuguêÂªs: https://linnoff88-dev.github.io/
- ê°Å¸â¡Âºê°Å¸â¡Â¸ English: https://linnoff88-dev.github.io/
- ê°Å¸â¡Âªê°Å¸â¡Â¸ EspaêÂ±ol: https://linnoff88-dev.github.io/

## Resumo

| | |
|---|---|
| **API ID** | `claude-opus-5-5` (Bedrock: `anthropic.claude-opus-5-5`) |
| **Contexto / saêÂ­da** | 1M / 128K tokens |
| **PreêÂ§o** | US$ 4 entrada êÂ· US$ 20 saêÂ­da êÂ· cache read US$ 0,20 (por milhêÂ£o) |
| **Effort padrêÂ£o** | `medium` (no Opus 5 era `high`) |
| **Breaking changes** | thinking nêÂ£o desliga êÂ· sem `tool_choice` forêÂ§ado êÂ· preserved thinking êÂ· computer use sêÂ³ via `computer_toolset_20260801` |

## Como o guia êÂ© gerado

Os trêÂªs idiomas saem de uma fonte êÂºnica. NêÂ£o edite o HTML gerado.

```text
src/guia.template.html   estrutura da pêÂ¡gina (textos como {{t:chave}})
src/template.css         CSS do padrêÂ£o projetos-landing-guia (intacto)
src/extra.css            grêÂ¡ficos, tabelas, seletor de idioma
src/charts.js            grêÂ¡ficos (textos vêÂªm de i18n/<idioma>.json ê¢â â "charts")
i18n/pt.json             textos-fonte em portuguêÂªs
i18n/en.json, es.json    traduêÂ§êÂµes
scripts/build.py         gera guia/index.html, guia/en/ e guia/es/
```

```bash
python3 scripts/build.py
```

O build para com erro se um idioma tiver chave faltando ou sobrando, se as tags HTML ou os trechos `<code>` de uma traduêÂ§êÂ£o diferirem do portuguêÂªs, ou se sobrar algum `{{placeholder}}`.

## Fontes

DocumentaêÂ§êÂ£o oficial da Anthropic (anêÂºncio, docs, preêÂ§os, guia de migraêÂ§êÂ£o, system card), cobertura de terceiros e inventêÂ¡rio local somente leitura, em 22/09/2026. Notas de pesquisa em [`docs/`](docs/). Benchmarks oficiais sêÂ£o auto-reportados; as fontes completas estêÂ£o no fim do guia.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>