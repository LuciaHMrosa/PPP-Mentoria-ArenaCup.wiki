# 🗺️ Cenários de Teste

## 🏆 ArenaCup — Sistema Web de Gerenciamento de Torneios

### 📌 Informações do Documento

| Informação | Detalhe |
|---|---|
| **Projeto** | ArenaCup |
| **Documento** | Cenários de Teste |
| **Versão** | 1.10 |
| **Data** | 12/08/2026 |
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

A funcionalidade de autenticação contempla o cadastro de usuários e o login no sistema.

Os cenários foram definidos com base nos requisitos funcionais e regras de negócio estabelecidos para a funcionalidade, utilizando principalmente as técnicas de Particionamento de Equivalência (PE), Análise de Valor-Limite (AVL), Tabela de Decisão e Heurísticas.

---

## 5.1 Cadastro de Usuário

### Requisitos relacionados

- **RF01 — Cadastro de usuário**
- **RN01 — O e-mail deve ser único**
- **RN02 — A senha deve possuir no mínimo 6 caracteres**
- **RN03 — O usuário deve possuir apenas um perfil**

---

## 5.1.1 Fluxo principal

| ID           | Cenário                                                                     | Requisito | Técnica |
| ------------ | --------------------------------------------------------------------------- | --------- | ------- |
| CTN-AUTH-001 | Cadastrar usuário informando nome, e-mail, senha e perfil com dados válidos | RF01      | PE      |

---

## 5.1.2 Validação de obrigatoriedade dos campos

| ID           | Cenário                                                  | Requisito | Técnica |
| ------------ | -------------------------------------------------------- | --------- | ------- |
| CTN-AUTH-002 | Tentar cadastrar usuário sem informar o nome             | RF01      | PE      |
| CTN-AUTH-003 | Tentar cadastrar usuário sem informar o e-mail           | RF01      | PE      |
| CTN-AUTH-004 | Tentar cadastrar usuário sem informar a senha            | RF01      | PE      |
| CTN-AUTH-005 | Tentar cadastrar usuário sem selecionar o perfil         | RF01      | PE      |
| CTN-AUTH-006 | Tentar cadastrar usuário deixando todos os campos vazios | RF01      | PE      |

---

## 5.1.3 Validação do campo Nome

### Particionamento de Equivalência (PE)

| ID           | Cenário                                                                            | Requisito | Técnica    |
| ------------ | ---------------------------------------------------------------------------------- | --------- | ---------- |
| CTN-AUTH-007 | Cadastrar usuário com nome contendo letras maiúsculas                              | RF01      | PE         |
| CTN-AUTH-008 | Cadastrar usuário com nome contendo letras minúsculas                              | RF01      | PE         |
| CTN-AUTH-009 | Cadastrar usuário com nome contendo letras e números                               | RF01      | PE         |
| CTN-AUTH-010 | Cadastrar usuário com nome contendo apenas números                                 | RF01      | PE         |
| CTN-AUTH-011 | Cadastrar usuário com nome contendo apenas caracteres especiais                    | RF01      | PE         |
| CTN-AUTH-012 | Cadastrar usuário com nome contendo apenas espaços                                 | RF01      | PE         |
| CTN-AUTH-013 | Cadastrar usuário com espaços no início ou no final do nome                        | RF01      | PE         |
| CTN-AUTH-014 | Cadastrar usuário com múltiplos espaços entre palavras                             | RF01      | Heurística |
| CTN-AUTH-015 | Cadastrar usuário com nome contendo caracteres acentuados                          | RF01      | PE         |

### Análise de Valor-Limite (AVL)

Embora o RF01 não estabeleça formalmente um limite de caracteres para o campo Nome, foram realizados testes exploratórios direcionados aos limites observados na aplicação.

| ID           | Cenário                                                        | Requisito | Técnica |
| ------------ | -------------------------------------------------------------- | --------- | ------- |
| CTN-AUTH-016 | Cadastrar usuário com nome contendo apenas 1 caractere         | RF01      | AVL     |
| CTN-AUTH-017 | Cadastrar usuário com nome contendo mais de 200 caracteres    | RF01      | AVL     |

---

## 5.1.4 Validação do campo E-mail

### Particionamento de Equivalência (PE)

| ID           | Cenário                                                                      | Requisito | Técnica |
| ------------ | ---------------------------------------------------------------------------- | --------- | ------- |
| CTN-AUTH-018 | Cadastrar usuário utilizando e-mail em formato válido                        | RF01      | PE      |
| CTN-AUTH-019 | Cadastrar usuário utilizando e-mail sem o caractere @                        | RF01      | PE      |
| CTN-AUTH-020 | Cadastrar usuário utilizando e-mail sem domínio                              | RF01      | PE      |
| CTN-AUTH-021 | Cadastrar usuário utilizando e-mail contendo espaços                         | RF01      | PE      |
| CTN-AUTH-022 | Cadastrar usuário utilizando e-mail contendo caracteres acentuados           | RF01      | PE      |
| CTN-AUTH-023 | Cadastrar usuário utilizando e-mail contendo caracteres especiais antes do @ | RF01      | PE      |

### Heurística

| ID           | Cenário                                                   | Requisito | Técnica    |
| ------------ | --------------------------------------------------------- | --------- | ---------- |
| CTN-AUTH-024 | Cadastrar usuário utilizando e-mail com espaço no início | RF01      | Heurística |

### Análise de Valor-Limite (AVL)

| ID           | Cenário                                                     | Requisito | Técnica |
| ------------ | ----------------------------------------------------------- | --------- | ------- |
| CTN-AUTH-025 | Cadastrar usuário utilizando e-mail com mais de 200 caracteres | RF01   | AVL     |

### Regra de negócio

**RN01 — O e-mail deve ser único.**

| ID           | Cenário                                                                    | Requisito | Técnica           |
| ------------ | -------------------------------------------------------------------------- | --------- | ----------------- |
| CTN-AUTH-026 | Cadastrar usuário utilizando um e-mail que já esteja cadastrado no sistema | RN01      | Tabela de Decisão |

---

## 5.1.5 Validação do campo Senha

**Regra relacionada:** RN02 — A senha deve possuir no mínimo 6 caracteres.

### Análise de Valor-Limite (AVL)

