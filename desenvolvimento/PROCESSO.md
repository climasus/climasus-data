# Processo de desenvolvimento

Diretrizes essenciais: [AGENTS](../AGENTS.md). Contexto e exceções:
[CONTEXTO](../CONTEXTO.md). Este documento é consultado para planejar, executar
ou retomar trabalho por etapas.

## Escolher o tamanho do processo

**Trabalho direto:** tarefa localizada, critério claro, sem dependências entre
entregas ou decisão arquitetural. Execute, valide e informe o resultado.
Não crie um plano apenas para preencher documentos. Se houver continuidade,
registre o estado em `desenvolvimento/handoff.md`.

**Trabalho por plano:** várias entregas dependentes, mudanças de arquitetura,
delegação ou continuidade que exija acompanhar etapas. Um plano define o objetivo;
ondas agrupam entregas revisáveis; cards definem unidades executáveis.

Planejar não autoriza executar. Um plano pode estar em rascunho dentro de `ativos/`.
Registre o escopo efetivamente autorizado e sua origem. Autorizar uma onda libera
seus cards executáveis; não autoriza automaticamente novas ondas ou ações externas.

## Criar os registros

Todos os destinos abaixo são relativos à **raiz do projeto**.
Copie os arquivos, substitua os marcadores e retire campos sem aplicação.

| Origem relativa a este documento | Destino no projeto |
|---|---|
| [templates/plano.md](templates/plano.md) | `desenvolvimento/planos/ativos/NNN-nome/plano.md` |
| [templates/onda.md](templates/onda.md) | `desenvolvimento/planos/ativos/NNN-nome/ondas/NN-nome.md` |
| [templates/handoff.md](templates/handoff.md) | `desenvolvimento/handoff.md` |
| [templates/decisoes.md](templates/decisoes.md) | `desenvolvimento/decisoes.md` |

Crie as pastas somente quando forem usadas. Não copie a pasta `templates/` para
`ativos/`. O modelo vazio permanece disponível para trabalhos futuros.
Quando o projeto já tiver registros equivalentes, o CONTEXTO declara os destinos.

## Planejar, executar e revisar

São responsabilidades; uma mesma IA pode exercê-las. Não dependem de produto,
modelo ou execução paralela.

| Responsabilidade | Quando atuar |
|---|---|
| Planejamento | Objetivo, arquitetura, contratos, dependências e critérios precisam ser definidos |
| Execução | A decisão já está registrada e o card tem critério verificável |
| Revisão | Conferir entrega, efeitos e validação; obrigatória ao fechar uma onda |

Detalhe a onda atual. Ondas futuras podem permanecer como objetivos até existir
evidência suficiente. Forneça exemplar existente quando ajudar, sem inventá-lo.
Use assert literal quando houver um resultado preciso; revisões visuais ou
documentais podem exigir outro critério.

## Passagens por lote

Um lote reúne cards existentes para uma passagem de preparação, implementação,
revisão ou correção. Ele referencia o card proprietário de cada resultado, sem
duplicá-lo. Use `PLANO-NNN/LOTE-NNN`; a onda pode atravessar vários lotes.

Defina a exigência de revisão no plano. A revisão local deve ser identificada;
quando a entrega exigir independência, outra sessão ou agente confere os trechos
sem os implementar ou corrigir. A [execução entre IAs](EXECUCAO-IA.md) detalha
preparo, passagem e prompts. O [template de lote](templates/lote.md) é opcional.

## Executar os cards

Cada card possui objetivo, dependências, escopo permitido, aceite e verificação.
Contexto adicional, exemplar e restrições entram quando relevantes.
Antes de executar: confirmar autorização, dependências e decisões vigentes.
Depois: registrar resultado e validação no próprio card e seguir para o próximo
card independente autorizado.

## Estados e falhas

Cards: `pendente → em execução → implementado → validado`.
Use `bloqueado` quando faltar condição para avançar e `cancelado` somente com
motivo e origem da mudança de escopo. Implementado ainda aguarda validação;
validado exige evidência dos critérios, não apenas código escrito.

Ondas: `planejada`, `em execução`, `em revisão`, `bloqueada`, `concluída`.
Planos: `rascunho`, `ativo`, `pausado`, `bloqueado`, `concluído`, `cancelado`.

Após três tentativas sem progresso pela mesma causa, bloqueie o card e os que
dependem dele; registre erro, evidência, hipóteses testadas e condição de retomada.
Não mude o critério para ocultar a falha. Continue cards independentes autorizados.
Quando nada independente restar, comunique o bloqueio.

## Memória sem duplicação

- **Card:** fonte do resultado, comandos executados e limitações daquela entrega.
- **Plano:** registro de perguntas, bugs e achados, com referências aos cards.
- **Decisões:** escolhas duradouras de arquitetura, dados, contratos, dependências
  e exceções. Decisão substituída permanece com referência à sucessora.
- **Handoff:** fotografia de onde continuar, com links para as fontes acima.

Mantenha somente o estado atual no handoff e nos guias de execução. Preserve
histórico nos cards, decisões e evidências antes de substituir o resumo.

No plano, perguntas resolvidas conservam resposta, autor e data.
Bugs resolvidos conservam a evidência; achados não autorizam novo escopo.
O handoff é reescrito, mas não pode ser a única cópia de questões e decisões do plano.

Em tarefa direta, persistir uma decisão relevante no registro de decisões.
Se uma questão exigir continuação, mantê-la no handoff até resolvê-la; antes de
retirá-la, guardar a resposta em decisões (se relevante) ou em uma seção curta
de resolvidas. Se o trabalho crescer, transferir a questão para um plano com referência.

## Identificadores e links

`PLANO-NNN` identifica um plano no projeto. Cards e ondas têm numeração interna:
`PLANO-001/CARD-001` e `PLANO-001/ONDA-01` evitam colisão entre planos.

Dentro de cada plano, use `BUG-NNN`, `ACHADO-NNN` e `Q-NNN`; fora dele, sempre
qualifique com o ID do plano. `DEC-NNN` é único no registro de decisões do projeto.
Não reutilize IDs cancelados nem renumere registros antigos.

Para links entre registros, prefira caminhos relativos e âncoras estáveis.
Após copiar um template ou arquivar um plano, confira os links a partir do destino.
Referências a arquivos ainda não criados devem ser caminhos textuais marcados
como previstos, não links que prometem um arquivo existente.

## Fechar uma onda ou plano

Uma onda só fica concluída após revisão, validações pertinentes e todos os cards
obrigatórios validados. Card cancelado exige mudança de escopo registrada;
nenhuma entrega obrigatória bloqueada pode desaparecer do fechamento.

Uma pendência não bloqueante pode seguir para outro trabalho identificado.
Se afeta o aceite obrigatório, a onda continua aberta.

Ao concluir o plano, registre o resultado final e mova **a pasta inteira** de
`desenvolvimento/planos/ativos/NNN-nome/` para
`desenvolvimento/planos/finalizados/NNN-nome/`. Confira destinos antes de mover,
atualize referências externas, confira links internos e atualize o handoff.
Só arquive um plano cancelado com o cancelamento documentado.

Na troca de sessão ou interrupção, o handoff registra trabalho autorizado,
ponto exato de continuação e bloqueios. Falta de autorização não é resolvida
por uma instrução genérica de “continuar”.

## Fechamento no chat

Informe entrega, validação e pendências de forma curta.
Para cada validação, diferencie `executado: resultado`, `não executado: motivo`
e `não aplicável: motivo`. Não gere relatório separado por card.
