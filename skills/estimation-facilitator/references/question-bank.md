# Banco adaptativo de perguntas

Use as perguntas universais da skill antes dos módulos. Combine módulos se o trabalho for híbrido. Quando o domínio for novo, infira o ciclo de vida (preparar, produzir, validar, entregar, operar), peça a definição de pronto e investigue interfaces, volumes e falhas em linguagem do domínio.

| Contexto | Perguntas de investigação |
|---|---|
| Produto e software | Quais fluxos, personas, regras e exceções? Quais componentes, contratos, telas, dados ou permissões mudam? O que reutilizamos? Como testaremos, implantaremos e observaremos? |
| Legado e modernização | O comportamento existente está documentado? Quais dependências ocultas, formatos, jobs e janelas batch? Precisamos de coexistência, reconciliação, migração ou rollback? Como provar paridade? |
| Regulatório/financeiro | Qual obrigação e interpretação foi validada? Quais evidências, rastreabilidade, segregação, segurança, aprovações e prazo obrigatório? Quais sistemas e processos mudam? Que controles serão implementados? |
| Sustentação/incidente | Há causa raiz conhecida? Reprodução disponível? É contenção, correção permanente ou investigação? Qual blast radius, regressão, mudança emergencial e recuperação? |
| Dados e IA | Há acesso e qualidade de dados? Quais volumes, rótulos, fontes e permissões? Quais métricas de avaliação, casos adversos, revisão humana, custo e monitoramento? É protótipo ou produção? |
| Infra/cloud | Quais ambientes e ativos? Quais redes, identidades, capacidades e dependências? Há IaC, segurança, observabilidade, testes de carga, migração, rollback e janela? |
| Processos e operações | Qual volume, frequência, exceções, handoffs e SLA? Quais áreas, controles e aprovações? Há treinamento, documentação e período de transição? |
| Marketing e conteúdo | Quantos canais, peças, formatos, idiomas e revisões? Quais fontes, direitos, aprovações, padrões, publicação e métricas? O que pode ser reaproveitado? |
| Pesquisa e discovery | Qual pergunta ou decisão? Qual evidência mínima? Quais fontes, amostras, métodos e limitações? Quando encerrar mesmo sem conclusão favorável? |
| Compras e fornecedores | Quantos fornecedores, requisitos, cotações, contratos, diligências e integrações? Quem decide? Quais lead times externos e alternativas? |
| Eventos/projetos físicos | Qual local, público, escala, fornecedores, licenças, recursos e segurança? Quais preparações, execução, desmontagem e critérios de aceite? |
| Pessoas e mudança organizacional | Quais públicos, processos, políticas, comunicação, formação, adoção e validação? Quem tem autoridade? Quais dependências e dados sensíveis? |

## Perguntas discriminadoras
- Esforço: “Quantas unidades distintas precisam ser produzidas ou validadas? Quais passos repetidos podem ser reaproveitados?”
- Complexidade: “Qual parte exige uma solução que ainda não conhecemos?”
- Incerteza: “O que teria de ser verdade para este trabalho ser menor? O que pode torná-lo maior?”
- Comparação: “Entre a referência menor e a maior, a qual este item se aproxima? Qual diferença explica isso?”
- Encerramento: “Existe alguma atividade obrigatória ou hipótese que mudaria o tamanho e ainda não foi considerada?”
