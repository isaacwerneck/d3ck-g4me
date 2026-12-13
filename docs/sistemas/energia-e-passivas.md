# Energia e passivas

## Energia por personagem

**Aprovado:** cada personagem tem energia máxima e recuperação por turno próprias. Cartas custam energia. Guardar ou gastar é decisão central.

Energia não volta automaticamente ao máximo todo turno. No início do turno do jogador, ela recupera o valor do personagem até o teto:

```text
energia_no_inicio = min(energia_maxima,
                        energia_restante_do_turno_anterior + recuperacao)
```

Exemplo conferido: personagem com máximo 6 e recuperação 2 termina um turno com 1 de energia. No próximo turno começa com 3. Se guardar de novo sem gastar, sobe para 5, depois 6. Ele pode explodir num turno caro, mas paga com turnos de preparação.

### Exemplos discutidos — Proposta, não cânone final

| Personagem | Máximo/recuperação | Ritmo pretendido |
| --- | ---: | --- |
| Cavaleiro | 3/3 | Constante; todo turno executa o plano |
| Mago | 6/2 | Explosivo; guarda e solta magia cara infundida |
| Arqueiro | 4/3 | Flexível; combo de duas cartas com frequência |
| Ladrão | 4/4 | Muitas cartas baratas e decisões pequenas |
| Monge | 5/2 | Preparação e combo longo |
| Clérigo | 5/3 | Sustentação de defesa/cura com reserva |

Esses números só fazem sentido junto de vida, afinidade, custo médio do deck, força das cartas e passivas. Ladrão 4/4 não pode ser simplesmente melhor que Cavaleiro 3/3: cartas dele precisam ser individualmente mais fracas, vida menor, combo mais exigente ou passiva mais condicional.

## Orçamento de energia

**Proposta de medição:**

```text
energia_media_por_turno = energia_gasta_total / turnos_jogados

impacto_por_energia = impacto_convertido_total / energia_gasta_total
```

Impacto convertido soma dano, bloqueio, cura, status, compra, Interrupção e Eco usando taxas de conversão declaradas em [Balanceamento](../producao/balanceamento.md). Personagem com recuperação maior pode ter impacto por energia menor; personagem explosivo pode ter pico maior e média parecida.

Faixa de alerta para simulação: se um personagem tiver média de energia maior, vida maior, passiva mais fácil e cartas mais fortes ao mesmo tempo, ele está dominante por construção e precisa perder em algum eixo.

## Passivas

**Aprovado em estrutura:**

- Todo personagem tem **duas passivas**.
- Uma é forte e define o plano principal.
- Uma é menor e tempera o estilo sem virar o personagem inteiro.
- Personagens começam bloqueados.
- Passivas começam bloqueadas mesmo depois de desbloquear o personagem.
- Desbloqueio acontece jogando, **uma passiva de cada vez**.

**Em aberto:** ordem exata. A recomendação registrada é passiva menor primeiro, por progresso curto com o personagem, e passiva forte depois, por maestria ligada ao estilo. Isaac aprovou desbloquear uma de cada vez; a ordem fina ainda não foi fechada.

## Passiva boa muda decisão

Passiva boa não é só número escondido. Ela precisa mudar uma escolha:

- Jogar uma carta só ou várias?
- Guardar energia ou gastar agora?
- Ficar com vida baixa ou curar?
- Repetir cor ou trocar para Infusão?
- Descartar pelo Eco ou jogar a carta?
- Interromper a intenção ou matar antes?
- Marcar um alvo e insistir ou trocar de presa?

Exemplos de proposta discutidos:

| Personagem | Passiva forte de proposta | Passiva menor de proposta |
| --- | --- | --- |
| Cavaleiro | Gastar toda a energia numa carta só fortalece a carta e gera escudo | Vida baixa aumenta armadura ou primeiro ataque |
| Mago | Guardar energia gera Foco para magia infundida | Primeira magia do turno custa menos em condição específica |
| Arqueiro | Alvo marcado recebe dano extra até morrer/trocar | Primeiro Eco do turno compra ou gera evasão pequena |
| Ladrão | Eco rouba buff ou gera evasão | Terceira carta do turno tem bônus pequeno, uma vez por turno |
| Monge | Alternar cores gera recurso de combo | Repetir família gera escudo pequeno |
| Clérigo | Cura excedente vira escudo | Escudo quebrado gera cura pequena ou compra condicional |

Nenhum exemplo acima é aprovação de texto final. Eles servem para testar ritmo e orçamento.

## Desbloqueio e maestria

**Proposta:** passiva menor desbloqueia por uso básico do personagem; passiva forte desbloqueia por desafio de maestria que ensina o estilo.

Exemplos de desafio:

- Cavaleiro: vencer batalha jogando no máximo uma carta por turno ou terminar run acima de um limiar de vida.
- Mago: causar dano alto com uma única magia infundida.
- Arqueiro: derrotar inimigos marcados sem trocar de alvo.
- Ladrão: ativar Eco várias vezes numa run ou roubar buff de elite.

Desbloqueio não pode ser só grind nem refém de pacote. Pacote pode acelerar coleção de cartas; personagem e passiva precisam de caminho determinístico jogando.

## Critérios de aceitação

- Personagem sem passivas continua jogável; passiva desbloqueada muda plano, não conserta personagem quebrado.
- Simulação compara personagem com zero, uma e duas passivas desbloqueadas.
- Energia média, pico de turno, turnos mortos e vida perdida são registrados por personagem.
- Passiva forte ativa com frequência suficiente para ser identidade, mas não em todo turno sem custo.
- Desbloqueio uma de cada vez aparece na interface com progresso legível e próximo objetivo claro.

## Modos de falha

- **Energia maior = personagem melhor:** falta fraqueza compensatória.
- **Guardar energia é sempre certo:** recuperação baixa demais ou carta cara forte demais.
- **Gastar tudo é sempre certo:** máximo alto sem valor, Infusão sem preparação.
- **Passiva invisível:** bônus acontece sem o jogador entender o gatilho.
- **Maestria vira grind:** desafio repetitivo que não ensina o personagem.
