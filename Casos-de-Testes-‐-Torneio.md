# 🏆 Casos de Teste — Gerenciamento de Torneios

## 🏟️ ArenaCup — Criação e Validação de Torneios

### 📌 Informações do documento

| Informação      | Detalhe                   |
| --------------- | ------------------------- |
| **Projeto**     | ArenaCup                  |
| **Documento**   | Casos de Teste — Torneios |
| **Base**        | ISO/IEC/IEEE 29119-3      |
| **Versão**      | 1.0                       |
| **Data**        | 12/08/2026                |
| **Responsável** | Lúcia Helena de Melo Rosa |

---

## 📊 Legenda de Status

| Status                | Significado                                              |
| --------------------- | -------------------------------------------------------- |
| ⚪ **Não Executado**  | Caso de teste ainda não foi executado                    |
| 🔵 **Em Execução**   | Caso de teste está sendo executado                       |
| 🟢 **Aprovado**      | Resultado obtido está de acordo com o esperado           |
| 🔴 **Reprovado**     | Resultado obtido é diferente do resultado esperado       |
| 🟡 **Bloqueado**      | Execução não pode ser concluída devido a impedimento     |

---

# 🏆 Gerenciamento de Torneios

## ➕ Criação de Torneio

### CT-TOUR-001 — Criar torneio com todos os dados válidos

| Campo                   | Descrição                                                                 |
| ----------------------- | ------------------------------------------------------------------------- |
| **ID**                  | CT-TOUR-001                                                               |
| **Título**              | Criar torneio com todos os dados válidos                                  |
| **Prioridade**          | 🔴 Alta                                                                    |
| **Rastreabilidade**     | RF04                                                                      |
| **Cenário relacionado** | CTN-TOUR-001                                                              |
| **Status**              | 🟢 Aprovado                                                               |
| **Pré-Condições**       | Usuário autenticado.<br>Acesso à funcionalidade de criação de torneio.   |

### Dados de Teste

| Campo                  | Valor                  |
| ---------------------- | ---------------------- |
| **Nome**               | Copa ArenaCup 2026     |
| **Modalidade**         | Futebol                |
| **Data de início**     | 20/08/2026             |
| **Data de término**    | 25/08/2026             |
| **Local**              | Arena Municipal        |
| **Máx. de equipes**    | 16                     |

### Passos

| Passo | Ação                                             | Resultado Esperado                                      | Status |
| ----- | ------------------------------------------------ | ------------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup                    | A aplicação é apresentada                               | 🟢     |
| 2     | Acessar a funcionalidade de criação de torneio  | A tela de criação é apresentada                         | 🟢     |
| 3     | Informar o nome "Copa ArenaCup 2026"            | O nome é aceito pelo sistema                            | 🟢     |
| 4     | Selecionar a modalidade "Futebol"                | A modalidade é selecionada                              | 🟢     |
| 5     | Informar a data de início                       | A data é aceita pelo sistema                            | 🟢     |
| 6     | Informar a data de término                      | A data é aceita pelo sistema                            | 🟢     |
| 7     | Informar o local "Arena Municipal"               | O local é aceito pelo sistema                            | 🟢     |
| 8     | Informar o número máximo de equipes "16"         | O valor é aceito pelo sistema                           | 🟢     |
| 9     | Submeter a criação do torneio                   | O torneio é criado com sucesso                          | 🟢     |

### Pós-Condições

- O torneio é registrado no sistema.
- O torneio aparece na listagem de torneios.
- O dashboard é atualizado com o novo torneio.

### Resultado Obtido

O torneio foi criado com sucesso. O torneio criado foi apresentado na aplicação, o dashboard foi atualizado e uma mensagem de confirmação foi exibida.

### Observações

Após a criação, o sistema apresentou a mensagem de confirmação e o dashboard passou a apresentar **1 torneio**.

---

### CT-TOUR-002 — Criar torneio sem informar o nome

| Campo                   | Descrição                                                   |
| ----------------------- | ----------------------------------------------------------- |
| **ID**                  | CT-TOUR-002                                                 |
| **Título**              | Validar obrigatoriedade do campo Nome                       |
| **Prioridade**          | 🔴 Alta                                                     |
| **Rastreabilidade**     | RF04                                                        |
| **Cenário relacionado** | CTN-TOUR-002                                                |
| **Status**              | 🟢 Aprovado                                                 |
| **Pré-Condições**       | Usuário autenticado.<br>Acesso à tela de criação de torneio. |

