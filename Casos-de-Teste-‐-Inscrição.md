# 🧪 Casos de Teste - Inscrição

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

## CT-INS-001 — Participante solicitar inscrição de sua equipe em um torneio disponível

| Campo                   | Descrição                                                                                                  |
| ----------------------- | ---------------------------------------------------------------------------------------------------------- |
| **ID**                  | CT-INS-001                                                                                                 |
| **Título**              | Validar solicitação de inscrição de equipe em torneio disponível                                          |
| **Prioridade**          | 🟡 Média                                                                                                   |
| **Rastreabilidade**     | RF10                                                                                                       |
| **Cenário relacionado** | CTN-INS-001                                                                                               |
| **Status**              | 🟢 Aprovado                                                                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Participante autenticado.<br>Equipe cadastrada.<br>Torneio disponível para inscrição. |

### Dados de Teste

| Campo       | Valor          |
| ----------- | -------------- |
| **Equipe**  | Feras          |
| **Torneio** | Torneio Teste  |
| **Status**  | Disponível     |

### Passos

| Passo | Ação                                      | Resultado Esperado                              | Status |
| ----- | ----------------------------------------- | ---------------------------------------------- | ------ |
| 1     | Acessar a área de torneios disponíveis    | Os torneios disponíveis são apresentados       | 🟢     |
| 2     | Selecionar um torneio disponível          | Os dados do torneio são apresentados           | 🟢     |
| 3     | Solicitar a inscrição da equipe Feras     | A solicitação de inscrição é registrada        | 🟢     |

### Pós-Condições

- A solicitação da equipe é registrada no torneio.
- A inscrição fica disponível para análise do organizador.

### Resultado Obtido

O sistema permitiu solicitar a inscrição da equipe em um torneio disponível.

### Observações

O comportamento está de acordo com o esperado.


## CT-INS-002 — Tentar solicitar inscrição sem possuir uma equipe

| Campo                   | Descrição                                                                                         |
| ----------------------- | ------------------------------------------------------------------------------------------------- |
| **ID**                  | CT-INS-002                                                                                        |
| **Título**              | Validar bloqueio de inscrição quando o participante não possui equipe                            |
| **Prioridade**          | 🔴 Alta                                                                                           |
| **Rastreabilidade**     | RF10                                                                                              |
| **Cenário relacionado** | CTN-INS-002                                                                                        |
| **Status**              | 🟢 Aprovado                                                                                       |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Participante autenticado.<br>Participante não possui equipe cadastrada. |

### Dados de Teste

| Campo       | Valor         |
| ----------- | ------------- |
| **Equipe**  | Nenhuma       |
| **Torneio** | Torneio Teste |

### Passos

| Passo | Ação                                   | Resultado Esperado                              | Status |
| ----- | -------------------------------------- | ---------------------------------------------- | ------ |
| 1     | Acessar a área de torneios disponíveis | Os torneios disponíveis são apresentados       | 🟢     |
| 2     | Selecionar um torneio disponível       | Os dados do torneio são apresentados           | 🟢     |
| 3     | Tentar solicitar uma inscrição         | O sistema deve impedir a solicitação           | 🟢     |

### Pós-Condições

- Nenhuma inscrição é criada.

### Resultado Obtido

O sistema não permitiu solicitar inscrição sem que o participante possuísse uma equipe.

### Observações

O comportamento está de acordo com o esperado.


## CT-INS-003 — Tentar solicitar inscrição em torneio inexistente

| Campo                   | Descrição                                                                                  |
| ----------------------- | ------------------------------------------------------------------------------------------ |
| **ID**                  | CT-INS-003                                                                                 |
| **Título**              | Validar comportamento ao tentar solicitar inscrição em torneio inexistente                |
| **Prioridade**          | 🟡 Média                                                                                   |
| **Rastreabilidade**     | RF10                                                                                       |
| **Cenário relacionado** | CTN-INS-003                                                                                |
| **Status**              | 🟢 Aprovado                                                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Participante autenticado.<br>Equipe cadastrada.            |

### Dados de Teste

| Campo       | Valor                    |
| ----------- | ------------------------ |
| **Equipe**  | Feras                    |
| **Torneio** | Torneio inexistente      |

### Passos

| Passo | Ação                                      | Resultado Esperado                              | Status |
| ----- | ----------------------------------------- | ---------------------------------------------- | ------ |
| 1     | Acessar a área de torneios disponíveis    | Os torneios disponíveis são apresentados       | 🟢     |
| 2     | Tentar acessar um torneio inexistente     | O sistema deve impedir o acesso                | 🟢     |
| 3     | Tentar solicitar uma inscrição             | A solicitação não deve ser realizada           | 🟢     |

### Pós-Condições

