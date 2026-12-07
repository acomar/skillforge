---
name: estimation-dependency-mapping
description: >-
  Mapeia dependências diretas, indiretas e entre equipes, fornecedores e plataformas, identificando entregáveis, compromissos, caminho bloqueante e alternativas. Use quando uma entrega exige capacidade ou decisão externa.
metadata:
  category: operations
  status: experimental
  version: "1.1.0"
---

# Mapeamento de dependências

## Fluxo
1. Liste etapas e entregáveis até o aceite, inclusive aprovações, acesso, dados, interfaces, ambientes, testes, implantação, operação e decisões. Pergunte "O que não conseguimos concluir sozinhos? Quem fornece exatamente o quê, para qual etapa?" Verifique dependências de cada fornecedor e consumidores posteriores; não presuma que a lista está completa.
2. Modele nós como equipes/atividades/entregáveis reais e arestas do fornecedor para o consumidor (A -> B significa B precisa de A). Uma aresta por entregável e condição de aceite; registre tipo: entrada, serviço/API, recurso/capacidade, aprovação, integração, conhecimento, fornecedor ou outro. Marque diretas/indiretas e internas/externas; identifique relações sequenciais, parcialmente bloqueantes, paralelas e ciclos.
3. Para cada dependência investigue: solicitante e fornecedor reais; entregável/contrato e aceite; necessidade e data limite; capacidade, priorização e item de backlog; ponto focal; data ofertada/comprometida; evidência de confirmação por autoridade do fornecedor; trabalho adicional do consumidor; trabalho do fornecedor separado; espera e alternativa. Pergunte uma por vez, priorizando o que altera decisão.
4. Estados: IDENTIFICADA, SOLICITADA, EM_NEGOCIACAO, CONFIRMADA, ENTREGUE_VALIDADA, BLOQUEADA, CANCELADA. Ciência da outra equipe, intenção verbal, ticket criado e data solicitada não são compromisso. CONFIRMADA exige aceite explícito do fornecedor autorizado sobre entregável, capacidade e compromisso temporal ou condição de disponibilização. Se só parte foi acordada, registre o que falta. Não invente ticket, dono ou prazo. Não contate times, abra tickets ou escale sem autorização.
5. Para cada aresta, diferencie impacto no trabalho e no calendário: integração, coordenação, testes e retrabalho planejados integram o escopo pertinente; espera não aumenta automaticamente a camiseta. Não misture tamanho de fornecedores com o tamanho da equipe consumidora nem some camisetas. Separe bloqueio total, parcial ou nenhum; identifique atividades que avançam.
6. Analise grafo: siga cadeias transitivas, procure ciclos de bloqueio e dependências compartilhadas. Sem duração, disponibilidade e calendário suficientes, mostre cadeia potencialmente bloqueante, não caminho crítico calculado. Com dados, use precedências e previsão separada, indicando hipóteses. Verifique alternativa, desacoplamento, mock/contrato, entregas incrementais, negociação, autosserviço ou remoção de dependência; não introduza risco sem avaliar.
7. Use Team Topologies como lente opcional: colaboração temporária para descoberta conjunta, X-as-a-Service para consumo bem definido, facilitação para transferência de capacidade. Valide o modo com as equipes; não imponha organograma nem trate colaboração como garantia de prazo.
8. Gere mapa e handoff por dependência. Se houver ciclo sem solução, peça decisão sobre qual aresta quebrar e registre discovery ou impedimento; se prazo externo não confirmado, condicione forecast. Reavalie quando fornecedor confirmar, mudar prazo, entregar, falhar ou alterar contrato.

## Saída
D-ID, fornecedor -> consumidor, entregável, aceite, tipo, relação, predecessores/IDs, bloqueio, criticidade, responsável, solicitante/fornecedor, data necessária, data acordada ou condição, evidência de compromisso, status, efeito trabalho/calendário/confiança/viabilidade, alternativa, ação e gatilho. Use assets/dependency-map.md e registro RAID comum.

## Limites
Um mapa não confirma que outro time assumiu trabalho. Não atribua responsabilidades sem evidência e não publique informação privada sem autorização.
