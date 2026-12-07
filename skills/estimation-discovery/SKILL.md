---
name: estimation-discovery
description: >-
  Investiga escopo, aceite, esforço, complexidade, incerteza, riscos e dependências para estimar trabalho. Use para elicitar perguntas adaptativas em reuniões ou identificar lacunas de uma demanda.
metadata:
  category: research
  status: experimental
  version: "1.1.0"
---

# Discovery adaptativo

## Objetivo
Obter evidências suficientes para distinguir tamanhos adjacentes e identificar se a demanda é estimável. Perguntas são um banco, não um roteiro obrigatório. Leia `references/question-bank.md` para módulos por domínio; selecione apenas os aplicáveis. 

## Núcleo universal (prioridade)
1. Decisão: o que será decidido com o resultado? Qual unidade estamos dimensionando e em qual contexto de execução?
2. Escopo: qual resultado verificável? O que entra, o que fica de fora? Qual o estado atual e o estado desejado? Há volumes, variantes, exceções ou regras que alteram o trabalho?
3. Aceite: quem valida, com quais evidências? Que atividades de qualidade, entrega, transição ou operação são obrigatórias?
4. Trabalho: quais etapas e entregáveis são necessários? O que já existe e pode ser reutilizado? O que é manual, automatizado ou de terceiros?
5. Complexidade: que decisões novas, integrações, especialidades, restrições ou cenários de falha são relevantes?
6. Dependências: o que precisa ser disponibilizado ou aprovado, por quem? É trabalho adicional, bloqueio de calendário ou ambos? Há contrato, acesso, recurso ou ambiente indisponível?
7. Incerteza e risco: o que não sabemos? Qual premissa mudaria o tamanho? Que cenários adversos exigem trabalho extra ou investigação? Como testar a premissa?
8. Referência: qual entrega similar realizada pela mesma equipe? O que é maior, menor ou equivalente e por quê?

## Regras de aprofundamento
- Escopo abstrato: peça um exemplo concreto de uso/resultado e uma fronteira.
- “É só”: peça o caminho completo até aceitação e o que fica oculto na atividade.
- “Igual ao anterior”: confirme as diferenças de volume, pessoas, qualidade e condições.
- Muitas partes: identifique unidades independentes; se houver trabalho compartilhado, registre-o uma única vez.
- Dependência externa: pergunte o que a equipe controla, quando será liberado e qual alternativa existe; não invente a data.
- Risco alto: distinga impacto do evento de esforço para mitigá-lo; pergunte quais controles são exigidos.
- Desconhecimento relevante: pergunte qual pergunta mínima ou teste resolveria a incógnita, com dono e critério de saída.
- Uso de IA: pergunte quais tarefas mudam, o precedente medido, verificações humanas, restrições de dados, ambientes e retrabalho. Não assuma multiplicador.

## Gate de informação
Marque cada dimensão como evidenciada, hipótese ou desconhecida, com fonte. Identifique quais desconhecidos mudam a decisão. Para uma estimativa confirmada, é necessário escopo delimitado, aceite compreendido, executor/contexto identificado, escala de comparação validada, dimensões materiais discutidas e ausência de bloqueador crítico sem tratamento. Ausência de histórico não impede classificar, mas limita a confiança se âncoras ainda não foram validadas empiricamente.

Se faltar uma evidência crítica, solicite a próxima pergunta de maior valor. Se ela não puder ser respondida, devolva faixa condicionada se defensável; caso contrário, DISCOVERY_NECESSÁRIO sem tamanho. Registre questões não materiais sem prolongar a reunião.

## Saída para o facilitador
Resumo do item; contexto/equipe; dentro/fora; aceite; etapas e entregáveis; dimensões; referências candidatas; fatos e origem; premissas; riscos/dependências; lacunas com impacto e ação; recomendação do próximo passo. Não dê tamanho aos participantes antes da votação.

## Integração RAID
Reutilize as respostas desta entrevista em `estimation-raid-management`. Faça varredura de riscos futuros, premissas verificáveis, impedimentos atuais e dependências entre equipes. Use as skills especializadas para aprofundar somente lacunas materiais; não repita perguntas já respondidas. Registre origem, dono/ação, condição de validação e impactos separados. Antes do sizing, devolva gate RAID ao facilitador.
