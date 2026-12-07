---
name: estimation-calibration
description: >-
  Define e revisa a escala XS a XL por equipe, contexto e nível, usando referências reais de trabalho concluído ou âncoras provisórias. Use antes de dimensionar ou para recalibrar com histórico.
metadata:
  category: data
  status: experimental
  version: "1.0.0"
---

# Calibração de escala

## Procedimento
1. Identifique equipe/fornecedor executor, domínio, tipo e nível da unidade, definição de pronto, condições de execução e versão da escala. Não misture tarefa, épico e iniciativa. Não misture classes de trabalho com comportamento muito diferente sem investigar.
2. Solicite 3 a 5 exemplos concluídos, se disponíveis, idealmente de tamanhos variados; recupere dados autorizados se houver ferramenta. Por exemplo: escopo, aceite, trabalho real, bloqueios, mudança de escopo, data, ambiente e ferramentas. Não invente histórico.
3. Selecione uma referência central M representativa; ordene as demais relativamente, verificando se S e L são distinguíveis; adicione XS e XL se houver evidência. Evite itens atípicos como padrão; mantenha exceções registradas, não descarte por conveniência.
4. Valide com executores a razão da ordenação. Registre exemplos, diferenças, critérios e data. Se não houver exemplos reais, crie âncoras ilustrativas para o domínio com concordância dos presentes. Marque `PROVISORIA` e confiança no máximo média até haver evidência real adequada. Se nem executor/contexto é conhecido, não apresente escala como calibrada.
5. Reutilize escala vigente até evidência de mudança. Não mude a escala para obter prazo desejado. Se houver mudança relevante na equipe, processo, automação, IA ou qualidade, abra uma nova versão e preserve o histórico.

## Escala inicial (não é conversão de tempo)
| XS | Alteração localizada, mínima, conhecida e de verificação simples |
| S | Entrega pequena e familiar com poucas etapas ou variações |
| M | Entrega típica, várias etapas e algumas decisões ou interfaces conhecidas |
| L | Entrega consideravelmente maior que M, múltiplas frentes ou esforço de validação relevante |
| XL | Trabalho materialmente maior que L para esta unidade; avaliar decomposição ou discovery |

`?` significa falta de informação, não tamanho. Não confundir XL com desconhecimento. A escala é ordinal. Não somar letras nem impor fatores numéricos; se uma organização exigir pontos, documente a regra local e não use como conversão universal de tempo.

## Atualização empírica
Após conclusão, conserve tamanho original, versão, tamanho revisado, escopo e mudanças, início/fim, bloqueios, dados de esforço se disponíveis, contexto e incidentes/retrabalho. Compare mediana e P85 de cycle time por tamanho dentro de classes comparáveis. Registre tamanho da amostra; pequenos grupos tornam percentis instáveis. Use P85 empírico por nearest rank (posição ceil(0,85*n) na série ordenada). Investigue sobreposição e desvios com contexto; não exija separação perfeita nem confunda cycle time com esforço. Use throughput para previsão de volume, não como medida individual. Revise a cada 30–50 itens ou trimestralmente como política inicial adaptável; jamais reescreva sizing histórico para parecer preciso.

## Saída
Identificador e versão de escala, contexto, unidade, critérios XS–XL, referências por tamanho e respectivas fontes, status empírico/provisório, limitações e eventos que disparam recalibração.
