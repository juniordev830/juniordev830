# Engenharia reversa e estudo — Perfil de João Junior

## Objetivo e fluxo

Catálogo técnico e automação dos painéis do portfólio. scripts/render_daily_contributions.py atualiza a apresentação de contribuições. render_portfolio_progress.py consolida progresso, e verify_profile_panels.py confere os artefatos do perfil.

**Tecnologias identificadas** · Python, Node.js.

**Revisão de referência** · `f59b50b95409`.

## Mapa do código

| Caminho | Papel de leitura | Símbolos selecionados |
| --- | --- | --- |
| [scripts/render_daily_contributions.py](../scripts/render_daily_contributions.py) | Implementação | `fetch_calendar`, `metrics`, `period_insights`, `render_svg`, `render_feed`, `render_chart`, `render_markdown`, `update_readme`, `main` |
| [scripts/render_portfolio_progress.py](../scripts/render_portfolio_progress.py) | Implementação | `github_json`, `is_test_file`, `latest_ci`, `inspect_repo`, `collect`, `stage`, `summaries`, `render_svg`, `render_report` |
| [scripts/verify_profile_panels.py](../scripts/verify_profile_panels.py) | Implementação | `verify`, `main` |

## Roteiro de estudo e desenvolvimento

1. Comece pelo fluxo descrito acima e localize seus pontos de entrada no mapa. Acompanhe uma entrada válida até a transformação ou a resposta.
2. Abra um teste relacionado ao fluxo e descreva qual regra ele protege. Compare o tratamento esperado para entradas válidas, inválidas e nos limites.
3. Ao adicionar uma regra, determine qual módulo controla o dado e cubra o caso nesse nível. Em seguida, confira o efeito no comando, na API ou na interface de entrada.

**Pergunta de entrevista**

Como impedir que uma atualização gerada substitua texto manual do perfil?

## Testes versionados

Arquivos para começar a leitura dos cenários de teste: [tests/test_daily_contributions.py](../tests/test_daily_contributions.py), [tests/test_panel_integrity.py](../tests/test_panel_integrity.py), [tests/test_portfolio_progress.py](../tests/test_portfolio_progress.py), [tests/test_profile_repository_map.py](../tests/test_profile_repository_map.py).

Os comandos e versões de runtime usados no CI ficam em [.github/workflows/contribuicoes-diarias.yml](../.github/workflows/contribuicoes-diarias.yml).

[Voltar ao README](../README.md).
