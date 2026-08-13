# 🧪 Casos de Teste - Autenticação e Login

## 🏆 ArenaCup — Sistema Web de Gerenciamento de Torneios

### 📌 Informações do documento

| Informação | Detalhe |
|---|---|
| **Projeto** | ArenaCup |
| **Documento** | Casos de Teste |
| **Base** | ISO/IEC/IEEE 29119-3 |
| **Versão** | 1.11 |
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

# 🔐 Autenticação

## 👤 Cadastro de Usuário

### CT-AUTH-001 — Cadastrar usuário com todos os dados válidos

| Campo | Descrição |
|---|---|
| **ID** | CT-AUTH-001 |
| **Título** | Cadastrar usuário com todos os dados válidos |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF01 |
| **Cenário relacionado** | CTN-AUTH-001 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Usuário ainda não cadastrado.<br>Acesso à tela de cadastro. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Nome** | Lúcia de Melo |
| **E-mail** | lucia.teste@example.com |
| **Senha** | Arena123 |
| **Perfil** | Participante |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---|---|---|---|
| 1 | Acessar a aplicação ArenaCup | A aplicação é apresentada | 🟢 |
| 2 | Acessar a tela de cadastro | A tela de cadastro é apresentada | 🟢 |
| 3 | Informar o nome "Lúcia de Melo" | O nome é aceito pelo sistema | 🟢 |
| 4 | Informar o e-mail "lucia.teste@example.com" | O e-mail é aceito pelo sistema | 🟢 |
| 5 | Informar a senha "Arena123" | A senha é aceita pelo sistema | 🟢 |
| 6 | Selecionar o perfil "Participante" | O perfil Participante é selecionado | 🟢 |
| 7 | Submeter o cadastro | O sistema realiza o cadastro do usuário com sucesso | 🟢 |

### Pós-Condições

- O usuário é registrado no sistema.
- O e-mail utilizado fica associado ao usuário cadastrado.
- O usuário pode utilizar suas credenciais para realizar login.

### Resultado Obtido

Cadastro realizado com sucesso.

### Observações

Teste executado com sucesso. Todos os passos apresentaram o comportamento esperado.

---

### CT-AUTH-002 — Cadastrar usuário sem informar o nome

| Campo | Descrição |
|---|---|
| **ID** | CT-AUTH-002 |
| **Título** | Validar obrigatoriedade do campo Nome no cadastro |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF01 |
| **Cenário relacionado** | CTN-AUTH-002 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Acesso à tela de cadastro. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Nome** | *(vazio)* |
| **E-mail** | lucia002@example.com |
| **Senha** | Senha002! |
| **Perfil** | Participante |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---|---|---|---|
| 1 | Acessar a aplicação ArenaCup | A aplicação é apresentada | 🟢 |
| 2 | Acessar a tela de cadastro | A tela de cadastro é apresentada | 🟢 |
| 3 | Deixar o campo Nome vazio | O campo permanece sem preenchimento | 🟢 |
| 4 | Informar o e-mail "lucia002@example.com" | O sistema não permite prosseguir com o cadastro enquanto o campo Nome estiver vazio | 🟢 |
| 5 | Informar a senha "Senha002!" | O sistema mantém o bloqueio do cadastro devido à ausência do Nome | 🟢 |
| 6 | Selecionar o perfil "Participante" | O sistema mantém o bloqueio do cadastro devido à ausência do Nome | 🟢 |
| 7 | Submeter o cadastro | O sistema impede o cadastro e realiza a validação de obrigatoriedade do campo Nome | 🟢 |

### Pós-Condições

- O usuário não é cadastrado.
- Nenhum novo registro deve ser criado no sistema.

### Resultado Obtido

O sistema impediu o cadastro devido ao campo Nome estar vazio.

### Observações

O sistema realiza a validação do campo Nome antes de permitir o prosseguimento do cadastro. Dessa forma, os demais campos não chegam a ser efetivamente processados para submissão enquanto o Nome permanece vazio.

---

### CT-AUTH-003 — Cadastrar usuário sem informar o e-mail

| Campo | Descrição |
|---|---|
| **ID** | CT-AUTH-003 |
| **Título** | Validar obrigatoriedade do campo E-mail no cadastro |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF01 |
| **Cenário relacionado** | CTN-AUTH-003 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Acesso à tela de cadastro. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Nome** | Marina Souza |
| **E-mail** | *(vazio)* |
| **Senha** | Senha003@ |
| **Perfil** | Organizador |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---|---|---|---|
| 1 | Acessar a aplicação ArenaCup | A aplicação é apresentada | 🟢 |
| 2 | Acessar a tela de cadastro | A tela de cadastro é apresentada | 🟢 |
| 3 | Informar o nome "Marina Souza" | O nome é aceito pelo sistema | 🟢 |
| 4 | Deixar o campo E-mail vazio | O campo permanece sem preenchimento | 🟢 |
| 5 | Informar a senha "Senha003@" | O sistema não permite prosseguir com o cadastro enquanto o campo E-mail estiver vazio | 🟢 |
| 6 | Selecionar o perfil "Organizador" | O sistema mantém o bloqueio do cadastro devido à ausência do E-mail | 🟢 |
| 7 | Submeter o cadastro | O sistema impede o cadastro e realiza a validação de obrigatoriedade do campo E-mail | 🟢 |

### Pós-Condições

- O usuário não é cadastrado.
- Nenhum novo registro deve ser criado no sistema.

### Resultado Obtido

O sistema impediu o cadastro devido ao campo E-mail estar vazio.

### Observações

O sistema realiza a validação do campo E-mail antes de permitir o prosseguimento do cadastro. Dessa forma, o cadastro não pode ser submetido enquanto o E-mail permanecer vazio.

---

### CT-AUTH-004 — Cadastrar usuário sem informar a senha

| Campo | Descrição |
|---|---|
| **ID** | CT-AUTH-004 |
| **Título** | Validar obrigatoriedade do campo Senha no cadastro |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF01 |
| **Cenário relacionado** | CTN-AUTH-004 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Acesso à tela de cadastro. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Nome** | Carlos Oliveira |
| **E-mail** | lucia004@example.com |
| **Senha** | *(vazio)* |
| **Perfil** | Participante |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---|---|---|---|
| 1 | Acessar a aplicação ArenaCup | A aplicação é apresentada | 🟢 |
| 2 | Acessar a tela de cadastro | A tela de cadastro é apresentada | 🟢 |
| 3 | Informar o nome "Carlos Oliveira" | O nome é aceito pelo sistema | 🟢 |
| 4 | Informar o e-mail "lucia004@example.com" | O e-mail é aceito pelo sistema | 🟢 |
| 5 | Deixar o campo Senha vazio | O campo permanece sem preenchimento | 🟢 |
| 6 | Selecionar o perfil "Participante" | O sistema mantém o bloqueio do cadastro devido à ausência da Senha | 🟢 |
| 7 | Submeter o cadastro | O sistema impede o cadastro e realiza a validação de obrigatoriedade do campo Senha | 🟢 |

### Pós-Condições

- O usuário não é cadastrado.
- Nenhum novo registro deve ser criado no sistema.

### Resultado Obtido

O sistema impediu o cadastro devido ao campo Senha estar vazio.

### Observações

O sistema realiza a validação do campo Senha antes de permitir a conclusão do cadastro. O usuário não é cadastrado enquanto a Senha permanecer vazia.

---

### CT-AUTH-005 — Cadastrar usuário sem selecionar o perfil

| Campo | Descrição |
|---|---|
| **ID** | CT-AUTH-005 |
| **Título** | Validar obrigatoriedade do campo Perfil no cadastro |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF01 |
| **Cenário relacionado** | CTN-AUTH-005 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Acesso à tela de cadastro. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Nome** | João Ferreira |
| **E-mail** | lucia005@example.com |
| **Senha** | Teste005# |
| **Perfil** | *(não selecionado)* |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---|---|---|---|
| 1 | Acessar a aplicação ArenaCup | A aplicação é apresentada | 🟢 |
| 2 | Acessar a tela de cadastro | A tela de cadastro é apresentada | 🟢 |
| 3 | Informar o nome "João Ferreira" | O nome é aceito pelo sistema | 🟢 |
| 4 | Informar o e-mail "lucia005@example.com" | O e-mail é aceito pelo sistema | 🟢 |
| 5 | Informar a senha "Teste005#" | A senha é aceita pelo sistema | 🟢 |
| 6 | Não selecionar nenhum perfil | Nenhum perfil é selecionado | 🟢 |
| 7 | Submeter o cadastro | O sistema impede o cadastro devido à ausência do Perfil | 🟢 |

### Pós-Condições

- O usuário não é cadastrado.
- Nenhum novo registro deve ser criado no sistema.

### Resultado Obtido

O sistema impediu o cadastro devido à ausência de um perfil selecionado.

### Observações

O comportamento apresentado está de acordo com a obrigatoriedade definida para o campo Perfil.

---

### CT-AUTH-006 — Cadastrar usuário com todos os campos vazios

| Campo | Descrição |
|---|---|
| **ID** | CT-AUTH-006 |
| **Título** | Validar cadastro com todos os campos obrigatórios vazios |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF01 |
| **Cenário relacionado** | CTN-AUTH-006 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Acesso à tela de cadastro. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Nome** | *(vazio)* |
| **E-mail** | *(vazio)* |
| **Senha** | *(vazio)* |
| **Perfil** | *(não selecionado)* |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---|---|---|---|
| 1 | Acessar a aplicação ArenaCup | A aplicação é apresentada | 🟢 |
| 2 | Acessar a tela de cadastro | A tela de cadastro é apresentada | 🟢 |
| 3 | Deixar o campo Nome vazio | O campo permanece sem preenchimento | 🟢 |
| 4 | Deixar o campo E-mail vazio | O campo permanece sem preenchimento | 🟢 |
| 5 | Deixar o campo Senha vazio | O campo permanece sem preenchimento | 🟢 |
| 6 | Não selecionar nenhum perfil | Nenhum perfil é selecionado | 🟢 |
| 7 | Submeter o cadastro | O sistema impede o cadastro e realiza a validação dos campos obrigatórios | 🟢 |

### Pós-Condições

- O usuário não é cadastrado.
- Nenhum novo registro deve ser criado no sistema.

### Resultado Obtido

O sistema impediu o cadastro devido à ausência dos dados obrigatórios.

### Observações

A validação ocorre inicialmente no campo Nome. Como o campo está vazio, o sistema impede o prosseguimento do cadastro, não sendo necessário avançar para a validação dos demais campos para que o objetivo do teste seja atendido.
# 👤 Validação dos Campos do Cadastro