- Nenhuma inscrição é registrada.

### Resultado Obtido

O sistema não permitiu solicitar inscrição em um torneio inexistente.

### Observações

O comportamento está de acordo com o esperado.


## CT-INS-004 — Tentar solicitar inscrição em torneio encerrado

| Campo                   | Descrição                                                                                         |
| ----------------------- | ------------------------------------------------------------------------------------------------- |
| **ID**                  | CT-INS-004                                                                                        |
| **Título**              | Validar bloqueio de inscrição em torneio encerrado                                                 |
| **Prioridade**          | 🔴 Alta                                                                                           |
| **Rastreabilidade**     | RF10                                                                                              |
| **Cenário relacionado** | CTN-INS-004                                                                                       |
| **Status**              | 🟢 Aprovado                                                                                       |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Participante autenticado.<br>Equipe cadastrada.<br>Torneio encerrado. |

### Dados de Teste

| Campo       | Valor            |
| ----------- | ---------------- |
| **Equipe**  | Feras            |
| **Torneio** | Torneio Encerrado |
| **Status**  | Encerrado        |

### Passos

| Passo | Ação                                   | Resultado Esperado                              | Status |
| ----- | -------------------------------------- | ---------------------------------------------- | ------ |
| 1     | Acessar a área de torneios             | Os torneios são apresentados                  | 🟢     |
| 2     | Localizar um torneio encerrado          | O torneio é identificado como encerrado        | 🟢     |
| 3     | Tentar solicitar a inscrição da equipe | O sistema deve impedir a solicitação           | 🟢     |

### Pós-Condições

- Nenhuma nova inscrição é criada.

### Resultado Obtido

O sistema não permitiu solicitar inscrição em um torneio encerrado.

### Observações

O comportamento está de acordo com o esperado.


## CT-INS-005 — Tentar solicitar novamente a inscrição da mesma equipe no mesmo torneio

| Campo                   | Descrição                                                                                             |
| ----------------------- | ----------------------------------------------------------------------------------------------------- |
| **ID**                  | CT-INS-005                                                                                            |
| **Título**              | Validar bloqueio de inscrição duplicada da mesma equipe no mesmo torneio                              |
| **Prioridade**          | 🔴 Alta                                                                                               |
| **Rastreabilidade**     | RN12                                                                                                  |
| **Cenário relacionado** | CTN-INS-005                                                                                           |
| **Status**              | 🟢 Aprovado                                                                                           |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Participante autenticado.<br>Equipe já possui solicitação no torneio. |

### Dados de Teste

| Campo       | Valor         |
| ----------- | ------------- |
| **Equipe**  | Feras         |
| **Torneio** | Torneio Teste |
| **Inscrição** | Já cadastrada |

### Passos

| Passo | Ação                                             | Resultado Esperado                              | Status |
| ----- | ------------------------------------------------ | ---------------------------------------------- | ------ |
| 1     | Acessar o torneio em que a equipe já está inscrita | Os dados do torneio são apresentados         | 🟢     |
| 2     | Tentar solicitar novamente a inscrição da equipe | O sistema deve impedir a duplicidade           | 🟢     |

### Pós-Condições

- A inscrição existente permanece inalterada.
- Nenhuma segunda inscrição é criada.

### Resultado Obtido

O sistema não permitiu realizar uma segunda inscrição da mesma equipe no mesmo torneio.

### Observações

O comportamento está de acordo com a RN12.


## CT-INS-006 — Solicitar inscrição da mesma equipe em outro torneio

| Campo                   | Descrição                                                                                          |
| ----------------------- | -------------------------------------------------------------------------------------------------- |
| **ID**                  | CT-INS-006                                                                                         |
| **Título**              | Validar inscrição da mesma equipe em torneios diferentes                                           |
| **Prioridade**          | 🟡 Média                                                                                           |
| **Rastreabilidade**     | RN12                                                                                               |
| **Cenário relacionado** | CTN-INS-006                                                                                         |
| **Status**              | 🟢 Aprovado                                                                                        |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Participante autenticado.<br>Equipe cadastrada.<br>Dois torneios disponíveis. |

### Dados de Teste

| Campo        | Valor           |
| ------------ | --------------- |
| **Equipe**   | Feras           |
| **Torneio 1** | Torneio A      |
| **Torneio 2** | Torneio B      |

### Passos

| Passo | Ação                                      | Resultado Esperado                              | Status |
| ----- | ----------------------------------------- | ---------------------------------------------- | ------ |
| 1     | Solicitar inscrição no primeiro torneio   | A solicitação é registrada                     | 🟢     |
| 2     | Acessar outro torneio disponível          | Os dados do segundo torneio são apresentados   | 🟢     |
| 3     | Solicitar inscrição da mesma equipe       | A solicitação é registrada                     | 🟢     |

