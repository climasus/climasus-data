# Padrão de notebooks

> **Revisão:** 2026-09-19
> Ler quando a tarefa envolver notebooks. Exceções de stack ficam no
> [CONTEXTO](../CONTEXTO.md).

O notebook deve ser compreensível como documento e reproduzível como código.
Ele conduz a operação, a exploração, a narrativa e a interpretação. A biblioteca
implementa lógica reutilizável. Evite criar `scripts/` para executar por fora uma
análise cujo produto solicitado é o notebook.

## Estrutura de leitura

1. Título, descrição e objetivo em Markdown.
2. Imports necessários, agrupados de forma legível.
3. Auxiliares locais, apenas se forem pequenas e específicas desta análise.
4. Parâmetros, caminhos e fontes de entrada/saída.
5. Etapas com explicação, código, resultados e interpretação.
6. Conclusões, limitações e próximos passos quando pertinentes.
7. Referências consultadas e procedência dos dados.

Esta é uma ordem de leitura, não uma exigência de células vazias ou números fixos.
Organize a apresentação conforme o tipo: exploratório, operacional, científico
ou didático. Material didático define termos antes de usá-los e explica a teoria
antes da aplicação.

## Biblioteca e configuração

Reutilize a biblioteca do projeto. Mova para ela funções compartilhadas, lógica
de negócio e trechos que exigem testes próprios. Use a estrutura existente:
`src/` é uma possibilidade, não uma pasta a impor retroativamente.

Agrupe parâmetros que o leitor pode variar. Configuração comum ao projeto fica
em arquivo próprio quando necessário. Resolva caminhos por uma raiz explícita,
configurada ou pelo mecanismo já existente, sem depender silenciosamente do
diretório em que a interface foi aberta.

Declare fonte, recorte, unidades, transformações e versões relevantes dos dados.
Mantenha sementes quando houver aleatoriedade e diferencie dado real de sintético.
Métricas e números de resultados na narrativa devem vir do cálculo correspondente.

## Código e comentários

Use nomes como `dados_brutos`, `dados_validos` e `resultados_modelagem`.
Comente intenção, filtro, hipótese e consequência não óbvios. Não adote cota
de comentários nem alinhamento rígido. Explicações metodológicas longas pertencem
ao Markdown; comentários acompanham decisões locais do código.

Uma célula representa uma etapa lógica. Evite reunir carregamento, limpeza,
modelagem e exportação em um único bloco.

Polars é a preferência em novos trabalhos compatíveis. Este exemplo didático
é autocontido para um ambiente que já tenha polars; não instala dependências:

```python
import polars as pl

dados_brutos = pl.DataFrame({"temperatura": [28.0, None, 31.0]})
dados_validos = dados_brutos.filter(pl.col("temperatura").is_not_null())
quantidade_excluida = dados_brutos.height - dados_validos.height
```

A exclusão de ausentes depende da pergunta científica. Neste exemplo,
`is_not_null` remove nulos; não trata `NaN`. Ver
[valores ausentes no Polars](https://docs.pola.rs/user-guide/expressions/missing-data/).

## Narrativa, equações e resultados

Explique contexto, hipóteses, metodologia e limitações. A sequência usual é:
explicação → execução → resultado → interpretação.
Use `$ ... $` para matemática inline e `$$ ... $$` para equações em bloco,
acompanhadas da definição das grandezas.

Mostre tabelas resumidas, métricas e gráficos necessários à conclusão.
Evite despejos de dados. Gráficos incluem eixos, unidades, legenda e contexto
suficientes para serem compreendidos fora da célula.
Implemente visualizações reutilizáveis na biblioteca.

## Validar em marimo

Em novos notebooks compatíveis, prefira marimo. A ordem reativa depende das
referências entre células; mantenha a apresentação narrativa sem impor a ordem
de execução de outro ambiente.

No ambiente declarado pelo projeto, verifique estrutura com `marimo check`
e execute o notebook em processo limpo, por exemplo via `marimo export html`.
O CONTEXTO deve registrar os comandos completos e caminhos reais.
A checagem estática sozinha não comprova a execução da análise.
Confira também as saídas renderizadas e os resultados esperados.

Não retire expressões de saída apenas para satisfazer um linter genérico.
Ajuste a validação ao formato de notebook adotado.
Referência: [CLI do marimo](https://docs.marimo.io/cli/).

## Validar em Jupyter, quando adotado

Registre essa escolha no CONTEXTO. Reinicie o kernel e execute todas as células
na ordem, do começo ao fim. Confira erros, saídas e dependências de estado oculto.
Use o ambiente declarado pelo projeto e registre o comando automatizado se existir.
Uma inspeção visual sem reexecução deve ser identificada como tal.

## Aceite

- O leitor entende objetivo, raciocínio, fontes, resultados e limitações.
- A análise pode ser executada com o ambiente e as entradas declarados.
- Saídas relevantes continuam visíveis e os números têm procedência.
- A validação registra ferramenta, data, resultado e limites.
- Se os dados ou o ambiente estiverem indisponíveis, registrar “não executado”
  com motivo; não substituir essa informação por “passou”.
