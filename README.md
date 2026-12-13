# Detecção de Fraudes e Geração de Dados Sintéticos com Cópulas Gaussianas

## 1. Objetivo

<p align="justify">Este projeto demonstra a aplicação de cópulas na análise da dependência entre variáveis, utilizando um cenário de transações financeiras para identificar comportamentos potencialmente fraudulentos e gerar dados sintéticos. A análise considera duas variáveis: horário da transação e valor da compra. O objetivo é mostrar como a estrutura de dependência entre essas variáveis pode revelar padrões que uma análise exclusivamente linear não representa adequadamente.</p>

<p align="justify">O experimento utiliza dados reais-sintéticos, isto é, dados artificiais construídos para representar dois comportamentos distintos: transações normais, geralmente de menor valor e realizadas durante o dia, e transações fraudulentas, de maior valor e concentradas na madrugada.</p>

## 2. Bibliotecas e Tecnologias

<p align="justify">O desenvolvimento utiliza Python e as bibliotecas <code>NumPy</code> e <code>Pandas</code> para geração e manipulação dos dados, <code>Matplotlib</code> para visualização, <code>SciPy</code> para cálculo de postos estatísticos e <code>Copulas</code> para ajuste e amostragem a partir de uma cópula gaussiana multivariada.</p>

## 3. Geração dos Dados

<p align="justify">Foram geradas 5.150 transações, sendo 5.000 transações normais e 150 fraudulentas. Para as transações normais, o valor foi amostrado de uma distribuição lognormal com parâmetros <code>mean=4.5</code> e <code>sigma=0.6</code>, enquanto o horário foi gerado por uma distribuição normal centrada em 14 horas, com desvio padrão de 3,5 horas e limitado ao intervalo entre 0 e 23,9.</p>

<p align="justify">Para as transações fraudulentas, o valor foi amostrado de uma distribuição lognormal com parâmetros <code>mean=6.2</code> e <code>sigma=0.4</code>. O horário foi gerado por uma distribuição normal centrada em 2,5 horas, com desvio padrão de 1,2 hora e limitado ao intervalo entre 0 e 5,5. Cada registro também recebeu o rótulo <code>is_fraud</code>, que identifica transações normais com valor 0 e fraudulentas com valor 1.</p>

<p align="justify">O conjunto foi armazenado no arquivo <code>transacoes.csv</code>, contendo as colunas <code>hora</code>, <code>valor</code> e <code>is_fraud</code>.</p>

## 4. Análise de Correlação

<p align="justify">Foram calculadas as correlações de Pearson, Spearman e Kendall entre as variáveis <code>hora</code> e <code>valor</code>. Os resultados obtidos foram:</p>

| Medida | Resultado |
|---|---:|
| Pearson | -0,322 |
| Spearman | -0,089 |
| Kendall | -0,060 |

<p align="justify">A correlação de Pearson apresentou associação negativa de magnitude moderada, enquanto Spearman e Kendall indicaram associações monotônicas negativas fracas. Esses resultados mostram que as medidas de correlação resumem aspectos diferentes da relação entre as variáveis. Entretanto, nenhuma delas, isoladamente, descreve toda a estrutura conjunta dos dados ou substitui uma análise de dependência mais completa.</p>

<p align="justify">Portanto, o experimento motiva o uso de cópulas: em vez de representar somente uma associação linear ou monotônica, elas permitem modelar a estrutura de dependência entre variáveis separadamente de suas distribuições marginais.</p>

## 5. Visualização no Espaço Original

<p align="justify">O primeiro gráfico apresenta as transações no espaço original, relacionando o horário da compra ao seu valor. As transações normais e fraudulentas são exibidas com cores distintas. A visualização permite observar a concentração das transações normais durante o dia e a presença de transações de maior valor durante a madrugada, padrão utilizado na construção dos dados fraudulentos.</p>

**Figura 1 – Distribuição das transações por horário e valor, com destaque para os registros fraudulentos.**

> **Espaço reservado para a figura:** inserir aqui `scatter_hora_valor.png`.

