# Decisões em aberto

Esta pauta separa o que Isaac já aprovou, o que é proposta de trabalho e o que só Isaac fecha. Número fino mora no documento do sistema; aqui fica a decisão, o impacto e onde ela vai morar quando fechar.

## Aprovado — não contradizer

1. Nome de trabalho Deck Game; repositório `d3ck-g4me`.
2. RPG de cartas colecionáveis, HD-2D, celular horizontal, identidade própria sem cara de IA genérica.
3. Personagens e cartas com raridade e pacotes; tipos/afinidades gerando builds.
4. Run em mapa ramificado com batalha, baú, evento, sala secreta e mini-boss; objetivo de chegar o mais longe possível.
5. Moedas das runs compram upgrades permanentes fora das runs.
6. C2: batalha por turnos com intenção visível.
7. C3: um personagem por run.
8. C4: compatibilidade híbrida; custo não muda por afinidade.
9. C5: web primeiro com TypeScript, PixiJS e Vite.
10. Três mecânicas centrais: sequência importa, Eco/descarte ativo e Interrupção da intenção.
11. Tema musical nas mecânicas rejeitado; identidade é RPG clássico de cartas.
12. Quatro cores: Vermelho/Fúria, Azul/Mana, Verde/Adaptação e Amarelo/Luz.
13. Cor é natureza, tipo é execução e família é arma/classe.
14. Combos por cor, elemento/estado e pares nomeados raros, inclusive mesma cor e sem gerar carta nova necessariamente.
15. Energia máxima e recuperação por turno diferentes por personagem; cartas custam energia.
16. Dois slots de passiva por personagem, uma forte e uma menor; personagens e passivas começam bloqueados e desbloqueiam jogando, uma passiva de cada vez.
17. Processo: decidir junto antes de implementar; só implementar após ok explícito do Isaac na rodada.
18. Fase 0 jogada por Isaac e aprovada como divertida/boa proposta.

## Proposta — hipótese de trabalho

- Nomes e fichas de personagens herdados da documentação anterior.
- Tema visual detalhado anterior, incluindo beco/arcade/catedral e cartaz emo.
- Catálogo anterior de cartas, inimigos, eventos, telas e atos.
- Economia anterior de moedas, fichas, fragmentos, pacotes e upgrades.
- Números de energia por personagem discutidos como exemplo.
- Textos de passiva discutidos como exemplo.
- Mão de 5, limite 10, orçamento de carta e faixas de dano como ponto de simulação.
- Fases de produção depois da Fase 0.

## Em aberto — só Isaac fecha

| Decisão | Opções ou pergunta | Impacto | Onde vai morar |
| --- | --- | --- | --- |
| Nome final do jogo | Manter Deck Game, fechar com tema ou derivar do mundo/personagem | Identidade, arte, página e pacote futuro | [Visão e pilares](../design/visao-e-pilares.md) |
| Tema/mundo | RPG clássico em que mundo, tom e cenários | Nomes, inimigos, eventos, arte e áudio | [Identidade visual](../arte/identidade-visual.md) |
| Personagens iniciais | Quais arquétipos entram primeiro e com que nomes/identidade | Deck inicial, passivas, arte e tutorial implícito | [Personagens](../personagens/personagens.md) |
| Ordem de desbloqueio das passivas | Menor primeiro e forte por maestria é recomendação; ordem fina não fechada | Progressão, dificuldade inicial e desejo de continuar | [Energia e passivas](../sistemas/energia-e-passivas.md) |
| Raridade de personagem | Cosmética, passiva lateral ou poder | Coleção, pacote e justiça entre personagens | [Personagens](../personagens/personagens.md) |
| Catálogo inicial | Quantas cartas, quais famílias/cores e que combos ensinar primeiro | Balanceamento, deck builder e recompensas | [Cartas e deck](../cartas/cartas-e-deck.md) |
| Montagem de deck | Deck de coleção, deck inicial com trocas ou híbrido | Coleção, pacote e identidade do personagem | [Cartas e deck](../cartas/cartas-e-deck.md) |
| Economia e pacotes | Moedas, preço, garantia, duplicata, forja e caminho determinístico | Progressão, grind e confiança | [Run, meta e progressão](../run/run-meta-progressao.md) |
| Tamanho da run | Atos, nós, duração e modo infinito | Conteúdo, dificuldade e sessão | [Run, meta e progressão](../run/run-meta-progressao.md) |
| Arte produzida por quem/como | Isaac desenha, IA com curadoria, mistura ou terceiro | Custo, identidade e velocidade | [Identidade visual](../arte/identidade-visual.md) |
| Áudio e apresentação | Música, barulhinhos e papel de ritmo sem punir input | Identidade e acessibilidade | [Identidade visual](../arte/identidade-visual.md) |
| Monetização futura | Grátis, compra única, cosmético ou outra direção aprovada | Economia e confiança | [Run, meta e progressão](../run/run-meta-progressao.md) |
| Dificuldade e modos | Dificuldade única, ascensão, modo assistido ou infinito | Balanceamento e vida longa | [Balanceamento](balanceamento.md) |
| Próxima implementação | Escopo exato da rodada seguinte | Código, arte e teste | [Técnica e fases](../tecnica/tecnica-e-fases.md) |

## Regra de fechamento

Decisão fechada sai da tabela, entra no documento do sistema como Aprovado, atualiza README/contexto quando mudar a leitura geral e entra no CHANGELOG da versão correspondente. Proposta rejeitada também é registrada quando evitar retrabalho, como aconteceu com tema musical nas mecânicas.