| ID           | Cenário                                                                                    | Requisito | Técnica |
| ------------ | ------------------------------------------------------------------------------------------ | --------- | ------- |
| CTN-AUTH-027 | Cadastrar usuário utilizando senha com 5 caracteres, abaixo do mínimo permitido            | RN02      | AVL     |
| CTN-AUTH-028 | Cadastrar usuário utilizando senha com exatamente 6 caracteres, no limite mínimo permitido | RN02      | AVL     |
| CTN-AUTH-029 | Cadastrar usuário utilizando senha com 7 caracteres, acima do limite mínimo permitido      | RN02      | AVL     |
| CTN-AUTH-030 | Cadastrar usuário utilizando senha com mais de 200 caracteres                              | RN02      | AVL     |

### Particionamento de Equivalência (PE)

| ID           | Cenário                                                   | Requisito | Técnica |
| ------------ | --------------------------------------------------------- | --------- | ------- |
| CTN-AUTH-031 | Cadastrar usuário com senha vazia                         | RN02      | PE      |
| CTN-AUTH-032 | Cadastrar usuário com senha contendo apenas espaços       | RN02      | PE      |
| CTN-AUTH-033 | Cadastrar usuário com senha contendo caracteres especiais | RN02      | PE      |
| CTN-AUTH-034 | Cadastrar usuário com senha contendo letras e números     | RN02      | PE      |
| CTN-AUTH-035 | Cadastrar usuário com senha contendo espaços              | RN02      | PE      |

---

# 🔑 6. Login

### Requisito relacionado

- **RF02 — Login**

---

## 6.1 Fluxo principal

| ID           | Cenário                                          | Requisito | Técnica |
| ------------ | ------------------------------------------------ | --------- | ------- |
| CTN-AUTH-036 | Realizar login utilizando e-mail e senha válidos | RF02      | PE      |

---

## 6.2 Validação de obrigatoriedade

| ID           | Cenário                                              | Requisito | Técnica |
| ------------ | ---------------------------------------------------- | --------- | ------- |
| CTN-AUTH-037 | Tentar realizar login sem informar o e-mail          | RF02      | PE      |
| CTN-AUTH-038 | Tentar realizar login sem informar a senha           | RF02      | PE      |
| CTN-AUTH-039 | Tentar realizar login deixando os dois campos vazios | RF02      | PE      |

---

## 6.3 Validação das credenciais

### Particionamento de Equivalência (PE)

| ID           | Cenário                                                  | Requisito | Técnica |
| ------------ | -------------------------------------------------------- | --------- | ------- |
| CTN-AUTH-040 | Realizar login utilizando e-mail válido e senha inválida | RF02      | PE      |
| CTN-AUTH-041 | Realizar login utilizando e-mail inexistente             | RF02      | PE      |
| CTN-AUTH-042 | Realizar login utilizando e-mail em formato inválido     | RF02      | PE      |

### Heurísticas

| ID           | Cenário                                                                            | Requisito | Técnica    |
| ------------ | ---------------------------------------------------------------------------------- | --------- | ---------- |
| CTN-AUTH-043 | Realizar login utilizando e-mail com letras maiúsculas                             | RF02      | Heurística |
| CTN-AUTH-044 | Realizar login utilizando e-mail com mistura de letras maiúsculas e minúsculas     | RF02      | Heurística |
| CTN-AUTH-045 | Realizar login utilizando e-mail com diferença de maiúsculas e minúsculas          | RF02      | Heurística |
| CTN-AUTH-046 | Realizar login utilizando senha com diferença entre letras maiúsculas e minúsculas | RF02      | Heurística |

---

## 6.4 Validação de caracteres e espaços

| ID           | Cenário                                                      | Requisito | Técnica    |
| ------------ | ------------------------------------------------------------ | --------- | ---------- |
| CTN-AUTH-047 | Realizar login utilizando e-mail com espaço no início       | RF02      | Heurística |
| CTN-AUTH-048 | Realizar login utilizando e-mail com espaço no final        | RF02      | Heurística |

---

# 📊 7. Resumo da Cobertura — Autenticação

| Funcionalidade | Cenários |
| -------------- | -------- |
| Cadastro       | CTN-AUTH-001 a CTN-AUTH-035 |
| Login          | CTN-AUTH-036 a CTN-AUTH-048 |

**Total de cenários especificados para Autenticação: 48**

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

| ID           | Cenário                                                          | Requisito | Técnica    |
| ------------ | ---------------------------------------------------------------- | --------- | ---------- |
| CTN-TOUR-009 | Criar torneio com nome válido                                    | RF04      | PE         |
| CTN-TOUR-010 | Criar torneio com nome contendo letras maiúsculas                | RF04      | PE         |
| CTN-TOUR-011 | Criar torneio com nome contendo letras minúsculas                | RF04      | PE         |
| CTN-TOUR-012 | Criar torneio com nome contendo letras maiúsculas e minúsculas   | RF04      | PE         |
| CTN-TOUR-013 | Criar torneio com nome contendo números                          | RF04      | PE         |
| CTN-TOUR-014 | Criar torneio com nome contendo caracteres especiais             | RF04      | PE         |
| CTN-TOUR-015 | Criar torneio com nome contendo espaços no início ou no final    | RF04      | PE         |
| CTN-TOUR-016 | Criar torneio com nome contendo múltiplos espaços entre palavras | RF04      | Heurística |
| CTN-TOUR-019 | Criar torneio com nome contendo apenas números                   | RF04      | PE         |
| CTN-TOUR-020 | Criar torneio com nome contendo apenas caracteres especiais      | RF04      | PE         |

### Análise de Valor-Limite (AVL)

> O requisito RF04 não estabelece formalmente um limite mínimo ou máximo de caracteres para o nome do torneio. Entretanto, durante a execução dos testes, serão investigados comportamentos relacionados a valores extremos para identificar possíveis problemas de validação e usabilidade.

| ID           | Cenário                                                | Requisito | Técnica |
| ------------ | ------------------------------------------------------ | --------- | ------- |
| CTN-TOUR-017 | Criar torneio com nome contendo apenas um caractere    | RF04      | AVL     |
| CTN-TOUR-018 | Criar torneio com nome contendo mais de 200 caracteres | RF04      | AVL     |

---

## 10.4 Validação da Modalidade

As modalidades previstas para o ArenaCup são:

- Futebol;
- Vôlei;
- Basquete.

