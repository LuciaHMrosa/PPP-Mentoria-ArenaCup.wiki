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

Definir e organizar os cenários de teste necessários para avaliar as funcionalidades e regras de negócio do sistema ArenaCup.

Os cenários serão utilizados como base para a elaboração dos casos de teste, execução dos testes manuais e posterior avaliação da cobertura dos requisitos do sistema.

A especificação dos cenários contempla fluxos positivos e negativos, diferentes classes de equivalência, valores-limite, combinações de condições, testes exploratórios e situações que possam revelar comportamentos inesperados da aplicação.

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

- Requisitos Funcionais (RF);
- Regras de Negócio (RN);
- Política de Testes;
- Estratégia de Testes;
- Plano de Testes;
- Documentação funcional do ArenaCup;
- ISO/IEC/IEEE 29119 — Engenharia de Testes de Software.

Os cenários serão relacionados aos requisitos funcionais e às regras de negócio correspondentes, permitindo posteriormente a construção da Matriz de Rastreabilidade.

---

# 🧪 4. Abordagem e Técnicas

Para a elaboração dos cenários serão utilizadas principalmente técnicas de teste abordadas durante a mentoria e adequadas às características de cada funcionalidade.

### Técnicas utilizadas

- **Particionamento de Equivalência (PE);**
- **Análise de Valor-Limite (AVL);**
- **Tabela de Decisão;**
- **Testes Exploratórios;**
- **Heurísticas.**

As técnicas serão aplicadas conforme a característica de cada requisito, não sendo obrigatório que todos os cenários utilizem uma técnica específica.

Os testes exploratórios também poderão ser utilizados para investigar comportamentos não totalmente representados nos requisitos.

---

# 🔐 5. Autenticação

A funcionalidade de autenticação contempla o cadastro de usuários, login e logout.

---

## 5.1 Cadastro de Usuário

### Requisitos relacionados

- **RF01 — Cadastro de usuário**
- **RN01 — O e-mail deve ser único**
- **RN02 — A senha deve possuir no mínimo 6 caracteres**
- **RN03 — O usuário deve possuir apenas um perfil**

---

### Fluxo principal

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-AUTH-001 | Cadastrar usuário informando nome, e-mail, senha e perfil com dados válidos | RF01 | PE |

---

## 5.2 Validação de obrigatoriedade dos campos

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-AUTH-002 | Tentar cadastrar usuário sem informar o nome | RF01 | PE |
| CTN-AUTH-003 | Tentar cadastrar usuário sem informar o e-mail | RF01 | PE |
| CTN-AUTH-004 | Tentar cadastrar usuário sem informar a senha | RF01 | PE |
| CTN-AUTH-005 | Tentar cadastrar usuário sem selecionar o perfil | RF01 | PE |
| CTN-AUTH-006 | Tentar cadastrar usuário deixando todos os campos vazios | RF01 | PE |

---

## 5.3 Validação do campo Nome

Como o requisito **RF01** define o campo Nome, mas não estabelece quantidade mínima ou máxima de caracteres, os testes de valor-limite relacionados à quantidade de caracteres não serão definidos como cenários oficiais neste momento.

A técnica AVL poderá ser aplicada futuramente caso seja estabelecido um limite formal para o campo.

### Particionamento de Equivalência (PE)

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-AUTH-007 | Cadastrar usuário com nome contendo apenas letras | RF01 | PE |
| CTN-AUTH-008 | Cadastrar usuário com nome contendo letras maiúsculas | RF01 | PE |
| CTN-AUTH-009 | Cadastrar usuário com nome contendo letras minúsculas | RF01 | PE |
| CTN-AUTH-010 | Cadastrar usuário com nome contendo letras maiúsculas e minúsculas | RF01 | PE |
| CTN-AUTH-011 | Cadastrar usuário com nome contendo caracteres acentuados, como Lúcia, João e José | RF01 | PE |
| CTN-AUTH-012 | Cadastrar usuário com nome contendo números | RF01 | PE |
| CTN-AUTH-013 | Cadastrar usuário com nome contendo caracteres especiais, como @, #, %, ! | RF01 | PE |
| CTN-AUTH-014 | Cadastrar usuário com nome composto apenas por espaços | RF01 | PE |
| CTN-AUTH-015 | Cadastrar usuário com espaços no início ou no final do nome | RF01 | PE |
| CTN-AUTH-016 | Cadastrar usuário com múltiplos espaços entre palavras | RF01 | Heurística |

