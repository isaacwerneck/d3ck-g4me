# Deck Game

Deck Game é um RPG de cartas colecionáveis para celular na horizontal, com apresentação HD-2D e batalhas por turnos. O nome do jogo é provisório; `d3ck-g4me` é o nome do repositório.

Cada run utiliza um personagem e avança por um mapa ramificado com batalhas, baús, eventos, salas secretas e mini-boss. Moedas, coleção e upgrades permanentes persistem entre runs. Personagens e cartas possuem raridade e podem ser obtidos em pacotes. A coleção amplia as builds disponíveis e não substitui a montagem do deck nem a tomada de decisão em batalha.

## Estado do projeto

- **Documentação:** docs v1.0.2, mantida neste repositório.
- **Jogo:** Fase 0, protótipo de batalha jogável em HTML/ZIP, sem arte final e sem release.
- **Código:** o código do protótipo ainda não está neste repositório.
- **Conteúdo deste repositório:** documentação em Markdown. A leitura não exige instalação de dependências.

A Fase 0 cobre o núcleo inicial de batalha: turnos, energia, mão, descarte, intenção inimiga visível e compatibilidade entre personagem e cartas. Os sistemas descritos abaixo estão documentados e dependem do fechamento de números e dos primeiros personagens para entrar nas próximas versões do protótipo.

## Funcionalidades e sistemas

- **Sequência e Infusão:** a carta anterior pode infundir a próxima. Bola de Fogo azul seguida de Rajada de Flechas verde produz flechas flamejantes. Água seguida de Choque também combina, mesmo com as duas cartas azuis, porque o elemento faz parte da interação.
- **Eco:** cartas com Eco produzem efeito ao serem descartadas, exauridas ou embaralhadas de volta no deck.
- **Interrupção:** a intenção inimiga é anunciada antes da ação. As respostas possíveis incluem defender, eliminar o inimigo antes da ação, atrasar, desviar, copiar ou cancelar a intenção.
- **Quatro cores:** Vermelho representa força física e risco; Azul, magia e controle; Verde, natureza, veneno, invocação e habilidades; Amarelo, defesa, cura e proteção.
- **Cor, tipo e família:** a cor define a natureza do poder; o tipo define a execução da carta — Ataque, Magia, Habilidade, Defesa ou Poder; a família define a afinidade de uso, como Lâmina, Arco, Cajado, Punho, Frasco ou Sombra.
- **Energia por personagem:** cada personagem possui energia máxima e recuperação por turno próprias. Cartas custam energia, e a escolha entre gastar no turno atual ou guardar para um combo faz parte do sistema.
- **Passivas:** cada personagem possui duas passivas, uma forte e uma menor. Personagens e passivas começam bloqueados e são desbloqueados durante o jogo, uma passiva de cada vez.
- **Coleção e progressão:** cartas, personagens, pacotes, moedas e upgrades permanentes formam a progressão entre runs.

## Stack e dependências

A rota de desenvolvimento é web primeiro, com empacotamento posterior para celular.

| Parte | Tecnologia | Uso |
| --- | --- | --- |
| Linguagem | TypeScript | Código do protótipo e regras do jogo |
| Renderização | PixiJS | Apresentação 2D da batalha |
| Build e desenvolvimento | Vite | Servidor local e geração do build web |
| Testes | Vitest | Testes automatizados das regras e da simulação |
| Documentação | Markdown | Especificação, decisões, roadmap e changelog |

O protótipo da Fase 0 usa TypeScript, PixiJS e Vite, com testes em Vitest. Este repositório contém apenas a documentação em Markdown; nenhuma dependência precisa ser instalada para leitura.

## Estrutura do repositório

```text
.
├── README.md
├── CHANGELOG.md
├── context.md
├── AGENTS.md
└── docs/
    ├── indice.md
    ├── arte/
    ├── cartas/
    ├── design/
    ├── personagens/
    ├── producao/
    ├── run/
    ├── sistemas/
    └── tecnica/
```

## Documentação

- [Contexto](context.md) — conceito, ciclo principal e decisões estruturais.
- [Índice](docs/indice.md) — mapa completo da documentação.
- [Visão e pilares](docs/design/visao-e-pilares.md) — definição do jogo, limites de escopo e pilares de design.
- [Combate](docs/sistemas/combate.md) — turnos, mão, Eco, Interrupção, intenção inimiga e casos-limite.
- [Cores e combos](docs/sistemas/cores-e-combos.md) — quatro cores, Infusão, Intensidade, elementos e limite de empilhamento.
- [Energia e passivas](docs/sistemas/energia-e-passivas.md) — energia máxima, recuperação por turno e desbloqueio de passivas.
- [Personagens](docs/personagens/personagens.md) — arquétipos, afinidades e exemplos de passivas.
- [Cartas e deck](docs/cartas/cartas-e-deck.md) — anatomia da carta, raridade, montagem de deck e orçamento de poder.
- [Run, meta e progressão](docs/run/run-meta-progressao.md) — mapa ramificado, recompensas, coleção, pacotes e upgrades.
- [Identidade visual](docs/arte/identidade-visual.md) — direção HD-2D e leitura em tela horizontal.
- [Técnica e fases](docs/tecnica/tecnica-e-fases.md) — rota web primeiro, arquitetura e ordem de produção.
- [Roadmap](docs/producao/roadmap.md) — progresso da documentação por critério.
- [Decisões em aberto](docs/producao/decisoes-em-aberto.md) — decisões pendentes e documentos responsáveis.
- [Balanceamento](docs/producao/balanceamento.md) — orçamentos, simulação e métricas.
- [Versionamento](docs/producao/versionamento.md) — regras de versão da documentação e do jogo.
- [Changelog](CHANGELOG.md) — histórico das versões da documentação.
- [Orientações do repositório](AGENTS.md) — processo de decisão, documentação e versionamento.

Os documentos distinguem decisões aprovadas, propostas e decisões em aberto. Nome final, identidade visual detalhada, catálogo de cartas, economia e números finos permanecem em definição.

## Como ler

A documentação pode ser lida diretamente no GitHub pelos links relativos. Para leitura no Obsidian, a pasta do repositório deve ser aberta como cofre, com início pelo [índice](docs/indice.md).

## Versionamento

A documentação e o jogo usam versões separadas:

- **Documentação:** SemVer no formato `docs vMAJOR.MINOR.PATCH`. A versão atual é **docs v1.0.2**.
- **Jogo:** estágio de desenvolvimento. O estágio atual é **Fase 0**, sem release.

As regras completas estão em [versionamento](docs/producao/versionamento.md).

## Roadmap e próximos passos

1. Definir Cavaleiro, Mago e Arqueiro com vida, energia, afinidades e passivas.
2. Definir os números base de dano, defesa, custo e Infusão.
3. Prototipar sequência/Infusão, Eco e Interrupção na batalha.
4. Simular e balancear os sistemas antes da validação de cada versão.
5. Testar uma fatia visual HD-2D antes da produção de arte em volume.

O progresso detalhado está em [roadmap](docs/producao/roadmap.md).
