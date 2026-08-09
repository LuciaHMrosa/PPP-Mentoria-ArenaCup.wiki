# 🧭 Estratégia de Testes

## 🏆 ArenaCup — Sistema Web de Gerenciamento de Torneios

### 📌 Informações do documento

| Informação | Detalhe |
|---|---|
| **Projeto** | ArenaCup |
| **Documento** | Estratégia de Testes |
| **Versão** | 1.0 |
| **Data** | 06/08/2026 |
| **Responsável** | Lúcia Helena de Melo Rosa |
| **Status** | Em elaboração |

---

## 📜 Histórico de Mudanças

| Versão | Data | Autor | Descrição da alteração |
|---|---|---|---|
| 1.0 | 06/08/2026 | Lúcia Helena de Melo Rosa | Criação inicial da Estratégia de Testes |

---

# 🎯 1. Objetivo

A Estratégia de Testes tem como objetivo definir a abordagem utilizada para avaliar a qualidade do sistema Web ArenaCup, estabelecendo os principais tipos de teste, técnicas, abordagens e ferramentas que serão utilizadas durante o processo de testes.

A estratégia foi definida considerando o escopo do projeto, as regras de negócio, os perfis de usuário e o objetivo da aplicação como objeto de estudo e prática de testes de software durante a mentoria.

O foco principal será a realização de testes manuais na aplicação Web, com possibilidade de automação de fluxos selecionados posteriormente, de acordo com a disponibilidade de tempo e a prioridade dos cenários.

---

# 🎯 2. Objetivos dos Testes

Os testes terão como principais objetivos:

- verificar se as funcionalidades implementadas atendem aos requisitos definidos;
- validar as principais regras de negócio do sistema;
- identificar comportamentos inesperados e possíveis defeitos;
- verificar o comportamento da aplicação diante de entradas válidas e inválidas;
- avaliar os fluxos realizados pelos diferentes perfis de usuário;
- verificar a integridade das informações apresentadas ao usuário;
- avaliar aspectos funcionais e de interface da aplicação;
- fornecer evidências sobre a qualidade do sistema;
- documentar os defeitos encontrados durante a execução dos testes.

Os defeitos identificados durante os testes serão registrados no **GitHub Issues**, conforme definido na Política de Testes do projeto.

---

# 🔎 3. Escopo da Estratégia

A estratégia contempla principalmente as funcionalidades relacionadas a:

- autenticação;
- cadastro de usuários;
- controle de acesso por perfil;
- gerenciamento de torneios;
- gerenciamento de equipes;
- inscrições em torneios;
- aprovação e recusa de inscrições;
- geração de partidas;
- registro de resultados;
- atualização da classificação;
- visualização das informações dos torneios;
- regras de negócio associadas às funcionalidades.

Também serão consideradas situações de entrada inválida, valores-limite, combinações de condições e comportamentos inesperados que possam revelar defeitos.

---

# 🧪 4. Abordagem de Testes

A abordagem principal será baseada em **testes manuais Web**, realizados diretamente na aplicação ArenaCup.

Os testes serão planejados a partir dos requisitos e regras de negócio documentados no projeto e serão organizados por meio de cenários e casos de teste.

A execução manual será utilizada como principal forma de avaliação do sistema, permitindo verificar tanto os comportamentos esperados quanto situações não previstas inicialmente.

Após a execução dos testes estruturados, poderão ser realizados testes exploratórios para investigar comportamentos inesperados, fluxos alternativos e áreas de maior risco.

Caso haja disponibilidade de tempo, alguns fluxos considerados relevantes e repetitivos poderão ser automatizados.

---

# 🧩 5. Técnicas de Teste

As principais técnicas de teste utilizadas no projeto serão as técnicas estudadas durante a mentoria.

## 📏 5.1 Análise de Valor-Limite (AVL / BVA)

Será utilizada para testar valores próximos aos limites definidos pelos requisitos e regras de negócio.

A técnica será aplicada principalmente em funcionalidades que possuem limites numéricos ou restrições de tamanho.

Exemplos no ArenaCup:

- quantidade máxima de equipes;
- quantidade de jogadores;
- tamanho mínimo da senha;
- valores de placar;
- limites de campos de formulário.

Serão considerados valores abaixo, no limite e acima do limite sempre que aplicável.

---