### Dados de Teste

| Campo               | Valor                |
| ------------------- | -------------------- |
| **Nome**            | *(vazio)*            |
| **Modalidade**      | Futebol              |
| **Data de início**  | 20/08/2026           |
| **Data de término** | 25/08/2026           |
| **Local**           | Arena Municipal      |
| **Máx. de equipes** | 16                   |

### Passos

| Passo | Ação                                      | Resultado Esperado                                      | Status |
| ----- | ----------------------------------------- | ------------------------------------------------------- | ------ |
| 1     | Acessar a tela de criação de torneio     | A tela é apresentada                                   | 🟢     |
| 2     | Deixar o campo Nome vazio                 | O campo permanece sem preenchimento                    | 🟢     |
| 3     | Selecionar a modalidade "Futebol"         | A modalidade é selecionada                             | 🟢     |
| 4     | Informar as demais informações válidas    | Os dados são aceitos                                   | 🟢     |
| 5     | Submeter o cadastro                       | O sistema impede a criação do torneio                 | 🟢     |

### Pós-Condições

- O torneio não é criado.

### Resultado Obtido

O sistema impediu a criação do torneio devido à ausência do Nome.

---

### CT-TOUR-003 — Criar torneio sem selecionar a modalidade

| Campo                   | Descrição                                                   |
| ----------------------- | ----------------------------------------------------------- |
| **ID**                  | CT-TOUR-003                                                 |
| **Título**              | Validar obrigatoriedade da Modalidade                       |
| **Prioridade**          | 🔴 Alta                                                     |
| **Rastreabilidade**     | RF04                                                        |
| **Cenário relacionado** | CTN-TOUR-003                                                |
| **Status**              | 🟢 Aprovado                                                 |
| **Pré-Condições**       | Usuário autenticado.<br>Acesso à tela de criação de torneio. |

### Dados de Teste

| Campo               | Valor                |
| ------------------- | -------------------- |
| **Nome**            | Copa ArenaCup 2026   |
| **Modalidade**      | *(não selecionada)*  |
| **Data de início**  | 20/08/2026           |
| **Data de término** | 25/08/2026           |
| **Local**           | Arena Municipal      |
| **Máx. de equipes** | 16                   |

### Passos

| Passo | Ação                                   | Resultado Esperado                                  | Status |
| ----- | -------------------------------------- | --------------------------------------------------- | ------ |
| 1     | Acessar a tela de criação              | A tela é apresentada                                | 🟢     |
| 2     | Informar o nome do torneio              | O nome é aceito                                     | 🟢     |
| 3     | Não selecionar uma modalidade            | Nenhuma modalidade é selecionada                    | 🟢     |
| 4     | Informar os demais dados válidos         | Os dados são aceitos                                | 🟢     |
| 5     | Submeter a criação                      | O sistema impede a criação do torneio              | 🟢     |

### Pós-Condições

- O torneio não é criado.

### Resultado Obtido

O sistema impediu a criação do torneio devido à ausência da modalidade.

---

### CT-TOUR-004 — Criar torneio sem informar a data de início

| Campo                   | Descrição                                                   |
| ----------------------- | ----------------------------------------------------------- |
| **ID**                  | CT-TOUR-004                                                 |
| **Título**              | Validar obrigatoriedade da Data de Início                   |
| **Prioridade**          | 🔴 Alta                                                     |
| **Rastreabilidade**     | RF04                                                        |
| **Cenário relacionado** | CTN-TOUR-004                                                |
| **Status**              | 🟢 Aprovado                                                 |
| **Pré-Condições**       | Usuário autenticado.<br>Acesso à tela de criação de torneio. |

### Dados de Teste

| Campo               | Valor                |
| ------------------- | -------------------- |
| **Nome**            | Copa ArenaCup 2026   |
| **Modalidade**      | Futebol              |
| **Data de início**  | *(vazio)*            |
| **Data de término** | 25/08/2026           |
| **Local**           | Arena Municipal      |
| **Máx. de equipes** | 16                   |

### Passos

| Passo | Ação                                  | Resultado Esperado                                  | Status |
| ----- | ------------------------------------- | --------------------------------------------------- | ------ |
| 1     | Acessar a tela de criação             | A tela é apresentada                                | 🟢     |
| 2     | Informar os dados válidos do torneio  | Os dados são aceitos                                | 🟢     |
| 3     | Deixar a Data de Início vazia         | O campo permanece sem preenchimento                | 🟢     |
| 4     | Submeter a criação                    | O sistema impede a criação do torneio              | 🟢     |

