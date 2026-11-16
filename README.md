# SkillForge

Biblioteca versionada de **skills para agentes de IA**, criada para reutilizar conhecimento, processos e automações em diferentes ferramentas.

Cada skill é independente, portátil e segue o padrão [Agent Skills](https://agentskills.io/specification).

## Estrutura

```text
skillforge/
├── skills/                  # Skills prontas, uma pasta por habilidade
│   └── skillforge-maintainer/
│       ├── SKILL.md
│       └── references/
├── templates/               # Modelo para criar uma nova skill
├── scripts/                 # Gerador e validador
├── tests/                   # Testes da estrutura
├── docs/                    # Categorias, organização e instalação
├── .github/workflows/       # Validação automática no GitHub
├── AGENTS.md                # Orientações para agentes que editarem este repositório
└── CONTRIBUTING.md          # Como contribuir e manter a qualidade
```

**Importante:** as skills ficam diretamente em `skills/<nome-da-skill>/`. Não criamos `skills/engenharia/<skill>/`, porque vários agentes e instaladores esperam uma pasta própria por skill. As categorias são registradas em `metadata.category` no `SKILL.md`.

## Criar uma skill

```bash
python -m pip install -r requirements-dev.txt
python scripts/new_skill.py eventstorming-facilitator \
  --category architecture \
  --description "Facilita entrevistas e modelagem EventStorming a partir de processos e documentos."
python scripts/validate_skills.py
```

Depois, edite `skills/eventstorming-facilitator/SKILL.md` e inclua `references/`, `scripts/` e `assets/` apenas se forem realmente necessários. O comando acima **cria somente um esqueleto**, não uma skill finalizada.

## Skills disponíveis

- [tech-lead-1on1-coach](skills/tech-lead-1on1-coach/SKILL.md): preparar, conduzir e registrar sessões 1:1 entre gerentes e Tech Leads, com feedback por evidências e acompanhamento de ações. Status experimental.

- [meu-bebe-popup](skills/meu-bebe-popup/SKILL.md): transformar roteiros em vídeos verticais de livro pop-up de papel com a identidade do Meu Bebê em Foco, narração sincronizada, legendas curtas e SFX discretos. Inclui prancha, paleta e helper de legendas. Status experimental; render completo ainda não homologado.
- [human-response](skills/human-response/SKILL.md): comunicação natural, simples e direta em PT-BR para todos os agentes, com preservação de fatos, riscos e formatos. Status experimental.
- [humanizer-ptbr-manager](skills/humanizer-ptbr-manager/SKILL.md): revisão natural de textos de gestão em português brasileiro sem alterar evidências, riscos ou decisões. Status experimental.

- [parental-motion-collage](skills/parental-motion-collage/SKILL.md): editar e renderizar Shorts 9:16 de parentalidade, com colagem 2D editorial colorida, recortes independentes, câmera, legendas e starter Remotion. Status experimental.
- [foco-motion-tiktok](skills/foco-motion-tiktok/SKILL.md): transformar prints de assuntos sugeridos do TikTok em roteiros e scripts de cenas Foco Motion 3D para Meu Bebê em Foco. Status experimental.
- [skillforge-maintainer](skills/skillforge-maintainer/SKILL.md): criar, revisar e manter esta biblioteca de skills.
- [video-editing-longform-pt](skills/video-editing-longform-pt/SKILL.md): analisar referências e recriar ou editar vídeos longos, com capítulos, retomada e validação. Status experimental.
- [manga-hq-story-script-pt](skills/manga-hq-story-script-pt/SKILL.md): contar a história inteira em geral10–30min, sem anúncios, com gancho, intro, análise, CTA, outro, identidade da obra e mapa de imagens/painéis. Status experimental.
- [manga-hq-video-editor-pt](skills/manga-hq-video-editor-pt/SKILL.md): editar a história inteira com fundo original por obra, cor preservada, movimentos dinâmicos e suaves, gancho, intro, análise, CTA, outro e mix, sem anúncios. Inclui builder e renderer dos painéis e composição final. Status experimental.

## Organização e uso

- [Arquitetura do repositório](docs/STRUCTURE.md)
- [Categorias e convenções de nomes](docs/CATEGORIES.md)
- [Instalação no Codex e Claude Code](docs/INSTALLATION.md)
- [Sugestões de próximas skills](docs/BACKLOG.md)
- [Guia para contribuições](CONTRIBUTING.md)

## Verificação

```bash
python -m pip install -r requirements-dev.txt
python scripts/validate_skills.py
python -m unittest discover -s tests -v
```

Toda alteração em `main` e todo pull request passam pela validação automática. Não coloque API keys, credenciais ou dados sensíveis nas skills.