### Pós-Condições

- A equipe possui solicitações em torneios diferentes.

### Resultado Obtido

O sistema permitiu que a mesma equipe fosse inscrita em outro torneio.

### Observações

O comportamento está de acordo com a RN12.


## CT-INS-007 — Solicitar inscrição quando ainda houver vaga disponível no torneio

| Campo                   | Descrição                                                                                             |
| ----------------------- | ----------------------------------------------------------------------------------------------------- |
| **ID**                  | CT-INS-007                                                                                            |
| **Título**              | Validar inscrição quando há vaga disponível no torneio                                                 |
| **Prioridade**          | 🟡 Média                                                                                              |
| **Rastreabilidade**     | RN13                                                                                                  |
| **Cenário relacionado** | CTN-INS-007                                                                                           |
| **Status**              | 🟢 Aprovado                                                                                           |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Participante autenticado.<br>Equipe cadastrada.<br>Torneio possui vaga. |

### Dados de Teste

| Campo                  | Valor         |
| ---------------------- | ------------- |
| **Equipe**             | Feras         |
| **Torneio**            | Torneio Teste |
| **Limite de equipes**  | 10            |
| **Equipes aprovadas**  | 9             |

### Passos

| Passo | Ação                                      | Resultado Esperado                              | Status |
| ----- | ----------------------------------------- | ---------------------------------------------- | ------ |
| 1     | Acessar o torneio disponível              | Os dados do torneio são apresentados           | 🟢     |
| 2     | Solicitar a inscrição da equipe            | A solicitação é registrada                     | 🟢     |

### Pós-Condições

- A solicitação é registrada para análise do organizador.

### Resultado Obtido

O sistema permitiu solicitar inscrição enquanto havia vaga disponível no torneio.

### Observações

O comportamento está de acordo com a RN13.


## CT-INS-008 — Aprovar inscrição quando a quantidade de equipes aprovadas atingir exatamente o limite máximo

| Campo                   | Descrição                                                                                             |
| ----------------------- | ----------------------------------------------------------------------------------------------------- |
| **ID**                  | CT-INS-008                                                                                            |
| **Título**              | Validar aprovação de inscrição no limite máximo de equipes                                            |
| **Prioridade**          | 🔴 Alta                                                                                               |
| **Rastreabilidade**     | RN13                                                                                                  |
| **Cenário relacionado** | CTN-INS-008                                                                                           |
| **Status**              | 🟢 Aprovado                                                                                           |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Organizador autenticado.<br>Torneio possui uma vaga restante.         |

### Dados de Teste

| Campo                 | Valor         |
| --------------------- | ------------- |
| **Torneio**           | Torneio Teste |
| **Limite**            | 10 equipes    |
| **Equipes aprovadas** | 9             |
| **Solicitação**       | Pendente      |

### Passos

| Passo | Ação                                           | Resultado Esperado                              | Status |
| ----- | ---------------------------------------------- | ---------------------------------------------- | ------ |
| 1     | Acessar as solicitações do torneio             | A solicitação pendente é apresentada           | 🟢     |
| 2     | Aprovar a solicitação                          | A equipe é aprovada e ocupa a última vaga      | 🟢     |

### Pós-Condições

- O torneio possui exatamente 10 equipes aprovadas.

### Resultado Obtido

O sistema permitiu aprovar a inscrição e atingir exatamente o limite máximo de equipes.

### Observações

O comportamento está de acordo com a RN13.


## CT-INS-009 — Tentar aprovar inscrição quando o torneio já atingiu o limite máximo de equipes

| Campo                   | Descrição                                                                                             |
| ----------------------- | ----------------------------------------------------------------------------------------------------- |
| **ID**                  | CT-INS-009                                                                                            |
| **Título**              | Validar bloqueio de aprovação após atingir o limite máximo de equipes                                |
| **Prioridade**          | 🔴 Alta                                                                                               |
| **Rastreabilidade**     | RN13                                                                                                  |
| **Cenário relacionado** | CTN-INS-009                                                                                           |
| **Status**              | 🟢 Aprovado                                                                                           |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Organizador autenticado.<br>Torneio já possui o limite máximo de equipes aprovadas. |

### Dados de Teste

| Campo                 | Valor         |
| --------------------- | ------------- |
| **Torneio**           | Torneio Teste |
| **Limite**            | 10 equipes    |
| **Equipes aprovadas** | 10            |
| **Solicitação**       | Pendente      |

### Passos

| Passo | Ação                                           | Resultado Esperado                              | Status |
| ----- | ---------------------------------------------- | ---------------------------------------------- | ------ |
| 1     | Acessar as solicitações do torneio             | A solicitação pendente é apresentada           | 🟢     |
| 2     | Tentar aprovar a solicitação                   | O sistema deve impedir a aprovação             | 🟢     |

