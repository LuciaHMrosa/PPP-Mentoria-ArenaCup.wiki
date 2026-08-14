# 🔗 Matriz de Rastreabilidade — ArenaCup

## 📋 Informações do Documento

| **Campo** | **Informação** |
|---|---|
| **Projeto** | ArenaCup |
| **Documento** | Matriz de Rastreabilidade |
| **Base** | ISO/IEC/IEEE 29119-3 |
| **Versão** | 1.3 |
| **Data** | 14/08/2026 |
| **Responsável** | Lúcia Helena de Melo Rosa |

---

## 🎯 Objetivo

A Matriz de Rastreabilidade tem como objetivo estabelecer a relação entre os requisitos do sistema ArenaCup, os cenários de teste, os casos de teste, a execução dos testes e os defeitos identificados.

A partir da implementação da automação dos testes Web, a matriz também passa a registrar quais cenários foram selecionados para automação e quais funcionalidades possuem cobertura automatizada.

A matriz permite acompanhar:

- cobertura dos requisitos;
- cobertura dos cenários e casos de teste;
- execução dos testes;
- defeitos identificados;
- cenários automatizados;
- relação entre casos de teste e scripts de automação.

A rastreabilidade deverá ser mantida entre:

**Requisito → Cenário de Teste → Caso de Teste → Execução → Automação → Defeito**

---

# 📊 Rastreabilidade por Requisito

| **Requisito** | **Descrição** | **Cenários/Casos Relacionados** | **Resultado** | **Defeito** | **Automação** |
|---|---|---|---|---|---|
| RF01 | Cadastro de Usuário | CT-AUTH-011, CT-AUTH-012, CT-AUTH-016, CT-AUTH-017, CT-AUTH-023, CT-AUTH-024, CT-AUTH-025, CT-AUTH-030, CT-AUTH-032, CT-AUTH-035 | 🔴 Reprovado | BUG-AUTH | 🟢 Parcial |
| RF02 | Login | CT-AUTH-043, CT-AUTH-045, CT-AUTH-047, CT-AUTH-048 | 🔴 Reprovado | BUG-AUTH | 🟢 Parcial |
| RF04 | Criação de Torneio | CT-TOUR-015, CT-TOUR-017, CT-TOUR-018, CT-TOUR-019, CT-TOUR-020, CT-TOUR-036, CT-TOUR-040, CT-TOUR-042, CT-TOUR-043, CT-TOUR-044, CT-TOUR-045 | 🔴 Reprovado | BUG-TOUR | 🟢 Parcial |
| RF06 | Encerramento de Torneio | CT-TOUR-059 | 🔴 Reprovado | BUG-TOUR-059 | 🟢 Sim |
| RF07 | Criação de Equipe | CT-TEAM-010, CT-TEAM-011, CT-TEAM-012, CT-TEAM-014, CT-TEAM-015 | 🔴 Reprovado | BUG-TEAM | ⚪ Não |
| RN08 | Unicidade do nome da equipe | CT-TEAM-020, CT-TEAM-039 | 🔴 Reprovado | BUG-TEAM | ⚪ Não |
| RN09 | Validação do Capitão | CT-TEAM-023, CT-TEAM-024, CT-TEAM-026, CT-TEAM-027, CT-TEAM-028 | 🔴 Reprovado | BUG-TEAM | ⚪ Não |
| RN10 | Quantidade de jogadores | CT-TEAM-036 | 🔴 Reprovado | BUG-TEAM-036 | ⚪ Não |
| RF14 | Geração de Partidas | CTN-PAR-006 | 🔴 Reprovado | BUG-PAR-006 | ⚪ Não |

---

# 🤖 Cenários Selecionados para Automação

A automação foi implementada utilizando **Playwright** para execução dos testes Web.

A seleção dos cenários considerou principalmente:

- fluxos principais;
- validações importantes;
- regras de negócio;
- valores-limite;
- controle de acesso;
- cenários negativos;
- fluxos que podem ser reutilizados em testes de regressão;
- comportamentos estáveis e repetitivos.

---

## 🔐 Autenticação e Login

Os seguintes cenários foram automatizados:

| **ID** | **Cenário** | **Motivo da Automação** | **Status** |
|---|---|---|---|
| CTN-AUTH-001 | Cadastro com dados válidos | Fluxo principal | 🟢 Automatizado |
| CTN-AUTH-003 | Cadastro sem e-mail | Validação importante | 🟢 Automatizado |
| CTN-AUTH-026 | Cadastro com e-mail já existente | Regra de negócio | 🟢 Automatizado |
| CTN-AUTH-027 | Senha com 5 caracteres | Valor-limite | 🟢 Automatizado |
| CTN-AUTH-028 | Senha com exatamente 6 caracteres | Valor-limite | 🟢 Automatizado |
| CTN-AUTH-036 | Login com credenciais válidas | Fluxo principal | 🟢 Automatizado |
| CTN-AUTH-040 | Login com senha inválida | Credencial inválida | 🟢 Automatizado |
| CTN-AUTH-041 | Login com e-mail inexistente | Credencial inexistente | 🟢 Automatizado |
| CTN-AUTH-037 | Login sem e-mail | Validação obrigatória | 🟢 Automatizado |
| CTN-AUTH-038 | Login sem senha | Validação obrigatória | 🟢 Automatizado |

**Total de cenários de autenticação automatizados: 10**

---

## 🏟️ Torneios

Os seguintes cenários foram automatizados:

| **ID** | **Cenário** | **Motivo da Automação** | **Status** |
|---|---|---|---|
| CTN-TOUR-001 | Criar torneio com todos os dados válidos | Fluxo principal | 🟢 Automatizado |
| CTN-TOUR-003 | Criar torneio sem selecionar modalidade | Validação obrigatória | 🟢 Automatizado |
| CTN-TOUR-025 | Data final anterior à data inicial | Regra de negócio / AVL | 🟢 Automatizado |
| CTN-TOUR-026 | Data final igual à data inicial | Valor-limite | 🟢 Automatizado |
| CTN-TOUR-029 | Número máximo de equipes igual a 0 | Regra de negócio / AVL | 🟢 Automatizado |
| CTN-TOUR-030 | Número máximo de equipes igual a 1 | Valor-limite | 🟢 Automatizado |
| CTN-TOUR-033 | Número negativo de equipes | Particionamento de equivalência | 🟢 Automatizado |
| CTN-TOUR-046 | Organizador acessa criação de torneio | Permissão — cenário positivo | 🟢 Automatizado |
| CTN-TOUR-047 | Participante tenta acessar criação de torneio | Permissão — cenário negativo | 🟢 Automatizado |
| CTN-TOUR-049 | Editar torneio antes do início | Fluxo principal | 🟢 Automatizado |
| CTN-TOUR-056 | Tentar editar torneio após o início | Regra de negócio | 🟢 Automatizado |
| CTN-TOUR-057 | Organizador encerra torneio existente | Fluxo principal | 🟢 Automatizado |
| CTN-TOUR-059 | Tentar encerrar torneio já encerrado | Cenário negativo | 🟢 Automatizado |

**Total de cenários de torneios automatizados: 13**

---

# 📊 Resumo da Automação

| **Funcionalidade** | **Cenários Automatizados** |
|---|---:|
| 🔐 Autenticação / Login | 10 |
| 🏟️ Torneios | 13 |
| 👥 Equipes | 0 |
| ⚽ Partidas | 0 |
| 📝 Inscrições | 0 |
| 🏆 Classificação | 0 |
| **Total** | **23** |

Atualmente, **23 cenários de teste foram automatizados** utilizando Playwright.

A automação está concentrada inicialmente nas funcionalidades de **Autenticação/Login e Torneios**, por apresentarem fluxos importantes, validações, regras de negócio, valores-limite e cenários de controle de acesso que podem ser reutilizados em execuções futuras e testes de regressão.

---

# 🧪 Rastreabilidade dos Defeitos

## 🔐 Autenticação e Login