---

## 5.4 Validação do campo E-mail

### Particionamento de Equivalência (PE)

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-AUTH-017 | Cadastrar usuário utilizando e-mail em formato válido | RF01 | PE |
| CTN-AUTH-018 | Cadastrar usuário utilizando e-mail sem o caractere @ | RF01 | PE |
| CTN-AUTH-019 | Cadastrar usuário utilizando e-mail sem domínio | RF01 | PE |
| CTN-AUTH-020 | Cadastrar usuário utilizando e-mail contendo espaços | RF01 | PE |
| CTN-AUTH-021 | Cadastrar usuário utilizando e-mail contendo caracteres acentuados | RF01 | PE |

### Regra de negócio

**RN01 — O e-mail deve ser único.**

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-AUTH-022 | Cadastrar usuário utilizando um e-mail que já esteja cadastrado no sistema | RN01 | Tabela de Decisão |

---

## 5.5 Validação do campo Senha

**Regra relacionada:** RN02 — A senha deve possuir no mínimo 6 caracteres.

### Análise de Valor-Limite (AVL)

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-AUTH-023 | Cadastrar usuário utilizando senha com 5 caracteres, abaixo do mínimo permitido | RN02 | AVL |
| CTN-AUTH-024 | Cadastrar usuário utilizando senha com exatamente 6 caracteres, no limite mínimo permitido | RN02 | AVL |
| CTN-AUTH-025 | Cadastrar usuário utilizando senha com 7 caracteres, acima do limite mínimo permitido | RN02 | AVL |

### Particionamento de Equivalência (PE)

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-AUTH-026 | Cadastrar usuário com senha vazia | RN02 | PE |
| CTN-AUTH-027 | Cadastrar usuário com senha contendo apenas espaços | RN02 | PE |
| CTN-AUTH-028 | Cadastrar usuário com senha contendo caracteres especiais | RN02 | PE |
| CTN-AUTH-029 | Cadastrar usuário com senha contendo letras e números | RN02 | PE |

---

## 5.6 Validação do campo Perfil

**Regra relacionada:** RN03 — O usuário deve possuir apenas um perfil.

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-AUTH-030 | Cadastrar usuário selecionando o perfil Organizador | RF01 / RN03 | PE |
| CTN-AUTH-031 | Cadastrar usuário selecionando o perfil Participante | RF01 / RN03 | PE |
| CTN-AUTH-032 | Tentar cadastrar usuário sem selecionar nenhum perfil | RF01 / RN03 | PE |
| CTN-AUTH-033 | Verificar se o usuário cadastrado possui apenas um perfil | RN03 | Tabela de Decisão |

---

# 🔑 6. Login

### Requisito relacionado

- **RF02 — Login**

---

## 6.1 Fluxo principal

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-AUTH-034 | Realizar login utilizando e-mail e senha válidos | RF02 | PE |

---

## 6.2 Validação de obrigatoriedade

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-AUTH-035 | Tentar realizar login sem informar o e-mail | RF02 | PE |
| CTN-AUTH-036 | Tentar realizar login sem informar a senha | RF02 | PE |
| CTN-AUTH-037 | Tentar realizar login deixando os dois campos vazios | RF02 | PE |

---

## 6.3 Validação das credenciais

