# 🗺️ Cenários de Teste

## 🏆 ArenaCup — Sistema Web de Gerenciamento de Torneios

### 📌 Informações do Documento

| Informação | Detalhe |
|---|---|
| **Projeto** | ArenaCup |
| **Documento** | Cenários de Teste |
| **Versão** | 1.13 |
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

| ID           | Cenário                             | Requisito | Técnica |
| ------------ | ----------------------------------- | --------- | ------- |
| CTN-TOUR-028 | Criar torneio com período válido    | RN04      | PE      |

---
# 👥 10.6 Validação do Número Máximo de Equipes

**Regra relacionada:** RN05 — O número máximo de equipes deve ser maior que zero.

### Análise de Valor-Limite (AVL)

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TOUR-029 | Criar torneio informando 0 como número máximo de equipes | RN05 | AVL |
| CTN-TOUR-030 | Criar torneio informando 1 como número máximo de equipes | RN05 | AVL |
| CTN-TOUR-031 | Criar torneio informando 2 como número máximo de equipes | RN05 | AVL |

### Particionamento de Equivalência (PE)

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TOUR-032 | Criar torneio informando número máximo de equipes maior que zero | RN05 | PE |
| CTN-TOUR-033 | Tentar criar torneio informando número negativo de equipes | RN05 | PE |
| CTN-TOUR-034 | Tentar criar torneio informando valor não numérico para o limite de equipes | RN05 | PE |
| CTN-TOUR-035 | Tentar criar torneio informando número decimal de equipes | RN05 | PE |

### Validação de entrada extensa

> Embora o requisito RN05 não estabeleça limite de caracteres para o campo, será verificado o comportamento da aplicação diante de uma entrada excessivamente longa.

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TOUR-036 | Criar torneio informando mais de 200 caracteres no campo Número máximo de equipes | RN05 | Heurística |

---
## 📍 10.7 Validação do Local

### Particionamento de Equivalência (PE)

| ID           | Cenário                                                        | Requisito | Técnica    |
| ------------ | -------------------------------------------------------------- | --------- | ---------- |
| CTN-TOUR-037 | Criar torneio informando local válido                          | RF04      | PE         |
| CTN-TOUR-038 | Criar torneio com local contendo letras e números              | RF04      | PE         |
| CTN-TOUR-039 | Criar torneio com local contendo caracteres especiais          | RF04      | PE         |
| CTN-TOUR-040 | Criar torneio com local contendo espaços no início ou no final | RF04      | PE         |
| CTN-TOUR-041 | Criar torneio com local contendo apenas espaços                | RF04      | PE         |
| CTN-TOUR-042 | Criar torneio com local contendo apenas números                | RF04      | PE         |
| CTN-TOUR-043 | Criar torneio com local contendo apenas caracteres especiais   | RF04      | PE         |

### Análise de Valor-Limite (AVL)

> O requisito RF04 não estabelece formalmente uma quantidade mínima ou máxima de caracteres para o campo Local. Entretanto, serão avaliados valores extremos para verificar o comportamento da validação e da interface.

| ID           | Cenário                                                 | Requisito | Técnica |
| ------------ | ------------------------------------------------------- | --------- | ------- |
| CTN-TOUR-044 | Criar torneio com local contendo apenas um caractere    | RF04      | AVL     |
| CTN-TOUR-045 | Criar torneio com local contendo mais de 200 caracteres | RF04      | AVL     |
---

# 🔐 10.8 Permissão para Criação de Torneios

**Regra relacionada:** RN06 — Apenas organizadores podem criar torneios.

### Tabela de Decisão

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TOUR-046 | Organizador autenticado acessa a funcionalidade de criação de torneios | RN06 | Tabela de Decisão |
| CTN-TOUR-047 | Participante autenticado tenta acessar a funcionalidade de criação de torneios | RN06 | Tabela de Decisão |
| CTN-TOUR-048 | Usuário não autenticado tenta acessar a funcionalidade de criação de torneios | RN06 | Tabela de Decisão |

---

# ✏️ 11. Editar Torneio

### Requisitos relacionados

- **RF05 — Editar torneio**
- **RN07 — Após o início do torneio, não será permitido editar suas configurações principais**

---

## 11.1 Fluxo principal

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TOUR-049 | Organizador editar informações de um torneio antes do início da competição | RF05 | PE |

---

