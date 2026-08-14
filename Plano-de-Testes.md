# 📋 Plano de Testes

## 🏆 ArenaCup — Sistema Web de Gerenciamento de Torneios

**Baseado na ISO/IEC/IEEE 29119-3**

### 📌 Informações do documento

| **Informação** | **Detalhe** |
| --------------------- | ------------------------- |
| **Projeto** | ArenaCup |
| **Documento** | Plano de Testes |
| **Versão** | 1.2 |
| **Data** | 14/08/2026 |
| **Responsável** | Lúcia Helena de Melo Rosa |
| **Status** | Em execução / revisão |

---

# 📜 Histórico de Mudanças

| **Versão** | **Data** | **Autor** | **Descrição da alteração** |
| ---------- | -------- | --------- | -------------------------- |
| 1.0 | 06/08/2026 | Lúcia Helena de Melo Rosa | Criação inicial do Plano de Testes |
| 1.1 | 12/08/2026 | Lúcia Helena de Melo Rosa | Atualização do plano após a elaboração e execução dos cenários e casos de teste, incluindo ajustes de escopo, técnicas, critérios e artefatos relacionados |
| 1.2 | 14/08/2026 | Lúcia Helena de Melo Rosa | Inclusão da automação de testes Web com Playwright, definição dos fluxos automatizados e atualização das atividades, ferramentas e entregáveis relacionados à automação |

---

# 🎯 1. Objetivo

O presente Plano de Testes tem como objetivo definir o planejamento e a organização das atividades de teste do sistema Web ArenaCup, estabelecendo o escopo, itens de teste, condições, recursos, ambiente, critérios, técnicas, atividades e entregáveis envolvidos no processo.

O plano foi elaborado com base na Política de Testes e na Estratégia de Testes definidas para o projeto, considerando também o escopo real da aplicação desenvolvida.

O objetivo é organizar as atividades de teste de forma estruturada, permitindo especificar, executar, registrar e analisar os testes realizados, além de documentar os defeitos identificados durante o processo.

A execução dos testes contempla tanto testes manuais quanto testes automatizados Web, utilizando o Playwright para automatizar fluxos selecionados e apoiar principalmente atividades de regressão e repetição de cenários.

---

# 🏆 2. Épico e Estimativa Geral de Esforço em Testes

O ArenaCup será tratado como um projeto único de teste, contemplando as principais funcionalidades do sistema Web.

O esforço de testes será distribuído de acordo com a complexidade, criticidade e quantidade de regras de negócio de cada funcionalidade.

| **Épico / Funcionalidade** | **Prioridade** | **Esforço relativo** |
| ---------------------------------------------------- | ----- | ----- |
| Autenticação e usuários | Alta | Médio |
| Equipes | Alta | Médio |
| Torneios | Alta | Alto |
| Inscrições | Alta | Alto |
| Partidas | Alta | Alto |
| Resultados | Alta | Alto |
| Classificação | Alta | Alto |
| Interface e navegação | Média | Médio |
| Testes exploratórios | Alta | Médio |
| Automação de testes Web | Alta | Médio |

A maior concentração de esforço será direcionada às funcionalidades que possuem maior quantidade de regras de negócio e dependências entre funcionalidades, especialmente inscrições, partidas, resultados e classificação.

A automação será direcionada inicialmente aos fluxos Web considerados relevantes para repetição e regressão, sem substituir a execução dos testes manuais e exploratórios.

---

# 👤 3. User Stories e Estimativa de Esforço em Testes

As funcionalidades do ArenaCup serão relacionadas aos requisitos funcionais documentados no projeto e utilizadas como referência para definição dos cenários e casos de teste.