## Validação do campo Nome

### CT-AUTH-007 — Cadastrar usuário com nome contendo letras maiúsculas

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-AUTH-007                                                |
| **Título**              | Validar cadastro com nome contendo letras maiúsculas       |
| **Prioridade**          | 🟡 Média                                                   |
| **Rastreabilidade**     | RF01                                                       |
| **Cenário relacionado** | CTN-AUTH-007                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de cadastro. |

### Dados de Teste

| Campo      | Valor                                                    |
| ---------- | -------------------------------------------------------- |
| **Nome**   | MARCELO OLIVEIRA                                         |
| **E-mail** | marcelo007@example.com                                   |
| **Senha**  | NomeTeste007@                                            |
| **Perfil** | Organizador                                              |

### Passos

| Passo | Ação                                           | Resultado Esperado                       | Status |
| ----- | ---------------------------------------------- | ---------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup                   | A aplicação é apresentada                | 🟢     |
| 2     | Acessar a tela de cadastro                     | A tela de cadastro é apresentada         | 🟢     |
| 3     | Informar o nome "MARCELO OLIVEIRA"            | O sistema aceita o nome informado        | 🟢     |
| 4     | Informar o e-mail "marcelo007@example.com"    | O e-mail é aceito pelo sistema           | 🟢     |
| 5     | Informar a senha "NomeTeste007@"              | A senha é aceita pelo sistema            | 🟢     |
| 6     | Selecionar o perfil "Organizador"             | O perfil é selecionado                   | 🟢     |
| 7     | Submeter o cadastro                            | O sistema realiza o cadastro com sucesso | 🟢     |

### Pós-Condições

- O usuário é cadastrado no sistema.

### Resultado Obtido

O sistema permitiu o cadastro utilizando o nome totalmente em letras maiúsculas.

### Observações

O sistema permite nomes utilizando somente letras maiúsculas.

---

### CT-AUTH-008 — Cadastrar usuário com nome contendo letras minúsculas

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-AUTH-008                                                |
| **Título**              | Validar cadastro com nome contendo letras minúsculas       |
| **Prioridade**          | 🟡 Média                                                   |
| **Rastreabilidade**     | RF01                                                       |
| **Cenário relacionado** | CTN-AUTH-008                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de cadastro. |

### Dados de Teste

| Campo      | Valor                                                     |
| ---------- | --------------------------------------------------------- |
| **Nome**   | fernando costa                                            |
| **E-mail** | fernando007@example.com                                   |
| **Senha**  | NomeTeste007#                                             |
| **Perfil** | Participante                                              |

### Passos

| Passo | Ação                                            | Resultado Esperado                       | Status |
| ----- | ----------------------------------------------- | ---------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup                    | A aplicação é apresentada                | 🟢     |
| 2     | Acessar a tela de cadastro                      | A tela de cadastro é apresentada         | 🟢     |
| 3     | Informar o nome "fernando costa"               | O sistema aceita o nome informado        | 🟢     |
| 4     | Informar o e-mail "fernando007@example.com"    | O e-mail é aceito pelo sistema           | 🟢     |
| 5     | Informar a senha "NomeTeste007#"               | A senha é aceita pelo sistema            | 🟢     |
| 6     | Selecionar o perfil "Participante"             | O perfil é selecionado                   | 🟢     |
| 7     | Submeter o cadastro                             | O sistema realiza o cadastro com sucesso | 🟢     |

### Pós-Condições

- O usuário é cadastrado no sistema.

### Resultado Obtido

O sistema permitiu o cadastro utilizando o nome totalmente em letras minúsculas.

### Observações

O sistema permite nomes utilizando somente letras minúsculas.

---

### CT-AUTH-009 — Cadastrar usuário com nome contendo letras e números

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-AUTH-009                                                |
| **Título**              | Validar cadastro com nome contendo letras e números        |
| **Prioridade**          | 🟡 Média                                                   |
| **Rastreabilidade**     | RF01                                                       |
| **Cenário relacionado** | CTN-AUTH-009                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de cadastro. |

### Dados de Teste

| Campo      | Valor                  |
| ---------- | ---------------------- |
| **Nome**   | João123                |
| **E-mail** | joao009@example.com    |
| **Senha**  | NomeTeste009!          |
| **Perfil** | Participante           |

### Passos

| Passo | Ação                                      | Resultado Esperado                                | Status |
| ----- | ----------------------------------------- | ------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup              | A aplicação é apresentada                         | 🟢     |
| 2     | Acessar a tela de cadastro                | A tela de cadastro é apresentada                  | 🟢     |
| 3     | Informar o nome "João123"                 | O sistema aceita o nome contendo letras e números | 🟢     |
| 4     | Informar o e-mail "joao009@example.com"   | O e-mail é aceito pelo sistema                    | 🟢     |
| 5     | Informar a senha "NomeTeste009!"          | A senha é aceita pelo sistema                     | 🟢     |
| 6     | Selecionar o perfil "Participante"        | O perfil é selecionado                            | 🟢     |
| 7     | Submeter o cadastro                        | O sistema realiza o cadastro com sucesso          | 🟢     |

### Pós-Condições

- O usuário é cadastrado no sistema.

### Resultado Obtido

O sistema permitiu o cadastro utilizando nome contendo letras e números.

### Observações

O sistema permite nomes contendo letras e números.

---

### CT-AUTH-010 — Cadastrar usuário com nome contendo apenas números

| Campo                   | Descrição                                                                  |
| ----------------------- | -------------------------------------------------------------------------- |
| **ID**                  | CT-AUTH-010                                                                |
| **Título**              | Validar comportamento do sistema ao cadastrar nome contendo apenas números |
| **Prioridade**          | 🔴 Alta                                                                    |
| **Rastreabilidade**     | RF01                                                                       |
| **Cenário relacionado** | CTN-AUTH-010                                                               |
| **Status**              | 🟢 Aprovado                                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de cadastro.                 |

### Dados de Teste

| Campo      | Valor                  |
| ---------- | ---------------------- |
| **Nome**   | 123456                 |
| **E-mail** | numeros010@example.com |
| **Senha**  | NomeTeste010!          |
| **Perfil** | Participante           |

### Passos

| Passo | Ação                                     | Resultado Esperado                                                          | Status |
| ----- | ---------------------------------------- | --------------------------------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup             | A aplicação é apresentada                                                   | 🟢     |
| 2     | Acessar a tela de cadastro               | A tela de cadastro é apresentada                                            | 🟢     |
| 3     | Informar o nome "123456"                 | O sistema deve permitir o preenchimento do nome                            | 🟢     |
| 4     | Informar o e-mail "numeros010@example.com" | O e-mail é aceito pelo sistema                                            | 🟢     |
| 5     | Informar a senha "NomeTeste010!"         | A senha é aceita pelo sistema                                               | 🟢     |
| 6     | Selecionar o perfil "Participante"       | O perfil é selecionado                                                      | 🟢     |
| 7     | Submeter o cadastro                       | O sistema realiza o cadastro com sucesso                                    | 🟢     |

### Pós-Condições

- O usuário é cadastrado no sistema.

### Resultado Obtido

O sistema permitiu o cadastro de um usuário cujo nome é composto exclusivamente por números.

### Observações

O comportamento foi permitido pelo sistema.

---

### CT-AUTH-011 — Cadastrar usuário com nome contendo apenas caracteres especiais

| Campo                   | Descrição                                                                               |
| ----------------------- | --------------------------------------------------------------------------------------- |
| **ID**                  | CT-AUTH-011                                                                             |
| **Título**              | Validar comportamento do sistema ao cadastrar nome contendo apenas caracteres especiais |
| **Prioridade**          | 🔴 Alta                                                                                 |
| **Rastreabilidade**     | RF01                                                                                    |
| **Cenário relacionado** | CTN-AUTH-011                                                                            |
| **Status**              | 🔴 Reprovado                                                                            |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de cadastro.                              |

### Dados de Teste

| Campo      | Valor                   |
| ---------- | ----------------------- |
| **Nome**   | @#$%!                   |
| **E-mail** | especiais011@example.com |
| **Senha**  | NomeTeste011@           |
| **Perfil** | Participante            |

### Passos

| Passo | Ação                                      | Resultado Esperado                                                                       | Status |
| ----- | ----------------------------------------- | ---------------------------------------------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup              | A aplicação é apresentada                                                                | 🟢     |
| 2     | Acessar a tela de cadastro                | A tela de cadastro é apresentada                                                         | 🟢     |
| 3     | Informar o nome "@#$%!"                   | O sistema deve impedir o uso de um nome composto exclusivamente por caracteres especiais | 🔴     |
| 4     | Informar o e-mail "especiais011@example.com" | O e-mail é aceito pelo sistema                                                        | 🟢     |
| 5     | Informar a senha "NomeTeste011@"          | A senha é aceita pelo sistema                                                            | 🟢     |
| 6     | Selecionar o perfil "Participante"       | O perfil é selecionado                                                                   | 🟢     |
| 7     | Submeter o cadastro                       | O sistema deve impedir o cadastro                                                        | 🔴     |

### Pós-Condições

- O usuário foi cadastrado utilizando apenas caracteres especiais no nome.

### Resultado Obtido

O sistema permitiu o cadastro de um usuário cujo nome é composto exclusivamente por caracteres especiais.

### Observações

Comportamento identificado como possível defeito.

---

### CT-AUTH-012 — Cadastrar usuário com nome contendo espaços no início e no final

| Campo                   | Descrição                                                                       |
| ----------------------- | ------------------------------------------------------------------------------- |
| **ID**                  | CT-AUTH-012                                                                     |
| **Título**              | Validar comportamento do sistema ao cadastrar nome com espaços nas extremidades |
| **Prioridade**          | 🔴 Alta                                                                         |
| **Rastreabilidade**     | RF01                                                                            |
| **Cenário relacionado** | CTN-AUTH-013                                                                    |
| **Status**              | 🔴 Reprovado                                                                    |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de cadastro.                      |

### Dados de Teste

| Campo      | Valor                  |
| ---------- | ---------------------- |
| **Nome**   | `  Pedro Almeida  `    |
| **E-mail** | pedro012@example.com   |
| **Senha**  | NomeTeste012$          |
| **Perfil** | Participante           |

### Passos