## 11.2 Edição das informações

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TOUR-050 | Editar nome do torneio antes do início da competição | RF05 | PE |
| CTN-TOUR-051 | Editar modalidade do torneio antes do início da competição | RF05 | PE |
| CTN-TOUR-052 | Editar data de início antes do início da competição | RF05 | PE |
| CTN-TOUR-053 | Editar data de término antes do início da competição | RF05 | PE |
| CTN-TOUR-054 | Editar local antes do início da competição | RF05 | PE |
| CTN-TOUR-055 | Editar número máximo de equipes antes do início da competição | RF05 | PE |

---

## 11.3 Validação da edição após início do torneio

**Regra relacionada:** RN07 — Após o início do torneio, não será permitido editar suas configurações principais.

### Tabela de Decisão

| ID           | Cenário                                                      | Requisito | Técnica           |
| ------------ | ------------------------------------------------------------ | --------- | ----------------- |
| CTN-TOUR-056 | Tentar acessar a edição de um torneio após seu início        | RN07      | Tabela de Decisão |

---

# 🛑 12. Encerrar Torneio

### Requisito relacionado

- **RF06 — Encerrar torneio**

---

## 12.1 Fluxo principal

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TOUR-057 | Organizador encerra um torneio existente | RF06 | PE |

---

## 12.2 Validação da funcionalidade

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TOUR-058 | Tentar encerrar um torneio inexistente | RF06 | PE |
| CTN-TOUR-059 | Tentar encerrar um torneio já encerrado | RF06 | PE |


---

# 📊 14. Resumo da Cobertura — Torneios

| Funcionalidade                         | Cenários                    |
| -------------------------------------- | --------------------------- |
| Criar Torneio                          | CTN-TOUR-001 a CTN-TOUR-048 |
| Editar Torneio                         | CTN-TOUR-049 a CTN-TOUR-056 |
| Encerrar Torneio                       | CTN-TOUR-057 a CTN-TOUR-059 |

**Total de cenários especificados para Torneios: 59**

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

| ID           | Cenário                                                   | Requisito | Técnica    |
| ------------ | --------------------------------------------------------- | --------- | ---------- |
| CTN-TEAM-006 | Criar equipe com nome válido                             | RF07      | PE         |
| CTN-TEAM-007 | Criar equipe com nome contendo letras maiúsculas         | RF07      | PE         |
| CTN-TEAM-008 | Criar equipe com nome contendo letras minúsculas         | RF07      | PE         |
| CTN-TEAM-009 | Criar equipe com nome contendo letras maiúsculas e minúsculas | RF07  | PE         |
| CTN-TEAM-010 | Criar equipe com nome contendo números                    | RF07      | PE         |
| CTN-TEAM-011 | Criar equipe com nome contendo caracteres especiais       | RF07      | PE         |
| CTN-TEAM-012 | Criar equipe com nome contendo espaços no início ou no final | RF07 | Heurística |
| CTN-TEAM-013 | Criar equipe com nome contendo múltiplos espaços entre palavras | RF07 | Heurística |
| CTN-TEAM-014 | Criar equipe com nome 1 caracteres                      | RF07      | Heurística |
| CTN-TEAM-015 | Criar equipe com nome mais de 200 caracteres                      | RF07      | Heurística |
| CTN-TEAM-016 | Criar equipe com nome contendo apenas espaços             | RF07      | PE         |

### Regra de negócio

**RN08 — O nome da equipe deve ser único.**

| ID           | Cenário                                                                                                      | Requisito | Técnica           |
| ------------ | ------------------------------------------------------------------------------------------------------------ | --------- | ----------------- |
| CTN-TEAM-017 | Criar equipe utilizando um nome que ainda não existe no sistema                                             | RN08      | PE                |
| CTN-TEAM-018 | Tentar criar equipe utilizando um nome já cadastrado                                                        | RN08      | Tabela de Decisão |
| CTN-TEAM-019 | Tentar criar equipe utilizando nome já cadastrado com diferença apenas entre letras maiúsculas e minúsculas | RN08      | Tabela de Decisão |
| CTN-TEAM-020 | Tentar criar equipe utilizando nome já cadastrado com diferença apenas pela presença de acentos             | RN08      | Tabela de Decisão |

---

## 15.4 Validação do Capitão

**Regra relacionada:** RN09 — O capitão é obrigatório.

### Particionamento de Equivalência (PE)