### Particionamento de Equivalência (PE)

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-AUTH-038 | Realizar login utilizando e-mail válido e senha inválida | RF02 | PE |
| CTN-AUTH-039 | Realizar login utilizando e-mail inexistente | RF02 | PE |
| CTN-AUTH-040 | Realizar login utilizando e-mail em formato inválido | RF02 | PE |
| CTN-AUTH-041 | Realizar login utilizando e-mail contendo caracteres acentuados | RF02 | PE |

### Heurísticas

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-AUTH-042 | Realizar login utilizando e-mail com espaços antes ou depois do endereço | RF02 | Heurística |
| CTN-AUTH-043 | Realizar login utilizando e-mail com letras maiúsculas | RF02 | Heurística |
| CTN-AUTH-044 | Realizar login utilizando e-mail com letras minúsculas | RF02 | Heurística |
| CTN-AUTH-045 | Realizar login utilizando e-mail com mistura de letras maiúsculas e minúsculas | RF02 | Heurística |
| CTN-AUTH-046 | Realizar login utilizando senha com diferença entre letras maiúsculas e minúsculas | RF02 | Heurística |

---

# 🚪 7. Logout

### Requisito relacionado

- **RF03 — Logout**

---

## 7.1 Fluxo principal

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-AUTH-047 | Realizar logout após login válido e usuário autenticado | RF03 | PE |

---

## 7.2 Validação da sessão

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-AUTH-048 | Verificar que a sessão é encerrada após o logout | RF03 | Tabela de Decisão |
| CTN-AUTH-049 | Tentar acessar uma página privada após realizar logout | RF03 | Tabela de Decisão |
| CTN-AUTH-050 | Utilizar o botão Voltar do navegador após realizar logout | RF03 | Heurística |
| CTN-AUTH-051 | Atualizar a página após realizar logout | RF03 | Heurística |
| CTN-AUTH-052 | Abrir uma nova aba após o logout e tentar acessar uma página privada | RF03 | Heurística |

---

# 🔎 8. Testes Exploratórios

Os testes exploratórios serão utilizados para investigar comportamentos da autenticação que podem não estar totalmente representados nos requisitos, buscando identificar inconsistências de fluxo, sessão, navegação e comportamento da aplicação.

| ID | Cenário | Requisito relacionado | Técnica |
|---|---|---|---|
| CTN-AUTH-053 | Realizar múltiplos logins consecutivos | RF02 | Exploratório |
| CTN-AUTH-054 | Realizar múltiplos logouts consecutivos | RF03 | Exploratório |
| CTN-AUTH-055 | Abrir múltiplas abas autenticadas simultaneamente | RF02 / RF03 | Exploratório |
| CTN-AUTH-056 | Navegar entre páginas privadas durante uma sessão autenticada | RF02 | Exploratório |
| CTN-AUTH-057 | Interromper o fluxo de autenticação durante o login | RF02 | Exploratório |
| CTN-AUTH-058 | Tentar cadastrar usuário utilizando e-mail com espaços no início ou no final | RF01 | Exploratório |
| CTN-AUTH-059 | Tentar cadastrar usuário utilizando combinação incomum de caracteres especiais no nome | RF01 | Exploratório |
| CTN-AUTH-060 | Tentar realizar login após múltiplas tentativas consecutivas de senha inválida | RF02 | Exploratório |
| CTN-AUTH-061 | Tentar reutilizar uma sessão autenticada após realizar logout | RF03 | Exploratório |
| CTN-AUTH-062 | Tentar acessar páginas protegidas utilizando links armazenados no navegador | RF02 / RF03 | Exploratório |

---

# 📊 9. Resumo da Cobertura — Autenticação

| Funcionalidade | Cenários |
|---|---|
| Cadastro | CTN-AUTH-001 a CTN-AUTH-033 |
| Login | CTN-AUTH-034 a CTN-AUTH-046 |
| Logout | CTN-AUTH-047 a CTN-AUTH-052 |
| Testes Exploratórios | CTN-AUTH-053 a CTN-AUTH-062 |

