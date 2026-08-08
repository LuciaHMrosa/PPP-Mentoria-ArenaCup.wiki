## 🏆 ArenaCup — Sistema Web de Gerenciamento de Torneios

### 🎯 Sobre o projeto

O **ArenaCup** é uma aplicação Web desenvolvida para o gerenciamento de torneios esportivos, permitindo que organizadores administrem campeonatos e participantes gerenciem suas equipes e inscrições.

O sistema foi desenvolvido como parte de um **Projeto de Portfólio (PPP) da Mentoria de Testes e Qualidade de Software**, tendo como objetivo principal disponibilizar uma aplicação com regras de negócio suficientes para a aplicação prática de técnicas, processos e ferramentas de testes.

O desenvolvimento da aplicação foi realizado com auxílio de Inteligência Artificial, permitindo que o foco principal do projeto fosse direcionado posteriormente para a área de **Qualidade de Software**.

---

## 🎯 Objetivo

O objetivo do ArenaCup é permitir o gerenciamento do ciclo básico de um torneio esportivo:

1. Cadastro e autenticação de usuários;
2. Criação de equipes;
3. Criação de torneios;
4. Inscrição de equipes;
5. Aprovação das inscrições;
6. Geração de partidas;
7. Registro de resultados;
8. Atualização automática da classificação.

A aplicação possui um escopo controlado para permitir sua utilização como objeto de testes dentro do prazo definido para a mentoria.

---

## 🏟️ Modalidades

O ArenaCup contempla três modalidades esportivas:

- ⚽ Futebol
- 🏐 Vôlei
- 🏀 Basquete

A aplicação utiliza um modelo de resultado numérico para as partidas, permitindo representar diferentes modalidades.

Exemplos:

**Futebol**
> 3 × 1

**Basquete**
> 82 × 76

**Vôlei**
> 3 × 2

---

## 👥 Perfis de usuário

O sistema possui dois perfis principais.

### 🧑‍💼 Organizador

Responsável pela administração dos torneios.

Pode:

- criar torneios;
- editar torneios antes do início;
- excluir/encerrar torneios;
- visualizar e gerenciar inscrições;
- aprovar ou recusar inscrições;
- gerar partidas;
- registrar resultados;
- visualizar a classificação.

### 👥 Participante

Responsável pelo gerenciamento de sua equipe.

Pode:

- criar equipe;
- editar equipe;
- excluir equipe;
- solicitar inscrição em torneios;
- visualizar partidas;
- acompanhar resultados;
- acompanhar a classificação.

---

## ⚙️ Funcionalidades principais

### 🔐 Autenticação

- Cadastro;
- Login;
- Logout;
- Controle de acesso por perfil.

### 🏟️ Torneios

- Criar torneio;
- Editar torneio;
- Encerrar torneio;
- Definir modalidade;
- Definir período;
- Definir local;
- Definir limite de equipes.

### 👕 Equipes

- Criar equipe;
- Editar equipe;
- Excluir equipe;
- Definir capitão;
- Definir quantidade de jogadores.

### 📝 Inscrições

- Solicitar inscrição;
- Aprovar inscrição;
- Recusar inscrição;
- Consultar status da inscrição.

### 📅 Partidas

- Gerar confrontos automaticamente;
- Definir data e horário;
- Visualizar partidas.

### 🏅 Resultados

- Registrar placares;
- Visualizar resultados;
- Atualizar automaticamente a classificação.

### 📊 Classificação

A classificação apresenta:

- posição;
- equipe;
- pontos;
- jogos;
- vitórias;
- empates;
- derrotas;
- saldo de resultados.

---

## 📏 Regras de pontuação

A classificação utiliza o seguinte sistema:

| Resultado | Pontos |
|---|---:|
| Vitória | 3 |
| Empate | 1 |
| Derrota | 0 |

Após o registro de um resultado, a classificação das equipes é recalculada automaticamente.

---

## 🚧 Escopo do projeto

O ArenaCup foi desenvolvido com um **MVP de escopo controlado**, priorizando as funcionalidades necessárias para a aplicação prática dos testes.

O projeto não tem como objetivo representar uma solução completa de mercado.

### Fora do escopo

- Banco de dados persistente;
- API REST separada;
- Pagamentos;
- Upload de arquivos;
- Recuperação de senha;
- Funcionalidades de e-sports;
- Outras modalidades esportivas além de Futebol, Vôlei e Basquete.

---

## 🧪 ArenaCup como objeto de testes

Após o desenvolvimento da aplicação, o sistema será utilizado como objeto de estudo para aplicação prática de atividades de **Qualidade de Software**.

Serão produzidos artefatos relacionados ao planejamento, especificação, execução e análise dos testes.

Os defeitos identificados durante a execução serão registrados nas **GitHub Issues**, sem correção durante a etapa de avaliação definida para o projeto.

---

## 📚 Documentação relacionada

- [Requisitos do Sistema](Requisitos-do-Sistema)
- [Tecnologias e Arquitetura](Tecnologias-e-Arquitetura)
- [Política de Testes](Politica-de-Testes)
- [Estratégia de Testes](Estrategia-de-Testes)
- [Plano de Testes](Plano-de-Testes)