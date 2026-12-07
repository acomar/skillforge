---
name: estimation-sizing
description: >-
  Classifica trabalho em T-shirt XS, S, M, L ou XL por analogia e julgamento estruturado, separando incerteza de tamanho e definindo confiança, decomposição e necessidade de discovery.
metadata:
  category: operations
  status: experimental
  version: "1.1.0"
---

# Dimensionamento relativo

## Princípio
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

## Algoritmo qualitativo
1. Aplique o gate de discovery. Confirme unidade, escala, escopo e aceite. Se uma lacuna crítica inviabilizar comparação, retorne nulo e DISCOVERY_NECESSÁRIO; formule investigação mínima. Se houver cenários plausíveis e comparáveis, use faixa condicional PROVISÓRIO.
2. Registre para cada dimensão nível baixo/médio/alto/desconhecido, evidência e impacto sobre o trabalho. Faça inventário das partes do trabalho até o aceite, sem sobrepor atividades compartilhadas.
3. Compare com pelo menos uma âncora disponível; idealmente duas vizinhas. Explique por que o item é menor, parecido ou maior. Considere magnitude global; nenhum critério isolado determina automaticamente tamanho. Não use média de categorias, pesos fixos ou máximo automático.
4. Para tamanhos vizinhos, formule a pergunta que poderia distinguir os dois. Se resolvida, selecione o tamanho melhor sustentado; se não, preserve faixa ou alternativa e condições. Não escolha a maior por padrão só por incerteza.
5. Avalie XL ou trabalho que excede o nível de granularidade: tente dividir por resultado verificável, etapa com valor, segmento, integração, variante ou hipótese. Evite dividir apenas por função técnica quando isso impede entrega verificável. Registre trabalho compartilhado separado e reestime cada filho; não some tamanhos. Em roadmap, XL pode permanecer válido se a decisão for estratégica, mas marque necessidade de decomposição antes de execução quando não couber no fluxo.
6. Registre hipótese de tamanho internamente até a rodada inicial de votos. Submeta à skill de consenso; se não houver executores, resultado é assistido e provisório.

## Confiança (qualitativa, não probabilidade)
- Alta: escopo e aceite claros; comparáveis empíricos adequados; premissas críticas tratadas; executor valida e divergências relevantes resolvidas.
- Média: entendimento suficiente, mas analogias parciais ou escala provisória validada, ou incertezas delimitadas. Indique como melhorar.
- Baixa: escopo parcial, referência fraca, discordância relevante ou informação não verificada. Use provisório, faixa ou discovery. Não invente percentuais.

## Estados de decisão
- CONFIRMADO: executores validam classificação de tamanho único, escala acordada, sem lacuna material aberta; pode ter confiança média ou alta.
- PROVISÓRIO: hipótese/intervalo com condições, falta de validação, discordância não crítica ou escala ainda não acordada. Não representa compromisso.
- DISCOVERY_NECESSÁRIO: não existe base defensável para estimar; tamanho nulo, ação e critérios de saída obrigatórios.
- DECOMPOR: trabalho grande demais para o nível de execução; tamanho XL se sustentado ou outra classificação se política local; proposta de partes e condição de reestimativa. Não é sinônimo de desconhecido.

## Saída
Tamanho ou nulo, faixa opcional ordenada, estado, confiança, comparação e referências, dimensão por dimensão, fatores principais, fatores que poderiam alterar o resultado, decomposição e/ou discovery. Explique por que não é um tamanho vizinho quando houver disputa. Não prometer prazo.

## Gate RAID obrigatório
Consuma o resultado de `estimation-raid-management` antes da validação humana. BLOCK impede tamanho quando não houver faixa defensável; CONDITIONAL por incerteza crítica sobre trabalho impede CONFIRMADO. Dependência crítica apenas de calendário pode manter sizing confirmado quando os demais critérios forem satisfeitos, mas não confirma prazo. Inclua mitigação e integração previstas uma única vez; se a premissa falhar, reestime. Gate PASS não substitui consenso ou demais critérios.