| Passo | Ação                                      | Resultado Esperado                                             | Status |
| ----- | ----------------------------------------- | -------------------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup              | A aplicação é apresentada                                      | 🟢     |
| 2     | Acessar a tela de cadastro                | A tela de cadastro é apresentada                               | 🟢     |
| 3     | Informar o nome com espaços no início e no final | O sistema deve rejeitar ou remover os espaços das extremidades | 🔴 |
| 4     | Informar o e-mail "pedro012@example.com"  | O e-mail é aceito pelo sistema                                 | 🟢     |
| 5     | Informar a senha "NomeTeste012$"          | A senha é aceita pelo sistema                                  | 🟢     |
| 6     | Selecionar o perfil "Participante"       | O perfil é selecionado                                         | 🟢     |
| 7     | Submeter o cadastro                       | O sistema deve impedir o cadastro ou normalizar os espaços     | 🔴     |

### Pós-Condições

- O usuário foi cadastrado com espaços no início e no final do nome.

### Resultado Obtido

O sistema permitiu o cadastro com espaços antes e depois do nome.

### Observações

Comportamento identificado como possível defeito.

---

### CT-AUTH-013 — Cadastrar usuário com nome contendo apenas espaços

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-AUTH-013                                                |
| **Título**              | Validar cadastro com nome contendo apenas espaços          |
| **Prioridade**          | 🔴 Alta                                                    |
| **Rastreabilidade**     | RF01                                                       |
| **Cenário relacionado** | CTN-AUTH-012                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de cadastro. |

### Dados de Teste

| Campo      | Valor                  |
| ---------- | ---------------------- |
| **Nome**   | `     `                |
| **E-mail** | espacos013@example.com |
| **Senha**  | NomeTeste013#          |
| **Perfil** | Participante           |

### Passos

| Passo | Ação                                  | Resultado Esperado                | Status |
| ----- | ------------------------------------- | --------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup          | A aplicação é apresentada         | 🟢     |
| 2     | Acessar a tela de cadastro            | A tela de cadastro é apresentada  | 🟢     |
| 3     | Informar apenas espaços no campo Nome | O sistema deve impedir o cadastro | 🟢     |
| 4     | Submeter o cadastro                   | O sistema impede o cadastro       | 🟢     |

### Pós-Condições

- O usuário não é cadastrado.

### Resultado Obtido

O sistema não permitiu o cadastro de usuário com nome composto apenas por espaços.

### Observações

Comportamento de validação considerado adequado.

---

### CT-AUTH-014 — Cadastrar usuário com múltiplos espaços entre palavras

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-AUTH-014                                                |
| **Título**              | Validar cadastro com múltiplos espaços entre palavras     |
| **Prioridade**          | 🟡 Média                                                   |
| **Rastreabilidade**     | RF01                                                       |
| **Cenário relacionado** | CTN-AUTH-014                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de cadastro. |

### Dados de Teste

| Campo      | Valor                       |
| ---------- | --------------------------- |
| **Nome**   | Pedro    Almeida             |
| **E-mail** | pedro016@example.com        |
| **Senha**  | NomeTeste016@               |
| **Perfil** | Participante                |

### Passos

| Passo | Ação                                      | Resultado Esperado                       | Status |
| ----- | ----------------------------------------- | ---------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup              | A aplicação é apresentada                | 🟢     |
| 2     | Acessar a tela de cadastro                | A tela de cadastro é apresentada         | 🟢     |
| 3     | Informar o nome com múltiplos espaços entre palavras | O sistema aceita o nome informado | 🟢     |
| 4     | Informar o e-mail "pedro016@example.com"  | O e-mail é aceito pelo sistema           | 🟢     |
| 5     | Informar a senha "NomeTeste016@"          | A senha é aceita pelo sistema            | 🟢     |
| 6     | Selecionar o perfil "Participante"       | O perfil é selecionado                   | 🟢     |
| 7     | Submeter o cadastro                       | O sistema realiza o cadastro com sucesso | 🟢     |

### Pós-Condições

- O usuário é cadastrado no sistema.

### Resultado Obtido

O sistema permitiu o cadastro utilizando múltiplos espaços entre as palavras do nome.

### Observações

Comportamento identificado durante a execução do teste e considerado permitido pelo sistema.

### CT-AUTH-015 — Cadastrar usuário com nome contendo caracteres acentuados

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-AUTH-015                                                |
| **Título**              | Validar cadastro com nome contendo caracteres acentuados   |
| **Prioridade**          | 🟡 Média                                                   |
| **Rastreabilidade**     | RF01                                                       |
| **Cenário relacionado** | CTN-AUTH-015                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de cadastro. |

### Dados de Teste

| Campo      | Valor                    |
| ---------- | ------------------------ |
| **Nome**   | João Álvaro              |
| **E-mail** | joao015@example.com      |
| **Senha**  | NomeTeste015@            |
| **Perfil** | Participante             |

### Passos

| Passo | Ação                                             | Resultado Esperado                       | Status |
| ----- | ------------------------------------------------ | ---------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup                     | A aplicação é apresentada                | 🟢     |
| 2     | Acessar a tela de cadastro                       | A tela de cadastro é apresentada         | 🟢     |
| 3     | Informar o nome "João Álvaro"                 | O sistema aceita o nome informado        | 🟢     |
| 4     | Informar o e-mail "joao015@example.com"        | O e-mail é aceito pelo sistema           | 🟢     |
| 5     | Informar a senha "NomeTeste015@"              | A senha é aceita pelo sistema            | 🟢     |
| 6     | Selecionar o perfil "Participante"           | O perfil é selecionado                   | 🟢     |
| 7     | Submeter o cadastro                              | O sistema realiza o cadastro com sucesso | 🟢     |

### Pós-Condições

- O usuário é cadastrado no sistema.

### Resultado Obtido

O sistema permitiu o cadastro utilizando caracteres acentuados no nome.

### Observações

O sistema aceita nomes contendo caracteres acentuados.

---

### CT-AUTH-016 — Cadastrar usuário com nome contendo apenas 1 caractere

| Campo                   | Descrição                                                                 |
| ----------------------- | ------------------------------------------------------------------------- |
| **ID**                  | CT-AUTH-016                                                               |
| **Título**              | Validar comportamento do sistema ao cadastrar nome com apenas 1 caractere |
| **Prioridade**          | 🔴 Alta                                                                   |
| **Rastreabilidade**     | RF01                                                                      |
| **Cenário relacionado** | CTN-AUTH-016                                                              |
| **Status**              | 🔴 Reprovado                                                              |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de cadastro.                |

### Dados de Teste

| Campo      | Valor                    |
| ---------- | ------------------------ |
| **Nome**   | A                        |
| **E-mail** | caractere016@example.com |
| **Senha**  | NomeTeste016@            |
| **Perfil** | Participante             |

### Passos

| Passo | Ação                                             | Resultado Esperado                           | Status |
| ----- | ------------------------------------------------ | -------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup                     | A aplicação é apresentada                    | 🟢     |
| 2     | Acessar a tela de cadastro                       | A tela de cadastro é apresentada             | 🟢     |
| 3     | Informar o nome "A"                          | O sistema deve impedir nomes com 1 caractere | 🔴     |
| 4     | Informar o e-mail "caractere016@example.com" | O e-mail é aceito pelo sistema               | 🟢     |
| 5     | Informar a senha "NomeTeste016@"              | A senha é aceita pelo sistema                | 🟢     |
| 6     | Selecionar o perfil "Participante"           | O perfil é selecionado                       | 🟢     |
| 7     | Submeter o cadastro                              | O sistema deve impedir o cadastro            | 🔴     |

### Pós-Condições

- O usuário foi cadastrado mesmo utilizando apenas 1 caractere no nome.

### Resultado Obtido

O sistema permitiu o cadastro de um usuário cujo nome possui apenas um caractere.

### Observações

Comportamento identificado como possível defeito.

---

### CT-AUTH-017 — Cadastrar usuário com nome contendo mais de 200 caracteres

| Campo                   | Descrição                                                                  |
| ----------------------- | -------------------------------------------------------------------------- |
| **ID**                  | CT-AUTH-017                                                                |
| **Título**              | Validar comportamento do sistema ao cadastrar nome com mais de 200 caracteres |
| **Prioridade**          | 🔴 Alta                                                                    |
| **Rastreabilidade**     | RF01                                                                       |
| **Cenário relacionado** | CTN-AUTH-017                                                               |
| **Status**              | 🔴 Reprovado                                                               |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de cadastro.                 |

### Dados de Teste

| Campo      | Valor                                                      |
| ---------- | ---------------------------------------------------------- |
| **Nome**   | Nome com mais de 200 caracteres (texto longo utilizado no teste) |
| **E-mail** | longo017@example.com                                       |
| **Senha**  | NomeTeste017@                                              |
| **Perfil** | Participante                                               |

### Passos

| Passo | Ação                                             | Resultado Esperado                                      | Status |
| ----- | ------------------------------------------------ | ------------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup                     | A aplicação é apresentada                               | 🟢     |
| 2     | Acessar a tela de cadastro                       | A tela de cadastro é apresentada                        | 🟢     |
| 3     | Informar um nome com mais de 200 caracteres      | O sistema deve limitar ou rejeitar a entrada            | 🔴     |
| 4     | Informar o e-mail "longo017@example.com"     | O e-mail é aceito pelo sistema                          | 🟢     |
| 5     | Informar a senha "NomeTeste017@"              | A senha é aceita pelo sistema                           | 🟢     |
| 6     | Selecionar o perfil "Participante"           | O perfil é selecionado                                  | 🟢     |
| 7     | Submeter o cadastro                              | O sistema deve impedir o cadastro                       | 🔴     |

### Pós-Condições

- O usuário foi cadastrado utilizando um nome com mais de 200 caracteres.

### Resultado Obtido

O sistema permitiu o cadastro de um usuário com nome contendo mais de 200 caracteres.

### Observações

Comportamento identificado como possível defeito.

# 📧 Validação do campo E-mail

---

### CT-AUTH-018 — Cadastrar usuário utilizando e-mail em formato válido

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-AUTH-018                                                |
| **Título**              | Validar cadastro utilizando e-mail em formato válido       |
| **Prioridade**          | 🟡 Média                                                   |
| **Rastreabilidade**     | RF01                                                       |
| **Cenário relacionado** | CTN-AUTH-018                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de cadastro. |

### Dados de Teste

| Campo      | Valor                 |
| ---------- | --------------------- |
| **Nome**   | Rafael Mendes         |
| **E-mail** | rafael017@example.com |
| **Senha**  | EmailTeste017@        |
| **Perfil** | Participante          |

### Passos