| **Código** | **Descrição** | **Esforço** |
| -------------------------- | ----------------------------------- | ----- |
| RF01 | Cadastro de usuário | Médio |
| RF02 | Login | Médio |
| RF03 | Logout | Baixo |
| RF04 | Criar torneio | Alto |
| RF05 | Editar torneio | Médio |
| RF06 | Gerenciar equipes | Alto |
| RF10 | Solicitar inscrição | Alto |
| RF11 | Aprovar inscrição | Alto |
| RF12 | Recusar inscrição | Médio |
| RF14 | Gerar partidas | Alto |
| RF15 | Visualizar partidas | Médio |
| RF16 | Definir data e horário das partidas | Médio |
| RF17 | Registrar resultado | Alto |
| RF18 | Visualizar resultado | Médio |
| RF19 | Atualizar classificação | Alto |
| RF20 | Exibir classificação | Médio |

> A numeração dos requisitos segue a especificação de requisitos do ArenaCup. Os requisitos não listados nesta tabela não fazem parte do conjunto priorizado para este ciclo ou são tratados como parte de funcionalidades relacionadas.

---

# 🧪 4. Condições de Teste e Camadas

As condições de teste foram derivadas dos requisitos funcionais e das regras de negócio do ArenaCup.

As principais condições avaliadas incluem:

- autenticação e controle de acesso;
- criação e gerenciamento de equipes;
- criação e gerenciamento de torneios;
- solicitação de inscrições;
- aprovação e recusa de inscrições;
- limite máximo de equipes;
- geração de partidas;
- regras dos confrontos;
- datas e horários das partidas;
- registro de resultados;
- atualização da classificação;
- visualização das informações;
- validação de entradas;
- comportamento diante de condições inválidas.

Os testes deste projeto possuem foco principalmente na **camada de sistema**, considerando o comportamento da aplicação Web completa.

Também são considerados testes de integração entre funcionalidades quando uma ação em uma funcionalidade influencia o comportamento de outra.

A automação Web será utilizada como complemento aos testes de sistema, permitindo executar de forma repetível fluxos selecionados da aplicação.

### 4.1 Exemplos de condições de teste

| **ID** | **Condição** | **Resultado Esperado** | **Camada** |
| -------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------ | ------- |
| CT-001 | Usuário informar credenciais válidas | Sistema permite autenticação | Sistema |
| CT-002 | Participante tentar acessar funcionalidade exclusiva de organizador | Acesso bloqueado | Sistema |
| CT-003 | Organizador criar torneio com dados válidos | Torneio criado com sucesso | Sistema |
| CT-004 | Participante solicitar inscrição em torneio disponível | Solicitação registrada | Sistema |
| CT-005 | Organizador aprovar inscrição pendente | Inscrição aprovada | Sistema |
| CT-006 | Sistema gerar confrontos entre equipes participantes | Partidas geradas corretamente | Sistema |
| CT-007 | Sistema gerar partida fora do período definido para o torneio | Comportamento deve respeitar o período definido | Sistema |
| CT-008 | Organizador registrar resultado válido | Resultado registrado | Sistema |
| CT-009 | Resultado registrado alterar a classificação | Classificação recalculada automaticamente | Sistema |
| CT-010 | Usuário visualizar classificação | Dados da classificação apresentados corretamente | Sistema |

---

# 🔎 5. Missões de Teste Exploratório

Os testes exploratórios serão utilizados como complemento aos testes estruturados.

As missões serão direcionadas principalmente às funcionalidades consideradas críticas ou que apresentem maior quantidade de regras e possibilidades de comportamento inesperado.

### 🧭 Missão 1 — Autenticação e Controle de Acesso

Investigar comportamentos relacionados ao login, logout, permissões e acesso indevido entre os perfis de Organizador e Participante.

### 🏟️ Missão 2 — Gerenciamento de Torneios

Investigar criação, edição, datas, limites, estados do torneio e comportamentos inesperados durante o gerenciamento.

### 👥 Missão 3 — Inscrições

Investigar solicitações duplicadas, limites de equipes, aprovação, recusa, estados das inscrições e situações envolvendo diferentes perfis.

