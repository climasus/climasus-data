# Execução e passagem entre IAs

Consulte o [PROCESSO](PROCESSO.md) para estados e fontes de registro. Este guia
se aplica quando uma entrega atravessa passagens de preparação, implementação
ou revisão. Em tarefa direta, mantenha apenas os registros necessários.

## Escopo, preparo e aceite

| Verificação | O que permite |
|---|---|
| Escopo autorizado | Executar o trabalho compreendido no pedido vigente |
| Liberação técnica | Implementar um card com dependências, contrato e verificação suficientes |
| Aceite | Registrar validação dos critérios e concluir a entrega correspondente |

Esses campos não exigem três confirmações do usuário. A autorização já concedida
persiste entre cards e sessões. Lacuna técnica volta à preparação; requisito
essencial ou mudança material que o contexto não resolva pode exigir decisão.

## Preparar e implementar

Prepare a próxima entrega, sem tentar fechar todo o projeto antecipadamente.
Registre nos cards objetivo, dependências, áreas permitidas, interfaces ou
comportamento esperado, método de verificação e liberdade do executor.
Dados, erros, tolerâncias e compatibilidade entram quando afetam o contrato.
Não transfira uma escolha essencial para o executor sem critério de decisão.

Um lote referencia cards existentes e identifica papel e escopo. Use o
[template de lote](templates/lote.md) apenas quando a passagem precisar de registro
próprio. Ele não cria uma segunda cópia dos resultados dos cards.

Antes de escrever, confira estado real, dependências e alterações locais nos
caminhos relevantes. Preserve trabalho preexistente e coordene sobreposições.
Execute cards liberados em ordem de dependência e continue os independentes.
Registre comandos realmente executados, diretório, ambiente, resultado e limitações.

## Revisar e corrigir

Defina no plano a exigência de revisão. Para entregas distribuídas entre IAs,
prefira revisão independente em outra sessão ou agente que não tenha implementado
nem corrigido os trechos. Para tarefa direta de baixo impacto, uma revisão local
pode bastar. Declare qual ocorreu.

O revisor recebe contrato, decisões, diff e evidências; verifica o comportamento
e a suficiência dos testes. Durante uma revisão independente, não edita o produto.
Registra achados com localização, efeito, evidência e critério de correção.
Se a mesma sessão corrigir o produto, essa correção aguarda outra passagem
quando o plano exigir independência.

O executor marca `implementado`. O aceite independente, quando exigido, permite
`validado`; um resultado local aprovado não substitui essa etapa.
Corrija os achados dentro do escopo e revise as correções. Não repita verificações
amplas sem mudança, falha ou dúvida que as justifique.

Se a revisão exigida estiver indisponível, registre-a como pendente, sem inventar
aceite e sem bloquear implementação independente já autorizada. Software validado
não implica validação científica, implantação ou aprovação de dados reais.

## Memória e passagem

O handoff mantém somente o estado atual, lote/papel seguinte, escopo vigente,
bloqueios, leitura mínima e próximo pedido. Antes de substituí-lo, preserve
decisões, perguntas e evidências em seus registros proprietários. Não acumule
boletins históricos no início do guia ou do handoff.

Use `PLANO-NNN/LOTE-NNN` para evitar colisões. Quando houver logs necessários,
um destino possível é `desenvolvimento/evidencias/PLANO-NNN/LOTE-NNN/`.
Registre somente evidências pertinentes, sem segredos ou cópias desnecessárias
de dados. Logs antigos não são sobrescritos.

Uma falha repetida pela mesma causa segue a condição de parada do PROCESSO.
Reabra a preparação quando a evidência invalidar o contrato. A passagem entre
ferramentas mantém escopo e decisões; não altera modelos nem inicia sessões sozinha.

## Pedidos reutilizáveis

Substitua referências pelo plano/card real. Estes textos não autorizam tarefas
de exemplo nem dependem de skills instaladas.

### Preparação

```text
Prepare a próxima entrega deste projeto. Leia as instruções locais, o handoff
e os cards relacionados. Inspecione somente as fontes necessárias para fechar
contratos, dependências, escopo e verificação. Registre o que pode ser implementado,
as decisões ainda abertas e o próximo pedido. Este pedido é de preparação.
```

### Implementação

```text
Implemente o lote indicado no handoff, dentro do escopo autorizado e das decisões
vigentes. Confira a liberação técnica, execute os cards elegíveis e as verificações
pertinentes. Continue o trabalho independente de bloqueios. Registre resultados
nos cards e deixe explícita a próxima revisão, sem antecipar seu aceite.
```

### Revisão

```text
Revise o lote indicado no handoff contra os contratos, as alterações e as evidências.
Confira se você é independente da implementação quando o plano assim exigir.
Não edite produto durante esta revisão. Registre aceite ou achados reproduzíveis,
validações executadas, limites e o próximo passo nos registros do projeto.
```

### Retomada

```text
Retome este projeto pelo handoff e pelas fontes mínimas que ele indica.
Reconcilie o registro com o estado real e continue o trabalho autorizado.
Preserve decisões e alterações locais; não repita um levantamento ainda aplicável.
```
