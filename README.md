# Deck Game

Estou desenvolvendo um RPG de cartas colecionáveis para celular na horizontal, com apresentação HD-2D e batalhas por turnos. O nome ainda é provisório; `d3ck-g4me` é o nome do repositório.

A ideia central é simples: montar um deck não é só escolher as cartas mais fortes. A ordem em que elas são jogadas muda o resultado da batalha.

Cada run usa um personagem e avança por um mapa ramificado com batalhas, baús, eventos, salas secretas e mini-boss. Entre runs ficam moedas, coleção e upgrades permanentes. Personagens e cartas têm raridade e podem vir em pacotes, mas colecionar serve para abrir builds novas, não para comprar vitória.

## Estado atual

- **Documentação:** docs v1.0.1.
- **Jogo:** Fase 0, um protótipo de batalha jogável em HTML/ZIP, ainda sem arte final e sem release.
- **Este repositório:** por enquanto guarda a documentação. O código do protótipo ainda não está aqui.

A Fase 0 prova o básico: turno, energia, mão, descarte, intenção inimiga visível e compatibilidade entre personagem e cartas. Os sistemas abaixo já estão definidos no papel e entram nas próximas versões do protótipo depois de fecharmos os números e os primeiros personagens.

## Como o combate funciona

- **Sequência e Infusão:** a carta anterior pode infundir a próxima. Uma Bola de Fogo azul seguida de uma Rajada de Flechas verde vira flechas flamejantes. Água seguida de Choque, mesmo sendo as duas azuis, também combina porque o elemento importa.
- **Eco:** descartar não é só perder a carta. Cartas com Eco fazem alguma coisa quando são descartadas, exauridas ou embaralhadas de volta no deck.
- **Interrupção:** o inimigo anuncia a intenção dele. Dá para defender, matar antes, atrasar a ação, desviar, copiar ou quebrar o que ele ia fazer.
- **Quatro cores:** Vermelho é força física e risco; Azul é magia e controle; Verde mistura natureza, veneno, invocação e habilidades; Amarelo é defesa, cura e proteção.
- **Cor, tipo e família são coisas diferentes:** a cor diz de onde vem o poder, o tipo diz como a carta é executada — Ataque, Magia, Habilidade, Defesa ou Poder — e a família diz quem usa bem aquilo, como Lâmina, Arco, Cajado, Punho, Frasco ou Sombra.

## Personagens, energia e passivas

Cada personagem tem energia máxima e recuperação por turno próprias. Um Cavaleiro pode jogar poucas cartas fortes todo turno, enquanto um Mago guarda energia por alguns turnos para soltar uma magia cara. Gastar agora ou guardar para montar o combo faz parte da decisão.

Todo personagem tem duas passivas: uma forte e uma menor. Personagens e passivas começam bloqueados e são desbloqueados jogando, uma passiva de cada vez. A passiva precisa mudar o jeito de jogar, não ser só um bônus escondido de dano.

## Documentação

Comece pelo [contexto](context.md) e pelo [índice](docs/indice.md). Os documentos principais são:

- [Visão e pilares](docs/design/visao-e-pilares.md) — o que o jogo é, o que ele não é e o escopo que estou mirando.
- [Combate](docs/sistemas/combate.md) — turnos, mão, Eco, Interrupção, intenção inimiga e casos-limite.
- [Cores e combos](docs/sistemas/cores-e-combos.md) — as quatro cores, Infusão, Intensidade, elementos e limite de empilhamento.
- [Energia e passivas](docs/sistemas/energia-e-passivas.md) — ritmo de energia por personagem e desbloqueio das passivas.
- [Personagens](docs/personagens/personagens.md) — arquétipos, afinidades e exemplos de passivas.
- [Cartas e deck](docs/cartas/cartas-e-deck.md) — anatomia da carta, raridade, montagem de deck e orçamento de poder.
- [Run, meta e progressão](docs/run/run-meta-progressao.md) — mapa ramificado, recompensas, coleção, pacotes e upgrades.
- [Identidade visual](docs/arte/identidade-visual.md) — direção HD-2D e leitura em tela horizontal.
- [Técnica e fases](docs/tecnica/tecnica-e-fases.md) — rota web primeiro, arquitetura e ordem de produção.
- [Roadmap](docs/producao/roadmap.md) — progresso da documentação, sem inflar porcentagem.
- [Decisões em aberto](docs/producao/decisoes-em-aberto.md) — o que ainda falta fechar.
- [Balanceamento](docs/producao/balanceamento.md) — orçamentos, simulação e métricas.
- [Versionamento](docs/producao/versionamento.md) — versão da documentação separada da versão do jogo.
- [Changelog](CHANGELOG.md) — histórico das versões da documentação.
- [Orientações do repositório](AGENTS.md) — como trabalho neste repo e mantenho os documentos em sincronia.

Os documentos marcam o que já foi decidido, o que ainda é proposta e o que está em aberto. Nome final, identidade visual detalhada, catálogo de cartas, economia e números finos ainda não estão fechados.

Para ler no Obsidian, abra esta pasta como cofre e comece pelo [índice](docs/indice.md). Os links relativos funcionam tanto no Obsidian quanto no GitHub.

## Versionamento

Uso SemVer separado para documentação e jogo. A documentação está em **docs v1.0.1**; o jogo continua na **Fase 0**, sem release. Detalhes em [versionamento](docs/producao/versionamento.md).

## Próximos passos

1. Fechar Cavaleiro, Mago e Arqueiro com vida, energia, afinidades e passivas.
2. Fechar os números base de dano, defesa, custo e Infusão.
3. Prototipar sequência/Infusão, Eco e Interrupção na batalha.
4. Simular e balancear antes de considerar qualquer sistema pronto.
5. Testar uma fatia visual HD-2D antes de produzir arte em volume.