### 📅 Missão 4 — Geração de Partidas

Investigar a geração dos confrontos, duplicidade, quantidade de partidas, equipes participantes e comportamento das datas e horários gerados.

### 🏆 Missão 5 — Resultados e Classificação

Investigar registro e alteração de resultados, atualização dos indicadores e comportamento da classificação após diferentes combinações de resultados.

### 🖥️ Missão 6 — Interface e Navegação

Investigar mensagens, formulários, navegação, estados da interface, comportamentos inesperados e inconsistências visuais ou funcionais.

Os resultados das missões exploratórias serão registrados por meio de anotações, evidências e, quando caracterizado um defeito, GitHub Issues.

---

# 🚫 6. Testes Não Funcionais

Os testes deste ciclo possuem foco predominantemente funcional. Entretanto, alguns aspectos não funcionais serão observados durante a execução dos testes.

| **Tipo** | **Teste** | **Resultado Esperado** |
| ------------------------------- | -------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Usabilidade | Verificar navegação entre as principais funcionalidades | Navegação compreensível e funcional |
| Interface | Verificar apresentação de formulários, mensagens e informações | Elementos apresentados corretamente |
| Compatibilidade | Executar a aplicação nos navegadores selecionados | Sistema apresentar comportamento funcional |
| Confiabilidade | Repetir fluxos importantes | Sistema manter comportamento consistente |
| Recuperabilidade | Reiniciar a aplicação | Sistema voltar a funcionar normalmente, considerando a perda dos dados em memória |

Não fazem parte deste ciclo testes não funcionais especializados de performance, segurança, acessibilidade ou carga.

---

# 🎯 7. Objetivos da Execução

Durante a execução dos testes serão priorizados os seguintes objetivos:

- verificar o atendimento aos requisitos funcionais;
- validar as regras de negócio;
- verificar as permissões de cada perfil;
- identificar entradas inválidas não tratadas corretamente;
- verificar limites definidos pelos requisitos;
- avaliar combinações de condições;
- verificar comportamentos inesperados;
- identificar inconsistências na interface;
- identificar defeitos que possam comprometer as funcionalidades;
- produzir evidências para os resultados obtidos;
- utilizar automação para repetir fluxos selecionados;
- apoiar a execução de testes de regressão por meio dos testes automatizados.

---

# 🧭 8. Abordagem de Testes

Os testes serão realizados de forma manual e automatizada, diretamente na aplicação Web.

A execução manual será baseada nos cenários e casos de teste elaborados a partir dos requisitos e regras de negócio.

Também serão realizados testes exploratórios para investigar comportamentos que não estejam necessariamente cobertos pelos casos de teste estruturados.

A automação Web será utilizada como atividade complementar, principalmente em fluxos estáveis, repetitivos e relevantes para regressão.

A automação não substituirá os testes manuais ou exploratórios, sendo utilizada para ampliar a capacidade de repetição dos testes e apoiar a identificação de possíveis regressões após alterações na aplicação.

---

# 🧩 9. Técnicas de Teste

Serão utilizadas principalmente as seguintes técnicas:

### 📏 Análise de Valor-Limite (AVL / BVA)

Utilizada para avaliar valores próximos aos limites definidos pelos requisitos e regras de negócio.

### 🧩 Particionamento de Equivalência (PE)

Utilizado para dividir entradas em classes válidas e inválidas que apresentem comportamento semelhante.

### 📊 Tabela de Decisão

Utilizada para testar combinações de condições relacionadas às regras de negócio.

### 🔎 Testes Exploratórios

Utilizados para investigar comportamentos inesperados, fluxos alternativos e áreas de maior risco.

### 🧠 Testes Baseados em Heurísticas

Utilizados como apoio aos testes exploratórios para direcionar a investigação de possíveis problemas.

### 🤖 Automação de Testes Web

