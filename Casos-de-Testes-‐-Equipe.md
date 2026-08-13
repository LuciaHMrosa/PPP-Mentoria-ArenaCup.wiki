# 🧪 Casos de Teste — Criação e Validação de Equipes

## 🏆 ArenaCup — Sistema Web de Gerenciamento de Torneios

### 📌 Informações do documento

| Informação | Detalhe |
|---|---|
| **Projeto** | ArenaCup |
| **Documento** | Casos de Teste |
| **Base** | ISO/IEC/IEEE 29119-3 |
| **Versão** | 1.4 |
| **Data** | 12/08/2026 |
| **Responsável** | Lúcia Helena de Melo Rosa |

---

## 📊 Legenda de Status

| Status | Significado |
|---|---|
| ⚪ **Não Executado** | Caso de teste ainda não foi executado |
| 🔵 **Em Execução** | Caso de teste está sendo executado |
| 🟢 **Aprovado** | Resultado obtido está de acordo com o resultado esperado |
| 🔴 **Reprovado** | Resultado obtido é diferente do resultado esperado |
| 🟡 **Bloqueado** | Execução não pode ser concluída devido a algum impedimento |

---


## CT-TEAM-001 — Criar equipe informando nome, capitão e quantidade de jogadores válidos

| Campo                   | Descrição                                                                                         |
| ----------------------- | ------------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TEAM-001                                                                                       |
| **Título**              | Validar criação de equipe com dados válidos                                                       |
| **Prioridade**          | 🟡 Média                                                                                          |
| **Rastreabilidade**     | RF07                                                                                            |
| **Cenário relacionado** | CTN-TEAM-001                                                                                      |
| **Status**              | 🟢 Aprovado                                                                                       |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Participante autenticado.<br>Acesso à funcionalidade de equipes. |

### Dados de Teste

| Campo                        | Valor             |
| ---------------------------- | ----------------- |
| **Nome da equipe**           | Feras FC          |
| **Capitão**                  | Lúcia de Melo     |
| **Quantidade de jogadores**  | 10                |

### Passos

| Passo | Ação                                                    | Resultado Esperado                              | Status |
| ----- | ------------------------------------------------------- | ----------------------------------------------- | ------ |
| 1     | Acessar a funcionalidade de criação de equipe           | A tela de criação de equipe é apresentada      | 🟢     |
| 2     | Informar um nome válido para a equipe                   | O nome é aceito pelo sistema                   | 🟢     |
| 3     | Selecionar um capitão                                   | O capitão é aceito                              | 🟢     |
| 4     | Informar uma quantidade válida de jogadores             | A quantidade é aceita                           | 🟢     |
| 5     | Submeter o cadastro                                     | A equipe é criada com sucesso                   | 🟢     |

### Pós-Condições

- A equipe é criada corretamente.
- A equipe fica associada ao participante autenticado.

### Resultado Obtido

O sistema permitiu a criação da equipe com nome, capitão e quantidade de jogadores válidos.

### Observações

O comportamento está de acordo com o esperado.


## CT-TEAM-002 — Tentar criar equipe sem informar o nome

| Campo                   | Descrição                                                                                         |
| ----------------------- | ------------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TEAM-002                                                                                       |
| **Título**              | Validar obrigatoriedade do campo Nome da equipe                                                   |
| **Prioridade**          | 🔴 Alta                                                                                           |
| **Rastreabilidade**     | RF07                                                                                              |
| **Cenário relacionado** | CTN-TEAM-002                                                                                      |
| **Status**              | 🟢 Aprovado                                                                                       |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Participante autenticado.<br>Acesso à funcionalidade de equipes. |

### Dados de Teste

| Campo                        | Valor         |
| ---------------------------- | ------------- |
| **Nome da equipe**           | Em branco     |
| **Capitão**                  | Lúcia de Melo |
| **Quantidade de jogadores**  | 10            |

### Passos

| Passo | Ação                                           | Resultado Esperado                              | Status |
| ----- | ---------------------------------------------- | ----------------------------------------------- | ------ |
| 1     | Acessar a criação de equipe                    | A tela de criação é apresentada                | 🟢     |
| 2     | Não informar o nome da equipe                  | O campo permanece vazio                        | 🟢     |
| 3     | Informar capitão e quantidade válidos          | Os dados são aceitos                            | 🟢     |
| 4     | Submeter o cadastro                            | O sistema deve impedir a criação da equipe     | 🟢     |

### Pós-Condições

- Nenhuma equipe é criada.

### Resultado Obtido

O sistema impediu a criação da equipe sem nome.

### Observações

O comportamento está de acordo com o esperado.


## CT-TEAM-003 — Tentar criar equipe sem informar o capitão

| Campo                   | Descrição                                                                                         |
| ----------------------- | ------------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TEAM-003                                                                                       |
| **Título**              | Validar obrigatoriedade do campo Capitão                                                          |
| **Prioridade**          | 🔴 Alta                                                                                           |
| **Rastreabilidade**     | RN09                                                                                              |
| **Cenário relacionado** | CTN-TEAM-003                                                                                      |
| **Status**              | 🟢 Aprovado                                                                                       |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Participante autenticado.<br>Acesso à funcionalidade de equipes. |

### Dados de Teste

| Campo                        | Valor         |
| ---------------------------- | ------------- |
| **Nome da equipe**           | Feras FC      |
| **Capitão**                  | Não informado |
| **Quantidade de jogadores**  | 10            |

### Passos

| Passo | Ação                                           | Resultado Esperado                              | Status |
| ----- | ---------------------------------------------- | ----------------------------------------------- | ------ |
| 1     | Acessar a criação de equipe                    | A tela de criação é apresentada                | 🟢     |
| 2     | Informar um nome válido                        | O nome é aceito                                 | 🟢     |
| 3     | Não informar o capitão                         | O campo permanece sem seleção                   | 🟢     |
| 4     | Informar quantidade válida de jogadores        | A quantidade é aceita                            | 🟢     |
| 5     | Submeter o cadastro                            | O sistema deve impedir a criação da equipe     | 🟢     |

### Pós-Condições

- Nenhuma equipe é criada.

### Resultado Obtido

O sistema impediu a criação da equipe sem capitão.

### Observações

O comportamento está de acordo com o esperado.


## CT-TEAM-004 — Tentar criar equipe sem informar a quantidade de jogadores

| Campo                   | Descrição                                                                                         |
| ----------------------- | ------------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TEAM-004                                                                                       |
| **Título**              | Validar obrigatoriedade da quantidade de jogadores                                                |
| **Prioridade**          | 🔴 Alta                                                                                           |
| **Rastreabilidade**     | RF07 / RN10                                                                                       |
| **Cenário relacionado** | CTN-TEAM-004                                                                                      |
| **Status**              | 🟢 Aprovado                                                                                       |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Participante autenticado.<br>Acesso à funcionalidade de equipes. |

### Dados de Teste

| Campo                        | Valor         |
| ---------------------------- | ------------- |
| **Nome da equipe**           | Feras FC      |
| **Capitão**                  | Lúcia de Melo |
| **Quantidade de jogadores**  | Em branco     |

### Passos

| Passo | Ação                                           | Resultado Esperado                              | Status |
| ----- | ---------------------------------------------- | ----------------------------------------------- | ------ |
| 1     | Acessar a criação de equipe                    | A tela de criação é apresentada                | 🟢     |
| 2     | Informar nome e capitão válidos                | Os dados são aceitos                            | 🟢     |
| 3     | Não informar a quantidade de jogadores         | O campo permanece vazio                         | 🟢     |
| 4     | Submeter o cadastro                            | O sistema deve impedir a criação da equipe     | 🟢     |

### Pós-Condições

- Nenhuma equipe é criada.

### Resultado Obtido

O sistema impediu a criação da equipe sem informar a quantidade de jogadores.

### Observações

O comportamento está de acordo com o esperado.


## CT-TEAM-005 — Tentar criar equipe deixando todos os campos vazios

| Campo                   | Descrição                                                                                         |
| ----------------------- | ------------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TEAM-005                                                                                       |
| **Título**              | Validar obrigatoriedade de todos os campos da equipe                                              |
| **Prioridade**          | 🔴 Alta                                                                                           |
| **Rastreabilidade**     | RF07                                                                                              |
| **Cenário relacionado** | CTN-TEAM-005                                                                                      |
| **Status**              | 🟢 Aprovado                                                                                       |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Participante autenticado.<br>Acesso à funcionalidade de equipes. |

