# Cores e combos

## As quatro cores

**Aprovado:** cartas têm uma cor principal que define a natureza do poder.

| Cor | Nome de trabalho | Natureza | Tendências |
| --- | --- | --- | --- |
| Vermelho | Fúria | Corpo, força física e risco | Dano físico, sangramento, sacrifício de HP, dano crescente, aparar e revidar |
| Azul | Mana | Magia, conhecimento e controle | Dano mágico, gelo, raio, fogo arcano, compra, manipulação de deck e Interrupção |
| Verde | Adaptação | Natureza, corpo vivo e habilidade | Veneno, invocação, evasão, armadilha, marca, crescimento e alteração de regras do personagem/campo |
| Amarelo | Luz | Proteção, ordem e restauração | Defesa, escudo, cura, bênção, buff, contra-ataque e dano sagrado |

Cor é tendência forte, não prisão. Vermelho pode defender aparando; Azul pode defender com barreira; Verde pode atacar com veneno; Amarelo pode atacar com punição sagrada. Se uma cor só fizer uma função, todo deck daquela cor fica igual.

## Cor, tipo e família

**Aprovado:** são três eixos separados.

- **Cor:** de onde vem o poder. Governa Ressonância, Infusão e Intensidade.
- **Tipo:** como a carta é executada. Ataque, Magia, Habilidade/Técnica, Defesa ou Poder.
- **Família:** ferramenta ou classe. Lâmina, Arco, Cajado, Punho, Frasco, Sombra e outras que forem aprovadas.

Exemplos:

- Bola de Fogo: Azul + Magia + Cajado.
- Rajada de Flechas: Verde + Habilidade/Técnica + Arco.
- Evasão por agilidade: Verde + Habilidade/Técnica.
- Evasão por teleporte: Azul + Magia.
- Trava Vital por ponto do corpo: Verde + Habilidade/Técnica.
- Trava Vital por maldição: Azul + Magia.
- Proteção divina: Amarelo + Magia ou Defesa, conforme o efeito principal.

Magia pode ser silenciada ou interrompida quando a regra disser. Habilidade/Técnica é ação corporal, tática ou preparada e não sofre silêncio. Essa diferença precisa aparecer em cartas e inimigos para não virar só nome bonito.

## Ressonância

**Aprovado:** a sequência importa. Ressonância é o nome de trabalho para o sistema que lê a ordem das cartas jogadas no turno.

### Infusão

Quando uma carta de uma cor é jogada, ela deixa uma essência ativa. A próxima carta de outra cor pode consumir essa essência e ganhar efeito combinado.

Exemplo dado por Isaac: **Bola de Fogo azul → Rajada de Flechas verde** produz flechas flamejantes, com mais dano e possíveis efeitos adicionais balanceados.

A ordem importa:

- Azul → Verde: magia infunde técnica ou invocação.
- Verde → Azul: natureza, marca ou veneno prepara a magia.
- Azul → Vermelho: magia infunde golpe físico.
- Vermelho → Azul: impacto físico abre caminho para a magia.
- Vermelho → Amarelo: ataque vira postura, escudo ou contra-ataque.
- Amarelo → Vermelho: defesa, cura ou escudo vira golpe.
- Verde → Amarelo: regeneração, limpeza e proteção que cresce.
- Amarelo → Verde: bênção em invocação, evasão protegida ou armadilha sagrada.

### Intensidade

Repetir a mesma cor aumenta a Intensidade daquela cor no turno ou na batalha, conforme a regra fina que for fechada. Deck mono-cor ganha consistência e força bruta, mas perde variedade de Infusão.

Exemplo: Vermelho → Vermelho → Vermelho pode aumentar dano físico ou sangramento. Azul → Azul pode carregar a próxima magia. A Intensidade precisa de teto e decaimento para não virar bola de neve sem decisão.

### Três e quatro cores

**Proposta:** jogar três cores diferentes no turno ativa Ressonância do personagem; jogar as quatro ativa Ascensão, efeito maior e difícil. Isso premia deck arco-íris sem obrigar todo deck a ser arco-íris.

## Combo de elemento e estado

