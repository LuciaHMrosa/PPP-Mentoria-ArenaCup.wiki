# 🧪 Casos de Teste - Classificação
## 🏆 ArenaCup — Sistema Web de Gerenciamento de Torneios

### 📌 Informações do documento

| Informação | Detalhe |
|---|---|
| **Projeto** | ArenaCup |
| **Documento** | Casos de Teste |
| **Base** | ISO/IEC/IEEE 29119-3 |
| **Versão** | 1.3 |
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


# 🏅 Registrar Resultado

## CT-RES-001 — Organizador registrar resultado com valores numéricos válidos

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-001 |
| **Título** | Organizador registrar resultado com valores numéricos válidos |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF17 |
| **Cenário relacionado** | CTN-RES-001 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Sistema ArenaCup disponível.<br>Usuário autenticado como **Organizador**.<br>Existência de uma partida sem resultado registrado. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Equipe A** | Feras FC |
| **Equipe B** | Vamo Lá |
| **Placar** | 3 × 1 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---:|---|---|---|
| 1 | Acessar uma partida sem resultado registrado | A partida é apresentada | 🟢 |
| 2 | Informar o placar da Equipe A | Valor aceito pelo sistema | 🟢 |
| 3 | Informar o placar da Equipe B | Valor aceito pelo sistema | 🟢 |
| 4 | Salvar o resultado | Resultado é registrado com sucesso | 🟢 |

### Resultado Obtido

Resultado registrado corretamente com os valores informados.

---

## CT-RES-002 — Registrar resultado com placar 0 para uma das equipes

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-002 |
| **Título** | Registrar resultado com placar 0 para uma das equipes |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF17 |
| **Cenário relacionado** | CTN-RES-002 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Organizador autenticado.<br>Partida disponível para registro de resultado. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Placar** | 0 × 2 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---:|---|---|---|
| 1 | Acessar a partida | Partida apresentada | 🟢 |
| 2 | Informar placar 0 para uma equipe | Valor aceito | 🟢 |
| 3 | Informar placar 2 para a outra equipe | Valor aceito | 🟢 |
| 4 | Salvar o resultado | Resultado registrado | 🟢 |

### Resultado Obtido

O sistema permite registrar resultado contendo placar igual a zero.

---

## CT-RES-003 — Registrar resultado com placares positivos

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-003 |
| **Título** | Registrar resultado com placares positivos para as duas equipes |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF17 |
| **Cenário relacionado** | CTN-RES-003 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Organizador autenticado.<br>Partida disponível para registro. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Placar** | 3 × 2 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---:|---|---|---|
| 1 | Acessar a partida | Partida apresentada | 🟢 |
| 2 | Informar placar 3 para a Equipe A | Valor aceito | 🟢 |
| 3 | Informar placar 2 para a Equipe B | Valor aceito | 🟢 |
| 4 | Salvar o resultado | Resultado registrado | 🟢 |

### Resultado Obtido

O resultado com placares positivos é registrado corretamente.

---

## CT-RES-004 — Tentar registrar resultado sem informar o placar de uma das equipes

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-004 |
| **Título** | Tentar registrar resultado sem informar o placar de uma das equipes |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF17 |
| **Cenário relacionado** | CTN-RES-004 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Organizador autenticado.<br>Partida disponível para registro. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Placar Equipe A** | 2 |
| **Placar Equipe B** | vazio |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---:|---|---|---|
| 1 | Acessar a partida | Partida apresentada | 🟢 |
| 2 | Informar o placar de apenas uma equipe | Campo preenchido | 🟢 |
| 3 | Tentar salvar o resultado | Sistema impede o registro enquanto houver placar ausente | 🟢 |

### Resultado Obtido

O sistema exige o preenchimento dos dois placares antes do registro.

---

## CT-RES-005 — Tentar registrar resultado sem informar nenhum placar

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-005 |
| **Título** | Tentar registrar resultado sem informar nenhum dos placares |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF17 |
| **Cenário relacionado** | CTN-RES-005 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Organizador autenticado.<br>Partida disponível para registro. |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---:|---|---|---|
| 1 | Acessar a partida | Partida apresentada | 🟢 |
| 2 | Manter os dois placares vazios | Campos permanecem vazios | 🟢 |
| 3 | Tentar salvar o resultado | Sistema impede o registro | 🟢 |