### Dados de Teste

| Campo                        | Valor     |
| ---------------------------- | --------- |
| **Nome da equipe**           | Em branco |
| **Capitão**                  | Em branco |
| **Quantidade de jogadores**  | Em branco |

### Passos

| Passo | Ação                                           | Resultado Esperado                              | Status |
| ----- | ---------------------------------------------- | ----------------------------------------------- | ------ |
| 1     | Acessar a criação de equipe                    | A tela de criação é apresentada                | 🟢     |
| 2     | Manter todos os campos vazios                  | Os campos permanecem vazios                    | 🟢     |
| 3     | Submeter o cadastro                            | O sistema deve impedir a criação da equipe     | 🟢     |

### Pós-Condições

- Nenhuma equipe é criada.

### Resultado Obtido

O sistema impediu a criação da equipe com todos os campos vazios.

### Observações

O comportamento está de acordo com o esperado.


## CT-TEAM-006 — Criar equipe com nome válido

| Campo                   | Descrição                                                                                     |
| ----------------------- | --------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TEAM-006                                                                                   |
| **Título**              | Validar criação de equipe com nome válido                                                     |
| **Prioridade**          | 🟡 Média                                                                                      |
| **Rastreabilidade**     | RF07                                                                                          |
| **Cenário relacionado** | CTN-TEAM-006                                                                                  |
| **Status**              | 🟢 Aprovado                                                                                   |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário participante autenticado.<br>Acesso à tela de equipes. |

### Dados de Teste

| Campo                        | Valor              |
| --------------------------- | ------------------ |
| **Nome da equipe**          | Fênix FC           |
| **Capitão**                 | João Silva         |
| **Quantidade de jogadores** | 5                  |

### Passos

| Passo | Ação                                         | Resultado Esperado                    | Status |
| ----- | -------------------------------------------- | ------------------------------------- | ------ |
| 1     | Acessar a tela de criação de equipe          | A tela de criação é apresentada      | 🟢     |
| 2     | Preencher os campos com dados válidos        | Os dados são aceitos                  | 🟢     |
| 3     | Informar o nome "Fênix FC"                   | O sistema aceita o nome informado     | 🟢     |
| 4     | Submeter o cadastro                          | A equipe é criada com sucesso        | 🟢     |

### Pós-Condições

- A equipe é criada com o nome informado.
- A equipe aparece corretamente no sistema.

### Resultado Obtido

O sistema permitiu a criação da equipe utilizando um nome válido.

### Observações

O comportamento está de acordo com o esperado.

---

## CT-TEAM-007 — Criar equipe com nome contendo letras maiúsculas

| Campo                   | Descrição                                                                                     |
| ----------------------- | --------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TEAM-007                                                                                   |
| **Título**              | Validar comportamento do campo Nome da equipe com letras maiúsculas                         |
| **Prioridade**          | 🟡 Média                                                                                      |
| **Rastreabilidade**     | RF07                                                                                          |
| **Cenário relacionado** | CTN-TEAM-007                                                                                  |
| **Status**              | 🟢 Aprovado                                                                                   |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário participante autenticado.<br>Acesso à tela de equipes. |

### Dados de Teste

| Campo                        | Valor              |
| --------------------------- | ------------------ |
| **Nome da equipe**          | FENIX FC           |
| **Capitão**                 | João Silva         |
| **Quantidade de jogadores** | 5                  |

### Passos

| Passo | Ação                                      | Resultado Esperado                | Status |
| ----- | ----------------------------------------- | --------------------------------- | ------ |
| 1     | Acessar a tela de criação de equipe       | A tela de criação é apresentada   | 🟢     |
| 2     | Preencher os demais campos com dados válidos | Os dados são aceitos           | 🟢     |
| 3     | Informar um nome contendo letras maiúsculas | O sistema aceita o nome         | 🟢     |
| 4     | Submeter o cadastro                       | A equipe é criada com sucesso    | 🟢     |

### Pós-Condições

- A equipe é criada com o nome informado.

### Resultado Obtido

O sistema permitiu a criação da equipe utilizando letras maiúsculas no nome.

### Observações

O comportamento está de acordo com o esperado.

---

## CT-TEAM-008 — Criar equipe com nome contendo letras minúsculas

| Campo                   | Descrição                                                                                     |
| ----------------------- | --------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TEAM-008                                                                                   |
| **Título**              | Validar comportamento do campo Nome da equipe com letras minúsculas                         |
| **Prioridade**          | 🟡 Média                                                                                      |
| **Rastreabilidade**     | RF07                                                                                          |
| **Cenário relacionado** | CTN-TEAM-008                                                                                  |
| **Status**              | 🟢 Aprovado                                                                                   |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário participante autenticado.<br>Acesso à tela de equipes. |

### Dados de Teste

| Campo                        | Valor              |
| --------------------------- | ------------------ |
| **Nome da equipe**          | fenix fc           |
| **Capitão**                 | João Silva         |
| **Quantidade de jogadores** | 5                  |

### Passos

| Passo | Ação                                      | Resultado Esperado                | Status |
| ----- | ----------------------------------------- | --------------------------------- | ------ |
| 1     | Acessar a tela de criação de equipe       | A tela de criação é apresentada   | 🟢     |
| 2     | Preencher os demais campos com dados válidos | Os dados são aceitos           | 🟢     |
| 3     | Informar um nome contendo letras minúsculas | O sistema aceita o nome         | 🟢     |
| 4     | Submeter o cadastro                       | A equipe é criada com sucesso    | 🟢     |

### Pós-Condições

- A equipe é criada com o nome informado.

### Resultado Obtido

O sistema permitiu a criação da equipe utilizando letras minúsculas no nome.

### Observações

O comportamento está de acordo com o esperado.

---

## CT-TEAM-009 — Criar equipe com nome contendo letras maiúsculas e minúsculas

| Campo                   | Descrição                                                                                     |
| ----------------------- | --------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TEAM-009                                                                                   |
| **Título**              | Validar comportamento do campo Nome da equipe com letras maiúsculas e minúsculas             |
| **Prioridade**          | 🟡 Média                                                                                      |
| **Rastreabilidade**     | RF07                                                                                          |
| **Cenário relacionado** | CTN-TEAM-009                                                                                  |
| **Status**              | 🟢 Aprovado                                                                                   |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário participante autenticado.<br>Acesso à tela de equipes. |

### Dados de Teste

| Campo                        | Valor              |
| --------------------------- | ------------------ |
| **Nome da equipe**          | Fenix Fc           |
| **Capitão**                 | João Silva         |
| **Quantidade de jogadores** | 5                  |

### Passos

| Passo | Ação                                             | Resultado Esperado                | Status |
| ----- | ------------------------------------------------ | --------------------------------- | ------ |
| 1     | Acessar a tela de criação de equipe             | A tela de criação é apresentada   | 🟢     |
| 2     | Preencher os demais campos com dados válidos     | Os dados são aceitos              | 🟢     |
| 3     | Informar um nome com letras maiúsculas e minúsculas | O sistema aceita o nome        | 🟢     |
| 4     | Submeter o cadastro                              | A equipe é criada com sucesso     | 🟢     |

### Pós-Condições

- A equipe é criada com o nome informado.

### Resultado Obtido

O sistema permitiu a criação da equipe utilizando letras maiúsculas e minúsculas.

### Observações

O comportamento está de acordo com o esperado.

---

## CT-TEAM-010 — Criar equipe com nome contendo números

| Campo                   | Descrição                                                                                     |
| ----------------------- | --------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TEAM-010                                                                                   |
| **Título**              | Validar comportamento do campo Nome da equipe com números                                    |
| **Prioridade**          | 🔴 Alta                                                                                       |
| **Rastreabilidade**     | RF07                                                                                          |
| **Cenário relacionado** | CTN-TEAM-010                                                                                  |
| **Status**              | 🔴 Reprovado                                                                                  |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário participante autenticado.<br>Acesso à tela de equipes. |

### Dados de Teste

| Campo                        | Valor      |
| --------------------------- | ---------- |
| **Nome da equipe**          | 123456     |
| **Capitão**                 | João Silva |
| **Quantidade de jogadores** | 5          |

### Passos

