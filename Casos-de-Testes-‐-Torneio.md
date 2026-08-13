# 🏆 Casos de Teste — Gerenciamento de Torneios

## 🏟️ ArenaCup — Criação e Validação de Torneios

### 📌 Informações do documento

| Informação      | Detalhe                   |
| --------------- | ------------------------- |
| **Projeto**     | ArenaCup                  |
| **Documento**   | Casos de Teste — Torneios |
| **Base**        | ISO/IEC/IEEE 29119-3      |
| **Versão**      | 1.8                       |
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

## 🧪 Casos de Teste — Validação do Período do Torneio

### CT-TOUR-025 — Criar torneio com data final anterior à data inicial

| Campo                   | Descrição                                                                 |
| ----------------------- | ------------------------------------------------------------------------- |
| **ID**                  | CT-TOUR-025                                                               |
| **Título**              | Criar torneio com data final anterior à data inicial                     |
| **Prioridade**          | 🔴 Alta                                                                   |
| **Rastreabilidade**     | RN04                                                                      |
| **Cenário relacionado** | CTN-TOUR-025                                               |
| **Status**              | 🟢 Aprovado                                                               |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de criação de torneio.     |

### Dados de Teste

| Campo                  | Valor                 |
| ---------------------- | --------------------- |
| **Nome**               | Copa de Verão         |
| **Modalidade**         | Futebol               |
| **Data de início**     | 20/08/2026            |
| **Data de término**    | 19/08/2026            |
| **Local**               | Estádio Municipal     |
| **Máximo de equipes**  | 8                     |

### Passos

| Passo | Ação                                                    | Resultado Esperado                                                    | Status |
| ----- | ------------------------------------------------------- | --------------------------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup                            | A aplicação é apresentada                                             | 🟢     |
| 2     | Acessar a tela de criação de torneio                   | A tela de criação é apresentada                                      | 🟢     |
| 3     | Informar o nome "Copa de Verão"                        | O nome é aceito pelo sistema                                          | 🟢     |
| 4     | Selecionar a modalidade "Futebol"                      | A modalidade é selecionada                                            | 🟢     |
| 5     | Informar a data de início "20/08/2026"                 | A data é aceita pelo sistema                                           | 🟢     |
| 6     | Informar a data de término "19/08/2026"                | O sistema identifica que a data final é anterior à inicial             | 🟢     |
| 7     | Informar o local e o número máximo de equipes          | Os dados são aceitos pelo sistema                                      | 🟢     |
| 8     | Submeter o cadastro do torneio                         | O sistema impede a criação do torneio devido ao período inválido       | 🟢     |

### Pós-Condições

- O torneio não é criado.
- Nenhum novo torneio deve ser registrado no sistema.

### Resultado Obtido

O sistema impediu a criação do torneio quando a data de término foi anterior à data de início.

### Observações

Comportamento apresentado de acordo com a regra RN04.


---

### CT-TOUR-026 — Criar torneio com data final igual à data inicial

| Campo                   | Descrição                                                                 |
| ----------------------- | ------------------------------------------------------------------------- |
| **ID**                  | CT-TOUR-026                                                               |
| **Título**              | Criar torneio com data final igual à data inicial                        |
| **Prioridade**          | 🟡 Média                                                                  |
| **Rastreabilidade**     | RN04                                                                      |
| **Cenário relacionado** | CTN-TOUR-026                                              |
| **Status**              | 🟢 Aprovado                                                               |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de criação de torneio.     |

### Dados de Teste

| Campo                  | Valor                 |
| ---------------------- | --------------------- |
| **Nome**               | Torneio de Um Dia     |
| **Modalidade**         | Vôlei                 |
| **Data de início**     | 25/08/2026            |
| **Data de término**    | 25/08/2026            |
| **Local**               | Ginásio Municipal     |
| **Máximo de equipes**  | 6                     |

### Passos

| Passo | Ação                                                    | Resultado Esperado                                                    | Status |
| ----- | ------------------------------------------------------- | --------------------------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup                            | A aplicação é apresentada                                             | 🟢     |
| 2     | Acessar a tela de criação de torneio                   | A tela de criação é apresentada                                      | 🟢     |
| 3     | Informar o nome "Torneio de Um Dia"                    | O nome é aceito pelo sistema                                          | 🟢     |
| 4     | Selecionar a modalidade "Vôlei"                        | A modalidade é selecionada                                            | 🟢     |
| 5     | Informar a data de início "25/08/2026"                 | A data é aceita pelo sistema                                           | 🟢     |
| 6     | Informar a data de término "25/08/2026"                | O sistema aceita a mesma data da data de início                        | 🟢     |
| 7     | Informar o local e o número máximo de equipes          | Os dados são aceitos pelo sistema                                      | 🟢     |
| 8     | Submeter o cadastro do torneio                         | O sistema permite a criação do torneio                                | 🟢     |

### Pós-Condições

- O torneio é criado.
- O torneio fica disponível no sistema.

### Resultado Obtido

O sistema permitiu a criação do torneio com data de início e término iguais.

### Observações

O comportamento é considerado válido, pois a regra RN04 impede apenas que a data final seja anterior à data inicial.


---

### CT-TOUR-027 — Criar torneio com data final posterior à data inicial

| Campo                   | Descrição                                                                 |
| ----------------------- | ------------------------------------------------------------------------- |
| **ID**                  | CT-TOUR-027                                                               |
| **Título**              | Criar torneio com data final posterior à data inicial                   |
| **Prioridade**          | 🟢 Média                                                                  |
| **Rastreabilidade**     | RN04                                                                      |
| **Cenário relacionado** | CTN-TOUR-027                                             |
| **Status**              | 🟢 Aprovado                                                               |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de criação de torneio.     |

### Dados de Teste

| Campo                  | Valor                 |
| ---------------------- | --------------------- |
| **Nome**               | Campeonato Regional   |
| **Modalidade**         | Basquete              |
| **Data de início**     | 01/09/2026            |
| **Data de término**    | 05/09/2026            |
| **Local**               | Ginásio Regional      |
| **Máximo de equipes**  | 10                    |

### Passos

| Passo | Ação                                                    | Resultado Esperado                                                    | Status |
| ----- | ------------------------------------------------------- | --------------------------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup                            | A aplicação é apresentada                                             | 🟢     |
| 2     | Acessar a tela de criação de torneio                   | A tela de criação é apresentada                                      | 🟢     |
| 3     | Informar o nome "Campeonato Regional"                  | O nome é aceito pelo sistema                                          | 🟢     |
| 4     | Selecionar a modalidade "Basquete"                     | A modalidade é selecionada                                            | 🟢     |
| 5     | Informar a data de início "01/09/2026"                 | A data é aceita pelo sistema                                           | 🟢     |
| 6     | Informar a data de término "05/09/2026"                | O sistema aceita a data posterior à inicial                           | 🟢     |
| 7     | Informar o local e o número máximo de equipes          | Os dados são aceitos pelo sistema                                      | 🟢     |
| 8     | Submeter o cadastro do torneio                         | O sistema cria o torneio com sucesso                                  | 🟢     |

### Pós-Condições

- O torneio é criado.
- O torneio fica disponível no sistema.

### Resultado Obtido

O sistema permitiu a criação do torneio com data de término posterior à data de início.

### Observações

Comportamento apresentado de acordo com a regra RN04.


---

### CT-TOUR-028 — Criar torneio com período válido

| Campo                   | Descrição                                                                 |
| ----------------------- | ------------------------------------------------------------------------- |
| **ID**                  | CT-TOUR-028                                                               |
| **Título**              | Criar torneio com período válido                                         |
| **Prioridade**          | 🟢 Média                                                                  |
| **Rastreabilidade**     | RN04                                                                      |
| **Cenário relacionado** | CTN-TOUR-028                                                              |
| **Status**              | 🟢 Aprovado                                                               |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Acesso à tela de criação de torneio.     |

### Dados de Teste

