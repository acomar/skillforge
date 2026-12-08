---
name: estimation-raid-management
description: >-
  Mapeia riscos, premissas, impedimentos e dependências diretas e indiretas entre times; aplica ROAM, valida hipóteses e compromissos, identifica bloqueios e gate RAID. Use em estimativas, planejamento ou acompanhamento de iniciativas.
metadata:
  category: operations
  status: experimental
  version: "2.0.0"
---

# Gestão RAID para estimativas

## Objetivo e limites
Transformar incertezas em registros rastreáveis, ações e condições de revisão; não transformar criticidade, espera ou risco residual em tamanho automaticamente. Aplicável a qualquer domínio. Não substituir a autoridade de risco, segurança ou governança nem assumir compromisso em nome de terceiros.

## Entradas
Item/versão, objetivo, escopo, aceite, equipe, evidências da discovery e restrições. Reutilize respostas; se faltar informação decisiva, pergunte uma por vez. Não invente riscos específicos, responsáveis, datas, compromissos ou validações.

## Fluxo
1. Faça uma varredura proporcional ao item: o que pode ocorrer (R), o que presumimos (A), o que já impede/atrapalha (I), de quem/de que precisamos (D)? Verifique também etapas de testes, implantação, operação, aprovação, recursos, fornecedores e transições. Registre cada categoria como identificada, nenhuma identificada após verificação ou não investigada; vazio não significa ausência.
2. Aplique as seções Análise de riscos, Validação de premissas e Mapeamento de dependências quando houver sinais relevantes. Para itens triviais, use apenas a varredura curta. Priorize perguntas cujo resultado pode mudar viabilidade, tamanho, confiança ou calendário.
3. Para impedimentos existentes, registre fato e evidência, início se conhecido, trabalho bloqueado, impacto, dono, ação, critério de desbloqueio e alternativas paralelas. Trate a possível consequência futura como risco vinculado, sem duplicar impacto. Se uma premissa falhar ou uma dependência atrasar, abra ou atualize o impedimento correspondente.
4. Use identificadores R-001, A-001, I-001 e D-001 únicos no item; vincule registros relacionados e versões. Para cada registro, explicite evidência, estado, responsável real ou a definir, próxima ação, prazo acordado ou desconhecido, critério de encerramento e impacto separado em trabalho, calendário, confiança e viabilidade.
5. Leia os registros críticos de volta aos participantes e pergunte se falta algo capaz de alterar a decisão. Marque a cobertura como completa para a decisão atual ou parcial; ausência de informação não é confirmação.
6. Aplique o gate abaixo antes da validação do sizing e novamente após informação nova. Entregue o registro RAID a `estimation-sizing` e ao relatório de `estimation-facilitator`, com os vínculos e gatilhos de revisão.

## Gate RAID
- PASS: categorias verificadas proporcionalmente; nenhum fator crítico ao dimensionamento sem tratamento ou hipótese explicitamente validada; ações e evidências registradas. Não implica prazo confirmado.
- CONDITIONAL: tamanho ou faixa defensável, mas hipótese crítica, mitigação ou dependência que pode alterar o trabalho ainda não validada; estimativa PROVISÓRIA e confiança compatível. Dependência crítica apenas de calendário pode manter sizing confirmado se o trabalho estiver claro e executores validarem; previsão/compromisso permanece condicionado.
- BLOCK: desconhecimento crítico impede delimitar trabalho, viabilidade ou faixa defensável; DISCOVERY_NECESSÁRIO, tamanho nulo, ação e critério de saída. Não obrigue XL.
- DECOMPOR quando o nível da unidade exceder a granularidade adequada; aplique gate aos filhos sem somar tamanhos.
- Risco aceito por autoridade real não prova que a premissa é verdadeira, nem confirma disponibilidade externa. Não permita confirmação por silêncio ou voto sobre fatos desconhecidos.

## Saída
Use `assets/raid-register.md` e o campo raid do schema `../estimation-facilitator/templates/estimate-record.schema.json`. Relate cobertura, registros, vínculos, gate e justificativa. Distinga criticidade de negócio e impacto real no esforço; nunca conte a mesma mitigação em dois itens. Preserve histórico e reavalie após confirmação, mudança, atraso, materialização ou encerramento. Sem capacidade de monitoramento, apenas recomende revisão pelo responsável; não prometa acompanhamento automático.

