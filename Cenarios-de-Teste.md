# 🗺️ Cenários de Teste

## 🏆 ArenaCup — Sistema Web de Gerenciamento de Torneios

### 📌 Informações do Documento

| Informação | Detalhe |
|---|---|
| **Projeto** | ArenaCup |
| **Documento** | Cenários de Teste |
| **Versão** | 1.0 |
| **Data** | 06/08/2026 |
| **Responsável** | Lúcia Helena de Melo Rosa |

---

# 🎯 1. Objetivo

Definir e organizar os cenários de teste necessários para avaliar as principais funcionalidades e regras de negócio do sistema ArenaCup.

Os cenários serão utilizados como base para a elaboração dos casos de teste, execução dos testes manuais e posterior avaliação da cobertura dos requisitos do sistema.

A especificação dos cenários busca contemplar fluxos positivos e negativos, valores-limite, diferentes classes de equivalência, combinações de condições e comportamentos que possam apresentar riscos ou inconsistências.

---

# 📋 2. Escopo

Os cenários de teste serão elaborados para as funcionalidades previstas no escopo do ArenaCup:

- Autenticação;
- Torneios;
- Equipes;
- Inscrições;
- Partidas;
- Resultados;
- Classificação;
- Controle de acesso por perfil.

A execução dos cenários será realizada inicialmente de forma manual.

Posteriormente, os fluxos que apresentarem maior relevância ou estabilidade poderão ser considerados para automação.

---

# 📚 3. Base de Referência

A elaboração dos cenários considera como principais fontes de referência:

- Requisitos do Sistema;
- Regras de negócio do ArenaCup;
- Política de Testes;
- Estratégia de Testes;
- Plano de Testes;
- Documentação funcional da aplicação;
- ISO/IEC/IEEE 29119 — Engenharia de Testes de Software.

Os cenários serão relacionados aos requisitos funcionais e às regras de negócio correspondentes, permitindo posteriormente a construção da Matriz de Rastreabilidade.

---

# 🧪 4. Abordagem e Técnicas

Para a elaboração dos cenários serão utilizadas principalmente técnicas de teste abordadas durante a mentoria e adequadas às características das funcionalidades do sistema.

### Técnicas utilizadas

- **Particionamento de Equivalência (PE);**
- **Análise de Valor-Limite (AVL);**
- **Tabela de Decisão;**
- **Testes Exploratórios;**
- **Heurísticas.**

As técnicas serão aplicadas conforme a característica de cada requisito, não sendo obrigatório que todos os cenários utilizem uma técnica específica.

Os testes exploratórios também poderão ser utilizados para investigar comportamentos não totalmente previstos nos requisitos, especialmente em situações que possam revelar inconsistências de interface, fluxo ou comportamento.

---

# 🔐 5. Autenticação

**Requisitos relacionados:** RF01, RF02, RF03

A funcionalidade de autenticação contempla o cadastro de usuários, login e logout.

---

## 5.1 Cadastro de Usuário

**Requisito relacionado:** RF01

### Fluxo principal

| ID | Cenário | Técnica |
|---|---|---|
| CTN-AUTH-001 | Cadastrar usuário informando nome, e-mail, senha e perfil com dados válidos | PE |

---

## 5.2 Validação de obrigatoriedade dos campos

| ID | Cenário | Técnica |
|---|---|---|
| CTN-AUTH-002 | Tentar cadastrar usuário sem informar o nome | PE |
| CTN-AUTH-003 | Tentar cadastrar usuário sem informar o e-mail | PE |
| CTN-AUTH-004 | Tentar cadastrar usuário sem informar a senha | PE |
| CTN-AUTH-005 | Tentar cadastrar usuário sem selecionar o perfil | PE |
| CTN-AUTH-006 | Tentar cadastrar usuário deixando todos os campos vazios | PE |

---

## 5.3 Validação do campo Nome

### Análise de Valor-Limite (AVL)

Para aplicação da AVL, será considerado como referência de teste um limite de **1 a 100 caracteres** para o campo Nome.

> **Observação:** o limite de 1 a 100 caracteres ainda não está definido como regra de negócio no documento de requisitos. Esses valores serão utilizados neste momento como referência para exploração e deverão ser formalizados nos requisitos caso sejam adotados como regra oficial.

| ID | Cenário | Técnica |
|---|---|---|
| CTN-AUTH-007 | Cadastrar usuário com nome contendo 0 caracteres | AVL |
| CTN-AUTH-008 | Cadastrar usuário com nome contendo 1 caractere, no limite mínimo | AVL |
| CTN-AUTH-009 | Cadastrar usuário com nome contendo 2 caracteres, imediatamente acima do limite mínimo | AVL |
| CTN-AUTH-010 | Cadastrar usuário com nome contendo 99 caracteres, imediatamente abaixo do limite máximo | AVL |
| CTN-AUTH-011 | Cadastrar usuário com nome contendo 100 caracteres, no limite máximo | AVL |
| CTN-AUTH-012 | Cadastrar usuário com nome contendo 101 caracteres, ultrapassando o limite máximo | AVL |

