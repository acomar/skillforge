---
name: estimation-raid-management
description: >-
  Facilita mapeamento RAID de riscos, premissas, impedimentos e dependências em estimativas e planejamento. Use antes de sizing, compromissos de entrega ou revisão de iniciativas.
metadata:
  category: operations
  status: experimental
  version: "1.1.0"
---

# Gestão RAID para estimativas

## Objetivo e limites
Transformar incertezas em registros rastreáveis, ações e condições de revisão; não transformar criticidade, espera ou risco residual em tamanho automaticamente. Aplicável a qualquer domínio. Não substituir a autoridade de risco, segurança ou governança nem assumir compromisso em nome de terceiros.

## Entradas
Item/versão, objetivo, escopo, aceite, equipe, evidências da discovery e restrições. Reutilize respostas; se faltar informação decisiva, pergunte uma por vez. Não invente riscos específicos, responsáveis, datas, compromissos ou validações.

## Fluxo
1. Faça uma varredura proporcional ao item: o que pode ocorrer (R), o que presumimos (A), o que já impede/atrapalha (I), de quem/de que precisamos (D)? Verifique também etapas de testes, implantação, operação, aprovação, recursos, fornecedores e transições. Registre cada categoria como identificada, nenhuma identificada após verificação ou não investigada; vazio não significa ausência.
2. Aplique estimation-risk-analysis, estimation-assumption-validation e estimation-dependency-mapping quando houver sinais relevantes. Para itens triviais, use apenas a varredura curta. Priorize perguntas cujo resultado pode mudar viabilidade, tamanho, confiança ou calendário.
3. Para impedimentos existentes, registre fato e evidência, início se conhecido, trabalho bloqueado, impacto, dono, ação, critério de desbloqueio e alternativas paralelas. Trate a possível consequência futura como risco vinculado, sem duplicar impacto. Se uma premissa falhar ou uma dependência atrasar, abra ou atualize o impedimento correspondente.
4. Use identificadores R-001, A-001, I-001 e D-001 únicos no item; vincule registros relacionados e versões. Para cada registro, explicite evidência, estado, responsável real ou a definir, próxima ação, prazo acordado ou desconhecido, critério de encerramento e impacto separado em trabalho, calendário, confiança e viabilidade.
5. Leia os registros críticos de volta aos participantes e pergunte se falta algo capaz de alterar a decisão. Marque a cobertura como completa para a decisão atual ou parcial; ausência de informação não é confirmação.
6. Aplique o gate abaixo antes da validação do sizing e novamente após informação nova. Entregue o registro RAID ao estimation-sizing e estimation-report, com os vínculos e gatilhos de revisão.

## Gate RAID
- PASS: categorias verificadas proporcionalmente; nenhum fator crítico ao dimensionamento sem tratamento ou hipótese explicitamente validada; ações e evidências registradas. Não implica prazo confirmado.
- CONDITIONAL: tamanho ou faixa defensável, mas hipótese crítica, mitigação ou dependência que pode alterar o trabalho ainda não validada; estimativa PROVISÓRIA e confiança compatível. Dependência crítica apenas de calendário pode manter sizing confirmado se o trabalho estiver claro e executores validarem; previsão/compromisso permanece condicionado.
- BLOCK: desconhecimento crítico impede delimitar trabalho, viabilidade ou faixa defensável; DISCOVERY_NECESSÁRIO, tamanho nulo, ação e critério de saída. Não obrigue XL.
- DECOMPOR quando o nível da unidade exceder a granularidade adequada; aplique gate aos filhos sem somar tamanhos.
- Risco aceito por autoridade real não prova que a premissa é verdadeira, nem confirma disponibilidade externa. Não permita confirmação por silêncio ou voto sobre fatos desconhecidos.

## Saída
Use assets/raid-register.md e o campo raid do schema de estimation-report. Relate cobertura, registros, vínculos, gate e justificativa. Distinga criticidade de negócio e impacto real no esforço; nunca conte a mesma mitigação em dois itens. Preserve histórico e reavalie após confirmação, mudança, atraso, materialização ou encerramento. Sem capacidade de monitoramento, apenas recomende revisão pelo responsável; não prometa acompanhamento automático.

## Referências
RAID log (prática de gestão de projetos), ROAM (SAFe, tratamento de riscos) e modos de interação Team Topologies. Consulte as skills especializadas para aplicação. Os gates e campos deste pacote são convenções propostas, não requisitos oficiais dessas metodologias.