### Resultado Obtido

O sistema não permite registrar o resultado sem os dois placares.

---

## CT-RES-006 — Tentar registrar resultado utilizando valor não numérico

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-006 |
| **Título** | Tentar registrar resultado utilizando valor não numérico |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF17 |
| **Cenário relacionado** | CTN-RES-006 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Organizador autenticado.<br>Partida disponível para registro. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Placar Equipe A** | abc |
| **Placar Equipe B** | 2 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---:|---|---|---|
| 1 | Acessar a partida | Partida apresentada | 🟢 |
| 2 | Tentar informar valor não numérico | Campo não aceita valor inválido | 🟢 |
| 3 | Tentar salvar o resultado | Resultado não é registrado com valor inválido | 🟢 |

### Resultado Obtido

O campo de placar aceita apenas valores numéricos.

---

## CT-RES-007 — Tentar registrar placar com valor -1

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-007 |
| **Título** | Tentar registrar placar com valor imediatamente abaixo do mínimo |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RN20 |
| **Cenário relacionado** | CTN-RES-007 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Organizador autenticado.<br>Partida disponível para registro. |

### Dados de Teste

| Campo | Valor |
|---|---:|
| **Placar** | -1 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---:|---|---|---|
| 1 | Acessar a partida | Partida apresentada | 🟢 |
| 2 | Informar -1 como placar | Sistema impede valor negativo | 🟢 |
| 3 | Tentar salvar | Resultado não é registrado | 🟢 |

### Resultado Obtido

O sistema não permite valores negativos no placar.

---

## CT-RES-008 — Registrar placar com valor 0

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-008 |
| **Título** | Registrar placar com o valor mínimo permitido |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RN20 |
| **Cenário relacionado** | CTN-RES-008 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Organizador autenticado.<br>Partida disponível para registro. |

### Dados de Teste

| Campo | Valor |
|---|---:|
| **Placar** | 0 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---:|---|---|---|
| 1 | Informar 0 para o placar | Valor aceito | 🟢 |
| 2 | Informar placar válido para a outra equipe | Valor aceito | 🟢 |
| 3 | Salvar resultado | Resultado registrado | 🟢 |

### Resultado Obtido

O valor 0 é aceito como placar válido.

---

## CT-RES-009 — Registrar placar com valor 1

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-009 |
| **Título** | Registrar placar com valor imediatamente acima do mínimo permitido |
| **Prioridade** | 🟡 Média |
| **Rastreabilidade** | RN20 |
| **Cenário relacionado** | CTN-RES-009 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Organizador autenticado.<br>Partida disponível para registro. |

### Dados de Teste

| Campo | Valor |
|---|---:|
| **Placar** | 1 |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---:|---|---|---|
| 1 | Informar 1 como placar | Valor aceito | 🟢 |
| 2 | Informar placar válido para a outra equipe | Valor aceito | 🟢 |
| 3 | Salvar resultado | Resultado registrado | 🟢 |

### Resultado Obtido

O valor 1 é aceito normalmente.

---

## CT-RES-010 — Registrar vitória da Equipe A

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-010 |
| **Título** | Registrar resultado em que a Equipe A vence |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF17 |
| **Cenário relacionado** | CTN-RES-010 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Organizador autenticado.<br>Partida disponível para registro. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Placar** | 1 × 0 |

### Resultado Esperado

A Equipe A é identificada como vencedora e a Equipe B como perdedora.

### Resultado Obtido

Resultado identificado corretamente como vitória da Equipe A.

---

## CT-RES-011 — Registrar vitória da Equipe B

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-011 |
| **Título** | Registrar resultado em que a Equipe B vence |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF17 |
| **Cenário relacionado** | CTN-RES-011 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Organizador autenticado.<br>Partida disponível para registro. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Placar** | 0 × 1 |

### Resultado Esperado

A Equipe B é identificada como vencedora e a Equipe A como perdedora.

### Resultado Obtido

Resultado identificado corretamente como vitória da Equipe B.

---

## CT-RES-012 — Registrar empate

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-012 |
| **Título** | Registrar resultado de empate |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF17 |
| **Cenário relacionado** | CTN-RES-012 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Organizador autenticado.<br>Partida disponível para registro. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Placar** | 1 × 1 |

