# Diretrizes de desenvolvimento

> **Origem:** base-projetos 0.2.0 · **Revisão:** 2026-10-24
> **Adotada neste projeto em:** 2026-12-23

Estas diretrizes orientam este projeto. As exceções justificadas estão no
[CONTEXTO](CONTEXTO.md).

## Início e retomada

1. Leia o [CONTEXTO](CONTEXTO.md) e a finalidade no [README](README.md).
2. Leia `desenvolvimento/handoff.md`, se existir, ou o destino declarado no CONTEXTO.
3. Identifique o pedido atual, o plano/onda ativos e as decisões relacionadas.
4. Consulte somente os arquivos necessários, ampliando a leitura quando a tarefa exigir.
5. Para planejar ou retomar trabalho por etapas, leia o
   [PROCESSO](desenvolvimento/PROCESSO.md).
6. Ao trabalhar com notebooks, leia o
   [padrão de notebooks](desenvolvimento/PADRAO_NOTEBOOKS.md).

Em passagens entre IAs, consulte [EXECUCAO-IA](desenvolvimento/EXECUCAO-IA.md).
O `CLAUDE.md` importa este arquivo; mantenha uma única fonte para as regras comuns.

Um contexto não preenchido pede levantamento e decisões, não comandos inventados.
Uma proposta, um template ou um plano antigo não são autorização de execução.

## Autonomia e comunicação

Continue o trabalho já autorizado, incluindo correções locais, verificações e
documentação afetada. Não peça confirmação entre cards executáveis autorizados.
Avise sobre resultados relevantes, mudança de direção ou bloqueio; evite diário
de comandos e relatórios repetidos.

Peça decisão quando faltar requisito essencial ou houver conflito, risco de perda,
mudança pública incompatível não prevista, credencial necessária, custo relevante
ou escolha arquitetural sem critério. Antes disso, conclua o que for independente.

Após três tentativas sem progresso pela mesma causa, bloqueie o card e seus
dependentes. Registre erro, evidência e tentativas; continue outros trabalhos
independentes autorizados. Sem trabalho independente, comunique o bloqueio.

## Escopo e decisões

Respeite as instruções superiores da ferramenta e o pedido atual do usuário.
As diretrizes definem os padrões; o CONTEXTO declara exceções justificadas.
Planos, ondas e cards devem respeitar decisões vigentes e contratos do projeto.
Se houver conflito, registre-o e suspenda somente a parte afetada; um card não
revoga uma decisão silenciosamente.

Não redesenhe o projeto para resolver tarefa localizada. Prefira padrões existentes
e recursos da linguagem antes de dependências e abstrações novas.
Uma melhoria descoberta não autoriza trabalho fora do escopo.

## Preferências de desenvolvimento

- Use português brasileiro no código, testes e documentação; identificadores ASCII.
  Preserve contratos externos e convenções existentes, com exceções no CONTEXTO.
- Prefira baixo acoplamento, responsabilidade clara e interfaces simples.
- Prefira arquivo próprio para função/classe relevante; agrupe auxiliares quando
  separar prejudicar a coesão. Não fragmente um módulo mecanicamente.
- Mantenha lógica reutilizável na biblioteca, independente de UI, API ou notebook.
- Evite criar `scripts/`. Em trabalhos de notebook, ele conduz a operação e a narrativa.
- Em novos trabalhos compatíveis, prefira marimo e polars. Não migre uma stack
  existente como efeito colateral da adoção destas diretrizes.
- Configure o que realmente varia; não externalize toda constante por reflexo.
  Nunca versione credenciais.
- Documente APIs públicas: finalidade, entradas, retorno, exceções e limites relevantes.
  Use tipagem onde a linguagem permitir e ela esclarecer contratos.
- Comente intenção e escolhas não óbvias, sem percentual obrigatório ou alinhamento rígido.

## Validação e conclusão

Use os comandos pertinentes do CONTEXTO e os critérios de aceite da tarefa.
Para bugs, reproduza o defeito, corrija e preserve a regressão automatizada quando
aplicável. Validação documental pode bastar para alterações apenas documentais.

Mudanças observáveis devem incluir a atualização da documentação e dos exemplos
afetados, com validação pertinente e limitações registradas. Se não houver impacto
documental, indique isso brevemente. Não altere a documentação para legitimar um
comportamento que contraria contrato ou decisão vigente; exponha a divergência.

Não enfraqueça testes para obter aprovação. Se o critério estiver errado, exponha
a evidência e resolva o conflito antes de alterar o contrato.
Registre comando, resultado e limitações: `executado`, `não executado` ou
`não aplicável`. Nunca declare que um teste passou sem executá-lo.

Conclua somente quando os critérios obrigatórios estiverem satisfeitos.
Registre resultados no card ou, em tarefa direta com continuidade, no handoff.
Decisões e questões necessárias à retomada devem sobreviver fora do chat.

No fechamento, informe entrega, validação e pendências reais de forma curta.
Ferramentas e skills são opcionais; o processo não exige modelos ou plugins específicos.
