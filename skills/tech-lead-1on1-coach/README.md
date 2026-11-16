# Tech Lead 1:1 Coach

Skill portátil para agentes que leem arquivos `SKILL.md`. Ajuda a preparar, conduzir, avaliar e registrar sessões 1:1 entre gerentes e Tech Leads.

## Começo rápido

1. Instale ou carregue `SKILL.md` como instrução da skill. Os arquivos `references/` e `templates/` são complementares.
2. Em um repositório ou pasta **privada e autorizada**, crie `registros/TL-A/` e use pseudônimos.
3. Diga ao agente: `Prepare meu 1:1 com TL-A para amanhã. Avalie compromissos e sugira cinco perguntas.`
4. Após a sessão: `Encerre o 1:1 de TL-A, registre evidências e até três ações para os dois lados.`
5. Na reunião seguinte: `Revise as ações pendentes de TL-A e prepare o novo 1:1.`

### Arquivos

- `SKILL.md`: instruções completas, autônomas e apropriadas para publicação pública sem dados de pessoas reais.
- `references/`: banco de perguntas e orientação de calibração.
- `templates/`: modelos de perfil, sessão e acompanhamento de ações.
- `tests/`: exemplos de aceitação manual.

## Nota sobre armazenamento

O arquivo `SKILL.md` não cria integrações nem garante persistência. O agente deve ter acesso real a um destino de escrita aprovado. Sem isso, deverá gerar arquivos prontos para salvar e declarar explicitamente o status pendente. Não coloque anotações reais de funcionários em um marketplace ou GitHub público.

## Publicar no Skill Forge

O Marketplace Skill Forge aceita um arquivo Markdown com frontmatter `name` e `description`:

```bash
npm install -g @ciao223/skill-forge-cli
skill-forge login
skill-forge publish -f SKILL.md --tags engineering,management,coaching
```

A publicação depende de login GitHub autorizado pelo titular; não inclua registros individuais na publicação.