| ID           | Cenário                                                  | Requisito | Técnica |
| ------------ | -------------------------------------------------------- | --------- | ------- |
| CTN-TEAM-021 | Criar equipe selecionando um capitão válido              | RN09      | PE      |
| CTN-TEAM-022 | Tentar criar equipe sem selecionar um capitão            | RN09      | PE      |
| CTN-TEAM-023 | Criar equipe com capitão contendo apenas números         | RN09      | PE      |
| CTN-TEAM-024 | Criar equipe com capitão contendo apenas caracteres especiais | RN09 | PE |
| CTN-TEAM-025 | Criar equipe com capitão contendo apenas espaços         | RN09      | PE      |
| CTN-TEAM-026 | Criar equipe com capitão contendo espaços no início ou no final | RN09 | Heurística |

### Análise de Valor-Limite (AVL)

> O requisito RN09 não estabelece formalmente uma quantidade mínima ou máxima de caracteres para o nome do capitão. Entretanto, serão avaliados valores extremos para verificar o comportamento da validação e da interface.

| ID           | Cenário                                                     | Requisito | Técnica |
| ------------ | ----------------------------------------------------------- | --------- | ------- |
| CTN-TEAM-027 | Criar equipe com capitão contendo apenas um caractere       | RN09      | AVL     |
| CTN-TEAM-028 | Criar equipe com capitão contendo mais de 200 caracteres    | RN09      | AVL     |

---

## 15.5 Validação da Quantidade de Jogadores

**Regra relacionada:** RN10 — A quantidade de jogadores deve ser maior que zero.

### Análise de Valor-Limite (AVL)

| ID           | Cenário                                                                | Requisito | Técnica |
| ------------ | ---------------------------------------------------------------------- | --------- | ------- |
| CTN-TEAM-029 | Criar equipe informando 0 jogadores, abaixo do limite mínimo permitido | RN10      | AVL     |
| CTN-TEAM-030 | Criar equipe informando 1 jogador, no limite mínimo permitido         | RN10      | AVL     |
| CTN-TEAM-031 | Criar equipe informando 2 jogadores, acima do limite mínimo permitido  | RN10      | AVL     |

### Particionamento de Equivalência (PE)

| ID           | Cenário                                                                     | Requisito | Técnica |
| ------------ | --------------------------------------------------------------------------- | --------- | ------- |
| CTN-TEAM-032 | Tentar criar equipe informando quantidade negativa de jogadores             | RN10      | PE      |
| CTN-TEAM-033 | Tentar criar equipe informando valor não numérico para a quantidade de jogadores | RN10 | PE |
| CTN-TEAM-034 | Tentar criar equipe informando quantidade decimal de jogadores              | RN10      | PE      |
| CTN-TEAM-035 | Tentar criar equipe informando caracteres especiais na quantidade de jogadores | RN10   | PE      |

### Validação de entrada extensa

> O requisito RN10 estabelece apenas que a quantidade de jogadores deve ser maior que zero. Entretanto, será avaliado o comportamento da aplicação diante de uma entrada excessivamente grande.

| ID           | Cenário                                                                      | Requisito | Técnica    |
| ------------ | ---------------------------------------------------------------------------- | --------- | ---------- |
| CTN-TEAM-036 | Tentar criar equipe informando uma quantidade excessivamente grande de jogadores | RN10 | Heurística |
---

# ✏️ 16. Editar Equipe

### Requisito relacionado

- **RF08 — Editar equipe**
- **RN11 — Uma equipe pertence a apenas um participante**

---

## 16.1 Fluxo principal

| ID           | Cenário                                                       | Requisito | Técnica |
| ------------ | ------------------------------------------------------------- | --------- | ------- |
| CTN-TEAM-037 | Participante editar sua própria equipe informando dados válidos | RF08      | PE      |
| CTN-TEAM-038 | Participante editar equipe já vinculada a um torneio          | RF08      | PE      |

---

## 16.3 Validação das regras durante a edição

### Nome da equipe

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TEAM-039 | Alterar o nome da equipe mantendo o mesmo nome atual | RN08 | PE |


---

# 🗑️ 17. Excluir Equipe

### Requisito relacionado

- **RF09 — Excluir equipe**
- **RN11 — Uma equipe pertence a apenas um participante**

---

## 17.1 Fluxo principal

| ID | Cenário | Requisito | Técnica |
|---|---|---|---|
| CTN-TEAM-040 | Participante excluir sua própria equipe | RF09 | PE |

---
## 17.2 Validação da exclusão

| ID           | Cenário                                                     | Requisito | Técnica |
| ------------ | ----------------------------------------------------------- | --------- | ------- |
| CTN-TEAM-041 | Tentar excluir equipe já inscrita em um torneio              | RF09      | PE      |

---

# 📊 19. Resumo da Cobertura — Equipes