![Figura 1 – Distribuição das transações no espaço original](scatter_hora_valor.png)

## 6. Transformação para o Espaço da Cópula

<p align="justify">Para construir a representação no espaço da cópula, os valores de cada variável foram transformados em postos (ranks) e divididos pelo número total de observações. Assim, foram obtidas as variáveis transformadas <code>U</code> e <code>V</code>, que representam posições relativas entre 0 e 1:</p>

<p align="center"><code>U = rank(hora) / n</code></p>
<p align="center"><code>V = rank(valor) / n</code></p>

<p align="justify">Essa transformação coloca as variáveis em uma escala uniforme aproximada, reduzindo a influência direta de suas escalas e distribuições marginais. A representação resultante permite examinar a estrutura de dependência entre as variáveis no espaço transformado.</p>

**Figura 2 – Representação das transações no espaço da cópula após a transformação em postos.**

> **Espaço reservado para a figura:** inserir aqui `copula_space.png`.

![Figura 2 – Distribuição das variáveis no espaço da cópula](copula_space.png)

## 7. Ajuste da Cópula Gaussiana e Cálculo do Score

<p align="justify">Foi ajustado um modelo <code>GaussianMultivariate</code> da biblioteca <code>Copulas</code> utilizando as variáveis <code>hora</code> e <code>valor</code>. Em seguida, foi calculada a densidade estimada pelo modelo para cada transação, por meio do método <code>probability_density</code>.</p>

<p align="justify">O score de fraude foi definido pela expressão:</p>

<p align="center"><code>fraud_score = 1 - densidade / densidade.max()</code></p>

<p align="justify">Dessa forma, observações com menor densidade estimada recebem scores mais próximos de 1 e são consideradas mais atípicas em relação ao modelo ajustado. O score é uma medida de anomalia baseada na densidade; não representa, por si só, uma probabilidade calibrada de fraude.</p>

<p align="justify">No resultado apresentado, as dez transações com maiores scores pertencem à classe fraudulenta do conjunto sintético. Os registros destacados apresentam, em geral, horários de madrugada e valores elevados. Esse resultado é coerente com o padrão utilizado na geração dos dados e demonstra a capacidade do procedimento de destacar observações incomuns nesse cenário controlado.</p>

<p align="justify">É importante considerar que o experimento foi construído com padrões artificiais bastante separados entre as classes. Portanto, esse resultado não deve ser interpretado como uma estimativa de desempenho em dados financeiros reais. Uma avaliação prática exigiria dados representativos, separação entre treino e teste, definição de limiar, métricas como precisão, recall e F1-score, além da análise de falsos positivos e falsos negativos.</p>

## 8. Seleção do Threshold pelo F1-Score

<p align="justify">Para transformar o score contínuo de anomalia em uma decisão de classificação, foi analisada a curva de Precisão-Recall (Precision-Recall). O código calculou diferentes combinações de precisão e recorrência para vários valores de threshold e selecionou aquele que maximiza o F1-Score. Esse critério busca equilibrar a capacidade de identificar corretamente as fraudes sinalizadas e a capacidade de recuperar as fraudes existentes na base.</p>

<p align="justify">O ponto recomendado foi calculado e indicado diretamente no gráfico (o ponto vermelho com a etiqueta amarela) utilizando o critério do <strong>F1-Score máximo</strong>.</p>

### Ponto Recomendado

- **Threshold Recomendado:** `0.9634`
- **Precisão:** `66.49%` — significa que, de cada 100 transações que o modelo rotular como fraude usando este ponto, cerca de 66 são realmente fraudes.
- **Recorrência (Recall):** `86.00%` — significa que, de todas as fraudes que realmente aconteceram, o modelo conseguirá capturar 86%.
- **F1-Score:** `75.00%` — é a média harmônica que equilibra ambas as métricas para a classe minoritária.

**Figura 4 – Curva de Precisão-Recall com indicação do threshold que maximiza o F1-Score.**

> **Espaço reservado para a figura:** inserir aqui `curva_pr_auc_recomendado.png`.

![Figura 4 – Curva de Precisão-Recall e ponto recomendado](curva_pr_auc_recomendado.png)

