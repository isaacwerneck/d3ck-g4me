# Balanceamento

## Princípio

**Aprovado como processo:** sistema novo ou ajustado sai balanceado e provado em varredura/simulação quando o sistema permitir, sem Isaac precisar cobrar. Número sem simulação, playtest ou conta conferida é proposta.

Balanceamento não é deixar tudo igual. É garantir que cada personagem, cor, arquétipo de deck e rota tenha força, fraqueza e motivo para ser escolhido.

## Orçamentos que precisam conversar

- **Energia:** máximo, recuperação, custo médio do deck e pico de turno.
- **Carta:** dano, bloqueio, cura, status, compra, Eco, Interrupção e combo.
- **Personagem:** vida, afinidade, passivas, fraqueza e facilidade de ativar o plano.
- **Inimigo:** vida, intenção, estado explorável, resistência e recompensa.
- **Run:** risco do nó, recompensa, cura, remoção, loja e distância.
- **Meta:** moeda por run, preço de pacote/upgrade, desbloqueio e tempo até a próxima escolha relevante.

## Conversões iniciais de proposta

Para comparar cartas diferentes, converter impacto para uma unidade comum antes de discutir gosto:

| Efeito | Valor inicial de auditoria |
| --- | ---: |
| 1 de dano em alvo único | 1 |
| 1 de bloqueio | 0,9 |
| 1 de cura | 1,1 |
| 1 de dano em todos os inimigos | 1,6 por ponto, ajustado pelo encontro |
| Comprar 1 carta | 2 |
| Ganhar 1 de energia | 5 |
| Aplicar estado explorável simples | 2 |
| Interromper parte relevante da intenção | 4–8, conforme dano/buff evitado |
| Eco fácil | 50–80% do efeito equivalente jogado |

Essas taxas são ponto de partida. Se simulação mostrar que compra, Eco ou Interrupção vale mais, a taxa muda e o catálogo é reauditado.

## Fórmulas de medição

```text
energia_media = energia_gasta_total / turnos
impacto_por_energia = impacto_convertido_total / energia_gasta_total
vida_perdida_por_batalha = vida_inicial - vida_final + cura_recebida
taxa_combo = turnos_com_combo / turnos_totais
taxa_eco = ecos_ativados / cartas_descartadas_com_eco
taxa_interrupcao = intencoes_alteradas / intencoes_relevantes
```

Exemplo conferido: personagem gasta 24 de energia em 8 turnos e gera 168 de impacto convertido. Energia média é 3 por turno; impacto por energia é 7. Se outro personagem gasta 32 de energia em 8 turnos e gera 192 de impacto, a média é 4 e o impacto por energia é 6. O segundo joga mais, mas cada ponto rende menos; a comparação correta inclui vida perdida, risco e frequência de combo.

## Simulação obrigatória

Bots mínimos:

- **Aleatório:** piso de sanidade; não pode vencer conteúdo relevante com frequência alta.
- **Ganancioso:** maior dano imediato; testa se sequência importa.
- **Defensivo:** prioriza escudo/cura/Interrupção; testa se sobreviver demais arrasta ou vence sem risco.
- **Combo:** busca Infusão, Intensidade e elemento; testa teto anti-empilhamento.
- **Eco:** descarta de propósito; testa se descarte ativo vira plano dominante.
- **Econômico:** escolhe rota/recompensa por valor; testa farm e pacote.

Métricas por personagem e arquétipo: vitória, turnos, vida perdida, energia média, pico de turno, turnos mortos, combos, Ecos, Interrupções, passivas ativadas, cartas escolhidas e causa de derrota.

## Faixas de alerta

- Carta de recompensa escolhida em quase toda oferta ou quase nunca.
- Personagem com maior energia média, maior vida, passiva mais fácil e cartas mais fortes ao mesmo tempo.
- Combo comum valendo mais que meia carta barata sem custo adicional.
- Eco melhor que jogar a carta na maioria das mãos.
- Interrupção cancelando elite/boss sem custo relevante.
- Deck mono, duo, arco-íris, splash ou elemental vencendo todos os encontros de teste.
- Run curta repetida pagando mais que avançar.
- Desbloqueio de personagem/passiva dependendo de sorte extrema.

## Tuning knobs principais

| Knob | Mexer quando |
| --- | --- |
| Recuperação de energia | Personagem tem turno morto demais ou explode sem preparação |
| Custo médio do deck | Mão trava ou combo acontece sem decisão |
| Teto de combo | Sequência apaga carta individual ou não vale montar |
| Força do Eco | Descartar domina ou volta a ser irrelevante |
| Força da Interrupção | Inimigo vira boneco ou defender é a única resposta |
| Vida/intenção inimiga | Batalha arrasta ou mata sem leitura |
| Recompensa de nó | Rota segura paga igual à rota arriscada |
| Preço de pacote/upgrade | Progressão vira grind ou acaba rápido demais |

## Critérios de aceitação

- Relatório de simulação acompanha mudança relevante de número.
- Personagem é comparado com zero, uma e duas passivas desbloqueadas.
- Arquétipos de deck têm encontro bom, encontro ruim e custo de montagem.
- Derrota em simulação e playtest tem causa classificável: intenção, rota, energia, mão, combo errado ou economia.
- Número aprovado entra no documento do sistema; número de teste fica marcado como proposta.