### Pós-Condições

- O torneio não é criado.

### Resultado Obtido

O sistema impediu a criação devido à ausência da Data de Início.

---

### CT-TOUR-005 — Criar torneio sem informar a data de término

| Campo                   | Descrição                                                   |
| ----------------------- | ----------------------------------------------------------- |
| **ID**                  | CT-TOUR-005                                                 |
| **Título**              | Validar obrigatoriedade da Data de Término                  |
| **Prioridade**          | 🔴 Alta                                                     |
| **Rastreabilidade**     | RF04                                                        |
| **Cenário relacionado** | CTN-TOUR-005                                                |
| **Status**              | 🟢 Aprovado                                                 |
| **Pré-Condições**       | Usuário autenticado.<br>Acesso à tela de criação de torneio. |

### Dados de Teste

| Campo               | Valor                |
| ------------------- | -------------------- |
| **Nome**            | Copa ArenaCup 2026   |
| **Modalidade**      | Futebol              |
| **Data de início**  | 20/08/2026           |
| **Data de término** | *(vazio)*            |
| **Local**           | Arena Municipal      |
| **Máx. de equipes** | 16                   |

### Passos

| Passo | Ação                                  | Resultado Esperado                                  | Status |
| ----- | ------------------------------------- | --------------------------------------------------- | ------ |
| 1     | Acessar a tela de criação             | A tela é apresentada                                | 🟢     |
| 2     | Informar os dados válidos do torneio  | Os dados são aceitos                                | 🟢     |
| 3     | Deixar a Data de Término vazia        | O campo permanece sem preenchimento                | 🟢     |
| 4     | Submeter a criação                    | O sistema impede a criação do torneio              | 🟢     |

### Pós-Condições

- O torneio não é criado.

### Resultado Obtido

O sistema impediu a criação devido à ausência da Data de Término.

---

### CT-TOUR-006 — Criar torneio sem informar o local

| Campo                   | Descrição                                                   |
| ----------------------- | ----------------------------------------------------------- |
| **ID**                  | CT-TOUR-006                                                 |
| **Título**              | Validar obrigatoriedade do campo Local                      |
| **Prioridade**          | 🔴 Alta                                                     |
| **Rastreabilidade**     | RF04                                                        |
| **Cenário relacionado** | CTN-TOUR-006                                                |
| **Status**              | 🟢 Aprovado                                                 |
| **Pré-Condições**       | Usuário autenticado.<br>Acesso à tela de criação de torneio. |

### Dados de Teste

| Campo               | Valor                |
| ------------------- | -------------------- |
| **Nome**            | Copa ArenaCup 2026   |
| **Modalidade**      | Futebol              |
| **Data de início**  | 20/08/2026           |
| **Data de término** | 25/08/2026           |
| **Local**            | *(vazio)*            |
| **Máx. de equipes** | 16                   |

### Passos

| Passo | Ação                                  | Resultado Esperado                                  | Status |
| ----- | ------------------------------------- | --------------------------------------------------- | ------ |
| 1     | Acessar a tela de criação             | A tela é apresentada                                | 🟢     |
| 2     | Informar os dados válidos do torneio  | Os dados são aceitos                                | 🟢     |
| 3     | Deixar o campo Local vazio            | O campo permanece sem preenchimento                | 🟢     |
| 4     | Submeter a criação                    | O sistema impede a criação do torneio              | 🟢     |

### Pós-Condições

- O torneio não é criado.

### Resultado Obtido

O sistema impediu a criação devido à ausência do Local.

---

### CT-TOUR-007 — Criar torneio sem informar o número máximo de equipes

| Campo                   | Descrição                                                   |
| ----------------------- | ----------------------------------------------------------- |
| **ID**                  | CT-TOUR-007                                                 |
| **Título**              | Validar obrigatoriedade do número máximo de equipes         |
| **Prioridade**          | 🔴 Alta                                                     |
| **Rastreabilidade**     | RF04                                                        |
| **Cenário relacionado** | CTN-TOUR-007                                                |
| **Status**              | 🟢 Aprovado                                                 |
| **Pré-Condições**       | Usuário autenticado.<br>Acesso à tela de criação de torneio. |

### Dados de Teste

| Campo               | Valor                |
| ------------------- | -------------------- |
| **Nome**            | Copa ArenaCup 2026   |
| **Modalidade**      | Futebol              |
| **Data de início**  | 20/08/2026           |
| **Data de término** | 25/08/2026           |
| **Local**            | Arena Municipal      |
| **Máx. de equipes** | *(vazio)*            |

