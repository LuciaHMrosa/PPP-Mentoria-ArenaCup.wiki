# 🧪 Relatório Final de Testes — ArenaCup

## 📋 Informações do Documento

| **Informação** | **Detalhe** |
|---|---|
| **Projeto** | ArenaCup — Sistema Web de Gerenciamento de Torneios |
| **Documento** | Relatório Final de Testes |
| **Base** | ISO/IEC/IEEE 29119 |
| **Versão** | 1.1 |
| **Data** | 14/08/2026 |
| **Responsável** | Lúcia Helena de Melo Rosa |

---

# 🎯 1. Objetivo

Apresentar os resultados finais da execução dos testes funcionais realizados no sistema ArenaCup, consolidando a cobertura dos testes, os defeitos identificados, as funcionalidades avaliadas e a situação geral da qualidade do sistema ao final da execução.

Este relatório também consolida a etapa de automação realizada após a execução dos testes manuais, relacionando os casos selecionados para automação aos resultados obtidos no projeto.

---

# 🔎 2. Escopo

Foram avaliadas as seguintes funcionalidades:

- 🔐 Autenticação e Login
- 🏆 Torneios
- ⚽ Partidas
- 👥 Equipes
- 📝 Inscrições
- 🏅 Classificação

Os testes foram realizados na aplicação Web ArenaCup.

A execução inicial foi realizada predominantemente de forma manual, complementada posteriormente pela automação de casos prioritários das funcionalidades de Autenticação/Login e Torneios.

---

# 📊 3. Resumo Geral da Execução

| **Indicador** | **Resultado** |
|---|---:|
| **Casos/Cenários planejados** | 228 |
| **Casos/Cenários executados** | 228 |
| **Casos não executados** | 0 |
| **Cobertura de execução** | 🟢 100% |
| **Defeitos encontrados** | 🔴 40 |

### Distribuição por funcionalidade

| **Funcionalidade** | **Casos/Cenários** | **Executados** | **Defeitos** |
|---|---:|---:|---:|
| 🔐 Autenticação e Login | 48 | 48 | 🔴 14 |
| 🏆 Torneios | 59 | 59 | 🔴 12 |
| ⚽ Partidas | 13 | 13 | 🔴 1 |
| 👥 Equipes | 41 | 41 | 🔴 13 |
| 📝 Inscrições | 23 | 23 | 🟢 0 |
| 🏅 Classificação | 44 | 44 | 🟢 0 |
| **TOTAL** | **228** | **228** | **🔴 40** |

A cobertura de execução foi de **100%**, pois todos os 228 casos/cenários planejados foram executados.

---

# 🔐 4. Resultados por Funcionalidade

## 🔐 4.1 Autenticação e Login

**48 casos/cenários executados**  
**14 defeitos encontrados**

Os defeitos identificados estão relacionados principalmente a:

- Validação de nomes;
- Espaços em campos;
- Caracteres especiais;
- Limites de caracteres;
- Validação de e-mails;
- Diferenciação entre letras maiúsculas e minúsculas no login;
- Tratamento de espaços em e-mails;
- Validação de senhas.

Os defeitos foram registrados seguindo o padrão de identificação **BUG-AUTH-XXX**.

### 🤖 Casos automatizados

Foram selecionados e automatizados 10 cenários prioritários:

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

**Total automatizado em Autenticação/Login: 10 casos.**

---

## 🏆 4.2 Torneios

**59 casos/cenários executados**  
**12 defeitos encontrados**

Os problemas encontrados envolveram principalmente:

- Validação do nome do torneio;
- Limites de caracteres;
- Espaços nas extremidades;
- Valores compostos apenas por números;
- Caracteres especiais;
- Validação do campo Local;
- Comportamento de campos com entradas excessivamente longas;
- Controle de estado de torneios já encerrados.

### 🤖 Casos automatizados

Foram selecionados e automatizados 13 cenários prioritários:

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

**Total automatizado em Torneios: 13 casos.**

---

## ⚽ 4.3 Partidas

**13 casos/cenários executados**  
**1 defeito encontrado**

Defeito identificado:

**CTN-PAR-006 — Gerar partidas respeitando o período definido para o torneio**

Foi identificado que o sistema permite a geração de partidas para datas posteriores ao período definido para o torneio.

---

## 👥 4.4 Equipes

**41 casos/cenários executados**  
**13 defeitos encontrados**

Os problemas envolveram:

- Validação do nome da equipe;
- Números e caracteres especiais;
- Espaços nas extremidades;
- Limites mínimo e máximo de caracteres;
- Tratamento de acentos;
- Validação do nome do capitão;
- Quantidade excessivamente grande de jogadores;
- Unicidade do nome da equipe durante edição.

---

## 📝 4.5 Inscrições

**23 casos/cenários executados**  
**Nenhum defeito registrado.**

🟢 **Cobertura de execução: 100%**

Não foram identificados comportamentos classificados como defeitos durante a execução dos casos de teste dessa funcionalidade.

---

## 🏅 4.6 Classificação

**44 casos/cenários executados**  
**Nenhum defeito registrado.**

🟢 **Cobertura de execução: 100%**

Não foram identificados comportamentos classificados como defeitos durante a execução dos casos de teste dessa funcionalidade.

---

# 📈 5. Métricas

## 📊 5.1 Cobertura de Execução

**Fórmula:**

Cobertura de Execução = (Casos Executados / Casos Planejados) × 100

**Resultado:**

(228 / 228) × 100 = **100%**

🟢 **Cobertura de execução: 100%**

---

## 🐞 5.2 Taxa de Casos com Defeitos

Considerando os 40 casos/cenários associados aos defeitos identificados:

Taxa de Casos com Defeitos = (40 / 228) × 100

**Resultado aproximado: 17,54%**

Essa métrica representa a proporção de casos/cenários que resultaram na identificação de defeitos durante a execução.

---

## 📊 5.3 Distribuição dos Defeitos

| **Funcionalidade** | **Defeitos** | **Percentual** |
|---|---:|---:|
| 🔐 Autenticação e Login | 14 | 35% |
| 🏆 Torneios | 12 | 30% |
| ⚽ Partidas | 1 | 2,5% |
| 👥 Equipes | 13 | 32,5% |
| 📝 Inscrições | 0 | 0% |
| 🏅 Classificação | 0 | 0% |
| **TOTAL** | **40** | **100%** |

---

## 📋 5.4 Casos sem Defeitos Identificados

| **Indicador** | **Quantidade** |
|---|---:|
| Casos executados | 228 |
| Casos associados a defeitos | 40 |
| Casos sem defeitos identificados | 188 |

Essa informação representa os casos executados que não resultaram nos 40 defeitos registrados. Isso não significa que esses casos estejam definitivamente livres de qualquer problema ou risco.

---

# 🤖 6. Automação de Testes

Após a execução dos testes manuais, foi realizada a análise dos casos de teste para identificar aqueles com maior potencial de automação.

Foram selecionados **23 casos de teste** para automação, distribuídos entre:

- 🔐 Autenticação/Login: 10 casos;
- 🏆 Torneios: 13 casos.

Todos os 23 casos selecionados foram efetivamente automatizados.

A seleção considerou:

- Fluxos principais;
- Validações importantes;
- Regras de negócio;
- Valores-limite;
- Cenários negativos;
- Permissões;
- Repetitividade;
- Potencial de regressão.

### 📊 Resultado da Automação

| **Indicador** | **Resultado** |
|---|---:|
| Casos selecionados para automação | 23 |
| Casos automatizados | **23** |
| Casos não automatizados dentro do escopo selecionado | 0 |
| Cobertura do escopo selecionado | **100%** |
| Casos automatizados em Autenticação/Login | 10 |
| Casos automatizados em Torneios | 13 |

### 📌 Cobertura de Automação do Escopo Selecionado

**Cobertura = (Casos Automatizados ÷ Casos Selecionados) × 100**

**Cobertura = (23 ÷ 23) × 100 = 100%**

Portanto, o escopo definido para automação foi concluído integralmente.

### 📌 Cobertura de Automação sobre a Suíte Total

Considerando os 228 casos/cenários executados:

**Cobertura = (23 ÷ 228) × 100 ≈ 10,1%**

Assim, **23 dos 228 casos/cenários possuem automação**, correspondendo a aproximadamente **10,1% da suíte total de testes**.

---

# 🧪 7. Distribuição dos Casos Automatizados

| **Funcionalidade** | **Casos Totais Executados** | **Casos Automatizados** | **Percentual Automatizado da Funcionalidade** |
|---|---:|---:|---:|
| 🔐 Autenticação e Login | 48 | 10 | 20,8% |
| 🏆 Torneios | 59 | 13 | 22,0% |
| ⚽ Partidas | 13 | 0 | 0% |
| 👥 Equipes | 41 | 0 | 0% |
| 📝 Inscrições | 23 | 0 | 0% |
| 🏅 Classificação | 44 | 0 | 0% |
| **TOTAL** | **228** | **23** | **10,1%** |

---

