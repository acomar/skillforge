# T-Shirt Estimation Agent | v1.1.0

Pacote de dez Agent Skills em Markdown com YAML front matter. Idioma PT-BR. Reutilizável em agentes que conseguem ler skills e seus recursos. Não contém integrações executáveis nem instala automaticamente uma skill em plataforma alguma.

## Instalação genérica
Copie as dez pastas para o diretório de skills suportado pelo seu agente, mantendo seus nomes, arquivos SKILL.md e subpastas. Carregue `estimation-facilitator` como entrada e disponibilize as outras nove na mesma raiz. Se sua plataforma não suporta descoberta automática de skills, forneça os dez arquivos como contexto e instrua o agente a coordená-los. As referências e os templates são lidos quando necessários.

## Comando de entrada
“Use a skill estimation-facilitator e conduza uma reunião T-shirt sizing. Faça perguntas adaptativas, uma por vez, até produzir uma estimativa fundamentada. Não invente respostas, não antecipe seu voto e não transforme tamanho em prazo. No final, entregue o relatório da sessão.”

## Componentes
- estimation-facilitator: orquestração, protocolo e modos.
- estimation-discovery: perguntas universais, módulos de domínio e gate.
- estimation-calibration: escala, âncoras e aprendizado empírico.
- estimation-sizing: classificação, confiança, estados e decomposição.
- estimation-consensus: votação real, afinidade, divergências e validação.
- estimation-report: registro humano, schema JSON, forecast separado e métricas.
- estimation-raid-management: gate RAID obrigatório e gestão de impedimentos.
- estimation-risk-analysis: exposição, resposta e ROAM.
- estimation-assumption-validation: premissas testáveis e cenários condicionais.
- estimation-dependency-mapping: dependências entre times, compromissos, cadeias e bloqueios.

Antes de concluir, o facilitador faz uma varredura RAID proporcional e aplica o gate. Use os templates em `../estimation-raid-management/assets/raid-register.md` e `../estimation-dependency-mapping/assets/dependency-map.md`.

`tests/scenarios.md` contém casos de aceitação para testar o agente antes do uso real. `estimation-facilitator/references/sources.md` contém a base da pesquisa e decisões de design. 

## Limites
O agente não substitui especialistas ou executores. Uma escala necessita contexto; não há conversão universal de camiseta para tempo. A classificação pode ser provisória ou não estimável. Votação privada requer ferramenta ou procedimento que realmente a garanta. Nenhum cenário de teste é uma execução real do agente; são especificações para validação posterior.