### Passos

| Passo | Ação                                             | Resultado Esperado                                  | Status |
| ----- | ------------------------------------------------ | --------------------------------------------------- | ------ |
| 1     | Acessar a tela de criação                        | A tela é apresentada                                | 🟢     |
| 2     | Informar os dados válidos do torneio             | Os dados são aceitos                                | 🟢     |
| 3     | Deixar o número máximo de equipes vazio          | O campo permanece sem preenchimento                | 🟢     |
| 4     | Submeter a criação                               | O sistema impede a criação do torneio              | 🟢     |

### Pós-Condições

- O torneio não é criado.

### Resultado Obtido

O sistema impediu a criação devido à ausência do número máximo de equipes.

---

### CT-TOUR-008 — Criar torneio deixando todos os campos vazios

| Campo                   | Descrição                                                   |
| ----------------------- | ----------------------------------------------------------- |
| **ID**                  | CT-TOUR-008                                                 |
| **Título**              | Validar criação de torneio com todos os campos vazios       |
| **Prioridade**          | 🔴 Alta                                                     |
| **Rastreabilidade**     | RF04                                                        |
| **Cenário relacionado** | CTN-TOUR-008                                                |
| **Status**              | 🟢 Aprovado                                                 |
| **Pré-Condições**       | Usuário autenticado.<br>Acesso à tela de criação de torneio. |

### Dados de Teste

| Campo               | Valor                |
| ------------------- | -------------------- |
| **Nome**            | *(vazio)*            |
| **Modalidade**      | *(não selecionada)*  |
| **Data de início**  | *(vazio)*            |
| **Data de término** | *(vazio)*            |
| **Local**            | *(vazio)*            |
| **Máx. de equipes** | *(vazio)*            |

### Passos

| Passo | Ação                              | Resultado Esperado                                      | Status |
| ----- | --------------------------------- | ------------------------------------------------------- | ------ |
| 1     | Acessar a tela de criação         | A tela é apresentada                                    | 🟢     |
| 2     | Manter todos os campos vazios    | Nenhum dado é informado                                 | 🟢     |
| 3     | Submeter a criação                | O sistema impede a criação do torneio                  | 🟢     |

### Pós-Condições

- O torneio não é criado.
- Nenhum novo torneio deve ser registrado.

### Resultado Obtido

O sistema impediu a criação do torneio devido à ausência dos dados obrigatórios.

### Observações

A validação dos campos obrigatórios foi realizada com sucesso. O sistema não permitiu a criação do torneio sem os dados necessários.

# 🧪 Casos de Teste — Validação do Torneio

## 👤 Validação do campo Nome

---

### CT-TOUR-009 — Criar torneio com nome válido

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-TOUR-009                                                |
| **Título**              | Criar torneio com nome válido                              |
| **Prioridade**          | 🟡 Média                                                   |
| **Rastreabilidade**     | RF04                                                       |
| **Cenário relacionado** | CTN-TOUR-009                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à funcionalidade de criação de torneio. |

### Dados de Teste

| Campo                 | Valor                    |
| --------------------- | ------------------------ |
| **Nome**              | Copa ArenaCup 2026       |
| **Modalidade**        | Futebol                  |
| **Data de início**    | 20/08/2026               |
| **Data de término**   | 30/08/2026               |
| **Local**              | Estádio Municipal        |
| **Máximo de equipes** | 8                        |

### Passos

| Passo | Ação                                      | Resultado Esperado                         | Status |
| ----- | ----------------------------------------- | ------------------------------------------ | ------ |
| 1     | Acessar a aplicação ArenaCup              | A aplicação é apresentada                 | 🟢     |
| 2     | Acessar a funcionalidade de criação       | A tela de criação é apresentada           | 🟢     |
| 3     | Informar o nome "Copa ArenaCup 2026"      | O sistema aceita o nome                   | 🟢     |
| 4     | Informar os demais dados válidos           | Os dados são aceitos                      | 🟢     |
| 5     | Submeter o cadastro                        | O torneio é criado com sucesso            | 🟢     |

### Resultado Obtido

O torneio foi criado com sucesso.

---

### CT-TOUR-010 — Criar torneio com nome contendo letras maiúsculas

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-TOUR-010                                                |
| **Título**              | Criar torneio com nome contendo letras maiúsculas          |
| **Prioridade**          | 🟡 Média                                                   |
| **Rastreabilidade**     | RF04                                                       |
| **Cenário relacionado** | CTN-TOUR-010                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à criação de torneio. |

