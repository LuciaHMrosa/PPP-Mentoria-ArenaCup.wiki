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
# 🏆 Casos de Teste — Gerenciamento de Torneios

## CT-TOUR-001 — Criar torneio com todos os dados válidos

| Campo | Descrição |
|---|---|
| **ID** | CT-TOUR-001 |
| **Título** | Criar torneio informando todos os dados válidos |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF04 |
| **Cenário relacionado** | CTN-TOUR-001 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Usuário autenticado com permissão para criar torneios. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Nome** | Copa ArenaCup 2026 |
| **Modalidade** | Futebol |
| **Data de início** | 20/08/2026 |
| **Data de término** | 30/08/2026 |
| **Local** | Estádio Municipal |
| **Número máximo de equipes** | 8 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---|---|---|---|
| 1 | Acessar a aplicação ArenaCup | A aplicação é apresentada | 🟢 |
| 2 | Acessar a funcionalidade de criação de torneio | A tela de criação de torneio é apresentada | 🟢 |
| 3 | Informar o nome "Copa ArenaCup 2026" | O nome é aceito pelo sistema | 🟢 |
| 4 | Selecionar a modalidade "Futebol" | A modalidade é selecionada | 🟢 |
| 5 | Informar a data de início "20/08/2026" | A data é aceita pelo sistema | 🟢 |
| 6 | Informar a data de término "30/08/2026" | A data é aceita pelo sistema | 🟢 |
| 7 | Informar o local "Estádio Municipal" | O local é aceito pelo sistema | 🟢 |
| 8 | Informar o número máximo de equipes "8" | O número é aceito pelo sistema | 🟢 |
| 9 | Submeter o cadastro do torneio | O torneio é criado com sucesso | 🟢 |

### Pós-Condições

- O torneio é registrado no sistema.
- O torneio criado é apresentado na aplicação.
- O dashboard é atualizado com o novo torneio.
- Uma mensagem de confirmação é apresentada ao usuário.

### Resultado Obtido

O torneio foi criado com sucesso.

O torneio criado foi apresentado na aplicação, o dashboard foi atualizado e o sistema apresentou a mensagem de confirmação:

> Olá, Lúcia de Melo  
> 1 Torneios  
> 0 Inscrições pendentes  
> 0 Partidas

### Observações

Comportamento apresentado de acordo com o esperado.


---

## CT-TOUR-002 — Criar torneio sem informar o nome

| Campo | Descrição |
|---|---|
| **ID** | CT-TOUR-002 |
| **Título** | Validar obrigatoriedade do campo Nome |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF04 |
| **Cenário relacionado** | CTN-TOUR-002 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Usuário autenticado com permissão para criar torneios. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Nome** | *(vazio)* |
| **Modalidade** | Futebol |
| **Data de início** | 01/09/2026 |
| **Data de término** | 10/09/2026 |
| **Local** | Arena Municipal |
| **Número máximo de equipes** | 8 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---|---|---|---|
| 1 | Acessar a funcionalidade de criação de torneio | A tela de criação é apresentada | 🟢 |
| 2 | Deixar o campo Nome vazio | O campo permanece sem preenchimento | 🟢 |
| 3 | Informar os demais dados do torneio | Os dados são aceitos pelo sistema | 🟢 |
| 4 | Submeter o cadastro | O sistema impede a criação do torneio devido à ausência do Nome | 🟢 |

### Pós-Condições

- O torneio não é criado.
- Nenhum novo torneio é registrado no sistema.

### Resultado Obtido

O sistema impediu a criação do torneio devido à ausência do Nome.

### Observações

A validação de obrigatoriedade do campo Nome foi realizada corretamente.


---

## CT-TOUR-003 — Criar torneio sem selecionar a modalidade

