# d3ck-g4me

**Versão da documentação: docs v1.0.0 (2026-12-12) — concepção com protótipo de batalha jogável.**
**Versão do jogo: Fase 0 (protótipo), sem release.** Veja o [versionamento](docs/producao/versionamento.md).

`d3ck-g4me` é o nome do repositório. O nome de trabalho do jogo continua **Deck Game**, ainda provisório.

Deck Game é um RPG de cartas colecionáveis para celular na horizontal, com apresentação HD-2D, personagens desbloqueáveis, decks montados por afinidade e runs em mapa ramificado. Cada run escolhe um personagem, atravessa nós de batalha, baú, evento, sala secreta e mini-boss, e tenta chegar o mais longe possível. Moedas e upgrades permanentes ficam fora das runs.

O coração do combate é a sequência: a ordem das cartas importa. Quatro cores definem a natureza do poder — Vermelho, Azul, Verde e Amarelo — e combinações de cor, elemento e cartas específicas infundem a próxima jogada. Descartar também pode ser jogar, e a intenção anunciada do inimigo pode ser interrompida, atrasada ou virada contra ele.

## Estado real

- **Fase 0 jogável:** protótipo de batalha em HTML único/ZIP baixável, sem arte final. Isaac jogou em 2026-12-12, achou divertido e com boa proposta.
- **Verificação da Fase 0:** 30/30 testes e build conferidos na entrega; tela não verificada em navegador real pela equipe de construção. O teste de leitura e toque foi o jogo nas mãos do Isaac.
- **Este repositório começa só com documentação.** O código do protótipo não entra neste primeiro commit versionado.
- **Regra de trabalho:** decidir junto antes de implementar. Proposta, explicação e recomendação vêm primeiro; código, arte e mudança de regra só depois do ok explícito do Isaac na rodada.

## O que orienta o design

- **Sequência é estratégia.** Cor, elemento e carta anterior mudam o valor da próxima carta. [Cores e combos](docs/sistemas/cores-e-combos.md)
- **Personagem é ritmo.** Energia máxima, recuperação por turno, vida, afinidades e duas passivas desbloqueáveis definem como cada personagem joga. [Personagens](docs/personagens/personagens.md)
- **Descarte ativo.** Cartas com Eco produzem efeito ao serem descartadas, exauridas ou recicladas. [Combate](docs/sistemas/combate.md)
- **Intenção inimiga é informação jogável.** O inimigo anuncia o que vai fazer; o jogador pode defender, matar antes, atrasar, desviar, copiar ou quebrar a ação. [Combate](docs/sistemas/combate.md)
- **Colecionar abre builds, não compra vitória.** Personagens, cartas, raridade e pacotes existem para variar decks. Poder comprado com dinheiro real não é direção aprovada. [Run, meta e progressão](docs/run/run-meta-progressao.md)
- **Identidade própria.** HD-2D bonito e simples de produzir, sem cara de IA genérica. A direção visual detalhada anterior continua proposta, não aprovação. [Identidade visual](docs/arte/identidade-visual.md)

## Como ler esta documentação

Cada documento separa três estados:

- **Aprovado:** Isaac decidiu ou deu como conceito-base.
- **Proposta:** hipótese de trabalho, número de partida ou conteúdo ainda sem aprovação.
- **Em aberto:** decisão nomeada que só Isaac fecha.

Hipótese antiga não vira fato por estar escrita. Quando uma decisão nova conflita com uma proposta anterior, vale a decisão nova e o texto antigo deve ser corrigido na mesma rodada.

## Documentação

| Documento | O que você encontra |
| --- | --- |
| [Contexto](context.md) | Conceito, ciclo principal e decisões que orientam o projeto. |
| [Índice](docs/indice.md) | Mapa completo da documentação. |
| [Visão e pilares](docs/design/visao-e-pilares.md) | Fantasia do jogador, pilares, anti-pilares e escopo. |
| [Combate](docs/sistemas/combate.md) | Turnos, mão, Eco, Interrupção, intenção, fórmulas e casos-limite. |
| [Cores e combos](docs/sistemas/cores-e-combos.md) | As quatro cores, Infusão, Intensidade, elementos e teto anti-empilhamento. |
| [Energia e passivas](docs/sistemas/energia-e-passivas.md) | Energia máxima/recuperação, passivas e desbloqueio uma de cada vez. |
| [Personagens](docs/personagens/personagens.md) | Arquétipos, afinidades, ritmos e exemplos de passivas. |
| [Cartas e deck](docs/cartas/cartas-e-deck.md) | Anatomia da carta, raridade, montagem e orçamento de poder. |
| [Run, meta e progressão](docs/run/run-meta-progressao.md) | Mapa ramificado, recompensas, coleção, pacotes e upgrades. |
| [Identidade visual](docs/arte/identidade-visual.md) | HD-2D, leitura no celular e o que ainda é proposta. |
| [Técnica e fases](docs/tecnica/tecnica-e-fases.md) | Rota web primeiro, arquitetura e fases de produção. |
| [Roadmap](docs/producao/roadmap.md) | Progresso honesto por pilar, sem inflar porcentagem. |
| [Decisões em aberto](docs/producao/decisoes-em-aberto.md) | O que falta Isaac fechar e onde cada decisão vai morar. |
| [Balanceamento](docs/producao/balanceamento.md) | Orçamentos, simulação, métricas e modos de falha. |
| [Versionamento](docs/producao/versionamento.md) | SemVer de docs separado da versão do jogo. |
| [Changelog](CHANGELOG.md) | Histórico desde o primeiro commit versionado. |
| [Orientações do repositório](AGENTS.md) | Como registrar decisões e manter os documentos em sincronia. |

### Abrir no Obsidian

Clone ou baixe o repositório. No Obsidian, escolha **Abrir pasta como cofre** e selecione a pasta que contém este README. Comece pelo [índice](docs/indice.md). Os links relativos também funcionam no GitHub.

**Atualização docs v1.0.0 (2026-12-12).** Primeira documentação versionada no repositório, no molde de organização do Jurtl3: README honesto, contexto, índice, sistemas, personagens, cartas, run/meta, arte, técnica, roadmap, decisões, balanceamento, versionamento e changelog. Consolida o conceito original, as decisões C2–C5, o estado real da Fase 0 e as decisões novas de mecânicas: sequência/Ressonância/Infusão, Eco, Interrupção, quatro cores, separação cor/tipo/família, combos por cor e elemento, energia máxima + recuperação e duas passivas desbloqueáveis uma de cada vez. Tema musical nas mecânicas foi rejeitado; nomes, tema visual detalhado, catálogo, economia e números finos continuam proposta ou em aberto.
