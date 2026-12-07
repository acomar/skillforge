---
name: estimation-risk-analysis
description: >-
  Identifica, avalia e trata riscos futuros com evidência, impacto, probabilidade, mitigação e ROAM. Use quando uma estimativa tiver exposição técnica, operacional, regulatória, comercial ou externa.
metadata:
  category: operations
  status: experimental
  version: "1.1.0"
---

# Análise de riscos

## Entradas e investigação
Consuma escopo, aceite, contexto, dependências e premissas. Pergunte primeiro: "O que pode acontecer que faria esta entrega exigir mais trabalho ou falhar?" Se necessário explore solução desconhecida, dados, segurança, capacidade, qualidade, integração, terceiros, implantação, operação, adoção e mudanças regulatórias. Pergunte causa, evento, consequência, controles existentes e histórico. Não converta problema atual em risco futuro: vincule um impedimento.

## Procedimento
1. Escreva cada risco no formato causa -> evento incerto -> consequência. Registre fonte e evidência; diferencie relato, hipótese e fato.
2. Classifique probabilidade (baixa/média/alta/desconhecida) e impacto (baixo/médio/alto/desconhecido), com critérios acordados e justificativa. Por padrão baixo = localizado e reversível; médio = retrabalho ou atraso relevante; alto = ameaça objetivo, viabilidade, obrigação ou operação crítica. Probabilidade baixa = improvável dadas evidências, média = plausível, alta = provável; sem base, desconhecida. Não invente percentuais. Priorize impacto alto e incerteza material; escale risco grave à autoridade apropriada.
3. Separe exposição inerente, controles, risco residual e consequências sobre esforço, calendário, confiança e viabilidade. Pergunte "Que trabalho de prevenção já faz parte do escopo? Que trabalho novo seria necessário? O que faríamos se ocorresse?"
4. Defina resposta: evitar, reduzir, transferir/compartilhar quando aplicável ou aceitar conscientemente; atribua dono, ação verificável, gatilho de contingência, prazo acordado e critério de encerramento. Não simule aceitação nem declare mitigação executada sem evidência.
5. Use ROAM para comunicar o tratamento: RESOLVED quando a ameaça foi eliminada com evidência; OWNED quando há responsável real que aceitou tratar; ACCEPTED quando a autoridade competente aceitou explicitamente o risco residual; MITIGATED quando controles efetivos estão demonstrados. Se ação apenas planejada, mantenha estado em aberto e descreva mitigação planejada. Se não houver responsável ou evidência, deixe ROAM não classificado. Registre data e autoridade quando conhecidas.
6. Devolva cenários de tamanho condicionais quando sustentáveis; inclua só trabalho de mitigação efetivamente previsto. Não some severidade ao sizing. Se o evento comprometer a delimitação ou viabilidade e não houver faixa defensável, encaminhe para discovery.

## Saída
R-ID, causa/evento/consequência, fonte, probabilidade/impacto e critérios, controles, exposição residual, ROAM, resposta, mitigação, contingência/gatilho, dono e compromisso, evidência de tratamento, impactos separados, ação, prazo e encerramento. Use o registro RAID comum.

## Quando não usar
Não aplicar pontuação quantitativa sem critérios/dados e não substituir análise formal de risco regulatório, segurança ou aprovação exigida.