### Resultado Esperado

A partida é identificada como empate.

### Resultado Obtido

O sistema identifica corretamente o empate.

---

## CT-RES-013 — Registrar empate com placar 0 × 0

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-013 |
| **Título** | Registrar empate com placar zerado |
| **Prioridade** | 🟡 Média |
| **Rastreabilidade** | RF17 |
| **Cenário relacionado** | CTN-RES-013 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Organizador autenticado.<br>Partida disponível para registro. |

### Dados de Teste

| Campo | Valor |
|---|---|
| **Placar** | 0 × 0 |

### Resultado Esperado

A partida é registrada como empate.

### Resultado Obtido

O sistema registra corretamente o resultado 0 × 0 como empate.

---

## CT-RES-014 — Participante tentar registrar resultado

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-014 |
| **Título** | Participante tentar registrar resultado de uma partida |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RN21 |
| **Cenário relacionado** | CTN-RES-014 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Usuário autenticado com perfil **Participante**.<br>Existência de uma partida disponível para resultado. |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---:|---|---|---|
| 1 | Acessar a partida como participante | Partida apresentada | 🟢 |
| 2 | Tentar acessar a funcionalidade de registro de resultado | Funcionalidade não fica disponível para o participante | 🟢 |

### Resultado Obtido

O participante não possui acesso à funcionalidade de registro de resultados.

---

## CT-RES-015 — Usuário não autenticado tentar registrar resultado

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-015 |
| **Título** | Usuário não autenticado tentar registrar resultado |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RN21 |
| **Cenário relacionado** | CTN-RES-015 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Usuário não autenticado. |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---:|---|---|---|
| 1 | Acessar a aplicação sem autenticação | Usuário não autenticado permanece sem acesso à área restrita | 🟢 |
| 2 | Tentar acessar o registro de resultados | Acesso bloqueado | 🟢 |

### Resultado Obtido

O usuário não autenticado não consegue acessar a funcionalidade.

---

## CT-RES-016 — Organizador alterar resultado já registrado

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-016 |
| **Título** | Organizador alterar o resultado de uma partida que já possui resultado |
| **Prioridade** | 🟡 Média |
| **Rastreabilidade** | RF17 |
| **Cenário relacionado** | CTN-RES-016 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Organizador autenticado.<br>Partida com resultado previamente registrado. |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---:|---|---|---|
| 1 | Acessar a partida com resultado registrado | Resultado atual apresentado | 🟢 |
| 2 | Alterar o placar | Sistema permite editar o resultado | 🟢 |
| 3 | Salvar a alteração | Novo resultado é salvo | 🟢 |
| 4 | Verificar a partida novamente | Novo resultado apresentado | 🟢 |

### Resultado Obtido

O sistema permite que o organizador altere um resultado já registrado.

### Observação

O comportamento foi aprovado como **resultado observado no teste**. Caso a regra de negócio futuramente determine que resultados não podem ser alterados após o registro, esse comportamento deverá ser tratado como defeito.

---

# 👀 33. Visualizar Resultados

## CT-RES-017 — Participante visualizar resultado

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-017 |
| **Título** | Participante visualizar resultado de uma partida já finalizada |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF18 |
| **Cenário relacionado** | CTN-RES-017 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Participante autenticado.<br>Existência de partida com resultado registrado. |

### Passos

| Passo | Ação | Resultado Esperado | Status |
|---:|---|---|---|
| 1 | Acessar a partida finalizada | Partida apresentada | 🟢 |
| 2 | Visualizar o resultado | Resultado apresentado corretamente | 🟢 |

### Resultado Obtido

O participante consegue visualizar o resultado da partida.

---

## CT-RES-018 — Organizador visualizar resultado

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-018 |
| **Título** | Organizador visualizar resultado de uma partida |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF18 |
| **Cenário relacionado** | CTN-RES-018 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Organizador autenticado.<br>Partida com resultado registrado. |

### Resultado Esperado

O resultado da partida deve ser apresentado ao organizador.

### Resultado Obtido

O organizador consegue visualizar o resultado corretamente.

---

