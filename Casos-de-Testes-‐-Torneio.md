# 🧪 Casos de Teste — Torneios

## 🏆 ArenaCup — Sistema Web de Gerenciamento de Torneios

### 📌 Informações do documento

| Informação | Detalhe |
|---|---|
| **Projeto** | ArenaCup |
| **Documento** | Casos de Teste — Torneios |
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

# 🏟️ Torneios
# 🧪 Casos de Teste — Torneios

## 🏆 ArenaCup — Sistema Web de Gerenciamento de Torneios

### 📌 Informações do documento

| Informação | Detalhe |
| --- | --- |
| **Projeto** | ArenaCup |
| **Documento** | Casos de Teste — Torneios |
| **Base** | ISO/IEC/IEEE 29119-3 |
| **Versão** | 1.0 |
| **Data** | 12/08/2026 |
| **Responsável** | Lúcia Helena de Melo Rosa |

---

## 📊 Legenda de Status

| Status | Significado |
| --- | --- |
| ⚪ **Não Executado** | Caso de teste ainda não foi executado |
| 🔵 **Em Execução** | Caso de teste está sendo executado |
| 🟢 **Aprovado** | Resultado obtido está de acordo com o resultado esperado |
| 🔴 **Reprovado** | Resultado obtido é diferente do resultado esperado |
| 🟡 **Bloqueado** | Execução não pode ser concluída devido a algum impedimento |

---

# 🏟️ Gerenciamento de Torneios

## CT-TOUR-001 — Criar torneio informando todos os dados válidos

| Campo | Descrição |
| --- | --- |
| **ID** | CT-TOUR-001 |
| **Título** | Criar torneio informando todos os dados válidos |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF04 |
| **Cenário relacionado** | CTN-TOUR-001 |
| **Status** | ⚪ Não Executado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Usuário autenticado com permissão para criar torneios.<br>Acesso à tela de criação de torneio. |

### Dados de Teste

| Campo | Valor |
| --- | --- |
| **Nome do torneio** | Copa ArenaCup 2026 |
| **Modalidade** | Futebol |
| **Data de início** | 20/08/2026 |
| **Data de término** | 30/08/2026 |
| **Local** | Arena Municipal |
| **Número máximo de equipes** | 16 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
| --- | --- | --- | --- |
| 1 | Acessar a aplicação ArenaCup | A aplicação é apresentada corretamente | ⚪ |
| 2 | Realizar login com usuário autorizado | O usuário é autenticado com sucesso | ⚪ |
| 3 | Acessar a área de gerenciamento de torneios | A área de gerenciamento de torneios é apresentada | ⚪ |
| 4 | Acessar a tela de criação de torneio | O formulário de criação de torneio é apresentado | ⚪ |
| 5 | Informar o nome "Copa ArenaCup 2026" | O nome é aceito pelo sistema | ⚪ |
| 6 | Selecionar a modalidade "Futebol" | A modalidade é selecionada corretamente | ⚪ |
| 7 | Informar a data de início "20/08/2026" | A data de início é aceita pelo sistema | ⚪ |
| 8 | Informar a data de término "30/08/2026" | A data de término é aceita pelo sistema | ⚪ |
| 9 | Informar o local "Arena Municipal" | O local é aceito pelo sistema | ⚪ |
| 10 | Informar o número máximo de equipes "16" | O valor é aceito pelo sistema | ⚪ |
| 11 | Submeter o cadastro do torneio | O sistema cria o torneio com sucesso | ⚪ |

### Pós-Condições

- O torneio é cadastrado no sistema.
- O torneio fica disponível na área de gerenciamento.
- As informações cadastradas permanecem associadas ao torneio.

### Resultado Obtido

Não executado.

### Observações

Validar se todas as informações fornecidas permanecem corretamente associadas ao torneio após a criação.

---

## CT-TOUR-002 — Criar torneio sem informar o nome

| Campo | Descrição |
| --- | --- |
| **ID** | CT-TOUR-002 |
| **Título** | Validar obrigatoriedade do campo Nome do torneio |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF04 |
| **Cenário relacionado** | CTN-TOUR-002 |
| **Status** | ⚪ Não Executado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Usuário autenticado com permissão para criar torneios.<br>Acesso à tela de criação de torneio. |

### Dados de Teste