## 🧩 5.2 Particionamento de Equivalência (PE)

Será utilizado para dividir os possíveis valores de entrada em grupos ou classes que apresentem comportamento semelhante.

A técnica será aplicada principalmente em campos de formulário e regras que diferenciam entradas válidas e inválidas.

Exemplos:

- senha válida e inválida;
- quantidade de equipes válida e inválida;
- placar válido e inválido;
- datas válidas e inválidas;
- dados obrigatórios e não preenchidos.

A utilização do PE permitirá reduzir a quantidade de testes mantendo uma boa cobertura das classes de entrada relevantes.

---

## 📊 5.3 Tabela de Decisão

Será utilizada para validar funcionalidades que dependem da combinação de diferentes condições e regras de negócio.

Essa técnica será especialmente importante para o ArenaCup devido à existência de regras envolvendo:

- perfil do usuário;
- status do torneio;
- status da inscrição;
- quantidade de equipes;
- permissões de acesso;
- registro de resultados;
- atualização da classificação.

As combinações relevantes de condições serão utilizadas para definir cenários de teste e verificar os respectivos resultados esperados.

---

## 🔎 5.4 Testes Exploratórios

Serão realizados testes exploratórios como complemento aos testes estruturados.

Durante a exploração, o testador poderá utilizar o conhecimento adquirido durante a execução para investigar comportamentos inesperados, fluxos alternativos e áreas com maior possibilidade de defeitos.

Os testes exploratórios poderão ser direcionados principalmente para:

- autenticação e controle de acesso;
- inscrições;
- gerenciamento de torneios;
- geração de partidas;
- registro de resultados;
- classificação;
- formulários e validações;
- comportamento da interface.

Quando aplicável, os testes exploratórios poderão ser registrados por meio de anotações e evidências de execução.

---

## 🧠 5.5 Testes Baseados em Heurísticas

Heurísticas de teste serão utilizadas como apoio aos testes exploratórios, permitindo orientar a investigação de comportamentos que possam apresentar riscos ou inconsistências.

As heurísticas serão utilizadas principalmente para estimular a investigação de:

- entradas inesperadas;
- campos vazios;
- valores extremos;
- repetição de ações;
- alteração de dados;
- navegação entre telas;
- permissões de acesso;
- mensagens de erro;
- comportamentos inconsistentes da interface.

A utilização de heurísticas terá como objetivo complementar os testes derivados dos requisitos, aumentando a possibilidade de identificação de defeitos não previstos inicialmente.

---

# 🧪 6. Tipos de Teste

Os principais tipos de teste considerados para o ArenaCup serão:

### Testes Funcionais

Verificar se cada funcionalidade apresenta o comportamento esperado de acordo com seus requisitos.

### Testes Negativos

Avaliar o comportamento da aplicação diante de entradas inválidas, ações não permitidas ou condições inesperadas.

### Testes de Regras de Negócio

Verificar se as regras definidas para usuários, torneios, inscrições, partidas, resultados e classificação são respeitadas.

### Testes de Interface

Verificar elementos visuais e comportamentos da interface, incluindo formulários, mensagens, navegação e apresentação das informações.

### Testes de Controle de Acesso

Verificar se cada perfil possui acesso somente às funcionalidades permitidas.

---

# 👥 7. Perfis Considerados

Os testes serão realizados considerando os dois perfis disponíveis na aplicação:

## 🧑‍💼 Organizador

Serão avaliadas principalmente funcionalidades relacionadas a:

- criação e gerenciamento de torneios;
- aprovação e recusa de inscrições;
- geração de partidas;
- registro de resultados;
- acompanhamento da classificação.

## 👥 Participante

Serão avaliadas principalmente funcionalidades relacionadas a:

- gerenciamento de equipes;
- inscrição em torneios;
- acompanhamento das inscrições;
- visualização de partidas;
- visualização de resultados;
- acompanhamento da classificação.

Também serão realizados testes para verificar se um perfil não consegue executar funcionalidades exclusivas do outro perfil.

---

# 🌐 8. Ambiente de Testes

Os testes serão realizados na aplicação Web executada localmente.

### Ambiente previsto

- **Sistema:** aplicação Web ArenaCup;
- **Servidor:** Node.js + Express;
- **Frontend:** HTML, CSS, JavaScript e EJS;
- **Interface:** Bootstrap 5;
- **Armazenamento:** dados em memória;
- **Execução:** ambiente local;
- **Navegadores:** serão definidos e registrados durante a execução dos testes.