**Total de cenários especificados para Autenticação: 62**

---

> **Próxima etapa:** continuar a especificação dos cenários das demais funcionalidades do ArenaCup, mantendo a rastreabilidade com os respectivos Requisitos Funcionais (RF) e Regras de Negócio (RN).

# 🏟️ 10. Torneios

A funcionalidade de torneios contempla a criação, edição e encerramento das competições, incluindo a definição de modalidade, período, local e limite de equipes.

---

## 10.1 Criar Torneio

### Requisitos relacionados

- **RF04 — Criar torneio**
- **RN04 — A data final não pode ser anterior à data inicial**
- **RN05 — O número máximo de equipes deve ser maior que zero**
- **RN06 — Apenas organizadores podem criar torneios**

---

### Fluxo principal

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TOUR-001 | Criar torneio informando nome, modalidade, data de início, data de término, local e número máximo de equipes válidos | RF04 | PE |

---

## 10.2 Validação de obrigatoriedade dos campos

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TOUR-002 | Tentar criar torneio sem informar o nome | RF04 | PE |
| CTN-TOUR-003 | Tentar criar torneio sem selecionar a modalidade | RF04 | PE |
| CTN-TOUR-004 | Tentar criar torneio sem informar a data de início | RF04 | PE |
| CTN-TOUR-005 | Tentar criar torneio sem informar a data de término | RF04 | PE |
| CTN-TOUR-006 | Tentar criar torneio sem informar o local | RF04 | PE |
| CTN-TOUR-007 | Tentar criar torneio sem informar o número máximo de equipes | RF04 | PE |
| CTN-TOUR-008 | Tentar criar torneio deixando todos os campos vazios | RF04 | PE |

---

## 10.3 Validação do campo Nome

### Particionamento de Equivalência (PE)

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TOUR-009 | Criar torneio com nome válido | RF04 | PE |
| CTN-TOUR-010 | Criar torneio com nome contendo letras maiúsculas | RF04 | PE |
| CTN-TOUR-011 | Criar torneio com nome contendo letras minúsculas | RF04 | PE |
| CTN-TOUR-012 | Criar torneio com nome contendo letras maiúsculas e minúsculas | RF04 | PE |
| CTN-TOUR-013 | Criar torneio com nome contendo números | RF04 | PE |
| CTN-TOUR-014 | Criar torneio com nome contendo caracteres especiais | RF04 | PE |
| CTN-TOUR-015 | Criar torneio com nome contendo espaços no início ou no final | RF04 | PE |
| CTN-TOUR-016 | Criar torneio com nome contendo múltiplos espaços entre palavras | RF04 | Heurística |

---

## 10.4 Validação da Modalidade

As modalidades previstas para o ArenaCup são:

- Futebol;
- Vôlei;
- Basquete.

### Particionamento de Equivalência (PE)

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TOUR-017 | Criar torneio selecionando a modalidade Futebol | RF04 | PE |
| CTN-TOUR-018 | Criar torneio selecionando a modalidade Vôlei | RF04 | PE |
| CTN-TOUR-019 | Criar torneio selecionando a modalidade Basquete | RF04 | PE |
| CTN-TOUR-020 | Tentar criar torneio sem selecionar uma modalidade | RF04 | PE |

---

# 📅 10.5 Validação do Período

**Regra relacionada:** RN04 — A data final não pode ser anterior à data inicial.

### Análise de Valor-Limite (AVL)

Para a comparação entre as datas, serão considerados os principais limites da relação entre data inicial e data final.

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TOUR-021 | Criar torneio com data final anterior à data inicial | RN04 | AVL |
| CTN-TOUR-022 | Criar torneio com data final igual à data inicial | RN04 | AVL |
| CTN-TOUR-023 | Criar torneio com data final posterior à data inicial | RN04 | AVL |