### Pós-Condições

- A quantidade de equipes aprovadas permanece no limite máximo.
- A solicitação não é aprovada.

### Resultado Obtido

O sistema não permitiu aprovar uma nova equipe após o torneio atingir o limite máximo.

### Observações

O comportamento está de acordo com a RN13.


## CT-INS-010 — Solicitar inscrição antes do início do torneio

| Campo                   | Descrição                                                                                             |
| ----------------------- | ----------------------------------------------------------------------------------------------------- |
| **ID**                  | CT-INS-010                                                                                            |
| **Título**              | Validar solicitação de inscrição antes do início do torneio                                           |
| **Prioridade**          | 🟡 Média                                                                                              |
| **Rastreabilidade**     | RN14                                                                                                  |
| **Cenário relacionado** | CTN-INS-010                                                                                           |
| **Status**              | 🟢 Aprovado                                                                                           |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Participante autenticado.<br>Equipe cadastrada.<br>Torneio ainda não iniciado. |

### Dados de Teste

| Campo                 | Valor                  |
| --------------------- | ---------------------- |
| **Equipe**            | Feras                  |
| **Torneio**           | Torneio Futuro         |
| **Data de início**    | Data posterior à atual |
| **Status**             | Não iniciado           |

### Passos

| Passo | Ação                                      | Resultado Esperado                              | Status |
| ----- | ----------------------------------------- | ---------------------------------------------- | ------ |
| 1     | Acessar os torneios disponíveis           | O torneio é apresentado                        | 🟢     |
| 2     | Selecionar o torneio                     | Os dados do torneio são apresentados           | 🟢     |
| 3     | Solicitar a inscrição da equipe           | A solicitação é registrada                     | 🟢     |

### Pós-Condições

- A solicitação de inscrição fica registrada como pendente.

### Resultado Obtido

O sistema permitiu solicitar a inscrição antes do início do torneio.

### Observações

O comportamento está de acordo com a RN14.


## CT-INS-011 — Tentar solicitar inscrição no dia do início do torneio

| Campo                   | Descrição                                                                                                  |
| ----------------------- | ---------------------------------------------------------------------------------------------------------- |
| **ID**                  | CT-INS-011                                                                                                 |
| **Título**              | Validar bloqueio de inscrição no dia do início do torneio                                                  |
| **Prioridade**          | 🔴 Alta                                                                                                    |
| **Rastreabilidade**     | RN14                                                                                                       |
| **Cenário relacionado** | CTN-INS-011                                                                                               |
| **Status**              | 🟢 Aprovado                                                                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Participante autenticado.<br>Equipe cadastrada.<br>Torneio com início na data atual. |

### Dados de Teste

| Campo                 | Valor       |
| --------------------- | ----------- |
| **Equipe**            | Feras       |
| **Torneio**           | Torneio Teste |
| **Data de início**    | Data atual  |
| **Status**            | Iniciado    |

### Passos

| Passo | Ação                                         | Resultado Esperado                                | Status |
| ----- | -------------------------------------------- | ------------------------------------------------- | ------ |
| 1     | Acessar os torneios disponíveis              | Os torneios disponíveis são apresentados         | 🟢     |
| 2     | Localizar o torneio com início na data atual | O torneio é apresentado como iniciado            | 🟢     |
| 3     | Tentar solicitar a inscrição da equipe       | O sistema deve impedir a solicitação             | 🟢     |

### Pós-Condições

- A equipe não é inscrita no torneio.
- Nenhuma nova solicitação é registrada.

### Resultado Obtido

O sistema não permitiu solicitar a inscrição de uma equipe no dia de início do torneio.

### Observações

O comportamento está de acordo com a RN14, que determina que não é permitido inscrever equipes após o início do torneio.


## CT-INS-012 — Tentar solicitar inscrição após o início do torneio

| Campo                   | Descrição                                                                                                  |
| ----------------------- | ---------------------------------------------------------------------------------------------------------- |
| **ID**                  | CT-INS-012                                                                                                 |
| **Título**              | Validar bloqueio de inscrição após o início do torneio                                                     |
| **Prioridade**          | 🔴 Alta                                                                                                    |
| **Rastreabilidade**     | RN14                                                                                                       |
| **Cenário relacionado** | CTN-INS-012                                                                                               |
| **Status**              | 🟢 Aprovado                                                                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Participante autenticado.<br>Equipe cadastrada.<br>Torneio já iniciado.    |

### Dados de Teste