| Passo | Ação                                      | Resultado Esperado                       | Status |
| ----- | ----------------------------------------- | ---------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup              | A aplicação é apresentada                | 🟢     |
| 2     | Acessar a tela de cadastro                | A tela de cadastro é apresentada         | 🟢     |
| 3     | Informar o nome "Rafael Mendes"           | O sistema aceita o nome informado        | 🟢     |
| 4     | Informar o e-mail "rafael017@example.com" | O sistema aceita o e-mail informado      | 🟢     |
| 5     | Informar a senha "EmailTeste017@"         | O sistema aceita a senha informada       | 🟢     |
| 6     | Selecionar o perfil "Participante"        | O perfil é selecionado                   | 🟢     |
| 7     | Submeter o cadastro                       | O sistema realiza o cadastro com sucesso | 🟢     |

### Pós-Condições

- O usuário é cadastrado no sistema.
- O e-mail utilizado fica associado ao usuário cadastrado.

### Resultado Obtido

Cadastro realizado com sucesso utilizando um e-mail em formato válido.

### Observações

O sistema aceitou corretamente o formato do e-mail e realizou o cadastro.

---

### CT-AUTH-019 — Cadastrar usuário utilizando e-mail sem o caractere @

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-AUTH-019                                                |
| **Título**              | Validar cadastro com e-mail sem o caractere @              |
| **Prioridade**          | 🔴 Alta                                                    |
| **Rastreabilidade**     | RF01                                                       |
| **Cenário relacionado** | CTN-AUTH-019                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de cadastro. |

### Dados de Teste

| Campo      | Valor                 |
| ---------- | --------------------- |
| **Nome**   | Beatriz Lima          |
| **E-mail** | beatriz018example.com |
| **Senha**  | EmailTeste018#        |
| **Perfil** | Participante          |

### Passos

| Passo | Ação                                      | Resultado Esperado                                  | Status |
| ----- | ----------------------------------------- | --------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup              | A aplicação é apresentada                           | 🟢     |
| 2     | Acessar a tela de cadastro                | A tela de cadastro é apresentada                    | 🟢     |
| 3     | Informar o nome "Beatriz Lima"            | O sistema aceita o nome informado                   | 🟢     |
| 4     | Informar o e-mail "beatriz018example.com" | O sistema deve rejeitar o formato do e-mail         | 🟢     |
| 5     | Informar a senha "EmailTeste018#"         | A senha é aceita pelo sistema                       | 🟢     |
| 6     | Selecionar o perfil "Participante"        | O perfil é selecionado                              | 🟢     |
| 7     | Submeter o cadastro                       | O sistema impede o cadastro devido ao e-mail inválido | 🟢     |

### Pós-Condições

- O usuário não é cadastrado.
- Nenhum novo registro é criado.

### Resultado Obtido

O sistema rejeitou o cadastro devido à ausência do caractere `@` no e-mail.

### Observações

O sistema realiza corretamente a validação do formato do e-mail.

---

### CT-AUTH-020 — Cadastrar usuário utilizando e-mail sem domínio

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-AUTH-020                                                |
| **Título**              | Validar cadastro com e-mail sem domínio                    |
| **Prioridade**          | 🔴 Alta                                                    |
| **Rastreabilidade**     | RF01                                                       |
| **Cenário relacionado** | CTN-AUTH-020                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de cadastro. |

### Dados de Teste

| Campo      | Valor          |
| ---------- | -------------- |
| **Nome**   | Gabriel Santos |
| **E-mail** | gabriel019@    |
| **Senha**  | EmailTeste019$ |
| **Perfil** | Organizador    |

### Passos

| Passo | Ação                              | Resultado Esperado                                      | Status |
| ----- | --------------------------------- | ------------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup      | A aplicação é apresentada                               | 🟢     |
| 2     | Acessar a tela de cadastro        | A tela de cadastro é apresentada                        | 🟢     |
| 3     | Informar o nome "Gabriel Santos" | O sistema aceita o nome informado                       | 🟢     |
| 4     | Informar o e-mail "gabriel019@"   | O sistema deve rejeitar o e-mail sem domínio            | 🟢     |
| 5     | Informar a senha "EmailTeste019$" | A senha é aceita pelo sistema                           | 🟢     |
| 6     | Selecionar o perfil "Organizador" | O perfil é selecionado                                  | 🟢     |
| 7     | Submeter o cadastro               | O sistema impede o cadastro devido ao e-mail inválido   | 🟢     |

### Pós-Condições

- O usuário não é cadastrado.
- Nenhum novo registro é criado.

### Resultado Obtido

O sistema rejeitou o cadastro devido à ausência do domínio no e-mail.

### Observações

O sistema valida corretamente a existência de um domínio após o caractere `@`.

---

### CT-AUTH-021 — Cadastrar usuário utilizando e-mail contendo espaços

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-AUTH-021                                                |
| **Título**              | Validar cadastro com e-mail contendo espaços               |
| **Prioridade**          | 🔴 Alta                                                    |
| **Rastreabilidade**     | RF01                                                       |
| **Cenário relacionado** | CTN-AUTH-021                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de cadastro. |

### Dados de Teste

| Campo      | Valor                  |
| ---------- | ---------------------- |
| **Nome**   | Camila Rodrigues       |
| **E-mail** | camila 020@example.com |
| **Senha**  | EmailTeste020@         |
| **Perfil** | Participante           |

### Passos

| Passo | Ação                                       | Resultado Esperado                                      | Status |
| ----- | ------------------------------------------ | ------------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup               | A aplicação é apresentada                               | 🟢     |
| 2     | Acessar a tela de cadastro                 | A tela de cadastro é apresentada                        | 🟢     |
| 3     | Informar o nome "Camila Rodrigues"         | O sistema aceita o nome informado                       | 🟢     |
| 4     | Informar o e-mail "camila 020@example.com" | O sistema rejeita o e-mail contendo espaços             | 🟢     |
| 5     | Informar a senha "EmailTeste020@"           | A senha é aceita pelo sistema                           | 🟢     |
| 6     | Selecionar o perfil "Participante"          | O perfil é selecionado                                  | 🟢     |
| 7     | Submeter o cadastro                        | O sistema impede o cadastro devido ao e-mail inválido   | 🟢     |

### Pós-Condições

- O usuário não é cadastrado.
- Nenhum novo registro é criado.

### Resultado Obtido

O sistema rejeitou o cadastro devido à presença de espaços no e-mail.

### Observações

O sistema realiza corretamente a validação de espaços no endereço de e-mail.

---

### CT-AUTH-022 — Cadastrar usuário utilizando e-mail contendo caracteres acentuados

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-AUTH-022                                                |
| **Título**              | Validar cadastro com e-mail contendo caracteres acentuados |
| **Prioridade**          | 🟡 Média                                                   |
| **Rastreabilidade**     | RF01                                                       |
| **Cenário relacionado** | CTN-AUTH-022                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de cadastro. |

### Dados de Teste

| Campo      | Valor                 |
| ---------- | --------------------- |
| **Nome**   | Juliana Alves         |
| **E-mail** | júlia021@example.com  |
| **Senha**  | EmailTeste021#        |
| **Perfil** | Participante          |

### Passos

| Passo | Ação                                     | Resultado Esperado                                  | Status |
| ----- | ---------------------------------------- | --------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup             | A aplicação é apresentada                           | 🟢     |
| 2     | Acessar a tela de cadastro               | A tela de cadastro é apresentada                    | 🟢     |
| 3     | Informar o nome "Juliana Alves"          | O sistema aceita o nome informado                   | 🟢     |
| 4     | Informar o e-mail "júlia021@example.com" | O sistema deve rejeitar o e-mail com acento         | 🟢     |
| 5     | Informar a senha "EmailTeste021#"         | A senha é aceita pelo sistema                       | 🟢     |
| 6     | Selecionar o perfil "Participante"        | O perfil é selecionado                              | 🟢     |
| 7     | Submeter o cadastro                       | O sistema impede o cadastro devido ao e-mail inválido | 🟢     |

### Pós-Condições

- O usuário não é cadastrado.
- Nenhum novo registro é criado.

### Resultado Obtido

O sistema não permitiu o cadastro utilizando caracteres acentuados no e-mail.

### Observações

O comportamento está de acordo com a validação esperada para o formato do e-mail.

---

### CT-AUTH-023 — Cadastrar usuário com caracteres especiais antes do @ no e-mail

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-AUTH-023                                                |
| **Título**              | Validar cadastro com caracteres especiais antes do @       |
| **Prioridade**          | 🔴 Alta                                                    |
| **Rastreabilidade**     | RF01                                                       |
| **Cenário relacionado** | CTN-AUTH-023                                               |
| **Status**              | 🔴 Reprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de cadastro. |

### Dados de Teste

| Campo      | Valor            |
| ---------- | ---------------- |
| **Nome**   | André Carvalho   |
| **E-mail** | ###@gmail.com    |
| **Senha**  | EmailTeste023$   |
| **Perfil** | Participante     |

### Passos

| Passo | Ação                               | Resultado Esperado                                  | Status |
| ----- | ---------------------------------- | --------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup       | A aplicação é apresentada                           | 🟢     |
| 2     | Acessar a tela de cadastro         | A tela de cadastro é apresentada                    | 🟢     |
| 3     | Informar o nome "André Carvalho"  | O sistema aceita o nome informado                   | 🟢     |
| 4     | Informar o e-mail "###@gmail.com" | O sistema deve rejeitar o formato inválido         | 🔴     |
| 5     | Informar a senha "EmailTeste023$"  | A senha é aceita pelo sistema                       | 🟢     |
| 6     | Selecionar o perfil "Participante" | O perfil é selecionado                              | 🟢     |
| 7     | Submeter o cadastro                | O sistema deve impedir o cadastro                   | 🔴     |

### Pós-Condições

- O usuário foi cadastrado utilizando um e-mail com formato inválido.

### Resultado Obtido

O sistema permitiu o cadastro utilizando o e-mail `###@gmail.com`.

### Observações

Comportamento identificado como possível defeito, pois o sistema permitiu caracteres especiais no trecho anterior ao `@` sem realizar a validação esperada.

---

### CT-AUTH-024 — Cadastrar usuário com espaço no início do e-mail

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-AUTH-024                                                |
| **Título**              | Validar cadastro com espaço no início do e-mail            |
| **Prioridade**          | 🔴 Alta                                                    |
| **Rastreabilidade**     | RF01                                                       |
| **Cenário relacionado** | CTN-AUTH-024                                               |
| **Status**              | 🔴 Reprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de cadastro. |

### Dados de Teste

| Campo      | Valor                    |
| ---------- | ------------------------ |
| **Nome**   | Thiago Oliveira          |
| **E-mail** | ` thiago024@example.com` |
| **Senha**  | EmailTeste024!           |
| **Perfil** | Organizador              |

