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