| Campo                 | Valor                 |
| --------------------- | --------------------- |
| **Equipe**            | Feras                 |
| **Torneio**           | Torneio Teste         |
| **Data de início**    | Data anterior à atual |
| **Status**            | Iniciado              |

### Passos

| Passo | Ação                                       | Resultado Esperado                                | Status |
| ----- | ------------------------------------------ | ------------------------------------------------- | ------ |
| 1     | Acessar os torneios disponíveis             | Os torneios disponíveis são apresentados         | 🟢     |
| 2     | Localizar um torneio que já foi iniciado    | O torneio é apresentado como iniciado            | 🟢     |
| 3     | Tentar solicitar a inscrição da equipe      | O sistema deve impedir a solicitação             | 🟢     |

### Pós-Condições

- A equipe não é inscrita no torneio.
- Nenhuma nova solicitação é registrada.

### Resultado Obtido

O sistema não permitiu solicitar a inscrição de uma equipe após o início do torneio.

### Observações

O comportamento está de acordo com a RN14, que determina que não é permitido inscrever equipes após o início do torneio.

## CT-INS-013 — Aprovar solicitação de inscrição pendente

| Campo                   | Descrição                                                                                                      |
| ----------------------- | -------------------------------------------------------------------------------------------------------------- |
| **ID**                  | CT-INS-013                                                                                                     |
| **Título**              | Validar aprovação de solicitação de inscrição com status Pendente                                             |
| **Prioridade**          | 🟡 Média                                                                                                       |
| **Rastreabilidade**     | RF11                                                                                                           |
| **Cenário relacionado** | CTN-INS-013                                                                                                    |
| **Status**              | 🟢 Aprovado                                                                                                    |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Organizador autenticado.<br>Existe uma solicitação de inscrição pendente.    |

### Dados de Teste

| Campo          | Valor            |
| -------------- | ---------------- |
| **Torneio**    | Torneio Teste    |
| **Equipe**     | Feras            |
| **Status**     | Pendente         |

### Passos

| Passo | Ação                                      | Resultado Esperado                              | Status |
| ----- | ----------------------------------------- | ---------------------------------------------- | ------ |
| 1     | Acessar o gerenciamento de inscrições     | As solicitações são apresentadas               | 🟢     |
| 2     | Localizar uma solicitação com status Pendente | A solicitação é apresentada                 | 🟢     |
| 3     | Aprovar a solicitação                    | A inscrição é aprovada com sucesso             | 🟢     |

### Pós-Condições

- A inscrição passa para o status Aprovada.
- A equipe passa a fazer parte das equipes aprovadas do torneio.

### Resultado Obtido

O sistema permitiu que o organizador aprovasse uma solicitação de inscrição pendente.

### Observações

O comportamento está de acordo com o esperado.


## CT-INS-014 — Aprovar inscrição com status Pendente

| Campo                   | Descrição                                                                                              |
| ----------------------- | ------------------------------------------------------------------------------------------------------ |
| **ID**                  | CT-INS-014                                                                                             |
| **Título**              | Validar comportamento da opção de aprovação para inscrição Pendente                                   |
| **Prioridade**          | 🟡 Média                                                                                                |
| **Rastreabilidade**     | RF11                                                                                                    |
| **Cenário relacionado** | CTN-INS-014                                                                                             |
| **Status**              | 🟢 Aprovado                                                                                             |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Organizador autenticado.<br>Existe uma inscrição com status Pendente. |

### Dados de Teste

| Campo       | Valor         |
| ----------- | ------------- |
| **Torneio** | Torneio Teste |
| **Equipe**  | Feras         |
| **Status**  | Pendente      |

### Passos

| Passo | Ação                                   | Resultado Esperado                              | Status |
| ----- | -------------------------------------- | ---------------------------------------------- | ------ |
| 1     | Acessar o gerenciamento de inscrições  | As solicitações são apresentadas               | 🟢     |
| 2     | Localizar a inscrição Pendente         | A inscrição é apresentada                      | 🟢     |
| 3     | Verificar as opções disponíveis        | A opção de aprovar está disponível             | 🟢     |
| 4     | Aprovar a inscrição                    | O status é alterado para Aprovada              | 🟢     |

### Pós-Condições

- A inscrição permanece registrada como Aprovada.

### Resultado Obtido

A opção de aprovação estava disponível para a inscrição com status Pendente e a alteração para Aprovada foi realizada corretamente.

### Observações

O comportamento está de acordo com o esperado.


## CT-INS-015 — Tentar aprovar uma inscrição já Aprovada