| Passo | Ação                                         | Resultado Esperado                              | Status |
| ----- | -------------------------------------------- | ----------------------------------------------- | ------ |
| 1     | Acessar a tela de criação de equipe          | A tela de criação é apresentada                 | 🟢     |
| 2     | Preencher os demais campos com dados válidos | Os dados são aceitos                            | 🟢     |
| 3     | Informar somente números no campo Nome       | O sistema deve impedir o nome inválido          | 🔴     |
| 4     | Submeter o cadastro                          | O sistema deve impedir a criação                | 🔴     |

### Pós-Condições

- A equipe não deve ser criada com nome composto somente por números.

### Resultado Obtido

O sistema permitiu a utilização de um nome contendo somente números.

### Observações

O comportamento foi identificado como possível defeito de validação.

---

## CT-TEAM-011 — Criar equipe com nome contendo caracteres especiais

| Campo                   | Descrição                                                                                     |
| ----------------------- | --------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TEAM-011                                                                                   |
| **Título**              | Validar comportamento do campo Nome da equipe com caracteres especiais                      |
| **Prioridade**          | 🔴 Alta                                                                                       |
| **Rastreabilidade**     | RF07                                                                                          |
| **Cenário relacionado** | CTN-TEAM-011                                                                                  |
| **Status**              | 🔴 Reprovado                                                                                  |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário participante autenticado.<br>Acesso à tela de equipes. |

### Dados de Teste

| Campo                        | Valor       |
| --------------------------- | ----------- |
| **Nome da equipe**          | @@@###      |
| **Capitão**                 | João Silva  |
| **Quantidade de jogadores** | 5           |

### Passos

| Passo | Ação                                              | Resultado Esperado                              | Status |
| ----- | ------------------------------------------------- | ----------------------------------------------- | ------ |
| 1     | Acessar a tela de criação de equipe              | A tela de criação é apresentada                 | 🟢     |
| 2     | Preencher os demais campos com dados válidos      | Os dados são aceitos                            | 🟢     |
| 3     | Informar somente caracteres especiais no Nome     | O sistema deve impedir o nome inválido          | 🔴     |
| 4     | Submeter o cadastro                               | O sistema deve impedir a criação                | 🔴     |

### Pós-Condições

- A equipe não deve ser criada com nome composto somente por caracteres especiais.

### Resultado Obtido

O sistema permitiu a utilização de um nome contendo somente caracteres especiais.

### Observações

O comportamento foi identificado como possível defeito de validação.

---

## CT-TEAM-012 — Criar equipe com nome contendo espaços no início ou no final

| Campo                   | Descrição                                                                                     |
| ----------------------- | --------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TEAM-012                                                                                   |
| **Título**              | Validar comportamento do campo Nome da equipe com espaços nas extremidades                  |
| **Prioridade**          | 🔴 Alta                                                                                       |
| **Rastreabilidade**     | RF07                                                                                          |
| **Cenário relacionado** | CTN-TEAM-012                                                                                  |
| **Status**              | 🔴 Reprovado                                                                                  |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário participante autenticado.<br>Acesso à tela de equipes. |

### Dados de Teste

| Campo                        | Valor                     |
| --------------------------- | ------------------------- |
| **Nome da equipe**          | `  Fênix FC  `            |
| **Capitão**                 | João Silva                |
| **Quantidade de jogadores** | 5                         |

### Passos

| Passo | Ação                                              | Resultado Esperado                              | Status |
| ----- | ------------------------------------------------- | ----------------------------------------------- | ------ |
| 1     | Acessar a tela de criação de equipe              | A tela de criação é apresentada                 | 🟢     |
| 2     | Preencher os demais campos com dados válidos      | Os dados são aceitos                            | 🟢     |
| 3     | Informar espaços no início ou no final do Nome    | O sistema deve impedir o nome inválido          | 🔴     |
| 4     | Submeter o cadastro                               | O sistema deve impedir a criação                | 🔴     |

### Pós-Condições

- O sistema não deveria aceitar espaços nas extremidades do nome.

### Resultado Obtido

O sistema permitiu a utilização de espaços no início ou no final do nome.

### Observações

O comportamento foi identificado como possível defeito de validação.

---

## CT-TEAM-013 — Criar equipe com nome contendo múltiplos espaços entre palavras

| Campo                   | Descrição                                                                                     |
| ----------------------- | --------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TEAM-013                                                                                   |
| **Título**              | Validar comportamento do campo Nome da equipe com múltiplos espaços entre palavras           |
| **Prioridade**          | 🟡 Média                                                                                      |
| **Rastreabilidade**     | RF07                                                                                          |
| **Cenário relacionado** | CTN-TEAM-013                                                                                  |
| **Status**              | 🟢 Aprovado                                                                                   |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário participante autenticado.<br>Acesso à tela de equipes. |

### Dados de Teste

| Campo                        | Valor                |
| --------------------------- | -------------------- |
| **Nome da equipe**          | Fênix   FC           |
| **Capitão**                 | João Silva           |
| **Quantidade de jogadores** | 5                    |

### Passos

| Passo | Ação                                                 | Resultado Esperado                | Status |
| ----- | ---------------------------------------------------- | --------------------------------- | ------ |
| 1     | Acessar a tela de criação de equipe                 | A tela de criação é apresentada   | 🟢     |
| 2     | Preencher os demais campos com dados válidos         | Os dados são aceitos              | 🟢     |
| 3     | Informar múltiplos espaços entre as palavras        | O sistema aceita o nome           | 🟢     |
| 4     | Submeter o cadastro                                  | A equipe é criada com sucesso     | 🟢     |

### Pós-Condições

- A equipe é criada com o nome informado.

### Resultado Obtido

O sistema permitiu a criação da equipe com múltiplos espaços entre as palavras.

### Observações

O comportamento está de acordo com o comportamento observado durante a execução.

---

## CT-TEAM-014 — Criar equipe com nome contendo mais de 200 caracteres

| Campo                   | Descrição                                                                                     |
| ----------------------- | --------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TEAM-014                                                                                   |
| **Título**              | Validar comportamento do campo Nome da equipe com entrada superior a 200 caracteres          |
| **Prioridade**          | 🔴 Alta                                                                                       |
| **Rastreabilidade**     | RF07                                                                                          |
| **Cenário relacionado** | CTN-TEAM-014                                                                                  |
| **Status**              | 🔴 Reprovado                                                                                  |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário participante autenticado.<br>Acesso à tela de equipes. |

### Dados de Teste

| Campo                        | Valor                                 |
| --------------------------- | ------------------------------------- |
| **Nome da equipe**          | Valor contendo mais de 200 caracteres |
| **Capitão**                 | João Silva                            |
| **Quantidade de jogadores** | 5                                     |

### Passos

| Passo | Ação                                              | Resultado Esperado                                                   | Status |
| ----- | ------------------------------------------------- | -------------------------------------------------------------------- | ------ |
| 1     | Acessar a tela de criação de equipe              | A tela de criação é apresentada                                      | 🟢     |
| 2     | Preencher os demais campos com dados válidos      | Os dados são aceitos                                                 | 🟢     |
| 3     | Informar mais de 200 caracteres no campo Nome     | O sistema deve impedir uma entrada excessivamente longa              | 🔴     |
| 4     | Submeter o cadastro                               | O sistema deve impedir a criação e preservar a integridade do layout | 🔴     |

### Pós-Condições

- O sistema permitiu uma entrada excessivamente longa.
- A interface apresentou comportamento inadequado.

### Resultado Obtido

O sistema permitiu a utilização de um nome contendo mais de 200 caracteres.

### Observações

O comportamento foi identificado como possível defeito de validação e usabilidade.

---

## CT-TEAM-015 — Criar equipe com nome contendo apenas um caractere

| Campo                   | Descrição                                                                                     |
| ----------------------- | --------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TEAM-015                                                                                   |
| **Título**              | Validar comportamento do campo Nome da equipe com apenas um caractere                        |
| **Prioridade**          | 🔴 Alta                                                                                       |
| **Rastreabilidade**     | RF07                                                                                          |
| **Cenário relacionado** | CTN-TEAM-015                                                                                  |
| **Status**              | 🔴 Reprovado                                                                                  |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário participante autenticado.<br>Acesso à tela de equipes. |

### Dados de Teste

| Campo                        | Valor      |
| --------------------------- | ---------- |
| **Nome da equipe**          | A          |
| **Capitão**                 | João Silva |
| **Quantidade de jogadores** | 5          |

### Passos

