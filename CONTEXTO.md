# Contexto do projeto

> **Atualizado em:** 2026-12-23
> **Base adotada:** base-projetos 0.2.0

Este documento cobre a pilha, a estrutura real, os comandos, os contratos e as armadilhas observadas do climasus-data. A finalidade e o público estão no [README](README.md).

## Stack e ambiente

| Componente | Escolha e versão | Fonte ou motivo |
|---|---|---|
| Linguagem | Python >=3.10 (pacote); R (pacote em r-pkg/, versão não verificada) | pyproject.toml (requires-python) |
| Nome e versão | climasus-data 0.2.0, licença MIT | pyproject.toml; manifest.json (version 0.2.0) |
| Build | hatchling; force-include de dictionaries, disease_groups, geo, metadata, templates e manifest.json | pyproject.toml |
| Dependências de execução | nenhuma declarada na seção [project] | pyproject.toml (conferido) |
| Dependências de scripts | scipy, shapely, geobr, censobr usados em scripts/, sem declaração | pyproject.toml não as declara (conferido); DIAGNOSTICO_MULTI_AGENTE.md, item M7 |
| Testes e lint | não configurados no pyproject (sem pytest, ruff ou mypy) | pyproject.toml (conferido) |
| Publicação | GitHub Actions: publish-pypi.yml (tag v*.*.*, hatch build, publicação com OIDC) | .github/workflows/publish-pypi.yml |
| Sincronia com R | sync-r-pkg.yml | .github/workflows/sync-r-pkg.yml |
| Formato dos dados | JSON UTF-8 sem BOM; schema_version 2 | README (Versionamento e Contribuindo); manifest.json |

## Estrutura real

- `metadata/`: uf_codes, regions, datasus_systems, datasus_columns, sinan_diseases, inmet_normals (JSON).
- `templates/`: age_groups, aggregate_config, aggregate_labels, calendar_labels, seasonal_patterns (JSON).
- `disease_groups/`: core.json e climate_sensitive.json.
- `dictionaries/`: pt-en, pt-es, pt-pt.
- `geo/`: municipios.json.
- `viz/`: viz_config.json e viz_labels.json.
- `assets/`: census, climate e spatial, com Parquet (census_2010, census_2022, IDW, observações INMET, geometrias). Não entram no wheel pelo force-include atual.
- `census/`, `climate/`, `spatial/` na raiz: aparecem vazias na listagem; o DIAGNOSTICO as chama de resíduo do empacotamento.
- `climasus.duckdb` na raiz (1,6 MB): origem e uso não verificados.
- `manifest.json`: inventário com MD5, linhas e tamanho de cada arquivo.
- `src/climasus_data/__init__.py`: acesso aos arquivos (get_path, load_json, data_root).
- `scripts/`: build_census, build_census_2010, build_climate, build_idw_weights, build_inmet_station_meta, build_spatial, update_manifest.
- `r-pkg/`: pacote R (DESCRIPTION, R/, inst/, tests/).
- `tests/`: sem arquivos de teste (só __pycache__).
- `.github/workflows/`: publish-pypi.yml e sync-r-pkg.yml.

## Execução e verificações

| Finalidade | Comando e diretório | Pré-requisitos | Estado, data e resultado |
|---|---|---|---|
| Gerar o wheel e o sdist | `python -m hatch build` na raiz (o CI usa hatch build) | pip install hatch | não executado |
| Atualizar o manifest | `python scripts/update_manifest.py` na raiz | Python; arquivos de assets | não executado; o DIAGNOSTICO diz que a data é fixa no script |
| Gerar assets de clima | `python scripts/build_climate.py` na raiz | fixture_reais no repositório pai (segundo o DIAGNOSTICO) | não executado |
| Testes | não existem | não se aplica | não aplicável (tests/ vazio) |
| Testes do pacote R | em r-pkg/tests (não verificado) | R instalado | não executado |

## Contratos e restrições

- Repositório público no GitHub, com trabalho de Andrey Araujo (aviso do usuário). O que entra na raiz vai para o público.
- API Python pública: `get_path`, `load_json` e `data_root` (docstring de src/climasus_data/__init__.py). Não há função para os Parquet de assets (diagnóstico, item L12).
- Dados em JSON, UTF-8 sem BOM. Mudança incompatível pede incremento de schema_version (README).
- Alterações passam por Pull Request (README, seção Contribuindo), exceto o que o sync-r-pkg.yml faz (ver Exceções).
- Os dados do catálogo nascem no climasus-data-source (saiu deste repositório em 23/12/2026). O banco climasus.duckdb e os exports são publicados a partir de lá (README do climasus-data-source).

## Armadilhas verificadas

| Armadilha | Efeito observado | Como evitar | Evidência e data |
|---|---|---|---|
| README documenta API inexistente | Exemplo `from climasus import data` e `data.update()`/`data.load()` falham: o pacote se chama climasus_data | Usar `climasus_data.get_path` e `load_json` | README (conferido em 23/12/2026); DIAGNOSTICO_MULTI_AGENTE.md, item C5 (08/05/2026) |
| force-include aponta para a raiz, não para assets/ | Wheel sem os Parquet de assets | Corrigir o mapeamento antes de publicar | pyproject.toml (conferido em 23/12/2026); DIAGNOSTICO, item C1 (08/05/2026) |
| README fala em versão 1.1.0 com Parquet | Versão declarada no pyproject é 0.2.0; o texto do README não bate com o pacote | Tratar o README como desatualizado nesse ponto | README, seção Assets Parquet 1.1.0; pyproject.toml (conferido em 23/12/2026) |
| Badges do README apontam para outros pacotes | Badges mostram readdbc e cpp11 | Trocar os links para climasus-data | README, linhas 1 a 3 (conferido em 23/12/2026) |
| Nenhum teste e publicação sem testes | Pacote publicado sem nenhuma verificação | Criar testes antes do próximo release | tests/ vazio; publish-pypi.yml sem step de teste (conferido em 23/12/2026) |
| Push direto no main pelo sync-r-pkg | Mudança entra no main sem revisão | Revisar o workflow antes de depender dele | .github/workflows/sync-r-pkg.yml, linha 89 `git push origin HEAD:main` (conferido em 23/12/2026) |
| Assets de clima com dado inválido | Inmet com 1 estação e IDW com top_k=1 | Não publicar esses Parquet sem corrigir | DIAGNOSTICO, itens C2 e C3 (08/05/2026); adiados/README.md do climasus-data-source |

## Exceções às diretrizes

| Regra padrão | Exceção e motivo | Origem da decisão |
|---|---|---|
| Mudança por Pull Request (README) | sync-r-pkg.yml faz push direto no main; motivo não definido | .github/workflows/sync-r-pkg.yml, linha 89 |
| Estratégia de distribuição dos Parquet de assets | Não definido: o DIAGNOSTICO pede a escolha (embutir no wheel, Releases ou só no clone) | DIAGNOSTICO_MULTI_AGENTE.md, seção 7 (08/05/2026) |

## Destinos dos registros

- Diagnóstico: `DIAGNOSTICO_MULTI_AGENTE.md` na raiz (datado de 08/05/2026, anterior à versão 0.2.0; não reconferido item a item).
- Decisões e handoff: não definido. Serão criados sob demanda.