### Dados de Teste

| Campo                 | Valor                    |
| --------------------- | ------------------------ |
| **Nome**              | CAMPEONATO ARENACUP      |
| **Modalidade**        | Vôlei                    |
| **Data de início**    | 01/09/2026               |
| **Data de término**   | 10/09/2026               |
| **Local**              | Ginásio Municipal        |
| **Máximo de equipes** | 8                        |

### Resultado Obtido

O sistema permitiu a criação do torneio utilizando nome com letras maiúsculas.

---

### CT-TOUR-011 — Criar torneio com nome contendo letras minúsculas

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-TOUR-011                                                |
| **Título**              | Criar torneio com nome contendo letras minúsculas          |
| **Prioridade**          | 🟡 Média                                                   |
| **Rastreabilidade**     | RF04                                                       |
| **Cenário relacionado** | CTN-TOUR-011                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à criação de torneio. |

### Dados de Teste

| Campo                 | Valor                    |
| --------------------- | ------------------------ |
| **Nome**              | campeonato arenacup      |
| **Modalidade**        | Basquete                 |
| **Data de início**    | 15/09/2026               |
| **Data de término**   | 25/09/2026               |
| **Local**              | Ginásio Central          |
| **Máximo de equipes** | 8                        |

### Resultado Obtido

O sistema permitiu a criação do torneio utilizando nome com letras minúsculas.

---

### CT-TOUR-012 — Criar torneio com nome contendo letras maiúsculas e minúsculas

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-TOUR-012                                                |
| **Título**              | Criar torneio com nome contendo letras maiúsculas e minúsculas |
| **Prioridade**          | 🟡 Média                                                   |
| **Rastreabilidade**     | RF04                                                       |
| **Cenário relacionado** | CTN-TOUR-012                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à criação de torneio. |

### Dados de Teste

| Campo                 | Valor                    |
| --------------------- | ------------------------ |
| **Nome**              | Copa ArenaCup            |
| **Modalidade**        | Futebol                  |
| **Data de início**    | 01/10/2026               |
| **Data de término**   | 10/10/2026               |
| **Local**              | Campo Municipal          |
| **Máximo de equipes** | 16                       |

### Resultado Obtido

O sistema permitiu a criação do torneio utilizando combinação de letras maiúsculas e minúsculas.

---

### CT-TOUR-013 — Criar torneio com nome contendo letras e números

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-TOUR-013                                                |
| **Título**              | Criar torneio com nome contendo letras e números           |
| **Prioridade**          | 🟡 Média                                                   |
| **Rastreabilidade**     | RF04                                                       |
| **Cenário relacionado** | CTN-TOUR-013                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à criação de torneio. |

### Dados de Teste

| Campo                 | Valor                    |
| --------------------- | ------------------------ |
| **Nome**              | Copa2026                 |
| **Modalidade**        | Futebol                  |
| **Data de início**    | 15/10/2026               |
| **Data de término**   | 25/10/2026               |
| **Local**              | Arena Municipal           |
| **Máximo de equipes** | 8                        |

### Resultado Obtido

O sistema permitiu a criação do torneio com nome contendo letras e números.

---

### CT-TOUR-014 — Criar torneio com nome contendo letras e caracteres especiais

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-TOUR-014                                                |
| **Título**              | Criar torneio com nome contendo letras e caracteres especiais |
| **Prioridade**          | 🟡 Média                                                   |
| **Rastreabilidade**     | RF04                                                       |
| **Cenário relacionado** | CTN-TOUR-014                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à criação de torneio. |

### Dados de Teste

| Campo                 | Valor                    |
| --------------------- | ------------------------ |
| **Nome**              | Copa #Arena!             |
| **Modalidade**        | Vôlei                    |
| **Data de início**    | 01/11/2026               |
| **Data de término**   | 10/11/2026               |
| **Local**              | Ginásio Municipal        |
| **Máximo de equipes** | 8                        |

### Resultado Obtido

O sistema permitiu a criação do torneio com nome contendo letras e caracteres especiais.

---

### CT-TOUR-015 — Criar torneio com nome contendo espaços no início ou no final

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-TOUR-015                                                |
| **Título**              | Criar torneio com nome contendo espaços no início ou no final |
| **Prioridade**          | 🔴 Alta                                                    |
| **Rastreabilidade**     | RF04                                                       |
| **Cenário relacionado** | CTN-TOUR-015                                               |
| **Status**              | 🔴 Reprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à criação de torneio. |