| Funcionalidade       | Cenários                    |
| -------------------- | --------------------------- |
| Criar Equipe         | CTN-TEAM-001 a CTN-TEAM-036 |
| Editar Equipe        | CTN-TEAM-037 a CTN-TEAM-039 |
| Excluir Equipe       | CTN-TEAM-040 a CTN-TEAM-041 |

**Total de cenários especificados para Equipes: 41**

---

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

| ID          | Cenário                                                               | Requisito | Técnica |
| ----------- | --------------------------------------------------------------------- | --------- | ------- |
| CTN-INS-001 | Participante solicitar inscrição de sua equipe em um torneio disponível | RF10 | PE |

---

## 20.2 Validação da solicitação de inscrição

### Particionamento de Equivalência (PE)

| ID          | Cenário                                                        | Requisito | Técnica |
| ----------- | -------------------------------------------------------------- | --------- | ------- |
| CTN-INS-002 | Tentar solicitar inscrição sem possuir uma equipe             | RF10      | PE      |
| CTN-INS-003 | Tentar solicitar inscrição em torneio inexistente              | RF10      | PE      |
| CTN-INS-004 | Tentar solicitar inscrição em torneio encerrado                | RF10      | PE      |

---

# 🔁 20.3 Inscrição duplicada

**Regra relacionada:** RN12 — Uma equipe não pode se inscrever duas vezes no mesmo torneio.

### Tabela de Decisão

| ID          | Cenário                                                                 | Requisito | Técnica           |
| ----------- | ----------------------------------------------------------------------- | --------- | ----------------- |
| CTN-INS-005 | Tentar solicitar novamente a inscrição da mesma equipe no mesmo torneio | RN12      | Tabela de Decisão |
| CTN-INS-006 | Solicitar inscrição da mesma equipe em outro torneio                    | RN12      | Tabela de Decisão |

> O cenário de inscrição de uma equipe que ainda não está inscrita já é coberto pelo CTN-INS-001, portanto não é repetido aqui.

---

# 👥 20.4 Limite máximo de equipes

**Regra relacionada:** RN13 — Não é permitido ultrapassar o limite máximo de equipes.

> A quantidade de solicitações pendentes pode ser superior ao limite máximo de equipes, pois as inscrições ainda dependem da aprovação do organizador. Dessa forma, a validação do limite deve considerar as equipes efetivamente aprovadas no torneio.

### Análise de Valor-Limite (AVL)

| ID          | Cenário                                                                                 | Requisito | Técnica |
| ----------- | --------------------------------------------------------------------------------------- | --------- | ------- |
| CTN-INS-007 | Solicitar inscrição quando ainda houver vaga disponível no torneio                      | RN13      | AVL     |
| CTN-INS-008 | Aprovar inscrição quando a quantidade de equipes aprovadas atingir exatamente o limite máximo | RN13 | AVL |
| CTN-INS-009 | Tentar aprovar inscrição quando o torneio já atingiu o limite máximo de equipes        | RN13      | AVL     |

---

# 📅 20.5 Inscrição após início do torneio

**Regra relacionada:** RN14 — Não é permitido inscrever equipes após o início do torneio.

### Análise de Valor-Limite (AVL)

| ID          | Cenário                                                        | Requisito | Técnica |
| ----------- | -------------------------------------------------------------- | --------- | ------- |
| CTN-INS-010 | Solicitar inscrição antes do início do torneio                 | RN14      | AVL     |
| CTN-INS-011 | Tentar solicitar inscrição no dia do início do torneio         | RN14      | AVL     |
| CTN-INS-012 | Tentar solicitar inscrição após o início do torneio             | RN14      | AVL     |
---

# 🛡️ 21. Aprovar Inscrição

### Requisitos relacionados

- **RF11 — Aprovar inscrição**
- **RN15 — Apenas organizadores podem aprovar inscrições**

---

## 21.1 Fluxo principal

| ID          | Cenário                                                            | Requisito | Técnica |
| ----------- | ------------------------------------------------------------------ | --------- | ------- |
| CTN-INS-013 | Organizador aprovar uma solicitação de inscrição pendente          | RF11      | PE      |

---

## 21.2 Validação dos status

O sistema possui os seguintes status de inscrição:

- Pendente;
- Aprovada;
- Recusada.

### Particionamento de Equivalência (PE)

| ID          | Cenário                                                     | Requisito | Técnica |
| ----------- | ----------------------------------------------------------- | --------- | ------- |
| CTN-INS-014 | Aprovar inscrição com status Pendente                       | RF11      | PE      |
| CTN-INS-015 | Tentar aprovar uma inscrição já Aprovada                    | RF11      | PE      |
| CTN-INS-016 | Tentar aprovar uma inscrição já Recusada                    | RF11      | PE      |