| Passo | Ação                                           | Resultado Esperado                              | Status |
| ----- | ---------------------------------------------- | ----------------------------------------------- | ------ |
| 1     | Acessar a tela de criação de equipe            | A tela de criação é apresentada                 | 🟢     |
| 2     | Preencher os demais campos com dados válidos    | Os dados são aceitos                            | 🟢     |
| 3     | Informar apenas um caractere no campo Nome     | O sistema deve impedir o nome inválido          | 🔴     |
| 4     | Submeter o cadastro                            | O sistema deve impedir a criação                | 🔴     |

### Pós-Condições

- A equipe não deve ser criada com apenas um caractere no nome.

### Resultado Obtido

O sistema permitiu a utilização de apenas um caractere como nome da equipe.

### Observações

O comportamento foi identificado como possível defeito de validação.

---

## CT-TEAM-016 — Criar equipe com nome contendo apenas espaços

| Campo                   | Descrição                                                                                     |
| ----------------------- | --------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TEAM-016                                                                                   |
| **Título**              | Validar comportamento do campo Nome da equipe preenchido somente com espaços                |
| **Prioridade**          | 🟢 Baixa                                                                                      |
| **Rastreabilidade**     | RF07                                                                                          |
| **Cenário relacionado** | CTN-TEAM-016                                                                                  |
| **Status**              | 🟢 Aprovado                                                                                   |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário participante autenticado.<br>Acesso à tela de equipes. |

### Dados de Teste

| Campo                        | Valor      |
| --------------------------- | ---------- |
| **Nome da equipe**          | `     `    |
| **Capitão**                 | João Silva |
| **Quantidade de jogadores** | 5          |

### Passos

| Passo | Ação                                           | Resultado Esperado                                      | Status |
| ----- | ---------------------------------------------- | ------------------------------------------------------- | ------ |
| 1     | Acessar a tela de criação de equipe            | A tela de criação é apresentada                         | 🟢     |
| 2     | Preencher os demais campos com dados válidos    | Os dados são aceitos                                    | 🟢     |
| 3     | Informar somente espaços no campo Nome         | O sistema impede o preenchimento inválido               | 🟢     |
| 4     | Submeter o cadastro                            | A equipe não é criada                                   | 🟢     |

### Pós-Condições

- A equipe não é criada.
- O sistema impede a utilização de um nome composto somente por espaços.

### Resultado Obtido

O sistema impediu corretamente a criação da equipe quando o campo Nome foi preenchido somente com espaços.

### Observações

O comportamento está de acordo com o esperado.

# 🧪 Casos de Teste — Unicidade do Nome da Equipe

## CT-TEAM-017 — Criar equipe utilizando um nome que ainda não existe no sistema

| Campo | Descrição |
|---|---|
| **ID** | CT-TEAM-017 |
| **Título** | Validar criação de equipe com nome ainda não cadastrado |
| **Prioridade** | 🟡 Média |
| **Rastreabilidade** | RN08 |
| **Cenário relacionado** | CTN-TEAM-017 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Participante autenticado.<br>Acesso à tela de criação de equipe. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Nome da equipe** | Feras |
| **Capitão** | João |
| **Quantidade de jogadores** | 10 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---|---|---|---|
| 1 | Acessar a tela de criação de equipe | A tela de criação é apresentada | 🟢 |
| 2 | Informar um nome ainda não cadastrado | O nome é aceito pelo sistema | 🟢 |
| 3 | Informar o capitão e a quantidade de jogadores | Os dados são aceitos | 🟢 |
| 4 | Submeter o cadastro | A equipe é criada com sucesso | 🟢 |

### Pós-Condições

- A equipe é criada com o nome informado.
- O nome fica registrado no sistema.

### Resultado Obtido

O sistema permitiu a criação da equipe utilizando um nome que ainda não estava cadastrado.

### Observações

O comportamento está de acordo com o esperado.

---

## CT-TEAM-018 — Tentar criar equipe utilizando um nome já cadastrado

| Campo | Descrição |
|---|---|
| **ID** | CT-TEAM-018 |
| **Título** | Validar bloqueio de criação de equipe com nome já cadastrado |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RN08 |
| **Cenário relacionado** | CTN-TEAM-018 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Participante autenticado.<br>Já existe uma equipe cadastrada com o nome informado.<br>Acesso à tela de criação de equipe. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Nome da equipe existente** | Feras |
| **Nome informado para nova equipe** | Feras |
| **Capitão** | Maria |
| **Quantidade de jogadores** | 10 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---|---|---|---|
| 1 | Acessar a tela de criação de equipe | A tela de criação é apresentada | 🟢 |
| 2 | Informar um nome já cadastrado | O sistema identifica que o nome já existe | 🟢 |
| 3 | Preencher os demais campos com dados válidos | Os dados são aceitos | 🟢 |
| 4 | Submeter o cadastro | O sistema impede a criação da equipe duplicada | 🟢 |

### Pós-Condições

- Uma nova equipe com o mesmo nome não é criada.
- A equipe existente permanece registrada.

### Resultado Obtido

O sistema impediu corretamente a criação de uma equipe utilizando um nome já cadastrado.

### Observações

O comportamento está de acordo com a RN08.

---

## CT-TEAM-019 — Tentar criar equipe com diferença apenas entre letras maiúsculas e minúsculas

| Campo | Descrição |
|---|---|
| **ID** | CT-TEAM-019 |
| **Título** | Validar unicidade do nome desconsiderando diferença entre maiúsculas e minúsculas |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RN08 |
| **Cenário relacionado** | CTN-TEAM-019 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Participante autenticado.<br>Já existe uma equipe cadastrada com o nome informado.<br>Acesso à tela de criação de equipe. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Nome da equipe existente** | Feras |
| **Nome informado para nova equipe** | FERAS |
| **Capitão** | Maria |
| **Quantidade de jogadores** | 10 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---|---|---|---|
| 1 | Acessar a tela de criação de equipe | A tela de criação é apresentada | 🟢 |
| 2 | Informar o nome já cadastrado utilizando letras maiúsculas | O sistema considera os nomes equivalentes | 🟢 |
| 3 | Preencher os demais campos com dados válidos | Os dados são aceitos | 🟢 |
| 4 | Submeter o cadastro | O sistema impede a criação da equipe duplicada | 🟢 |

### Pós-Condições

- Uma nova equipe com diferença apenas na capitalização não é criada.
- A equipe existente permanece registrada.

### Resultado Obtido

O sistema impediu corretamente a criação da equipe utilizando o mesmo nome com diferença apenas entre letras maiúsculas e minúsculas.

### Observações

O comportamento está de acordo com a RN08.

---

## CT-TEAM-020 — Tentar criar equipe com diferença apenas pela presença de acentos

| Campo | Descrição |
|---|---|
| **ID** | CT-TEAM-020 |
| **Título** | Validar unicidade do nome considerando diferenças de acentuação |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RN08 |
| **Cenário relacionado** | CTN-TEAM-020 |
| **Status** | 🔴 Reprovado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Participante autenticado.<br>Já existe uma equipe cadastrada com o nome informado.<br>Acesso à tela de criação de equipe. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Nome da equipe existente** | Feras |
| **Nome informado para nova equipe** | Féras |
| **Capitão** | Maria |
| **Quantidade de jogadores** | 10 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---|---|---|---|
| 1 | Acessar a tela de criação de equipe | A tela de criação é apresentada | 🟢 |
| 2 | Informar o nome já cadastrado com diferença apenas na acentuação | O sistema deve considerar os nomes equivalentes | 🔴 |
| 3 | Preencher os demais campos com dados válidos | Os dados são aceitos | 🟢 |
| 4 | Submeter o cadastro | O sistema deve impedir a criação da equipe duplicada | 🔴 |

### Pós-Condições

- O sistema permitiu o cadastro de uma equipe cujo nome difere apenas pela presença de acento.
- Passaram a existir duas equipes que deveriam ser consideradas equivalentes pela regra de unicidade.

### Resultado Obtido

O sistema permitiu a criação da equipe **"Féras"** mesmo já existindo uma equipe chamada **"Feras"**.

### Observações

O comportamento foi identificado como possível defeito de validação da unicidade do nome da equipe, pois a aplicação diferencia nomes apenas pela presença de acentos.

# 🧪 Casos de Teste — Validação do Capitão

## CT-TEAM-021 — Criar equipe selecionando um capitão válido