### Particionamento de Equivalência (PE)

| ID           | Cenário                                             | Requisito | Técnica |
| ------------ | --------------------------------------------------- | --------- | ------- |
| CTN-TOUR-021 | Criar torneio selecionando a modalidade Futebol     | RF04      | PE      |
| CTN-TOUR-022 | Criar torneio selecionando a modalidade Vôlei       | RF04      | PE      |
| CTN-TOUR-023 | Criar torneio selecionando a modalidade Basquete    | RF04      | PE      |
| CTN-TOUR-024 | Tentar criar torneio sem selecionar uma modalidade  | RF04      | PE      |
| CTN-TOUR-020 | Tentar criar torneio sem selecionar uma modalidade | RF04 | PE |

---
# 📅 10.5 Validação do Período

**Regra relacionada:** RN04 — A data final não pode ser anterior à data inicial.

### Análise de Valor-Limite (AVL)

Para a comparação entre as datas, serão considerados os principais limites da relação entre data inicial e data final.

| ID           | Cenário                                                | Requisito | Técnica |
| ------------ | ------------------------------------------------------ | --------- | ------- |
| CTN-TOUR-025 | Criar torneio com data final anterior à data inicial  | RN04      | AVL     |
| CTN-TOUR-026 | Criar torneio com data final igual à data inicial     | RN04      | AVL     |
| CTN-TOUR-027 | Criar torneio com data final posterior à data inicial | RN04      | AVL     |

### Particionamento de Equivalência (PE)

| ID           | Cenário                                               | Requisito | Técnica |
| ------------ | ----------------------------------------------------- | --------- | ------- |
| CTN-TOUR-028 | Criar torneio com período válido                      | RN04      | PE      |
| CTN-TOUR-029 | Criar torneio sem informar a data de início           | RF04      | PE      |
| CTN-TOUR-030 | Criar torneio sem informar a data de término          | RF04      | PE      |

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

# 👕 15. Equipes

A funcionalidade de equipes contempla a criação, edição e exclusão de equipes pelos participantes, incluindo a definição de capitão e da quantidade de jogadores.

---

## 15.1 Criar Equipe

### Requisitos relacionados

- **RF07 — Criar equipe**
- **RN08 — O nome da equipe deve ser único**
- **RN09 — O capitão é obrigatório**
- **RN10 — A quantidade de jogadores deve ser maior que zero**
- **RN11 — Uma equipe pertence a apenas um participante**

---

### Fluxo principal

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TEAM-001 | Criar equipe informando nome, capitão e quantidade de jogadores válidos | RF07 | PE |

---

## 15.2 Validação de obrigatoriedade dos campos

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TEAM-002 | Tentar criar equipe sem informar o nome | RF07 | PE |
| CTN-TEAM-003 | Tentar criar equipe sem informar o capitão | RN09 | PE |
| CTN-TEAM-004 | Tentar criar equipe sem informar a quantidade de jogadores | RF07 / RN10 | PE |
| CTN-TEAM-005 | Tentar criar equipe deixando todos os campos vazios | RF07 | PE |

---

## 15.3 Validação do Nome da Equipe

**Regra relacionada:** RN08 — O nome da equipe deve ser único.

### Particionamento de Equivalência (PE)

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TEAM-006 | Criar equipe com nome válido | RF07 | PE |
| CTN-TEAM-007 | Criar equipe com nome contendo letras maiúsculas | RF07 | PE |
| CTN-TEAM-008 | Criar equipe com nome contendo letras minúsculas | RF07 | PE |
| CTN-TEAM-009 | Criar equipe com nome contendo letras maiúsculas e minúsculas | RF07 | PE |
| CTN-TEAM-010 | Criar equipe com nome contendo números | RF07 | PE |
| CTN-TEAM-011 | Criar equipe com nome contendo caracteres especiais | RF07 | PE |
| CTN-TEAM-012 | Criar equipe com nome contendo espaços no início ou no final | RF07 | Heurística |
| CTN-TEAM-013 | Criar equipe com nome contendo múltiplos espaços entre palavras | RF07 | Heurística |

### Regra de negócio

**RN08 — O nome da equipe deve ser único.**

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TEAM-014 | Criar equipe utilizando um nome que ainda não existe no sistema | RN08 | PE |
| CTN-TEAM-015 | Tentar criar equipe utilizando um nome já cadastrado | RN08 | Tabela de Decisão |
| CTN-TEAM-016 | Tentar criar equipe utilizando nome já cadastrado com diferença apenas entre letras maiúsculas e minúsculas | RN08 | Tabela de Decisão |

---

## 15.4 Validação do Capitão

**Regra relacionada:** RN09 — O capitão é obrigatório.

### Particionamento de Equivalência (PE)

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TEAM-017 | Criar equipe selecionando um capitão válido | RN09 | PE |
| CTN-TEAM-018 | Tentar criar equipe sem selecionar um capitão | RN09 | PE |
| CTN-TEAM-019 | Tentar criar equipe com capitão inválido ou inexistente | RN09 | PE |

---

## 15.5 Validação da Quantidade de Jogadores

**Regra relacionada:** RN10 — A quantidade de jogadores deve ser maior que zero.

### Análise de Valor-Limite (AVL)

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TEAM-020 | Criar equipe informando 0 jogadores, abaixo do limite mínimo permitido | RN10 | AVL |
| CTN-TEAM-021 | Criar equipe informando 1 jogador, no limite mínimo permitido | RN10 | AVL |
| CTN-TEAM-022 | Criar equipe informando 2 jogadores, acima do limite mínimo permitido | RN10 | AVL |

### Particionamento de Equivalência (PE)

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TEAM-023 | Criar equipe informando quantidade de jogadores maior que zero | RN10 | PE |
| CTN-TEAM-024 | Tentar criar equipe informando quantidade de jogadores igual a zero | RN10 | PE |
| CTN-TEAM-025 | Tentar criar equipe informando quantidade negativa de jogadores | RN10 | PE |
| CTN-TEAM-026 | Tentar criar equipe informando valor não numérico para a quantidade de jogadores | RN10 | PE |

---

## 15.6 Validação da propriedade da equipe

**Regra relacionada:** RN11 — Uma equipe pertence a apenas um participante.