> O cenário de aprovação de uma inscrição pendente já é contemplado pelo fluxo principal, mas é mantido nesta seção para representar explicitamente a validação do status Pendente.

---

## 21.3 Permissão para aprovação

**Regra relacionada:** RN15 — Apenas organizadores podem aprovar inscrições.

### Tabela de Decisão

| ID          | Cenário                                                                                  | Requisito | Técnica           |
| ----------- | ---------------------------------------------------------------------------------------- | --------- | ----------------- |
| CTN-INS-017 | Participante tentar aprovar uma solicitação de inscrição                                | RN15      | Tabela de Decisão |
| CTN-INS-018 | Usuário não autenticado tentar aprovar uma solicitação de inscrição                     | RN15      | Tabela de Decisão |

> O cenário de organizador aprovando uma solicitação pendente já é contemplado pelo CTN-INS-013 e, portanto, não é repetido aqui.

---

# ❌ 22. Recusar Inscrição

### Requisito relacionado

- **RF12 — Recusar inscrição**

---

## 22.1 Fluxo principal

| ID          | Cenário                                                             | Requisito | Técnica |
| ----------- | ------------------------------------------------------------------- | --------- | ------- |
| CTN-INS-019 | Organizador recusar uma solicitação de inscrição pendente           | RF12      | PE      |

---

## 22.2 Validação dos status

### Particionamento de Equivalência (PE)

| ID          | Cenário                                                       | Requisito | Técnica |
| ----------- | ------------------------------------------------------------- | --------- | ------- |
| CTN-INS-020 | Tentar recusar uma inscrição já Aprovada                      | RF12      | PE      |
| CTN-INS-021 | Tentar recusar uma inscrição já Recusada                      | RF12      | PE      |

> O cenário de recusar uma inscrição com status Pendente já é contemplado pelo CTN-INS-019 e, portanto, não é repetido aqui.

---

## 22.3 Permissão para recusar

Embora a RN15 mencione diretamente a aprovação, o RF12 determina que **Organizadores devem poder recusar solicitações**.

Por isso, o controle de acesso também será considerado.

### Tabela de Decisão

| ID          | Cenário                                                                                  | Requisito | Técnica           |
| ----------- | ---------------------------------------------------------------------------------------- | --------- | ----------------- |
| CTN-INS-022 | Participante tentar recusar uma solicitação de inscrição                                | RF12      | Tabela de Decisão |
| CTN-INS-023 | Usuário não autenticado tentar recusar uma solicitação de inscrição                     | RF12      | Tabela de Decisão |

---

# 📊 23. Resumo da Cobertura — Inscrições

| Funcionalidade       | Cenários                  |
| -------------------- | ------------------------- |
| Solicitar Inscrição  | CTN-INS-001 a CTN-INS-012 |
| Aprovar Inscrição    | CTN-INS-013 a CTN-INS-018 |
| Recusar Inscrição    | CTN-INS-019 a CTN-INS-023 |
| Testes Exploratórios | —                         |

**Total de cenários especificados para Inscrições: 23**

---

# 📅 26. Partidas

A funcionalidade de partidas contempla a geração automática dos confrontos entre as equipes participantes e a visualização das partidas geradas.

---

## 26.1 Gerar Partidas

### Requisito relacionado

- **RF14 — Gerar partidas**
- **RN16 — Uma equipe não pode jogar contra ela mesma**
- **RN17 — Não pode existir confronto duplicado**

---

## 26.2 Fluxo principal

| ID          | Cenário                                                                                 | Requisito | Técnica |
| ----------- | --------------------------------------------------------------------------------------- | --------- | ------- |
| CTN-PAR-001 | Organizador gerar automaticamente os confrontos entre equipes participantes             | RF14      | PE      |

---

## 26.3 Validação da geração dos confrontos

### Particionamento de Equivalência (PE)

| ID          | Cenário                                                                                 | Requisito | Técnica |
| ----------- | --------------------------------------------------------------------------------------- | --------- | ------- |
| CTN-PAR-002 | Gerar partidas com duas equipes participantes                                           | RF14      | PE      |
| CTN-PAR-003 | Gerar partidas com múltiplas equipes participantes                                      | RF14      | PE      |
| CTN-PAR-004 | Tentar gerar partidas sem equipes participantes                                         | RF14      | PE      |
| CTN-PAR-005 | Tentar gerar partidas com apenas uma equipe participante                                | RF14      | PE      |