### Dados de Teste

| Campo                 | Valor                    |
| --------------------- | ------------------------ |
| **Nome**              | `  Copa ArenaCup  `      |
| **Modalidade**        | Futebol                  |
| **Data de início**    | 15/11/2026               |
| **Data de término**   | 25/11/2026               |
| **Local**              | Estádio Municipal        |
| **Máximo de equipes** | 8                        |

### Resultado Esperado

O sistema deveria rejeitar ou normalizar os espaços no início e no final do nome.

### Resultado Obtido

O sistema permitiu a criação do torneio com espaço antes do nome.

### Observações

Comportamento identificado como possível defeito.

---

### CT-TOUR-016 — Criar torneio com nome contendo múltiplos espaços entre palavras

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-TOUR-016                                                |
| **Título**              | Criar torneio com nome contendo múltiplos espaços entre palavras |
| **Prioridade**          | 🟡 Média                                                   |
| **Rastreabilidade**     | RF04                                                       |
| **Cenário relacionado** | CTN-TOUR-016                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à criação de torneio. |

### Dados de Teste

| Campo                 | Valor                    |
| --------------------- | ------------------------ |
| **Nome**              | `Copa   ArenaCup   2026` |
| **Modalidade**        | Basquete                 |
| **Data de início**    | 01/12/2026               |
| **Data de término**   | 10/12/2026               |
| **Local**              | Ginásio Central          |
| **Máximo de equipes** | 8                        |

### Resultado Obtido

O sistema permitiu a criação do torneio com múltiplos espaços entre as palavras.

---

### CT-TOUR-017 — Criar torneio com nome contendo apenas um caractere

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-TOUR-017                                                |
| **Título**              | Criar torneio com nome contendo apenas um caractere        |
| **Prioridade**          | 🔴 Alta                                                    |
| **Rastreabilidade**     | RF04                                                       |
| **Cenário relacionado** | CTN-TOUR-017                                               |
| **Status**              | 🔴 Reprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à criação de torneio. |

### Dados de Teste

| Campo                 | Valor                    |
| --------------------- | ------------------------ |
| **Nome**              | A                        |
| **Modalidade**        | Futebol                  |
| **Data de início**    | 10/12/2026               |
| **Data de término**   | 20/12/2026               |
| **Local**              | Campo Municipal          |
| **Máximo de equipes** | 8                        |

### Resultado Esperado

O sistema deveria impedir a criação de torneio com nome contendo apenas um caractere.

### Resultado Obtido

O sistema permitiu a criação do torneio utilizando um nome com apenas um caractere.

### Observações

Comportamento identificado como possível defeito relacionado à ausência de validação de quantidade mínima de caracteres no nome.

---

### CT-TOUR-018 — Criar torneio com nome contendo mais de 200 caracteres

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-TOUR-018                                                |
| **Título**              | Criar torneio com nome contendo mais de 200 caracteres     |
| **Prioridade**          | 🔴 Alta                                                    |
| **Rastreabilidade**     | RF04                                                       |
| **Cenário relacionado** | CTN-TOUR-018                                               |
| **Status**              | 🔴 Reprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à criação de torneio. |

### Dados de Teste

| Campo                 | Valor |
| --------------------- | ----- |
| **Nome**              | `Campeonato ArenaCup 2026 - Torneio Oficial de Futebol, Vôlei e Basquete para Teste de Limite de Caracteres - ArenaCup Campeonato Municipal de Esportes e Competições` |
| **Modalidade**        | Futebol |
| **Data de início**    | 15/12/2026 |
| **Data de término**   | 25/12/2026 |
| **Local**              | Estádio Municipal |
| **Máximo de equipes** | 16 |

### Resultado Esperado

O sistema deveria impedir ou limitar o cadastro de nomes que ultrapassem o limite de caracteres definido.

### Resultado Obtido

O sistema permitiu o cadastro do nome com mais de 200 caracteres e, após a criação, a interface ficou desconfigurada.

### Observações

Comportamento identificado como defeito. A entrada excessivamente longa é aceita e provoca problemas de apresentação no sistema.

---

### CT-TOUR-019 — Criar torneio com nome contendo apenas números

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-TOUR-019                                                |
| **Título**              | Criar torneio com nome contendo apenas números             |
| **Prioridade**          | 🔴 Alta                                                    |
| **Rastreabilidade**     | RF04                                                       |
| **Cenário relacionado** | CTN-TOUR-019                                               |
| **Status**              | 🔴 Reprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à criação de torneio. |