| Campo                   | Descrição                                                                                                  |
| ----------------------- | ---------------------------------------------------------------------------------------------------------- |
| **ID**                  | CT-INS-015                                                                                                 |
| **Título**              | Validar bloqueio de aprovação de inscrição já Aprovada                                                     |
| **Prioridade**          | 🔴 Alta                                                                                                    |
| **Rastreabilidade**     | RF11                                                                                                       |
| **Cenário relacionado** | CTN-INS-015                                                                                               |
| **Status**              | 🟢 Aprovado                                                                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Organizador autenticado.<br>Existe uma inscrição com status Aprovada.   |

### Dados de Teste

| Campo       | Valor         |
| ----------- | ------------- |
| **Torneio** | Torneio Teste |
| **Equipe**  | Feras         |
| **Status**  | Aprovada      |

### Passos

| Passo | Ação                                  | Resultado Esperado                              | Status |
| ----- | ------------------------------------- | ---------------------------------------------- | ------ |
| 1     | Acessar o gerenciamento de inscrições | As solicitações são apresentadas               | 🟢     |
| 2     | Localizar a inscrição Aprovada        | A inscrição é apresentada                      | 🟢     |
| 3     | Verificar as opções disponíveis       | O sistema não deve permitir nova aprovação    | 🟢     |

### Pós-Condições

- A inscrição permanece com status Aprovada.
- Nenhuma nova alteração é realizada.

### Resultado Obtido

O sistema não permitiu aprovar novamente uma inscrição que já estava Aprovada.

### Observações

O comportamento está de acordo com o esperado.


## CT-INS-016 — Tentar aprovar uma inscrição já Recusada

| Campo                   | Descrição                                                                                                  |
| ----------------------- | ---------------------------------------------------------------------------------------------------------- |
| **ID**                  | CT-INS-016                                                                                                 |
| **Título**              | Validar bloqueio de aprovação de inscrição já Recusada                                                     |
| **Prioridade**          | 🔴 Alta                                                                                                    |
| **Rastreabilidade**     | RF11                                                                                                       |
| **Cenário relacionado** | CTN-INS-016                                                                                               |
| **Status**              | 🟢 Aprovado                                                                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Organizador autenticado.<br>Existe uma inscrição com status Recusada.   |

### Dados de Teste

| Campo       | Valor         |
| ----------- | ------------- |
| **Torneio** | Torneio Teste |
| **Equipe**  | Feras         |
| **Status**  | Recusada      |

### Passos

| Passo | Ação                                  | Resultado Esperado                              | Status |
| ----- | ------------------------------------- | ---------------------------------------------- | ------ |
| 1     | Acessar o gerenciamento de inscrições | As solicitações são apresentadas               | 🟢     |
| 2     | Localizar a inscrição Recusada        | A inscrição é apresentada                      | 🟢     |
| 3     | Verificar as opções disponíveis       | O sistema não deve permitir aprovação          | 🟢     |

### Pós-Condições

- A inscrição permanece com status Recusada.

### Resultado Obtido

O sistema não permitiu aprovar uma inscrição que já estava Recusada.

### Observações

O comportamento está de acordo com o esperado.


## CT-INS-017 — Participante tentar aprovar uma solicitação de inscrição

| Campo                   | Descrição                                                                                               |
| ----------------------- | ------------------------------------------------------------------------------------------------------- |
| **ID**                  | CT-INS-017                                                                                              |
| **Título**              | Validar restrição de aprovação de inscrições para participantes                                       |
| **Prioridade**          | 🔴 Alta                                                                                                 |
| **Rastreabilidade**     | RN15                                                                                                    |
| **Cenário relacionado** | CTN-INS-017                                                                                              |
| **Status**              | 🟢 Aprovado                                                                                             |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Participante autenticado.<br>Existe uma solicitação Pendente.          |

### Dados de Teste

| Campo       | Valor         |
| ----------- | ------------- |
| **Torneio** | Torneio Teste |
| **Equipe**  | Feras         |
| **Status**  | Pendente      |

### Passos

| Passo | Ação                                  | Resultado Esperado                              | Status |
| ----- | ------------------------------------- | ---------------------------------------------- | ------ |
| 1     | Acessar a área de inscrições          | As informações disponíveis ao participante são apresentadas | 🟢 |
| 2     | Localizar a solicitação de inscrição  | A solicitação é apresentada                    | 🟢     |
| 3     | Verificar as ações disponíveis        | A opção de aprovação não deve estar disponível | 🟢     |

### Pós-Condições

- A inscrição permanece com status Pendente.
- Nenhuma aprovação é realizada.

### Resultado Obtido

O participante não possui acesso à funcionalidade de aprovação de inscrições.

### Observações

O comportamento está de acordo com a RN15.


## CT-INS-018 — Usuário não autenticado tentar aprovar uma solicitação de inscrição