Utilizada para executar automaticamente casos selecionados, principalmente fluxos estáveis, repetitivos e adequados para testes de regressão.

---

# 👥 10. Perfis de Teste

Os testes serão executados considerando os perfis disponíveis na aplicação.

## 🧑‍💼 Organizador

Serão avaliadas principalmente funcionalidades relacionadas a:

- criação e gerenciamento de torneios;
- gerenciamento de inscrições;
- aprovação e recusa de equipes;
- geração de partidas;
- registro de resultados;
- acompanhamento da classificação.

## 👥 Participante

Serão avaliadas principalmente funcionalidades relacionadas a:

- gerenciamento de equipes;
- inscrição em torneios;
- visualização de partidas;
- visualização de resultados;
- acompanhamento da classificação.

Também serão realizados testes de controle de acesso para verificar se cada perfil possui acesso apenas às funcionalidades permitidas.

---

# 🌐 11. Ambiente de Testes

Os testes serão realizados em ambiente local.

| **Componente** | **Configuração** |
| -------------------------- | ------------------------------ |
| Aplicação | ArenaCup |
| Backend | Node.js |
| Servidor | Express |
| Frontend | HTML, CSS, JavaScript e EJS |
| Framework de interface | Bootstrap 5 |
| Armazenamento | Dados em memória |
| Execução | Ambiente local |
| Navegador | Chromium |
| Automação Web | Playwright |

Como os dados são armazenados em memória, as informações poderão ser perdidas após a reinicialização da aplicação.

Os testes automatizados serão executados utilizando o Playwright e o navegador Chromium, conforme a configuração definida no projeto.

---

# 🗃️ 12. Dados de Teste

Serão utilizados dados específicos para representar diferentes situações de teste.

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
- diferentes quantidades de jogadores.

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

- diferentes quantidades de equipes;
- confrontos gerados;
- datas e horários;
- situações de conflito.

### Resultados

- resultados válidos;
- placar zero;
- placares positivos;
- valores negativos;
- resultados de diferentes partidas.

Os testes automatizados poderão utilizar dados específicos definidos nos arquivos de teste e fixtures, quando necessário, garantindo maior previsibilidade e repetibilidade das execuções.

---

# 🛠️ 13. Ferramentas

As principais ferramentas utilizadas no processo serão:

- **GitHub** — versionamento e gerenciamento do projeto;
- **GitHub Wiki** — armazenamento dos artefatos de teste;
- **GitHub Issues** — registro dos defeitos;
- **Navegador Chromium** — execução dos testes Web;
- **Playwright** — automação dos testes Web;
- **DevTools** — apoio à investigação;
- **Visual Studio Code** — apoio ao desenvolvimento, análise e manutenção dos testes;
- **Node.js** — ambiente de execução da aplicação e dos testes automatizados;
- **npm** — gerenciamento das dependências e execução dos scripts de teste.

---

# 🤖 14. Automação de Testes Web

A automação de testes Web foi implementada utilizando o **Playwright**.

O objetivo da automação é complementar os testes manuais e permitir a execução repetitiva de fluxos selecionados da aplicação.

A automação será utilizada principalmente em:

- fluxos funcionais estáveis;
- cenários de alta repetitividade;
- validações de navegação;
- criação e gerenciamento de dados;
- permissões e comportamentos de diferentes perfis;
- edição de torneios;
- validações de estados dos torneios;
- fluxos selecionados de regressão.

Os testes automatizados são organizados por funcionalidade e utilizam **Page Objects** para centralizar interações com a interface e reduzir a duplicação de código.

Entre os elementos utilizados na automação estão:

- arquivos de especificação de testes (`.spec.js`);
- Page Objects;
- dados de teste;
- assertions do Playwright;
- execução em navegador Chromium;
- evidências e relatórios gerados durante a execução.

A automação deverá permanecer independente dos testes manuais, permitindo que ambos sejam utilizados de acordo com o objetivo da execução.

