# 📊 Métricas de Testes — ArenaCup

## 📌 Informações do documento

| **Informação** | **Detalhe** |
|---|---|
| **Projeto** | ArenaCup |
| **Documento** | Métricas de Testes |
| **Base** | ISO/IEC/IEEE 29119-3 |
| **Versão** | 1.1 |
| **Data** | 14/08/2026 |
| **Responsável** | Lúcia Helena de Melo Rosa |

---

# 1. 📈 Cobertura de Testes

A cobertura de testes representa a proporção dos cenários e casos de teste planejados que foram efetivamente executados.

| **ID** | **Funcionalidade** | **Casos de Teste Planejados** | **Casos de Teste Executados** | **Cobertura** |
|---|---|---:|---:|---:|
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

| **Funcionalidade** | **Testes Executados** | **Defeitos Registrados** | **Defeitos por Teste** |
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

| **Funcionalidade** | **Defeitos** | **Percentual do Total** |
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

Esta métrica apresenta a proporção dos casos de teste executados que resultaram na identificação de defeitos.

**Casos com defeito identificado:** 40

**Casos de teste executados:** 228

**Taxa de Detecção = (40 ÷ 228) × 100 = 17,5%**

| **Métrica** | **Resultado** |
|---|---:|
| Casos executados | 228 |
| Defeitos registrados | 40 |
| Taxa de detecção | **17,5%** |

---

# 5. 🟢 Funcionalidades sem Defeitos

Durante a execução, duas funcionalidades não apresentaram defeitos registrados.

| **Funcionalidade** | **Testes Executados** | **Defeitos** |
|---|---:|---:|
| Inscrições | 23 | 0 |
| Classificação | 44 | 0 |
| **Total** | **67** | **0** |

Foram executados **67 casos de teste** nessas duas funcionalidades sem registro de defeitos durante a execução.

---

# 6. 🔴 Funcionalidades com Defeitos

| **Funcionalidade** | **Testes Executados** | **Defeitos** |
|---|---:|---:|
| Autenticação e Login | 48 | 14 |
| Torneios | 59 | 12 |
| Partidas | 13 | 1 |
| Equipes | 41 | 13 |
| **Total** | **161** | **40** |

As funcionalidades que apresentaram defeitos concentraram os **40 defeitos registrados** durante a execução.

---

# 7. 📊 Resultado Consolidado

| **Indicador** | **Resultado** |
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

Após a execução dos testes manuais, foi realizada a seleção e implementação dos casos prioritários para automação Web.

Foram automatizados **22 casos de teste**, distribuídos entre as funcionalidades de **Autenticação/Login** e **Torneios**.

A seleção considerou principalmente:

- fluxo principal;
- validações importantes;
- regras de negócio;
- análise de valor-limite;
- permissões;
- cenários negativos;
- repetitividade e potencial de regressão.

## 🔐 Casos automatizados — Autenticação

| **ID** | **Cenário** | **Motivo da Automação** |
|---|---|---|
| CTN-AUTH-001 | Cadastro com dados válidos | Fluxo principal |
| CTN-AUTH-003 | Cadastro sem e-mail | Validação importante |
| CTN-AUTH-026 | Cadastro com e-mail já existente | Regra de negócio |
| CTN-AUTH-027 | Senha com 5 caracteres | Valor-limite |
| CTN-AUTH-028 | Senha com exatamente 6 caracteres | Valor-limite |
| CTN-AUTH-036 | Login com credenciais válidas | Fluxo principal |
| CTN-AUTH-040 | Login com senha inválida | Credencial inválida |
| CTN-AUTH-041 | Login com e-mail inexistente | Credencial inexistente |
| CTN-AUTH-037 | Login sem e-mail | Validação obrigatória |
| CTN-AUTH-038 | Login sem senha | Validação obrigatória |

**Total de casos automatizados em Autenticação: 10**

## 🏟️ Casos automatizados — Torneios

| **ID** | **Cenário** | **Motivo da Automação** |
|---|---|---|
| CTN-TOUR-001 | Criar torneio com todos os dados válidos | Fluxo principal |
| CTN-TOUR-003 | Criar torneio sem selecionar modalidade | Validação obrigatória |
| CTN-TOUR-025 | Data final anterior à data inicial | Regra de negócio / AVL |
| CTN-TOUR-026 | Data final igual à data inicial | Valor-limite |
| CTN-TOUR-029 | Número máximo de equipes igual a 0 | Regra de negócio / AVL |
| CTN-TOUR-030 | Número máximo de equipes igual a 1 | Valor-limite |
| CTN-TOUR-033 | Número negativo de equipes | Particionamento de equivalência |
| CTN-TOUR-046 | Organizador acessa criação de torneio | Permissão — cenário positivo |
| CTN-TOUR-047 | Participante tenta acessar criação de torneio | Permissão — cenário negativo |
| CTN-TOUR-049 | Editar torneio antes do início | Fluxo principal |
| CTN-TOUR-056 | Tentar editar torneio após o início | Regra de negócio |
| CTN-TOUR-057 | Organizador encerra torneio existente | Fluxo principal |
| CTN-TOUR-059 | Tentar encerrar torneio já encerrado | Cenário negativo |

**Total de casos automatizados em Torneios: 13**

**Total geral de casos automatizados: 23**

---

# 9. 📊 Indicadores de Automação

A automação contemplou **23 casos de teste**, sendo 10 relacionados à autenticação e 13 relacionados a torneios.