| Campo                  | Valor                 |
| ---------------------- | --------------------- |
| **Nome**               | Copa ArenaCup         |
| **Modalidade**         | Futebol               |
| **Data de início**     | 10/09/2026            |
| **Data de término**    | 15/09/2026            |
| **Local**               | Arena Central         |
| **Máximo de equipes**  | 12                    |

### Passos

| Passo | Ação                                                    | Resultado Esperado                                                    | Status |
| ----- | ------------------------------------------------------- | --------------------------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup                            | A aplicação é apresentada                                             | 🟢     |
| 2     | Acessar a tela de criação de torneio                   | A tela de criação é apresentada                                      | 🟢     |
| 3     | Informar o nome "Copa ArenaCup"                         | O nome é aceito pelo sistema                                          | 🟢     |
| 4     | Selecionar a modalidade "Futebol"                      | A modalidade é selecionada                                            | 🟢     |
| 5     | Informar a data de início "10/09/2026"                 | A data é aceita pelo sistema                                           | 🟢     |
| 6     | Informar a data de término "15/09/2026"                | A data é aceita pelo sistema                                           | 🟢     |
| 7     | Informar o local e o número máximo de equipes          | Os dados são aceitos pelo sistema                                      | 🟢     |
| 8     | Submeter o cadastro do torneio                         | O sistema cria o torneio com sucesso                                  | 🟢     |

### Pós-Condições

- O torneio é criado.
- O torneio fica disponível no sistema.

### Resultado Obtido

O sistema permitiu a criação do torneio com período válido.

### Observações

Comportamento apresentado de acordo com a regra RN04.

# 👥 Validação do Número Máximo de Equipes

## CT-TOUR-029 — Criar torneio informando 0 como número máximo de equipes

| Campo | Descrição |
|---|---|
| **ID** | CT-TOUR-029 |
| **Título** | Validar rejeição de zero como número máximo de equipes |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RN05 |
| **Cenário relacionado** | CTN-TOUR-029 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à tela de criação de torneio. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Nome** | Torneio Teste 029 |
| **Modalidade** | Futebol |
| **Data de início** | 20/08/2026 |
| **Data de término** | 25/08/2026 |
| **Local** | Ourinhos |
| **Número máximo de equipes** | 0 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---|---|---|---|
| 1 | Acessar a tela de criação de torneio | A tela de criação é apresentada | 🟢 |
| 2 | Informar os demais dados válidos do torneio | Os dados são aceitos | 🟢 |
| 3 | Informar `0` no campo Número máximo de equipes | O sistema rejeita o valor informado | 🟢 |
| 4 | Submeter o cadastro | O sistema impede a criação do torneio | 🟢 |

### Pós-Condições

- O torneio não é criado.

### Resultado Obtido

O sistema não permitiu a criação do torneio com número máximo de equipes igual a 0.

### Observações

O comportamento está de acordo com a regra RN05, que determina que o número máximo de equipes deve ser maior que zero.

---

## CT-TOUR-030 — Criar torneio informando 1 como número máximo de equipes

| Campo | Descrição |
|---|---|
| **ID** | CT-TOUR-030 |
| **Título** | Validar criação de torneio com número máximo de equipes igual a 1 |
| **Prioridade** | 🟡 Média |
| **Rastreabilidade** | RN05 |
| **Cenário relacionado** | CTN-TOUR-030 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à tela de criação de torneio. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Nome** | Torneio Teste 030 |
| **Modalidade** | Vôlei |
| **Data de início** | 20/08/2026 |
| **Data de término** | 25/08/2026 |
| **Local** | Ourinhos |
| **Número máximo de equipes** | 1 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---|---|---|---|
| 1 | Acessar a tela de criação de torneio | A tela de criação é apresentada | 🟢 |
| 2 | Informar os demais dados válidos do torneio | Os dados são aceitos | 🟢 |
| 3 | Informar `1` no campo Número máximo de equipes | O sistema aceita o valor informado | 🟢 |
| 4 | Submeter o cadastro | O torneio é criado com sucesso | 🟢 |

### Pós-Condições

- O torneio é registrado no sistema.
- O número máximo de equipes é definido como 1.

### Resultado Obtido

O sistema permitiu a criação do torneio com número máximo de equipes igual a 1.

### Observações

O valor 1 representa o menor número inteiro positivo permitido pelo sistema.

---

## CT-TOUR-031 — Criar torneio informando 2 como número máximo de equipes

| Campo | Descrição |
|---|---|
| **ID** | CT-TOUR-031 |
| **Título** | Validar criação de torneio com número máximo de equipes igual a 2 |
| **Prioridade** | 🟡 Média |
| **Rastreabilidade** | RN05 |
| **Cenário relacionado** | CTN-TOUR-031 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à tela de criação de torneio. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Nome** | Torneio Teste 031 |
| **Modalidade** | Basquete |
| **Data de início** | 20/08/2026 |
| **Data de término** | 25/08/2026 |
| **Local** | Ourinhos |
| **Número máximo de equipes** | 2 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---|---|---|---|
| 1 | Acessar a tela de criação de torneio | A tela de criação é apresentada | 🟢 |
| 2 | Informar os demais dados válidos do torneio | Os dados são aceitos | 🟢 |
| 3 | Informar `2` no campo Número máximo de equipes | O sistema aceita o valor informado | 🟢 |
| 4 | Submeter o cadastro | O torneio é criado com sucesso | 🟢 |

### Pós-Condições

- O torneio é registrado no sistema.
- O número máximo de equipes é definido como 2.

### Resultado Obtido

O sistema permitiu a criação do torneio com número máximo de equipes igual a 2.

---

## CT-TOUR-032 — Criar torneio informando número máximo de equipes maior que zero

| Campo | Descrição |
|---|---|
| **ID** | CT-TOUR-032 |
| **Título** | Validar criação de torneio com número máximo de equipes maior que zero |
| **Prioridade** | 🟡 Média |
| **Rastreabilidade** | RN05 |
| **Cenário relacionado** | CTN-TOUR-032 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à tela de criação de torneio. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Nome** | Torneio Teste 032 |
| **Modalidade** | Futebol |
| **Data de início** | 20/08/2026 |
| **Data de término** | 25/08/2026 |
| **Local** | Ourinhos |
| **Número máximo de equipes** | 100 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---|---|---|---|
| 1 | Acessar a tela de criação de torneio | A tela de criação é apresentada | 🟢 |
| 2 | Informar os demais dados válidos do torneio | Os dados são aceitos | 🟢 |
| 3 | Informar `100` no campo Número máximo de equipes | O sistema aceita o valor informado | 🟢 |
| 4 | Submeter o cadastro | O torneio é criado com sucesso | 🟢 |

### Pós-Condições

- O torneio é registrado no sistema.

### Resultado Obtido

O sistema permitiu a criação do torneio com número máximo de equipes maior que zero.

---

## CT-TOUR-033 — Tentar criar torneio informando número negativo de equipes

| Campo | Descrição |
|---|---|
| **ID** | CT-TOUR-033 |
| **Título** | Validar rejeição de número negativo de equipes |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RN05 |
| **Cenário relacionado** | CTN-TOUR-033 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à tela de criação de torneio. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Nome** | Torneio Teste 033 |
| **Modalidade** | Vôlei |
| **Data de início** | 20/08/2026 |
| **Data de término** | 25/08/2026 |
| **Local** | Ourinhos |
| **Número máximo de equipes** | -5 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---|---|---|---|
| 1 | Acessar a tela de criação de torneio | A tela de criação é apresentada | 🟢 |
| 2 | Preencher os demais campos com dados válidos | Os dados são aceitos | 🟢 |
| 3 | Informar `-5` no campo Número máximo de equipes | O sistema rejeita o valor negativo | 🟢 |
| 4 | Submeter o cadastro | O sistema impede a criação do torneio | 🟢 |

### Pós-Condições

- O torneio não é criado.

### Resultado Obtido

O sistema não permitiu a criação do torneio com número máximo de equipes negativo.

---

## CT-TOUR-034 — Tentar criar torneio informando valor não numérico