A existência de testes automatizados não significa que uma funcionalidade esteja completamente validada. Os testes automatizados cobrem somente os cenários implementados e devem ser complementados pelos testes manuais e exploratórios.

---

# 👤 15. Responsabilidades

Por se tratar de um projeto individual desenvolvido no contexto da mentoria, as atividades de qualidade serão centralizadas na responsável pelo projeto.

### Responsável pelos testes

**Lúcia Helena de Melo Rosa**

Responsabilidades:

- analisar os requisitos;
- elaborar os artefatos de teste;
- definir cenários;
- elaborar casos de teste;
- preparar dados de teste;
- executar os testes manuais;
- desenvolver e manter os testes automatizados;
- executar os testes automatizados;
- coletar evidências;
- identificar defeitos;
- registrar defeitos no GitHub Issues;
- consolidar resultados;
- elaborar métricas;
- elaborar o Relatório Final de Testes.

---

# 🚪 16. Critérios de Entrada

A execução dos testes será iniciada quando as condições mínimas forem atendidas:

- aplicação disponível para execução;
- ambiente local configurado;
- funcionalidades previstas no escopo disponíveis;
- requisitos documentados;
- regras de negócio identificadas;
- cenários de teste elaborados;
- casos de teste preparados;
- dados necessários disponíveis;
- acesso ao repositório e GitHub Issues;
- ambiente de automação configurado quando houver execução automatizada;
- Playwright instalado e configurado para os testes automatizados.

---

# 🏁 17. Critérios de Saída

A execução planejada será considerada concluída quando:

- os casos de teste planejados tiverem sido executados;
- os testes automatizados previstos para o ciclo tiverem sido executados;
- os resultados das execuções estiverem registrados;
- as evidências relevantes tiverem sido coletadas;
- os defeitos identificados estiverem registrados;
- as métricas de execução tiverem sido consolidadas;
- os resultados tiverem sido analisados;
- o Relatório de Execução e o Relatório Final de Testes tiverem sido elaborados.

A existência de defeitos não impedirá, por si só, o encerramento da atividade de testes.

Os defeitos identificados serão documentados no GitHub Issues e não serão obrigatoriamente corrigidos durante este ciclo.

---

# 📅 18. Cronograma de Atividades

| **Etapa** | **Atividade** | **Status** |
| ------------------------ | --------------------------------------- | --------------- |
| 1 | Elaboração da Política de Testes | ✅ Concluído |
| 2 | Elaboração da Estratégia de Testes | ✅ Concluído |
| 3 | Elaboração do Plano de Testes | 🔄 Em revisão |
| 4 | Especificação dos Requisitos | ✅ Concluído |
| 5 | Elaboração dos Cenários de Teste | ✅ Concluído |
| 6 | Elaboração dos Casos de Teste | ✅ Concluído |
| 7 | Construção da Matriz de Rastreabilidade | ⬜ Pendente |
| 8 | Preparação dos dados de teste | ✅ Concluído |
| 9 | Execução dos testes manuais | ✅ Concluído |
| 10 | Implementação dos testes automatizados Web | ✅ Concluído |
| 11 | Execução dos testes automatizados | ✅ Concluído |
| 12 | Testes exploratórios | 🔄 Em andamento |
| 13 | Registro dos defeitos | 🔄 Em andamento |
| 14 | Consolidação das métricas | ⬜ Pendente |
| 15 | Elaboração do Relatório Final | ⬜ Pendente |

> **Legenda:** ⬜ Pendente | 🔄 Em andamento | ✅ Concluído

---

# ⚠️ 19. Riscos e Contingências