---

## 26.4 Validação do período das partidas

| ID          | Cenário                                                        | Requisito | Técnica |
| ----------- | -------------------------------------------------------------- | --------- | ------- |
| CTN-PAR-006 | Gerar partidas respeitando o período definido para o torneio  | RF14      | PE      |

> Este cenário permite verificar se as datas geradas automaticamente permanecem dentro do período definido para o torneio.

---

# 🚫 26.5 Equipe contra ela mesma

**Regra relacionada:** RN16 — Uma equipe não pode jogar contra ela mesma.

### Particionamento de Equivalência (PE)

| ID          | Cenário                                                        | Requisito | Técnica |
| ----------- | -------------------------------------------------------------- | --------- | ------- |
| CTN-PAR-007 | Gerar confronto entre duas equipes diferentes                  | RN16      | PE      |
| CTN-PAR-008 | Tentar gerar confronto de uma equipe contra ela mesma           | RN16      | PE      |

---

# 🔁 26.6 Confrontos duplicados

**Regra relacionada:** RN17 — Não pode existir confronto duplicado.

### Particionamento de Equivalência (PE)

| ID          | Cenário                                                        | Requisito | Técnica |
| ----------- | -------------------------------------------------------------- | --------- | ------- |
| CTN-PAR-009 | Gerar confronto entre duas equipes diferentes uma única vez    | RN17      | PE      |
| CTN-PAR-010 | Tentar gerar novamente os confrontos de equipes que já possuem partidas | RN17 | PE |

### Tabela de Decisão

| ID          | Cenário                                                                 | Requisito | Técnica           |
| ----------- | ----------------------------------------------------------------------- | --------- | ----------------- |
| CTN-PAR-011 | Gerar partidas para equipes que ainda não possuem confrontos             | RN17      | Tabela de Decisão |
| CTN-PAR-012 | Tentar gerar novamente partidas para equipes que já possuem confrontos   | RN17      | Tabela de Decisão |

---

# 👀 27. Visualizar Partidas

### Requisito relacionado

- **RF15 — Visualizar partidas**

---

## 27.1 Fluxo principal

### Particionamento de Equivalência (PE)

| ID          | Cenário                                      | Requisito | Técnica |
| ----------- | -------------------------------------------- | --------- | ------- |
| CTN-PAR-013 | Usuário visualizar partidas geradas           | RF15      | PE      |

---

# 📊 28. Resumo da Cobertura — Partidas

| Funcionalidade                    | Cenários                    |
| --------------------------------- | --------------------------- |
| Gerar Partidas                    | CTN-PAR-001 a CTN-PAR-011 |
| Visualizar Partidas               | CTN-PAR-012 a CTN-PAR-013 |

**Total de cenários especificados para Partidas: 13**

--- 
# 🏅 29. Resultados e Classificação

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

### Particionamento de Equivalência (PE)

| ID          | Cenário                                                                                  | Requisito | Técnica |
| ----------- | ---------------------------------------------------------------------------------------- | --------- | ------- |
| CTN-RES-001 | Organizador registrar resultado com valores numéricos válidos para as duas equipes       | RF17      | PE      |

---

## 32.2 Validação dos placares

### Particionamento de Equivalência (PE)

| ID          | Cenário                                                                 | Requisito | Técnica |
| ----------- | ----------------------------------------------------------------------- | --------- | ------- |
| CTN-RES-002 | Registrar resultado com placar 0 para uma das equipes                   | RF17      | PE      |
| CTN-RES-003 | Registrar resultado com placares positivos para as duas equipes         | RF17      | PE      |
| CTN-RES-004 | Tentar registrar resultado sem informar o placar de uma das equipes     | RF17      | PE      |
| CTN-RES-005 | Tentar registrar resultado sem informar nenhum dos placares              | RF17      | PE      |
| CTN-RES-006 | Tentar registrar resultado utilizando valor não numérico                 | RF17      | PE      |

---

## 32.3 Valores-limite do placar

**Regra relacionada:** RN20 — O placar não pode conter valores negativos.

### Análise de Valor-Limite (AVL)

| ID          | Cenário                                                               | Valor | Requisito | Técnica |
| ----------- | --------------------------------------------------------------------- | ----: | --------- | ------- |
| CTN-RES-007 | Tentar registrar placar com valor imediatamente abaixo do mínimo     | -1    | RN20      | AVL     |
| CTN-RES-008 | Registrar placar com o valor mínimo permitido                        | 0     | RN20      | AVL     |
| CTN-RES-009 | Registrar placar com valor imediatamente acima do mínimo permitido   | 1     | RN20      | AVL     |