| **Cenário** | **Caso de Teste** | **Resultado** | **Defeito Relacionado** | **Automação** |
|---|---|---|---|---|
| CTN-AUTH-011 | CT-AUTH-011 | 🔴 Reprovado | BUG-AUTH-011 | ⚪ Não |
| CTN-AUTH-012 | CT-AUTH-012 | 🔴 Reprovado | BUG-AUTH-012 | ⚪ Não |
| CTN-AUTH-016 | CT-AUTH-016 | 🔴 Reprovado | BUG-AUTH-016 | ⚪ Não |
| CTN-AUTH-017 | CT-AUTH-017 | 🔴 Reprovado | BUG-AUTH-017 | ⚪ Não |
| CTN-AUTH-023 | CT-AUTH-023 | 🔴 Reprovado | BUG-AUTH-023 | ⚪ Não |
| CTN-AUTH-024 | CT-AUTH-024 | 🔴 Reprovado | BUG-AUTH-024 | ⚪ Não |
| CTN-AUTH-025 | CT-AUTH-025 | 🔴 Reprovado | BUG-AUTH-025 | ⚪ Não |
| CTN-AUTH-030 | CT-AUTH-030 | 🔴 Reprovado | BUG-AUTH-030 | ⚪ Não |
| CTN-AUTH-032 | CT-AUTH-032 | 🔴 Reprovado | BUG-AUTH-032 | ⚪ Não |
| CTN-AUTH-035 | CT-AUTH-035 | 🔴 Reprovado | BUG-AUTH-035 | ⚪ Não |
| CTN-AUTH-043 | CT-AUTH-043 | 🔴 Reprovado | BUG-AUTH-043 | ⚪ Não |
| CTN-AUTH-045 | CT-AUTH-045 | 🔴 Reprovado | BUG-AUTH-045 | ⚪ Não |
| CTN-AUTH-047 | CT-AUTH-047 | 🔴 Reprovado | BUG-AUTH-047 | ⚪ Não |
| CTN-AUTH-048 | CT-AUTH-048 | 🔴 Reprovado | BUG-AUTH-048 | ⚪ Não |

**Total de defeitos identificados: 14**

Os cenários automatizados de autenticação fazem parte da cobertura automatizada, porém a relação acima representa os defeitos identificados durante a execução dos testes documentados.

---

## 🏟️ Torneios

| **Cenário** | **Caso de Teste** | **Resultado** | **Defeito Relacionado** | **Automação** |
|---|---|---|---|---|
| CTN-TOUR-015 | CT-TOUR-015 | 🔴 Reprovado | BUG-TOUR-015 | ⚪ Não |
| CTN-TOUR-017 | CT-TOUR-017 | 🔴 Reprovado | BUG-TOUR-017 | ⚪ Não |
| CTN-TOUR-018 | CT-TOUR-018 | 🔴 Reprovado | BUG-TOUR-018 | ⚪ Não |
| CTN-TOUR-019 | CT-TOUR-019 | 🔴 Reprovado | BUG-TOUR-019 | ⚪ Não |
| CTN-TOUR-020 | CT-TOUR-020 | 🔴 Reprovado | BUG-TOUR-020 | ⚪ Não |
| CTN-TOUR-036 | CT-TOUR-036 | 🔴 Reprovado | BUG-TOUR-036 | ⚪ Não |
| CTN-TOUR-040 | CT-TOUR-040 | 🔴 Reprovado | BUG-TOUR-040 | ⚪ Não |
| CTN-TOUR-042 | CT-TOUR-042 | 🔴 Reprovado | BUG-TOUR-042 | ⚪ Não |
| CTN-TOUR-043 | CT-TOUR-043 | 🔴 Reprovado | BUG-TOUR-043 | ⚪ Não |
| CTN-TOUR-044 | CT-TOUR-044 | 🔴 Reprovado | BUG-TOUR-044 | ⚪ Não |
| CTN-TOUR-045 | CT-TOUR-045 | 🔴 Reprovado | BUG-TOUR-045 | ⚪ Não |
| CTN-TOUR-059 | CT-TOUR-059 | 🔴 Reprovado | BUG-TOUR-059 | 🟢 Automatizado |

**Total de defeitos identificados: 12**

---

## ⚽ Partidas

| **Cenário** | **Caso de Teste** | **Resultado** | **Defeito Relacionado** | **Automação** |
|---|---|---|---|---|
| CTN-PAR-006 | CTN-PAR-006 | 🔴 Reprovado | BUG-PAR-006 | ⚪ Não |

**Total de defeitos identificados: 1**

---

## 👥 Equipes