### Passos

| Passo | Ação                                 | Resultado Esperado                                      | Status |
| ----- | ------------------------------------ | ------------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup         | A aplicação é apresentada                               | 🟢     |
| 2     | Acessar a tela de cadastro           | A tela de cadastro é apresentada                        | 🟢     |
| 3     | Informar o nome "Thiago Oliveira"    | O sistema aceita o nome informado                       | 🟢     |
| 4     | Informar o e-mail com espaço inicial | O sistema deve rejeitar ou remover o espaço inicial    | 🔴     |
| 5     | Informar a senha "EmailTeste024!"     | A senha é aceita pelo sistema                           | 🟢     |
| 6     | Selecionar o perfil "Organizador"    | O perfil é selecionado                                  | 🟢     |
| 7     | Submeter o cadastro                  | O sistema deve impedir o cadastro ou normalizar o e-mail | 🔴     |

### Pós-Condições

- O usuário foi cadastrado com espaço no início do e-mail.

### Resultado Obtido

O sistema permitiu o cadastro utilizando um e-mail com espaço no início.

### Observações

Comportamento identificado como possível defeito, pois o sistema permitiu o cadastro de um endereço de e-mail contendo espaço no início.

### CT-AUTH-025 — Cadastrar usuário utilizando e-mail com mais de 200 caracteres

| Campo                   | Descrição                                                                 |
| ----------------------- | ------------------------------------------------------------------------- |
| **ID**                  | CT-AUTH-025                                                               |
| **Título**              | Validar comportamento do sistema ao cadastrar usuário utilizando e-mail com mais de 200 caracteres |
| **Prioridade**          | 🔴 Alta                                                                   |
| **Rastreabilidade**     | RF01                                                                      |
| **Cenário relacionado** | CTN-AUTH-025                                                              |
| **Status**              | 🔴 Reprovado                                                              |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de cadastro.                |

### Dados de Teste

| Campo      | Valor                                                                 |
| ---------- | --------------------------------------------------------------------- |
| **Nome**   | Lucas Almeida                                                         |
| **E-mail** | e-mail com mais de 200 caracteres (texto longo utilizado no teste)    |
| **Senha**  | NomeTeste025@                                                         |
| **Perfil** | Participante                                                          |

### Passos

| Passo | Ação                                                     | Resultado Esperado                                      | Status |
| ----- | -------------------------------------------------------- | ------------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup                             | A aplicação é apresentada                               | 🟢     |
| 2     | Acessar a tela de cadastro                               | A tela de cadastro é apresentada                        | 🟢     |
| 3     | Informar o nome "Lucas Almeida"                      | O sistema aceita o nome informado                       | 🟢     |
| 4     | Informar um e-mail com mais de 200 caracteres            | O sistema deve limitar ou rejeitar o e-mail informado   | 🔴     |
| 5     | Informar a senha "NomeTeste025@"                    | A senha é aceita pelo sistema                           | 🟢     |
| 6     | Selecionar o perfil "Participante"                   | O perfil é selecionado                                  | 🟢     |
| 7     | Submeter o cadastro                                      | O sistema deve impedir o cadastro                       | 🔴     |

### Pós-Condições

- O usuário foi cadastrado utilizando um e-mail com mais de 200 caracteres.

### Resultado Obtido

O sistema permitiu o cadastro de um usuário utilizando um e-mail com mais de 200 caracteres.

### Observações

Comportamento identificado como possível defeito.

### CT-AUTH-026 — Cadastrar usuário utilizando e-mail já cadastrado

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-AUTH-026                                                |
| **Título**              | Validar unicidade do e-mail no cadastro                    |
| **Prioridade**          | 🔴 Alta                                                    |
| **Rastreabilidade**     | RN01                                                       |
| **Cenário relacionado** | CTN-AUTH-026                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>O e-mail utilizado já deve estar cadastrado. |

### Dados de Teste

| Campo      | Valor                 |
| ---------- | --------------------- |
| **Nome**   | Lucas Martins         |
| **E-mail** | rafael017@example.com |
| **Senha**  | EmailTeste022@        |
| **Perfil** | Participante          |

### Passos

| Passo | Ação                                      | Resultado Esperado                                     | Status |
| ----- | ----------------------------------------- | ------------------------------------------------------ | ------ |
| 1     | Acessar a aplicação ArenaCup              | A aplicação é apresentada                              | 🟢     |
| 2     | Acessar a tela de cadastro                | A tela de cadastro é apresentada                       | 🟢     |
| 3     | Informar o nome "Lucas Martins"           | O sistema aceita o nome informado                      | 🟢     |
| 4     | Informar o e-mail "rafael017@example.com" | O sistema identifica que o e-mail já está cadastrado   | 🟢     |
| 5     | Informar a senha "EmailTeste022@"         | A senha é aceita pelo sistema                          | 🟢     |
| 6     | Selecionar o perfil "Participante"        | O perfil é selecionado                                 | 🟢     |
| 7     | Submeter o cadastro                       | O sistema impede o cadastro devido à duplicidade       | 🟢     |

### Pós-Condições

- O usuário previamente cadastrado permanece no sistema.
- Nenhum novo usuário é criado com o mesmo e-mail.

### Resultado Obtido

O sistema impediu o cadastro utilizando um e-mail já cadastrado.

### Observações

O sistema respeita a RN01, impedindo a duplicidade de e-mails.

---

# 🔑 Validação do campo Senha

### CT-AUTH-027 — Cadastrar usuário com senha contendo 5 caracteres, abaixo do mínimo permitido

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-AUTH-027                                                |
| **Título**              | Validar senha com quantidade de caracteres abaixo do mínimo |
| **Prioridade**          | 🔴 Alta                                                    |
| **Rastreabilidade**     | RN02                                                       |
| **Cenário relacionado** | CTN-AUTH-027                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de cadastro. |

### Dados de Teste

| Campo      | Valor                    |
| ---------- | ------------------------ |
| **Nome**   | Rafael Lima               |
| **E-mail** | rafael025@example.com     |
| **Senha**  | Teste                     |
| **Perfil** | Participante              |

### Passos

| Passo | Ação                                      | Resultado Esperado                                      | Status |
| ----- | ----------------------------------------- | ------------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup              | A aplicação é apresentada                              | 🟢     |
| 2     | Acessar a tela de cadastro                | A tela de cadastro é apresentada                       | 🟢     |
| 3     | Informar o nome "Rafael Lima"             | O sistema aceita o nome informado                       | 🟢     |
| 4     | Informar o e-mail "rafael025@example.com" | O e-mail é aceito pelo sistema                          | 🟢     |
| 5     | Informar a senha "Teste"                  | O sistema deve rejeitar a senha por possuir 5 caracteres | 🟢     |
| 6     | Selecionar o perfil "Participante"       | O perfil é selecionado                                  | 🟢     |
| 7     | Submeter o cadastro                       | O sistema impede o cadastro devido ao tamanho da senha  | 🟢     |

### Pós-Condições

- O usuário não é cadastrado.
- Nenhum novo registro deve ser criado no sistema.

### Resultado Obtido

O sistema impediu o cadastro utilizando uma senha com 5 caracteres.

### Observações

Comportamento de validação considerado adequado. A senha possui quantidade de caracteres inferior ao mínimo estabelecido pela RN02.

---

### CT-AUTH-028 — Cadastrar usuário com senha contendo exatamente 6 caracteres

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-AUTH-028                                                |
| **Título**              | Validar senha com quantidade mínima de caracteres permitida |
| **Prioridade**          | 🔴 Alta                                                    |
| **Rastreabilidade**     | RN02                                                       |
| **Cenário relacionado** | CTN-AUTH-028                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de cadastro. |

### Dados de Teste

| Campo      | Valor                |
| ---------- | -------------------- |
| **Nome**   | Beatriz Santos       |
| **E-mail** | beatriz026@example.com |
| **Senha**  | Teste1               |
| **Perfil** | Organizador          |

### Passos

| Passo | Ação                                         | Resultado Esperado                         | Status |
| ----- | -------------------------------------------- | ------------------------------------------ | ------ |
| 1     | Acessar a aplicação ArenaCup                 | A aplicação é apresentada                 | 🟢     |
| 2     | Acessar a tela de cadastro                   | A tela de cadastro é apresentada          | 🟢     |
| 3     | Informar o nome "Beatriz Santos"             | O sistema aceita o nome informado          | 🟢     |
| 4     | Informar o e-mail "beatriz026@example.com"   | O e-mail é aceito pelo sistema             | 🟢     |
| 5     | Informar a senha "Teste1"                    | O sistema aceita a senha com 6 caracteres | 🟢     |
| 6     | Selecionar o perfil "Organizador"            | O perfil é selecionado                    | 🟢     |
| 7     | Submeter o cadastro                          | O sistema realiza o cadastro com sucesso  | 🟢     |

### Pós-Condições

- O usuário é cadastrado no sistema.
- A senha cadastrada possui exatamente 6 caracteres.

### Resultado Obtido

O sistema permitiu o cadastro utilizando uma senha com exatamente 6 caracteres.

### Observações

Comportamento de validação considerado adequado. A senha atende exatamente ao limite mínimo estabelecido pela RN02.

---

### CT-AUTH-029 — Cadastrar usuário com senha contendo 7 caracteres

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-AUTH-029                                                |
| **Título**              | Validar senha com quantidade de caracteres acima do mínimo |
| **Prioridade**          | 🟡 Média                                                   |
| **Rastreabilidade**     | RN02                                                       |
| **Cenário relacionado** | CTN-AUTH-029                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de cadastro. |

### Dados de Teste

| Campo      | Valor                  |
| ---------- | ---------------------- |
| **Nome**   | Gabriel Oliveira       |
| **E-mail** | gabriel027@example.com |
| **Senha**  | Teste12                |
| **Perfil** | Participante           |

### Passos

| Passo | Ação                                         | Resultado Esperado                         | Status |
| ----- | -------------------------------------------- | ------------------------------------------ | ------ |
| 1     | Acessar a aplicação ArenaCup                 | A aplicação é apresentada                 | 🟢     |
| 2     | Acessar a tela de cadastro                   | A tela de cadastro é apresentada          | 🟢     |
| 3     | Informar o nome "Gabriel Oliveira"           | O sistema aceita o nome informado          | 🟢     |
| 4     | Informar o e-mail "gabriel027@example.com"   | O e-mail é aceito pelo sistema             | 🟢     |
| 5     | Informar a senha "Teste12"                   | O sistema aceita a senha com 7 caracteres | 🟢     |
| 6     | Selecionar o perfil "Participante"          | O perfil é selecionado                    | 🟢     |
| 7     | Submeter o cadastro                          | O sistema realiza o cadastro com sucesso  | 🟢     |

