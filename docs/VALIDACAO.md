# Validação do modelo

Gerado automaticamente em 24/12/2026 02:21 UTC. Versão do modelo: `elo-logistica-v1`.

## Como foi testado
- **Treino:** lutas até 2023-01-01 (exclusive).
- **Validação** (usada para escolher os parâmetros): 2023-01-01 a 2024-01-01 (exclusive).
- **Teste** (nunca usado para escolher nada): a partir de 2024-01-01.
- Antes de cada luta, as variáveis usam só lutas de datas anteriores (sem vazamento do futuro).
- Critério: lutas em que os dois atletas tinham ao menos 2 lutas no UFC antes.

## Resultado no teste

| Modelo | Lutas | Acerto do favorito | Log-loss (menor é melhor) | Brier (menor é melhor) |
|---|---|---|---|---|
| **Elo + regressão logística** | 1051 | 65,8% | 0,633 | 0,221 |
| Só Elo | 1051 | 55,2% | 0,680 | 0,244 |
| Moeda (50% / 50%) | 1051 | 50,0% | 0,693 | 0,250 |
| Elo + logística, incluindo atletas com pouco histórico | 1565 | 63,4% | 0,643 | 0,226 |

## Calibração (quando o modelo diz X%, acontece X%?)

| Faixa prevista | Previsões | Média prevista | Frequência real |
|---|---|---|---|
| 10-20% | 14 | 17,6% | 14,3% |
| 20-30% | 140 | 26,3% | 20,0% |
| 30-40% | 349 | 35,6% | 32,1% |
| 40-50% | 548 | 44,8% | 39,6% |
| 50-60% | 548 | 55,2% | 60,4% |
| 60-70% | 349 | 64,4% | 67,9% |
| 70-80% | 140 | 73,7% | 80,0% |
| 80-90% | 14 | 82,4% | 85,7% |

Faixas com poucas previsões têm muita variação aleatória.

## Método de vitória (dado o vencedor)
- Lutas avaliadas: 1050.
- Log-loss do modelo: 0,933. Usando só a média da divisão: 0,988 (menor é melhor).

## Parâmetros escolhidos na validação
- `elo_k`: 64
- `penalidade_l2`: 100.0
- `metodo_peso`: 0.5
- `metodo_alfa`: 2.0

## Pesos do modelo final (variáveis padronizadas; positivo favorece quem tem o valor maior)
- `elo`: 0.1529
- `experiencia`: 0.0929
- `forma_recente`: -0.0306
- `golpes_por_min`: 0.1033
- `golpes_sofridos_por_min`: -0.1884
- `precisao_golpes`: 0.0949
- `defesa_golpes`: 0.1175
- `quedas_por_15min`: 0.1906
- `precisao_quedas`: -0.0468
- `defesa_quedas`: 0.0663
- `controle`: -0.0519
- `tentativas_finalizacao_por_15min`: -0.0009
- `knockdowns_por_15min`: -0.0069
- `taxa_vitorias_antes_do_fim`: 0.0753
- `taxa_derrotas_antes_do_fim`: -0.1041
- `idade`: -0.3301
- `envergadura`: 0.079
- `inatividade`: -0.0376

## Limites
- Estes números medem acerto estatístico, **não lucro**. O modelo não foi comparado com odds de casas
  de apostas, e nada aqui indica que apostar com ele seja lucrativo.
- MMA tem muita incerteza: lesões, mudança de categoria e estreias não aparecem nos dados.
