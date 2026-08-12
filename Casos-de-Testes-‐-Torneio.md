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

## Criar Torneio

### CT-TOUR-001 — Criar torneio com todos os dados válidos

| Campo | Descrição |
|---|---|
| **ID** | CT-TOUR-001 |
| **Título** | Criar torneio com todos os dados válidos |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF04 |
| **Cenário relacionado** | CTN-TOUR-001 |
| **Status** | ⚪ Não Executado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Usuário autenticado com perfil **Organizador**.<br>Acesso à funcionalidade de criação de torneios. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Nome do torneio** | Copa ArenaCup 2026 |
| **Modalidade** | Futebol |
| **Data de início** | 20/08/2026 |
| **Data de término** | 30/08/2026 |
| **Local** | Ginásio Municipal |
| **Número máximo de equipes** | 16 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---|---|---|---|
| 1 | Acessar a aplicação ArenaCup | A aplicação é apresentada | ⚪ |
| 2 | Realizar login com perfil Organizador | O sistema autentica o usuário | ⚪ |
| 3 | Acessar a funcionalidade **Criar Torneio** | A tela de criação de torneio é apresentada | ⚪ |
| 4 | Informar o nome do torneio **Copa ArenaCup 2026** | O nome é aceito pelo sistema | ⚪ |
| 5 | Selecionar a modalidade **Futebol** | A modalidade é selecionada | ⚪ |
| 6 | Informar a data de início **20/08/2026** | A data é aceita pelo sistema | ⚪ |
| 7 | Informar a data de término **30/08/2026** | A data é aceita pelo sistema | ⚪ |
| 8 | Informar o local **Ginásio Municipal** | O local é aceito pelo sistema | ⚪ |
| 9 | Informar o número máximo de equipes **16** | O valor é aceito pelo sistema | ⚪ |
| 10 | Submeter a criação do torneio | O sistema cria o torneio com sucesso | ⚪ |

### Pós-Condições

- O torneio é registrado no sistema.
- O torneio fica disponível para edição antes do início da competição.
- O torneio pode receber solicitações de inscrição de equipes.

### Resultado Obtido

Não executado.

### Observações

Caso de teste baseado no fluxo principal da funcionalidade **Criar Torneio (RF04)**.