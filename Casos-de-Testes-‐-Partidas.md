# 🧪 Casos de Teste - Partidas

## 🏆 ArenaCup — Sistema Web de Gerenciamento de Torneios

### 📌 Informações do documento

| Informação | Detalhe |
|---|---|
| **Projeto** | ArenaCup |
| **Documento** | Casos de Teste |
| **Base** | ISO/IEC/IEEE 29119-3 |
| **Versão** | 1.2 |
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


# CTN-PAR-001 — Gerar automaticamente os confrontos entre equipes participantes

| Campo                   | Descrição |
| ----------------------- | --------- |
| **ID**                  | CTN-PAR-001 |
| **Título**              | Gerar automaticamente os confrontos entre equipes participantes |
| **Prioridade**          | 🔴 Alta |
| **Rastreabilidade**     | RF14 |
| **Cenário relacionado** | CTN-PAR-001 |
| **Status**              | 🟢 Aprovado |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Usuário autenticado com perfil **Organizador**.<br>Torneio criado.<br>Equipes participantes aprovadas. |

### Passos

| Passo | Ação | Resultado Esperado | Status |
| ----- | ---- | ------------------ | ------ |
| 1 | Acessar a aplicação ArenaCup | A aplicação é apresentada | 🟢 |
| 2 | Acessar um torneio com equipes participantes | O torneio é apresentado | 🟢 |
| 3 | Acessar a funcionalidade de gerenciamento de partidas | A funcionalidade é apresentada | 🟢 |
| 4 | Solicitar a geração das partidas | O sistema gera automaticamente os confrontos entre as equipes participantes | 🟢 |

### Resultado Obtido

As partidas são geradas automaticamente com os confrontos entre as equipes participantes.

### Observações

Caso de teste aprovado.


---

# CTN-PAR-002 — Gerar partidas com duas equipes participantes

| Campo                   | Descrição |
| ----------------------- | --------- |
| **ID**                  | CTN-PAR-002 |
| **Título**              | Gerar partidas com duas equipes participantes |
| **Prioridade**          | 🔴 Alta |
| **Rastreabilidade**     | RF14 |
| **Cenário relacionado** | CTN-PAR-002 |
| **Status**              | 🟢 Aprovado |
| **Pré-Condições**       | Torneio disponível com duas equipes participantes aprovadas. |

### Passos

| Passo | Ação | Resultado Esperado | Status |
| ----- | ---- | ------------------ | ------ |
| 1 | Acessar o torneio com duas equipes participantes | O torneio é apresentado | 🟢 |
| 2 | Acessar o gerenciamento de partidas | A funcionalidade é apresentada | 🟢 |
| 3 | Gerar as partidas | O sistema gera o confronto entre as duas equipes | 🟢 |

### Resultado Obtido

O sistema gera corretamente o confronto entre as duas equipes.

### Observações

Caso de teste aprovado.


---

# CTN-PAR-003 — Gerar partidas com múltiplas equipes participantes

| Campo                   | Descrição |
| ----------------------- | --------- |
| **ID**                  | CTN-PAR-003 |
| **Título**              | Gerar partidas com múltiplas equipes participantes |
| **Prioridade**          | 🔴 Alta |
| **Rastreabilidade**     | RF14 |
| **Cenário relacionado** | CTN-PAR-003 |
| **Status**              | 🟢 Aprovado |
| **Pré-Condições**       | Torneio disponível com múltiplas equipes participantes aprovadas. |

### Passos

| Passo | Ação | Resultado Esperado | Status |
| ----- | ---- | ------------------ | ------ |
| 1 | Acessar o torneio com múltiplas equipes participantes | O torneio é apresentado | 🟢 |
| 2 | Acessar o gerenciamento de partidas | A funcionalidade é apresentada | 🟢 |
| 3 | Gerar as partidas | O sistema gera os confrontos entre as equipes participantes | 🟢 |

### Resultado Obtido

O sistema gera os confrontos entre as equipes participantes.

### Observações

Caso de teste aprovado.


---

# CTN-PAR-004 — Tentar gerar partidas sem equipes participantes

| Campo                   | Descrição |
| ----------------------- | --------- |
| **ID**                  | CTN-PAR-004 |
| **Título**              | Tentar gerar partidas sem equipes participantes |
| **Prioridade**          | 🔴 Alta |
| **Rastreabilidade**     | RF14 |
| **Cenário relacionado** | CTN-PAR-004 |
| **Status**              | 🟢 Aprovado |
| **Pré-Condições**       | Torneio sem equipes participantes aprovadas. |

### Passos

| Passo | Ação | Resultado Esperado | Status |
| ----- | ---- | ------------------ | ------ |
| 1 | Acessar o torneio sem equipes participantes | O torneio é apresentado | 🟢 |
| 2 | Acessar o gerenciamento de partidas | A funcionalidade é apresentada | 🟢 |
| 3 | Tentar gerar as partidas | O sistema impede a geração quando não existem equipes suficientes | 🟢 |

### Resultado Obtido

O sistema não permite gerar partidas sem equipes suficientes.

### Observações

Caso de teste aprovado.


