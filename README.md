# Impacto Microclimático vs. Senescência Biológica em Corridas de Rua no Brasil

Repositório oficial com o código-fonte, notebooks e artefatos reprodutíveis do estudo **"Impacto Microclimático versus Senescência Biológica no Desempenho em Corridas de Rua no Brasil: Uma Análise Explicável em Larga Escala com Aprendizado de Máquina"**.

**Autores:** Andriel W. Jardim, Félix Leonel Silva, Ivanilton R. de Andrade  
**Instituição:** Centro de Desenvolvimento Tecnológico (CDTec) — Universidade Federal de Pelotas (UFPel)

---

## Visão Geral

Este projeto investiga se o estresse térmico matutino exerce maior impacto preditivo na degradação do ritmo (*pace*) de corredores no Brasil do que o envelhecimento cronológico.

- **Volume de Dados:** 10,51 milhões de registros brutos refinados via **Arquitetura Medalhão** (DuckDB) para **7.262.229 participações auditadas** em **8.112 eventos únicos** (provas de 5 km a 42 km).
- **Acoplamento Climático:** Integração horária com a reanálise climática global **ERA5** (janela matutina das 06h00 às 11h00, fuso `America/Sao_Paulo`).
- **Protocolo Anti-Vazamento:** Particionamento *holdout* 80/20 agrupado por `event_id` (`SEED=42`), com **1.487.501 participações** de **1.621 eventos** no conjunto de teste.
- **Modelagem e Explicabilidade:** Comparação entre Regressão Ridge, Random Forest, MLP Regressor e **XGBoost**, com interpretação global e curvas não-lineares via **TreeSHAP**.

---

## Principais Resultados

### 1. Desempenho Preditivo no Teste Cego ($N = 1.487.501$)

| Modelo Supervisionado | MAE (min/km) | RMSE (min/km) | $R^2$ (%) | Tempo de Treino (s) |
| :--- | :---: | :---: | :---: | :---: |
| **XGBoost (Modelo Final)** | **1,2155** | **1,6363** | **22,31%** | **181,9** |
| Random Forest | 1,2243 | 1,6392 | 22,03% | 459,6 |
| MLP Regressor (Rede Neural) | 1,2405 | 1,6545 | 20,57% | 583,4 |
| Regressão Ridge (Baseline) | 1,2765 | 1,6882 | 17,30% | 0,9 |

### 2. Importância Preditiva (TreeSHAP)

| Variável Preditora | SHAP (min/km) | Impacto (s/km) | Importância Relativa |
| :--- | :---: | :---: | :---: |
| Gênero Biológico (M/F) | 0,5846 | 35,08 | 39,68% |
| Distância da Prova (km) | 0,4047 | 24,28 | 27,47% |
| **Temperatura Aparente (°C)** | **0,1494** | **8,96** | **10,14%** |
| **Idade Cronológica Estimada (Anos)** | **0,1339** | **8,03** | **9,09%** |
| Velocidade do Vento (km/h) | 0,0834 | 5,00 | 5,66% |
| Umidade Relativa (%) | 0,0824 | 4,94 | 5,59% |
| Precipitação Matutina (mm) | 0,0347 | 2,08 | 2,36% |

- **Microclima Agregado vs. Idade:** As variáveis meteorológicas somam **23,75%** da importância relativa total medida pelo TreeSHAP, cerca de **2,6 vezes** a importância da idade cronológica estimada (**9,09%**).
- **Limiares Não-Lineares:** Aceleração acentuada da perda de rendimento acima de **~25,5 °C** de temperatura aparente e transição da contribuição etária para penalizadora próximo aos **50–51 anos**.

---

## Dados e Modelos Treinados (Releases)

Devido ao tamanho dos arquivos processados e dos modelos serializados, os artefatos estão hospedados na aba **Releases** deste repositório:

- **Download direto:** [`dados_modelos.zip` (v1.0)](https://github.com/andrielwj/ml-corridas-era5/releases/download/v1.0/dados_modelos.zip)

---

## Como Reproduzir

### Opção 1 — Google Colab

[Abra `código.ipynb` no Google Colab](https://colab.research.google.com/drive/1o29t-w6njS_oKksoSGSkY2qTkd-J-pTi?usp=sharing) e selecione **Ambiente de execução → Executar tudo**.

### Opção 2 — Execução local no Jupyter

```bash
git clone https://github.com/andrielwj/ml-corridas-era5
cd ml-corridas-era5
```

Abra [`código.ipynb`](./c%C3%B3digo.ipynb) no Jupyter e execute todas as células na ordem.

---

## Tecnologias Utilizadas

- **Processamento de Dados:** Python, DuckDB, Pandas, NumPy
- **Aprendizado de Máquina e XAI:** XGBoost, Scikit-learn, SHAP (TreeSHAP)
- **Dados Climáticos:** ERA5 Reanalysis (ECMWF / Open-Meteo Archive API)
- **Visualização:** Matplotlib

---

## Artigo Científico, Slides e Código

A versão completa do estudo — *"Impacto Microclimático versus Senescência Biológica no Desempenho em Corridas de Rua no Brasil: Uma Análise Explicável em Larga Escala com Aprendizado de Máquina"* —, a apresentação e o notebook principal estão disponíveis diretamente neste repositório:

- **Artigo completo (PDF):** [`artigo.pdf`](./artigo.pdf)
- **Slides da apresentação (PDF):** [`slides.pdf`](./slides.pdf)
- **Notebook principal (Colab/Jupyter):** [`código.ipynb`](./código.ipynb)

---

## Como Citar

```bibtex
@misc{jardim2026microclima,
  author       = {Jardim, Andriel W. and Silva, F{\'e}lix Leonel and Andrade, Ivanilton R. de},
  title        = {Impacto Microclim{\'a}tico versus Senesc{\^e}ncia Biol{\'o}gica no Desempenho em Corridas de Rua no Brasil: Uma An{\'a}lise Explic{\'a}vel em Larga Escala com Aprendizado de M{\'a}quina},
  institution  = {Universidade Federal de Pelotas (UFPel)},
  year         = {2026},
  url          = {[https://github.com/andrielwj/ml-corridas-era5](https://github.com/andrielwj/ml-corridas-era5)}
}
```