### Particionamento de Equivalência (PE)

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TOUR-024 | Criar torneio com período válido | RN04 | PE |
| CTN-TOUR-025 | Tentar criar torneio com data final anterior à data inicial | RN04 | PE |
| CTN-TOUR-026 | Criar torneio sem informar a data de início | RF04 | PE |
| CTN-TOUR-027 | Criar torneio sem informar a data de término | RF04 | PE |

---

# 👥 10.6 Validação do Número Máximo de Equipes

**Regra relacionada:** RN05 — O número máximo de equipes deve ser maior que zero.

### Análise de Valor-Limite (AVL)

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TOUR-028 | Criar torneio informando 0 como número máximo de equipes | RN05 | AVL |
| CTN-TOUR-029 | Criar torneio informando 1 como número máximo de equipes | RN05 | AVL |
| CTN-TOUR-030 | Criar torneio informando 2 como número máximo de equipes | RN05 | AVL |

### Particionamento de Equivalência (PE)

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TOUR-031 | Criar torneio informando número máximo de equipes maior que zero | RN05 | PE |
| CTN-TOUR-032 | Tentar criar torneio informando 0 equipes | RN05 | PE |
| CTN-TOUR-033 | Tentar criar torneio informando número negativo de equipes | RN05 | PE |
| CTN-TOUR-034 | Tentar criar torneio informando valor não numérico para o limite de equipes | RN05 | PE |

---

# 📍 10.7 Validação do Local

### Particionamento de Equivalência (PE)

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TOUR-035 | Criar torneio informando local válido | RF04 | PE |
| CTN-TOUR-036 | Criar torneio com local contendo letras e números | RF04 | PE |
| CTN-TOUR-037 | Criar torneio com local contendo caracteres especiais | RF04 | PE |
| CTN-TOUR-038 | Criar torneio com local contendo espaços no início ou no final | RF04 | PE |

---

# 🔐 10.8 Permissão para Criação de Torneios

**Regra relacionada:** RN06 — Apenas organizadores podem criar torneios.

### Tabela de Decisão

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TOUR-039 | Organizador autenticado acessa a funcionalidade de criação de torneios | RN06 | Tabela de Decisão |
| CTN-TOUR-040 | Participante autenticado tenta acessar a funcionalidade de criação de torneios | RN06 | Tabela de Decisão |
| CTN-TOUR-041 | Usuário não autenticado tenta acessar a funcionalidade de criação de torneios | RN06 | Tabela de Decisão |

---

# ✏️ 11. Editar Torneio

### Requisitos relacionados

- **RF05 — Editar torneio**
- **RN07 — Após o início do torneio, não será permitido editar suas configurações principais**

---

## 11.1 Fluxo principal

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TOUR-042 | Organizador editar informações de um torneio antes do início da competição | RF05 | PE |

---

## 11.2 Edição das informações

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TOUR-043 | Editar nome do torneio antes do início da competição | RF05 | PE |
| CTN-TOUR-044 | Editar modalidade do torneio antes do início da competição | RF05 | PE |
| CTN-TOUR-045 | Editar data de início antes do início da competição | RF05 | PE |
| CTN-TOUR-046 | Editar data de término antes do início da competição | RF05 | PE |
| CTN-TOUR-047 | Editar local antes do início da competição | RF05 | PE |
| CTN-TOUR-048 | Editar número máximo de equipes antes do início da competição | RF05 | PE |

---

## 11.3 Validação da edição após início do torneio

**Regra relacionada:** RN07 — Após o início do torneio, não será permitido editar suas configurações principais.

