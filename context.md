# Contexto do Deck Game

Este documento reúne a proposta e as decisões que orientam o projeto. As regras detalhadas ficam no [índice](docs/indice.md).

## Conceito

| Campo | Estado atual |
| --- | --- |
| Nome do repositório | `d3ck-g4me` |
| Nome de trabalho do jogo | Deck Game, provisório |
| Ideia em uma frase | Um RPG de cartas colecionáveis em que a ordem das cartas, a cor do poder e o ritmo de energia do personagem transformam cada turno numa combinação montada pelo jogador. |
| Papel do jogador | Escolher um personagem, montar ou adaptar o deck durante a run, ler intenções inimigas e decidir quando gastar, guardar, descartar ou interromper. |
| Objetivo da run | Avançar pelo mapa ramificado o mais longe possível, vencendo batalhas e escolhendo riscos, recompensas e rotas. |
| Plataforma | Celular na horizontal como alvo de uso; web primeiro como rota de construção aprovada. |
| Apresentação | HD-2D bonito e simples de produzir, animações fluidas e identidade própria sem cara de IA genérica. Direção visual detalhada ainda é proposta. |

## Decisões aprovadas

- **C2 — Batalha por turnos:** comprar cartas, jogar pagando energia, descartar o restante e enfrentar inimigos com intenção visível.
- **C3 — Um personagem por run:** sem equipe no recorte atual.
- **C4 — Compatibilidade híbrida:** afinidade forte melhora, normal mantém, fraca enfraquece e proibida não entra no deck. O custo da carta não muda por afinidade.
- **C5 — Web primeiro:** TypeScript, PixiJS e Vite como rota aprovada para o protótipo e a primeira construção; empacotar depois.
- **Três mecânicas centrais:** sequência importa, Eco/descarte ativo e Interrupção da intenção inimiga.
- **Quatro cores:** Vermelho/Fúria, Azul/Mana, Verde/Adaptação e Amarelo/Luz.
- **Taxonomia da carta:** cor é a natureza do poder; tipo é a execução; família é a arma ou classe.
- **Combos em camadas:** cor, elemento/estado e pares nomeados raros podem combinar, inclusive na mesma cor.
- **Energia por personagem:** energia máxima e recuperação por turno variam; cartas custam energia.
- **Passivas:** dois slots por personagem, uma forte e uma menor; personagens e passivas começam bloqueados e desbloqueiam jogando, uma passiva de cada vez.
- **Processo:** decidir junto antes de implementar.

## Ciclo de jogo

**Aprovado como conceito:** desbloquear e colecionar personagens/cartas, escolher um personagem, entrar numa run de mapa ramificado, lutar por turnos, ganhar recompensas e moedas, comprar upgrades permanentes fora da run e voltar com mais opções de build.

**Proposta de fluxo fino:** seleção de personagem, deck inicial ou deck de coleção, mapa do ato, batalha, recompensa, evento/baú/descanso/loja, mini-boss, fim de run e meta-progressão. Quantidade de atos, nós, telas e economia ainda não são cânone.

## Estado da Fase 0

A Fase 0 é um protótipo de batalha isolada, feio de propósito e sem arte final. Ela prova turnos, energia, mão, descarte, reembaralhamento, intenção visível, afinidade híbrida, vitória, derrota e reinício em tela horizontal.

Isaac jogou a Fase 0 em 2026-12-12 e aprovou a proposta como divertida. Isso não aprova automaticamente números, nomes, tema visual, catálogo ou economia da documentação anterior.

## O que continua proposta

- Nomes e identidade final dos personagens.
- Tema/mundo e direção visual detalhada.
- Catálogo completo de cartas, inimigos, eventos e telas.
- Economia de moedas, pacotes, fragmentos e upgrades.
- Números finos de energia, vida, dano, raridade e recompensa.
- Ordem exata de desbloqueio das passivas, além de ser uma de cada vez.

A lista completa fica em [Decisões em aberto](docs/producao/decisoes-em-aberto.md).