| Campo | Valor |
| --- | --- |
| **Nome do torneio** | *(vazio)* |
| **Modalidade** | Vôlei |
| **Data de início** | 05/09/2026 |
| **Data de término** | 15/09/2026 |
| **Local** | Ginásio Municipal |
| **Número máximo de equipes** | 8 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
| --- | --- | --- | --- |
| 1 | Acessar a aplicação ArenaCup | A aplicação é apresentada corretamente | ⚪ |
| 2 | Acessar a área de gerenciamento de torneios | A área de torneios é apresentada | ⚪ |
| 3 | Acessar a tela de criação de torneio | O formulário de criação é apresentado | ⚪ |
| 4 | Deixar o campo Nome vazio | O campo permanece sem preenchimento | ⚪ |
| 5 | Selecionar a modalidade "Vôlei" | A modalidade é selecionada | ⚪ |
| 6 | Informar a data de início "05/09/2026" | A data é aceita pelo sistema | ⚪ |
| 7 | Informar a data de término "15/09/2026" | A data é aceita pelo sistema | ⚪ |
| 8 | Informar o local "Ginásio Municipal" | O local é aceito pelo sistema | ⚪ |
| 9 | Informar o número máximo de equipes "8" | O valor é aceito pelo sistema | ⚪ |
| 10 | Submeter o cadastro | O sistema impede o cadastro e informa que o Nome é obrigatório | ⚪ |

### Pós-Condições

- O torneio não é cadastrado.
- Nenhum torneio sem nome é criado.

### Resultado Obtido

Não executado.

### Observações

Validar se o sistema realiza a validação de obrigatoriedade do campo Nome.

---

## CT-TOUR-003 — Criar torneio sem selecionar a modalidade

| Campo | Descrição |
| --- | --- |
| **ID** | CT-TOUR-003 |
| **Título** | Validar obrigatoriedade da modalidade do torneio |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF04 |
| **Cenário relacionado** | CTN-TOUR-003 |
| **Status** | ⚪ Não Executado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Usuário autenticado com permissão para criar torneios.<br>Acesso à tela de criação de torneio. |

### Dados de Teste

| Campo | Valor |
| --- | --- |
| **Nome do torneio** | Liga Arena 2026 |
| **Modalidade** | *(não selecionada)* |
| **Data de início** | 10/09/2026 |
| **Data de término** | 20/09/2026 |
| **Local** | Arena Central |
| **Número máximo de equipes** | 12 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
| --- | --- | --- | --- |
| 1 | Acessar a aplicação ArenaCup | A aplicação é apresentada corretamente | ⚪ |
| 2 | Acessar a área de gerenciamento de torneios | A área de torneios é apresentada | ⚪ |
| 3 | Acessar a tela de criação de torneio | O formulário de criação é apresentado | ⚪ |
| 4 | Informar o nome "Liga Arena 2026" | O nome é aceito pelo sistema | ⚪ |
| 5 | Não selecionar nenhuma modalidade | Nenhuma modalidade permanece selecionada | ⚪ |
| 6 | Informar a data de início "10/09/2026" | A data é aceita pelo sistema | ⚪ |
| 7 | Informar a data de término "20/09/2026" | A data é aceita pelo sistema | ⚪ |
| 8 | Informar o local "Arena Central" | O local é aceito pelo sistema | ⚪ |
| 9 | Informar o número máximo de equipes "12" | O valor é aceito pelo sistema | ⚪ |
| 10 | Submeter o cadastro | O sistema impede o cadastro e informa que a modalidade é obrigatória | ⚪ |

### Pós-Condições

- O torneio não é cadastrado.

### Resultado Obtido

Não executado.

### Observações

Validar a obrigatoriedade da seleção de uma modalidade.

---

## CT-TOUR-004 — Criar torneio sem informar a data de início

| Campo | Descrição |
| --- | --- |
| **ID** | CT-TOUR-004 |
| **Título** | Validar obrigatoriedade da data de início |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF04 |
| **Cenário relacionado** | CTN-TOUR-004 |
| **Status** | ⚪ Não Executado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Usuário autenticado com permissão para criar torneios.<br>Acesso à tela de criação de torneio. |

### Dados de Teste

| Campo | Valor |
| --- | --- |
| **Nome do torneio** | Campeonato Municipal |
| **Modalidade** | Basquete |
| **Data de início** | *(vazio)* |
| **Data de término** | 25/09/2026 |
| **Local** | Quadra Municipal |
| **Número máximo de equipes** | 10 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
| --- | --- | --- | --- |
| 1 | Acessar a aplicação ArenaCup | A aplicação é apresentada corretamente | ⚪ |
| 2 | Acessar a área de gerenciamento de torneios | A área de torneios é apresentada | ⚪ |
| 3 | Acessar a tela de criação de torneio | O formulário de criação é apresentado | ⚪ |
| 4 | Informar o nome "Campeonato Municipal" | O nome é aceito pelo sistema | ⚪ |
| 5 | Selecionar a modalidade "Basquete" | A modalidade é selecionada | ⚪ |
| 6 | Deixar a data de início vazia | O campo permanece sem preenchimento | ⚪ |
| 7 | Informar a data de término "25/09/2026" | A data é aceita pelo sistema | ⚪ |
| 8 | Informar o local "Quadra Municipal" | O local é aceito pelo sistema | ⚪ |
| 9 | Informar o número máximo de equipes "10" | O valor é aceito pelo sistema | ⚪ |
| 10 | Submeter o cadastro | O sistema impede o cadastro e informa que a data de início é obrigatória | ⚪ |

