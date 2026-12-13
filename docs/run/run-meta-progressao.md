# Run, meta e progressão

## Estado das decisões

**Aprovado como conceito:** run em mapa ramificado, nós de batalha/baú/evento/sala secreta/mini-boss, objetivo de chegar o mais longe possível, moedas ganhas nas runs e upgrades permanentes fora das runs. Personagens e passivas desbloqueiam jogando, uma passiva de cada vez.

**Proposta:** quantidade de atos, tamanho do mapa, probabilidades de nó, economia, pacotes, fragmentos, loja, descanso e recompensas finas.

## Run

Uma run começa com um personagem e um deck de entrada. O jogador escolhe rotas num mapa ramificado. Cada nó revela tipo e risco antes da entrada, salvo sala secreta e evento cuja surpresa faça parte da aposta declarada.

Tipos de nó do conceito:

- **Batalha:** encontro comum com recompensa.
- **Elite:** risco maior, recompensa maior.
- **Baú:** recompensa concentrada, possivelmente com guarda ou custo.
- **Evento:** escolha com ganho, perda ou troca.
- **Sala secreta:** recompensa ou regra especial escondida, sem virar obrigação de wiki.
- **Descanso:** curar, remover carta, melhorar carta ou preparar próximo trecho.
- **Loja da run:** gastar recurso temporário em carta, remoção, cura ou item da run.
- **Mini-boss:** marco perto do fim do trecho, com recompensa relevante e desbloqueio possível.

Vida, deck alterado, estados persistentes e recursos da run atravessam batalhas. Derrota encerra a run e preserva apenas o que a meta-progressão declarar: moedas, desbloqueios, coleção e upgrades permanentes.

## Recompensa de batalha

**Proposta:** escolher uma carta entre opções compatíveis ou pular por recurso da run. Carta nova entra no deck da run imediatamente. Elite e mini-boss garantem qualidade mínima de oferta, não oferta inteira rara.

Recompensa precisa respeitar afinidade: carta proibida para o personagem não aparece como prêmio inútil. Carta fraca pode aparecer quando combo, Eco ou Interrupção justificar a escolha.

## Coleção e pacotes

**Aprovado como conceito:** cartas e personagens colecionáveis, raridade e pacotes aleatórios.

**Proposta:** coleção desbloqueia opções para deck builder e recompensas futuras; duplicata vira recurso de forja ou progresso; pacote mostra probabilidades e contador de garantia quando existir. Personagem e passiva não podem depender só de sorte: precisa existir caminho determinístico jogando.

Decisões em aberto incluem preço de pacote, moeda usada, garantia de raridade, duplicata, forja e se recompensa de run vira coleção.

## Moedas e upgrades permanentes

**Aprovado como conceito:** moedas ganhas nas runs compram upgrades permanentes fora delas.

**Proposta de economia:** separar recurso da run, moeda meta e recurso de coleção/forja apenas se cada um tiver fonte e sumidouro claros. Moeda nova sem decisão nova é inflação de sistema.

Upgrade permanente bom abre opção ou melhora qualidade de vida da build. Upgrade que só aumenta número até o conteúdo antigo ficar trivial precisa de teto, custo crescente ou dificuldade correspondente.

Exemplos de proposta: começar com carta adicional desbloqueada, melhorar recompensa de baú, liberar slot de deck, desconto de loja, cura de descanso maior ou acesso a evento especial. Nenhum exemplo é cânone.

## Progressão de personagem e passivas

**Aprovado:** personagens começam bloqueados; passivas começam bloqueadas; desbloqueio jogando, uma passiva de cada vez.

**Proposta:** personagem novo abre por conquista, moeda, pacote com garantia ou marco de run. Passiva menor abre por progresso curto com o personagem. Passiva forte abre por maestria ligada ao estilo. Ordem fina continua em aberto.

Progressão não pode prender o jogador inicial sem personagem jogável. O primeiro acesso precisa ensinar o jogo e mostrar o próximo desbloqueio com clareza.

## Economia — fórmula de partida

**Proposta para simulação:**

```text
moedas_da_run = base_por_no_vencido
              + bonus_elite_mini_boss
              + bonus_distancia
              - penalidade_repeticao_curta
```

Variáveis precisam de faixas e exemplos antes de virar número de jogo. A meta é: run curta ainda progride, run longa paga melhor, farm de nó fácil não supera avançar, e pacote/upgrade competem por decisão sem um sumidouro apagar o outro.

## Critérios de aceitação

- Mapa sempre tem rota válida até o marco do trecho e nunca prende o jogador sem escolha.
- Risco de elite/mini-boss é legível antes da entrada.
- Recompensa de carta respeita afinidade e oferece escolha real, incluindo pular.
- Derrota preserva progresso declarado e perde o restante sem ambiguidade.
- Personagem/passiva têm caminho determinístico de desbloqueio jogando.
- Simulação de economia mostra tempo para primeiro pacote, primeiro upgrade e primeiro personagem novo sem depender de sorte extrema.

## Modos de falha

- **Mapa decorativo:** rotas diferentes levam ao mesmo risco/recompensa.
- **Pacote refém:** coleção só anda por sorte.
- **Upgrade obrigatório:** sem meta-upgrade, o conteúdo básico fica injusto.
- **Farm curto:** repetir início paga mais que avançar.
- **Recompensa inútil:** carta proibida ou fora da build aparece como prêmio principal.