### Tabela de Decisão

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TEAM-027 | Participante cria uma equipe e a equipe fica vinculada ao participante responsável pela criação | RN11 | Tabela de Decisão |
| CTN-TEAM-028 | Participante tenta editar uma equipe pertencente a outro participante | RN11 | Tabela de Decisão |
| CTN-TEAM-029 | Participante tenta excluir uma equipe pertencente a outro participante | RN11 | Tabela de Decisão |

---

# ✏️ 16. Editar Equipe

### Requisito relacionado

- **RF08 — Editar equipe**
- **RN11 — Uma equipe pertence a apenas um participante**

---

## 16.1 Fluxo principal

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TEAM-030 | Participante editar sua própria equipe informando dados válidos | RF08 | PE |

---

## 16.2 Edição das informações

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TEAM-031 | Editar o nome da própria equipe | RF08 | PE |
| CTN-TEAM-032 | Editar o capitão da própria equipe | RF08 / RN09 | PE |
| CTN-TEAM-033 | Editar a quantidade de jogadores da própria equipe | RF08 / RN10 | PE |

---

## 16.3 Validação das regras durante a edição

### Nome da equipe

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TEAM-034 | Tentar alterar o nome da equipe para um nome já utilizado por outra equipe | RN08 | Tabela de Decisão |
| CTN-TEAM-035 | Alterar o nome da equipe mantendo o mesmo nome atual | RN08 | PE |

### Capitão

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TEAM-036 | Tentar editar a equipe removendo o capitão | RN09 | PE |
| CTN-TEAM-037 | Alterar o capitão para outro jogador válido | RN09 | PE |

### Quantidade de jogadores

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TEAM-038 | Alterar a quantidade de jogadores para 0 | RN10 | AVL |
| CTN-TEAM-039 | Alterar a quantidade de jogadores para 1 | RN10 | AVL |
| CTN-TEAM-040 | Alterar a quantidade de jogadores para 2 | RN10 | AVL |

---

## 16.4 Permissão para edição

**Regra relacionada:** RN11 — Uma equipe pertence a apenas um participante.

### Tabela de Decisão

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TEAM-041 | Participante edita sua própria equipe | RF08 / RN11 | Tabela de Decisão |
| CTN-TEAM-042 | Participante tenta editar equipe pertencente a outro participante | RF08 / RN11 | Tabela de Decisão |
| CTN-TEAM-043 | Usuário não autenticado tenta acessar a edição de uma equipe | RF08 | Tabela de Decisão |

---

# 🗑️ 17. Excluir Equipe

### Requisito relacionado

- **RF09 — Excluir equipe**
- **RN11 — Uma equipe pertence a apenas um participante**

---

## 17.1 Fluxo principal

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TEAM-044 | Participante excluir sua própria equipe | RF09 | PE |

---

## 17.2 Validação da exclusão

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TEAM-045 | Excluir uma equipe existente pertencente ao participante | RF09 | PE |
| CTN-TEAM-046 | Tentar excluir uma equipe inexistente | RF09 | PE |
| CTN-TEAM-047 | Tentar excluir uma equipe já excluída | RF09 | PE |

---

## 17.3 Permissão para exclusão

**Regra relacionada:** RN11 — Uma equipe pertence a apenas um participante.

### Tabela de Decisão

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TEAM-048 | Participante exclui sua própria equipe | RF09 / RN11 | Tabela de Decisão |
| CTN-TEAM-049 | Participante tenta excluir equipe pertencente a outro participante | RF09 / RN11 | Tabela de Decisão |
| CTN-TEAM-050 | Usuário não autenticado tenta acessar a exclusão de uma equipe | RF09 | Tabela de Decisão |

---

# 🔎 18. Testes Exploratórios

Os testes exploratórios serão utilizados para investigar comportamentos relacionados à criação, edição e exclusão de equipes que possam não estar totalmente representados nos requisitos.

| ID | Cenário | Requisito relacionado | Técnica |
|---|---|---|---|
| CTN-TEAM-051 | Criar múltiplas equipes consecutivamente | RF07 | Exploratório |
| CTN-TEAM-052 | Interromper o preenchimento durante a criação da equipe | RF07 | Exploratório |
| CTN-TEAM-053 | Editar diferentes informações da equipe consecutivamente | RF08 | Exploratório |
| CTN-TEAM-054 | Criar e excluir uma equipe imediatamente após sua criação | RF07 / RF09 | Exploratório |
| CTN-TEAM-055 | Excluir uma equipe e tentar acessá-la novamente | RF09 | Exploratório |
| CTN-TEAM-056 | Atualizar a página durante a criação de uma equipe | RF07 | Exploratório |
| CTN-TEAM-057 | Utilizar o botão Voltar do navegador durante a criação ou edição da equipe | RF07 / RF08 | Exploratório |
| CTN-TEAM-058 | Alternar entre equipes pertencentes a diferentes participantes | RN11 | Exploratório |
| CTN-TEAM-059 | Realizar operações consecutivas de edição e exclusão da mesma equipe | RF08 / RF09 | Exploratório |
| CTN-TEAM-060 | Tentar acessar diretamente por URL uma equipe pertencente a outro participante | RN11 | Exploratório |

---

# 📊 19. Resumo da Cobertura — Equipes

| Funcionalidade | Cenários |
|---|---|
| Criar Equipe | CTN-TEAM-001 a CTN-TEAM-029 |
| Editar Equipe | CTN-TEAM-030 a CTN-TEAM-043 |
| Excluir Equipe | CTN-TEAM-044 a CTN-TEAM-050 |
| Testes Exploratórios | CTN-TEAM-051 a CTN-TEAM-060 |

**Total de cenários especificados para Equipes: 60**

# 📝 20. Inscrições

A funcionalidade de inscrições contempla a solicitação de participação de equipes em torneios, o gerenciamento dessas solicitações pelos organizadores e a consulta do status da inscrição.

---

## 20.1 Solicitar Inscrição

### Requisitos relacionados

- **RF10 — Solicitar inscrição**
- **RN12 — Uma equipe não pode se inscrever duas vezes no mesmo torneio**
- **RN13 — Não é permitido ultrapassar o limite máximo de equipes**
- **RN14 — Não é permitido inscrever equipes após o início do torneio**

---

### Fluxo principal

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-INS-001 | Participante solicitar inscrição de sua equipe em um torneio disponível | RF10 | PE |

---

