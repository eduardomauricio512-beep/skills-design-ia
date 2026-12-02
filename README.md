# Skills de design para IA — lista da comunidade

Lista comentada de **skills** (pacotes de instruções) que deixam o Claude, o Codex e outros agentes melhores em design: sites, landing pages, arte, logo e animação.

Aqui só entram **links para a fonte original**. Não guardamos cópias, para que todo mundo pegue sempre a versão mais nova, direto de quem criou.

**Legenda**
- ✅ **Em uso:** alguém do grupo instalou, usou e aprova
- 🧪 **Não testado:** parece bom pela descrição, mas ninguém do grupo testou ainda
- Licença: **MIT** e **Apache 2.0** permitem usar, copiar e adaptar, desde que você mantenha o aviso de licença

---

## Sites e landing pages

| Skill | O que faz | Status | Licença |
|---|---|---|---|
| [frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) (Anthropic) | Faz a IA agir como diretor de arte: escolhe paleta, tipografia e layout próprios do assunto, em vez do visual padrão de IA. | ✅ | Apache 2.0 |
| [better-design](https://github.com/Moddingflow/better-design) | Direção de arte e UX de sites e apps. Traz uma lista de "vícios de IA" para evitar (página com cara de template, texto explicativo sobrando, rótulos em caixa alta) e guarda o sistema visual num `DESIGN.md`. | ✅ | MIT |
| [taste-skill](https://github.com/Leonxlnx/taste-skill) | Skill "anti-slop" para sites de empresa e landing pages: paleta por ramo de negócio, texto com voz própria, foto real em vez de render e um verificador que testa a página em desktop e celular antes de entregar. É pesada (scripts e Chrome) e põe animação em toda página. Testamos uma versão anterior; a atual é a 2.5.1. | ✅ | MIT |

## Arte, post e carrossel

| Skill | O que faz | Status | Licença |
|---|---|---|---|
| [canvas-design](https://github.com/anthropics/skills/tree/main/skills/canvas-design) (Anthropic) | Arte estática em PNG ou PDF (pôster, peça, arte). Primeiro escreve um conceito visual, depois desenha a peça. | 🧪 | Apache 2.0 |
| [theme-factory](https://github.com/anthropics/skills/tree/main/skills/theme-factory) (Anthropic) | 10 temas prontos de cor e fonte, ou um tema criado na hora, aplicados em slides, documentos e páginas. Ajuda a manter todas as lâminas de um carrossel no mesmo padrão. | 🧪 | Apache 2.0 |
| [algorithmic-art](https://github.com/anthropics/skills/tree/main/skills/algorithmic-art) (Anthropic) | Arte generativa com código (p5.js): partículas, fluxos e padrões. Serve para fundo e textura. | 🧪 | Apache 2.0 |

## Logo e ilustração

| Skill | O que faz | Status | Licença |
|---|---|---|---|
| [logo-design](https://github.com/kaankiziltug/logo-design-skill) | Do briefing ao arquivo final do logo em SVG. Testa o logo em 16 px, numa cor só e invertido, e traz uma biblioteca de 1.400+ logos reais para estudo (não para copiar). | ✅ | MIT |
| [spotkit](https://github.com/Devesh-Shirsath/spotkit) | Ilustrações abstratas em SVG para funcionalidades de produto (cards, estados vazios, documentação), todas no mesmo estilo. | ✅ | MIT |

## Animação

| Skill | O que faz | Status | Licença |
|---|---|---|---|
| [reanimate](https://github.com/NiazMorshed2007/reanimate) | Clona uma animação de um site, vídeo ou GIF quadro a quadro e depois compara a cópia com o original. Precisa de Bun e do Playwright. | ✅ | MIT |

---

## Dica que vale mais que skill: carrossel em HTML

Peça para a IA montar **cada lâmina em HTML no tamanho exato** (1080×1350 no feed, 1080×1920 no stories) e exportar em PNG.
- O texto sai nítido e sem letra deformada
- Dá para corrigir uma palavra sem gerar a imagem de novo
- Cores e fontes ficam iguais em todas as lâminas

## Como instalar (Claude Code)

1. Baixe o repositório: `git clone <link do repositório>`
2. Copie a pasta da skill (a pasta que tem o `SKILL.md`) para `~/.claude/skills/`
3. Abra uma sessão nova do Claude Code. A skill entra sozinha quando o pedido combina com ela, ou você pode pedir pelo nome.

Em outras ferramentas (Codex, OpenCode, Cursor) a pasta é outra: veja o README de cada repositório.

**Antes de instalar, leia o `SKILL.md`.** Ele é o que a IA vai seguir. Se a skill tiver scripts, veja o que eles fazem antes de rodar.

---

## Como sugerir uma skill

Mande no grupo, ou abra uma issue ou um pull request, com:
1. O **link da fonte original**
2. O que ela faz, em 1 ou 2 frases
3. Se você **usou de verdade** (✅) ou só achou interessante (🧪)
4. A licença (está no repositório, arquivo `LICENSE`)

## O que não entra

- Material de **curso pago**, template comprado, fonte paga ou qualquer coisa sem licença clara
- Arquivo copiado de outro lugar: aqui é só link
- Skill que exige chave de API paga sem avisar isso na descrição
- Dados de cliente, senha ou token