## Referências
RAID log (prática de gestão de projetos), ROAM (SAFe, tratamento de riscos) e modos de interação Team Topologies. Consulte as seções especializadas abaixo para aplicação. Os gates e campos deste pacote são convenções propostas, não requisitos oficiais dessas metodologias.

## Análise de riscos

### Entradas e investigação
Consuma escopo, aceite, contexto, dependências e premissas. Pergunte primeiro: "O que pode acontecer que faria esta entrega exigir mais trabalho ou falhar?" Se necessário explore solução desconhecida, dados, segurança, capacidade, qualidade, integração, terceiros, implantação, operação, adoção e mudanças regulatórias. Pergunte causa, evento, consequência, controles existentes e histórico. Não converta problema atual em risco futuro: vincule um impedimento.

### Procedimento
1. Escreva cada risco no formato causa -> evento incerto -> consequência. Registre fonte e evidência; diferencie relato, hipótese e fato.
2. Classifique probabilidade (baixa/média/alta/desconhecida) e impacto (baixo/médio/alto/desconhecido), com critérios acordados e justificativa. Por padrão baixo = localizado e reversível; médio = retrabalho ou atraso relevante; alto = ameaça objetivo, viabilidade, obrigação ou operação crítica. Probabilidade baixa = improvável dadas evidências, média = plausível, alta = provável; sem base, desconhecida. Não invente percentuais. Priorize impacto alto e incerteza material; escale risco grave à autoridade apropriada.
3. Separe exposição inerente, controles, risco residual e consequências sobre esforço, calendário, confiança e viabilidade. Pergunte "Que trabalho de prevenção já faz parte do escopo? Que trabalho novo seria necessário? O que faríamos se ocorresse?"
4. Defina resposta: evitar, reduzir, transferir/compartilhar quando aplicável ou aceitar conscientemente; atribua dono, ação verificável, gatilho de contingência, prazo acordado e critério de encerramento. Não simule aceitação nem declare mitigação executada sem evidência.
5. Use ROAM para comunicar o tratamento: RESOLVED quando a ameaça foi eliminada com evidência; OWNED quando há responsável real que aceitou tratar; ACCEPTED quando a autoridade competente aceitou explicitamente o risco residual; MITIGATED quando controles efetivos estão demonstrados. Se ação apenas planejada, mantenha estado em aberto e descreva mitigação planejada. Se não houver responsável ou evidência, deixe ROAM não classificado. Registre data e autoridade quando conhecidas.
6. Devolva cenários de tamanho condicionais quando sustentáveis; inclua só trabalho de mitigação efetivamente previsto. Não some severidade ao sizing. Se o evento comprometer a delimitação ou viabilidade e não houver faixa defensável, encaminhe para discovery.

### Saída
R-ID, causa/evento/consequência, fonte, probabilidade/impacto e critérios, controles, exposição residual, ROAM, resposta, mitigação, contingência/gatilho, dono e compromisso, evidência de tratamento, impactos separados, ação, prazo e encerramento. Use o registro RAID comum.

### Quando não usar
Não aplicar pontuação quantitativa sem critérios/dados e não substituir análise formal de risco regulatório, segurança ou aprovação exigida.

## Validação de premissas

### Procedimento adaptativo
1. Pergunte "O que estamos considerando verdadeiro para esta estimativa, mas ainda não demonstramos?" Revise afirmações como "já existe", "é só", "o time vai", "não precisa", "será reutilizado", "a IA acelera", "a aprovação sai". Investigue escopo/volumes, disponibilidade/capacidade, familiaridade, dados, interfaces, ambiente, qualidade, restrições, terceiros e aceite, apenas conforme contexto.
2. Formule a premissa como proposição verificável (ex.: API suporta o volume de pico exigido). Registre origem e evidências favoráveis e contrárias. Fatos verificados são fatos, não premissas abertas.
3. Pergunte "Se for falsa, o que muda no trabalho, calendário, confiança ou viabilidade?" Identifique criticidade para dimensionamento versus previsão. Para mudança material, crie cenário condicional com tamanho/faixa apenas se calibrado; não invente diferença percentual.
4. Defina teste mínimo: consultar contrato/documentação, confirmar com responsável autorizado, testar em ambiente adequado, obter amostra, protótipo ou discovery. Registre quem pode validar, critério objetivo, prazo necessário e acordado separadamente, e custo/esforço de validação se conhecido. Se não houver capacidade de testar na sessão, não pressione por resposta fictícia.
5. Estados: PENDENTE, VALIDADA (evidência suficiente, fonte/data), REFUTADA (evidência contrária), EXPIRADA (condição deixou de valer). Se aceita como hipótese de planejamento, permanece pendente, com decisão e exposição explícitas. Não confunda confiança do participante com verificação.
6. Vincule riscos, impedimentos e dependências derivados. Se refutada, revise escopo, tamanho e plano, preserve versão original. Se crítica para trabalho e pendente, gate CONDITIONAL ou BLOCK conforme defensabilidade; hipótese apenas de calendário condiciona previsão sem inflar tamanho.