## 20.2 Validação da solicitação de inscrição

### Particionamento de Equivalência (PE)

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-INS-002 | Solicitar inscrição de equipe em torneio disponível | RF10 | PE |
| CTN-INS-003 | Tentar solicitar inscrição sem possuir uma equipe | RF10 | PE |
| CTN-INS-004 | Tentar solicitar inscrição em torneio inexistente | RF10 | PE |
| CTN-INS-005 | Tentar solicitar inscrição em torneio indisponível | RF10 | PE |

---

# 🔁 20.3 Inscrição duplicada

**Regra relacionada:** RN12 — Uma equipe não pode se inscrever duas vezes no mesmo torneio.

### Tabela de Decisão

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-INS-006 | Solicitar inscrição de uma equipe que ainda não está inscrita no torneio | RN12 | Tabela de Decisão |
| CTN-INS-007 | Tentar solicitar novamente a inscrição da mesma equipe no mesmo torneio | RN12 | Tabela de Decisão |
| CTN-INS-008 | Solicitar inscrição da mesma equipe em outro torneio | RN12 | Tabela de Decisão |

---

# 👥 20.4 Limite máximo de equipes

**Regra relacionada:** RN13 — Não é permitido ultrapassar o limite máximo de equipes.

### Análise de Valor-Limite (AVL)

A regra estabelece que o torneio possui um limite máximo de equipes. Portanto, os principais valores de fronteira são:

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-INS-009 | Solicitar inscrição quando ainda houver uma vaga disponível abaixo do limite máximo | RN13 | AVL |
| CTN-INS-010 | Solicitar inscrição quando o número de equipes atingir exatamente o limite máximo | RN13 | AVL |
| CTN-INS-011 | Tentar solicitar inscrição quando a quantidade de equipes já ultrapassaria o limite máximo | RN13 | AVL |

### Tabela de Decisão

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-INS-012 | Torneio possui vagas disponíveis e participante solicita inscrição | RN13 | Tabela de Decisão |
| CTN-INS-013 | Torneio atingiu o limite máximo e participante tenta solicitar inscrição | RN13 | Tabela de Decisão |

---

# 📅 20.5 Inscrição após início do torneio

**Regra relacionada:** RN14 — Não é permitido inscrever equipes após o início do torneio.

### Análise de Valor-Limite (AVL)

A relação entre o momento da inscrição e o início do torneio possui uma fronteira importante.

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-INS-014 | Solicitar inscrição antes do início do torneio | RN14 | AVL |
| CTN-INS-015 | Solicitar inscrição no momento do início do torneio | RN14 | AVL |
| CTN-INS-016 | Solicitar inscrição após o início do torneio | RN14 | AVL |

### Tabela de Decisão

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-INS-017 | Torneio ainda não iniciou e participante solicita inscrição | RN14 | Tabela de Decisão |
| CTN-INS-018 | Torneio já iniciou e participante tenta solicitar inscrição | RN14 | Tabela de Decisão |

---

# 🛡️ 21. Aprovar Inscrição

### Requisitos relacionados

- **RF11 — Aprovar inscrição**
- **RN15 — Apenas organizadores podem aprovar inscrições**

---

## 21.1 Fluxo principal

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-INS-019 | Organizador aprovar uma solicitação de inscrição pendente | RF11 | PE |

---

## 21.2 Validação dos status

O sistema possui os seguintes status de inscrição:

- Pendente;
- Aprovada;
- Recusada.

### Particionamento de Equivalência (PE)

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-INS-020 | Aprovar inscrição com status Pendente | RF11 | PE |
| CTN-INS-021 | Tentar aprovar uma inscrição já Aprovada | RF11 | PE |
| CTN-INS-022 | Tentar aprovar uma inscrição já Recusada | RF11 | PE |

---

## 21.3 Permissão para aprovação

**Regra relacionada:** RN15 — Apenas organizadores podem aprovar inscrições.

### Tabela de Decisão

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-INS-023 | Organizador aprovar uma solicitação pendente | RN15 | Tabela de Decisão |
| CTN-INS-024 | Participante tentar aprovar uma solicitação de inscrição | RN15 | Tabela de Decisão |
| CTN-INS-025 | Usuário não autenticado tentar aprovar uma solicitação | RN15 | Tabela de Decisão |

---

# ❌ 22. Recusar Inscrição

### Requisito relacionado

- **RF12 — Recusar inscrição**

---

## 22.1 Fluxo principal

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-INS-026 | Organizador recusar uma solicitação de inscrição pendente | RF12 | PE |

---

## 22.2 Validação dos status

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-INS-027 | Recusar inscrição com status Pendente | RF12 | PE |
| CTN-INS-028 | Tentar recusar uma inscrição já Aprovada | RF12 | PE |
| CTN-INS-029 | Tentar recusar uma inscrição já Recusada | RF12 | PE |

---

## 22.3 Permissão para recusar

Embora a RN15 mencione diretamente a aprovação, o RF12 determina que **Organizadores devem poder recusar solicitações**.

Por isso, o controle de acesso também será considerado.

### Tabela de Decisão

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-INS-030 | Organizador recusar uma solicitação pendente | RF12 | Tabela de Decisão |
| CTN-INS-031 | Participante tentar recusar uma solicitação de inscrição | RF12 | Tabela de Decisão |
| CTN-INS-032 | Usuário não autenticado tentar recusar uma solicitação | RF12 | Tabela de Decisão |

---

# 📊 23. Consultar Status da Inscrição

### Requisito relacionado

- **RF13 — Consultar status da inscrição**

---

## 23.1 Status disponíveis

### Particionamento de Equivalência (PE)

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-INS-033 | Consultar inscrição com status Pendente | RF13 | PE |
| CTN-INS-034 | Consultar inscrição com status Aprovada | RF13 | PE |
| CTN-INS-035 | Consultar inscrição com status Recusada | RF13 | PE |

---

## 23.2 Consulta da inscrição

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-INS-036 | Participante consultar o status de sua própria inscrição | RF13 | PE |
| CTN-INS-037 | Consultar uma inscrição inexistente | RF13 | PE |
| CTN-INS-038 | Tentar consultar uma inscrição sem estar autenticado | RF13 | Tabela de Decisão |

---

# 🔎 24. Testes Exploratórios

