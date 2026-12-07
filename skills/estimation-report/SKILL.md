---
name: estimation-report
description: >-
  Gera registro e relatório auditável da estimativa T-shirt, com evidências, confiança, decisões, riscos, ações e dados para recalibração. Use após uma sessão ou para revisar estimativas concluídas.
metadata:
  category: operations
  status: experimental
  version: "1.1.0"
---

# Relatório e aprendizado

## Procedimento
Use `templates/estimate-record.md` para cada item e `templates/estimate-record.schema.json` quando houver integração estruturada. Use campos desconhecidos como “não informado” ou null; não invente datas, responsáveis, aprovações, votos ou evidências. Registre origem de cada premissa relevante (participante, documento, histórico, hipótese do agente) e preserve distinção. A versão de sizing deve permanecer imutável após registro; revisões criam versões e indicam motivo.

## Relatório humano
Abra com item, unidade, decisão, contexto, tamanho/faixa, estado e confiança. Depois inclua escopo/aceite; referência e comparação; esforço, complexidade, incerteza e fatores complementares; riscos, dependências e espera separada; divergências e validação; ações, responsáveis reais ou a definir, critérios de saída e gatilhos de revisão. Se XL, indique estratégia de decomposição; se discovery, indique perguntas e teste mínimos. Em múltiplos itens, apresente tabela por item, distribuição por tamanho e bloqueios compartilhados; não some camisetas.

## Prazo ou orçamento (somente se solicitado)
Produza previsão separada do sizing com base em dados de contexto comparável, início/fim, capacidade, calendário e dependências. Para item único, pode usar distribuição histórica por classe/tamanho se suficientemente representativa; informe n, janela, mediana, P85 empírico e limitações. P85 histórico não garante probabilidade futura. Para lote, throughput histórico e simulação/forecast podem ser úteis se unidade e fluxo forem comparáveis; documente método, capacidade, hipóteses, dependências e intervalos. Não some percentis de itens como previsão de lote. Sem histórico, não invente datas: se necessário, elicite estimativas absolutas por etapa em cenários e explicite a baixa confiança; não converta a camiseta diretamente em horas. Orçamento requer custos unitários, composição de esforço e hipóteses separados.

## Revisão após entrega
Registre tamanho inicial e revisado (se existir), resultado, escopo que mudou, início/fim, tempo bloqueado, esforço real se medido, controles/retrabalho e causa de desvio. Use `estimation-calibration` para recalibrar. Métricas: n por categoria, mediana/P85 de cycle time, throughput, acordo da primeira rodada (votos no tamanho modal/votos válidos; informe abstenções), taxa de reestimativa, taxa de XL decompostos quando necessário, tempo de sessão por item. Não avalie pessoas por essas métricas. Se categorias se sobrepõem, investigue composição, bloqueios, tamanho amostral e escopo antes de alterar escala. Revisão inicial sugerida trimestral ou após 30–50 itens.

## Integridade
Valide se status, tamanho, faixa e confiança são coerentes. CONFIRMADO exige tamanho único, confiança média/alta e validação humana; DISCOVERY_NECESSÁRIO exige tamanho nulo e ações. Não declare votação privada quando não foi possível. Não persista nem publique sem autorização. Entregue o relatório mesmo que provisório.

## Registro RAID estruturado
Inclua campo `raid` do schema de saída em novas sessões (mesmo se não houver registros, informe cobertura e gate), e anexe o mapa quando aplicável. Preserve campos antigos como resumo compatível. Use IDs e referências entre registros, estado, evidência, dono, próxima ação, prazo e critério. Diferencie data necessária de compromisso confirmado do fornecedor. Não apresente risco aceito, premissa validada ou compromisso externo sem evidência. O gate pode condicionar só a previsão quando o sizing estiver fundamentado. Registre gatilhos de revisão.
