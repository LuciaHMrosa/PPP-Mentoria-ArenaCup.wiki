## 📋 Requisitos do Sistema

## 🎯 Objetivo

Esta documentação apresenta os requisitos funcionais e as regras de negócio que definem o comportamento esperado da aplicação ArenaCup.

Os requisitos servem como base para a elaboração dos cenários, casos de teste e matriz de rastreabilidade.

---

# 👥 Usuários

## RF01 — Cadastro de usuário

O sistema deve permitir o cadastro de usuários informando:

- Nome;
- E-mail;
- Senha;
- Perfil.

Os perfis disponíveis são:

- Organizador;
- Participante.

## RF02 — Login

O sistema deve permitir que usuários autenticados realizem login utilizando e-mail e senha.

## RF03 — Logout

O sistema deve permitir o encerramento da sessão do usuário.

---

# 🏟️ Torneios

## RF04 — Criar torneio

Usuários com perfil de Organizador devem poder criar torneios informando:

- Nome;
- Modalidade;
- Data de início;
- Data de término;
- Local;
- Número máximo de equipes.

## RF05 — Editar torneio

O Organizador deve poder editar as informações do torneio antes do início da competição.

## RF06 — Encerrar torneio

O Organizador deve poder encerrar um torneio.

---

# 👕 Equipes

## RF07 — Criar equipe

Participantes devem poder criar equipes informando:

- Nome da equipe;
- Capitão;
- Quantidade de jogadores.

## RF08 — Editar equipe

O participante deve poder editar sua equipe.

## RF09 — Excluir equipe

O participante deve poder excluir sua equipe.

---

# 📝 Inscrições

## RF10 — Solicitar inscrição

Participantes devem poder solicitar a inscrição de suas equipes em torneios disponíveis.

## RF11 — Aprovar inscrição

Organizadores devem poder aprovar solicitações de inscrição.

## RF12 — Recusar inscrição

Organizadores devem poder recusar solicitações de inscrição.

## RF13 — Consultar status da inscrição

O sistema deve apresentar o status da inscrição:

- Pendente;
- Aprovada;
- Recusada.

---

# 📅 Partidas

## RF14 — Gerar partidas

O Organizador deve poder gerar automaticamente os confrontos entre as equipes participantes.

## RF15 — Visualizar partidas

Usuários devem poder visualizar os confrontos gerados.

## RF16 — Definir data e horário

Cada partida deve possuir data e horário.

---

# 🏅 Resultados

## RF17 — Registrar resultado

O Organizador deve poder registrar o resultado de uma partida utilizando valores numéricos para cada equipe.

## RF18 — Visualizar resultado

Participantes devem poder visualizar os resultados das partidas.

## RF19 — Atualizar classificação

Após o registro de um resultado, o sistema deve atualizar automaticamente a classificação do torneio.

---

# 📊 Classificação

## RF20 — Exibir classificação

O sistema deve apresentar a classificação das equipes participantes contendo:

- Posição;
- Equipe;
- Pontos;
- Jogos;
- Vitórias;
- Empates;
- Derrotas;
- Saldo de resultados.

---

# 📏 Regras de negócio

## Usuários

### RN01
O e-mail deve ser único.

### RN02
A senha deve possuir no mínimo 6 caracteres.

### RN03
O usuário deve possuir apenas um perfil.

---

## Torneios

### RN04
A data final não pode ser anterior à data inicial.

### RN05
O número máximo de equipes deve ser maior que zero.

### RN06
Apenas organizadores podem criar torneios.

### RN07
Após o início do torneio, não será permitido editar suas configurações principais.

---

## Equipes

### RN08
O nome da equipe deve ser único.

### RN09
O capitão é obrigatório.

### RN10
A quantidade de jogadores deve ser maior que zero.

### RN11
Uma equipe pertence a apenas um participante.

---

## Inscrições

### RN12
Uma equipe não pode se inscrever duas vezes no mesmo torneio.

### RN13
Não é permitido ultrapassar o limite máximo de equipes.

### RN14
Não é permitido inscrever equipes após o início do torneio.

### RN15
Apenas organizadores podem aprovar inscrições.

---

## Partidas

### RN16
Uma equipe não pode jogar contra ela mesma.

### RN17
Não pode existir confronto duplicado.

### RN18
Cada partida deve possuir data e horário.

### RN19
Uma equipe não pode possuir duas partidas no mesmo horário.

---

## Resultados

### RN20
O placar não pode conter valores negativos.

### RN21
Apenas organizadores podem registrar resultados.

### RN22
Após registrar um resultado, a classificação deve ser recalculada automaticamente.

### RN23
Participantes podem visualizar resultados, mas não podem alterá-los.

---

# 🔗 Utilização nos testes

Os requisitos e regras de negócio serão utilizados como base para:

- Cenários de Teste;
- Casos de Teste;
- Matriz de Rastreabilidade;
- Execução dos testes;
- Identificação de defeitos;
- Métricas de cobertura.