# T-Shirt Estimation Agent | v2.0.0

Três Agent Skills em português, com responsabilidades reutilizáveis. A versão 2.0 consolida as dez anteriores sem eliminar seus procedimentos. Não instala integrações nem automatiza ações externas.

## Instalação e uso
Copie as três pastas para o diretório de skills do agente, incluindo subpastas. Carregue `estimation-facilitator` como entrada e disponibilize `estimation-sizing` e `estimation-raid-management` na mesma raiz. Em plataformas sem descoberta automática, forneça os três SKILL.md e os recursos necessários. Carregue referências e templates sob demanda.

Comando sugerido: “Use estimation-facilitator com estimation-sizing e estimation-raid-management. Conduza uma reunião de estimativa T-shirt com perguntas adaptativas, uma por vez. Aplique o gate RAID, valide com os executores e gere o relatório fundamentado.”

## Componentes
- `estimation-facilitator`: orquestração, discovery em 12 contextos, votação, consenso, registro, forecast separado e aprendizado.
- `estimation-sizing`: calibração empírica, escala, analogias, confiança, decomposição e estados.
- `estimation-raid-management`: riscos e ROAM, premissas verificáveis, impedimentos, dependências e compromissos entre times, mapa, gate e revisão.

## Recursos
- `references/question-bank.md`: banco adaptativo de perguntas.
- `references/sources.md`: base de pesquisa e decisões metodológicas.
- `templates/estimate-record.md` e `templates/estimate-record.schema.json`: relatório e contrato de saída.
- `../estimation-raid-management/assets/raid-register.md`: registro RAID e mapa de dependências consolidados.
- `tests/scenarios.md`: 27 cenários de aceitação sintéticos; não são testes executados.

## Migração 1.1 → 2.0
| Skill anterior | Destino |
|---|---|
| estimation-discovery | estimation-facilitator, Discovery adaptativo |
| estimation-consensus | estimation-facilitator, Facilitação de consenso |
| estimation-report | estimation-facilitator, Relatório e aprendizado |
| estimation-calibration | estimation-sizing, Calibração de escala |
| estimation-risk-analysis | estimation-raid-management, Análise de riscos |
| estimation-assumption-validation | estimation-raid-management, Validação de premissas |
| estimation-dependency-mapping | estimation-raid-management, Mapeamento de dependências |

Atualize prompts e instalações que mencionam os sete nomes antigos. Os caminhos antigos deixam de existir na branch principal; o histórico Git preserva a versão anterior. O contrato JSON de dados permanece idêntico ao da versão 1.1.0.

## Limites
O agente não substitui especialistas nem executores. Uma escala necessita contexto; não há conversão universal de camiseta para tempo. A classificação pode ser provisória ou não estimável. Votação privada requer ferramenta ou procedimento que realmente a garanta. Nenhum cenário de teste é uma execução real do agente; são especificações para validação posterior. Maturidade experimental.