## CT-RES-019 — Visualizar partida sem resultado

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-019 |
| **Título** | Visualizar partida que ainda não possui resultado registrado |
| **Prioridade** | 🟡 Média |
| **Rastreabilidade** | RF18 |
| **Cenário relacionado** | CTN-RES-019 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Usuário autenticado.<br>Existência de partida sem resultado. |

### Resultado Esperado

A partida deve ser apresentada sem um resultado registrado.

### Resultado Obtido

A partida é apresentada sem resultado registrado.

---

## CT-RES-020 — Participante visualizar resultado sem possibilidade de edição

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-020 |
| **Título** | Participante visualizar resultado sem possibilidade de edição |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RN23 |
| **Cenário relacionado** | CTN-RES-020 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Participante autenticado.<br>Partida com resultado registrado. |

### Resultado Esperado

O participante consegue visualizar o resultado, mas não possui opção para alterá-lo.

### Resultado Obtido

O resultado é exibido sem opção de edição para o participante.

---

## CT-RES-021 — Participante tentar alterar resultado

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-021 |
| **Título** | Participante tentar alterar resultado |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RN23 |
| **Cenário relacionado** | CTN-RES-021 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Participante autenticado.<br>Partida com resultado registrado. |

### Resultado Esperado

O participante não deve conseguir alterar o resultado.

### Resultado Obtido

O participante não consegue alterar o resultado.

---

## CT-RES-022 — Organizador acessar resultado registrado

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-022 |
| **Título** | Organizador acessar resultado registrado |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF18 |
| **Cenário relacionado** | CTN-RES-022 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Organizador autenticado.<br>Partida com resultado registrado. |

### Resultado Esperado

O resultado deve estar disponível para visualização do organizador.

### Resultado Obtido

O organizador consegue acessar o resultado registrado.

---

# 📊 34. Atualização da Classificação

## CT-RES-023 — Atualizar classificação após vitória

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-023 |
| **Título** | Registrar vitória e verificar atualização da classificação |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RN22 |
| **Cenário relacionado** | CTN-RES-023 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Organizador autenticado.<br>Partida disponível para resultado.<br>Classificação disponível. |

### Dados de Teste

| Resultado | Pontuação esperada |
|---|---|
| 3 × 0 | Vencedora: 3 pontos / Perdedora: 0 pontos |

### Resultado Obtido

A classificação é atualizada corretamente após a vitória.

---

## CT-RES-024 — Atualizar classificação após empate

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-024 |
| **Título** | Registrar empate e verificar atualização da classificação |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RN22 |
| **Cenário relacionado** | CTN-RES-024 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Organizador autenticado.<br>Partida disponível para resultado. |

### Dados de Teste

| Resultado | Pontuação esperada |
|---|---|
| 1 × 1 | 1 ponto para cada equipe |

### Resultado Obtido

A classificação é atualizada corretamente com 1 ponto para cada equipe.

---

## CT-RES-025 — Atualizar classificação após derrota

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-025 |
| **Título** | Registrar derrota e verificar atualização da classificação |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RN22 |
| **Cenário relacionado** | CTN-RES-025 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Organizador autenticado.<br>Partida disponível para resultado. |

### Dados de Teste

| Resultado | Pontuação esperada |
|---|---|
| 0 × 2 | Vencedora: 3 pontos / Perdedora: 0 pontos |

### Resultado Obtido

A classificação é atualizada corretamente após a derrota.

---

## CT-RES-026 — Atualização automática da classificação

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-026 |
| **Título** | Registrar resultado e verificar atualização automática da classificação |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RN22 |
| **Cenário relacionado** | CTN-RES-026 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Organizador autenticado.<br>Partida disponível para resultado. |

### Resultado Esperado

Após salvar o resultado, a classificação deve ser recalculada automaticamente.

### Resultado Obtido

A classificação é atualizada automaticamente após o registro do resultado.

---

## CT-RES-027 — Atualizar página após registrar resultado

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-027 |
| **Título** | Registrar resultado e atualizar a página para verificar a classificação |
| **Prioridade** | 🟡 Média |
| **Rastreabilidade** | RN22 |
| **Cenário relacionado** | CTN-RES-027 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Resultado registrado e classificação disponível. |

### Resultado Esperado

