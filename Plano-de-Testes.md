# 📋 Plano de Testes

## 🏆 ArenaCup — Sistema Web de Gerenciamento de Torneios

### 📌 Informações do documento

| Informação | Detalhe |
|---|---|
| **Projeto** | ArenaCup |
| **Documento** | Plano de Testes |
| **Versão** | 1.0 |
| **Data** | 06/08/2026 |
| **Responsável** | Lúcia Helena de Melo Rosa |
| **Status** | Em elaboração |

---

## 📜 Histórico de Mudanças

| Versão | Data | Autor | Descrição da alteração |
|---|---|---|---|
| 1.0 | 06/08/2026 | Lúcia Helena de Melo Rosa | Criação inicial do Plano de Testes |

---

# 🎯 1. Objetivo

O presente Plano de Testes tem como objetivo definir o planejamento das atividades de teste do sistema Web ArenaCup, estabelecendo o escopo, itens de teste, recursos, ambiente, critérios, atividades e entregáveis envolvidos no processo.

O plano foi elaborado com base na Política de Testes e na Estratégia de Testes definidas para o projeto.

O objetivo é organizar a execução dos testes de forma estruturada, permitindo registrar os resultados obtidos, identificar defeitos e gerar evidências sobre a qualidade da aplicação.

---

# 🔎 2. Escopo

## 2.1 Escopo dos testes

Serão contempladas as principais funcionalidades disponíveis no MVP do ArenaCup:

- autenticação;
- cadastro de usuários;
- login e logout;
- controle de acesso por perfil;
- gerenciamento de torneios;
- gerenciamento de equipes;
- inscrições em torneios;
- aprovação e recusa de inscrições;
- geração de partidas;
- definição de data e horário das partidas;
- registro de resultados;
- atualização da classificação;
- visualização de torneios;
- visualização de partidas;
- visualização de resultados;
- regras de negócio relacionadas às funcionalidades.

Os testes serão realizados considerando os perfis de **Organizador** e **Participante**.

---

## 2.2 Fora do escopo

Não fazem parte do escopo deste ciclo de testes:

- testes de API REST;
- testes de banco de dados;
- testes de aplicações mobile;
- testes de pagamentos;
- recuperação de senha;
- upload de arquivos;
- funcionalidades não previstas no MVP;
- modalidades esportivas diferentes de Futebol, Vôlei e Basquete;
- testes de performance aprofundados;
- testes de segurança especializados;
- correção dos defeitos encontrados.

O projeto será avaliado como uma aplicação Web.

---

# 🧪 3. Itens de Teste

Os principais itens que serão avaliados durante os testes são:

| Item | Descrição |
|---|---|
| **Autenticação** | Cadastro, login, logout e sessões |
| **Usuários** | Perfis Organizador e Participante |
| **Torneios** | Criação, edição, visualização e encerramento |
| **Equipes** | Criação, edição e exclusão |
| **Inscrições** | Solicitação, aprovação, recusa e consulta |
| **Partidas** | Geração e visualização dos confrontos |
| **Resultados** | Registro e visualização dos resultados |
| **Classificação** | Cálculo e apresentação da classificação |
| **Controle de acesso** | Permissões de acordo com o perfil |
| **Interface** | Formulários, navegação, mensagens e apresentação das informações |

---

# 🎯 4. Objetivos da Execução

Durante a execução dos testes serão priorizados os seguintes objetivos:

- verificar o atendimento aos requisitos funcionais;
- validar as regras de negócio;
- verificar as permissões de cada perfil;
- identificar entradas inválidas que não sejam tratadas corretamente;
- verificar limites definidos pelos requisitos;
- avaliar combinações de condições;
- verificar comportamentos inesperados;
- identificar inconsistências na interface;
- identificar defeitos que possam comprometer as funcionalidades.

---

# 🧭 5. Abordagem de Testes

Os testes serão realizados principalmente de forma manual, diretamente na aplicação Web.

A execução será baseada nos cenários e casos de teste elaborados a partir dos requisitos e regras de negócio.

Também serão realizados testes exploratórios para investigar comportamentos que não estejam necessariamente cobertos pelos casos de teste estruturados.

A abordagem seguirá a Estratégia de Testes definida para o projeto.

---

# 🧩 6. Técnicas de Teste

Serão priorizadas as seguintes técnicas:

### 📏 Análise de Valor-Limite (AVL / BVA)

Utilizada para avaliar valores próximos aos limites definidos pelos requisitos.

### 🧩 Particionamento de Equivalência (PE)

Utilizado para dividir entradas em classes válidas e inválidas.

### 📊 Tabela de Decisão

Utilizada para testar combinações de condições relacionadas às regras de negócio.

### 🔎 Testes Exploratórios