### Pós-Condições

- O usuário é cadastrado no sistema.
- A senha cadastrada possui 7 caracteres.

### Resultado Obtido

O sistema permitiu o cadastro utilizando uma senha com 7 caracteres.

### Observações

Comportamento de validação considerado adequado. A senha possui quantidade de caracteres superior ao mínimo estabelecido pela RN02.

---
### CT-AUTH-030 — Cadastrar usuário utilizando senha com mais de 200 caracteres

| Campo                   | Descrição                                                                 |
| ----------------------- | ------------------------------------------------------------------------- |
| **ID**                  | CT-AUTH-030                                                               |
| **Título**              | Validar comportamento do sistema ao cadastrar usuário utilizando senha com mais de 200 caracteres |
| **Prioridade**          | 🔴 Alta                                                                   |
| **Rastreabilidade**     | RN02                                                                      |
| **Cenário relacionado** | CTN-AUTH-030                                                              |
| **Status**              | 🔴 Reprovado                                                              |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de cadastro.                |

### Dados de Teste

| Campo      | Valor                                                                 |
| ---------- | --------------------------------------------------------------------- |
| **Nome**   | Carlos Henrique                                                       |
| **E-mail** | carlos030@example.com                                                 |
| **Senha**  | Senha com mais de 200 caracteres (texto longo utilizado no teste)     |
| **Perfil** | Participante                                                          |

### Passos

| Passo | Ação                                                     | Resultado Esperado                                      | Status |
| ----- | -------------------------------------------------------- | ------------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup                             | A aplicação é apresentada                               | 🟢     |
| 2     | Acessar a tela de cadastro                               | A tela de cadastro é apresentada                        | 🟢     |
| 3     | Informar o nome "Carlos Henrique"                   | O sistema aceita o nome informado                       | 🟢     |
| 4     | Informar o e-mail "carlos030@example.com"            | O e-mail é aceito pelo sistema                          | 🟢     |
| 5     | Informar uma senha com mais de 200 caracteres            | O sistema deve limitar ou rejeitar a senha informada    | 🔴     |
| 6     | Selecionar o perfil "Participante"                   | O perfil é selecionado                                  | 🟢     |
| 7     | Submeter o cadastro                                      | O sistema deve impedir o cadastro                       | 🔴     |

### Pós-Condições

- O usuário foi cadastrado utilizando uma senha com mais de 200 caracteres.

### Resultado Obtido

O sistema permitiu o cadastro de um usuário utilizando uma senha com mais de 200 caracteres.

### Observações

Comportamento identificado como possível defeito.

---

### CT-AUTH-031 — Cadastrar usuário com senha vazia

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-AUTH-031                                                |
| **Título**              | Validar cadastro de usuário com senha vazia                |
| **Prioridade**          | 🔴 Alta                                                    |
| **Rastreabilidade**     | RN02                                                       |
| **Cenário relacionado** | CTN-AUTH-031                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de cadastro. |

### Dados de Teste

| Campo      | Valor                    |
| ---------- | ------------------------ |
| **Nome**   | Mariana Oliveira         |
| **E-mail** | mariana031@example.com   |
| **Senha**  | (vazio)                  |
| **Perfil** | Participante             |

### Passos

| Passo | Ação                                             | Resultado Esperado                | Status |
| ----- | ------------------------------------------------ | --------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup                     | A aplicação é apresentada         | 🟢     |
| 2     | Acessar a tela de cadastro                       | A tela de cadastro é apresentada  | 🟢     |
| 3     | Informar o nome "Mariana Oliveira"          | O sistema aceita o nome informado | 🟢     |
| 4     | Informar o e-mail "mariana031@example.com" | O e-mail é aceito pelo sistema    | 🟢     |
| 5     | Deixar o campo Senha vazio                       | O sistema exige o preenchimento da senha | 🟢     |
| 6     | Selecionar o perfil "Participante"           | O perfil é selecionado            | 🟢     |
| 7     | Submeter o cadastro                              | O sistema impede o cadastro       | 🟢     |

### Pós-Condições

- O usuário não é cadastrado.

### Resultado Obtido

O sistema não permitiu o cadastro de usuário com o campo de senha vazio.

### Observações

Comportamento de validação considerado adequado.
---

### CT-AUTH-032 — Cadastrar usuário com senha contendo apenas espaços

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-AUTH-032                                                |
| **Título**              | Validar cadastro com senha contendo apenas espaços         |
| **Prioridade**          | 🔴 Alta                                                    |
| **Rastreabilidade**     | RN02                                                       |
| **Cenário relacionado** | CTN-AUTH-032                                               |
| **Status**              | 🔴 Reprovado                                               |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de cadastro. |

### Dados de Teste

| Campo      | Valor                    |
| ---------- | ------------------------ |
| **Nome**   | Camila Mendes            |
| **E-mail** | camila028@example.com    |
| **Senha**  | `      `                 |
| **Perfil** | Participante             |

### Passos

| Passo | Ação                                  | Resultado Esperado                                      | Status |
| ----- | ------------------------------------- | ------------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup          | A aplicação é apresentada                              | 🟢     |
| 2     | Acessar a tela de cadastro            | A tela de cadastro é apresentada                       | 🟢     |
| 3     | Informar o nome "Camila Mendes"       | O sistema aceita o nome informado                       | 🟢     |
| 4     | Informar o e-mail "camila028@example.com" | O e-mail é aceito pelo sistema                       | 🟢     |
| 5     | Informar uma senha contendo apenas espaços | O sistema deve rejeitar a senha                       | 🔴     |
| 6     | Selecionar o perfil "Participante"    | O perfil é selecionado                                  | 🟢     |
| 7     | Submeter o cadastro                   | O sistema deve impedir o cadastro                      | 🔴     |

### Pós-Condições

- O usuário foi cadastrado utilizando uma senha composta apenas por espaços.

### Resultado Obtido

O sistema permitiu o cadastro utilizando uma senha composta apenas por espaços.

### Observações

Comportamento identificado como possível defeito. Embora a senha atenda à quantidade mínima de caracteres, os caracteres utilizados são exclusivamente espaços.

---

### CT-AUTH-033 — Cadastrar usuário com senha contendo caracteres especiais

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-AUTH-033                                                |
| **Título**              | Validar cadastro com senha contendo caracteres especiais   |
| **Prioridade**          | 🟡 Média                                                   |
| **Rastreabilidade**     | RN02                                                       |
| **Cenário relacionado** | CTN-AUTH-033                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de cadastro. |

### Dados de Teste

| Campo      | Valor                    |
| ---------- | ------------------------ |
| **Nome**   | Lucas Almeida            |
| **E-mail** | lucas029@example.com     |
| **Senha**  | @#$%!&                   |
| **Perfil** | Participante             |

### Passos

| Passo | Ação                                  | Resultado Esperado                                    | Status |
| ----- | ------------------------------------- | ----------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup          | A aplicação é apresentada                            | 🟢     |
| 2     | Acessar a tela de cadastro            | A tela de cadastro é apresentada                     | 🟢     |
| 3     | Informar o nome "Lucas Almeida"       | O sistema aceita o nome informado                     | 🟢     |
| 4     | Informar o e-mail "lucas029@example.com" | O e-mail é aceito pelo sistema                    | 🟢     |
| 5     | Informar a senha "@#$%!&"             | O sistema aceita a senha com caracteres especiais    | 🟢     |
| 6     | Selecionar o perfil "Participante"    | O perfil é selecionado                                | 🟢     |
| 7     | Submeter o cadastro                   | O sistema realiza o cadastro com sucesso             | 🟢     |

### Pós-Condições

- O usuário é cadastrado no sistema.
- A senha cadastrada contém apenas caracteres especiais.

### Resultado Obtido

O sistema permitiu o cadastro utilizando uma senha composta apenas por caracteres especiais.

### Observações

Comportamento considerado adequado em relação à RN02, pois a regra estabelece apenas uma quantidade mínima de 6 caracteres e não restringe o uso de caracteres especiais.

---

### CT-AUTH-034 — Cadastrar usuário com senha contendo letras e números

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-AUTH-034                                                |
| **Título**              | Validar cadastro com senha contendo letras e números       |
| **Prioridade**          | 🟡 Média                                                   |
| **Rastreabilidade**     | RN02                                                       |
| **Cenário relacionado** | CTN-AUTH-034                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de cadastro. |

### Dados de Teste

| Campo      | Valor                    |
| ---------- | ------------------------ |
| **Nome**   | Mariana Costa            |
| **E-mail** | mariana030@example.com   |
| **Senha**  | Senha123                 |
| **Perfil** | Organizador              |

### Passos

| Passo | Ação                                  | Resultado Esperado                                    | Status |
| ----- | ------------------------------------- | ----------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup          | A aplicação é apresentada                            | 🟢     |
| 2     | Acessar a tela de cadastro            | A tela de cadastro é apresentada                     | 🟢     |
| 3     | Informar o nome "Mariana Costa"       | O sistema aceita o nome informado                     | 🟢     |
| 4     | Informar o e-mail "mariana030@example.com" | O e-mail é aceito pelo sistema                    | 🟢     |
| 5     | Informar a senha "Senha123"            | O sistema aceita a senha com letras e números        | 🟢     |
| 6     | Selecionar o perfil "Organizador"     | O perfil é selecionado                                | 🟢     |
| 7     | Submeter o cadastro                   | O sistema realiza o cadastro com sucesso             | 🟢     |

### Pós-Condições

- O usuário é cadastrado no sistema.
- A senha cadastrada contém letras e números.

### Resultado Obtido

O sistema permitiu o cadastro utilizando uma senha composta por letras e números.

### Observações

Comportamento considerado adequado em relação à RN02.

---

### CT-AUTH-035 — Cadastrar usuário com senha contendo espaços

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-AUTH-035                                                |
| **Título**              | Validar cadastro com senha contendo espaços                |
| **Prioridade**          | 🔴 Alta                                                    |
| **Rastreabilidade**     | RN02                                                       |
| **Cenário relacionado** | CTN-AUTH-035                                               |
| **Status**              | 🔴 Reprovado                                               |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de cadastro. |

### Dados de Teste

| Campo      | Valor                    |
| ---------- | ------------------------ |
| **Nome**   | Thiago Martins           |
| **E-mail** | thiago031@example.com    |
| **Senha**  | `Senha 123`              |
| **Perfil** | Participante             |