### Por que este ponto é o recomendado?

<p align="justify">Em problemas de detecção de fraude, existe um compromisso entre precisão e recorrência:</p>

1. **Threshold muito alto:** o modelo tende a ser mais rigoroso ao sinalizar uma transação como fraude. Isso pode aumentar a precisão, mas também deixar passar fraudes reais, reduzindo a recorrência (Recall).
2. **Threshold muito baixo:** o modelo tende a sinalizar mais transações como suspeitas. Isso pode aumentar a recorrência, mas também gerar mais falsos positivos, ou seja, alertas incorretos para transações legítimas, reduzindo a precisão.

<p align="justify">O threshold `0.9634`, que maximiza o F1-Score neste experimento, representa o melhor equilíbrio entre precisão e recorrência segundo esse critério. Com precisão de 66,49% e recorrência de 86,00%, o modelo captura a maior parte das fraudes presentes na base, mantendo um nível de falsos alertas associado à precisão observada. A escolha é matematicamente ótima em relação à métrica F1 calculada para este conjunto de dados, mas não significa que seja necessariamente o melhor limiar para qualquer operação: em produção, a decisão também deve considerar os custos de falsos positivos e falsos negativos.</p>

<p align="justify">Os resultados foram obtidos no conjunto sintético utilizado no notebook. Para estimar o desempenho esperado em produção, o threshold deve ser definido e avaliado em dados separados daqueles usados no ajuste, evitando uma avaliação otimista por seleção e medição no mesmo conjunto.</p>

## 9. Geração de Dados Sintéticos

<p align="justify">Após o ajuste, o modelo gerou uma amostra sintética de 1.000 registros por meio do método <code>sample(1000)</code>. A finalidade é produzir novas observações que reproduzam, segundo o modelo ajustado, características estatísticas e relações de dependência presentes nos dados utilizados no treinamento.</p>

<p align="justify">O gráfico seguinte compara as observações originais com as amostras sintéticas geradas pela cópula. Essa comparação visual permite verificar se os dados gerados preservam padrões gerais da distribuição conjunta modelada.</p>

**Figura 3 – Comparação entre as transações originais e os dados sintéticos gerados pela cópula gaussiana.**

> **Espaço reservado para a figura:** inserir aqui `sintetico.png`.

![Figura 3 – Comparação entre dados originais e sintéticos](sintetico.png)

<p align="justify">A geração sintética apresentada não garante a reprodução de todos os aspectos dos dados originais. Em particular, o modelo foi ajustado apenas às variáveis <code>hora</code> e <code>valor</code>; a coluna <code>is_fraud</code> não foi incluída no ajuste. Assim, a amostra sintética não recebe automaticamente rótulos de fraude e não deve ser interpretada como uma base rotulada para treinamento supervisionado.</p>

## 10. Conclusão

<p align="justify">O experimento demonstrou como cópulas podem ser utilizadas para estudar a dependência entre variáveis, identificar observações de baixa densidade e gerar novas amostras sintéticas. A transformação das variáveis em postos permitiu construir uma representação no espaço da cópula, enquanto o modelo gaussiano multivariado foi utilizado para estimar a densidade conjunta e produzir o score de anomalia.</p>

<p align="justify">No conjunto sintético criado, as transações fraudulentas foram construídas com valores mais elevados e horários concentrados na madrugada. As observações com maiores scores de anomalia corresponderam aos registros fraudulentos, indicando que o método conseguiu destacar o padrão definido no experimento. A geração de 1.000 amostras adicionais também ilustrou o uso de cópulas para simular dados preservando a estrutura de dependência aprendida.</p>

<p align="justify">Como próximos passos para uma aplicação mais realista, seria necessário avaliar o método em dados representativos e não utilizados no ajuste, comparar diferentes famílias de cópulas, estabelecer limiares de decisão e medir o desempenho com métricas apropriadas para detecção de fraude. Também seria importante verificar a qualidade estatística dos dados sintéticos e avaliar se a estrutura gerada preserva características relevantes sem introduzir distorções.</p>