---

# CTN-PAR-005 — Tentar gerar partidas com apenas uma equipe participante

| Campo                   | Descrição |
| ----------------------- | --------- |
| **ID**                  | CTN-PAR-005 |
| **Título**              | Tentar gerar partidas com apenas uma equipe participante |
| **Prioridade**          | 🔴 Alta |
| **Rastreabilidade**     | RF14 |
| **Cenário relacionado** | CTN-PAR-005 |
| **Status**              | 🟢 Aprovado |
| **Pré-Condições**       | Torneio com apenas uma equipe participante aprovada. |

### Passos

| Passo | Ação | Resultado Esperado | Status |
| ----- | ---- | ------------------ | ------ |
| 1 | Acessar o torneio com apenas uma equipe participante | O torneio é apresentado | 🟢 |
| 2 | Acessar o gerenciamento de partidas | A funcionalidade é apresentada | 🟢 |
| 3 | Tentar gerar as partidas | O sistema não permite gerar um confronto com apenas uma equipe | 🟢 |

### Resultado Obtido

O sistema não permite gerar partidas com apenas uma equipe participante.

### Observações

Caso de teste aprovado.


---

# CTN-PAR-006 — Gerar partidas respeitando o período definido para o torneio

| Campo                   | Descrição |
| ----------------------- | --------- |
| **ID**                  | CTN-PAR-006 |
| **Título**              | Gerar partidas respeitando o período definido para o torneio |
| **Prioridade**          | 🔴 Alta |
| **Rastreabilidade**     | RF14 |
| **Cenário relacionado** | CTN-PAR-006 |
| **Status**              | 🔴 Reprovado |
| **Pré-Condições**       | Torneio criado com período definido.<br>Equipes participantes aprovadas.<br>Partidas geradas automaticamente. |

### Passos

| Passo | Ação | Resultado Esperado | Status |
| ----- | ---- | ------------------ | ------ |
| 1 | Acessar um torneio com período definido | O torneio é apresentado com suas datas | 🟢 |
| 2 | Acessar o gerenciamento de partidas | A funcionalidade é apresentada | 🟢 |
| 3 | Gerar as partidas automaticamente | As partidas são geradas dentro do período definido para o torneio | 🔴 |
| 4 | Verificar as datas das partidas geradas | Todas as datas das partidas estão entre a data inicial e a data final do torneio | 🔴 |

### Resultado Obtido

O sistema gera partidas com datas posteriores à data de término definida para o torneio.

### Observações

**Caso de teste reprovado.**

Foi identificado um defeito na geração automática das partidas, pois o sistema permite que partidas sejam agendadas para datas posteriores ao período configurado para o torneio.


---

# CTN-PAR-007 — Gerar confronto entre duas equipes diferentes

| Campo                   | Descrição |
| ----------------------- | --------- |
| **ID**                  | CTN-PAR-007 |
| **Título**              | Gerar confronto entre duas equipes diferentes |
| **Prioridade**          | 🔴 Alta |
| **Rastreabilidade**     | RN16 |
| **Cenário relacionado** | CTN-PAR-007 |
| **Status**              | 🟢 Aprovado |
| **Pré-Condições**       | Torneio com pelo menos duas equipes participantes. |

### Passos

| Passo | Ação | Resultado Esperado | Status |
| ----- | ---- | ------------------ | ------ |
| 1 | Gerar as partidas do torneio | O sistema gera os confrontos | 🟢 |
| 2 | Verificar os confrontos gerados | Cada partida apresenta duas equipes diferentes | 🟢 |

### Resultado Obtido

Os confrontos gerados possuem equipes diferentes.

### Observações

Caso de teste aprovado.


---

# CTN-PAR-008 — Tentar gerar confronto de uma equipe contra ela mesma

| Campo                   | Descrição |
| ----------------------- | --------- |
| **ID**                  | CTN-PAR-008 |
| **Título**              | Tentar gerar confronto de uma equipe contra ela mesma |
| **Prioridade**          | 🔴 Alta |
| **Rastreabilidade**     | RN16 |
| **Cenário relacionado** | CTN-PAR-008 |
| **Status**              | 🟢 Aprovado |
| **Pré-Condições**       | Torneio com equipes participantes e partidas geradas. |

### Passos

| Passo | Ação | Resultado Esperado | Status |
| ----- | ---- | ------------------ | ------ |
| 1 | Gerar as partidas do torneio | O sistema gera os confrontos | 🟢 |
| 2 | Verificar as equipes de cada partida | Nenhuma equipe enfrenta a si mesma | 🟢 |

### Resultado Obtido

Não foram identificados confrontos de uma equipe contra ela mesma.

### Observações

Caso de teste aprovado.


---

# CTN-PAR-009 — Gerar confronto entre duas equipes diferentes uma única vez

| Campo                   | Descrição |
| ----------------------- | --------- |
| **ID**                  | CTN-PAR-009 |
| **Título**              | Gerar confronto entre duas equipes diferentes uma única vez |
| **Prioridade**          | 🔴 Alta |
| **Rastreabilidade**     | RN17 |
| **Cenário relacionado** | CTN-PAR-009 |
| **Status**              | 🟢 Aprovado |
| **Pré-Condições**       | Torneio com equipes participantes aprovadas. |