### Passos

| Passo | Ação                                  | Resultado Esperado                                      | Status |
| ----- | ------------------------------------- | ------------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup          | A aplicação é apresentada                              | 🟢     |
| 2     | Acessar a tela de cadastro            | A tela de cadastro é apresentada                       | 🟢     |
| 3     | Informar o nome "Thiago Martins"      | O sistema aceita o nome informado                       | 🟢     |
| 4     | Informar o e-mail "thiago031@example.com" | O e-mail é aceito pelo sistema                       | 🟢     |
| 5     | Informar a senha "Senha 123"          | O sistema deve rejeitar espaços na senha               | 🔴     |
| 6     | Selecionar o perfil "Participante"    | O perfil é selecionado                                  | 🟢     |
| 7     | Submeter o cadastro                   | O sistema deve impedir o cadastro                       | 🔴     |

### Pós-Condições

- O usuário foi cadastrado utilizando uma senha contendo espaço.

### Resultado Obtido

O sistema permitiu o cadastro utilizando uma senha contendo espaço.

### Observações

Comportamento identificado como possível defeito. O espaço foi aceito como parte da senha. A regra RN02 define apenas o mínimo de 6 caracteres, portanto o comportamento deve ser registrado como possível defeito/observação de validação, e não como violação direta da RN02.

---

# 🔑 Login

## CT-AUTH-036 — Realizar login utilizando e-mail e senha válidos

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-AUTH-036                                                |
| **Título**              | Realizar login utilizando e-mail e senha válidos           |
| **Prioridade**          | 🔴 Alta                                                    |
| **Rastreabilidade**     | RF02                                                       |
| **Cenário relacionado** | CTN-AUTH-036                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário previamente cadastrado.<br>Acesso à tela de login. |

### Dados de Teste

| Campo      | Valor                  |
| ---------- | ---------------------- |
| **E-mail** | usuario033@example.com |
| **Senha**  | ArenaLogin033!         |

### Passos

| Passo | Ação                                       | Resultado Esperado                          | Status |
| ----- | ------------------------------------------ | ------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup               | A aplicação é apresentada                   | 🟢     |
| 2     | Acessar a tela de login                    | A tela de login é apresentada               | 🟢     |
| 3     | Informar o e-mail "usuario033@example.com" | O e-mail é aceito pelo sistema              | 🟢     |
| 4     | Informar a senha "ArenaLogin033!"          | A senha é aceita pelo sistema               | 🟢     |
| 5     | Submeter o login                           | O sistema autentica o usuário com sucesso   | 🟢     |
| 6     | Verificar o acesso após a autenticação     | O usuário acessa a área autenticada         | 🟢     |

### Pós-Condições

- O usuário está autenticado no sistema.
- A sessão do usuário é iniciada.

### Resultado Obtido

Login realizado com sucesso.

### Observações

O comportamento apresentado está de acordo com o resultado esperado.

---

## CT-AUTH-037 — Realizar login sem informar o e-mail

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-AUTH-037                                                |
| **Título**              | Validar obrigatoriedade do campo E-mail no login           |
| **Prioridade**          | 🔴 Alta                                                    |
| **Rastreabilidade**     | RF02                                                       |
| **Cenário relacionado** | CTN-AUTH-037                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de login. |

### Dados de Teste

| Campo      | Valor          |
| ---------- | -------------- |
| **E-mail** | *(vazio)*      |
| **Senha**  | ArenaLogin034! |

### Passos

| Passo | Ação                              | Resultado Esperado                                   | Status |
| ----- | --------------------------------- | ---------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup      | A aplicação é apresentada                            | 🟢     |
| 2     | Acessar a tela de login           | A tela de login é apresentada                        | 🟢     |
| 3     | Deixar o campo E-mail vazio       | O campo permanece sem preenchimento                  | 🟢     |
| 4     | Informar a senha "ArenaLogin034!" | A senha é aceita pelo sistema                         | 🟢     |
| 5     | Submeter o login                  | O sistema impede o login devido à ausência do E-mail | 🟢     |

### Pós-Condições

- O usuário não é autenticado.
- Nenhuma sessão autenticada é criada.

### Resultado Obtido

O sistema impediu o login devido à ausência do e-mail.

### Observações

O comportamento apresentado está de acordo com o resultado esperado.

---

## CT-AUTH-038 — Realizar login sem informar a senha

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-AUTH-038                                                |
| **Título**              | Validar obrigatoriedade do campo Senha no login            |
| **Prioridade**          | 🔴 Alta                                                    |
| **Rastreabilidade**     | RF02                                                       |
| **Cenário relacionado** | CTN-AUTH-038                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário previamente cadastrado.<br>Acesso à tela de login. |

### Dados de Teste

| Campo      | Valor                  |
| ---------- | ---------------------- |
| **E-mail** | usuario035@example.com |
| **Senha**  | *(vazio)*              |

### Passos

| Passo | Ação                                      | Resultado Esperado                                   | Status |
| ----- | ----------------------------------------- | ---------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup              | A aplicação é apresentada                            | 🟢     |
| 2     | Acessar a tela de login                   | A tela de login é apresentada                        | 🟢     |
| 3     | Informar o e-mail "usuario035@example.com" | O e-mail é aceito pelo sistema                       | 🟢     |
| 4     | Deixar o campo Senha vazio                | O campo permanece sem preenchimento                  | 🟢     |
| 5     | Submeter o login                          | O sistema impede o login devido à ausência da Senha  | 🟢     |

### Pós-Condições

- O usuário não é autenticado.
- Nenhuma sessão autenticada é criada.

### Resultado Obtido

O sistema impediu o login devido à ausência da senha.

### Observações

O comportamento apresentado está de acordo com o resultado esperado.

---

## CT-AUTH-039 — Realizar login com e-mail e senha vazios

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-AUTH-039                                                |
| **Título**              | Validar login com todos os campos obrigatórios vazios      |
| **Prioridade**          | 🔴 Alta                                                    |
| **Rastreabilidade**     | RF02                                                       |
| **Cenário relacionado** | CTN-AUTH-039                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de login. |

### Dados de Teste

| Campo      | Valor     |
| ---------- | --------- |
| **E-mail** | *(vazio)* |
| **Senha**  | *(vazio)* |

### Passos

| Passo | Ação                         | Resultado Esperado                                      | Status |
| ----- | ---------------------------- | ------------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup | A aplicação é apresentada                               | 🟢     |
| 2     | Acessar a tela de login      | A tela de login é apresentada                           | 🟢     |
| 3     | Deixar o campo E-mail vazio  | O campo permanece sem preenchimento                     | 🟢     |
| 4     | Deixar o campo Senha vazio   | O campo permanece sem preenchimento                     | 🟢     |
| 5     | Submeter o login             | O sistema impede o login e valida os campos obrigatórios | 🟢     |

### Pós-Condições

- O usuário não é autenticado.
- Nenhuma sessão autenticada é criada.

### Resultado Obtido

O sistema impediu o login devido à ausência dos dados obrigatórios.

### Observações

O comportamento apresentado está de acordo com o resultado esperado.

---

# 🔐 Validação das Credenciais

## CT-AUTH-040 — Realizar login com e-mail válido e senha inválida

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-AUTH-040                                                |
| **Título**              | Validar login com e-mail válido e senha inválida            |
| **Prioridade**          | 🔴 Alta                                                    |
| **Rastreabilidade**     | RF02                                                       |
| **Cenário relacionado** | CTN-AUTH-040                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário previamente cadastrado.<br>Acesso à tela de login. |

### Dados de Teste

| Campo      | Valor                  |
| ---------- | ---------------------- |
| **E-mail** | usuario037@example.com |
| **Senha**  | SenhaInvalida037!      |

### Passos

| Passo | Ação                                      | Resultado Esperado                    | Status |
| ----- | ----------------------------------------- | ------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup              | A aplicação é apresentada             | 🟢     |
| 2     | Acessar a tela de login                   | A tela de login é apresentada         | 🟢     |
| 3     | Informar o e-mail "usuario037@example.com" | O e-mail é aceito pelo sistema        | 🟢     |
| 4     | Informar a senha "SenhaInvalida037!"      | A senha é aceita como entrada         | 🟢     |
| 5     | Submeter o login                          | O sistema rejeita a autenticação      | 🟢     |

### Pós-Condições

- O usuário não é autenticado.
- Nenhuma sessão autenticada é criada.

### Resultado Obtido

O sistema rejeitou o login devido à senha inválida.

### Observações

O comportamento apresentado está de acordo com o resultado esperado.

---

## CT-AUTH-041 — Realizar login com e-mail inexistente

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-AUTH-041                                                |
| **Título**              | Validar login utilizando e-mail inexistente                 |
| **Prioridade**          | 🔴 Alta                                                    |
| **Rastreabilidade**     | RF02                                                       |
| **Cenário relacionado** | CTN-AUTH-041                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de login. |

### Dados de Teste

| Campo      | Valor                     |
| ---------- | ------------------------- |
| **E-mail** | inexistente038@example.com |
| **Senha**  | ArenaLogin038!            |

### Passos

| Passo | Ação                                           | Resultado Esperado                    | Status |
| ----- | ---------------------------------------------- | ------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup                   | A aplicação é apresentada             | 🟢     |
| 2     | Acessar a tela de login                        | A tela de login é apresentada         | 🟢     |
| 3     | Informar o e-mail "inexistente038@example.com" | O e-mail é aceito como entrada        | 🟢     |
| 4     | Informar a senha "ArenaLogin038!"              | A senha é aceita como entrada         | 🟢     |
| 5     | Submeter o login                               | O sistema rejeita a autenticação      | 🟢     |

### Pós-Condições

- O usuário não é autenticado.
- Nenhuma sessão autenticada é criada.

### Resultado Obtido

O sistema rejeitou o login utilizando um e-mail inexistente.

### Observações

O comportamento apresentado está de acordo com o resultado esperado.

---

## CT-AUTH-042 — Realizar login com e-mail em formato inválido

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-AUTH-042                                                |
| **Título**              | Validar login utilizando e-mail em formato inválido        |
| **Prioridade**          | 🟡 Média                                                   |
| **Rastreabilidade**     | RF02                                                       |
| **Cenário relacionado** | CTN-AUTH-042                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de login. |

### Dados de Teste

| Campo      | Valor          |
| ---------- | -------------- |
| **E-mail** | usuario039.com |
| **Senha**  | ArenaLogin039! |

### Passos