| Campo                   | Descrição                                                                                              |
| ----------------------- | ------------------------------------------------------------------------------------------------------ |
| **ID**                  | CT-INS-018                                                                                             |
| **Título**              | Validar restrição de aprovação para usuário não autenticado                                            |
| **Prioridade**          | 🔴 Alta                                                                                                 |
| **Rastreabilidade**     | RN15                                                                                                    |
| **Cenário relacionado** | CTN-INS-018                                                                                              |
| **Status**              | 🟢 Aprovado                                                                                             |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Existe uma solicitação de inscrição Pendente.<br>Usuário não autenticado. |

### Dados de Teste

| Campo       | Valor         |
| ----------- | ------------- |
| **Torneio** | Torneio Teste |
| **Equipe**  | Feras         |
| **Status**  | Pendente      |

### Passos

| Passo | Ação                                  | Resultado Esperado                              | Status |
| ----- | ------------------------------------- | ---------------------------------------------- | ------ |
| 1     | Acessar a funcionalidade de inscrições | O sistema deve impedir o acesso               | 🟢     |
| 2     | Tentar acessar uma solicitação        | O sistema deve impedir o acesso                | 🟢     |
| 3     | Tentar aprovar a inscrição            | A aprovação não deve ser realizada             | 🟢     |

### Pós-Condições

- A inscrição permanece com status Pendente.

### Resultado Obtido

O sistema não permitiu que um usuário não autenticado acessasse ou aprovasse uma solicitação de inscrição.

### Observações

O comportamento está de acordo com o esperado.


## CT-INS-019 — Recusar solicitação de inscrição pendente

| Campo                   | Descrição                                                                                                      |
| ----------------------- | -------------------------------------------------------------------------------------------------------------- |
| **ID**                  | CT-INS-019                                                                                                     |
| **Título**              | Validar recusa de solicitação de inscrição com status Pendente                                               |
| **Prioridade**          | 🟡 Média                                                                                                       |
| **Rastreabilidade**     | RF12                                                                                                           |
| **Cenário relacionado** | CTN-INS-019                                                                                                    |
| **Status**              | 🟢 Aprovado                                                                                                    |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Organizador autenticado.<br>Existe uma solicitação de inscrição pendente.    |

### Dados de Teste

| Campo       | Valor         |
| ----------- | ------------- |
| **Torneio** | Torneio Teste |
| **Equipe**  | Feras         |
| **Status**  | Pendente      |

### Passos

| Passo | Ação                                      | Resultado Esperado                              | Status |
| ----- | ----------------------------------------- | ---------------------------------------------- | ------ |
| 1     | Acessar o gerenciamento de inscrições     | As solicitações são apresentadas               | 🟢     |
| 2     | Localizar uma solicitação com status Pendente | A solicitação é apresentada                 | 🟢     |
| 3     | Recusar a solicitação                     | A inscrição é recusada com sucesso             | 🟢     |

### Pós-Condições

- A inscrição passa para o status Recusada.

### Resultado Obtido

O sistema permitiu que o organizador recusasse uma solicitação de inscrição pendente.

### Observações

O comportamento está de acordo com o esperado.


## CT-INS-020 — Tentar recusar uma inscrição já Aprovada

| Campo                   | Descrição                                                                                                  |
| ----------------------- | ---------------------------------------------------------------------------------------------------------- |
| **ID**                  | CT-INS-020                                                                                                 |
| **Título**              | Validar bloqueio de recusa de inscrição já Aprovada                                                        |
| **Prioridade**          | 🔴 Alta                                                                                                    |
| **Rastreabilidade**     | RF12                                                                                                       |
| **Cenário relacionado** | CTN-INS-020                                                                                               |
| **Status**              | 🟢 Aprovado                                                                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Organizador autenticado.<br>Existe uma inscrição com status Aprovada.   |

### Dados de Teste

| Campo       | Valor         |
| ----------- | ------------- |
| **Torneio** | Torneio Teste |
| **Equipe**  | Feras         |
| **Status**  | Aprovada      |

### Passos

| Passo | Ação                                  | Resultado Esperado                              | Status |
| ----- | ------------------------------------- | ---------------------------------------------- | ------ |
| 1     | Acessar o gerenciamento de inscrições | As solicitações são apresentadas               | 🟢     |
| 2     | Localizar a inscrição Aprovada        | A inscrição é apresentada                      | 🟢     |
| 3     | Verificar as opções disponíveis       | O sistema não deve permitir a recusa           | 🟢     |

### Pós-Condições

- A inscrição permanece com status Aprovada.

### Resultado Obtido

O sistema não permitiu recusar uma inscrição que já estava Aprovada.

### Observações

O comportamento está de acordo com o esperado.


## CT-INS-021 — Tentar recusar uma inscrição já Recusada