| Campo | Descrição |
|---|---|
| **ID** | CT-TOUR-034 |
| **Título** | Validar bloqueio de valor não numérico no número máximo de equipes |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RN05 |
| **Cenário relacionado** | CTN-TOUR-034 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à tela de criação de torneio. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Nome** | Torneio Teste 034 |
| **Modalidade** | Basquete |
| **Data de início** | 20/08/2026 |
| **Data de término** | 25/08/2026 |
| **Local** | Ourinhos |
| **Número máximo de equipes** | ABC |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---|---|---|---|
| 1 | Acessar a tela de criação de torneio | A tela de criação é apresentada | 🟢 |
| 2 | Preencher os demais campos com dados válidos | Os dados são aceitos | 🟢 |
| 3 | Tentar informar `ABC` no campo Número máximo de equipes | O campo bloqueia a entrada de valores não numéricos | 🟢 |
| 4 | Verificar o campo após a tentativa de entrada | O campo permanece sem aceitar caracteres não numéricos | 🟢 |

### Pós-Condições

- Nenhum valor não numérico é inserido no campo.

### Resultado Obtido

O campo bloqueou a entrada de valores não numéricos.

---

## CT-TOUR-035 — Tentar criar torneio informando número decimal de equipes

| Campo | Descrição |
|---|---|
| **ID** | CT-TOUR-035 |
| **Título** | Validar rejeição de número decimal de equipes |
| **Prioridade** | 🟡 Média |
| **Rastreabilidade** | RN05 |
| **Cenário relacionado** | CTN-TOUR-035 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à tela de criação de torneio. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Nome** | Torneio Teste 035 |
| **Modalidade** | Futebol |
| **Data de início** | 20/08/2026 |
| **Data de término** | 25/08/2026 |
| **Local** | Ourinhos |
| **Número máximo de equipes** | 2,5 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---|---|---|---|
| 1 | Acessar a tela de criação de torneio | A tela de criação é apresentada | 🟢 |
| 2 | Preencher os demais campos com dados válidos | Os dados são aceitos | 🟢 |
| 3 | Informar `2,5` no campo Número máximo de equipes | O sistema rejeita o valor decimal | 🟢 |
| 4 | Submeter o cadastro | O sistema impede a criação do torneio | 🟢 |

### Pós-Condições

- O torneio não é criado.

### Resultado Obtido

O sistema não permitiu a criação do torneio com número decimal de equipes.

---

## CT-TOUR-036 — Criar torneio informando mais de 200 caracteres

| Campo | Descrição |
|---|---|
| **ID** | CT-TOUR-036 |
| **Título** | Validar comportamento do campo Número máximo de equipes com entrada superior a 200 caracteres |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RN05 |
| **Cenário relacionado** | CTN-TOUR-036 |
| **Status** | 🔴 Reprovado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à tela de criação de torneio. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Nome** | Torneio Teste 036 |
| **Modalidade** | Futebol |
| **Data de início** | 20/08/2026 |
| **Data de término** | 25/08/2026 |
| **Local** | Ourinhos |
| **Número máximo de equipes** | Valor numérico contendo mais de 200 caracteres |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---|---|---|---|
| 1 | Acessar a tela de criação de torneio | A tela de criação é apresentada | 🟢 |
| 2 | Preencher os demais campos com dados válidos | Os dados são aceitos | 🟢 |
| 3 | Informar um valor contendo mais de 200 caracteres no campo Número máximo de equipes | O sistema deve impedir uma entrada excessivamente longa | 🔴 |
| 4 | Submeter o cadastro | O sistema deve impedir a criação e preservar a integridade do layout | 🔴 |

### Pós-Condições

- O sistema permitiu a entrada de um valor excessivamente longo.
- A interface apresentou comportamento inadequado.

### Resultado Obtido

O sistema permitiu a entrada com mais de 200 caracteres, comportamento que não deveria ocorrer.

### Observações

O comportamento foi identificado como possível defeito de validação e usabilidade.

# 🧪 Casos de Teste — Validação do Local

## CT-TOUR-037 — Criar torneio informando local válido

| Campo                   | Descrição                                                                                    |
| ----------------------- | -------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TOUR-037                                                                                  |
| **Título**              | Validar criação de torneio com local válido                                                  |
| **Prioridade**          | 🟡 Média                                                                                     |
| **Rastreabilidade**     | RF04                                                                                         |
| **Cenário relacionado** | CTN-TOUR-037                                                                                 |
| **Status**              | 🟢 Aprovado                                                                                  |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à tela de criação de torneio. |

### Dados de Teste

| Campo                        | Valor             |
| ---------------------------- | ----------------- |
| **Nome**                     | Torneio Teste 037 |
| **Modalidade**               | Futebol           |
| **Data de início**           | 20/08/2026        |
| **Data de término**          | 25/08/2026        |
| **Local**                    | Ginásio Municipal |
| **Número máximo de equipes** | 10                |

### Passos

| Passo | Ação                                         | Resultado Esperado                 | Status |
| ----- | -------------------------------------------- | ---------------------------------- | ------ |
| 1     | Acessar a tela de criação de torneio         | A tela de criação é apresentada    | 🟢     |
| 2     | Preencher os demais campos com dados válidos | Os dados são aceitos               | 🟢     |
| 3     | Informar um local válido                     | O sistema aceita o local informado | 🟢     |
| 4     | Submeter o cadastro                          | O torneio é criado com sucesso     | 🟢     |

### Pós-Condições

- O torneio é criado com o local informado.
- O torneio aparece corretamente no sistema.

### Resultado Obtido

O sistema permitiu a criação do torneio utilizando um local válido.

### Observações

O comportamento está de acordo com o esperado.

---

## CT-TOUR-038 — Criar torneio com local contendo letras e números

| Campo                   | Descrição                                                                                    |
| ----------------------- | -------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TOUR-038                                                                                  |
| **Título**              | Validar comportamento do campo Local com letras e números                                    |
| **Prioridade**          | 🟡 Média                                                                                     |
| **Rastreabilidade**     | RF04                                                                                         |
| **Cenário relacionado** | CTN-TOUR-038                                                                                 |
| **Status**              | 🟢 Aprovado                                                                                  |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à tela de criação de torneio. |

### Dados de Teste

| Campo                        | Valor             |
| ---------------------------- | ----------------- |
| **Nome**                     | Torneio Teste 038 |
| **Modalidade**               | Futebol           |
| **Data de início**           | 20/08/2026        |
| **Data de término**          | 25/08/2026        |
| **Local**                    | Ginásio 2         |
| **Número máximo de equipes** | 10                |

### Passos

| Passo | Ação                                        | Resultado Esperado                 | Status |
| ----- | ------------------------------------------- | ---------------------------------- | ------ |
| 1     | Acessar a tela de criação de torneio        | A tela de criação é apresentada    | 🟢     |
| 2     | Preencher os demais campos com dados válidos | Os dados são aceitos               | 🟢     |
| 3     | Informar um local contendo letras e números | O sistema aceita o local informado | 🟢     |
| 4     | Submeter o cadastro                         | O torneio é criado com sucesso     | 🟢     |

### Pós-Condições

- O torneio é criado com o local informado.
- O local contendo letras e números é aceito pelo sistema.

### Resultado Obtido

O sistema permitiu a criação do torneio utilizando um local contendo letras e números.

### Observações

O comportamento está de acordo com o esperado.

---

## CT-TOUR-039 — Criar torneio com local contendo caracteres especiais

| Campo                   | Descrição                                                                                    |
| ----------------------- | -------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TOUR-039                                                                                  |
| **Título**              | Validar comportamento do campo Local com caracteres especiais                                |
| **Prioridade**          | 🟡 Média                                                                                     |
| **Rastreabilidade**     | RF04                                                                                         |
| **Cenário relacionado** | CTN-TOUR-039                                                                                 |
| **Status**              | 🟢 Aprovado                                                                                  |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à tela de criação de torneio. |

### Dados de Teste

| Campo                        | Valor               |
| ---------------------------- | ------------------- |
| **Nome**                     | Torneio Teste 039   |
| **Modalidade**               | Futebol             |
| **Data de início**           | 20/08/2026          |
| **Data de término**          | 25/08/2026          |
| **Local**                    | Ginásio #1 - Centro |
| **Número máximo de equipes** | 10                  |