### Dados de Teste

| Campo                 | Valor                    |
| --------------------- | ------------------------ |
| **Nome**              | 123456                   |
| **Modalidade**        | Futebol                  |
| **Data de início**    | 05/01/2027               |
| **Data de término**   | 15/01/2027               |
| **Local**              | Estádio Municipal        |
| **Máximo de equipes** | 8                        |

### Resultado Esperado

O sistema deveria impedir a criação de torneio cujo nome seja composto exclusivamente por números.

### Resultado Obtido

O sistema permitiu a criação do torneio utilizando apenas números no campo Nome.

### Observações

Comportamento identificado como possível defeito de validação do campo Nome.

---

### CT-TOUR-020 — Criar torneio com nome contendo apenas caracteres especiais

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-TOUR-020                                                |
| **Título**              | Criar torneio com nome contendo apenas caracteres especiais |
| **Prioridade**          | 🔴 Alta                                                    |
| **Rastreabilidade**     | RF04                                                       |
| **Cenário relacionado** | CTN-TOUR-020                                               |
| **Status**              | 🔴 Reprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à criação de torneio. |

### Dados de Teste

| Campo                 | Valor                    |
| --------------------- | ------------------------ |
| **Nome**              | `@#$%!`                  |
| **Modalidade**        | Vôlei                    |
| **Data de início**    | 20/01/2027               |
| **Data de término**   | 30/01/2027               |
| **Local**              | Ginásio Municipal        |
| **Máximo de equipes** | 8                        |

### Resultado Esperado

O sistema deveria impedir a criação de torneio cujo nome seja composto exclusivamente por caracteres especiais.

### Resultado Obtido

O sistema permitiu a criação do torneio utilizando apenas caracteres especiais no campo Nome.

### Observações

Comportamento identificado como possível defeito de validação do campo Nome.

# 🏆 Validação da Modalidade do Torneio

## CT-TOUR-021 — Criar torneio selecionando a modalidade Futebol

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-TOUR-021                                                |
| **Título**              | Criar torneio selecionando a modalidade Futebol            |
| **Prioridade**          | 🟡 Média                                                   |
| **Rastreabilidade**     | RF04                                                       |
| **Cenário relacionado** | CTN-TOUR-021                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de criação de torneio. |

### Dados de Teste

| Campo                  | Valor                  |
| ---------------------- | ---------------------- |
| **Nome**               | Copa ArenaCup Futebol |
| **Modalidade**         | Futebol                |
| **Data de início**     | 20/08/2026             |
| **Data de término**    | 25/08/2026             |
| **Local**              | Estádio Municipal      |
| **Máx. de equipes**    | 8                      |

### Passos

| Passo | Ação                                      | Resultado Esperado                                      | Status |
| ----- | ----------------------------------------- | ------------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup              | A aplicação é apresentada                               | 🟢     |
| 2     | Acessar a tela de criação de torneio      | A tela de criação é apresentada                         | 🟢     |
| 3     | Informar os dados válidos do torneio      | Os dados são aceitos pelo sistema                       | 🟢     |
| 4     | Selecionar a modalidade "Futebol"          | A modalidade Futebol é selecionada                      | 🟢     |
| 5     | Submeter o cadastro do torneio            | O torneio é criado com sucesso                          | 🟢     |

### Pós-Condições

- O torneio é criado no sistema.
- A modalidade Futebol fica associada ao torneio.

### Resultado Obtido

O torneio foi criado com sucesso utilizando a modalidade Futebol.

### Observações

O comportamento apresentado está de acordo com o esperado.


---

## CT-TOUR-022 — Criar torneio selecionando a modalidade Vôlei

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-TOUR-022                                                |
| **Título**              | Criar torneio selecionando a modalidade Vôlei              |
| **Prioridade**          | 🟡 Média                                                   |
| **Rastreabilidade**     | RF04                                                       |
| **Cenário relacionado** | CTN-TOUR-022                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de criação de torneio. |

### Dados de Teste

| Campo                  | Valor                  |
| ---------------------- | ---------------------- |
| **Nome**               | Copa ArenaCup Vôlei   |
| **Modalidade**         | Vôlei                  |
| **Data de início**     | 20/08/2026             |
| **Data de término**    | 25/08/2026             |
| **Local**              | Ginásio Municipal      |
| **Máx. de equipes**    | 8                      |