| Campo | Descrição |
|---|---|
| **ID** | CT-TOUR-003 |
| **Título** | Validar obrigatoriedade do campo Modalidade |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF04 |
| **Cenário relacionado** | CTN-TOUR-003 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Usuário autenticado com permissão para criar torneios. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Nome** | Torneio Municipal 2026 |
| **Modalidade** | *(não selecionada)* |
| **Data de início** | 05/09/2026 |
| **Data de término** | 15/09/2026 |
| **Local** | Ginásio Municipal |
| **Número máximo de equipes** | 8 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---|---|---|---|
| 1 | Acessar a funcionalidade de criação de torneio | A tela de criação é apresentada | 🟢 |
| 2 | Informar o nome do torneio | O nome é aceito | 🟢 |
| 3 | Não selecionar nenhuma modalidade | Nenhuma modalidade permanece selecionada | 🟢 |
| 4 | Informar os demais dados | Os dados são aceitos | 🟢 |
| 5 | Submeter o cadastro | O sistema impede a criação devido à ausência da modalidade | 🟢 |

### Pós-Condições

- O torneio não é criado.
- Nenhum novo registro é criado.

### Resultado Obtido

O sistema impediu a criação do torneio devido à ausência da modalidade.

### Observações

A obrigatoriedade da modalidade foi validada corretamente.


---

## CT-TOUR-004 — Criar torneio sem informar a data de início

| Campo | Descrição |
|---|---|
| **ID** | CT-TOUR-004 |
| **Título** | Validar obrigatoriedade da data de início |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF04 |
| **Cenário relacionado** | CTN-TOUR-004 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Usuário autenticado com permissão para criar torneios. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Nome** | Copa Regional 2026 |
| **Modalidade** | Vôlei |
| **Data de início** | *(vazio)* |
| **Data de término** | 20/09/2026 |
| **Local** | Ginásio Municipal |
| **Número máximo de equipes** | 8 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---|---|---|---|
| 1 | Acessar a funcionalidade de criação de torneio | A tela de criação é apresentada | 🟢 |
| 2 | Informar os dados do torneio | Os dados são aceitos | 🟢 |
| 3 | Deixar a data de início vazia | O campo permanece sem preenchimento | 🟢 |
| 4 | Submeter o cadastro | O sistema impede a criação devido à ausência da data de início | 🟢 |

### Pós-Condições

- O torneio não é criado.

### Resultado Obtido

O sistema impediu a criação do torneio devido à ausência da data de início.

### Observações

A validação de obrigatoriedade da data de início funcionou conforme esperado.


---

## CT-TOUR-005 — Criar torneio sem informar a data de término

| Campo | Descrição |
|---|---|
| **ID** | CT-TOUR-005 |
| **Título** | Validar obrigatoriedade da data de término |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF04 |
| **Cenário relacionado** | CTN-TOUR-005 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Usuário autenticado com permissão para criar torneios. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Nome** | Campeonato Regional 2026 |
| **Modalidade** | Basquete |
| **Data de início** | 25/09/2026 |
| **Data de término** | *(vazio)* |
| **Local** | Ginásio Central |
| **Número máximo de equipes** | 8 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---|---|---|---|
| 1 | Acessar a funcionalidade de criação de torneio | A tela de criação é apresentada | 🟢 |
| 2 | Informar os dados do torneio | Os dados são aceitos | 🟢 |
| 3 | Deixar a data de término vazia | O campo permanece sem preenchimento | 🟢 |
| 4 | Submeter o cadastro | O sistema impede a criação devido à ausência da data de término | 🟢 |

### Pós-Condições

- O torneio não é criado.

### Resultado Obtido

O sistema impediu a criação do torneio devido à ausência da data de término.

### Observações

A validação de obrigatoriedade da data de término funcionou conforme esperado.


---

## CT-TOUR-006 — Criar torneio sem informar o local