### Passos

| Passo | Ação                                            | Resultado Esperado                 | Status |
| ----- | ----------------------------------------------- | ---------------------------------- | ------ |
| 1     | Acessar a tela de criação de torneio            | A tela de criação é apresentada    | 🟢     |
| 2     | Preencher os demais campos com dados válidos    | Os dados são aceitos               | 🟢     |
| 3     | Informar um local contendo caracteres especiais | O sistema aceita o local informado | 🟢     |
| 4     | Submeter o cadastro                             | O torneio é criado com sucesso     | 🟢     |

### Pós-Condições

- O torneio é criado com o local informado.
- Os caracteres especiais são aceitos pelo sistema.

### Resultado Obtido

O sistema permitiu a criação do torneio utilizando um local contendo caracteres especiais.

### Observações

O comportamento está de acordo com o esperado.

---

## CT-TOUR-040 — Criar torneio com local contendo espaços no início ou no final

| Campo                   | Descrição                                                                                    |
| ----------------------- | -------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TOUR-040                                                                                  |
| **Título**              | Validar comportamento do campo Local com espaços no início ou no final                       |
| **Prioridade**          | 🔴 Alta                                                                                      |
| **Rastreabilidade**     | RF04                                                                                         |
| **Cenário relacionado** | CTN-TOUR-040                                                                                 |
| **Status**              | 🔴 Reprovado                                                                                 |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à tela de criação de torneio. |

### Dados de Teste

| Campo                        | Valor                   |
| ---------------------------- | ----------------------- |
| **Nome**                     | Torneio Teste 040       |
| **Modalidade**               | Futebol                 |
| **Data de início**           | 20/08/2026              |
| **Data de término**          | 25/08/2026              |
| **Local**                    | `  Ginásio Municipal  ` |
| **Número máximo de equipes** | 10                      |

### Passos

| Passo | Ação                                                | Resultado Esperado                                   | Status |
| ----- | --------------------------------------------------- | ---------------------------------------------------- | ------ |
| 1     | Acessar a tela de criação de torneio                | A tela de criação é apresentada                      | 🟢     |
| 2     | Preencher os demais campos com dados válidos        | Os dados são aceitos                                 | 🟢     |
| 3     | Informar um local contendo espaços nas extremidades | O sistema deve impedir espaços no início ou no final | 🔴     |
| 4     | Submeter o cadastro                                 | O sistema deve impedir a criação                     | 🔴     |

### Pós-Condições

- O sistema permitiu espaços no início ou no final do local.

### Resultado Obtido

O sistema permitiu a utilização de espaços no início ou no final do campo Local.

### Observações

O comportamento foi identificado como possível defeito de validação.

---

## CT-TOUR-041 — Criar torneio com local contendo apenas espaços

| Campo                   | Descrição                                                                                    |
| ----------------------- | -------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TOUR-041                                                                                  |
| **Título**              | Validar comportamento do campo Local preenchido somente com espaços                          |
| **Prioridade**          | 🔴 Alta                                                                                      |
| **Rastreabilidade**     | RF04                                                                                         |
| **Cenário relacionado** | CTN-TOUR-041                                                                                 |
| **Status**              | 🟢 Aprovado                                                                                  |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à tela de criação de torneio. |

### Dados de Teste

| Campo                        | Valor             |
| ---------------------------- | ----------------- |
| **Nome**                     | Torneio Teste 041 |
| **Modalidade**               | Futebol           |
| **Data de início**           | 20/08/2026        |
| **Data de término**          | 25/08/2026        |
| **Local**                    | Espaços em branco |
| **Número máximo de equipes** | 10                |

### Passos

| Passo | Ação                                    | Resultado Esperado                              | Status |
| ----- | --------------------------------------- | ----------------------------------------------- | ------ |
| 1     | Acessar a tela de criação de torneio    | A tela de criação é apresentada                 | 🟢     |
| 2     | Preencher os demais campos com dados válidos | Os dados são aceitos                            | 🟢     |
| 3     | Informar somente espaços no campo Local | O sistema deve impedir o preenchimento inválido | 🟢     |
| 4     | Submeter o cadastro                     | O sistema deve impedir a criação                | 🟢     |

### Pós-Condições

- O torneio não é criado.
- O sistema impede a utilização de apenas espaços como local.

### Resultado Obtido

O sistema impediu a criação do torneio quando o campo Local foi preenchido somente com espaços.

### Observações

O comportamento está de acordo com o esperado.

---

## CT-TOUR-042 — Criar torneio com local contendo apenas números

| Campo                   | Descrição                                                                                    |
| ----------------------- | -------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TOUR-042                                                                                  |
| **Título**              | Validar comportamento do campo Local preenchido somente com números                          |
| **Prioridade**          | 🔴 Alta                                                                                      |
| **Rastreabilidade**     | RF04                                                                                         |
| **Cenário relacionado** | CTN-TOUR-042                                                                                 |
| **Status**              | 🔴 Reprovado                                                                                 |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à tela de criação de torneio. |

### Dados de Teste

| Campo                        | Valor             |
| ---------------------------- | ----------------- |
| **Nome**                     | Torneio Teste 042 |
| **Modalidade**               | Futebol           |
| **Data de início**           | 20/08/2026        |
| **Data de término**          | 25/08/2026        |
| **Local**                    | `123456`          |
| **Número máximo de equipes** | 10                |

### Passos

| Passo | Ação                                         | Resultado Esperado                              | Status |
| ----- | -------------------------------------------- | ----------------------------------------------- | ------ |
| 1     | Acessar a tela de criação de torneio         | A tela de criação é apresentada                 | 🟢     |
| 2     | Preencher os demais campos com dados válidos | Os dados são aceitos                            | 🟢     |
| 3     | Informar somente números no campo Local      | O sistema deve impedir o preenchimento inválido | 🔴     |
| 4     | Submeter o cadastro                          | O sistema deve impedir a criação                | 🔴     |

### Pós-Condições

- O sistema permitiu a utilização de apenas números como local.

### Resultado Obtido

O sistema permitiu a criação do torneio utilizando somente números no campo Local.

### Observações

O comportamento foi identificado como possível defeito de validação.

---

## CT-TOUR-043 — Criar torneio com local contendo apenas caracteres especiais

| Campo                   | Descrição                                                                                    |
| ----------------------- | -------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TOUR-043                                                                                  |
| **Título**              | Validar comportamento do campo Local preenchido somente com caracteres especiais             |
| **Prioridade**          | 🔴 Alta                                                                                      |
| **Rastreabilidade**     | RF04                                                                                         |
| **Cenário relacionado** | CTN-TOUR-043                                                                                 |
| **Status**              | 🔴 Reprovado                                                                                 |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à tela de criação de torneio. |

### Dados de Teste

| Campo                        | Valor             |
| ---------------------------- | ----------------- |
| **Nome**                     | Torneio Teste 043 |
| **Modalidade**               | Futebol           |
| **Data de início**           | 20/08/2026        |
| **Data de término**          | 25/08/2026        |
| **Local**                    | `@#$%!`           |
| **Número máximo de equipes** | 10                |

### Passos

| Passo | Ação                                                  | Resultado Esperado                              | Status |
| ----- | ----------------------------------------------------- | ----------------------------------------------- | ------ |
| 1     | Acessar a tela de criação de torneio                  | A tela de criação é apresentada                 | 🟢     |
| 2     | Preencher os demais campos com dados válidos          | Os dados são aceitos                            | 🟢     |
| 3     | Informar somente caracteres especiais no campo Local | O sistema deve impedir o preenchimento inválido | 🔴     |
| 4     | Submeter o cadastro                                   | O sistema deve impedir a criação                | 🔴     |

### Pós-Condições

- O sistema permitiu a utilização de apenas caracteres especiais como local.

### Resultado Obtido

O sistema permitiu a criação do torneio utilizando somente caracteres especiais no campo Local.

### Observações

O comportamento foi identificado como possível defeito de validação.

