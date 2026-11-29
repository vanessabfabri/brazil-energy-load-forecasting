# ⚡ Previsão da Curva de Carga de Energia Elétrica (Subsistema Sudeste/Centro-Oeste)

Modelagem preditiva de séries temporais horárias aplicada ao setor elétrico brasileiro, integrando **sensibilidade termodinâmica**, **sazonalidade operacional** e **variáveis macroeconômicas** para previsão de curto prazo e projeção estratégica decenal (2026–2035).

---

## 🎯 Problema de Negócio
No setor elétrico, prever a demanda de energia com precisão é crítico em dois horizontes:
1. **Operação e Comercialização (Curto Prazo):** Evitar sobrecargas em subestações e reduzir penalidades financeiras por desvios de contratação no mercado de curto prazo (PLD/CCEE).
2. **Planejamento da Expansão (Longo Prazo):** Subsidiar investimentos estruturais em infraestrutura e redes de distribuição alinhados às diretrizes do Plano Decenal de Expansão de Energia (PDE/EPE).

---

## 📊 Fontes de Dados (100% Públicas e Abertas)
A base unificada contempla **26.301 registros horários contínuos** entre **01/01/2023 e 31/12/2025**:
* **Carga Horária Real (MWmed):** Operador Nacional do Sistema Elétrico (**ONS**) — Subsistema Sudeste/Centro-Oeste (~60% da carga do SIN).
* **Dados Meteorológicos (°C):** Instituto Nacional de Meteorologia (**INMET**) — Estação A701 (Mirante de Santana/SP) como proxy térmico de concentração de carga.
* **Atividade Econômica:** Banco Central do Brasil (**BCB / SGS**) — Índice de Atividade Econômica (**IBC-Br**) como prévia mensal oficial do PIB.

---

## 🛠️ Arquitetura e Engenharia de Dados
* **Governança e Limpeza:** Conversão rigorosa de fuso horário (UTC para horário local) e tratamento de lacunas via **interpolação linear temporal**, preservando a continuidade física das curvas climáticas.
* **Prevenção de Vazamento de Dados (*Zero Data Leakage*):** Divisão temporal estrita utilizando **2023–2024 para treinamento** e **2025 como validação cega**.
* **Feature Engineering com Embasamento Físico e Matemático:**
  * **Termo Quadrático (`temp_squared`):** Captura a perda de eficiência termodinâmica e o disparo exponencial de climatização acima de 28°C.
  * **Inércia Térmica Predial (`temp_media_movel_6h`):** Média móvel de 6 horas que traduz o atraso de transferência de calor das estruturas de concreto para o interior das edificações.
  * **Codificação Cíclica (`sin_hora`, `cos_hora`, `sin_mes`, `cos_mes`):** Projeção trigonométrica para preservar a continuidade temporal entre 23h e 00h.
  * **Memória Autorregressiva e Calendário:** Lags de 24h e 168h (mesmo horário da semana anterior) somados a flags de dias úteis e finais de semana (`is_weekend`).

---

## 🏆 Benchmark de Algoritmos (Validação Cega em 2025)

| Modelo | Abordagem | MAPE (%) | MAE (MWmed) | RMSE (MWmed) | Tempo de Treino |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **HistGradientBoosting** | Ensemble (Boosting) | **2,56%** | **1.133,0** | **1.656,9** | **1,04s** |
| **Random Forest** | Ensemble (Bagging) | 3,72% | 1.598,3 | 2.275,3 | 2,87s |
| **Baseline (Lag 168h)** | Persistência Semanal | 5,14% | 2.281,4 | 3.298,2 | 0,00s |
| **Regressão Linear (Ridge)** | Linear Regularizado | 6,41% | 2.812,5 | 3.521,7 | 0,15s |

* **Acurácia Média:** **97,44%** (MAPE de 2,56%), representando uma redução de **50,2% no erro** em relação ao baseline heurístico.
* **Estabilidade Operacional:** Menor RMSE (1.656,9 MWmed), garantindo alta precisão nos horários críticos de ponta comercial (vespertino) e residencial (noturno), sem *drift* ao longo do ano.

---

## 📈 Projeção Estratégica Decenal (2026–2035)
Ancorada na média histórica consolidada do triênio (45.334 MWmed) para neutralizar anomalias climáticas pontuais, a projeção aplica elasticidade PIB-Carga de **1,05** e fator estrutural de eletrificação/climatização (**+0,20% a.a.**) sob três cenários macroeconômicos:
* **Cenário Conservador (PIB +1,2% a.a.):** ~51.100 MWmed em 2035.
* **Cenário Referência (PIB +2,2% a.a.):** ~56.700 MWmed em 2035.
* **Cenário Otimista (PIB +3,2% a.a.):** ~62.800 MWmed em 2035.

---

## 💻 Stack Tecnológica
* **Linguagem:** Python 3
* **Manipulação e Análise:** Pandas, NumPy
* **Machine Learning:** Scikit-Learn (`HistGradientBoostingRegressor`, `RandomForestRegressor`, `Ridge`)
* **Visualização de Dados:** Matplotlib, Seaborn

---

## 👩‍💻 Autora
**Vanessa Batista Fabri**  
Analista de Dados | Ciência de Dados & Automação  
[LinkedIn](https://www.linkedin.com/in/seu-perfil) | [GitHub](https://github.com/seu-usuario)
