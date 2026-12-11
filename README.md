# Previsão do IPCA com a metodologia Box-Jenkins


Projeto de econometria de séries temporais que modela e prevê a inflação mensal brasileira (IPCA) com modelos ARIMA e SARIMA e compara as previsões com referências ingênuas.

## Pergunta

Um modelo ARIMA consegue prever a inflação mensal melhor do que uma previsão ingênua?

## Dados

- **IPCA – variação mensal (%)**, série 433 do SGS (Banco Central do Brasil), de jan/2004 a out/2026, obtida pela biblioteca `python-bcb`.
- **Treino:** jan/2004 a dez/2023 (240 meses). **Teste:** jan/2024 a out/2026 (34 meses).

## Metodologia

1. **Análise exploratória:** série mensal, acumulado em 12 meses frente à meta de inflação e sazonalidade por mês do ano.
2. **Estacionariedade:** testes ADF e KPSS.
3. **Identificação:** funções de autocorrelação (FAC) e autocorrelação parcial (FACP).
4. **Estimação e seleção:** modelos SARIMAX por máxima verossimilhança, comparados por AIC e BIC.
5. **Diagnóstico dos resíduos:** Ljung-Box, normalidade, heterocedasticidade, raízes do polinômio AR e erros-padrão robustos.
6. **Previsão fora da amostra:** previsões um passo à frente, avaliadas por RMSE e MAE contra duas referências: o valor do mês anterior (ingênuo) e o do mesmo mês do ano anterior (ingênuo sazonal).
7. **Extensão:** AR(1) com variáveis dummy mensais (sazonalidade determinística).

## Principais resultados

![Sazonalidade do IPCA](figures/03_ipca_sazonalidade.png)

| Modelo | RMSE | MAE |
|---|---|---|
| Ingênuo sazonal | **0,268** | **0,224** |
| AR(1) + dummies mensais | 0,326 | 0,242 |
| SARIMA(1,0,0)(1,0,0)₁₂ | 0,332 | 0,250 |
| AR(1) | 0,351 | 0,265 |
| Ingênuo | 0,425 | 0,320 |

![Previsões no período de teste](figures/07_previsao_teste.png)

- O IPCA mensal é **estacionário** e **persistente**: cerca de 58% de um choque se transmite ao mês seguinte.
- A série tem **sazonalidade** marcada: inflação mais alta entre dezembro e março e mais baixa entre junho e agosto.
- Todos os modelos econométricos superaram a previsão ingênua, com **redução de 17% a 23% no RMSE**.
- O **ingênuo sazonal** obteve o menor erro, e o melhor modelo econométrico foi o AR(1) com dummies mensais: a sazonalidade do IPCA é **predominantemente determinística**.
- Os intervalos de 95% contiveram o valor observado em apenas 86% a 91% dos meses, reflexo de resíduos com caudas pesadas.

## Limitações

- Resíduos não normais e com variância não constante tornam os intervalos de previsão estreitos demais.
- Choques de política (como o corte do ICMS em 2022 e o bônus de Itaipu em 2025) não podem ser antecipados por um modelo univariado.
- Com 34 meses de teste, as diferenças de erro entre os modelos não foram testadas quanto à significância estatística (teste de Diebold-Mariano) e podem ser, em parte, fruto do acaso.
- Variáveis como câmbio, juros e expectativas de inflação não foram consideradas.

## Próximos passos

- Testar formalmente as diferenças de precisão entre as previsões com o teste de Diebold-Mariano.
- Modelar a variância dos resíduos com um GARCH.
- Incluir variáveis explicativas (ARIMAX com câmbio ou expectativas de inflação).
- Comparar os resultados com modelos de machine learning e deep learning.

## Estrutura do repositório

```
p1_ipca_arima/
├── data/
│   ├── raw/             # dados originais do SGS
│   └── processed/       # dados tratados
├── figures/             # gráficos gerados pelo notebook
├── notebooks/
│   └── 01_ipca_box_jenkins.ipynb
├── requirements.txt
└── README.md
```

## Como reproduzir

Com Python 3.14 instalado (Windows):

```
git clone https://github.com/rafaelsc06/p1_ipca_arima.git
cd p1_ipca_arima
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Depois, abra `notebooks/01_ipca_box_jenkins.ipynb` e execute as células em ordem.

## Ferramentas

Python · pandas · NumPy · statsmodels · Matplotlib · seaborn · python-bcb

## Autor

**Rafael Santos Cersosimo**, estudante de Ciências Econômicas na Universidade Presbiteriana Mackenzie.
Contato: rafaelcersosimo06@gmail.com