Os testes exploratórios serão utilizados para investigar comportamentos relacionados ao ciclo de vida das inscrições e às interações entre participante, equipe e torneio.

| ID | Cenário | Requisito relacionado | Técnica |
|---|---|---|---|
| CTN-INS-039 | Solicitar múltiplas inscrições em sequência | RF10 | Exploratório |
| CTN-INS-040 | Solicitar inscrição e atualizar a página imediatamente | RF10 | Exploratório |
| CTN-INS-041 | Solicitar inscrição e navegar para outra página antes da confirmação | RF10 | Exploratório |
| CTN-INS-042 | Alternar entre diferentes torneios durante solicitações de inscrição | RF10 | Exploratório |
| CTN-INS-043 | Aprovar e consultar imediatamente o status da inscrição | RF11 / RF13 | Exploratório |
| CTN-INS-044 | Recusar e consultar imediatamente o status da inscrição | RF12 / RF13 | Exploratório |
| CTN-INS-045 | Atualizar a página após aprovação de uma inscrição | RF11 | Exploratório |
| CTN-INS-046 | Atualizar a página após recusar uma inscrição | RF12 | Exploratório |
| CTN-INS-047 | Tentar solicitar inscrição próximo ao início do torneio | RN14 | Exploratório |
| CTN-INS-048 | Tentar solicitar inscrição próximo ao limite máximo de equipes | RN13 | Exploratório |
| CTN-INS-049 | Navegar entre diferentes inscrições durante a consulta de status | RF13 | Exploratório |

---

# 📊 25. Resumo da Cobertura — Inscrições

| Funcionalidade | Cenários |
|---|---|
| Solicitar Inscrição | CTN-INS-001 a CTN-INS-018 |
| Aprovar Inscrição | CTN-INS-019 a CTN-INS-025 |
| Recusar Inscrição | CTN-INS-026 a CTN-INS-032 |
| Consultar Status | CTN-INS-033 a CTN-INS-038 |
| Testes Exploratórios | CTN-INS-039 a CTN-INS-049 |

**Total de cenários especificados para Inscrições: 49**

# 📅 26. Partidas

A funcionalidade de partidas contempla a geração automática dos confrontos entre as equipes participantes, a definição de data e horário e a visualização das partidas geradas.

---

## 26.1 Gerar Partidas

### Requisito relacionado

- **RF14 — Gerar partidas**
- **RN16 — Uma equipe não pode jogar contra ela mesma**
- **RN17 — Não pode existir confronto duplicado**

---

## 26.2 Fluxo principal

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-PAR-001 | Organizador gerar automaticamente os confrontos entre equipes participantes | RF14 | PE |

---

## 26.3 Validação da geração dos confrontos

### Particionamento de Equivalência (PE)

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-PAR-002 | Gerar partidas com duas equipes participantes | RF14 | PE |
| CTN-PAR-003 | Gerar partidas com múltiplas equipes participantes | RF14 | PE |
| CTN-PAR-004 | Tentar gerar partidas sem equipes participantes | RF14 | PE |
| CTN-PAR-005 | Tentar gerar partidas com apenas uma equipe participante | RF14 | PE |

---

# 🚫 26.4 Equipe contra ela mesma

**Regra relacionada:** RN16 — Uma equipe não pode jogar contra ela mesma.

### Particionamento de Equivalência (PE)

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-PAR-006 | Gerar confronto entre duas equipes diferentes | RN16 | PE |
| CTN-PAR-007 | Tentar gerar confronto de uma equipe contra ela mesma | RN16 | PE |

### Teste Exploratório

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-PAR-008 | Explorar a geração de confrontos verificando se alguma equipe é associada contra ela mesma | RN16 | Exploratório |

---

# 🔁 26.5 Confrontos duplicados

**Regra relacionada:** RN17 — Não pode existir confronto duplicado.

Um confronto duplicado ocorre quando o mesmo par de equipes é registrado mais de uma vez no mesmo contexto de competição.

### Particionamento de Equivalência (PE)

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-PAR-009 | Gerar confronto entre duas equipes diferentes uma única vez | RN17 | PE |
| CTN-PAR-010 | Tentar gerar novamente um confronto já existente | RN17 | PE |

### Tabela de Decisão

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-PAR-011 | Duas equipes ainda não possuem confronto e o sistema gera a partida | RN17 | Tabela de Decisão |
| CTN-PAR-012 | Duas equipes já possuem confronto e o sistema tenta gerar o mesmo confronto novamente | RN17 | Tabela de Decisão |

---

# 📅 27. Data e Horário das Partidas

### Requisitos relacionados

- **RF16 — Definir data e horário**
- **RN18 — Cada partida deve possuir data e horário**
- **RN19 — Uma equipe não pode possuir duas partidas no mesmo horário**

---

## 27.1 Definição de data e horário

### Particionamento de Equivalência (PE)

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-PAR-013 | Definir data e horário válidos para uma partida | RF16 | PE |
| CTN-PAR-014 | Tentar criar partida sem informar a data | RN18 | PE |
| CTN-PAR-015 | Tentar criar partida sem informar o horário | RN18 | PE |
| CTN-PAR-016 | Tentar criar partida sem informar data e horário | RN18 | PE |

---

## 27.2 Validação de data e horário

### Análise de Valor-Limite (AVL)

Como a documentação não estabelece valores mínimos ou máximos específicos para data e horário, os testes de AVL serão aplicados principalmente às fronteiras de **conflito de horário entre partidas**.

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-PAR-017 | Equipe possui uma partida e uma nova partida é agendada em horário anterior | RN19 | AVL |
| CTN-PAR-018 | Equipe possui uma partida e uma nova partida é agendada exatamente no mesmo horário | RN19 | AVL |
| CTN-PAR-019 | Equipe possui uma partida e uma nova partida é agendada em horário posterior | RN19 | AVL |

---

# ⏰ 27.3 Conflito de horário

**Regra relacionada:** RN19 — Uma equipe não pode possuir duas partidas no mesmo horário.

### Tabela de Decisão

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-PAR-020 | Equipe não possui outra partida no mesmo horário | RN19 | Tabela de Decisão |
| CTN-PAR-021 | Equipe já possui outra partida no mesmo horário | RN19 | Tabela de Decisão |
| CTN-PAR-022 | Equipe possui outra partida, mas em horário diferente | RN19 | Tabela de Decisão |

