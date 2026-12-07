# T-Shirt Estimation Agent | v1.0

Pacote de seis Agent Skills em Markdown com YAML front matter. Idioma PT-BR. Reutilizável em agentes que conseguem ler skills e seus recursos. Não contém integrações executáveis nem instala automaticamente uma skill em plataforma alguma.

## Instalação genérica
Copie as seis pastas para o diretório de skills suportado pelo seu agente, mantendo seus nomes, arquivos SKILL.md e subpastas. Carregue `estimation-facilitator` como entrada e disponibilize as outras cinco na mesma raiz. Se sua plataforma não suporta descoberta automática de skills, forneça os seis arquivos como contexto e instrua o agente a coordená-los. As referências e os templates são lidos quando necessários.

## Comando de entrada
“Use a skill estimation-facilitator e conduza uma reunião T-shirt sizing. Faça perguntas adaptativas, uma por vez, até produzir uma estimativa fundamentada. Não invente respostas, não antecipe seu voto e não transforme tamanho em prazo. No final, entregue o relatório da sessão.”

## Componentes
- estimation-facilitator: orquestração, protocolo e modos.
- estimation-discovery: perguntas universais, módulos de domínio e gate.
- estimation-calibration: escala, âncoras e aprendizado empírico.
- estimation-sizing: classificação, confiança, estados e decomposição.
- estimation-consensus: votação real, afinidade, divergências e validação.
- estimation-report: registro humano, schema JSON, forecast separado e métricas.

`tests/scenarios.md` contém casos de aceitação para testar o agente antes do uso real. `estimation-facilitator/references/sources.md` contém a base da pesquisa e decisões de design. 

## Limites
O agente não substitui especialistas ou executores. Uma escala necessita contexto; não há conversão universal de camiseta para tempo. A classificação pode ser provisória ou não estimável. Votação privada requer ferramenta ou procedimento que realmente a garanta. Nenhum cenário de teste é uma execução real do agente; são especificações para validação posterior.
