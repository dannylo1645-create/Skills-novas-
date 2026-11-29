# Skills novas

Skills para o Claude Code (e outros agentes compatíveis com `SKILL.md`).

| Skill | Para que serve |
|---|---|
| `find-skills` | Encontra e instala outras skills do diretório skills.sh (`npx skills find` / `npx skills add`) |
| `remotion-best-practices` | Ponto de entrada para todas as skills do Remotion |
| `remotion-create` | Cria um novo vídeo com Remotion |
| `remotion-markup` | Boas práticas de conteúdo, animação e efeitos |
| `remotion-captions` | Transcrição, exibição e animação de legendas |
| `remotion-elements` | Instala Elements (títulos, fundos, gráficos, estilos de legenda) |
| `remotion-interactivity` | Estrutura o código para ser editável no Remotion Studio |
| `remotion-maps` | Animações de mapas |
| `remotion-multimedia` | Trabalhar com Mediabunny |
| `remotion-render` | Exportar vídeo, imagem ou timeline OpenTimelineIO |
| `remotion-studio` | Pré-visualizar um vídeo |
| `remotion-saas` | Construir um app com Remotion |
| `remotion-docs` | Pesquisar a documentação do Remotion |
| `remotion-license` | Informações de licença do Remotion |
| `remotion-upgrade` | Atualizar o Remotion e pacotes relacionados |

`find-skills` fica em `.agents/skills/` (com atalho em `.claude/skills/`); as skills do Remotion ficam em `.claude/skills/`.

Instaladas com:
- `npx -y skills add vercel-labs/skills --skill find-skills -y`
- `npx -y skills add remotion-dev/skills --skill '*' -a claude-code -y`

`skills-lock.json` registra a origem e o commit de cada skill.