Após atualizar a página, os dados da classificação devem permanecer atualizados.

### Resultado Obtido

A classificação permanece atualizada após a atualização da página.

---

## CT-RES-028 — Recálculo acumulado da classificação

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-028 |
| **Título** | Registrar resultados de partidas diferentes e verificar o recálculo acumulado |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RN22 |
| **Cenário relacionado** | CTN-RES-028 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Existência de múltiplas partidas envolvendo as equipes. |

### Resultado Esperado

A classificação deve acumular corretamente os resultados de diferentes partidas.

### Resultado Obtido

Os resultados são acumulados corretamente na classificação.

---

# 📈 35. Exibir Classificação

## CT-RES-029 — Verificar posição das equipes

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-029 |
| **Título** | Verificar exibição da posição das equipes |
| **Prioridade** | 🟡 Média |
| **Rastreabilidade** | RF20 |
| **Cenário relacionado** | CTN-RES-029 |
| **Status** | 🟢 Aprovado |
| **Pré-Condições** | Existência de equipes com resultados registrados. |

### Resultado Esperado

A classificação apresenta a posição de cada equipe.

### Resultado Obtido

A posição das equipes é exibida corretamente.

---

## CT-RES-030 — Verificar nome das equipes

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-030 |
| **Título** | Verificar exibição do nome das equipes |
| **Prioridade** | 🟡 Média |
| **Rastreabilidade** | RF20 |
| **Cenário relacionado** | CTN-RES-030 |
| **Status** | 🟢 Aprovado |

### Resultado Esperado

O nome das equipes é apresentado na classificação.

### Resultado Obtido

Os nomes das equipes são exibidos corretamente.

---

## CT-RES-031 — Verificar pontuação das equipes

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-031 |
| **Título** | Verificar exibição da pontuação das equipes |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF20 |
| **Cenário relacionado** | CTN-RES-031 |
| **Status** | 🟢 Aprovado |

### Resultado Esperado

A pontuação de cada equipe é apresentada corretamente.

### Resultado Obtido

A pontuação é exibida corretamente.

---

## CT-RES-032 — Verificar quantidade de jogos

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-032 |
| **Título** | Verificar exibição da quantidade de jogos |
| **Prioridade** | 🟡 Média |
| **Rastreabilidade** | RF20 |
| **Cenário relacionado** | CTN-RES-032 |
| **Status** | 🟢 Aprovado |

### Resultado Esperado

A quantidade de jogos de cada equipe é apresentada.

### Resultado Obtido

A quantidade de jogos é exibida corretamente.

---

## CT-RES-033 — Verificar quantidade de vitórias

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-033 |
| **Título** | Verificar exibição da quantidade de vitórias |
| **Prioridade** | 🟡 Média |
| **Rastreabilidade** | RF20 |
| **Cenário relacionado** | CTN-RES-033 |
| **Status** | 🟢 Aprovado |

### Resultado Esperado

A quantidade de vitórias de cada equipe é apresentada.

### Resultado Obtido

A quantidade de vitórias é exibida corretamente.

---

## CT-RES-034 — Verificar quantidade de empates

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-034 |
| **Título** | Verificar exibição da quantidade de empates |
| **Prioridade** | 🟡 Média |
| **Rastreabilidade** | RF20 |
| **Cenário relacionado** | CTN-RES-034 |
| **Status** | 🟢 Aprovado |

### Resultado Esperado

A quantidade de empates de cada equipe é apresentada.

### Resultado Obtido

A quantidade de empates é exibida corretamente.

---

## CT-RES-035 — Verificar quantidade de derrotas

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-035 |
| **Título** | Verificar exibição da quantidade de derrotas |
| **Prioridade** | 🟡 Média |
| **Rastreabilidade** | RF20 |
| **Cenário relacionado** | CTN-RES-035 |
| **Status** | 🟢 Aprovado |

### Resultado Esperado

A quantidade de derrotas de cada equipe é apresentada.

### Resultado Obtido

A quantidade de derrotas é exibida corretamente.

---

## CT-RES-036 — Verificar saldo de resultados

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-036 |
| **Título** | Verificar atualização do saldo de resultados |
| **Prioridade** | 🟡 Média |
| **Rastreabilidade** | RF20 |
| **Cenário relacionado** | CTN-RES-036 |
| **Status** | 🟢 Aprovado |