---
### CT-TOUR-044 — Criar torneio com local contendo apenas um caractere

| Campo                   | Descrição                                                        |
| ----------------------- | ---------------------------------------------------------------- |
| **ID**                  | CT-TOUR-044                                                      |
| **Título**              | Validar criação de torneio com local contendo apenas um caractere |
| **Prioridade**          | 🔴 Alta                                                          |
| **Rastreabilidade**     | RF04                                                             |
| **Cenário relacionado** | CTN-TOUR-044                                                    |
| **Status**              | 🔴 Reprovado                                                     |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário autenticado com perfil **Organizador**.<br>Acesso à funcionalidade de criação de torneios. |

### Dados de Teste

| Campo                        | Valor              |
| ---------------------------- | ------------------ |
| **Nome do torneio**          | Copa ArenaCup 2026 |
| **Modalidade**               | Futebol            |
| **Data de início**           | 20/08/2026         |
| **Data de término**          | 30/08/2026         |
| **Local**                    | A                  |
| **Número máximo de equipes** | 16                 |

### Passos

| Passo | Ação                                                     | Resultado Esperado                                      | Status |
| ----- | -------------------------------------------------------- | ------------------------------------------------------- | ------ |
| 1     | Acessar a aplicação ArenaCup                             | A aplicação é apresentada                              | 🟢     |
| 2     | Realizar login com perfil Organizador                    | O sistema autentica o usuário                           | 🟢     |
| 3     | Acessar a funcionalidade **Criar Torneio**               | A tela de criação de torneio é apresentada              | 🟢     |
| 4     | Informar o nome do torneio **Copa ArenaCup 2026**        | O nome é aceito pelo sistema                             | 🟢     |
| 5     | Selecionar a modalidade **Futebol**                      | A modalidade é selecionada                              | 🟢     |
| 6     | Informar a data de início **20/08/2026**                 | A data é aceita pelo sistema                             | 🟢     |
| 7     | Informar a data de término **30/08/2026**                | A data é aceita pelo sistema                             | 🟢     |
| 8     | Informar o local contendo apenas um caractere **A**      | O sistema deve rejeitar o valor por ser menor que o limite mínimo | 🔴     |
| 9     | Informar o número máximo de equipes **16**               | O valor é aceito pelo sistema                            | 🟢     |
| 10    | Submeter a criação do torneio                            | O sistema deve impedir a criação do torneio              | 🔴     |

### Pós-Condições

- O torneio não deveria ser criado com local contendo apenas um caractere.

### Resultado Obtido

O sistema permitiu a criação do torneio utilizando um local contendo apenas um caractere.

### Observações

Comportamento identificado como possível defeito na validação do tamanho mínimo do campo **Local**.
---

## CT-TOUR-045 — Criar torneio com local contendo mais de 200 caracteres

| Campo                   | Descrição                                                                                    |
| ----------------------- | -------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TOUR-045                                                                                  |
| **Título**              | Validar comportamento do campo Local com entrada superior a 200 caracteres                   |
| **Prioridade**          | 🔴 Alta                                                                                      |
| **Rastreabilidade**     | RF04                                                                                         |
| **Cenário relacionado** | CTN-TOUR-045                                                                                 |
| **Status**              | 🔴 Reprovado                                                                                 |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário autenticado.<br>Acesso à tela de criação de torneio. |

### Dados de Teste

| Campo                        | Valor                                 |
| ---------------------------- | ------------------------------------- |
| **Nome**                     | Torneio Teste 044                     |
| **Modalidade**               | Futebol                               |
| **Data de início**           | 20/08/2026                            |
| **Data de término**          | 25/08/2026                            |
| **Local**                    | Valor contendo mais de 200 caracteres |
| **Número máximo de equipes** | 10                                    |

### Passos

| Passo | Ação                                              | Resultado Esperado                                                   | Status |
| ----- | ------------------------------------------------- | -------------------------------------------------------------------- | ------ |
| 1     | Acessar a tela de criação de torneio              | A tela de criação é apresentada                                      | 🟢     |
| 2     | Preencher os demais campos com dados válidos      | Os dados são aceitos                                                 | 🟢     |
| 3     | Informar um local contendo mais de 200 caracteres | O sistema deve impedir uma entrada excessivamente longa             | 🔴     |
| 4     | Submeter o cadastro                               | O sistema deve impedir a criação e preservar a integridade do layout | 🔴     |

### Pós-Condições

- O sistema permitiu a entrada de um local com mais de 200 caracteres.
- A interface apresentou comportamento inadequado.

### Resultado Obtido

O sistema permitiu a entrada de um local com mais de 200 caracteres e o comportamento apresentado não deveria ocorrer.

### Observações

O comportamento foi identificado como possível defeito de validação e usabilidade.

# 🔐 Permissão para Criação de Torneios
## CT-TOUR-046 — Organizador autenticado acessa a funcionalidade de criação de torneios

| Campo                   | Descrição                                                                 |
| ----------------------- | ------------------------------------------------------------------------- |
| **ID**                  | CT-TOUR-046                                                               |
| **Título**              | Validar acesso de organizador autenticado à funcionalidade de criação de torneios |
| **Prioridade**          | 🔴 Alta                                                                   |
| **Rastreabilidade**     | RN06                                                                      |
| **Cenário relacionado** | CTN-TOUR-046                                                              |
| **Status**              | 🟢 Aprovado                                                               |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário autenticado com perfil **Organizador**. |

### Dados de Teste

| Campo | Valor |
| --- | --- |
| **Perfil do usuário** | Organizador |
| **Estado da sessão** | Autenticado |

### Passos

| Passo | Ação | Resultado Esperado | Status |
| --- | --- | --- | --- |
| 1 | Realizar login com um usuário do perfil Organizador | Login realizado com sucesso | 🟢 |
| 2 | Acessar o menu de torneios | O menu é apresentado | 🟢 |
| 3 | Selecionar a opção **Criar torneio** | A tela de criação de torneio é apresentada | 🟢 |

### Pós-Condições

- O organizador permanece autenticado.
- A funcionalidade de criação permanece acessível.

### Resultado Obtido

O organizador conseguiu acessar normalmente a funcionalidade de criação de torneios.

### Observações

A funcionalidade está disponível para usuários com perfil Organizador, conforme esperado.

---

## CT-TOUR-047 — Participante autenticado tenta acessar a funcionalidade de criação de torneios

| Campo                   | Descrição                                                                 |
| ----------------------- | ------------------------------------------------------------------------- |
| **ID**                  | CT-TOUR-047                                                               |
| **Título**              | Validar restrição de acesso de participante autenticado à criação de torneios |
| **Prioridade**          | 🔴 Alta                                                                   |
| **Rastreabilidade**     | RN06                                                                      |
| **Cenário relacionado** | CTN-TOUR-047                                                              |
| **Status**              | 🟢 Aprovado                                                               |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário autenticado com perfil **Participante**. |

### Dados de Teste

| Campo | Valor |
| --- | --- |
| **Perfil do usuário** | Participante |
| **Estado da sessão** | Autenticado |

### Passos

| Passo | Ação | Resultado Esperado | Status |
| --- | --- | --- | --- |
| 1 | Realizar login com um usuário do perfil Participante | Login realizado com sucesso | 🟢 |
| 2 | Verificar o menu da aplicação | A opção **Criar torneio** não deve estar disponível | 🟢 |
| 3 | Confirmar a ausência da funcionalidade | O participante não deve conseguir acessar a criação de torneios | 🟢 |

### Pós-Condições

- O participante permanece autenticado.
- Nenhum torneio é criado.

### Resultado Obtido

A opção de criação de torneios não é exibida para usuários com perfil Participante.

### Observações

O sistema restringe corretamente a funcionalidade de criação apenas para organizadores.

---

## CT-TOUR-048 — Usuário não autenticado tenta acessar a funcionalidade de criação de torneios