---

# 👀 28. Visualizar Partidas

### Requisito relacionado

- **RF15 — Visualizar partidas**

---

## 28.1 Fluxo principal

### Particionamento de Equivalência (PE)

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-PAR-023 | Usuário visualizar partidas geradas | RF15 | PE |
| CTN-PAR-024 | Usuário visualizar torneio sem partidas geradas | RF15 | PE |

---

## 28.2 Visualização por usuário

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-PAR-025 | Organizador visualizar partidas do torneio | RF15 | PE |
| CTN-PAR-026 | Participante visualizar partidas do torneio | RF15 | PE |
| CTN-PAR-027 | Usuário não autenticado tentar visualizar partidas de área privada | RF15 | Tabela de Decisão |

---

# 🔎 29. Testes Exploratórios

Os testes exploratórios serão utilizados para investigar o comportamento da geração, organização e visualização das partidas.

| ID | Cenário | Requisito relacionado | Técnica |
|---|---|---|---|
| CTN-PAR-028 | Gerar partidas e atualizar a página imediatamente | RF14 | Exploratório |
| CTN-PAR-029 | Gerar partidas e acessar novamente o torneio | RF14 | Exploratório |
| CTN-PAR-030 | Tentar gerar partidas mais de uma vez para o mesmo conjunto de equipes | RF14 / RN17 | Exploratório |
| CTN-PAR-031 | Navegar entre diferentes torneios após gerar partidas | RF14 | Exploratório |
| CTN-PAR-032 | Alterar a data ou horário de uma partida e verificar os demais confrontos | RF16 / RN19 | Exploratório |
| CTN-PAR-033 | Visualizar partidas após atualizar a página | RF15 | Exploratório |
| CTN-PAR-034 | Alternar entre diferentes usuários durante a visualização das partidas | RF15 | Exploratório |
| CTN-PAR-035 | Tentar visualizar partidas imediatamente após sua geração | RF15 | Exploratório |

---

# 📊 30. Resumo da Cobertura — Partidas

| Funcionalidade | Cenários |
|---|---|
| Gerar Partidas | CTN-PAR-001 a CTN-PAR-012 |
| Data e Horário | CTN-PAR-013 a CTN-PAR-022 |
| Visualizar Partidas | CTN-PAR-023 a CTN-PAR-027 |
| Testes Exploratórios | CTN-PAR-028 a CTN-PAR-035 |

**Total de cenários especificados para Partidas: 35**

# 🏅 31. Resultados e Classificação

As funcionalidades de resultados e classificação estão diretamente relacionadas. O registro de um resultado deve atualizar automaticamente os dados da classificação do torneio.

A classificação apresenta:

- Posição;
- Equipe;
- Pontos;
- Jogos;
- Vitórias;
- Empates;
- Derrotas;
- Saldo de resultados.

### Sistema de pontuação

| Resultado | Pontos |
|---|---:|
| Vitória | 3 |
| Empate | 1 |
| Derrota | 0 |

---

# 🏅 32. Registrar Resultado

### Requisitos relacionados

- **RF17 — Registrar resultado**
- **RN20 — O placar não pode conter valores negativos**
- **RN21 — Apenas organizadores podem registrar resultados**

---

## 32.1 Fluxo principal

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-RES-001 | Organizador registrar resultado com valores numéricos válidos para as duas equipes | RF17 | PE |

---

## 32.2 Validação dos placares

### Particionamento de Equivalência (PE)

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-RES-002 | Registrar resultado com placar 0 para uma das equipes | RF17 | PE |
| CTN-RES-003 | Registrar resultado com placares positivos para as duas equipes | RF17 | PE |
| CTN-RES-004 | Tentar registrar resultado sem informar o placar de uma das equipes | RF17 | PE |
| CTN-RES-005 | Tentar registrar resultado sem informar nenhum dos placares | RF17 | PE |
| CTN-RES-006 | Tentar registrar resultado utilizando valor não numérico | RF17 | PE |

---

## 32.3 Valores-limite do placar

**Regra relacionada:** RN20 — O placar não pode conter valores negativos.

### Análise de Valor-Limite (AVL)

| ID | Cenário | Valor | Requisito | Técnica |
|---|---|---:|---|---|
| CTN-RES-007 | Registrar placar com valor imediatamente abaixo do limite permitido | -1 | RN20 | AVL |
| CTN-RES-008 | Registrar placar com o valor mínimo permitido | 0 | RN20 | AVL |
| CTN-RES-009 | Registrar placar com valor imediatamente acima do mínimo permitido | 1 | RN20 | AVL |

> A documentação não estabelece um valor máximo para o placar. Por isso, não será definido artificialmente um limite máximo para AVL.

---

## 32.4 Validação de resultados possíveis

### Tabela de Decisão

| ID | Cenário | Placar | Resultado esperado | Técnica |
|---|---|---|---|---|
| CTN-RES-010 | Equipe A possui mais pontos que a Equipe B | 1 × 0 | Vitória da Equipe A | Tabela de Decisão |
| CTN-RES-011 | Equipe A possui menos pontos que a Equipe B | 0 × 1 | Vitória da Equipe B | Tabela de Decisão |
| CTN-RES-012 | As duas equipes possuem a mesma pontuação | 1 × 1 | Empate | Tabela de Decisão |
| CTN-RES-013 | As duas equipes possuem placar zerado | 0 × 0 | Empate | Tabela de Decisão |

---

# 🔐 33. Permissão para Registrar Resultados

**Regra relacionada:** RN21 — Apenas organizadores podem registrar resultados.

### Tabela de Decisão

| ID | Cenário | Perfil | Resultado esperado | Técnica |
|---|---|---|---|---|
| CTN-RES-014 | Organizador registra resultado de uma partida | Organizador | Resultado registrado | Tabela de Decisão |
| CTN-RES-015 | Participante tenta registrar resultado | Participante | Ação bloqueada | Tabela de Decisão |
| CTN-RES-016 | Usuário não autenticado tenta registrar resultado | Não autenticado | Acesso bloqueado | Tabela de Decisão |

---

# 👀 34. Visualizar Resultados

### Requisito relacionado

- **RF18 — Visualizar resultado**
- **RN23 — Participantes podem visualizar resultados, mas não podem alterá-los**

---

## 34.1 Visualização

### Particionamento de Equivalência (PE)