### Pós-Condições

- O torneio não é cadastrado.

### Resultado Obtido

Não executado.

### Observações

Validar a obrigatoriedade da data de início.

---

## CT-TOUR-005 — Criar torneio sem informar a data de término

| Campo | Descrição |
| --- | --- |
| **ID** | CT-TOUR-005 |
| **Título** | Validar obrigatoriedade da data de término |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF04 |
| **Cenário relacionado** | CTN-TOUR-005 |
| **Status** | ⚪ Não Executado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Usuário autenticado com permissão para criar torneios.<br>Acesso à tela de criação de torneio. |

### Dados de Teste

| Campo | Valor |
| --- | --- |
| **Nome do torneio** | Copa Regional |
| **Modalidade** | Futebol |
| **Data de início** | 01/10/2026 |
| **Data de término** | *(vazio)* |
| **Local** | Estádio Municipal |
| **Número máximo de equipes** | 20 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
| --- | --- | --- | --- |
| 1 | Acessar a aplicação ArenaCup | A aplicação é apresentada corretamente | ⚪ |
| 2 | Acessar a área de gerenciamento de torneios | A área de torneios é apresentada | ⚪ |
| 3 | Acessar a tela de criação de torneio | O formulário de criação é apresentado | ⚪ |
| 4 | Informar o nome "Copa Regional" | O nome é aceito pelo sistema | ⚪ |
| 5 | Selecionar a modalidade "Futebol" | A modalidade é selecionada | ⚪ |
| 6 | Informar a data de início "01/10/2026" | A data é aceita pelo sistema | ⚪ |
| 7 | Deixar a data de término vazia | O campo permanece sem preenchimento | ⚪ |
| 8 | Informar o local "Estádio Municipal" | O local é aceito pelo sistema | ⚪ |
| 9 | Informar o número máximo de equipes "20" | O valor é aceito pelo sistema | ⚪ |
| 10 | Submeter o cadastro | O sistema impede o cadastro e informa que a data de término é obrigatória | ⚪ |

### Pós-Condições

- O torneio não é cadastrado.

### Resultado Obtido

Não executado.

### Observações

Validar a obrigatoriedade da data de término.

---

## CT-TOUR-006 — Criar torneio sem informar o local

| Campo | Descrição |
| --- | --- |
| **ID** | CT-TOUR-006 |
| **Título** | Validar obrigatoriedade do local do torneio |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF04 |
| **Cenário relacionado** | CTN-TOUR-006 |
| **Status** | ⚪ Não Executado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Usuário autenticado com permissão para criar torneios.<br>Acesso à tela de criação de torneio. |

### Dados de Teste

| Campo | Valor |
| --- | --- |
| **Nome do torneio** | Torneio dos Campeões |
| **Modalidade** | Vôlei |
| **Data de início** | 10/10/2026 |
| **Data de término** | 18/10/2026 |
| **Local** | *(vazio)* |
| **Número máximo de equipes** | 8 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
| --- | --- | --- | --- |
| 1 | Acessar a aplicação ArenaCup | A aplicação é apresentada corretamente | ⚪ |
| 2 | Acessar a área de gerenciamento de torneios | A área de torneios é apresentada | ⚪ |
| 3 | Acessar a tela de criação de torneio | O formulário de criação é apresentado | ⚪ |
| 4 | Informar o nome "Torneio dos Campeões" | O nome é aceito pelo sistema | ⚪ |
| 5 | Selecionar a modalidade "Vôlei" | A modalidade é selecionada | ⚪ |
| 6 | Informar a data de início "10/10/2026" | A data é aceita pelo sistema | ⚪ |
| 7 | Informar a data de término "18/10/2026" | A data é aceita pelo sistema | ⚪ |
| 8 | Deixar o campo Local vazio | O campo permanece sem preenchimento | ⚪ |
| 9 | Informar o número máximo de equipes "8" | O valor é aceito pelo sistema | ⚪ |
| 10 | Submeter o cadastro | O sistema impede o cadastro e informa que o local é obrigatório | ⚪ |

