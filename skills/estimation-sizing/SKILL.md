---
name: estimation-sizing
description: >-
  Calibra a escala XS–XL com referências históricas, dimensiona trabalho relativamente, avalia confiança, decomposição e necessidade de discovery. Use para classificar itens, dimensionar backlog ou recalibrar a escala.
metadata:
  category: operations
  status: experimental
  version: "2.0.0"
---

# Calibração e dimensionamento T-shirt

## Calibração de escala

### Procedimento
1. Identifique equipe/fornecedor executor, domínio, tipo e nível da unidade, definição de pronto, condições de execução e versão da escala. Não misture tarefa, épico e iniciativa. Não misture classes de trabalho com comportamento muito diferente sem investigar.
2. Solicite 3 a 5 exemplos concluídos, se disponíveis, idealmente de tamanhos variados; recupere dados autorizados se houver ferramenta. Por exemplo: escopo, aceite, trabalho real, bloqueios, mudança de escopo, data, ambiente e ferramentas. Não invente histórico.
3. Selecione uma referência central M representativa; ordene as demais relativamente, verificando se S e L são distinguíveis; adicione XS e XL se houver evidência. Evite itens atípicos como padrão; mantenha exceções registradas, não descarte por conveniência.
4. Valide com executores a razão da ordenação. Registre exemplos, diferenças, critérios e data. Se não houver exemplos reais, crie âncoras ilustrativas para o domínio com concordância dos presentes. Marque `PROVISORIA` e confiança no máximo média até haver evidência real adequada. Se nem executor/contexto é conhecido, não apresente escala como calibrada.
5. Reutilize escala vigente até evidência de mudança. Não mude a escala para obter prazo desejado. Se houver mudança relevante na equipe, processo, automação, IA ou qualidade, abra uma nova versão e preserve o histórico.

### Escala inicial (não é conversão de tempo)
| XS | Alteração localizada, mínima, conhecida e de verificação simples |
| S | Entrega pequena e familiar com poucas etapas ou variações |
| M | Entrega típica, várias etapas e algumas decisões ou interfaces conhecidas |
| L | Entrega consideravelmente maior que M, múltiplas frentes ou esforço de validação relevante |
| XL | Trabalho materialmente maior que L para esta unidade; avaliar decomposição ou discovery |

`?` significa falta de informação, não tamanho. Não confundir XL com desconhecimento. A escala é ordinal. Não somar letras nem impor fatores numéricos; se uma organização exigir pontos, documente a regra local e não use como conversão universal de tempo.

### Atualização empírica
Após conclusão, conserve tamanho original, versão, tamanho revisado, escopo e mudanças, início/fim, bloqueios, dados de esforço se disponíveis, contexto e incidentes/retrabalho. Compare mediana e P85 de cycle time por tamanho dentro de classes comparáveis. Registre tamanho da amostra; pequenos grupos tornam percentis instáveis. Use P85 empírico por nearest rank (posição ceil(0,85*n) na série ordenada). Investigue sobreposição e desvios com contexto; não exija separação perfeita nem confunda cycle time com esforço. Use throughput para previsão de volume, não como medida individual. Revise a cada 30–50 itens ou trimestralmente como política inicial adaptável; jamais reescreva sizing histórico para parecer preciso.

### Saída
Identificador e versão de escala, contexto, unidade, critérios XS–XL, referências por tamanho e respectivas fontes, status empírico/provisório, limitações e eventos que disparam recalibração.

## Dimensionamento relativo

### Princípio
O tamanho expressa a magnitude relativa do trabalho completo no contexto acordado. Não é prazo, custo, valor, prioridade, criticidade ou produtividade individual. As dimensões abaixo ajudam a raciocinar, não são uma fórmula de pontuação universal.

| Dimensão | Baixa | Média | Alta |
|---|---|---|---|
| Esforço/volume | poucas atividades/entregáveis | conjunto típico | muitas atividades, volumes ou validações |
| Complexidade | padrão conhecido | decisões e interfaces moderadas | solução inédita, coordenação ou regras difíceis |
| Incerteza | hipóteses testadas | lacunas delimitadas | desconhecidos que podem mudar o escopo ou abordagem |
| Dependências | controladas e simples | coordenação/contratos conhecidos | dependências numerosas/críticas, trabalho de integração relevante |
| Qualidade/validação | aceite simples | cobertura e integração moderadas | controles, testes, evidências ou transição extensos |
| Risco | poucas medidas extras | mitigação identificada | mitigação relevante ou viabilidade em aberto |

