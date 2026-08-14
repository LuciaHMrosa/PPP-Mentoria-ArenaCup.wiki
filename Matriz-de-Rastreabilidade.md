# 🔗 Matriz de Rastreabilidade — ArenaCup

## 📋 Informações do Documento

| **Campo** | **Informação** |
|---|---|
| **Projeto** | ArenaCup |
| **Documento** | Matriz de Rastreabilidade |
| **Base** | ISO/IEC/IEEE 29119-3 |
| **Versão** | 1.0 |
| **Data** | 13/08/2026 |
| **Responsável** | Lúcia Helena de Melo Rosa |

---

## 🎯 Objetivo

A Matriz de Rastreabilidade tem como objetivo estabelecer a relação entre os requisitos do sistema ArenaCup, os cenários de teste e os casos de teste elaborados para verificar o comportamento das funcionalidades.

A matriz permite acompanhar a cobertura do escopo de testes, identificar a relação entre requisitos e testes executados e facilitar a identificação dos defeitos encontrados durante a execução.

---

# 📊 Rastreabilidade por Requisito

| **Requisito** | **Descrição** | **Cenários/Casos Relacionados** | **Resultado** | **Defeito** |
|---|---|---|---|---|
| RF01 | Cadastro de Usuário | CT-AUTH-011, CT-AUTH-012, CT-AUTH-016, CT-AUTH-017, CT-AUTH-023, CT-AUTH-024, CT-AUTH-025, CT-AUTH-030, CT-AUTH-032, CT-AUTH-035 | 🔴 Reprovado | BUG-AUTH |
| RF02 | Login | CT-AUTH-043, CT-AUTH-045, CT-AUTH-047, CT-AUTH-048 | 🔴 Reprovado | BUG-AUTH |
| RF04 | Criação de Torneio | CT-TOUR-015, CT-TOUR-017, CT-TOUR-018, CT-TOUR-019, CT-TOUR-020, CT-TOUR-036, CT-TOUR-040, CT-TOUR-042, CT-TOUR-043, CT-TOUR-044, CT-TOUR-045 | 🔴 Reprovado | BUG-TOUR |
| RF06 | Encerramento de Torneio | CT-TOUR-059 | 🔴 Reprovado | BUG-TOUR-059 |
| RF07 | Criação de Equipe | CT-TEAM-010, CT-TEAM-011, CT-TEAM-012, CT-TEAM-014, CT-TEAM-015 | 🔴 Reprovado | BUG-TEAM |
| RN08 | Unicidade do nome da equipe | CT-TEAM-020, CT-TEAM-039 | 🔴 Reprovado | BUG-TEAM |
| RN09 | Validação do Capitão | CT-TEAM-023, CT-TEAM-024, CT-TEAM-026, CT-TEAM-027, CT-TEAM-028 | 🔴 Reprovado | BUG-TEAM |
| RN10 | Quantidade de jogadores | CT-TEAM-036 | 🔴 Reprovado | BUG-TEAM-036 |
| RF14 | Geração de Partidas | CTN-PAR-006 | 🔴 Reprovado | BUG-PAR-006 |

---

# 🧪 Rastreabilidade dos Defeitos

## 🔐 Autenticação e Login

| **Cenário** | **Caso de Teste** | **Resultado** | **Defeito Relacionado** |
|---|---|---|---|
| CTN-AUTH-011 | CT-AUTH-011 | 🔴 Reprovado | BUG-AUTH-011 |
| CTN-AUTH-012 | CT-AUTH-012 | 🔴 Reprovado | BUG-AUTH-012 |
| CTN-AUTH-016 | CT-AUTH-016 | 🔴 Reprovado | BUG-AUTH-016 |
| CTN-AUTH-017 | CT-AUTH-017 | 🔴 Reprovado | BUG-AUTH-017 |
| CTN-AUTH-023 | CT-AUTH-023 | 🔴 Reprovado | BUG-AUTH-023 |
| CTN-AUTH-024 | CT-AUTH-024 | 🔴 Reprovado | BUG-AUTH-024 |
| CTN-AUTH-025 | CT-AUTH-025 | 🔴 Reprovado | BUG-AUTH-025 |
| CTN-AUTH-030 | CT-AUTH-030 | 🔴 Reprovado | BUG-AUTH-030 |
| CTN-AUTH-032 | CT-AUTH-032 | 🔴 Reprovado | BUG-AUTH-032 |
| CTN-AUTH-035 | CT-AUTH-035 | 🔴 Reprovado | BUG-AUTH-035 |
| CTN-AUTH-043 | CT-AUTH-043 | 🔴 Reprovado | BUG-AUTH-043 |
| CTN-AUTH-045 | CT-AUTH-045 | 🔴 Reprovado | BUG-AUTH-045 |
| CTN-AUTH-047 | CT-AUTH-047 | 🔴 Reprovado | BUG-AUTH-047 |
| CTN-AUTH-048 | CT-AUTH-048 | 🔴 Reprovado | BUG-AUTH-048 |

**Total de defeitos identificados: 14**

---

## 🏟️ Torneios