### Pós-Condições

- O torneio não é cadastrado.

### Resultado Obtido

Não executado.

### Observações

Validar a obrigatoriedade do campo Local.

---

## CT-TOUR-007 — Criar torneio sem informar o número máximo de equipes

| Campo | Descrição |
| --- | --- |
| **ID** | CT-TOUR-007 |
| **Título** | Validar obrigatoriedade do número máximo de equipes |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF04 |
| **Cenário relacionado** | CTN-TOUR-007 |
| **Status** | ⚪ Não Executado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Usuário autenticado com permissão para criar torneios.<br>Acesso à tela de criação de torneio. |

### Dados de Teste

| Campo | Valor |
| --- | --- |
| **Nome do torneio** | Desafio Arena |
| **Modalidade** | Basquete |
| **Data de início** | 05/11/2026 |
| **Data de término** | 15/11/2026 |
| **Local** | Centro Esportivo |
| **Número máximo de equipes** | *(vazio)* |

### Passos

| Passo | Ação | Resultado Esperado | Status |
| --- | --- | --- | --- |
| 1 | Acessar a aplicação ArenaCup | A aplicação é apresentada corretamente | ⚪ |
| 2 | Acessar a área de gerenciamento de torneios | A área de torneios é apresentada | ⚪ |
| 3 | Acessar a tela de criação de torneio | O formulário de criação é apresentado | ⚪ |
| 4 | Informar o nome "Desafio Arena" | O nome é aceito pelo sistema | ⚪ |
| 5 | Selecionar a modalidade "Basquete" | A modalidade é selecionada | ⚪ |
| 6 | Informar a data de início "05/11/2026" | A data é aceita pelo sistema | ⚪ |
| 7 | Informar a data de término "15/11/2026" | A data é aceita pelo sistema | ⚪ |
| 8 | Informar o local "Centro Esportivo" | O local é aceito pelo sistema | ⚪ |
| 9 | Deixar o campo Número máximo de equipes vazio | O campo permanece sem preenchimento | ⚪ |
| 10 | Submeter o cadastro | O sistema impede o cadastro e informa que o número máximo de equipes é obrigatório | ⚪ |

### Pós-Condições

- O torneio não é cadastrado.

### Resultado Obtido

Não executado.

### Observações

Validar a obrigatoriedade do número máximo de equipes.

---

## CT-TOUR-008 — Criar torneio deixando todos os campos vazios

| Campo | Descrição |
| --- | --- |
| **ID** | CT-TOUR-008 |
| **Título** | Validar criação de torneio com todos os campos vazios |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF04 |
| **Cenário relacionado** | CTN-TOUR-008 |
| **Status** | ⚪ Não Executado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Usuário autenticado com permissão para criar torneios.<br>Acesso à tela de criação de torneio. |

### Dados de Teste

| Campo | Valor |
| --- | --- |
| **Nome do torneio** | *(vazio)* |
| **Modalidade** | *(não selecionada)* |
| **Data de início** | *(vazio)* |
| **Data de término** | *(vazio)* |
| **Local** | *(vazio)* |
| **Número máximo de equipes** | *(vazio)* |

### Passos

| Passo | Ação | Resultado Esperado | Status |
| --- | --- | --- | --- |
| 1 | Acessar a aplicação ArenaCup | A aplicação é apresentada corretamente | ⚪ |
| 2 | Acessar a área de gerenciamento de torneios | A área de torneios é apresentada | ⚪ |
| 3 | Acessar a tela de criação de torneio | O formulário de criação é apresentado | ⚪ |
| 4 | Deixar o campo Nome vazio | O campo permanece sem preenchimento | ⚪ |
| 5 | Não selecionar nenhuma modalidade | Nenhuma modalidade permanece selecionada | ⚪ |
| 6 | Deixar a data de início vazia | O campo permanece sem preenchimento | ⚪ |
| 7 | Deixar a data de término vazia | O campo permanece sem preenchimento | ⚪ |
| 8 | Deixar o campo Local vazio | O campo permanece sem preenchimento | ⚪ |
| 9 | Deixar o número máximo de equipes vazio | O campo permanece sem preenchimento | ⚪ |
| 10 | Submeter o cadastro | O sistema impede o cadastro e realiza a validação dos campos obrigatórios | ⚪ |

### Pós-Condições

- O torneio não é cadastrado.
- Nenhum registro incompleto deve ser criado no sistema.

### Resultado Obtido

Não executado.

### Observações

Validar o comportamento do sistema quando nenhum dos campos obrigatórios é informado. Caso a validação ocorra inicialmente em um campo específico, registrar esse comportamento durante a execução.