Dependências, qualidade e risco são explicadores das três dimensões centrais, não fatores independentes para somar. Um impacto alto sem trabalho extra não aumenta automaticamente o tamanho. Espera externa afeta previsão de calendário, não necessariamente tamanho. Considere trabalho de mitigação efetivamente incluído. Avalie familiaridade do executor e reutilização real.

### Algoritmo qualitativo
1. Aplique o gate de discovery de `estimation-facilitator` e o gate de `estimation-raid-management` quando houver uma sessão completa. Confirme unidade, escala, escopo e aceite. Se uma lacuna crítica inviabilizar comparação, retorne nulo e DISCOVERY_NECESSÁRIO; formule investigação mínima. Se houver cenários plausíveis e comparáveis, use faixa condicional PROVISÓRIO.
2. Registre para cada dimensão nível baixo/médio/alto/desconhecido, evidência e impacto sobre o trabalho. Faça inventário das partes do trabalho até o aceite, sem sobrepor atividades compartilhadas.
3. Compare com pelo menos uma âncora disponível; idealmente duas vizinhas. Explique por que o item é menor, parecido ou maior. Considere magnitude global; nenhum critério isolado determina automaticamente tamanho. Não use média de categorias, pesos fixos ou máximo automático.
4. Para tamanhos vizinhos, formule a pergunta que poderia distinguir os dois. Se resolvida, selecione o tamanho melhor sustentado; se não, preserve faixa ou alternativa e condições. Não escolha a maior por padrão só por incerteza.
5. Avalie XL ou trabalho que excede o nível de granularidade: tente dividir por resultado verificável, etapa com valor, segmento, integração, variante ou hipótese. Evite dividir apenas por função técnica quando isso impede entrega verificável. Registre trabalho compartilhado separado e reestime cada filho; não some tamanhos. Em roadmap, XL pode permanecer válido se a decisão for estratégica, mas marque necessidade de decomposição antes de execução quando não couber no fluxo.
6. Registre hipótese de tamanho internamente até a rodada inicial de votos. Submeta à etapa de consenso de `estimation-facilitator`; se não houver executores, resultado é assistido e provisório.

### Confiança (qualitativa, não probabilidade)
- Alta: escopo e aceite claros; comparáveis empíricos adequados; premissas críticas tratadas; executor valida e divergências relevantes resolvidas.
- Média: entendimento suficiente, mas analogias parciais ou escala provisória validada, ou incertezas delimitadas. Indique como melhorar.
- Baixa: escopo parcial, referência fraca, discordância relevante ou informação não verificada. Use provisório, faixa ou discovery. Não invente percentuais.

### Estados de decisão
- CONFIRMADO: executores validam classificação de tamanho único, escala acordada, sem lacuna material aberta; pode ter confiança média ou alta.
- PROVISÓRIO: hipótese/intervalo com condições, falta de validação, discordância não crítica ou escala ainda não acordada. Não representa compromisso.
- DISCOVERY_NECESSÁRIO: não existe base defensável para estimar; tamanho nulo, ação e critérios de saída obrigatórios.
- DECOMPOR: trabalho grande demais para o nível de execução; tamanho XL se sustentado ou outra classificação se política local; proposta de partes e condição de reestimativa. Não é sinônimo de desconhecido.

### Saída
Tamanho ou nulo, faixa opcional ordenada, estado, confiança, comparação e referências, dimensão por dimensão, fatores principais, fatores que poderiam alterar o resultado, decomposição e/ou discovery. Explique por que não é um tamanho vizinho quando houver disputa. Não prometer prazo.

### Gate RAID obrigatório
Consuma o resultado de `estimation-raid-management` antes da validação humana. BLOCK impede tamanho quando não houver faixa defensável; CONDITIONAL por incerteza crítica sobre trabalho impede CONFIRMADO. Dependência crítica apenas de calendário pode manter sizing confirmado quando os demais critérios forem satisfeitos, mas não confirma prazo. Inclua mitigação e integração previstas uma única vez; se a premissa falhar, reestime. Gate PASS não substitui consenso ou demais critérios.