### Saída
A-ID, proposição, fonte, evidência, estado, criticidade, cenário se falsa, método/teste e critério, dono, prazos, impactos separados, ação e gatilho de revisão. Não declare validação em nome de outro time. Use registro RAID comum.

## Mapeamento de dependências

### Fluxo
1. Liste etapas e entregáveis até o aceite, inclusive aprovações, acesso, dados, interfaces, ambientes, testes, implantação, operação e decisões. Pergunte "O que não conseguimos concluir sozinhos? Quem fornece exatamente o quê, para qual etapa?" Verifique dependências de cada fornecedor e consumidores posteriores; não presuma que a lista está completa.
2. Modele nós como equipes/atividades/entregáveis reais e arestas do fornecedor para o consumidor (A -> B significa B precisa de A). Uma aresta por entregável e condição de aceite; registre tipo: entrada, serviço/API, recurso/capacidade, aprovação, integração, conhecimento, fornecedor ou outro. Marque diretas/indiretas e internas/externas; identifique relações sequenciais, parcialmente bloqueantes, paralelas e ciclos.
3. Para cada dependência investigue: solicitante e fornecedor reais; entregável/contrato e aceite; necessidade e data limite; capacidade, priorização e item de backlog; ponto focal; data ofertada/comprometida; evidência de confirmação por autoridade do fornecedor; trabalho adicional do consumidor; trabalho do fornecedor separado; espera e alternativa. Pergunte uma por vez, priorizando o que altera decisão.
4. Estados: IDENTIFICADA, SOLICITADA, EM_NEGOCIACAO, CONFIRMADA, ENTREGUE_VALIDADA, BLOQUEADA, CANCELADA. Ciência da outra equipe, intenção verbal, ticket criado e data solicitada não são compromisso. CONFIRMADA exige aceite explícito do fornecedor autorizado sobre entregável, capacidade e compromisso temporal ou condição de disponibilização. Se só parte foi acordada, registre o que falta. Não invente ticket, dono ou prazo. Não contate times, abra tickets ou escale sem autorização.
5. Para cada aresta, diferencie impacto no trabalho e no calendário: integração, coordenação, testes e retrabalho planejados integram o escopo pertinente; espera não aumenta automaticamente a camiseta. Não misture tamanho de fornecedores com o tamanho da equipe consumidora nem some camisetas. Separe bloqueio total, parcial ou nenhum; identifique atividades que avançam.
6. Analise grafo: siga cadeias transitivas, procure ciclos de bloqueio e dependências compartilhadas. Sem duração, disponibilidade e calendário suficientes, mostre cadeia potencialmente bloqueante, não caminho crítico calculado. Com dados, use precedências e previsão separada, indicando hipóteses. Verifique alternativa, desacoplamento, mock/contrato, entregas incrementais, negociação, autosserviço ou remoção de dependência; não introduza risco sem avaliar.
7. Use Team Topologies como lente opcional: colaboração temporária para descoberta conjunta, X-as-a-Service para consumo bem definido, facilitação para transferência de capacidade. Valide o modo com as equipes; não imponha organograma nem trate colaboração como garantia de prazo.
8. Gere mapa e handoff por dependência. Se houver ciclo sem solução, peça decisão sobre qual aresta quebrar e registre discovery ou impedimento; se prazo externo não confirmado, condicione forecast. Reavalie quando fornecedor confirmar, mudar prazo, entregar, falhar ou alterar contrato.

### Saída
D-ID, fornecedor -> consumidor, entregável, aceite, tipo, relação, predecessores/IDs, bloqueio, criticidade, responsável, solicitante/fornecedor, data necessária, data acordada ou condição, evidência de compromisso, status, efeito trabalho/calendário/confiança/viabilidade, alternativa, ação e gatilho. Use `assets/raid-register.md`, incluindo sua seção de mapa de dependências.

### Limites
Um mapa não confirma que outro time assumiu trabalho. Não atribua responsabilidades sem evidência e não publique informação privada sem autorização.