| **Risco** | **Impacto** | **Contingência** |
| ----------------------------------------- | ----- | ------------------------------------------------------------- |
| Prazo limitado para execução | Alto | Priorizar funcionalidades e cenários de maior risco |
| Alterações na aplicação durante os testes | Alto | Atualizar os artefatos impactados e registrar as alterações |
| Dados armazenados apenas em memória | Médio | Recriar os dados necessários após reinicialização |
| Falhas no ambiente local | Médio | Verificar configuração e disponibilidade da aplicação |
| Falhas nos testes automatizados | Médio | Analisar logs e resultados do Playwright e realizar execução manual quando necessário |
| Instabilidade dos seletores da interface | Médio | Revisar Page Objects e utilizar locators mais estáveis |
| Grande quantidade de defeitos | Médio | Priorizar o registro e documentação dos problemas encontrados |
| Tempo insuficiente para ampliar a automação | Baixo | Priorizar a automação dos fluxos de maior risco e repetitividade |

---

# 📦 20. Entregáveis

Ao longo do processo serão produzidos os seguintes artefatos:

- 📜 Política de Testes;
- 🧭 Estratégia de Testes;
- 📋 Plano de Testes;
- 📚 Especificação de Requisitos;
- 🗺️ Cenários de Teste;
- 📝 Casos de Teste;
- 🔗 Matriz de Rastreabilidade;
- 🤖 Scripts de Automação Web;
- 📊 Relatório de Execução;
- 📈 Métricas;
- 📑 Relatório Final de Testes.

Os defeitos identificados serão registrados diretamente no **GitHub Issues**.

Os scripts de automação serão mantidos no repositório GitHub e poderão ser reutilizados em futuras execuções e ciclos de regressão.

---

# 🐞 21. Tratamento dos Defeitos

Durante a execução dos testes, qualquer comportamento diferente do resultado esperado será analisado para determinar se caracteriza um defeito.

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

Os defeitos encontrados não serão corrigidos durante este ciclo de testes, pois o objetivo do projeto é utilizar a aplicação como objeto de estudo e demonstrar o processo de identificação, documentação e comunicação de problemas.

Quando um defeito for identificado por um teste automatizado, o resultado da automação será utilizado como evidência complementar para a análise do comportamento observado.

---

# 🔗 22. Relação com os Demais Artefatos

O Plano de Testes será utilizado como referência para organizar as atividades de teste e seus respectivos entregáveis.

A relação entre os principais artefatos será:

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
**🧪 Execução dos Testes Manuais**
↓
**🤖 Automação dos Fluxos Selecionados**
↓
**🔄 Testes de Regressão**
↓
**🐞 GitHub Issues**
↓
**📊 Relatório de Execução + Métricas**
↓
**📑 Relatório Final de Testes**

---

# 📌 23. Considerações Finais

Este Plano de Testes estabelece a organização das atividades de qualidade do ArenaCup, considerando o escopo definido para o MVP e os objetivos do projeto de mentoria.

A execução dos testes contempla atividades manuais, exploratórias e automatizadas.

As principais técnicas utilizadas serão:

- **Análise de Valor-Limite (AVL / BVA);**
- **Particionamento de Equivalência (PE);**
- **Tabela de Decisão;**
- **Testes Exploratórios;**
- **Testes Baseados em Heurísticas.**

Os testes estruturados já elaborados abrangem as principais funcionalidades e regras de negócio do sistema, enquanto os testes exploratórios complementam a cobertura investigando comportamentos não necessariamente previstos nos cenários.

A automação Web foi implementada utilizando o **Playwright**, com foco em fluxos estáveis e repetitivos que possam ser executados de forma consistente e reutilizados em testes de regressão.

A automação será mantida como complemento aos testes manuais, não substituindo a investigação exploratória ou a avaliação crítica do comportamento da aplicação.

Os resultados obtidos serão consolidados nos respectivos artefatos, e os defeitos identificados serão documentados no GitHub Issues.

O plano poderá ser revisado caso ocorram alterações relevantes no escopo, ambiente, funcionalidades, riscos ou abordagem de testes.