# ⚠️ 8. Principais Riscos Identificados

Durante a execução dos testes foram identificados riscos relacionados principalmente a:

- Falhas de validação de entrada;
- Ausência ou inconsistência de limites de caracteres;
- Aceitação de valores inválidos;
- Tratamento inadequado de espaços;
- Problemas de normalização de dados;
- Inconsistências no controle de estado;
- Problemas de usabilidade e apresentação da interface;
- Falhas relacionadas à integridade das regras de negócio;
- Possibilidade de regressão em funcionalidades que apresentaram defeitos.

Os resultados reforçam a necessidade de retestes e testes de regressão após eventuais correções.

---

# 📌 9. Situação Final dos Testes

| **Indicador** | **Resultado** |
|---|---:|
| 📋 Casos/Cenários planejados | 228 |
| ▶️ Casos/Cenários executados | 228 |
| 📊 Cobertura de execução | 🟢 100% |
| ⏳ Casos/Cenários não executados | 0 |
| 🐞 Defeitos encontrados | 🔴 40 |
| 🔴 Funcionalidades com defeitos | 4 |
| 🟢 Funcionalidades sem defeitos registrados | 2 |
| 🤖 Casos selecionados para automação | 23 |
| 🤖 Casos automatizados | 23 |
| 📊 Cobertura do escopo de automação | 🟢 100% |
| 📈 Cobertura de automação sobre a suíte total | 10,1% |

A execução dos testes foi concluída integralmente.

Entretanto, a identificação de **40 defeitos** demonstra que o sistema ainda apresenta pontos que precisam ser analisados e corrigidos.

A etapa de automação também foi concluída dentro do escopo definido, com **23 casos automatizados**.

---

# 📝 10. Conclusão

A execução dos testes funcionais do ArenaCup foi concluída com **100% de cobertura dos casos planejados**, totalizando **228 casos/cenários executados**.

Durante a execução foram identificados **40 defeitos**, distribuídos principalmente entre as funcionalidades de **Autenticação e Login, Torneios e Equipes**.

A funcionalidade de **Partidas** apresentou um defeito relacionado à geração de partidas fora do período definido para o torneio.

As funcionalidades de **Inscrições e Classificação** foram executadas integralmente sem registro de defeitos.

Apesar da cobertura completa de execução, os resultados demonstram a existência de problemas relevantes, principalmente relacionados à validação de dados, regras de negócio, tratamento de entradas inválidas e consistência da interface.

Após a execução manual, foram selecionados **23 casos prioritários para automação**, sendo:

- **10 casos de Autenticação/Login**;
- **13 casos de Torneios**.

Todos os 23 casos selecionados foram automatizados, resultando em **100% de cobertura dentro do escopo definido para automação**.

Considerando toda a suíte de 228 casos/cenários, os 23 casos automatizados representam aproximadamente **10,1% da suíte total**.

Dessa forma, os resultados obtidos representam uma avaliação da qualidade atual do sistema e não uma certificação de que o sistema está livre de defeitos.

Os defeitos identificados foram documentados individualmente e devem ser utilizados como base para futuras correções, retestes e testes de regressão.

---

# 🚀 11. Recomendações

- 🔧 Corrigir os defeitos identificados;
- 🔄 Realizar retestes dos defeitos corrigidos;
- 🧪 Executar testes de regressão nas funcionalidades afetadas;
- 🤖 Utilizar os testes automatizados existentes nas futuras execuções de regressão;
- 🎯 Ampliar gradualmente a automação para outros cenários prioritários;
- ✅ Reavaliar as regras de validação dos campos;
- 🔁 Reexecutar os testes após as correções;
- 📊 Atualizar as métricas após uma nova rodada de execução;
- 🔗 Manter a rastreabilidade entre requisitos, cenários, casos de teste e defeitos;
- 🧪 Manter os testes exploratórios como complemento aos testes estruturados e automatizados.

---

# 📌 12. Considerações Finais

O ciclo de testes permitiu avaliar as principais funcionalidades do ArenaCup, identificar **40 defeitos** e alcançar **100% de execução dos casos planejados**.

A automação dos **23 casos prioritários** representa uma evolução do processo de testes, permitindo que cenários importantes sejam reutilizados em futuras execuções, especialmente em atividades de regressão.

Os resultados devem ser interpretados considerando o escopo, o ambiente local, o armazenamento dos dados em memória e as demais limitações definidas na Estratégia e no Plano de Testes.

O relatório poderá ser atualizado caso sejam realizados novos ciclos de correção, reteste, regressão ou expansão da automação.