Utilizados para investigar comportamentos inesperados, fluxos alternativos e áreas de maior risco.

### 🧠 Testes Baseados em Heurísticas

Utilizados principalmente como apoio aos testes exploratórios para direcionar a investigação de possíveis problemas.

---

# 👥 7. Perfis de Teste

Os testes serão executados considerando os seguintes perfis:

## 🧑‍💼 Organizador

Serão avaliadas as funcionalidades de:

- criação de torneios;
- edição de torneios;
- encerramento de torneios;
- gerenciamento de inscrições;
- aprovação e recusa de equipes;
- geração de partidas;
- registro de resultados;
- visualização da classificação.

## 👥 Participante

Serão avaliadas as funcionalidades de:

- criação de equipes;
- edição de equipes;
- exclusão de equipes;
- solicitação de inscrição;
- consulta das inscrições;
- visualização de partidas;
- visualização de resultados;
- acompanhamento da classificação.

Também serão realizados testes de acesso indevido para verificar se o participante consegue executar funcionalidades exclusivas do organizador e vice-versa.

---

# 🌐 8. Ambiente de Testes

Os testes serão realizados em ambiente local.

### Configuração prevista

| Componente | Configuração |
|---|---|
| Aplicação | ArenaCup |
| Backend | Node.js |
| Servidor | Express |
| Frontend | HTML, CSS, JavaScript e EJS |
| Framework de interface | Bootstrap 5 |
| Armazenamento | Dados em memória |
| Execução | Ambiente local |
| Navegadores | Definidos durante a execução |

As versões dos navegadores utilizadas serão registradas no momento da execução.

---

# 🗃️ 9. Dados de Teste

Serão utilizados dados específicos para representar diferentes situações de teste.

Entre os dados previstos estão:

### Usuários

- usuário Organizador válido;
- usuário Participante válido;
- credenciais inválidas;
- dados incompletos;
- dados duplicados.

### Equipes

- equipes válidas;
- equipes com dados inválidos;
- equipes duplicadas;
- quantidade de jogadores nos limites definidos.

### Torneios

- torneios válidos;
- torneios com datas inválidas;
- torneios com limite de equipes;
- torneios em diferentes estados.

### Inscrições

- inscrições pendentes;
- inscrições aprovadas;
- inscrições recusadas;
- tentativas de inscrições inválidas.

### Partidas

- partidas geradas;
- partidas com data e horário;
- confrontos válidos;
- situações de conflito.

### Resultados

- resultados válidos;
- valores zero;
- valores negativos;
- resultados de diferentes modalidades.

---

# 🛠️ 10. Ferramentas

As principais ferramentas utilizadas no processo serão:

- **GitHub** — versionamento e gerenciamento do projeto;
- **GitHub Issues** — registro e acompanhamento dos defeitos;
- **Navegadores Web** — execução dos testes;
- **DevTools** — apoio à investigação de comportamentos da aplicação;
- **Ferramentas de automação Web** — caso sejam implementados testes automatizados posteriormente.

---

# 👤 11. Responsabilidades

Por se tratar de um projeto individual desenvolvido no contexto da mentoria, as atividades de qualidade serão centralizadas na responsável pelo projeto.

### Responsável pelos testes

**Lúcia Helena de Melo Rosa**

Responsabilidades:

- elaborar os artefatos de teste;
- analisar os requisitos;
- definir cenários;
- elaborar casos de teste;
- preparar dados de teste;
- executar os testes;
- coletar evidências;
- identificar defeitos;
- registrar defeitos no GitHub Issues;
- consolidar resultados;
- elaborar métricas;
- elaborar o Relatório Final de Testes.

---

# 🚪 12. Critérios de Entrada

A execução dos testes será iniciada quando as condições mínimas forem atendidas:

- aplicação disponível para execução;
- ambiente local configurado;
- funcionalidades previstas no escopo disponíveis para teste;
- requisitos documentados;
- regras de negócio identificadas;
- cenários de teste elaborados;
- casos de teste preparados;
- dados necessários disponíveis;
- acesso ao repositório e ao GitHub Issues.

Caso alguma condição necessária não esteja disponível, a execução poderá ser adiada até que o impedimento seja resolvido.

---

# 🏁 13. Critérios de Saída

A execução planejada será considerada concluída quando:

- os casos de teste planejados tiverem sido executados;
- os resultados das execuções estiverem registrados;
- as evidências relevantes tiverem sido coletadas;
- os defeitos identificados estiverem registrados no GitHub Issues;
- as métricas de execução tiverem sido consolidadas;
- os resultados tiverem sido analisados;
- o Relatório Final de Testes tiver sido elaborado.

A existência de defeitos não impedirá, por si só, o encerramento da atividade de testes.