| Campo | Descrição |
|---|---|
| **ID** | CT-TEAM-021 |
| **Título** | Validar criação de equipe com capitão válido |
| **Prioridade** | 🟡 Média |
| **Rastreabilidade** | RN09 |
| **Cenário relacionado** | CTN-TEAM-021 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Participante autenticado.<br>Acesso à tela de criação de equipe. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Nome da equipe** | Feras |
| **Capitão** | João |
| **Quantidade de jogadores** | 10 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---|---|---|---|
| 1 | Acessar a tela de criação de equipe | A tela de criação é apresentada | 🟢 |
| 2 | Informar um nome válido para a equipe | O nome é aceito pelo sistema | 🟢 |
| 3 | Selecionar um capitão válido | O capitão é selecionado corretamente | 🟢 |
| 4 | Informar uma quantidade válida de jogadores | O valor é aceito pelo sistema | 🟢 |
| 5 | Submeter o cadastro | A equipe é criada com sucesso | 🟢 |

### Pós-Condições

- A equipe é criada com o capitão selecionado.
- O capitão fica associado à equipe.

### Resultado Obtido

O sistema permitiu a criação da equipe com um capitão válido selecionado.

### Observações

O comportamento está de acordo com o esperado.

---

## CT-TEAM-022 — Tentar criar equipe sem selecionar um capitão

| Campo | Descrição |
|---|---|
| **ID** | CT-TEAM-022 |
| **Título** | Validar obrigatoriedade do capitão |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RN09 |
| **Cenário relacionado** | CTN-TEAM-022 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Participante autenticado.<br>Acesso à tela de criação de equipe. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Nome da equipe** | Feras |
| **Capitão** | Não selecionado |
| **Quantidade de jogadores** | 10 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---|---|---|---|
| 1 | Acessar a tela de criação de equipe | A tela de criação é apresentada | 🟢 |
| 2 | Preencher o nome da equipe com um valor válido | O nome é aceito | 🟢 |
| 3 | Não selecionar um capitão | O sistema deve identificar a ausência do capitão | 🟢 |
| 4 | Informar uma quantidade válida de jogadores | O valor é aceito | 🟢 |
| 5 | Submeter o cadastro | O sistema impede a criação da equipe | 🟢 |

### Pós-Condições

- A equipe não é criada.
- Nenhum capitão é associado à equipe.

### Resultado Obtido

O sistema impediu corretamente a criação da equipe sem a seleção de um capitão.

### Observações

O comportamento está de acordo com a RN09.

---

## CT-TEAM-023 — Criar equipe com capitão contendo apenas números

| Campo | Descrição |
|---|---|
| **ID** | CT-TEAM-023 |
| **Título** | Validar comportamento do campo Capitão com entrada contendo apenas números |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RN09 |
| **Cenário relacionado** | CTN-TEAM-023 |
| **Status** | 🔴 Reprovado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Participante autenticado.<br>Acesso à tela de criação de equipe. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Nome da equipe** | Feras |
| **Capitão** | `123456` |
| **Quantidade de jogadores** | 10 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---|---|---|---|
| 1 | Acessar a tela de criação de equipe | A tela de criação é apresentada | 🟢 |
| 2 | Preencher os demais campos com dados válidos | Os dados são aceitos | 🟢 |
| 3 | Informar um capitão contendo apenas números | O sistema deve impedir uma entrada inválida | 🔴 |
| 4 | Submeter o cadastro | O sistema deve impedir a criação da equipe | 🔴 |

### Pós-Condições

- O sistema permitiu a utilização de números como nome do capitão.
- A validação do conteúdo do campo apresenta comportamento inadequado.

### Resultado Obtido

O sistema permitiu a criação da equipe utilizando um capitão contendo apenas números.

### Observações

O comportamento foi identificado como possível defeito de validação do campo Capitão.

---

## CT-TEAM-024 — Criar equipe com capitão contendo apenas caracteres especiais

| Campo | Descrição |
|---|---|
| **ID** | CT-TEAM-024 |
| **Título** | Validar comportamento do campo Capitão com caracteres especiais |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RN09 |
| **Cenário relacionado** | CTN-TEAM-024 |
| **Status** | 🔴 Reprovado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Participante autenticado.<br>Acesso à tela de criação de equipe. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Nome da equipe** | Feras |
| **Capitão** | `@#$%` |
| **Quantidade de jogadores** | 10 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---|---|---|---|
| 1 | Acessar a tela de criação de equipe | A tela de criação é apresentada | 🟢 |
| 2 | Preencher os demais campos com dados válidos | Os dados são aceitos | 🟢 |
| 3 | Informar um capitão contendo apenas caracteres especiais | O sistema deve impedir uma entrada inválida | 🔴 |
| 4 | Submeter o cadastro | O sistema deve impedir a criação da equipe | 🔴 |

### Pós-Condições

- O sistema permitiu a utilização de caracteres especiais como nome do capitão.
- A validação do conteúdo do campo apresenta comportamento inadequado.

### Resultado Obtido

O sistema permitiu a criação da equipe utilizando um capitão contendo apenas caracteres especiais.

### Observações

O comportamento foi identificado como possível defeito de validação do campo Capitão.

---

## CT-TEAM-025 — Criar equipe com capitão contendo apenas espaços

| Campo | Descrição |
|---|---|
| **ID** | CT-TEAM-025 |
| **Título** | Validar bloqueio de capitão preenchido somente com espaços |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RN09 |
| **Cenário relacionado** | CTN-TEAM-025 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Participante autenticado.<br>Acesso à tela de criação de equipe. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Nome da equipe** | Feras |
| **Capitão** | `   ` |
| **Quantidade de jogadores** | 10 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---|---|---|---|
| 1 | Acessar a tela de criação de equipe | A tela de criação é apresentada | 🟢 |
| 2 | Preencher os demais campos com dados válidos | Os dados são aceitos | 🟢 |
| 3 | Informar somente espaços no campo Capitão | O sistema deve impedir a entrada inválida | 🟢 |
| 4 | Submeter o cadastro | O sistema deve impedir a criação da equipe | 🟢 |

### Pós-Condições

- A equipe não é criada.
- O sistema impede a utilização de espaços como capitão.

### Resultado Obtido

O sistema impediu corretamente a criação da equipe utilizando apenas espaços no campo Capitão.

### Observações

O comportamento está de acordo com o esperado.

---

## CT-TEAM-026 — Criar equipe com capitão contendo espaços no início ou no final

| Campo | Descrição |
|---|---|
| **ID** | CT-TEAM-026 |
| **Título** | Validar comportamento do campo Capitão com espaços nas extremidades |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RN09 |
| **Cenário relacionado** | CTN-TEAM-026 |
| **Status** | 🔴 Reprovado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Participante autenticado.<br>Acesso à tela de criação de equipe. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Nome da equipe** | Feras |
| **Capitão** | `  João  ` |
| **Quantidade de jogadores** | 10 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---|---|---|---|
| 1 | Acessar a tela de criação de equipe | A tela de criação é apresentada | 🟢 |
| 2 | Preencher os demais campos com dados válidos | Os dados são aceitos | 🟢 |
| 3 | Informar um capitão com espaços no início ou no final | O sistema deve impedir ou tratar os espaços excedentes | 🔴 |
| 4 | Submeter o cadastro | O sistema deve impedir a criação ou normalizar o valor | 🔴 |

### Pós-Condições

- O sistema permitiu espaços no início ou no final do nome do capitão.
- O valor foi aceito sem tratamento adequado.

### Resultado Obtido

O sistema permitiu a criação da equipe utilizando um capitão com espaços no início ou no final.

### Observações

O comportamento foi identificado como possível defeito de validação e tratamento de espaços.

---

## CT-TEAM-027 — Criar equipe com capitão contendo apenas um caractere

| Campo | Descrição |
|---|---|
| **ID** | CT-TEAM-027 |
| **Título** | Validar comportamento do campo Capitão com apenas um caractere |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RN09 |
| **Cenário relacionado** | CTN-TEAM-027 |
| **Status** | 🔴 Reprovado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Participante autenticado.<br>Acesso à tela de criação de equipe. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Nome da equipe** | Feras |
| **Capitão** | `A` |
| **Quantidade de jogadores** | 10 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---|---|---|---|
| 1 | Acessar a tela de criação de equipe | A tela de criação é apresentada | 🟢 |
| 2 | Preencher os demais campos com dados válidos | Os dados são aceitos | 🟢 |
| 3 | Informar apenas um caractere no campo Capitão | O sistema deve impedir uma entrada abaixo do limite mínimo esperado | 🔴 |
| 4 | Submeter o cadastro | O sistema deve impedir a criação da equipe | 🔴 |