| Campo | Descrição |
|---|---|
| **ID** | CT-TOUR-006 |
| **Título** | Validar obrigatoriedade do campo Local |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF04 |
| **Cenário relacionado** | CTN-TOUR-006 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Usuário autenticado com permissão para criar torneios. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Nome** | Copa Interior 2026 |
| **Modalidade** | Futebol |
| **Data de início** | 01/10/2026 |
| **Data de término** | 10/10/2026 |
| **Local** | *(vazio)* |
| **Número máximo de equipes** | 8 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---|---|---|---|
| 1 | Acessar a funcionalidade de criação de torneio | A tela de criação é apresentada | 🟢 |
| 2 | Informar os dados do torneio | Os dados são aceitos | 🟢 |
| 3 | Deixar o campo Local vazio | O campo permanece sem preenchimento | 🟢 |
| 4 | Submeter o cadastro | O sistema impede a criação devido à ausência do Local | 🟢 |

### Pós-Condições

- O torneio não é criado.

### Resultado Obtido

O sistema impediu a criação do torneio devido à ausência do Local.

### Observações

A validação de obrigatoriedade do campo Local funcionou conforme esperado.


---

## CT-TOUR-007 — Criar torneio sem informar o número máximo de equipes

| Campo | Descrição |
|---|---|
| **ID** | CT-TOUR-007 |
| **Título** | Validar obrigatoriedade do número máximo de equipes |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF04 |
| **Cenário relacionado** | CTN-TOUR-007 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Usuário autenticado com permissão para criar torneios. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Nome** | Torneio Aberto 2026 |
| **Modalidade** | Futebol |
| **Data de início** | 15/10/2026 |
| **Data de término** | 25/10/2026 |
| **Local** | Estádio Municipal |
| **Número máximo de equipes** | *(vazio)* |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---|---|---|---|
| 1 | Acessar a funcionalidade de criação de torneio | A tela de criação é apresentada | 🟢 |
| 2 | Informar os dados do torneio | Os dados são aceitos | 🟢 |
| 3 | Deixar o número máximo de equipes vazio | O campo permanece sem preenchimento | 🟢 |
| 4 | Submeter o cadastro | O sistema impede a criação devido à ausência do número máximo de equipes | 🟢 |

### Pós-Condições

- O torneio não é criado.

### Resultado Obtido

O sistema impediu a criação do torneio devido à ausência do número máximo de equipes.

### Observações

A validação de obrigatoriedade do número máximo de equipes funcionou conforme esperado.


---

## CT-TOUR-008 — Criar torneio deixando todos os campos vazios

| Campo | Descrição |
|---|---|
| **ID** | CT-TOUR-008 |
| **Título** | Validar criação de torneio com todos os campos vazios |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF04 |
| **Cenário relacionado** | CTN-TOUR-008 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Usuário autenticado com permissão para criar torneios. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Nome** | *(vazio)* |
| **Modalidade** | *(não selecionada)* |
| **Data de início** | *(vazio)* |
| **Data de término** | *(vazio)* |
| **Local** | *(vazio)* |
| **Número máximo de equipes** | *(vazio)* |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---|---|---|---|
| 1 | Acessar a funcionalidade de criação de torneio | A tela de criação é apresentada | 🟢 |
| 2 | Deixar o campo Nome vazio | O campo permanece sem preenchimento | 🟢 |
| 3 | Não selecionar a modalidade | Nenhuma modalidade é selecionada | 🟢 |
| 4 | Deixar a data de início vazia | O campo permanece sem preenchimento | 🟢 |
| 5 | Deixar a data de término vazia | O campo permanece sem preenchimento | 🟢 |
| 6 | Deixar o campo Local vazio | O campo permanece sem preenchimento | 🟢 |
| 7 | Deixar o número máximo de equipes vazio | O campo permanece sem preenchimento | 🟢 |
| 8 | Submeter o cadastro | O sistema impede a criação do torneio e realiza a validação dos campos obrigatórios | 🟢 |

### Pós-Condições

- O torneio não é criado.
- Nenhum novo registro é criado no sistema.

### Resultado Obtido

O sistema impediu a criação do torneio devido à ausência dos dados obrigatórios.

### Observações

A validação ocorre inicialmente no campo Nome. Como o Nome está vazio, o sistema impede o prosseguimento do cadastro. O objetivo do teste foi atendido.