Como os dados são armazenados em memória, as informações poderão ser perdidas após a reinicialização da aplicação.

---

# 🤖 9. Automação de Testes

A automação será considerada como uma abordagem complementar aos testes manuais.

A prioridade será inicialmente identificar os fluxos que apresentem:

- alta frequência de execução;
- comportamento previsível;
- importância para o funcionamento do sistema;
- necessidade de execução repetitiva.

Caso seja realizada, a automação terá como foco principal testes Web de fluxos selecionados.

A ferramenta de automação será definida posteriormente de acordo com a viabilidade técnica e o tempo disponível para o projeto.

A automação não substituirá a execução dos testes manuais, especialmente os testes exploratórios e aqueles que dependem de avaliação do comportamento da interface.

---

# 🐞 10. Gestão de Defeitos

Os defeitos identificados durante a execução dos testes serão registrados diretamente no **GitHub Issues** do projeto.

Os registros deverão conter, quando aplicável:

- título do defeito;
- descrição;
- ambiente;
- pré-condições;
- passos para reprodução;
- resultado atual;
- resultado esperado;
- evidências;
- severidade;
- prioridade, quando definida;
- status do defeito.

Os defeitos encontrados **não serão corrigidos durante o ciclo de testes deste projeto**, conforme definido na Política de Testes.

O objetivo é identificar, documentar e comunicar os problemas encontrados, permitindo demonstrar o processo de análise e registro de defeitos.

---

# ⚠️ 11. Riscos e Limitações

A estratégia considera algumas limitações do projeto:

- aplicação desenvolvida com escopo reduzido;
- armazenamento de dados em memória;
- ausência de banco de dados persistente;
- tempo limitado para desenvolvimento e testes;
- possibilidade de automação limitada pelo prazo;
- aplicação desenvolvida com auxílio de Inteligência Artificial;
- possibilidade de alterações no sistema durante a execução dos testes.

Essas limitações serão consideradas durante o planejamento e a execução dos testes.

---

# 📚 12. Artefatos de Teste

Os principais artefatos relacionados ao processo de testes serão:

- Política de Testes;
- Estratégia de Testes;
- Plano de Testes;
- Especificação de Requisitos;
- Cenários de Teste;
- Casos de Teste;
- Matriz de Rastreabilidade;
- Relatório de Execução;
- Métricas;
- Relatório Final de Testes.

Os defeitos encontrados serão registrados diretamente no **GitHub Issues**, não sendo necessário criar uma página específica de documentação para cada defeito no Wiki.

---

# 🔗 13. Relação com os Demais Artefatos

A Estratégia de Testes servirá como referência para a elaboração do Plano de Testes e dos demais artefatos de execução.

A relação esperada entre os artefatos será:

**Política de Testes**  
↓  
**Estratégia de Testes**  
↓  
**Plano de Testes**  
↓  
**Especificação de Requisitos**  
↓  
**Cenários de Teste**  
↓  
**Casos de Teste**  
↓  
**Execução dos Testes**  
↓  
**Defeitos / Evidências**  
↓  
**Métricas**  
↓  
**Relatório Final de Testes**

Essa estrutura permitirá manter a organização e a rastreabilidade das atividades de qualidade ao longo do projeto.

---

# 📌 14. Considerações Finais

A estratégia definida para o ArenaCup prioriza a utilização de testes manuais e técnicas de teste estudadas durante a mentoria, com foco na identificação de defeitos relacionados a funcionalidades, regras de negócio, entradas, permissões e comportamentos inesperados.

As principais técnicas utilizadas serão:

- **Análise de Valor-Limite (AVL / BVA);**
- **Particionamento de Equivalência (PE);**
- **Tabela de Decisão;**
- **Testes Exploratórios;**
- **Testes Baseados em Heurísticas.**

Essas técnicas serão aplicadas de acordo com as características de cada funcionalidade e requisito, buscando uma abordagem estruturada e, ao mesmo tempo, investigativa.

A automação será considerada de forma complementar, priorizando fluxos relevantes e repetitivos caso o tempo disponível permita sua implementação.

A estratégia poderá ser revisada caso ocorram mudanças relevantes no escopo, na aplicação ou na abordagem de testes.