### Pós-Condições

- O sistema permitiu a utilização de apenas um caractere como capitão.
- A validação de tamanho mínimo não foi aplicada.

### Resultado Obtido

O sistema permitiu a criação da equipe utilizando apenas um caractere no campo Capitão.

### Observações

O comportamento foi identificado como possível defeito de validação do tamanho mínimo do campo.

---

## CT-TEAM-028 — Criar equipe com capitão contendo mais de 200 caracteres

| Campo | Descrição |
|---|---|
| **ID** | CT-TEAM-028 |
| **Título** | Validar comportamento do campo Capitão com entrada superior a 200 caracteres |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RN09 |
| **Cenário relacionado** | CTN-TEAM-028 |
| **Status** | 🔴 Reprovado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Participante autenticado.<br>Acesso à tela de criação de equipe. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Nome da equipe** | Feras |
| **Capitão** | Valor contendo mais de 200 caracteres |
| **Quantidade de jogadores** | 10 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---|---|---|---|
| 1 | Acessar a tela de criação de equipe | A tela de criação é apresentada | 🟢 |
| 2 | Preencher os demais campos com dados válidos | Os dados são aceitos | 🟢 |
| 3 | Informar um capitão contendo mais de 200 caracteres | O sistema deve impedir uma entrada excessivamente longa | 🔴 |
| 4 | Submeter o cadastro | O sistema deve impedir a criação da equipe | 🔴 |

### Pós-Condições

- O sistema permitiu a entrada de um valor com mais de 200 caracteres.
- A validação do tamanho máximo não foi aplicada.

### Resultado Obtido

O sistema permitiu a criação da equipe utilizando um capitão com mais de 200 caracteres.

### Observações

O comportamento foi identificado como possível defeito de validação e usabilidade.

# 🧪 Casos de Teste — Validação da Quantidade de Jogadores

## CT-TEAM-029 — Criar equipe informando 0 jogadores

| Campo                   | Descrição                                                                                    |
| ----------------------- | -------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TEAM-029                                                                                  |
| **Título**              | Validar criação de equipe com quantidade de jogadores igual a zero                           |
| **Prioridade**          | 🔴 Alta                                                                                      |
| **Rastreabilidade**     | RN10                                                                                         |
| **Cenário relacionado** | CTN-TEAM-029                                                                                 |
| **Status**              | 🟢 Aprovado                                                                                  |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à tela de criação de equipe. |

### Dados de Teste

| Campo                       | Valor      |
| --------------------------- | ---------- |
| **Nome da equipe**          | Feras 029  |
| **Capitão**                 | João Silva |
| **Quantidade de jogadores** | 0          |

### Passos

| Passo | Ação                                           | Resultado Esperado                           | Status |
| ----- | ---------------------------------------------- | -------------------------------------------- | ------ |
| 1     | Acessar a tela de criação de equipe            | A tela de criação é apresentada              | 🟢     |
| 2     | Preencher os demais campos com dados válidos   | Os dados são aceitos                         | 🟢     |
| 3     | Informar 0 no campo de quantidade de jogadores | O sistema deve impedir o valor 0             | 🟢     |
| 4     | Submeter o cadastro                            | O sistema deve impedir a criação da equipe   | 🟢     |

### Pós-Condições

- A equipe não é criada.
- O valor 0 é rejeitado pelo sistema.

### Resultado Obtido

O sistema não permitiu a criação de uma equipe informando 0 jogadores.

### Observações

O comportamento está de acordo com a RN10.

---

## CT-TEAM-030 — Criar equipe informando 1 jogador

| Campo                   | Descrição                                                                                    |
| ----------------------- | -------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TEAM-030                                                                                  |
| **Título**              | Validar criação de equipe com a quantidade mínima de 1 jogador                               |
| **Prioridade**          | 🟡 Média                                                                                     |
| **Rastreabilidade**     | RN10                                                                                         |
| **Cenário relacionado** | CTN-TEAM-030                                                                                 |
| **Status**              | 🟢 Aprovado                                                                                  |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à tela de criação de equipe. |

### Dados de Teste

| Campo                       | Valor      |
| --------------------------- | ---------- |
| **Nome da equipe**          | Feras 030  |
| **Capitão**                 | João Silva |
| **Quantidade de jogadores** | 1          |

### Passos

| Passo | Ação                                           | Resultado Esperado                          | Status |
| ----- | ---------------------------------------------- | ------------------------------------------- | ------ |
| 1     | Acessar a tela de criação de equipe            | A tela de criação é apresentada             | 🟢     |
| 2     | Preencher os demais campos com dados válidos   | Os dados são aceitos                        | 🟢     |
| 3     | Informar 1 no campo de quantidade de jogadores | O sistema aceita o valor informado          | 🟢     |
| 4     | Submeter o cadastro                            | A equipe é criada com sucesso               | 🟢     |

### Pós-Condições

- A equipe é criada.
- A quantidade de 1 jogador é aceita.

### Resultado Obtido

O sistema permitiu a criação da equipe informando 1 jogador.

### Observações

O comportamento está de acordo com a RN10.

---

## CT-TEAM-031 — Criar equipe informando 2 jogadores

| Campo                   | Descrição                                                                                    |
| ----------------------- | -------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TEAM-031                                                                                  |
| **Título**              | Validar criação de equipe com quantidade de jogadores acima do limite mínimo                |
| **Prioridade**          | 🟡 Média                                                                                     |
| **Rastreabilidade**     | RN10                                                                                         |
| **Cenário relacionado** | CTN-TEAM-031                                                                                 |
| **Status**              | 🟢 Aprovado                                                                                  |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à tela de criação de equipe. |

### Dados de Teste

| Campo                       | Valor      |
| --------------------------- | ---------- |
| **Nome da equipe**          | Feras 031  |
| **Capitão**                 | João Silva |
| **Quantidade de jogadores** | 2          |

### Passos

| Passo | Ação                                           | Resultado Esperado                          | Status |
| ----- | ---------------------------------------------- | ------------------------------------------- | ------ |
| 1     | Acessar a tela de criação de equipe            | A tela de criação é apresentada             | 🟢     |
| 2     | Preencher os demais campos com dados válidos   | Os dados são aceitos                        | 🟢     |
| 3     | Informar 2 no campo de quantidade de jogadores | O sistema aceita o valor informado          | 🟢     |
| 4     | Submeter o cadastro                            | A equipe é criada com sucesso               | 🟢     |

### Pós-Condições

- A equipe é criada.
- A quantidade de 2 jogadores é aceita.

### Resultado Obtido

O sistema permitiu a criação da equipe informando 2 jogadores.

### Observações

O comportamento está de acordo com a RN10.

---

## CT-TEAM-032 — Tentar criar equipe informando quantidade negativa de jogadores

| Campo                   | Descrição                                                                                    |
| ----------------------- | -------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TEAM-032                                                                                  |
| **Título**              | Validar comportamento da quantidade negativa de jogadores                                   |
| **Prioridade**          | 🔴 Alta                                                                                      |
| **Rastreabilidade**     | RN10                                                                                         |
| **Cenário relacionado** | CTN-TEAM-032                                                                                 |
| **Status**              | 🟢 Aprovado                                                                                  |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à tela de criação de equipe. |

### Dados de Teste

| Campo                       | Valor      |
| --------------------------- | ---------- |
| **Nome da equipe**          | Feras 032  |
| **Capitão**                 | João Silva |
| **Quantidade de jogadores** | -1         |

### Passos

| Passo | Ação                                           | Resultado Esperado                          | Status |
| ----- | ---------------------------------------------- | ------------------------------------------- | ------ |
| 1     | Acessar a tela de criação de equipe            | A tela de criação é apresentada             | 🟢     |
| 2     | Preencher os demais campos com dados válidos   | Os dados são aceitos                        | 🟢     |
| 3     | Informar quantidade negativa de jogadores     | O sistema deve impedir o valor negativo     | 🟢     |
| 4     | Submeter o cadastro                            | O sistema deve impedir a criação             | 🟢     |

### Pós-Condições

- A equipe não é criada.
- Valores negativos são rejeitados.

### Resultado Obtido