### Passos

| Passo | Ação | Resultado Esperado | Status |
| ----- | ---- | ------------------ | ------ |
| 1 | Gerar as partidas | O sistema gera os confrontos | 🟢 |
| 2 | Verificar os confrontos gerados | O mesmo confronto não é registrado de forma duplicada no conjunto de partidas geradas | 🟢 |

### Resultado Obtido

Os confrontos são apresentados sem duplicação.

### Observações

Caso de teste aprovado.


---

# CTN-PAR-010 — Tentar gerar novamente os confrontos de equipes que já possuem partidas

| Campo                   | Descrição |
| ----------------------- | --------- |
| **ID**                  | CTN-PAR-010 |
| **Título**              | Tentar gerar novamente os confrontos de equipes que já possuem partidas |
| **Prioridade**          | 🟡 Média |
| **Rastreabilidade**     | RN17 |
| **Cenário relacionado** | CTN-PAR-010 |
| **Status**              | 🟢 Aprovado |
| **Pré-Condições**       | Torneio com partidas já geradas. |

### Passos

| Passo | Ação | Resultado Esperado | Status |
| ----- | ---- | ------------------ | ------ |
| 1 | Acessar o gerenciamento de partidas | As partidas existentes são apresentadas | 🟢 |
| 2 | Tentar gerar novamente as partidas | O sistema impede a geração duplicada dos confrontos | 🟢 |

### Resultado Obtido

O sistema não permite gerar novamente os confrontos já existentes.

### Observações

Caso de teste aprovado.


---

# CTN-PAR-011 — Gerar partidas para equipes que ainda não possuem confrontos

| Campo                   | Descrição |
| ----------------------- | --------- |
| **ID**                  | CTN-PAR-011 |
| **Título**              | Gerar partidas para equipes que ainda não possuem confrontos |
| **Prioridade**          | 🟡 Média |
| **Rastreabilidade**     | RN17 |
| **Cenário relacionado** | CTN-PAR-011 |
| **Status**              | 🟢 Aprovado |
| **Pré-Condições**       | Torneio com equipes participantes e sem os confrontos correspondentes já registrados. |

### Passos

| Passo | Ação | Resultado Esperado | Status |
| ----- | ---- | ------------------ | ------ |
| 1 | Acessar o gerenciamento de partidas | A funcionalidade é apresentada | 🟢 |
| 2 | Gerar as partidas | O sistema cria os confrontos ainda não existentes | 🟢 |
| 3 | Verificar as partidas geradas | Os novos confrontos são apresentados sem duplicar os existentes | 🟢 |

### Resultado Obtido

As partidas são geradas para as equipes que ainda não possuíam os confrontos correspondentes.

### Observações

Caso de teste aprovado.


---

# CTN-PAR-012 — Tentar gerar novamente partidas para equipes que já possuem confrontos

| Campo                   | Descrição |
| ----------------------- | --------- |
| **ID**                  | CTN-PAR-012 |
| **Título**              | Tentar gerar novamente partidas para equipes que já possuem confrontos |
| **Prioridade**          | 🟡 Média |
| **Rastreabilidade**     | RN17 |
| **Cenário relacionado** | CTN-PAR-012 |
| **Status**              | 🟢 Aprovado |
| **Pré-Condições**       | Torneio com partidas já geradas para as equipes participantes. |

### Passos

| Passo | Ação | Resultado Esperado | Status |
| ----- | ---- | ------------------ | ------ |
| 1 | Acessar o gerenciamento de partidas | As partidas existentes são apresentadas | 🟢 |
| 2 | Tentar gerar novamente as partidas | O sistema não gera confrontos duplicados | 🟢 |
| 3 | Verificar a lista de partidas | Os confrontos existentes permanecem sem duplicação | 🟢 |

### Resultado Obtido

Não são gerados confrontos duplicados.

### Observações

Caso de teste aprovado.


---

# CTN-PAR-013 — Usuário visualizar partidas geradas

| Campo                   | Descrição |
| ----------------------- | --------- |
| **ID**                  | CTN-PAR-013 |
| **Título**              | Usuário visualizar partidas geradas |
| **Prioridade**          | 🟡 Média |
| **Rastreabilidade**     | RF15 |
| **Cenário relacionado** | CTN-PAR-013 |
| **Status**              | 🟢 Aprovado |
| **Pré-Condições**       | Torneio com partidas geradas. |

### Passos

| Passo | Ação | Resultado Esperado | Status |
| ----- | ---- | ------------------ | ------ |
| 1 | Acessar o torneio | O torneio é apresentado | 🟢 |
| 2 | Acessar a área de partidas | As partidas geradas são apresentadas | 🟢 |
| 3 | Verificar as informações das partidas | Os confrontos, datas e horários são exibidos | 🟢 |

### Resultado Obtido

As partidas geradas são apresentadas ao usuário com seus respectivos confrontos, datas e horários.

### Observações

Caso de teste aprovado.