| ID | Cenário | Perfil | Técnica |
|---|---|---|---|
| CTN-RES-017 | Participante visualizar resultado de uma partida já finalizada | Participante | PE |
| CTN-RES-018 | Organizador visualizar resultado de uma partida | Organizador | PE |
| CTN-RES-019 | Visualizar partida que ainda não possui resultado registrado | Usuário autenticado | PE |

---

## 34.2 Restrição de alteração

### Tabela de Decisão

| ID | Cenário | Perfil | Ação | Resultado esperado | Técnica |
|---|---|---|---|---|---|
| CTN-RES-020 | Participante visualiza resultado sem possibilidade de alteração | Participante | Visualizar | Resultado disponível sem edição | Tabela de Decisão |
| CTN-RES-021 | Participante tenta alterar resultado | Participante | Alterar | Ação bloqueada | Tabela de Decisão |
| CTN-RES-022 | Organizador acessa resultado registrado | Organizador | Visualizar | Resultado disponível | Tabela de Decisão |

---

# 📊 35. Atualização da Classificação

### Requisitos relacionados

- **RF19 — Atualizar classificação**
- **RN22 — Após registrar um resultado, a classificação deve ser recalculada automaticamente**

---

## 35.1 Atualização após vitória

| ID | Cenário | Resultado | Técnica |
|---|---|---|---|
| CTN-RES-023 | Registrar vitória de uma equipe e verificar atualização da classificação | 3 pontos para vencedora e 0 para perdedora | Tabela de Decisão |

---

## 35.2 Atualização após empate

| ID | Cenário | Resultado | Técnica |
|---|---|---|---|
| CTN-RES-024 | Registrar empate e verificar atualização da classificação | 1 ponto para cada equipe | Tabela de Decisão |

---

## 35.3 Atualização após derrota

| ID | Cenário | Resultado | Técnica |
|---|---|---|---|
| CTN-RES-025 | Registrar derrota de uma equipe e verificar atualização da classificação | 0 pontos para perdedora | Tabela de Decisão |

---

## 35.4 Atualização automática

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-RES-026 | Registrar resultado e verificar atualização automática da classificação | RN22 | Tabela de Decisão |
| CTN-RES-027 | Registrar resultado e atualizar a página para verificar a classificação | RN22 | Exploratório |
| CTN-RES-028 | Registrar resultados de partidas diferentes e verificar o recálculo acumulado da classificação | RN22 | Exploratório |

---

# 📈 36. Exibir Classificação

### Requisito relacionado

- **RF20 — Exibir classificação**

A classificação deve apresentar:

- Posição;
- Equipe;
- Pontos;
- Jogos;
- Vitórias;
- Empates;
- Derrotas;
- Saldo de resultados.

---

## 36.1 Dados apresentados

### Particionamento de Equivalência (PE)

| ID | Cenário | Informação | Técnica |
|---|---|---|---|
| CTN-RES-029 | Verificar exibição da posição das equipes | Posição | PE |
| CTN-RES-030 | Verificar exibição do nome das equipes | Equipe | PE |
| CTN-RES-031 | Verificar exibição da pontuação das equipes | Pontos | PE |
| CTN-RES-032 | Verificar exibição da quantidade de jogos | Jogos | PE |
| CTN-RES-033 | Verificar exibição da quantidade de vitórias | Vitórias | PE |
| CTN-RES-034 | Verificar exibição da quantidade de empates | Empates | PE |
| CTN-RES-035 | Verificar exibição da quantidade de derrotas | Derrotas | PE |
| CTN-RES-036 | Verificar exibição do saldo de resultados | Saldo | PE |

---

# 🏆 37. Pontuação da Classificação

### Tabela de Decisão

| ID | Condição | Pontos | Resultado |
|---|---|---:|---|
| CTN-RES-037 | Equipe vence a partida | 3 | Pontuação incrementada em 3 |
| CTN-RES-038 | Equipe empata a partida | 1 | Pontuação incrementada em 1 |
| CTN-RES-039 | Equipe perde a partida | 0 | Pontuação não incrementada |

---

# 🔢 38. Atualização dos indicadores

A classificação deve refletir os resultados registrados.

### Particionamento de Equivalência (PE)

| ID | Cenário | Técnica |
|---|---|---|
| CTN-RES-040 | Verificar incremento de jogos após registrar uma partida | PE |
| CTN-RES-041 | Verificar incremento de vitórias após uma vitória | PE |
| CTN-RES-042 | Verificar incremento de empates após um empate | PE |
| CTN-RES-043 | Verificar incremento de derrotas após uma derrota | PE |
| CTN-RES-044 | Verificar atualização do saldo de resultados após registrar uma partida | PE |

---

# 🧪 39. Testes Exploratórios

| ID | Cenário | Requisito relacionado | Técnica |
|---|---|---|---|
| CTN-RES-045 | Registrar resultados de várias partidas consecutivamente | RF17 / RF19 | Exploratório |
| CTN-RES-046 | Registrar resultados em partidas diferentes e observar a classificação | RF19 | Exploratório |
| CTN-RES-047 | Atualizar a página após registrar um resultado | RN22 | Exploratório |
| CTN-RES-048 | Navegar para outra página e retornar à classificação | RF20 | Exploratório |
| CTN-RES-049 | Visualizar classificação após diferentes combinações de vitórias, empates e derrotas | RF19 / RF20 | Exploratório |
| CTN-RES-050 | Alternar entre visualização de resultados e classificação | RF18 / RF20 | Exploratório |

---

# 📊 40. Resumo da Cobertura — Resultados e Classificação

| Funcionalidade | Cenários |
|---|---|
| Registrar Resultado | CTN-RES-001 a CTN-RES-013 |
| Permissões | CTN-RES-014 a CTN-RES-016 |
| Visualizar Resultados | CTN-RES-017 a CTN-RES-022 |
| Atualização da Classificação | CTN-RES-023 a CTN-RES-028 |
| Exibir Classificação | CTN-RES-029 a CTN-RES-036 |
| Pontuação | CTN-RES-037 a CTN-RES-039 |
| Indicadores da Classificação | CTN-RES-040 a CTN-RES-044 |
| Testes Exploratórios | CTN-RES-045 a CTN-RES-050 |

**Total de cenários especificados para Resultados e Classificação: 50**

