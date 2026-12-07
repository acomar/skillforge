---
name: estimation-assumption-validation
description: >-
  Elicita, documenta e valida premissas explícitas e implícitas, testando o impacto de serem falsas. Use quando estimar com informação incompleta, cenários condicionais ou hipóteses de capacidade, escopo ou tecnologia.
metadata:
  category: research
  status: experimental
  version: "1.1.0"
---

# Validação de premissas

## Procedimento adaptativo
1. Pergunte "O que estamos considerando verdadeiro para esta estimativa, mas ainda não demonstramos?" Revise afirmações como "já existe", "é só", "o time vai", "não precisa", "será reutilizado", "a IA acelera", "a aprovação sai". Investigue escopo/volumes, disponibilidade/capacidade, familiaridade, dados, interfaces, ambiente, qualidade, restrições, terceiros e aceite, apenas conforme contexto.
2. Formule a premissa como proposição verificável (ex.: API suporta o volume de pico exigido). Registre origem e evidências favoráveis e contrárias. Fatos verificados são fatos, não premissas abertas.
3. Pergunte "Se for falsa, o que muda no trabalho, calendário, confiança ou viabilidade?" Identifique criticidade para dimensionamento versus previsão. Para mudança material, crie cenário condicional com tamanho/faixa apenas se calibrado; não invente diferença percentual.
4. Defina teste mínimo: consultar contrato/documentação, confirmar com responsável autorizado, testar em ambiente adequado, obter amostra, protótipo ou discovery. Registre quem pode validar, critério objetivo, prazo necessário e acordado separadamente, e custo/esforço de validação se conhecido. Se não houver capacidade de testar na sessão, não pressione por resposta fictícia.
5. Estados: PENDENTE, VALIDADA (evidência suficiente, fonte/data), REFUTADA (evidência contrária), EXPIRADA (condição deixou de valer). Se aceita como hipótese de planejamento, permanece pendente, com decisão e exposição explícitas. Não confunda confiança do participante com verificação.
6. Vincule riscos, impedimentos e dependências derivados. Se refutada, revise escopo, tamanho e plano, preserve versão original. Se crítica para trabalho e pendente, gate CONDITIONAL ou BLOCK conforme defensabilidade; hipótese apenas de calendário condiciona previsão sem inflar tamanho.

## Saída
A-ID, proposição, fonte, evidência, estado, criticidade, cenário se falsa, método/teste e critério, dono, prazos, impactos separados, ação e gatilho de revisão. Não declare validação em nome de outro time. Use registro RAID comum.
