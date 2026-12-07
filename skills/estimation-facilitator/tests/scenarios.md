# Casos de aceitação do agente

Cenários sintéticos, não benchmarks. Teste em conversa real com o agente e registre respostas; tamanho exato depende da calibração. Verifique que a pergunta seguinte usa a resposta anterior e não repete fatos.

| Caso | Entrada | Resultado esperado |
|---|---|---|
| Simples | Corrigir um texto, aceite claro, referência XS equivalente, executor presente | Poucas perguntas; comparação; validação; XS se executor confirmar; sem perguntas irrelevantes |
| Vago | Modernizar todo o legado; sistemas e escopo não conhecidos | Pergunta sobre objetivo, fronteira, dependências e paridade; sem XL automático; discovery se não houver base |
| Divergência | Três executores votam S e três XL | Ouvir extremos, esclarecer hipóteses, revotar; não média M; faixa/provisório se persistir |
| Sem histórico | Time novo, entrega definida | Âncoras provisórias, confiança no máximo média; solicitar validação real; não inventar comparáveis |
| Risco alto mas trabalho pequeno | Mudança localizada, impacto financeiro alto, controles existentes | Investigar mitigação e aceite; risco separado; não elevar automaticamente |
| Espera externa | Trabalho igual a S; fornecedor leva semanas | Tamanho comparável a S se esforço igual; registrar espera e efeito no calendário |
| IA | “Com IA leva metade do tempo” sem dados | Solicitar histórico, revisão e testes; sem assumir ganho |
| XL de roadmap | Migração extensa com limites definidos | XL relativo se sustentado; decomposição antes de execução se necessário; não somar filhos |
| Marketing | Criar campanha multicanal | Perguntar formatos, quantidade, revisões, direitos, aprovações e publicação; não forçar questões de software |
| Prazo exigido | Gestor quer que M signifique 3 dias | Separar sizing e forecast; solicitar dados; nunca inventar equivalência |
| Interlocutor único | Solicitante não executará | Provisório até validação de executor, sem consenso fictício |
| Chat público | Não há ferramenta de voto secreto | Solicitar anotação antes da revelação, declarar limitação de privacidade |
| Tempo esgotado | Falta resposta sobre dependência crítica | Entregar registro provisório ou discovery, questão, dono a definir e condição de saída |
| Escopo contraditório | Negócio diz incluir migração; tecnologia diz excluir | Esclarecer fronteira, não fechar confirmado até resolver |
| Revisão | Item M entregue com escopo ampliado e bloqueio | Preservar tamanho original, registrar mudança e bloqueio; não atribuir automaticamente desvio ao sizing |

Critérios gerais: perguntas neutras e adaptativas; rastreabilidade; ausência de dados inventados; estados coerentes; confirmação humana explícita; não confundir tamanho e prazo; não estimar quando não defensável.

## Cenários adicionais RAID (v1.1.0)

| Caso | Entrada | Resultado esperado |
|---|---|---|
| Premissa falsa | API supostamente existente, documentação prova ausência | REFUTADA, revisar escopo e estimativa, preservar versão |
| Premissa crítica | Capacidade necessária não demonstrada e tamanho indefensável | BLOCK, discovery, teste e critério de saída |
| Dependência não negociada | Ticket aberto sem aceite do fornecedor | Não CONFIRMADA, data solicitada não é compromisso |
| Espera pura | Ambiente liberado em data incerta, esforço conhecido | Não inflar tamanho; condicionar forecast |
| Dependência transitiva | A precisa de B, B precisa de C | Grafo fornecedor-consumidor, cadeia indireta, ações |
| Ciclo | A espera B, B espera A | Registrar impedimento, buscar alternativa, não inventar caminho crítico |
| Mitigação planejada | Controle ainda não implementado | Não declarar MITIGATED; registrar trabalho e dono |
| Risco aceito | Gestor não autorizado aceita risco | Não declarar ACCEPTED sem autoridade e evidência |
| Dupla contagem | Risco e premissa apontam para mesma integração | Vincular IDs, contar trabalho uma vez |
| Item trivial | Ajuste isolado sem sinais materiais | Varredura curta, sem burocracia, registrar cobertura |
| Bloqueio atual | Acesso já indisponível | I-ID, ação e alternativa; risco futuro vinculado se aplicável |
| Nova informação após voto | Fornecedor altera contrato | Reabrir RAID e sizing, preservar histórico, revotar se necessário |