O sistema não permitiu a criação de uma equipe com quantidade negativa de jogadores.

### Observações

O comportamento está de acordo com a RN10.

---

## CT-TEAM-033 — Tentar criar equipe informando valor não numérico

| Campo                   | Descrição                                                                                    |
| ----------------------- | -------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TEAM-033                                                                                  |
| **Título**              | Validar comportamento do campo de quantidade de jogadores com valor não numérico             |
| **Prioridade**          | 🔴 Alta                                                                                      |
| **Rastreabilidade**     | RN10                                                                                         |
| **Cenário relacionado** | CTN-TEAM-033                                                                                 |
| **Status**              | 🟢 Aprovado                                                                                  |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à tela de criação de equipe. |

### Dados de Teste

| Campo                       | Valor      |
| --------------------------- | ---------- |
| **Nome da equipe**          | Feras 033  |
| **Capitão**                 | João Silva |
| **Quantidade de jogadores** | `abc`      |

### Passos

| Passo | Ação                                             | Resultado Esperado                            | Status |
| ----- | ------------------------------------------------ | --------------------------------------------- | ------ |
| 1     | Acessar a tela de criação de equipe             | A tela de criação é apresentada               | 🟢     |
| 2     | Preencher os demais campos com dados válidos    | Os dados são aceitos                          | 🟢     |
| 3     | Tentar informar letras no campo de quantidade   | O campo deve impedir valores não numéricos    | 🟢     |
| 4     | Submeter o cadastro                              | A equipe não deve ser criada                  | 🟢     |

### Pós-Condições

- A equipe não é criada.
- O campo permanece restrito a valores numéricos.

### Resultado Obtido

O campo de quantidade de jogadores não permitiu a inserção de valores não numéricos.

### Observações

O comportamento está de acordo com a RN10.

---

## CT-TEAM-034 — Tentar criar equipe informando quantidade decimal

| Campo                   | Descrição                                                                                    |
| ----------------------- | -------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TEAM-034                                                                                  |
| **Título**              | Validar comportamento da quantidade decimal de jogadores                                     |
| **Prioridade**          | 🔴 Alta                                                                                      |
| **Rastreabilidade**     | RN10                                                                                         |
| **Cenário relacionado** | CTN-TEAM-034                                                                                 |
| **Status**              | 🟢 Aprovado                                                                                  |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à tela de criação de equipe. |

### Dados de Teste

| Campo                       | Valor      |
| --------------------------- | ---------- |
| **Nome da equipe**          | Feras 034  |
| **Capitão**                 | João Silva |
| **Quantidade de jogadores** | 2,5        |

### Passos

| Passo | Ação                                             | Resultado Esperado                          | Status |
| ----- | ------------------------------------------------ | ------------------------------------------- | ------ |
| 1     | Acessar a tela de criação de equipe             | A tela de criação é apresentada             | 🟢     |
| 2     | Preencher os demais campos com dados válidos    | Os dados são aceitos                        | 🟢     |
| 3     | Informar uma quantidade decimal de jogadores    | O sistema deve impedir valores decimais     | 🟢     |
| 4     | Submeter o cadastro                              | O sistema deve impedir a criação             | 🟢     |

### Pós-Condições

- A equipe não é criada.
- Valores decimais são rejeitados.

### Resultado Obtido

O sistema não permitiu a criação de uma equipe com quantidade decimal de jogadores.

### Observações

O comportamento está de acordo com a RN10.

---

## CT-TEAM-035 — Tentar criar equipe informando caracteres especiais

| Campo                   | Descrição                                                                                    |
| ----------------------- | -------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TEAM-035                                                                                  |
| **Título**              | Validar comportamento da quantidade de jogadores com caracteres especiais                   |
| **Prioridade**          | 🔴 Alta                                                                                      |
| **Rastreabilidade**     | RN10                                                                                         |
| **Cenário relacionado** | CTN-TEAM-035                                                                                 |
| **Status**              | 🟢 Aprovado                                                                                  |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à tela de criação de equipe. |

### Dados de Teste

| Campo                       | Valor      |
| --------------------------- | ---------- |
| **Nome da equipe**          | Feras 035  |
| **Capitão**                 | João Silva |
| **Quantidade de jogadores** | `@#$%`     |

### Passos

| Passo | Ação                                              | Resultado Esperado                         | Status |
| ----- | ------------------------------------------------- | ------------------------------------------ | ------ |
| 1     | Acessar a tela de criação de equipe              | A tela de criação é apresentada            | 🟢     |
| 2     | Preencher os demais campos com dados válidos     | Os dados são aceitos                       | 🟢     |
| 3     | Tentar informar caracteres especiais no campo    | O sistema deve impedir valores inválidos   | 🟢     |
| 4     | Submeter o cadastro                               | O sistema deve impedir a criação            | 🟢     |

### Pós-Condições

- A equipe não é criada.
- Caracteres especiais são rejeitados.

### Resultado Obtido

O sistema não permitiu a criação de uma equipe utilizando caracteres especiais no campo de quantidade de jogadores.

### Observações

O comportamento está de acordo com a RN10.

---

## CT-TEAM-036 — Tentar criar equipe informando quantidade excessivamente grande de jogadores

| Campo                   | Descrição                                                                                           |
| ----------------------- | --------------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TEAM-036                                                                                         |
| **Título**              | Validar comportamento do campo de quantidade de jogadores com entrada excessivamente grande        |
| **Prioridade**          | 🔴 Alta                                                                                             |
| **Rastreabilidade**     | RN10                                                                                                |
| **Cenário relacionado** | CTN-TEAM-036                                                                                        |
| **Status**              | 🔴 Reprovado                                                                                        |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à tela de criação de equipe.       |

### Dados de Teste

| Campo                       | Valor                                    |
| --------------------------- | ---------------------------------------- |
| **Nome da equipe**          | Feras 036                                |
| **Capitão**                 | João Silva                               |
| **Quantidade de jogadores** | Valor numérico excessivamente grande     |

### Passos

| Passo | Ação                                           | Resultado Esperado                                                   | Status |
| ----- | ---------------------------------------------- | -------------------------------------------------------------------- | ------ |
| 1     | Acessar a tela de criação de equipe            | A tela de criação é apresentada                                      | 🟢     |
| 2     | Preencher os demais campos com dados válidos   | Os dados são aceitos                                                 | 🟢     |
| 3     | Informar uma quantidade excessivamente grande  | O sistema deve impedir uma quantidade sem limite adequado            | 🔴     |
| 4     | Submeter o cadastro                             | O sistema deve impedir a criação e preservar a integridade do layout | 🔴     |

### Pós-Condições

- O sistema permitiu uma quantidade excessivamente grande de jogadores.
- A interface apresentou comportamento inadequado.

### Resultado Obtido

O sistema permitiu informar uma quantidade excessivamente grande de jogadores. Após a utilização desse valor, a apresentação da interface ficou desconfigurada.

### Observações

O comportamento foi identificado como possível defeito de validação e usabilidade.

# 🧪 Casos de Teste — Editar Equipe

## CT-TEAM-037 — Participante editar sua própria equipe informando dados válidos

| Campo                   | Descrição                                                                                     |
| ----------------------- | --------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TEAM-037                                                                                   |
| **Título**              | Validar edição da própria equipe pelo participante                                             |
| **Prioridade**          | 🟡 Média                                                                                      |
| **Rastreabilidade**     | RF08                                                                                          |
| **Cenário relacionado** | CTN-TEAM-037                                                                                  |
| **Status**              | 🟢 Aprovado                                                                                   |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Participante autenticado.<br>Participante possui uma equipe cadastrada.<br>Acesso à tela de equipes. |

### Dados de Teste

| Campo                       | Valor                |
| --------------------------- | -------------------- |
| **Nome da equipe**          | Feras 037            |
| **Novo nome da equipe**     | Feras Atualizada 037 |
| **Capitão**                 | João Silva           |
| **Quantidade de jogadores** | 5                    |

### Passos

| Passo | Ação                                           | Resultado Esperado                              | Status |
| ----- | ---------------------------------------------- | ----------------------------------------------- | ------ |
| 1     | Acessar a tela de equipes                      | A equipe do participante é apresentada         | 🟢     |
| 2     | Selecionar a opção de editar a própria equipe  | A tela de edição é apresentada                 | 🟢     |
| 3     | Alterar os dados para valores válidos          | O sistema aceita os dados informados            | 🟢     |
| 4     | Submeter a edição                              | A equipe é atualizada com sucesso               | 🟢     |