| Campo                   | Descrição                                                                                                  |
| ----------------------- | ---------------------------------------------------------------------------------------------------------- |
| **ID**                  | CT-INS-021                                                                                                 |
| **Título**              | Validar bloqueio de recusa de inscrição já Recusada                                                        |
| **Prioridade**          | 🔴 Alta                                                                                                    |
| **Rastreabilidade**     | RF12                                                                                                       |
| **Cenário relacionado** | CTN-INS-021                                                                                               |
| **Status**              | 🟢 Aprovado                                                                                                |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Organizador autenticado.<br>Existe uma inscrição com status Recusada.   |

### Dados de Teste

| Campo       | Valor         |
| ----------- | ------------- |
| **Torneio** | Torneio Teste |
| **Equipe**  | Feras         |
| **Status**  | Recusada      |

### Passos

| Passo | Ação                                  | Resultado Esperado                              | Status |
| ----- | ------------------------------------- | ---------------------------------------------- | ------ |
| 1     | Acessar o gerenciamento de inscrições | As solicitações são apresentadas               | 🟢     |
| 2     | Localizar a inscrição Recusada        | A inscrição é apresentada                      | 🟢     |
| 3     | Verificar as opções disponíveis       | O sistema não deve permitir nova recusa        | 🟢     |

### Pós-Condições

- A inscrição permanece com status Recusada.

### Resultado Obtido

O sistema não permitiu recusar novamente uma inscrição que já estava Recusada.

### Observações

O comportamento está de acordo com o esperado.


## CT-INS-022 — Participante tentar recusar uma solicitação de inscrição

| Campo                   | Descrição                                                                                               |
| ----------------------- | ------------------------------------------------------------------------------------------------------- |
| **ID**                  | CT-INS-022                                                                                              |
| **Título**              | Validar restrição de recusa de inscrições para participantes                                           |
| **Prioridade**          | 🔴 Alta                                                                                                 |
| **Rastreabilidade**     | RF12                                                                                                    |
| **Cenário relacionado** | CTN-INS-022                                                                                              |
| **Status**              | 🟢 Aprovado                                                                                             |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Participante autenticado.<br>Existe uma solicitação Pendente.          |

### Dados de Teste

| Campo       | Valor         |
| ----------- | ------------- |
| **Torneio** | Torneio Teste |
| **Equipe**  | Feras         |
| **Status**  | Pendente      |

### Passos

| Passo | Ação                                  | Resultado Esperado                              | Status |
| ----- | ------------------------------------- | ---------------------------------------------- | ------ |
| 1     | Acessar a área de inscrições          | As informações disponíveis ao participante são apresentadas | 🟢 |
| 2     | Localizar a solicitação de inscrição  | A solicitação é apresentada                    | 🟢     |
| 3     | Verificar as ações disponíveis        | A opção de recusa não deve estar disponível   | 🟢     |

### Pós-Condições

- A inscrição permanece com status Pendente.
- Nenhuma recusa é realizada.

### Resultado Obtido

O participante não possui acesso à funcionalidade de recusa de inscrições.

### Observações

O comportamento está de acordo com o esperado.


## CT-INS-023 — Usuário não autenticado tentar recusar uma solicitação de inscrição

| Campo                   | Descrição                                                                                              |
| ----------------------- | ------------------------------------------------------------------------------------------------------ |
| **ID**                  | CT-INS-023                                                                                             |
| **Título**              | Validar restrição de recusa para usuário não autenticado                                              |
| **Prioridade**          | 🔴 Alta                                                                                                 |
| **Rastreabilidade**     | RF12                                                                                                    |
| **Cenário relacionado** | CTN-INS-023                                                                                              |
| **Status**              | 🟢 Aprovado                                                                                             |
| **Pré-Condições**       | Sistema ArenaCup disponível.<br>Existe uma solicitação de inscrição Pendente.<br>Usuário não autenticado. |

### Dados de Teste

| Campo       | Valor         |
| ----------- | ------------- |
| **Torneio** | Torneio Teste |
| **Equipe**  | Feras         |
| **Status**  | Pendente      |

### Passos

| Passo | Ação                                    | Resultado Esperado                              | Status |
| ----- | --------------------------------------- | ---------------------------------------------- | ------ |
| 1     | Acessar a funcionalidade de inscrições  | O sistema deve impedir o acesso                | 🟢     |
| 2     | Tentar acessar uma solicitação         | O sistema deve impedir o acesso                | 🟢     |
| 3     | Tentar recusar a inscrição              | A recusa não deve ser realizada                | 🟢     |

### Pós-Condições

- A inscrição permanece com status Pendente.

### Resultado Obtido

O sistema não permitiu que um usuário não autenticado acessasse ou recusasse uma solicitação de inscrição.

### Observações

O comportamento está de acordo com o esperado.