| Campo                   | Descrição                                                                 |
| ----------------------- | ------------------------------------------------------------------------- |
| **ID**                  | CT-TOUR-048                                                               |
| **Título**              | Validar restrição de acesso de usuário não autenticado à criação de torneios |
| **Prioridade**          | 🔴 Alta                                                                   |
| **Rastreabilidade**     | RN06                                                                      |
| **Cenário relacionado** | CTN-TOUR-048                                                              |
| **Status**              | 🟢 Aprovado                                                               |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário **não autenticado**. |

### Dados de Teste

| Campo | Valor |
| --- | --- |
| **Perfil do usuário** | Não autenticado |
| **Estado da sessão** | Encerrada |

### Passos

| Passo | Ação | Resultado Esperado | Status |
| --- | --- | --- | --- |
| 1 | Acessar a aplicação sem realizar login | O usuário permanece não autenticado | 🟢 |
| 2 | Verificar se existe acesso à funcionalidade de criação de torneios | A funcionalidade não deve estar disponível | 🟢 |
| 3 | Confirmar o comportamento da aplicação | Apenas usuários organizadores autenticados podem criar torneios | 🟢 |

### Pós-Condições

- O usuário continua não autenticado.
- A funcionalidade de criação permanece inacessível.

### Resultado Obtido

O usuário não autenticado não possui acesso à funcionalidade de criação de torneios.

### Observações

O sistema restringe corretamente a funcionalidade apenas para usuários organizadores autenticados, conforme definido na RN06.

# 🧪 Casos de Teste — Editar Torneio

## CT-TOUR-049 — Organizador editar informações de um torneio antes do início da competição

| Campo                   | Descrição                                                                                              |
| ----------------------- | ------------------------------------------------------------------------------------------------------ |
| **ID**                  | CT-TOUR-049                                                                                            |
| **Título**              | Validar edição das informações de um torneio antes do início da competição                             |
| **Prioridade**          | 🟡 Média                                                                                               |
| **Rastreabilidade**     | RF05                                                                                                   |
| **Cenário relacionado** | CTN-TOUR-049                                                                                            |
| **Status**              | 🟢 Aprovado                                                                                            |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário organizador autenticado.<br>Torneio cadastrado e ainda não iniciado. |

### Dados de Teste

| Campo                        | Valor inicial          | Valor para edição       |
| ---------------------------- | ---------------------- | ----------------------- |
| **Nome**                     | Torneio Teste 049      | Torneio Atualizado 049  |
| **Modalidade**               | Futebol                | Vôlei                   |
| **Data de início**           | 20/08/2026             | 21/08/2026              |
| **Data de término**          | 25/08/2026             | 26/08/2026              |
| **Local**                    | Ginásio Municipal      | Ginásio Central          |
| **Número máximo de equipes** | 10                     | 12                      |

### Passos

| Passo | Ação                                                        | Resultado Esperado                                      | Status |
| ----- | ----------------------------------------------------------- | ------------------------------------------------------- | ------ |
| 1     | Acessar a tela de torneios                                  | A lista de torneios é apresentada                       | 🟢     |
| 2     | Selecionar um torneio que ainda não foi iniciado            | As informações do torneio são apresentadas              | 🟢     |
| 3     | Acessar a opção de edição                                   | A tela de edição é apresentada                           | 🟢     |
| 4     | Alterar as informações do torneio                           | Os novos dados são aceitos                               | 🟢     |
| 5     | Salvar as alterações                                        | As alterações são salvas com sucesso                     | 🟢     |
| 6     | Consultar novamente o torneio                               | As informações atualizadas são apresentadas corretamente | 🟢     |

### Pós-Condições

- As informações do torneio são atualizadas.
- O torneio permanece disponível com os novos dados.

### Resultado Obtido

O organizador conseguiu editar as informações do torneio antes do início da competição e as alterações foram salvas corretamente.

### Observações

O comportamento está de acordo com o esperado.

---

## CT-TOUR-050 — Editar nome do torneio antes do início da competição

| Campo                   | Descrição                                                                                              |
| ----------------------- | ------------------------------------------------------------------------------------------------------ |
| **ID**                  | CT-TOUR-050                                                                                            |
| **Título**              | Validar edição do nome do torneio antes do início da competição                                        |
| **Prioridade**          | 🟡 Média                                                                                               |
| **Rastreabilidade**     | RF05                                                                                                   |
| **Cenário relacionado** | CTN-TOUR-050                                                                                            |
| **Status**              | 🟢 Aprovado                                                                                            |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário organizador autenticado.<br>Torneio ainda não iniciado. |

### Dados de Teste

| Campo                        | Valor                   |
| ---------------------------- | ----------------------- |
| **Nome atual**               | Torneio Teste 050       |
| **Novo nome**                | Torneio Atualizado 050  |
| **Modalidade**               | Futebol                 |
| **Data de início**           | 20/08/2026              |
| **Data de término**          | 25/08/2026              |
| **Local**                    | Ginásio Municipal       |
| **Número máximo de equipes** | 10                      |

### Passos

| Passo | Ação                                              | Resultado Esperado                           | Status |
| ----- | ------------------------------------------------- | -------------------------------------------- | ------ |
| 1     | Acessar o torneio antes do início da competição  | Os dados do torneio são apresentados         | 🟢     |
| 2     | Acessar a opção de edição                        | A tela de edição é apresentada               | 🟢     |
| 3     | Alterar o nome do torneio                        | O novo nome é aceito                          | 🟢     |
| 4     | Salvar as alterações                             | O sistema salva a alteração                  | 🟢     |
| 5     | Consultar o torneio                              | O novo nome é apresentado corretamente        | 🟢     |

### Pós-Condições

- O nome do torneio permanece atualizado.

### Resultado Obtido

O nome do torneio foi alterado e apresentado corretamente após o salvamento.

### Observações

O comportamento está de acordo com o esperado.

---

## CT-TOUR-051 — Editar modalidade do torneio antes do início da competição

| Campo                   | Descrição                                                                                              |
| ----------------------- | ------------------------------------------------------------------------------------------------------ |
| **ID**                  | CT-TOUR-051                                                                                            |
| **Título**              | Validar edição da modalidade do torneio antes do início da competição                                 |
| **Prioridade**          | 🟡 Média                                                                                               |
| **Rastreabilidade**     | RF05                                                                                                   |
| **Cenário relacionado** | CTN-TOUR-051                                                                                            |
| **Status**              | 🟢 Aprovado                                                                                            |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário organizador autenticado.<br>Torneio ainda não iniciado. |

### Dados de Teste

| Campo                        | Valor                   |
| ---------------------------- | ----------------------- |
| **Nome**                     | Torneio Teste 051       |
| **Modalidade atual**         | Futebol                 |
| **Nova modalidade**          | Basquete                |
| **Data de início**           | 20/08/2026              |
| **Data de término**          | 25/08/2026              |
| **Local**                    | Ginásio Municipal       |
| **Número máximo de equipes** | 10                      |

### Passos

| Passo | Ação                                              | Resultado Esperado                           | Status |
| ----- | ------------------------------------------------- | -------------------------------------------- | ------ |
| 1     | Acessar o torneio antes do início da competição  | Os dados do torneio são apresentados         | 🟢     |
| 2     | Acessar a opção de edição                        | A tela de edição é apresentada               | 🟢     |
| 3     | Alterar a modalidade do torneio                  | A nova modalidade é aceita                   | 🟢     |
| 4     | Salvar as alterações                             | O sistema salva a alteração                  | 🟢     |
| 5     | Consultar o torneio                              | A nova modalidade é apresentada corretamente | 🟢     |

### Pós-Condições

- A modalidade do torneio permanece atualizada.

### Resultado Obtido

A modalidade do torneio foi alterada e apresentada corretamente após o salvamento.

### Observações

O comportamento está de acordo com o esperado.

---

## CT-TOUR-052 — Editar data de início antes do início da competição

| Campo                   | Descrição                                                                                              |
| ----------------------- | ------------------------------------------------------------------------------------------------------ |
| **ID**                  | CT-TOUR-052                                                                                            |
| **Título**              | Validar edição da data de início antes do início da competição                                         |
| **Prioridade**          | 🟡 Média                                                                                               |
| **Rastreabilidade**     | RF05                                                                                                   |
| **Cenário relacionado** | CTN-TOUR-052                                                                                            |
| **Status**              | 🟢 Aprovado                                                                                            |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário organizador autenticado.<br>Torneio ainda não iniciado. |