### Particionamento de Equivalência (PE)

| ID | Cenário | Técnica |
|---|---|---|
| CTN-AUTH-013 | Cadastrar usuário com nome contendo apenas letras | PE |
| CTN-AUTH-014 | Cadastrar usuário com nome contendo letras maiúsculas | PE |
| CTN-AUTH-015 | Cadastrar usuário com nome contendo letras minúsculas | PE |
| CTN-AUTH-016 | Cadastrar usuário com nome contendo letras maiúsculas e minúsculas | PE |
| CTN-AUTH-017 | Cadastrar usuário com nome contendo caracteres acentuados, como Lúcia, João e José | PE |
| CTN-AUTH-018 | Cadastrar usuário com nome contendo números | PE |
| CTN-AUTH-019 | Cadastrar usuário com nome contendo caracteres especiais, como @, #, %, ! | PE |
| CTN-AUTH-020 | Cadastrar usuário com nome composto apenas por espaços | PE |
| CTN-AUTH-021 | Cadastrar usuário com espaços no início ou no final do nome | PE |
| CTN-AUTH-022 | Cadastrar usuário com múltiplos espaços entre palavras | Heurística |

---

## 5.4 Validação do campo E-mail

### Particionamento de Equivalência (PE)

| ID | Cenário | Técnica |
|---|---|---|
| CTN-AUTH-023 | Cadastrar usuário utilizando e-mail em formato válido | PE |
| CTN-AUTH-024 | Cadastrar usuário utilizando e-mail sem o caractere @ | PE |
| CTN-AUTH-025 | Cadastrar usuário utilizando e-mail sem domínio | PE |
| CTN-AUTH-026 | Cadastrar usuário utilizando e-mail contendo espaços | PE |
| CTN-AUTH-027 | Cadastrar usuário utilizando e-mail contendo caracteres acentuados | PE |

### Regras de negócio

| ID | Cenário | Técnica |
|---|---|---|
| CTN-AUTH-028 | Cadastrar usuário utilizando um e-mail que já esteja cadastrado no sistema | Tabela de Decisão |

---

## 5.5 Validação do campo Senha

**Regra de negócio:** a senha deve possuir no mínimo 6 caracteres.

### Análise de Valor-Limite (AVL)

| ID | Cenário | Técnica |
|---|---|---|
| CTN-AUTH-029 | Cadastrar usuário utilizando senha com 5 caracteres, abaixo do mínimo permitido | AVL |
| CTN-AUTH-030 | Cadastrar usuário utilizando senha com exatamente 6 caracteres, no limite mínimo permitido | AVL |
| CTN-AUTH-031 | Cadastrar usuário utilizando senha com 7 caracteres, acima do limite mínimo permitido | AVL |

### Particionamento de Equivalência (PE)

| ID | Cenário | Técnica |
|---|---|---|
| CTN-AUTH-032 | Cadastrar usuário com senha vazia | PE |
| CTN-AUTH-033 | Cadastrar usuário com senha composta apenas por espaços | PE |
| CTN-AUTH-034 | Cadastrar usuário com senha contendo caracteres especiais | PE |
| CTN-AUTH-035 | Cadastrar usuário com senha contendo letras e números | PE |

---

## 5.6 Validação do campo Perfil

| ID | Cenário | Técnica |
|---|---|---|
| CTN-AUTH-036 | Cadastrar usuário selecionando o perfil Organizador | PE |
| CTN-AUTH-037 | Cadastrar usuário selecionando o perfil Participante | PE |
| CTN-AUTH-038 | Tentar cadastrar usuário utilizando um perfil inválido ou não previsto pelo sistema | PE |

---

## 5.7 Regras de negócio do cadastro

| ID | Cenário | Técnica |
|---|---|---|
| CTN-AUTH-039 | Verificar que não é possível cadastrar dois usuários utilizando o mesmo e-mail | Tabela de Decisão |
| CTN-AUTH-040 | Verificar que cada usuário possui apenas um perfil | Tabela de Decisão |

---

# 🔑 6. Login

**Requisito relacionado:** RF02

## 6.1 Fluxo principal

| ID | Cenário | Técnica |
|---|---|---|
| CTN-AUTH-041 | Realizar login utilizando e-mail e senha válidos | PE |

---

## 6.2 Validação de obrigatoriedade