> A documentação não estabelece um valor máximo para o placar. Portanto, não será definido artificialmente um limite máximo para AVL.

---

## 32.4 Validação dos resultados possíveis

### Tabela de Decisão

| ID          | Cenário                                    | Placar | Resultado esperado | Requisito | Técnica           |
| ----------- | ------------------------------------------ | ------ | ------------------ | --------- | ----------------- |
| CTN-RES-010 | Equipe A vence a partida                   | 1 × 0  | Vitória da Equipe A | RF17      | Tabela de Decisão |
| CTN-RES-011 | Equipe B vence a partida                   | 0 × 1  | Vitória da Equipe B | RF17      | Tabela de Decisão |
| CTN-RES-012 | As duas equipes possuem a mesma pontuação  | 1 × 1  | Empate              | RF17      | Tabela de Decisão |
| CTN-RES-013 | As duas equipes possuem placar zerado      | 0 × 0  | Empate              | RF17      | Tabela de Decisão |

---

## 32.5 Controle de acesso e alteração de resultados

**Regra relacionada:** RN21 — Apenas organizadores podem registrar resultados.

### Tabela de Decisão

| ID          | Cenário                                                                 | Perfil       | Resultado esperado | Requisito | Técnica           |
| ----------- | ----------------------------------------------------------------------- | ------------ | ------------------ | --------- | ----------------- |
| CTN-RES-014 | Participante tentar registrar resultado de uma partida                  | Participante | Ação bloqueada     | RN21      | Tabela de Decisão |
| CTN-RES-015 | Usuário não autenticado tentar registrar resultado de uma partida       | Não autenticado | Acesso bloqueado | RN21      | Tabela de Decisão |
| CTN-RES-016 | Organizador alterar o resultado de uma partida que já possui resultado  | Organizador  | Resultado alterado | RF17      | Tabela de Decisão |

> O CTN-RES-016 foi incluído a partir do comportamento observado durante a execução: o sistema permite que o organizador altere um resultado já registrado.

---

# 👀 33. Visualizar Resultados

### Requisitos relacionados

- **RF18 — Visualizar resultado**
- **RN23 — Participantes podem visualizar resultados, mas não podem alterá-los**

---

## 33.1 Visualização

### Particionamento de Equivalência (PE)

| ID          | Cenário                                                                  | Perfil              | Requisito | Técnica |
| ----------- | ------------------------------------------------------------------------ | ------------------- | --------- | ------- |
| CTN-RES-017 | Participante visualizar resultado de uma partida já finalizada          | Participante        | RF18      | PE      |
| CTN-RES-018 | Organizador visualizar resultado de uma partida já finalizada           | Organizador         | RF18      | PE      |
| CTN-RES-019 | Visualizar partida que ainda não possui resultado registrado             | Usuário autenticado | RF18      | PE      |

---

## 33.2 Restrição de alteração

### Tabela de Decisão

| ID          | Cenário                                                        | Perfil       | Ação       | Resultado esperado              | Requisito | Técnica           |
| ----------- | -------------------------------------------------------------- | ------------ | ---------- | ------------------------------- | --------- | ----------------- |
| CTN-RES-020 | Participante visualizar resultado sem possibilidade de edição  | Participante | Visualizar | Resultado disponível sem edição | RN23      | Tabela de Decisão |
| CTN-RES-021 | Participante tentar alterar resultado                          | Participante | Alterar    | Ação bloqueada                  | RN23      | Tabela de Decisão |
| CTN-RES-022 | Organizador acessar resultado registrado                       | Organizador  | Visualizar | Resultado disponível             | RF18      | Tabela de Decisão |

---

# 📊 34. Atualização da Classificação

### Requisitos relacionados

- **RF19 — Atualizar classificação**
- **RN22 — Após registrar um resultado, a classificação deve ser recalculada automaticamente**

---

## 34.1 Atualização após vitória

| ID          | Cenário                                                            | Resultado esperado                           | Requisito | Técnica           |
| ----------- | ------------------------------------------------------------------ | --------------------------------------------- | --------- | ----------------- |
| CTN-RES-023 | Registrar vitória de uma equipe e verificar classificação           | 3 pontos para vencedora e 0 para perdedora    | RN22      | Tabela de Decisão |

---

## 34.2 Atualização após empate

