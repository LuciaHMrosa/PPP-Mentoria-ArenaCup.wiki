# 📊 Métricas de Testes — ArenaCup

## 📌 Informações do documento

| Informação | Detalhe |
|---|---|
| **Projeto** | ArenaCup |
| **Documento** | Métricas de Testes |
| **Base** | ISO/IEC/IEEE 29119-3 |
| **Versão** | 1.0 |
| **Data** | 13/08/2026 |
| **Responsável** | Lúcia Helena de Melo Rosa |

---

# 1. 📈 Cobertura de Testes

A cobertura de testes representa a proporção dos cenários e casos de teste planejados que foram efetivamente executados.

| ID | Funcionalidade | Casos de Teste Planejados | Casos de Teste Executados | Cobertura |
|---:|---|---:|---:|---:|
| 1 | Autenticação e Login | 48 | 48 | 100% |
| 2 | Torneios | 59 | 59 | 100% |
| 3 | Partidas | 13 | 13 | 100% |
| 4 | Equipes | 41 | 41 | 100% |
| 5 | Inscrições | 23 | 23 | 100% |
| 6 | Classificação | 44 | 44 | 100% |
| | **Total** | **228** | **228** | **100%** |

### 📌 Fórmula

**Cobertura de Testes = (Casos Executados ÷ Casos Planejados) × 100**

**Cobertura Geral = (228 ÷ 228) × 100 = 100%**

### Resultado

A execução atingiu **100% de cobertura dos casos de teste planejados**, pois todos os 228 casos previstos foram executados.

---

# 2. 🐞 Densidade de Defeitos

A densidade de defeitos permite observar a quantidade de defeitos encontrados em relação ao volume de testes executados.

| Funcionalidade | Testes Executados | Defeitos Registrados | Defeitos por Teste |
|---|---:|---:|---:|
| Autenticação e Login | 48 | 14 | 0,29 |
| Torneios | 59 | 12 | 0,20 |
| Partidas | 13 | 1 | 0,08 |
| Equipes | 41 | 13 | 0,32 |
| Inscrições | 23 | 0 | 0,00 |
| Classificação | 44 | 0 | 0,00 |
| **Total** | **228** | **40** | **0,18** |

### 📌 Fórmula

**Densidade de Defeitos = Defeitos Encontrados ÷ Casos de Teste Executados**

**Densidade Geral = 40 ÷ 228 = 0,18 defeito por caso de teste**

---

# 3. 🐛 Distribuição de Defeitos por Funcionalidade

| Funcionalidade | Defeitos | Percentual do Total |
|---|---:|---:|
| Autenticação e Login | 14 | 35,0% |
| Torneios | 12 | 30,0% |
| Equipes | 13 | 32,5% |
| Partidas | 1 | 2,5% |
| Inscrições | 0 | 0% |
| Classificação | 0 | 0% |
| **Total** | **40** | **100%** |

### 📌 Fórmula

**Percentual de Defeitos = (Defeitos da Funcionalidade ÷ Total de Defeitos) × 100**

A maior concentração de defeitos ocorreu em **Autenticação e Login**, com 14 defeitos registrados, correspondendo a **35,0% do total**.

A funcionalidade de **Equipes** apresentou 13 defeitos, correspondendo a **32,5%**, seguida por **Torneios**, com 12 defeitos e **30,0%** do total.

---

# 4. 🔎 Taxa de Detecção de Defeitos

Esta métrica apresenta a proporção de casos de teste executados que resultaram na identificação de defeitos.

**Casos com defeito identificado:** 40

**Casos de teste executados:** 228

**Taxa de Detecção = (40 ÷ 228) × 100 = 17,5%**

| Métrica | Resultado |
|---|---:|
| Casos executados | 228 |
| Defeitos registrados | 40 |
| Taxa de detecção | **17,5%** |

---

# 5. 🟢 Funcionalidades sem Defeitos

Durante a execução, duas funcionalidades não apresentaram defeitos registrados.