### Tabela de Decisão

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TOUR-049 | Tentar editar o nome de torneio após seu início | RN07 | Tabela de Decisão |
| CTN-TOUR-050 | Tentar editar a modalidade após o início do torneio | RN07 | Tabela de Decisão |
| CTN-TOUR-051 | Tentar editar a data de início após o início do torneio | RN07 | Tabela de Decisão |
| CTN-TOUR-052 | Tentar editar a data de término após o início do torneio | RN07 | Tabela de Decisão |
| CTN-TOUR-053 | Tentar editar o local após o início do torneio | RN07 | Tabela de Decisão |
| CTN-TOUR-054 | Tentar editar o número máximo de equipes após o início do torneio | RN07 | Tabela de Decisão |

---

# 🔒 11.4 Permissão para edição

Como o **RF05** determina que o Organizador deve poder editar as informações do torneio, serão considerados cenários de controle de acesso.

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TOUR-055 | Organizador edita torneio antes do início da competição | RF05 | Tabela de Decisão |
| CTN-TOUR-056 | Participante tenta editar um torneio | RF05 | Tabela de Decisão |
| CTN-TOUR-057 | Usuário não autenticado tenta acessar a edição de um torneio | RF05 | Tabela de Decisão |

---

# 🛑 12. Encerrar Torneio

### Requisito relacionado

- **RF06 — Encerrar torneio**

---

## 12.1 Fluxo principal

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TOUR-058 | Organizador encerra um torneio existente | RF06 | PE |

---

## 12.2 Validação da funcionalidade

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TOUR-059 | Organizador acessa a funcionalidade de encerramento de torneio | RF06 | PE |
| CTN-TOUR-060 | Tentar encerrar um torneio inexistente | RF06 | PE |
| CTN-TOUR-061 | Tentar encerrar um torneio já encerrado | RF06 | PE |

---

## 12.3 Permissão para encerramento

Como o RF06 define que o Organizador deve poder encerrar um torneio, também serão considerados cenários de controle de acesso.

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TOUR-062 | Organizador encerra um torneio | RF06 | Tabela de Decisão |
| CTN-TOUR-063 | Participante tenta encerrar um torneio | RF06 | Tabela de Decisão |
| CTN-TOUR-064 | Usuário não autenticado tenta acessar a funcionalidade de encerramento | RF06 | Tabela de Decisão |

---

# 🔎 13. Testes Exploratórios

Os testes exploratórios serão utilizados para investigar comportamentos relacionados aos fluxos de criação, edição e encerramento de torneios que possam não estar totalmente representados nos requisitos.

| ID | Cenário | Requisito relacionado | Técnica |
|---|---|---|---|
| CTN-TOUR-065 | Criar múltiplos torneios consecutivamente | RF04 | Exploratório |
| CTN-TOUR-066 | Criar torneio e interromper o preenchimento durante o fluxo | RF04 | Exploratório |
| CTN-TOUR-067 | Alterar diferentes informações do torneio consecutivamente antes do início | RF05 | Exploratório |
| CTN-TOUR-068 | Tentar editar repetidamente um torneio após seu início | RN07 | Exploratório |
| CTN-TOUR-069 | Encerrar um torneio e navegar novamente para sua página | RF06 | Exploratório |
| CTN-TOUR-070 | Alternar entre diferentes torneios durante as operações de edição | RF05 | Exploratório |
| CTN-TOUR-071 | Atualizar a página durante a criação de um torneio | RF04 | Exploratório |
| CTN-TOUR-072 | Utilizar o botão Voltar do navegador durante a criação ou edição de um torneio | RF04 / RF05 | Exploratório |

---

# 📊 14. Resumo da Cobertura — Torneios

| Funcionalidade | Cenários |
|---|---|
| Criar Torneio | CTN-TOUR-001 a CTN-TOUR-041 |
| Editar Torneio | CTN-TOUR-042 a CTN-TOUR-057 |
| Encerrar Torneio | CTN-TOUR-058 a CTN-TOUR-064 |
| Testes Exploratórios | CTN-TOUR-065 a CTN-TOUR-072 |

**Total de cenários especificados para Torneios: 72**