### Pós-Condições

- A equipe permanece vinculada ao participante.
- Os dados alterados são apresentados corretamente.

### Resultado Obtido

O sistema permitiu que o participante editasse sua própria equipe utilizando dados válidos.

### Observações

O comportamento está de acordo com o requisito RF08.


## CT-TEAM-038 — Participante editar equipe já vinculada a um torneio

| Campo                   | Descrição                                                                                     |
| ----------------------- | --------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TEAM-038                                                                                   |
| **Título**              | Validar edição de equipe já vinculada a um torneio                                              |
| **Prioridade**          | 🟡 Média                                                                                      |
| **Rastreabilidade**     | RF08                                                                                          |
| **Cenário relacionado** | CTN-TEAM-038                                                                                  |
| **Status**              | 🟢 Aprovado                                                                                   |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Participante autenticado.<br>Participante possui uma equipe cadastrada e vinculada a um torneio.<br>Acesso à tela de equipes. |

### Dados de Teste

| Campo                       | Valor                |
| --------------------------- | -------------------- |
| **Nome da equipe**          | Feras 038            |
| **Novo nome da equipe**     | Feras Atualizada 038 |
| **Capitão**                 | João Silva           |
| **Quantidade de jogadores** | 5                    |
| **Torneio**                 | Torneio Teste 038    |

### Passos

| Passo | Ação                                                   | Resultado Esperado                              | Status |
| ----- | ------------------------------------------------------ | ----------------------------------------------- | ------ |
| 1     | Acessar a tela de equipes                              | A equipe vinculada ao torneio é apresentada     | 🟢     |
| 2     | Selecionar a opção de editar a equipe                 | A tela de edição é apresentada                  | 🟢     |
| 3     | Alterar os dados da equipe para valores válidos       | O sistema aceita os dados informados             | 🟢     |
| 4     | Submeter a edição                                      | A equipe é atualizada com sucesso                | 🟢     |

### Pós-Condições

- A equipe permanece vinculada ao torneio.
- Os dados alterados são apresentados corretamente.
- A edição é concluída com sucesso.

### Resultado Obtido

O sistema permitiu que o participante editasse uma equipe que já estava vinculada a um torneio.

### Observações

O comportamento foi observado durante a execução e está sendo registrado como aprovado, pois o sistema permitiu a edição da equipe mesmo após sua vinculação a um torneio.

# 🧪 Casos de Teste — Validação das Regras durante a Edição

## CT-TEAM-039 — Alterar o nome da equipe mantendo o mesmo nome atual

| Campo                   | Descrição                                                                                     |
| ----------------------- | --------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TEAM-039                                                                                   |
| **Título**              | Validar unicidade do nome da equipe durante a edição                                           |
| **Prioridade**          | 🔴 Alta                                                                                       |
| **Rastreabilidade**     | RN08                                                                                          |
| **Cenário relacionado** | CTN-TEAM-039                                                                                  |
| **Status**              | 🔴 Reprovado                                                                                  |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Participante autenticado.<br>Participante possui uma equipe cadastrada.<br>A equipe possui um nome já cadastrado no sistema. |

### Dados de Teste

| Campo                       | Valor             |
| --------------------------- | ----------------- |
| **Nome atual da equipe**    | Feras             |
| **Novo nome da equipe**     | Feras             |
| **Capitão**                 | João Silva        |
| **Quantidade de jogadores** | 5                 |

### Passos

| Passo | Ação                                                    | Resultado Esperado                                      | Status |
| ----- | ------------------------------------------------------- | ------------------------------------------------------- | ------ |
| 1     | Acessar a tela de equipes                               | A equipe cadastrada é apresentada                       | 🟢     |
| 2     | Selecionar a opção de editar a equipe                  | A tela de edição é apresentada                          | 🟢     |
| 3     | Manter o mesmo nome atualmente cadastrado para a equipe | O sistema deve validar a unicidade do nome da equipe    | 🔴     |
| 4     | Submeter a edição                                       | O sistema deve impedir o cadastro de nome já existente | 🔴     |

### Pós-Condições

- O sistema permitiu a utilização do mesmo nome sem realizar a validação esperada.
- A regra de unicidade do nome da equipe não foi aplicada durante a edição.

### Resultado Obtido

O sistema permitiu salvar a equipe mantendo o mesmo nome já cadastrado, sem apresentar uma validação relacionada à unicidade do nome.

### Observações

O comportamento foi identificado como possível defeito na aplicação da RN08 durante a edição da equipe.

# 🧪 Casos de Teste — Excluir Equipe

## CT-TEAM-040 — Participante excluir sua própria equipe

| Campo                   | Descrição                                                                                     |
| ----------------------- | --------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TEAM-040                                                                                   |
| **Título**              | Validar exclusão da própria equipe pelo participante                                           |
| **Prioridade**          | 🟡 Média                                                                                      |
| **Rastreabilidade**     | RF09                                                                                          |
| **Cenário relacionado** | CTN-TEAM-040                                                                                  |
| **Status**              | 🟢 Aprovado                                                                                   |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Participante autenticado.<br>Participante possui uma equipe cadastrada.<br>Acesso à tela de equipes. |

### Dados de Teste

| Campo                       | Valor          |
| --------------------------- | -------------- |
| **Nome da equipe**          | Feras          |
| **Capitão**                 | João Silva     |
| **Quantidade de jogadores** | 5              |

### Passos

| Passo | Ação                                  | Resultado Esperado                              | Status |
| ----- | ------------------------------------- | ----------------------------------------------- | ------ |
| 1     | Acessar a tela de equipes              | A equipe cadastrada é apresentada              | 🟢     |
| 2     | Localizar a própria equipe              | A equipe é apresentada ao participante          | 🟢     |
| 3     | Selecionar a opção de excluir a equipe | O sistema solicita a confirmação da exclusão    | 🟢     |
| 4     | Confirmar a exclusão                   | A equipe é excluída com sucesso                 | 🟢     |
| 5     | Verificar a lista de equipes            | A equipe excluída não é mais apresentada        | 🟢     |

### Pós-Condições

- A equipe é removida do sistema.
- A equipe não aparece mais na lista de equipes do participante.

### Resultado Obtido

O sistema permitiu que o participante excluísse sua própria equipe com sucesso.

### Observações

O comportamento está de acordo com o requisito RF09.

# 🧪 Casos de Teste — Excluir Equipe

## CT-TEAM-041 — Tentar excluir equipe já inscrita em um torneio

| Campo                   | Descrição                                                                                         |
| ----------------------- | ------------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TEAM-041                                                                                       |
| **Título**              | Validar exclusão de equipe já inscrita em um torneio                                               |
| **Prioridade**          | 🔴 Alta                                                                                           |
| **Rastreabilidade**     | RF09                                                                                              |
| **Cenário relacionado** | CTN-TEAM-041                                                                                      |
| **Status**              | 🟢 Aprovado                                                                                       |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Participante autenticado.<br>Participante possui uma equipe cadastrada.<br>A equipe está inscrita em um torneio. |

### Dados de Teste

| Campo              | Valor              |
| ------------------ | ------------------ |
| **Nome da equipe** | Feras              |
| **Torneio**        | Torneio Teste      |
| **Status**         | Equipe inscrita    |

### Passos

| Passo | Ação                                                   | Resultado Esperado                                      | Status |
| ----- | ------------------------------------------------------ | ------------------------------------------------------- | ------ |
| 1     | Acessar a tela de equipes                              | A equipe cadastrada é apresentada                       | 🟢     |
| 2     | Localizar a equipe inscrita em um torneio              | A equipe é apresentada como vinculada ao torneio        | 🟢     |
| 3     | Selecionar a opção de excluir a equipe                 | O sistema impede a exclusão da equipe                   | 🟢     |
| 4     | Verificar a permanência da equipe                      | A equipe permanece cadastrada e vinculada ao torneio    | 🟢     |

### Pós-Condições

- A equipe permanece cadastrada no sistema.
- A equipe continua vinculada ao torneio.
- Nenhum dado da equipe é removido.

### Resultado Obtido

O sistema não permitiu a exclusão de uma equipe que já estava inscrita em um torneio.

### Observações

O comportamento está de acordo com o esperado, preservando a equipe enquanto ela estiver vinculada a um torneio.