| **Cenário** | **Caso de Teste** | **Resultado** | **Defeito Relacionado** | **Automação** |
|---|---|---|---|---|
| CTN-TEAM-010 | CT-TEAM-010 | 🔴 Reprovado | BUG-TEAM-010 | ⚪ Não |
| CTN-TEAM-011 | CT-TEAM-011 | 🔴 Reprovado | BUG-TEAM-011 | ⚪ Não |
| CTN-TEAM-012 | CT-TEAM-012 | 🔴 Reprovado | BUG-TEAM-012 | ⚪ Não |
| CTN-TEAM-014 | CT-TEAM-014 | 🔴 Reprovado | BUG-TEAM-014 | ⚪ Não |
| CTN-TEAM-015 | CT-TEAM-015 | 🔴 Reprovado | BUG-TEAM-015 | ⚪ Não |
| CTN-TEAM-020 | CT-TEAM-020 | 🔴 Reprovado | BUG-TEAM-020 | ⚪ Não |
| CTN-TEAM-023 | CT-TEAM-023 | 🔴 Reprovado | BUG-TEAM-023 | ⚪ Não |
| CTN-TEAM-024 | CT-TEAM-024 | 🔴 Reprovado | BUG-TEAM-024 | ⚪ Não |
| CTN-TEAM-026 | CT-TEAM-026 | 🔴 Reprovado | BUG-TEAM-026 | ⚪ Não |
| CTN-TEAM-027 | CT-TEAM-027 | 🔴 Reprovado | BUG-TEAM-027 | ⚪ Não |
| CTN-TEAM-028 | CT-TEAM-028 | 🔴 Reprovado | BUG-TEAM-028 | ⚪ Não |
| CTN-TEAM-036 | CT-TEAM-036 | 🔴 Reprovado | BUG-TEAM-036 | ⚪ Não |
| CTN-TEAM-039 | CT-TEAM-039 | 🔴 Reprovado | BUG-TEAM-039 | ⚪ Não |

**Total de defeitos identificados: 13**

---

# 📊 Visão Consolidada da Execução

| **Funcionalidade** | **Casos/Cenários Planejados** | **Executados** | **Cobertura de Execução** | **Defeitos Encontrados** | **Automatizados** |
|---|---:|---:|---:|---:|---:|
| Autenticação/Login | 48 | 48 | 100% | 14 | 10 |
| Torneios | 59 | 59 | 100% | 12 | 13 |
| Partidas | 13 | 13 | 100% | 1 | 0 |
| Equipes | 41 | 41 | 100% | 13 | 0 |
| Inscrições | 23 | 23 | 100% | 0 | 0 |
| Classificação | 44 | 44 | 100% | 0 | 0 |
| **Total** | **228** | **228** | **100%** | **40** | **23** |

### 📈 Cobertura de Automação

Considerando os **228 casos/cenários** do conjunto atual:

- **23 cenários automatizados**
- **205 cenários não automatizados**
- **10,1% de cobertura de automação**
- **100% de cobertura de execução dos testes planejados**

A cobertura de automação representa a proporção dos cenários selecionados que possuem implementação automatizada, não substituindo a cobertura funcional obtida pelos testes manuais.

---

# 🤖 Distribuição da Automação

| **Funcionalidade** | **Total de Cenários** | **Automatizados** | **Cobertura de Automação** |
|---|---:|---:|---:|
| Autenticação/Login | 48 | 10 | 20,8% |
| Torneios | 59 | 13 | 22,0% |
| Partidas | 13 | 0 | 0% |
| Equipes | 41 | 0 | 0% |
| Inscrições | 23 | 0 | 0% |
| Classificação | 44 | 0 | 0% |
| **Total** | **228** | **23** | **10,1%** |

---

# ⚠️ Observação sobre a Consolidação

A cobertura de execução e a cobertura de automação são indicadores diferentes.

A **cobertura de execução** representa os cenários e casos de teste que foram efetivamente executados.

A **cobertura de automação** representa os cenários que possuem scripts automatizados implementados.

Portanto, um cenário pode estar:

- executado manualmente e não automatizado;
- executado manualmente e também automatizado;
- automatizado para futuras execuções de regressão;
- ainda não automatizado.

A automação implementada não elimina a necessidade dos testes manuais, especialmente dos testes exploratórios e das avaliações que dependem de investigação do comportamento da aplicação.

---

# 📌 Resumo da Rastreabilidade

- **228 casos/cenários planejados**
- **228 casos/cenários executados**
- **100% de cobertura de execução**
- **40 defeitos registrados durante os testes**
- **188 casos/cenários sem defeito registrado**
- **23 cenários automatizados**
- **205 cenários não automatizados**
- **10,1% de cobertura de automação**
- **10 cenários de Autenticação/Login automatizados**
- **13 cenários de Torneios automatizados**
- Todos os defeitos identificados possuem rastreabilidade para o respectivo caso de teste.
- Os cenários selecionados para automação possuem rastreabilidade para seus respectivos casos de teste e requisitos.

## 🔄 Próxima Etapa

A cobertura de automação poderá ser ampliada conforme novos fluxos forem considerados estáveis e relevantes para regressão.

Os scripts automatizados deverão permanecer versionados no repositório GitHub e poderão ser reutilizados em futuras execuções de regressão.

A matriz deverá ser atualizada sempre que novos cenários forem automatizados, novos defeitos forem identificados ou houver alteração relevante nos requisitos e casos de teste.