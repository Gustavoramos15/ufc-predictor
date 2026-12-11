# Validação do modelo

Gerado automaticamente em 11/12/2026 03:13 UTC. Versão do modelo: `elo-logistica-v1`.

## Como foi testado
- **Treino:** lutas até 2023-01-01 (exclusive).
- **Validação** (usada para escolher os parâmetros): 2023-01-01 a 2024-01-01 (exclusive).
- **Teste** (nunca usado para escolher nada): a partir de 2024-01-01.
- Antes de cada luta, as variáveis usam só lutas de datas anteriores (sem vazamento do futuro).
- Critério: lutas em que os dois atletas tinham ao menos 2 lutas no UFC antes.

## Resultado no teste

| Modelo | Lutas | Acerto do favorito | Log-loss (menor é melhor) | Brier (menor é melhor) |
|---|---|---|---|---|
| **Elo + regressão logística** | 1042 | 66,0% | 0,631 | 0,220 |
| Só Elo | 1042 | 55,3% | 0,679 | 0,243 |
| Moeda (50% / 50%) | 1042 | 50,0% | 0,693 | 0,250 |
| Elo + logística, incluindo atletas com pouco histórico | 1553 | 63,4% | 0,642 | 0,225 |

## Calibração (quando o modelo diz X%, acontece X%?)

| Faixa prevista | Previsões | Média prevista | Frequência real |
|---|---|---|---|
| 10-20% | 14 | 17,6% | 14,3% |
| 20-30% | 138 | 26,3% | 18,8% |
| 30-40% | 345 | 35,5% | 31,9% |
| 40-50% | 545 | 44,8% | 39,6% |
| 50-60% | 545 | 55,2% | 60,4% |
| 60-70% | 345 | 64,5% | 68,1% |
| 70-80% | 138 | 73,7% | 81,2% |
| 80-90% | 14 | 82,4% | 85,7% |

Faixas com poucas previsões têm muita variação aleatória.

## Método de vitória (dado o vencedor)
- Lutas avaliadas: 1041.
- Log-loss do modelo: 0,933. Usando só a média da divisão: 0,989 (menor é melhor).

## Parâmetros escolhidos na validação
- `elo_k`: 64
- `penalidade_l2`: 100.0
- `metodo_peso`: 0.5
- `metodo_alfa`: 2.0

## Pesos do modelo final (variáveis padronizadas; positivo favorece quem tem o valor maior)
- `elo`: 0.1547
- `experiencia`: 0.0924
- `forma_recente`: -0.0309
- `golpes_por_min`: 0.1046
- `golpes_sofridos_por_min`: -0.1896
- `precisao_golpes`: 0.0947
- `defesa_golpes`: 0.1183
- `quedas_por_15min`: 0.1918
- `precisao_quedas`: -0.0476
- `defesa_quedas`: 0.0651
- `controle`: -0.0539
- `tentativas_finalizacao_por_15min`: -0.0001
- `knockdowns_por_15min`: -0.0074
- `taxa_vitorias_antes_do_fim`: 0.0753
- `taxa_derrotas_antes_do_fim`: -0.1032
- `idade`: -0.3307
- `envergadura`: 0.0799
- `inatividade`: -0.0374

## Limites
- Estes números medem acerto estatístico, **não lucro**. O modelo não foi comparado com odds de casas
  de apostas, e nada aqui indica que apostar com ele seja lucrativo.
- MMA tem muita incerteza: lesões, mudança de categoria e estreias não aparecem nos dados.