| ID          | Cenário                                             | Resultado esperado       | Requisito | Técnica           |
| ----------- | --------------------------------------------------- | ------------------------ | --------- | ----------------- |
| CTN-RES-024 | Registrar empate e verificar classificação           | 1 ponto para cada equipe | RN22      | Tabela de Decisão |

---

## 34.3 Atualização após derrota

| ID          | Cenário                                                            | Resultado esperado        | Requisito | Técnica           |
| ----------- | ------------------------------------------------------------------ | ------------------------- | --------- | ----------------- |
| CTN-RES-025 | Registrar derrota de uma equipe e verificar classificação           | 0 pontos para perdedora   | RN22      | Tabela de Decisão |

---

## 34.4 Atualização automática

| ID          | Cenário                                                                                  | Requisito | Técnica       |
| ----------- | ---------------------------------------------------------------------------------------- | --------- | ------------- |
| CTN-RES-026 | Registrar resultado e verificar atualização automática da classificação                  | RN22      | Tabela de Decisão |
| CTN-RES-027 | Registrar resultado e atualizar a página para verificar a classificação                  | RN22      | Exploratório  |
| CTN-RES-028 | Registrar resultados de partidas diferentes e verificar o recálculo acumulado            | RN22      | Exploratório  |

---

# 📈 35. Exibir Classificação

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

## 35.1 Dados apresentados

### Particionamento de Equivalência (PE)

| ID          | Cenário                                      | Informação | Requisito | Técnica |
| ----------- | -------------------------------------------- | ---------- | --------- | ------- |
| CTN-RES-029 | Verificar exibição da posição das equipes    | Posição    | RF20      | PE      |
| CTN-RES-030 | Verificar exibição do nome das equipes       | Equipe     | RF20      | PE      |
| CTN-RES-031 | Verificar exibição da pontuação das equipes  | Pontos     | RF20      | PE      |
| CTN-RES-032 | Verificar exibição da quantidade de jogos    | Jogos      | RF20      | PE      |
| CTN-RES-033 | Verificar exibição da quantidade de vitórias | Vitórias   | RF20      | PE      |
| CTN-RES-034 | Verificar exibição da quantidade de empates  | Empates    | RF20      | PE      |
| CTN-RES-035 | Verificar exibição da quantidade de derrotas  | Derrotas   | RF20      | PE      |
| CTN-RES-036 | Verificar exibição do saldo de resultados    | Saldo      | RF20      | PE      |

---

# 🏆 36. Pontuação da Classificação

### Tabela de Decisão

| ID          | Condição                | Pontos | Resultado esperado                    | Requisito | Técnica           |
| ----------- | ----------------------- | -----: | ------------------------------------- | --------- | ----------------- |
| CTN-RES-037 | Equipe vence a partida  | 3      | Pontuação incrementada em 3 pontos    | RF19      | Tabela de Decisão |
| CTN-RES-038 | Equipe empata a partida | 1      | Pontuação incrementada em 1 ponto     | RF19      | Tabela de Decisão |
| CTN-RES-039 | Equipe perde a partida  | 0      | Pontuação não incrementada            | RF19      | Tabela de Decisão |

---

# 🔢 37. Atualização dos Indicadores

A classificação deve refletir os resultados registrados.

### Particionamento de Equivalência (PE)

| ID          | Cenário                                                                 | Requisito | Técnica |
| ----------- | ----------------------------------------------------------------------- | --------- | ------- |
| CTN-RES-040 | Verificar incremento de jogos após registrar uma partida                | RF19      | PE      |
| CTN-RES-041 | Verificar incremento de vitórias após registrar uma vitória              | RF19      | PE      |
| CTN-RES-042 | Verificar incremento de empates após registrar um empate                 | RF19      | PE      |
| CTN-RES-043 | Verificar incremento de derrotas após registrar uma derrota              | RF19      | PE      |
| CTN-RES-044 | Verificar atualização do saldo de resultados após registrar uma partida  | RF19      | PE      |

---

# 📊 Resumo da Cobertura — Resultados e Classificação

| Funcionalidade                    | Cenários                    |
| --------------------------------- | --------------------------- |
| Registrar Resultado               | CTN-RES-001 a CTN-RES-016   |
| Visualizar Resultados             | CTN-RES-017 a CTN-RES-022   |
| Atualizar Classificação           | CTN-RES-023 a CTN-RES-028   |
| Exibir Classificação              | CTN-RES-029 a CTN-RES-036   |
| Pontuação da Classificação        | CTN-RES-037 a CTN-RES-039   |
| Atualização dos Indicadores       | CTN-RES-040 a CTN-RES-044   |

**Total de cenários especificados: 44**