| **Cenário** | **Caso de Teste** | **Resultado** | **Defeito Relacionado** |
|---|---|---|---|
| CTN-TOUR-015 | CT-TOUR-015 | 🔴 Reprovado | BUG-TOUR-015 |
| CTN-TOUR-017 | CT-TOUR-017 | 🔴 Reprovado | BUG-TOUR-017 |
| CTN-TOUR-018 | CT-TOUR-018 | 🔴 Reprovado | BUG-TOUR-018 |
| CTN-TOUR-019 | CT-TOUR-019 | 🔴 Reprovado | BUG-TOUR-019 |
| CTN-TOUR-020 | CT-TOUR-020 | 🔴 Reprovado | BUG-TOUR-020 |
| CTN-TOUR-036 | CT-TOUR-036 | 🔴 Reprovado | BUG-TOUR-036 |
| CTN-TOUR-040 | CT-TOUR-040 | 🔴 Reprovado | BUG-TOUR-040 |
| CTN-TOUR-042 | CT-TOUR-042 | 🔴 Reprovado | BUG-TOUR-042 |
| CTN-TOUR-043 | CT-TOUR-043 | 🔴 Reprovado | BUG-TOUR-043 |
| CTN-TOUR-044 | CT-TOUR-044 | 🔴 Reprovado | BUG-TOUR-044 |
| CTN-TOUR-045 | CT-TOUR-045 | 🔴 Reprovado | BUG-TOUR-045 |
| CTN-TOUR-059 | CT-TOUR-059 | 🔴 Reprovado | BUG-TOUR-059 |

**Total de defeitos identificados: 12**

---

## ⚽ Partidas

| **Cenário** | **Caso de Teste** | **Resultado** | **Defeito Relacionado** |
|---|---|---|---|
| CTN-PAR-006 | CTN-PAR-006 | 🔴 Reprovado | BUG-PAR-006 |

**Total de defeitos identificados: 1**

---

## 👥 Equipes

| **Cenário** | **Caso de Teste** | **Resultado** | **Defeito Relacionado** |
|---|---|---|---|
| CTN-TEAM-010 | CT-TEAM-010 | 🔴 Reprovado | BUG-TEAM-010 |
| CTN-TEAM-011 | CT-TEAM-011 | 🔴 Reprovado | BUG-TEAM-011 |
| CTN-TEAM-012 | CT-TEAM-012 | 🔴 Reprovado | BUG-TEAM-012 |
| CTN-TEAM-014 | CT-TEAM-014 | 🔴 Reprovado | BUG-TEAM-014 |
| CTN-TEAM-015 | CT-TEAM-015 | 🔴 Reprovado | BUG-TEAM-015 |
| CTN-TEAM-020 | CT-TEAM-020 | 🔴 Reprovado | BUG-TEAM-020 |
| CTN-TEAM-023 | CT-TEAM-023 | 🔴 Reprovado | BUG-TEAM-023 |
| CTN-TEAM-024 | CT-TEAM-024 | 🔴 Reprovado | BUG-TEAM-024 |
| CTN-TEAM-026 | CT-TEAM-026 | 🔴 Reprovado | BUG-TEAM-026 |
| CTN-TEAM-027 | CT-TEAM-027 | 🔴 Reprovado | BUG-TEAM-027 |
| CTN-TEAM-028 | CT-TEAM-028 | 🔴 Reprovado | BUG-TEAM-028 |
| CTN-TEAM-036 | CT-TEAM-036 | 🔴 Reprovado | BUG-TEAM-036 |
| CTN-TEAM-039 | CT-TEAM-039 | 🔴 Reprovado | BUG-TEAM-039 |

**Total de defeitos identificados: 13**

---

# 📊 Visão Consolidada da Execução

| **Funcionalidade** | **Casos/Cenários Planejados** | **Executados** | **Cobertura de Execução** | **Defeitos Encontrados** |
|---|---:|---:|---:|---:|
| Autenticação/Login | 48 | 48 | 100% | 14 |
| Torneios | 59 | 59 | 100% | 12 |
| Partidas | 13 | 13 | 100% | 1 |
| Equipes | 41 | 41 | 100% | 13 |
| Inscrições | 23 | 23 | 100% | 0 |
| Classificação | 44 | 44 | 100% | 0 |
| **Total** | **228** | **228** | **100%** | **40** |

---

# ⚠️ Observação sobre a Consolidação

A rastreabilidade detalhada deve ser mantida entre:

**Requisito → Cenário de Teste → Caso de Teste → Execução → Defeito**

Os casos de teste que não apresentaram defeitos também fazem parte da cobertura de execução, mesmo não aparecendo na relação individual de defeitos.

A relação completa entre todos os 228 casos/cenários e seus respectivos requisitos deve ser mantida conforme a Especificação de Requisitos e os artefatos de testes do projeto.

---

# 📌 Resumo da Rastreabilidade

- **228 casos/cenários planejados**
- **228 casos/cenários executados**
- **100% de cobertura de execução**
- **39 defeitos registrados durante os testes**
- **189 casos/cenários sem defeito registrado**
- Todos os defeitos identificados possuem rastreabilidade para o respectivo caso de teste.
- Os defeitos foram documentados individualmente seguindo o padrão definido para o projeto ArenaCup.

## 🔄 Próxima Etapa

A matriz poderá ser complementada durante a etapa de automação, permitindo relacionar os casos de teste selecionados para automação aos respectivos scripts automatizados e medir a cobertura de automação.