**Aprovado:** combinação também depende das cartas e dos elementos em si, inclusive na mesma cor. Nem toda combinação gera carta nova; muitas só aumentam dano, aplicam estado ou mudam o efeito da carta seguinte.

Exemplo dado por Isaac: **Água azul → Choque azul** causa mais dano porque o alvo molhado conduz eletricidade.

Camada proposta de estados exploráveis:

| Preparação | Exploração | Efeito de proposta |
| --- | --- | --- |
| Molhado | Choque | Dano elétrico extra ou salto para outro alvo |
| Congelado | Impacto físico | Quebra o gelo e causa dano extra |
| Veneno | Fogo | Combustão: explode parte do veneno |
| Sangramento | Caçada/marca | Dano extra, compra ou execução |
| Óleo | Fogo | Queimadura maior ou espalhada |
| Escudo alto | Golpe pesado | Parte do escudo vira dano |
| Luz | Sombra | Cegueira, marca ou dano de contraste |
| Marca | Tiro/técnica precisa | Dano extra por golpe ou reembolso pequeno |

Cada estado precisa de ícone, duração, empilhamento e forma de remoção. Combo que o jogador não consegue prever pela carta e pelo estado visível é injusto.

## Combo nomeado

**Aprovado como camada rara:** alguns pares específicos podem ter nome e efeito próprio, como Bola de Fogo + Rajada de Flechas = Flechas Flamejantes.

Combo nomeado é tempero. Se cada par de cartas tiver receita própria, ninguém aprende, o deck vira lista decorada e o balanceamento explode. A regra principal deve ser cor + elemento/estado; o nomeado entra em cartas raras, lendárias ou sinergias de personagem.

## Teto anti-empilhamento

**Proposta obrigatória de balanceamento:** uma carta não soma todos os bônus sem limite.

Orçamento inicial para simulação:

```text
bonus_combo = min(teto_do_turno,
                  bonus_infusao + bonus_intensidade + bonus_elemento)

valor_equivalente_do_bonus <= 0,5 * valor_de_uma_carta_barata
```

Em linguagem de jogo: combo comum vale cerca de meia carta barata — por exemplo +2 ou +3 de dano, um status pequeno, 3 de escudo ou compra condicional. Combo difícil, caro ou de Ascensão pode valer mais, mas precisa pagar em energia, preparação, risco ou raridade.

Se Infusão, Intensidade, elemento, Eco e passiva dispararem juntos, o motor aplica o teto e transforma excedente em utilidade menor ou descarta o excedente de forma visível. Nada de dano invisível fora da conta.

## Builds que o sistema deve permitir

- **Mono-cor:** consistência e Intensidade.
- **Duo-cor:** duas cores que se infundem bem, como Vermelho/Amarelo ou Azul/Verde.
- **Arco-íris:** quatro cores buscando Ressonância/Ascensão, poderoso e inconsistente.
- **Splash:** deck focado com uma ou duas cartas de outra cor para Interrupção, Eco ou reação específica.
- **Elemental:** deck montado por estados, como Molhado→Choque ou Veneno→Fogo, mesmo dentro da mesma cor.

## Critérios de aceitação

- A carta seguinte mostra prévia do bônus de Infusão/elemento antes de ser jogada.
- Combo da mesma cor e combo de cores diferentes usam a mesma linguagem visual de essência/estado.
- Nenhuma carta comum exige receita nomeada específica para funcionar.
- Simulação mede frequência de Infusão, Intensidade, combo elemental e Ascensão por arquétipo de deck.
- Deck mono, duo, arco-íris, splash e elemental têm vitórias e derrotas explicáveis em simulação; nenhum arquétipo domina todos os encontros.

## Modos de falha

- **Receita demais:** jogador decora tabela em vez de ler a mão.
- **Bônus invisível:** combo acontece sem prévia e parece sorte.
- **Empilhamento infinito:** carta barata vira finisher todo turno.
- **Cor-prisão:** Vermelho só ataca, Amarelo só defende e a montagem fica óbvia.
- **Elemento sem estado:** Água→Choque funciona uma vez, mas o jogo não mostra Molhado nem duração.
