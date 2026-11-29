# ML_output — versão para revisão do grupo

Projeto *The Guild of Gentle Landings* · Machine Learning I 2026-27.
Estado: **NB0, NB1 e NB9 completos**, todos corridos de início ao fim com outputs e sem erros nem avisos.

## Conteúdo

| Ficheiro | O que é |
|---|---|
| `MLXX_NB0_EDA.ipynb` | Análise exploratória. Não altera dados nem treina modelos. Termina com uma tabela de achados e decisões para o NB1 |
| `MLXX_NB1_MAIN.ipynb` | Split → limpeza (§6) → pré-processamento dentro dos folds (§7) → criação de features (§8) → seleção (§9) → modelos (§10) → tuning e threshold (§11) → teste (§12) |
| `MLXX_NB9_FINAL.ipynb` | Modelo final: treina com todo o `learn.csv` e escreve `MLXX_predictions.csv` |
| `MLXX_predictions.csv` | Ficheiro gerado pelo NB9, pronto a submeter no Kaggle |
| `learn.csv`, `predict.csv` | Dados originais (os notebooks leem-nos desta mesma pasta) |

## Como correr

Abram a pasta no VS Code e corram cada notebook com "Run All".
- NB0: cerca de 1 min · **NB1: cerca de 17 min** (12 min são tuning) · NB9: menos de 1 min
- Correr o NB9 duas vezes tem de dar sempre o mesmo md5: `a90da511d195a6d1a2c85b5fa62b3a26`
- Bibliotecas: pandas, numpy, scipy, matplotlib, seaborn, scikit-learn ≥ 1.8. Foi testado com scikit-learn 1.9.1 e pandas 3.0.5

## Resultados principais

- Baseline "always 1": F1 = 0.291
- Modelo final: **Gradient Boosting** (600 árvores, `learning_rate=0.025`, `max_depth=3`, `subsample=0.8`), 21 features, threshold 0.29
- F1 em validação cruzada: 0.543 ± 0.017 · **F1 no teste: 0.524** (precisão 0.520, recall 0.528)

## Armadilhas encontradas e tratadas (para estarem preparados na apresentação)

1. **`seat_vintage_ratio`** pedida no enunciado: rejeitada e justificada com números (NB1 §6.1). Divide por um ano, por isso é quase uma cópia de `total_seats`; não se calcula em 45% das linhas.
2. **`ev_hour` não está em hora local**: comporta-se como UTC (NB0 §5.4). A escuridão vem de `light_cond`.
3. **`gust_ind` contradiz `gust_kts`**: removida.
4. **`wx_temp_c`** é uma conversão exata de `wx_temp`, e **`ev_country`** é sempre "USA": removidas.
5. **`eng_power` mistura unidades** (cavalos e libras de impulso): dividida em duas colunas.
6. **`altimeter`**: zeros passam a NaN e os valores perto de 3000 são divididos por 100.
7. **Valores impossíveis** (idade 214, ano 0, 8300 lugares, etc.) passam a NaN com regras de domínio.
8. **Guia da cadeira**: `penalty='l1'` está obsoleto (usar `l1_ratio=1`); a fórmula de threshold por custos não serve para F1; `LassoCV` é regressão.
9. **NB9 não pode ler ficheiros produzidos por outro notebook**: refaz toda a preparação.

## O que pedimos a cada um que reveja

- [ ] Todos os notebooks correm na vossa máquina, no VS Code, sem erros?
- [ ] O texto explica cada decisão? Está claro e correto? (Os notebooks são o relatório.)
- [ ] Conseguem explicar qualquer secção na apresentação? A nota é individual.
- [ ] Concordam com as regras de valores impossíveis em `VALID_RANGE` (NB1 §6)?
- [ ] Concordam com as features criadas (§8) e com as removidas (tabela de votos, §9)?
- [ ] Alguma outra armadilha ou fuga de informação que nos tenha escapado?

## Ainda por fazer antes da entrega

- [ ] Substituir `XX` pelo número do grupo (nomes dos ficheiros e `GROUP` no NB9)
- [ ] Submeter `MLXX_predictions.csv` no Kaggle, escolher a submissão final e guardá-la como `MLXX_kaggle_submission.csv`
- [ ] Opcional: opção `RUN_TUNING = False` no NB1 para não esperar 17 min (o enunciado permite comentar o tuning, deixando uma nota com o tempo e o resultado)
- [ ] Revisão final do texto em markdown

Prazos: Kaggle fecha a **11/12 às 00:01** · entrega dos notebooks a **13/12 às 23:59** (`MLXX_Notebooks.zip` com os 4 ficheiros, enviado por um só membro).