Os defeitos encontrados serão documentados e permanecerão registrados no GitHub Issues, não sendo realizada sua correção durante este ciclo.

---

# 📅 14. Cronograma de Atividades

As atividades previstas para o processo de testes são:

| Etapa | Atividade | Status |
|---|---|---|
| 1 | Elaboração da Política de Testes | ⬜ |
| 2 | Elaboração da Estratégia de Testes | ⬜ |
| 3 | Elaboração do Plano de Testes | ⬜ |
| 4 | Especificação dos Requisitos | ⬜ |
| 5 | Elaboração dos Cenários de Teste | ⬜ |
| 6 | Elaboração dos Casos de Teste | ⬜ |
| 7 | Construção da Matriz de Rastreabilidade | ⬜ |
| 8 | Preparação dos dados de teste | ⬜ |
| 9 | Execução dos testes | ⬜ |
| 10 | Testes exploratórios | ⬜ |
| 11 | Registro dos defeitos | ⬜ |
| 12 | Consolidação das métricas | ⬜ |
| 13 | Elaboração do Relatório Final | ⬜ |

> **Legenda:** ⬜ Não iniciado | 🔄 Em andamento | ✅ Concluído

As datas específicas das atividades poderão ser atualizadas conforme o andamento do projeto.

---

# ⚠️ 15. Riscos e Contingências

| Risco | Impacto | Contingência |
|---|---|---|
| Prazo limitado para execução | Alto | Priorizar funcionalidades e cenários de maior risco |
| Alterações na aplicação durante os testes | Alto | Atualizar os artefatos impactados e registrar as alterações |
| Dados armazenados apenas em memória | Médio | Recriar os dados necessários após reinicialização |
| Falhas no ambiente local | Médio | Verificar configuração e disponibilidade da aplicação |
| Tempo insuficiente para automação | Baixo | Priorizar os testes manuais planejados |
| Grande quantidade de defeitos | Médio | Priorizar o registro e documentação dos problemas encontrados |

---

# 📦 16. Entregáveis

Ao final do processo serão produzidos os seguintes artefatos:

- 📜 Política de Testes;
- 🧭 Estratégia de Testes;
- 📋 Plano de Testes;
- 📚 Especificação de Requisitos;
- 🗺️ Cenários de Teste;
- 📝 Casos de Teste;
- 🔗 Matriz de Rastreabilidade;
- 📊 Relatório de Execução;
- 📈 Métricas;
- 📑 Relatório Final de Testes.

Os defeitos identificados serão registrados diretamente no **GitHub Issues**.

---

# 🐞 17. Tratamento dos Defeitos

Durante a execução dos testes, qualquer comportamento que não esteja de acordo com o resultado esperado será analisado para determinar se caracteriza um defeito.

Quando confirmado, o problema será registrado no GitHub Issues contendo informações suficientes para sua compreensão e reprodução.

O fluxo adotado será:

**Execução do teste**  
↓  
**Identificação de comportamento inesperado**  
↓  
**Análise do comportamento**  
↓  
**Coleta de evidências**  
↓  
**Registro do defeito no GitHub Issues**

Os defeitos não serão corrigidos durante este ciclo de testes, pois o objetivo do projeto é utilizar a aplicação como objeto de estudo e demonstrar o processo de identificação, documentação e comunicação de problemas.

---

# 🔗 18. Relação com os Demais Artefatos

O Plano de Testes será utilizado como referência para organizar as atividades posteriores.

A sequência planejada será:

**📜 Política de Testes**  
↓  
**🧭 Estratégia de Testes**  
↓  
**📋 Plano de Testes**  
↓  
**📚 Especificação de Requisitos**  
↓  
**🗺️ Cenários de Teste**  
↓  
**📝 Casos de Teste**  
↓  
**🔗 Matriz de Rastreabilidade**  
↓  
**🧪 Execução dos Testes**  
↓  
**🐞 GitHub Issues**  
↓  
**📊 Relatório de Execução + Métricas**  
↓  
**📑 Relatório Final de Testes**

---

# 📌 19. Considerações Finais

Este Plano de Testes estabelece a organização das atividades de qualidade do ArenaCup, considerando o escopo definido para o MVP e os objetivos do projeto de mentoria.

A execução será predominantemente manual e utilizará técnicas de teste estudadas durante a mentoria, especialmente **Análise de Valor-Limite, Particionamento de Equivalência, Tabela de Decisão, Testes Exploratórios e Testes Baseados em Heurísticas**.

Os resultados obtidos durante a execução serão registrados nos respectivos artefatos, enquanto os defeitos identificados serão documentados no GitHub Issues.

O plano poderá ser atualizado caso ocorram alterações relevantes no escopo, ambiente, funcionalidades ou planejamento do projeto.