### Resultado Esperado

O saldo de resultados é apresentado corretamente na classificação.

### Resultado Obtido

O saldo de resultados é exibido corretamente.

---

# 🏆 36. Pontuação da Classificação

## CT-RES-037 — Vitória concede 3 pontos

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-037 |
| **Título** | Verificar pontuação de uma equipe vencedora |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF19 |
| **Cenário relacionado** | CTN-RES-037 |
| **Status** | 🟢 Aprovado |

### Resultado Esperado

A equipe vencedora recebe 3 pontos.

### Resultado Obtido

A equipe vencedora recebeu 3 pontos corretamente.

---

## CT-RES-038 — Empate concede 1 ponto

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-038 |
| **Título** | Verificar pontuação em caso de empate |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF19 |
| **Cenário relacionado** | CTN-RES-038 |
| **Status** | 🟢 Aprovado |

### Resultado Esperado

Cada equipe recebe 1 ponto.

### Resultado Obtido

Cada equipe recebeu 1 ponto corretamente.

---

## CT-RES-039 — Derrota não concede pontos

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-039 |
| **Título** | Verificar pontuação da equipe perdedora |
| **Prioridade** | 🔴 Alta |
| **Rastreabilidade** | RF19 |
| **Cenário relacionado** | CTN-RES-039 |
| **Status** | 🟢 Aprovado |

### Resultado Esperado

A equipe perdedora não recebe pontos pela partida.

### Resultado Obtido

A equipe perdedora permaneceu com 0 pontos referentes à partida.

---

# 🔢 37. Atualização dos Indicadores

## CT-RES-040 — Incremento de jogos

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-040 |
| **Título** | Verificar incremento de jogos após registrar uma partida |
| **Prioridade** | 🟡 Média |
| **Rastreabilidade** | RF19 |
| **Cenário relacionado** | CTN-RES-040 |
| **Status** | 🟢 Aprovado |

### Resultado Esperado

O número de jogos da equipe é incrementado após o registro do resultado.

### Resultado Obtido

O indicador de jogos é atualizado corretamente.

---

## CT-RES-041 — Incremento de vitórias

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-041 |
| **Título** | Verificar incremento de vitórias após registrar uma vitória |
| **Prioridade** | 🟡 Média |
| **Rastreabilidade** | RF19 |
| **Cenário relacionado** | CTN-RES-041 |
| **Status** | 🟢 Aprovado |

### Resultado Esperado

O indicador de vitórias da equipe vencedora é incrementado.

### Resultado Obtido

O indicador de vitórias é atualizado corretamente.

---

## CT-RES-042 — Incremento de empates

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-042 |
| **Título** | Verificar incremento de empates após registrar um empate |
| **Prioridade** | 🟡 Média |
| **Rastreabilidade** | RF19 |
| **Cenário relacionado** | CTN-RES-042 |
| **Status** | 🟢 Aprovado |

### Resultado Esperado

O indicador de empates das duas equipes é incrementado.

### Resultado Obtido

O indicador de empates é atualizado corretamente.

---

## CT-RES-043 — Incremento de derrotas

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-043 |
| **Título** | Verificar incremento de derrotas após registrar uma derrota |
| **Prioridade** | 🟡 Média |
| **Rastreabilidade** | RF19 |
| **Cenário relacionado** | CTN-RES-043 |
| **Status** | 🟢 Aprovado |

### Resultado Esperado

O indicador de derrotas da equipe perdedora é incrementado.

### Resultado Obtido

O indicador de derrotas é atualizado corretamente.

---

## CT-RES-044 — Atualização do saldo de resultados

| Campo | Descrição |
|---|---|
| **ID** | CTN-RES-044 |
| **Título** | Verificar atualização do saldo de resultados após registrar uma partida |
| **Prioridade** | 🟡 Média |
| **Rastreabilidade** | RF19 |
| **Cenário relacionado** | CTN-RES-044 |
| **Status** | 🟢 Aprovado |

### Resultado Esperado

O saldo de resultados é atualizado de acordo com o resultado registrado.

### Resultado Obtido

O saldo de resultados é atualizado corretamente.