| Passo | Ação                              | Resultado Esperado                        | Status |
| ----- | --------------------------------- | ----------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup      | A aplicação é apresentada                 | 🟢     |
| 2     | Acessar a tela de login           | A tela de login é apresentada             | 🟢     |
| 3     | Informar o e-mail "usuario039.com" | O sistema identifica o formato inválido   | 🟢     |
| 4     | Informar a senha "ArenaLogin039!" | A senha é aceita como entrada             | 🟢     |
| 5     | Submeter o login                  | O sistema impede ou rejeita a autenticação | 🟢     |

### Pós-Condições

- O usuário não é autenticado.
- Nenhuma sessão autenticada é criada.

### Resultado Obtido

O sistema rejeitou o login utilizando e-mail em formato inválido.

### Observações

O comportamento apresentado está de acordo com o resultado esperado.

---

# 🔤 Validação de Maiúsculas e Minúsculas

## CT-AUTH-043 — Realizar login utilizando e-mail com letras maiúsculas

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-AUTH-043                                                |
| **Título**              | Validar login utilizando e-mail com letras maiúsculas      |
| **Prioridade**          | 🟡 Média                                                   |
| **Rastreabilidade**     | RF02                                                       |
| **Cenário relacionado** | CTN-AUTH-043                                               |
| **Status**              | 🔴 Reprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário previamente cadastrado com e-mail em letras minúsculas.<br>Acesso à tela de login. |

### Dados de Teste

| Campo      | Valor                  |
| ---------- | ---------------------- |
| **E-mail cadastrado** | usuario041@example.com |
| **E-mail utilizado no login** | USUARIO041@EXAMPLE.COM |
| **Senha**  | ArenaLogin041!         |

### Passos

| Passo | Ação                                      | Resultado Esperado                                      | Status |
| ----- | ----------------------------------------- | ------------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup              | A aplicação é apresentada                               | 🟢     |
| 2     | Acessar a tela de login                   | A tela de login é apresentada                           | 🟢     |
| 3     | Informar o e-mail em letras maiúsculas    | O sistema deve reconhecer o e-mail cadastrado           | 🔴     |
| 4     | Informar a senha correta                  | A senha é aceita pelo sistema                           | 🟢     |
| 5     | Submeter o login                          | O sistema deve autenticar o usuário                     | 🔴     |

### Pós-Condições

- O usuário não é autenticado.

### Resultado Obtido

O sistema não permitiu o login quando o e-mail cadastrado em letras minúsculas foi informado totalmente em letras maiúsculas.

### Observações

O comportamento indica que o sistema diferencia letras maiúsculas e minúsculas no e-mail durante o login.

---

## CT-AUTH-044 — Realizar login utilizando e-mail com letras minúsculas

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-AUTH-044                                                |
| **Título**              | Validar login utilizando e-mail com letras minúsculas      |
| **Prioridade**          | 🟡 Média                                                   |
| **Rastreabilidade**     | RF02                                                       |
| **Cenário relacionado** | CTN-AUTH-044                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário previamente cadastrado com e-mail em letras minúsculas.<br>Acesso à tela de login. |

### Dados de Teste

| Campo      | Valor                  |
| ---------- | ---------------------- |
| **E-mail** | usuario042@example.com |
| **Senha**  | ArenaLogin042!         |

### Passos

| Passo | Ação                                      | Resultado Esperado                         | Status |
| ----- | ----------------------------------------- | ------------------------------------------ | ------ |
| 1     | Acessar a aplicação ArenaCup              | A aplicação é apresentada                  | 🟢     |
| 2     | Acessar a tela de login                   | A tela de login é apresentada              | 🟢     |
| 3     | Informar o e-mail em letras minúsculas    | O sistema aceita o e-mail informado        | 🟢     |
| 4     | Informar a senha correta                  | A senha é aceita pelo sistema              | 🟢     |
| 5     | Submeter o login                          | O sistema autentica o usuário com sucesso  | 🟢     |

### Pós-Condições

- O usuário está autenticado no sistema.

### Resultado Obtido

Login realizado com sucesso utilizando o e-mail em letras minúsculas.

### Observações

O comportamento apresentado está de acordo com o esperado.

---

## CT-AUTH-045 — Realizar login utilizando e-mail com letras maiúsculas e minúsculas

| Campo                   | Descrição                                                        |
| ----------------------- | ---------------------------------------------------------------- |
| **ID**                  | CT-AUTH-045                                                      |
| **Título**              | Validar login utilizando e-mail com combinação de maiúsculas e minúsculas |
| **Prioridade**          | 🟡 Média                                                         |
| **Rastreabilidade**     | RF02                                                             |
| **Cenário relacionado** | CTN-AUTH-045                                                     |
| **Status**              | 🔴 Reprovado                                                     |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário previamente cadastrado com e-mail em letras minúsculas.<br>Acesso à tela de login. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **E-mail cadastrado** | lucia.teste@example.com |
| **E-mail utilizado no login** | Lucia.teste@example.com |
| **Senha** | ArenaLogin043! |

### Passos

| Passo | Ação                                      | Resultado Esperado                                      | Status |
| ----- | ----------------------------------------- | ------------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup              | A aplicação é apresentada                               | 🟢     |
| 2     | Acessar a tela de login                   | A tela de login é apresentada                           | 🟢     |
| 3     | Informar o e-mail com alteração de maiúsculas/minúsculas | O sistema deve reconhecer o e-mail cadastrado | 🔴     |
| 4     | Informar a senha correta                  | A senha é aceita pelo sistema                           | 🟢     |
| 5     | Submeter o login                          | O sistema deve autenticar o usuário                     | 🔴     |

### Pós-Condições

- O usuário não é autenticado.

### Resultado Obtido

O sistema não permitiu o login quando houve alteração entre letras maiúsculas e minúsculas no e-mail cadastrado.

### Observações

O comportamento indica que o sistema diferencia letras maiúsculas e minúsculas no e-mail durante o processo de login.

---

## CT-AUTH-046 — Realizar login utilizando senha com diferença de maiúsculas e minúsculas

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-AUTH-046                                                |
| **Título**              | Validar diferenciação entre letras maiúsculas e minúsculas na senha |
| **Prioridade**          | 🔴 Alta                                                    |
| **Rastreabilidade**     | RF02                                                       |
| **Cenário relacionado** | CTN-AUTH-046                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário previamente cadastrado.<br>Acesso à tela de login. |

### Dados de Teste

| Campo      | Valor                  |
| ---------- | ---------------------- |
| **E-mail** | usuario044@example.com |
| **Senha cadastrada** | ArenaLogin044! |
| **Senha utilizada no login** | aRENALOGIN044! |

### Passos

| Passo | Ação                                      | Resultado Esperado                                      | Status |
| ----- | ----------------------------------------- | ------------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup              | A aplicação é apresentada                               | 🟢     |
| 2     | Acessar a tela de login                   | A tela de login é apresentada                           | 🟢     |
| 3     | Informar o e-mail "usuario044@example.com" | O e-mail é aceito pelo sistema                         | 🟢     |
| 4     | Informar a senha com capitalização diferente | A senha é aceita como entrada                          | 🟢     |
| 5     | Submeter o login                          | O sistema rejeita a autenticação                        | 🟢     |

### Pós-Condições

- O usuário não é autenticado.
- Nenhuma sessão autenticada é criada.

### Resultado Obtido

O sistema rejeitou a autenticação quando a senha foi informada com diferença entre letras maiúsculas e minúsculas.

### Observações

O comportamento confirma que a senha é validada de forma exata, diferenciando letras maiúsculas e minúsculas.

### CT-AUTH-047 — Realizar login utilizando e-mail com espaço no início

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-AUTH-047                                                |
| **Título**              | Validar comportamento do sistema ao realizar login utilizando e-mail com espaço no início |
| **Prioridade**          | 🟡 Média                                                   |
| **Rastreabilidade**     | RF02                                                       |
| **Cenário relacionado** | CTN-AUTH-047                                               |
| **Status**              | 🔴 Reprovado                                               |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário previamente cadastrado. |

### Dados de Teste

| Campo      | Valor                     |
| ---------- | ------------------------- |
| **E-mail** | ` usuario047@example.com` |
| **Senha**  | LoginTeste047@            |

### Passos

| Passo | Ação                                                  | Resultado Esperado                                      | Status |
| ----- | ----------------------------------------------------- | ------------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup                          | A aplicação é apresentada                               | 🟢     |
| 2     | Acessar a tela de login                               | A tela de login é apresentada                           | 🟢     |
| 3     | Informar o e-mail com espaço no início                | O sistema deve ignorar o espaço ou impedir o login      | 🔴     |
| 4     | Informar a senha "LoginTeste047@"                | A senha é aceita pelo sistema                           | 🟢     |
| 5     | Submeter o login                                      | O sistema deve tratar corretamente o e-mail informado   | 🔴     |

### Pós-Condições

- O login não foi tratado corretamente quando o e-mail possuía espaço no início.

### Resultado Obtido

O sistema não tratou corretamente o espaço no início do e-mail durante o login.

### Observações

Comportamento identificado como possível defeito.

---

### CT-AUTH-048 — Realizar login utilizando e-mail com espaço no final

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-AUTH-048                                                |
| **Título**              | Validar comportamento do sistema ao realizar login utilizando e-mail com espaço no final |
| **Prioridade**          | 🟡 Média                                                   |
| **Rastreabilidade**     | RF02                                                       |
| **Cenário relacionado** | CTN-AUTH-048                                               |
| **Status**              | 🔴 Reprovado                                               |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário previamente cadastrado. |

### Dados de Teste

| Campo      | Valor                     |
| ---------- | ------------------------- |
| **E-mail** | `usuario048@example.com ` |
| **Senha**  | LoginTeste048@            |

### Passos

| Passo | Ação                                                  | Resultado Esperado                                      | Status |
| ----- | ----------------------------------------------------- | ------------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup                          | A aplicação é apresentada                               | 🟢     |
| 2     | Acessar a tela de login                               | A tela de login é apresentada                           | 🟢     |
| 3     | Informar o e-mail com espaço no final                 | O sistema deve ignorar o espaço ou impedir o login      | 🔴     |
| 4     | Informar a senha "LoginTeste048@"                | A senha é aceita pelo sistema                           | 🟢     |
| 5     | Submeter o login                                      | O sistema deve tratar corretamente o e-mail informado   | 🔴     |

### Pós-Condições

- O login não foi tratado corretamente quando o e-mail possuía espaço no final.

### Resultado Obtido

O sistema não tratou corretamente o espaço no final do e-mail durante o login.

### Observações

Comportamento identificado como possível defeito.