### Passos

| Passo | Ação                                      | Resultado Esperado                                      | Status |
| ----- | ----------------------------------------- | ------------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup              | A aplicação é apresentada                               | 🟢     |
| 2     | Acessar a tela de criação de torneio      | A tela de criação é apresentada                         | 🟢     |
| 3     | Informar os dados válidos do torneio      | Os dados são aceitos pelo sistema                       | 🟢     |
| 4     | Selecionar a modalidade "Vôlei"            | A modalidade Vôlei é selecionada                        | 🟢     |
| 5     | Submeter o cadastro do torneio            | O torneio é criado com sucesso                          | 🟢     |

### Pós-Condições

- O torneio é criado no sistema.
- A modalidade Vôlei fica associada ao torneio.

### Resultado Obtido

O torneio foi criado com sucesso utilizando a modalidade Vôlei.

### Observações

O comportamento apresentado está de acordo com o esperado.


---

## CT-TOUR-023 — Criar torneio selecionando a modalidade Basquete

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-TOUR-023                                                |
| **Título**              | Criar torneio selecionando a modalidade Basquete           |
| **Prioridade**          | 🟡 Média                                                   |
| **Rastreabilidade**     | RF04                                                       |
| **Cenário relacionado** | CTN-TOUR-023                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de criação de torneio. |

### Dados de Teste

| Campo                  | Valor                  |
| ---------------------- | ---------------------- |
| **Nome**               | Copa ArenaCup Basquete |
| **Modalidade**         | Basquete               |
| **Data de início**     | 20/08/2026             |
| **Data de término**    | 25/08/2026             |
| **Local**              | Ginásio Municipal      |
| **Máx. de equipes**    | 8                      |

### Passos

| Passo | Ação                                      | Resultado Esperado                                      | Status |
| ----- | ----------------------------------------- | ------------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup              | A aplicação é apresentada                               | 🟢     |
| 2     | Acessar a tela de criação de torneio      | A tela de criação é apresentada                         | 🟢     |
| 3     | Informar os dados válidos do torneio      | Os dados são aceitos pelo sistema                       | 🟢     |
| 4     | Selecionar a modalidade "Basquete"         | A modalidade Basquete é selecionada                     | 🟢     |
| 5     | Submeter o cadastro do torneio            | O torneio é criado com sucesso                          | 🟢     |

### Pós-Condições

- O torneio é criado no sistema.
- A modalidade Basquete fica associada ao torneio.

### Resultado Obtido

O torneio foi criado com sucesso utilizando a modalidade Basquete.

### Observações

O comportamento apresentado está de acordo com o esperado.


---

## CT-TOUR-024 — Tentar criar torneio sem selecionar uma modalidade

| Campo                   | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| **ID**                  | CT-TOUR-024                                                |
| **Título**              | Validar obrigatoriedade da modalidade no cadastro          |
| **Prioridade**          | 🔴 Alta                                                    |
| **Rastreabilidade**     | RF04                                                       |
| **Cenário relacionado** | CTN-TOUR-024                                               |
| **Status**              | 🟢 Aprovado                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de criação de torneio. |

### Dados de Teste

| Campo                  | Valor                  |
| ---------------------- | ---------------------- |
| **Nome**               | Torneio Sem Modalidade |
| **Modalidade**         | *(não selecionada)*    |
| **Data de início**     | 20/08/2026             |
| **Data de término**    | 25/08/2026             |
| **Local**              | Estádio Municipal      |
| **Máx. de equipes**    | 8                      |

### Passos

| Passo | Ação                                      | Resultado Esperado                                      | Status |
| ----- | ----------------------------------------- | ------------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup              | A aplicação é apresentada                               | 🟢     |
| 2     | Acessar a tela de criação de torneio      | A tela de criação é apresentada                         | 🟢     |
| 3     | Informar nome, datas, local e limite      | Os dados são aceitos pelo sistema                       | 🟢     |
| 4     | Não selecionar nenhuma modalidade         | Nenhuma modalidade permanece selecionada                | 🟢     |
| 5     | Submeter o cadastro do torneio            | O sistema impede o cadastro e informa a obrigatoriedade | 🟢     |

### Pós-Condições

- O torneio não é criado.
- Nenhum novo torneio deve ser registrado no sistema.

### Resultado Obtido

O sistema impediu a criação do torneio enquanto nenhuma modalidade estava selecionada.

### Observações

O comportamento apresentado está de acordo com o esperado.