| ID | Cenário | Técnica |
|---|---|---|
| CTN-AUTH-042 | Tentar realizar login sem informar o e-mail | PE |
| CTN-AUTH-043 | Tentar realizar login sem informar a senha | PE |
| CTN-AUTH-044 | Tentar realizar login deixando os dois campos vazios | PE |

---

## 6.3 Validação das credenciais

### Particionamento de Equivalência (PE)

| ID | Cenário | Técnica |
|---|---|---|
| CTN-AUTH-045 | Realizar login utilizando e-mail válido e senha inválida | PE |
| CTN-AUTH-046 | Realizar login utilizando e-mail inexistente | PE |
| CTN-AUTH-047 | Realizar login utilizando e-mail em formato inválido | PE |
| CTN-AUTH-048 | Realizar login utilizando e-mail contendo caracteres acentuados | PE |

### Heurísticas

| ID | Cenário | Técnica |
|---|---|---|
| CTN-AUTH-049 | Realizar login utilizando e-mail com espaços antes ou depois do endereço | Heurística |
| CTN-AUTH-050 | Realizar login utilizando e-mail com letras maiúsculas | Heurística |
| CTN-AUTH-051 | Realizar login utilizando e-mail com letras minúsculas | Heurística |
| CTN-AUTH-052 | Realizar login utilizando e-mail com mistura de letras maiúsculas e minúsculas | Heurística |
| CTN-AUTH-053 | Realizar login utilizando senha com diferença entre letras maiúsculas e minúsculas | Heurística |

---

## 6.4 Redirecionamento por perfil

| ID | Cenário | Técnica |
|---|---|---|
| CTN-AUTH-054 | Realizar login como Organizador e verificar direcionamento para o Dashboard do Organizador | Tabela de Decisão |
| CTN-AUTH-055 | Realizar login como Participante e verificar direcionamento para o Dashboard do Participante | Tabela de Decisão |

---

# 🚪 7. Logout

**Requisito relacionado:** RF03

## 7.1 Fluxo principal

| ID | Cenário | Técnica |
|---|---|---|
| CTN-AUTH-056 | Realizar logout após login válido e usuário autenticado | PE |

---

## 7.2 Validação da sessão

| ID | Cenário | Técnica |
|---|---|---|
| CTN-AUTH-057 | Verificar que a sessão é encerrada após o logout | Tabela de Decisão |
| CTN-AUTH-058 | Tentar acessar uma página privada após realizar logout | Tabela de Decisão |
| CTN-AUTH-059 | Utilizar o botão Voltar do navegador após realizar logout | Heurística |
| CTN-AUTH-060 | Atualizar a página após realizar logout | Heurística |
| CTN-AUTH-061 | Abrir uma nova aba após o logout e tentar acessar uma página privada | Heurística |

---

# 🔎 8. Testes Exploratórios

Os testes exploratórios serão utilizados para investigar comportamentos da autenticação que podem não estar totalmente representados nos requisitos, buscando identificar inconsistências de fluxo, sessão, navegação e comportamento da aplicação.

| ID | Cenário | Técnica |
|---|---|---|
| CTN-AUTH-062 | Realizar múltiplos logins consecutivos | Exploratório |
| CTN-AUTH-063 | Realizar múltiplos logouts consecutivos | Exploratório |
| CTN-AUTH-064 | Abrir múltiplas abas autenticadas simultaneamente | Exploratório |
| CTN-AUTH-065 | Navegar entre páginas privadas durante uma sessão autenticada | Exploratório |
| CTN-AUTH-066 | Interromper o fluxo de autenticação durante o login | Exploratório |
| CTN-AUTH-067 | Tentar cadastrar usuário utilizando e-mail com espaços no início ou no final | Exploratório |
| CTN-AUTH-068 | Tentar cadastrar usuário utilizando combinação incomum de caracteres especiais no nome | Exploratório |
| CTN-AUTH-069 | Tentar realizar login após múltiplas tentativas consecutivas de senha inválida | Exploratório |
| CTN-AUTH-070 | Tentar reutilizar uma sessão autenticada após realizar logout | Exploratório |
| CTN-AUTH-071 | Tentar acessar páginas protegidas utilizando links armazenados no navegador | Exploratório |

---

# 📊 9. Resumo da Cobertura — Autenticação

| Funcionalidade | Cenários |
|---|---|
| Cadastro | CTN-AUTH-001 a CTN-AUTH-040 |
| Login | CTN-AUTH-041 a CTN-AUTH-055 |
| Logout | CTN-AUTH-056 a CTN-AUTH-061 |
| Testes Exploratórios | CTN-AUTH-062 a CTN-AUTH-071 |

**Total de cenários especificados para Autenticação: 71**

---

> **Próxima etapa:** continuar a especificação dos cenários das demais funcionalidades do ArenaCup, mantendo a mesma estrutura e a rastreabilidade com os requisitos funcionais e regras de negócio.