| Funcionalidade | Testes Executados | Defeitos |
|---|---:|---:|
| Inscrições | 23 | 0 |
| Classificação | 44 | 0 |
| **Total** | **67** | **0** |

Foram executados **67 casos de teste** nessas duas funcionalidades sem registro de defeitos durante a execução.

---

# 6. 🔴 Funcionalidades com Defeitos

| Funcionalidade | Testes Executados | Defeitos |
|---|---:|---:|
| Autenticação e Login | 48 | 14 |
| Torneios | 59 | 12 |
| Partidas | 13 | 1 |
| Equipes | 41 | 13 |
| **Total** | **161** | **40** |

As funcionalidades que apresentaram defeitos concentraram os **40 defeitos registrados** durante a execução.

---

# 7. 📊 Resultado Consolidado

| Indicador | Resultado |
|---|---:|
| Total de casos planejados | 228 |
| Total de casos executados | 228 |
| Cobertura de testes | **100%** |
| Total de defeitos registrados | **40** |
| Taxa de detecção de defeitos | **17,5%** |
| Densidade geral de defeitos | **0,18** |
| Funcionalidades sem defeitos | 2 |
| Funcionalidades com defeitos | 4 |

---

# 8. 🤖 Cobertura de Automação

A automação dos testes será realizada em uma etapa posterior do projeto.

Neste momento, os casos de teste foram executados manualmente e a automação ainda não foi iniciada.

Por esse motivo, os indicadores de automação permanecem como métricas planejadas, sem atribuição de valores até que os scripts sejam desenvolvidos e executados.

| Indicador | Situação |
|---|---|
| Casos candidatos à automação | A definir |
| Casos que deverão ser automatizados | A definir |
| Casos já automatizados | 0 |
| Cobertura de automação | A definir |
| Scripts executados | 0 |

### 📌 Métrica planejada

**Cobertura de Automação = (Casos Automatizados ÷ Casos Candidatos à Automação) × 100**

Os valores serão preenchidos após a definição do escopo de automação e implementação dos scripts.

---

# 9. 🔄 Métricas de Automação — Próxima Etapa

Após a conclusão da documentação manual, será realizada uma análise dos casos de teste para definir quais apresentam maior valor para automação.

Entre os critérios que poderão ser utilizados estão:

- Frequência de execução;
- Repetitividade do teste;
- Importância da funcionalidade;
- Presença de regressão;
- Estabilidade do cenário;
- Tempo necessário para execução manual;
- Facilidade de automação;
- Risco associado à funcionalidade.

A métrica de automação será atualizada após a implementação e execução dos primeiros scripts.

---

# 10. 📌 Observações sobre as Métricas

As métricas apresentadas representam os resultados obtidos durante a execução atual dos testes do ArenaCup.

A cobertura de **100%** indica que todos os casos de teste planejados foram executados. Essa cobertura não significa que o sistema esteja livre de defeitos ou que todos os comportamentos possíveis tenham sido avaliados.

Durante a execução foram identificados **40 defeitos**, concentrados principalmente nas funcionalidades de **Autenticação e Login**, **Equipes** e **Torneios**.

As funcionalidades de **Inscrições** e **Classificação** foram executadas integralmente sem registro de defeitos.

As métricas de automação não foram utilizadas para compor os resultados atuais, pois a automação será desenvolvida posteriormente.

---

# 11. ✅ Conclusão

A execução dos testes alcançou **100% de cobertura**, com **228 casos de teste executados**.

Durante a execução foram identificados **40 defeitos**, resultando em uma **taxa de detecção de defeitos de 17,5%** e uma **densidade geral de 0,18 defeito por caso de teste**.

A maior concentração de defeitos ocorreu em **Autenticação e Login**, com 14 defeitos, seguida por **Equipes**, com 13, e **Torneios**, com 12.

A funcionalidade de **Partidas** apresentou 1 defeito, enquanto **Inscrições** e **Classificação** não apresentaram defeitos durante a execução.

A automação dos testes será tratada como uma próxima etapa do projeto, após a análise dos casos executados e definição dos cenários prioritários para automatização.