### Dados de Teste

| Campo                        | Valor                   |
| ---------------------------- | ----------------------- |
| **Nome**                     | Torneio Teste 052       |
| **Modalidade**               | Futebol                 |
| **Data de início atual**     | 20/08/2026              |
| **Nova data de início**      | 21/08/2026              |
| **Data de término**          | 25/08/2026              |
| **Local**                    | Ginásio Municipal       |
| **Número máximo de equipes** | 10                      |

### Passos

| Passo | Ação                                              | Resultado Esperado                           | Status |
| ----- | ------------------------------------------------- | -------------------------------------------- | ------ |
| 1     | Acessar o torneio antes do início da competição  | Os dados do torneio são apresentados         | 🟢     |
| 2     | Acessar a opção de edição                        | A tela de edição é apresentada               | 🟢     |
| 3     | Alterar a data de início                        | A nova data é aceita                          | 🟢     |
| 4     | Salvar as alterações                             | O sistema salva a alteração                  | 🟢     |
| 5     | Consultar o torneio                              | A nova data de início é apresentada          | 🟢     |

### Pós-Condições

- A data de início do torneio permanece atualizada.

### Resultado Obtido

A data de início foi alterada e apresentada corretamente após o salvamento.

### Observações

O comportamento está de acordo com o esperado.

---

## CT-TOUR-053 — Editar data de término antes do início da competição

| Campo                   | Descrição                                                                                              |
| ----------------------- | ------------------------------------------------------------------------------------------------------ |
| **ID**                  | CT-TOUR-053                                                                                            |
| **Título**              | Validar edição da data de término antes do início da competição                                        |
| **Prioridade**          | 🟡 Média                                                                                               |
| **Rastreabilidade**     | RF05                                                                                                   |
| **Cenário relacionado** | CTN-TOUR-053                                                                                            |
| **Status**              | 🟢 Aprovado                                                                                            |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário organizador autenticado.<br>Torneio ainda não iniciado. |

### Dados de Teste

| Campo                        | Valor                   |
| ---------------------------- | ----------------------- |
| **Nome**                     | Torneio Teste 053       |
| **Modalidade**               | Futebol                 |
| **Data de início**           | 20/08/2026              |
| **Data de término atual**    | 25/08/2026              |
| **Nova data de término**     | 26/08/2026              |
| **Local**                    | Ginásio Municipal       |
| **Número máximo de equipes** | 10                      |

### Passos

| Passo | Ação                                              | Resultado Esperado                           | Status |
| ----- | ------------------------------------------------- | -------------------------------------------- | ------ |
| 1     | Acessar o torneio antes do início da competição  | Os dados do torneio são apresentados         | 🟢     |
| 2     | Acessar a opção de edição                        | A tela de edição é apresentada               | 🟢     |
| 3     | Alterar a data de término                        | A nova data é aceita                          | 🟢     |
| 4     | Salvar as alterações                             | O sistema salva a alteração                  | 🟢     |
| 5     | Consultar o torneio                              | A nova data de término é apresentada         | 🟢     |

### Pós-Condições

- A data de término do torneio permanece atualizada.

### Resultado Obtido

A data de término foi alterada e apresentada corretamente após o salvamento.

### Observações

O comportamento está de acordo com o esperado.

---

## CT-TOUR-054 — Editar local antes do início da competição

| Campo                   | Descrição                                                                                              |
| ----------------------- | ------------------------------------------------------------------------------------------------------ |
| **ID**                  | CT-TOUR-054                                                                                            |
| **Título**              | Validar edição do local antes do início da competição                                                  |
| **Prioridade**          | 🟡 Média                                                                                               |
| **Rastreabilidade**     | RF05                                                                                                   |
| **Cenário relacionado** | CTN-TOUR-054                                                                                            |
| **Status**              | 🟢 Aprovado                                                                                            |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário organizador autenticado.<br>Torneio ainda não iniciado. |

### Dados de Teste

| Campo                        | Valor                   |
| ---------------------------- | ----------------------- |
| **Nome**                     | Torneio Teste 054       |
| **Modalidade**               | Futebol                 |
| **Data de início**           | 20/08/2026              |
| **Data de término**          | 25/08/2026              |
| **Local atual**              | Ginásio Municipal       |
| **Novo local**               | Ginásio Central         |
| **Número máximo de equipes** | 10                      |

### Passos

| Passo | Ação                                              | Resultado Esperado                           | Status |
| ----- | ------------------------------------------------- | -------------------------------------------- | ------ |
| 1     | Acessar o torneio antes do início da competição  | Os dados do torneio são apresentados         | 🟢     |
| 2     | Acessar a opção de edição                        | A tela de edição é apresentada               | 🟢     |
| 3     | Alterar o local do torneio                       | O novo local é aceito                         | 🟢     |
| 4     | Salvar as alterações                             | O sistema salva a alteração                  | 🟢     |
| 5     | Consultar o torneio                              | O novo local é apresentado corretamente       | 🟢     |

### Pós-Condições

- O local do torneio permanece atualizado.

### Resultado Obtido

O local foi alterado e apresentado corretamente após o salvamento.

### Observações

O comportamento está de acordo com o esperado.

---

## CT-TOUR-055 — Editar número máximo de equipes antes do início da competição

| Campo                   | Descrição                                                                                              |
| ----------------------- | ------------------------------------------------------------------------------------------------------ |
| **ID**                  | CT-TOUR-055                                                                                            |
| **Título**              | Validar edição do número máximo de equipes antes do início da competição                              |
| **Prioridade**          | 🟡 Média                                                                                               |
| **Rastreabilidade**     | RF05                                                                                                   |
| **Cenário relacionado** | CTN-TOUR-055                                                                                            |
| **Status**              | 🟢 Aprovado                                                                                            |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário organizador autenticado.<br>Torneio ainda não iniciado. |

### Dados de Teste

| Campo                        | Valor                   |
| ---------------------------- | ----------------------- |
| **Nome**                     | Torneio Teste 055       |
| **Modalidade**               | Futebol                 |
| **Data de início**           | 20/08/2026              |
| **Data de término**          | 25/08/2026              |
| **Local**                    | Ginásio Municipal       |
| **Número máximo atual**      | 10                      |
| **Novo número máximo**       | 12                      |

### Passos

| Passo | Ação                                              | Resultado Esperado                           | Status |
| ----- | ------------------------------------------------- | -------------------------------------------- | ------ |
| 1     | Acessar o torneio antes do início da competição  | Os dados do torneio são apresentados         | 🟢     |
| 2     | Acessar a opção de edição                        | A tela de edição é apresentada               | 🟢     |
| 3     | Alterar o número máximo de equipes               | O novo valor é aceito                         | 🟢     |
| 4     | Salvar as alterações                             | O sistema salva a alteração                  | 🟢     |
| 5     | Consultar o torneio                              | O novo limite de equipes é apresentado       | 🟢     |

### Pós-Condições

- O número máximo de equipes permanece atualizado.

### Resultado Obtido

O número máximo de equipes foi alterado e apresentado corretamente após o salvamento.

### Observações

O comportamento está de acordo com o esperado.

# 🧪 Casos de Teste — Validação da Edição do Torneio

## CT-TOUR-056 — Tentar editar torneio após seu início

| Campo                   | Descrição                                                                                              |
| ----------------------- | ------------------------------------------------------------------------------------------------------ |
| **ID**                  | CT-TOUR-056                                                                                            |
| **Título**              | Validar bloqueio da edição de torneio após seu início                                                  |
| **Prioridade**          | 🟡 Média                                                                                               |
| **Rastreabilidade**     | RN07                                                                                                   |
| **Cenário relacionado** | CTN-TOUR-056                                                                                           |
| **Status**              | 🟢 Aprovado                                                                                            |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário organizador autenticado.<br>Torneio já iniciado.             |

### Dados de Teste