| **Indicador** | **Resultado** |
|---|---:|
| Casos de teste executados manualmente | 228 |
| Casos selecionados para automação | 23 |
| Casos automatizados | **23** |
| Scripts automatizados | **23** |
| Cobertura dos casos selecionados para automação | **100%** |
| Funcionalidades contempladas | **2** |
| Autenticação/Login automatizados | **10** |
| Torneios automatizados | **13** |

### 📌 Fórmula

**Cobertura de Automação dos Casos Selecionados = (Casos Automatizados ÷ Casos Selecionados para Automação) × 100**

**Cobertura = (23 ÷ 23) × 100 = 100%**

### 📌 Observação

A cobertura de automação de **100%** refere-se aos casos selecionados como candidatos prioritários para automação neste ciclo.

Isso não significa que 100% dos 228 casos de teste do projeto estejam automatizados.

Atualmente, **23 dos 228 casos executados possuem automação**, correspondendo a aproximadamente **10,1% do conjunto total de casos de teste**.

**Cobertura em relação ao total de casos = (23 ÷ 228) × 100 ≈ 10,1%**

---

# 10. 🧪 Distribuição dos Casos Automatizados

| **Funcionalidade** | **Casos Totais Executados** | **Casos Automatizados** | **Percentual Automatizado da Funcionalidade** |
|---|---:|---:|---:|
| Autenticação e Login | 48 | 10 | 20,8% |
| Torneios | 59 | 13 | 22,0% |
| Partidas | 13 | 0 | 0% |
| Equipes | 41 | 0 | 0% |
| Inscrições | 23 | 0 | 0% |
| Classificação | 44 | 0 | 0% |
| **Total** | **228** | **23** | **10,1%** |

---

# 11. 🔄 Critérios Utilizados para Seleção da Automação

Os casos automatizados foram selecionados considerando principalmente:

- **Fluxos principais:** cenários essenciais para o funcionamento das funcionalidades;
- **Validações:** situações que precisam ser verificadas repetidamente;
- **Regras de negócio:** comportamentos que devem permanecer consistentes;
- **Valores-limite:** cenários relacionados aos limites definidos pelos requisitos;
- **Cenários negativos:** entradas inválidas e comportamentos de rejeição;
- **Permissões:** validação dos diferentes perfis de usuário;
- **Regressão:** cenários com potencial de serem reutilizados após alterações;
- **Repetitividade:** casos que apresentam maior benefício quando executados automaticamente.

A automação foi utilizada como complemento aos testes manuais, mantendo os testes exploratórios e demais técnicas manuais como parte importante da estratégia de qualidade.

---

# 12. 📌 Observações sobre as Métricas

As métricas apresentadas representam os resultados obtidos durante a execução dos testes do ArenaCup e a etapa posterior de automação.

A cobertura de **100% dos casos planejados** indica que todos os 228 casos previstos foram executados manualmente.

Essa cobertura não significa que o sistema esteja livre de defeitos ou que todos os comportamentos possíveis tenham sido avaliados.

Durante a execução foram identificados **40 defeitos**, concentrados principalmente nas funcionalidades de **Autenticação e Login**, **Equipes** e **Torneios**.

As funcionalidades de **Inscrições** e **Classificação** foram executadas integralmente sem registro de defeitos.

Posteriormente, foram selecionados e automatizados **23 casos de teste**, sendo:

- **10 casos de Autenticação/Login**;
- **13 casos de Torneios**.

A automação atingiu **100% de cobertura dentro do conjunto de casos selecionados para automação**.

Em relação ao conjunto total de 228 casos, **23 estão automatizados**, representando aproximadamente **10,1%** da suíte total de testes.

---

# 13. 📈 Resumo Geral das Métricas

| **Indicador** | **Resultado** |
|---|---:|
| Casos planejados | **228** |
| Casos executados | **228** |
| Cobertura de execução | **100%** |
| Defeitos registrados | **40** |
| Taxa de detecção de defeitos | **17,5%** |
| Densidade geral de defeitos | **0,18** |
| Funcionalidades sem defeitos | **2** |
| Funcionalidades com defeitos | **4** |
| Casos selecionados para automação | **23** |
| Casos automatizados | **23** |
| Cobertura dos casos selecionados para automação | **100%** |
| Cobertura de automação sobre o total de casos | **10,1%** |
| Casos automatizados em Autenticação | **10** |
| Casos automatizados em Torneios | **13** |

---

# 14. ✅ Conclusão

A execução dos testes alcançou **100% de cobertura**, com **228 casos de teste executados**.

Durante a execução foram identificados **40 defeitos**, resultando em uma **taxa de detecção de defeitos de 17,5%** e uma **densidade geral de 0,18 defeito por caso de teste**.

A maior concentração de defeitos ocorreu em **Autenticação e Login**, com 14 defeitos, seguida por **Equipes**, com 13, e **Torneios**, com 12.

A funcionalidade de **Partidas** apresentou 1 defeito, enquanto **Inscrições** e **Classificação** não apresentaram defeitos durante a execução.

Após a etapa de execução manual, foram selecionados **23 casos de teste prioritários para automação**, sendo **10 de Autenticação/Login** e **13 de Torneios**.

Todos os 23 casos selecionados foram automatizados, resultando em **100% de cobertura dentro do conjunto selecionado para automação**.

Considerando o conjunto completo de 228 casos de teste, a automação atualmente representa aproximadamente **10,1% da suíte total**.

A automação complementa os testes manuais realizados no projeto, permitindo a reutilização dos cenários automatizados em futuras execuções de regressão e contribuindo para a avaliação contínua das funcionalidades de maior prioridade.