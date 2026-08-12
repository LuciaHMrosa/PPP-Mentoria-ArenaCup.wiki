# 🧪 Casos de Teste

## 🏆 ArenaCup — Sistema Web de Gerenciamento de Torneios

### 📌 Informações do documento

| Informação | Detalhe |
|---|---|
| **Projeto** | ArenaCup |
| **Documento** | Casos de Teste |
| **Base** | ISO/IEC/IEEE 29119-3 |
| **Versão** | 1.0 |
| **Data** | 11/08/2026 |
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
| **Cenário relacionado** | CTN-AUTH-013                                               |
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
| **Cenário relacionado** | CTN-AUTH-014                                               |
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
| **Cenário relacionado** | CTN-AUTH-017                                               |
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
| **Cenário relacionado** | CTN-AUTH-017                                                               |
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
| **Cenário relacionado** | CTN-AUTH-018                                                                            |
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
| **Cenário relacionado** | CTN-AUTH-020                                                                    |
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
| **Cenário relacionado** | CTN-AUTH-019                                               |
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

### CT-AUTH-016 — Cadastrar usuário com múltiplos espaços entre palavras

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-AUTH-016                                                |
| **Título**              | Validar cadastro com múltiplos espaços entre palavras     |
| **Prioridade**          | 🟡 Média                                                   |
| **Rastreabilidade**     | RF01                                                       |
| **Cenário relacionado** | CTN-AUTH-021                                               |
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