| Campo                        | Valor             |
| ---------------------------- | ----------------- |
| **Nome**                     | Torneio Teste 056 |
| **Modalidade**               | Futebol           |
| **Data de início**           | Data anterior     |
| **Data de término**          | Data posterior    |
| **Local**                    | Ginásio Municipal |
| **Número máximo de equipes** | 10                |
| **Status do torneio**        | Em andamento      |

### Passos

| Passo | Ação                                          | Resultado Esperado                                             | Status |
| ----- | --------------------------------------------- | -------------------------------------------------------------- | ------ |
| 1     | Acessar o sistema com um usuário organizador | O usuário é autenticado com sucesso                            | 🟢     |
| 2     | Acessar a área de gerenciamento de torneios  | Os torneios disponíveis são apresentados                       | 🟢     |
| 3     | Localizar um torneio já iniciado              | O torneio é apresentado como em andamento                      | 🟢     |
| 4     | Clicar na opção **Editar** do torneio         | O sistema deve impedir a edição do torneio                     | 🟢     |
| 5     | Verificar a mensagem apresentada              | O sistema deve informar que torneios iniciados não podem ser alterados | 🟢     |

### Pós-Condições

- O torneio permanece sem alterações.
- As configurações principais continuam bloqueadas para edição.

### Resultado Obtido

Ao tentar editar um torneio já iniciado, o sistema bloqueou corretamente a edição e apresentou a mensagem:

> **"Torneios iniciados não podem ser alterados."**

### Observações

O comportamento de bloqueio está de acordo com a RN07.

A mesma mensagem também é apresentada quando se tenta editar um torneio **já encerrado**. Nesse caso, o bloqueio continua correto, porém a mensagem não diferencia adequadamente o estado de torneio em andamento do estado de torneio encerrado.

Essa observação não caracteriza falha no bloqueio da edição, podendo ser considerada uma oportunidade de melhoria na mensagem apresentada ao usuário.

# 🧪 Casos de Teste — Encerramento do Torneio

## CT-TOUR-057 — Organizador encerra um torneio existente

| Campo                   | Descrição                                                                                         |
| ----------------------- | ------------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TOUR-057                                                                                       |
| **Título**              | Validar encerramento de torneio existente por um organizador                                     |
| **Prioridade**          | 🔴 Alta                                                                                            |
| **Rastreabilidade**     | RF06                                                                                              |
| **Cenário relacionado** | CTN-TOUR-057                                                                                      |
| **Status**              | 🟢 Aprovado                                                                                        |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário organizador autenticado.<br>Torneio existente e em andamento. |

### Dados de Teste

| Campo                        | Valor             |
| ---------------------------- | ----------------- |
| **Nome**                     | Torneio Teste 057 |
| **Modalidade**               | Futebol           |
| **Data de início**           | Data anterior     |
| **Data de término**          | Data posterior    |
| **Local**                    | Ginásio Municipal |
| **Número máximo de equipes** | 10                |
| **Status do torneio**        | Em andamento      |

### Passos

| Passo | Ação                                             | Resultado Esperado                                  | Status |
| ----- | ------------------------------------------------ | --------------------------------------------------- | ------ |
| 1     | Acessar o sistema com um usuário organizador    | O usuário é autenticado com sucesso                 | 🟢     |
| 2     | Acessar a área de gerenciamento de torneios     | Os torneios disponíveis são apresentados            | 🟢     |
| 3     | Localizar um torneio existente em andamento     | O torneio é apresentado corretamente                | 🟢     |
| 4     | Clicar na opção **Encerrar** do torneio         | O sistema permite iniciar o encerramento             | 🟢     |
| 5     | Confirmar o encerramento do torneio              | O torneio é encerrado com sucesso                    | 🟢     |

### Pós-Condições

- O torneio passa para o estado de encerrado.
- O torneio permanece disponível no sistema com seu novo estado.

### Resultado Obtido

O sistema permitiu que o organizador encerrasse o torneio existente e atualizou corretamente seu estado para **encerrado**.

### Observações

O comportamento está de acordo com o requisito RF06.


## CT-TOUR-058 — Tentar encerrar um torneio inexistente

| Campo                   | Descrição                                                                                         |
| ----------------------- | ------------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TOUR-058                                                                                       |
| **Título**              | Validar comportamento ao tentar encerrar um torneio inexistente                                  |
| **Prioridade**          | 🟡 Média                                                                                          |
| **Rastreabilidade**     | RF06                                                                                              |
| **Cenário relacionado** | CTN-TOUR-058                                                                                      |
| **Status**              | 🟢 Aprovado                                                                                        |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário organizador autenticado.<br>Não existir um torneio correspondente ao identificador informado. |

### Dados de Teste

| Campo            | Valor                    |
| ---------------- | ------------------------ |
| **Torneio**      | Torneio inexistente      |
| **Identificador** | Identificador inexistente |

### Passos

| Passo | Ação                                                | Resultado Esperado                                      | Status |
| ----- | --------------------------------------------------- | ------------------------------------------------------- | ------ |
| 1     | Acessar o sistema com um usuário organizador       | O usuário é autenticado com sucesso                     | 🟢     |
| 2     | Acessar a área de gerenciamento de torneios        | Os torneios disponíveis são apresentados                | 🟢     |
| 3     | Procurar um torneio inexistente                    | O torneio inexistente não é apresentado                 | 🟢     |
| 4     | Tentar acessar a opção de encerramento do torneio  | O sistema não disponibiliza a opção para o torneio      | 🟢     |

### Pós-Condições

- Nenhum torneio é alterado.
- Nenhuma operação de encerramento é realizada.

### Resultado Obtido

Não foi possível realizar a tentativa de encerramento de um torneio inexistente, pois o sistema não disponibiliza um torneio inexistente para seleção ou encerramento.

### Observações

O comportamento está de acordo com o esperado para a aplicação.


## CT-TOUR-059 — Tentar encerrar um torneio já encerrado

| Campo                   | Descrição                                                                                         |
| ----------------------- | ------------------------------------------------------------------------------------------------- |
| **ID**                  | CT-TOUR-059                                                                                       |
| **Título**              | Validar disponibilidade da opção de encerramento após o torneio já estar encerrado                |
| **Prioridade**          | 🔴 Alta                                                                                            |
| **Rastreabilidade**     | RF06                                                                                              |
| **Cenário relacionado** | CTN-TOUR-059                                                                                      |
| **Status**              | 🔴 Reprovado                                                                                       |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário organizador autenticado.<br>Torneio já encerrado.         |

### Dados de Teste

| Campo                        | Valor                 |
| ---------------------------- | --------------------- |
| **Nome**                     | Torneio Teste 059     |
| **Modalidade**               | Futebol               |
| **Data de início**           | Data anterior         |
| **Data de término**          | Data anterior         |
| **Local**                    | Ginásio Municipal     |
| **Número máximo de equipes** | 10                    |
| **Status do torneio**        | Encerrado             |

### Passos

| Passo | Ação                                             | Resultado Esperado                                      | Status |
| ----- | ------------------------------------------------ | ------------------------------------------------------- | ------ |
| 1     | Acessar o sistema com um usuário organizador    | O usuário é autenticado com sucesso                     | 🟢     |
| 2     | Acessar a área de gerenciamento de torneios     | Os torneios disponíveis são apresentados                | 🟢     |
| 3     | Localizar um torneio já encerrado                | O torneio é apresentado como encerrado                  | 🟢     |
| 4     | Verificar as ações disponíveis para o torneio    | A opção **Encerrar** não deve ser apresentada           | 🔴     |

### Pós-Condições

- O torneio permanece encerrado.
- Nenhuma nova ação de encerramento deveria estar disponível.

### Resultado Obtido

Mesmo após o torneio estar encerrado, o botão **Encerrar** continua sendo apresentado na interface.

### Observações

O comportamento não está de acordo com o esperado, pois um torneio que já se encontra encerrado não deveria disponibilizar novamente a opção de encerramento.

O comportamento pode permitir uma operação inválida e representa uma inconsistência no controle de estado da funcionalidade.