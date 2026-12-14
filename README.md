# Previsão Semanal de Demanda & Governança de IA (S&OP) - AgroTech Máquinas

Estudo de caso focado em **previsão de demanda semanal por SKU** e **governança de modelos de Machine Learning em produção**, simulando a operação da **AgroTech Máquinas S.A.** diante de mudanças macroeconômicas (alta da taxa de juros do crédito rural em 2026).

---

## 🎯 O Problema de Negócio

Toda segunda-feira às 08h00, o Comitê de S&OP da fábrica precisa decidir quantas peças importadas comprar e o que programar na linha de montagem para um portfólio de **8 produtos** (que variam de bicos de pulverização de R\$ 4,8 mil a pulverizadores autopropelidos de R\$ 650 mil).

- **Custo da falta (Ruptura):** Perda irreversível de vendas nas janelas críticas de plantio, colheita e na feira Agrishow.
- **Custo do excesso (Sobra):** Capital de giro imobilizado em máquinas pesadas paradas no pátio.

---

## ⚙️ Arquitetura e Metodologia

O pipeline foi estruturado em 5 etapas auditáveis utilizando **Python, Scikit-Learn, MLflow e Evidently**:

1. **Custódia e Integridade (`v1_raw`):** Consolidação do histórico semanal (2024–2025 + 1T26) com geração de assinatura criptográfica **SHA-256** para garantir imutabilidade.
2. **Prevenção contra Vazamento (_Data Leakage_):** Remoção estrita de variáveis pós-venda (`custo_frete_prancha_realizado`, `horas_entrega_tecnica_campo` e `valor_vendido`) e criação de _lags_ históricos (1, 2 e 4 semanas) disponíveis no momento da decisão.
3. **Experimentação e Benchmarking:** Avaliação de 4 algoritmos frente à regra atual da empresa (repetição da semana anterior) utilizando a métrica **WMAPE** (_Weighted Mean Absolute Percentage Error_).
4. **Catálogo e Contingência (Model Registry):** Gestão de versões via aliases `@champion` e `@challenger` no MLflow, com teste de _rollback_ instantâneo.
5. **Monitoramento Contínuo e Recalibração (`v3`):** Detecção de _Data Drift_ via **PSI** e **Evidently** após a alta dos juros (de 8,5% para 12,5% a.a.) no 1T26, acionando o retreino do modelo.

---

## 📊 Resultados dos Experimentos (Validação Out-of-Time: Nov–Dez/2025)

| Modelo / Abordagem                     | WMAPE Treino | WMAPE Validação | WMAPE Out-of-Time | Diagnóstico                                  |
| :------------------------------------- | :----------: | :-------------: | :---------------: | :------------------------------------------- |
| **Regra Atual (Baseline Ingênuo)**     |      -       |        -        |      20,03%       | Alta margem de erro                          |
| **Regressão Linear (Ridge)**           |    17,74%    |     16,45%      |      15,37%       | Subajuste (_Underfitting_)                   |
| **Random Forest Conservadora (`v1`)**  |    10,43%    |     14,31%      |      12,80%       | Homologada como contingência (`@challenger`) |
| **Random Forest Alta Complexidade**    |    5,41%     |     14,79%      |      12,19%       | _Overfitting_ (decorou o treino)             |
| **Gradient Boosting Otimizado (`v2`)** |  **7,34%**   |   **12,46%**    |    **13,12%**     | **Escolhido para produção (`@champion`)**    |

---

## 🚨 Auditoria 1T26: O Impacto dos Juros e a Versão `v3`

No 1º trimestre de 2026, a elevação dos juros do crédito rural para **12,5% a.a.** alterou o comportamento de compra: queda na demanda por implementos pesados e alta na procura por peças e kits de precisão (_retrofit_).

- **Alerta de Drift:** O índice **PSI do preço praticado atingiu `0,7069`** (limite crítico > `0,25`).
- **Degradação:** O WMAPE da versão `v2` subiu para **21,65%** (ultrapassando o teto de governança de 18%).
- **Ação:** O gatilho de recalibração foi acionado, gerando a versão **`v3`**, que estabilizou o erro em **14,94%** na segunda metade do trimestre.

---

## 🚦 Plano de Governança (Semáforo S&OP)

| Métrica                     | Verde  |   Amarelo   | Vermelho | Responsável pela Ação            |
| :-------------------------- | :----: | :---------: | :------: | :------------------------------- |
| **Mudança nos dados (PSI)** | < 0,10 | 0,10 a 0,25 |  > 0,25  | Ciência de Dados investiga       |
| **Erro ponderado (WMAPE)**  | ≤ 14%  |  14% a 18%  |  > 18%   | Diretor S&OP decide o retreino   |
| **Ruptura em safra (SKUs)** |  ≤ 2%  |   2% a 5%   |   > 5%   | Supply Chain ajusta o estoque    |
| **Viés de superestimação**  | < +5%  | +5% a +10%  |  > +10%  | Comitê revisa o plano de fábrica |

---

## 📁 Estrutura do Repositório

```text
├── dados_versionados/               # Bases sintéticas em Parquet (v1_raw e abt_v2_clean)
├── docs/
│   └── apresentacao_comite_sop.pptx # Apresentação executiva para o Comitê S&OP
├── notebooks/
│   └── modelo_previsao_sop.ipynb    # Pipeline completo (EDA, MLflow, Drift e Retreino)
├── relatorios_governanca/           # Relatório HTML de Data Drift gerado pelo Evidently
├── .gitignore                       # Exclusão de arquivos temporários (mlruns, caches)
├── requirements.txt                 # Dependências exatas auditadas no ambiente
└── README.md                        # Documentação principal do projeto
```

---

## 🚀 Como Reproduzir

1. Clone o repositório e instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```
2. Execute o notebook `notebooks/modelo_previsao_sop.ipynb` sequencialmente para gerar as bases `.parquet`, registrar os experimentos no MLflow local e exportar o relatório HTML do Evidently.

---

## 👥 Equipe de Analistas de Dados - [JASESquad](https://github.com/JASESquad)

- **Anderson Yavi Fernandez**
- **Emerson Marcelino Meronho**
- **Gabriel Queiroz Shida**
- **Jonas Muniz de Souza**
