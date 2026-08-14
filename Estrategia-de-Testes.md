# 🧭 Estratégia de Testes

**Projeto:** ArenaCup — Sistema Web de Gerenciamento de Torneios  
**Base:** ISO/IEC/IEEE 29119-3  
**Versão:** 1.2  
**Responsável:** Lúcia Helena de Melo Rosa

---

# Histórico de Mudanças

| **Versão** | **Autor** | **Mudanças** | **Data** | **Aprovadores** |
|---|---|---|---|---|
| 1.0 | Lúcia Helena de Melo Rosa | Criação inicial da Estratégia de Testes | 06/08/2026 | — |
| 1.1 | Lúcia Helena de Melo Rosa | Reestruturação da Estratégia de Testes conforme o modelo de referência e alinhamento dos níveis, técnicas, riscos, ferramentas e critérios de teste | 12/08/2026 | — |
| 1.2 | Lúcia Helena de Melo Rosa | Inclusão da automação de testes Web com Playwright e definição de sua utilização como atividade complementar aos testes manuais | 14/08/2026 | — |

---

# 1. Gerenciamento Genérico de Riscos

A estratégia de testes do ArenaCup considera os riscos relacionados tanto ao funcionamento da aplicação quanto às limitações existentes no contexto do Projeto de Portfólio.

Os principais riscos identificados são:

- comportamentos incorretos nas regras de negócio;
- falhas de validação de dados;
- falhas relacionadas às permissões dos diferentes perfis;
- inconsistências no gerenciamento de equipes e torneios;
- problemas na geração de partidas;
- inconsistências no registro de resultados e atualização da classificação;
- alterações no sistema durante a execução dos testes;
- perda de dados devido ao armazenamento em memória;
- limitações de tempo para execução dos testes;
- possibilidade de cobertura reduzida em funcionalidades alteradas durante o projeto.

A priorização dos testes considerará principalmente:

- impacto da funcionalidade;
- criticidade da regra de negócio;
- probabilidade de ocorrência de defeitos;
- frequência de utilização;
- dependência entre funcionalidades;
- riscos identificados durante a execução.

Funcionalidades relacionadas a autenticação, autorização, gerenciamento de torneios, equipes, inscrições, partidas, resultados e classificação terão prioridade por influenciarem diretamente o funcionamento principal do sistema.

---

# 2. Seleção e Priorização de Testes

A seleção dos testes será realizada a partir dos requisitos funcionais e regras de negócio documentados no ArenaCup.

Os cenários serão priorizados considerando:

- criticidade da funcionalidade;
- impacto para o usuário;
- risco associado;
- complexidade da regra;
- quantidade de funcionalidades dependentes;
- possibilidade de ocorrência de defeitos;
- frequência de utilização.

As técnicas de projeto de teste serão selecionadas de acordo com as características de cada requisito.

Serão utilizadas principalmente:

- **Particionamento de Equivalência (PE);**
- **Análise de Valor-Limite (AVL / BVA);**
- **Tabela de Decisão;**
- **Testes Exploratórios;**
- **Testes Baseados em Heurísticas.**

A combinação dessas técnicas permitirá avaliar entradas válidas e inválidas, limites, combinações de condições e comportamentos não previstos inicialmente.

---

# 3. Documentação e Relatórios de Teste

A documentação dos testes será mantida de forma estruturada no repositório e na Wiki do GitHub.

Os principais artefatos utilizados serão:

- Política de Testes;
- Estratégia de Testes;
- Plano de Testes;
- Especificação de Requisitos;
- Cenários de Teste;
- Casos de Teste;
- Dados de Teste;
- Matriz de Rastreabilidade;
- Relatório de Execução;
- Métricas;
- Relatório Final de Testes.

Os casos de teste deverão registrar, quando aplicável:

- identificação;
- título;
- requisito relacionado;
- cenário;
- prioridade;
- técnica utilizada;
- pré-condições;
- dados de teste;
- passos;
- resultado esperado;
- resultado obtido;
- status da execução;
- observações.

Os defeitos identificados serão registrados nas **GitHub Issues**, contendo as informações necessárias para sua reprodução e análise.

---

# 4. Automação de Testes e Ferramentas

A estratégia contempla testes manuais e automação de testes Web como abordagens complementares.

Os testes manuais permanecem como parte fundamental da estratégia, principalmente para testes exploratórios, avaliação de comportamentos inesperados e cenários que dependam de investigação.

A automação de testes Web já foi iniciada no projeto utilizando o **Playwright**, sendo aplicada a casos de teste selecionados da aplicação ArenaCup.

A automação será considerada principalmente para cenários que apresentem:

- alta frequência de execução;
- comportamento previsível;
- importância para funcionalidades críticas;
- necessidade de repetição;
- potencial para testes de regressão;
- estabilidade suficiente para execução automatizada.

Os testes automatizados serão organizados utilizando os recursos do Playwright, incluindo testes end-to-end, asserções e locators, buscando validar o comportamento observável da aplicação.

As ferramentas utilizadas ou previstas incluem:

- Git;
- GitHub;
- GitHub Wiki;
- GitHub Issues;
- Visual Studio Code;
- Node.js;
- Express;
- **Playwright para automação de testes Web**.

A automação será complementar aos testes manuais e não substituirá testes exploratórios ou avaliações que dependam da investigação do comportamento da aplicação.

---

# 5. Gerenciamento de Configuração de Testware

Os artefatos de teste serão armazenados e versionados no repositório GitHub do projeto.

O controle de configuração será realizado utilizando o Git, permitindo acompanhar alterações realizadas nos documentos, scripts e demais artefatos.

Os principais itens considerados como Testware incluem:

- documentos de teste;
- casos de teste;
- dados de teste;
- scripts de automação;
- evidências;
- relatórios;
- arquivos relacionados à execução dos testes.

Alterações relevantes nos artefatos deverão ser registradas no histórico de mudanças dos respectivos documentos.

---

# 6. Gerenciamento de Defeitos

Os defeitos identificados durante a execução dos testes serão registrados nas **GitHub Issues** do projeto.

Cada defeito deverá conter, quando aplicável:

- título;
- descrição;
- ambiente;
- pré-condições;
- passos para reprodução;
- resultado esperado;
- resultado obtido;
- evidências;
- severidade;
- prioridade;
- status.

Os defeitos serão analisados considerando seu impacto e risco para a aplicação.

Conforme definido na Política de Testes do projeto, os defeitos encontrados durante o ciclo de avaliação não serão obrigatoriamente corrigidos.

O objetivo principal será identificar, documentar e comunicar os problemas encontrados.

---

# 7. Estratégia para Níveis de Teste

A estratégia considera os seguintes níveis de teste:

- Testes de Unidade;
- Testes de Integração;
- Testes de Sistema.

A maior ênfase do projeto será nos **Testes de Sistema**, pois o objetivo principal é avaliar o comportamento da aplicação Web completa a partir da perspectiva do usuário e dos requisitos definidos.

---

# 7.1 Testes de Unidade

## Processo

Os testes de unidade não constituem o foco principal deste Projeto de Portfólio.

Quando aplicáveis, poderão ser utilizados para verificar funções ou componentes isolados da aplicação, especialmente aqueles relacionados a regras de negócio.

A execução poderá ocorrer durante o desenvolvimento e manutenção do sistema, conforme a necessidade identificada.

## Critérios de Entrada e Saída

### Entrada

- componente ou função implementada;
- comportamento esperado conhecido;
- ambiente de desenvolvimento disponível.

### Saída

- comportamento avaliado;
- defeitos identificados registrados quando aplicável;
- componente considerado apto para integração quando atender ao comportamento esperado.

## Documentação e Relatórios de Teste

Os resultados poderão ser registrados por meio de scripts, evidências ou anotações relacionadas ao desenvolvimento.

Não será exigida a criação de casos de teste formais para todas as unidades, uma vez que o foco do projeto está nos níveis de integração e sistema.

## Grau de Independência

A execução poderá ser realizada pela própria responsável pelo desenvolvimento e testes do projeto.

Portanto, o grau de independência será considerado baixo neste nível.

## Técnicas de Design de Teste

Quando aplicáveis, poderão ser utilizadas:

- Particionamento de Equivalência;
- Análise de Valor-Limite;
- análise de condições;
- testes de entradas válidas e inválidas.

## Ambiente de Teste

Os testes serão realizados no ambiente local de desenvolvimento do ArenaCup, utilizando Node.js e os componentes da aplicação.

## Métricas a serem coletadas

Quando aplicável:

- quantidade de unidades avaliadas;
- quantidade de testes executados;
- quantidade de testes aprovados;
- quantidade de testes reprovados;
- quantidade de defeitos identificados.

## Retestes e Testes de Regressão

Poderão ser realizados após alterações em funções ou componentes que apresentem defeitos ou mudanças de comportamento.

---

# 7.2 Testes de Integração

## Processo

Os testes de integração terão como objetivo verificar o funcionamento conjunto entre componentes e módulos da aplicação.

Serão consideradas principalmente interações entre:

- autenticação e controle de acesso;
- usuários e equipes;
- equipes e torneios;
- equipes e inscrições;
- inscrições e partidas;
- partidas e resultados;
- resultados e classificação.

## Critérios de Entrada e Saída

### Entrada

- componentes integrados;
- funcionalidades necessárias disponíveis;
- ambiente de execução configurado.

### Saída

- integração avaliada;
- comportamento esperado confirmado;
- defeitos identificados registrados quando aplicável.

## Documentação e Relatórios de Teste

Os testes de integração poderão ser documentados por meio dos casos de teste e demais artefatos utilizados nos testes funcionais.

Defeitos encontrados serão registrados nas GitHub Issues.

## Grau de Independência

Os testes poderão ser executados pela responsável pelo desenvolvimento e pela qualidade do projeto.

O grau de independência será, portanto, limitado.

## Técnicas de Design de Teste

Serão utilizadas principalmente:

- Particionamento de Equivalência;
- Tabela de Decisão;
- testes baseados em regras de negócio;
- testes de fluxos entre funcionalidades;
- testes exploratórios.

## Ambiente de Teste

Os testes serão realizados no ambiente local da aplicação Web ArenaCup.

## Métricas a serem coletadas

- quantidade de integrações avaliadas;
- quantidade de testes executados;
- quantidade de testes aprovados;
- quantidade de testes reprovados;
- quantidade de defeitos identificados;
- quantidade de defeitos relacionados à integração.

## Retestes e Testes de Regressão

Serão realizados quando alterações em uma funcionalidade puderem afetar outras funcionalidades integradas.

---

# 7.3 Testes de Sistema

## Processo

Os testes de sistema constituirão o principal nível de teste do ArenaCup.

O objetivo será avaliar a aplicação Web como um sistema completo, considerando os requisitos funcionais, regras de negócio, perfis de usuário e fluxos principais.

Os testes serão realizados de forma manual e automatizada, conforme a natureza e os objetivos de cada cenário.

Os testes manuais serão utilizados principalmente para exploração, investigação e validação de comportamentos que dependam da análise do testador.

Os testes automatizados serão utilizados em fluxos Web selecionados, especialmente aqueles adequados para repetição e regressão.

Serão avaliadas funcionalidades como:

- autenticação;
- controle de acesso;
- torneios;
- equipes;
- inscrições;
- partidas;
- resultados;
- classificação;
- interface e navegação.

Também serão realizados testes negativos, testes de limites, testes exploratórios e avaliações baseadas em regras de negócio.

## Critérios de Entrada e Saída

### Critérios de Entrada

Os testes de sistema poderão ser iniciados quando:

- a aplicação estiver disponível para execução;
- as funcionalidades previstas estiverem implementadas;
- os requisitos necessários estiverem documentados;
- os dados necessários estiverem disponíveis;
- o ambiente de teste estiver configurado.

### Critérios de Saída

A execução será considerada concluída quando:

- os casos de teste planejados tiverem sido executados;
- os resultados estiverem registrados;
- os defeitos encontrados estiverem documentados;
- as métricas previstas estiverem coletadas;
- os resultados forem analisados.

A existência de defeitos não impedirá necessariamente o encerramento da execução, pois o objetivo do projeto é também identificar e documentar os problemas encontrados.

## Documentação e Relatórios de Teste

Os testes de sistema serão documentados por meio de:

- cenários de teste;
- casos de teste;
- dados de teste;
- evidências;
- matriz de rastreabilidade;
- relatório de execução;
- métricas;
- GitHub Issues para defeitos;
- scripts de automação;
- relatório final de testes.

## Grau de Independência

Os testes serão realizados pela responsável pelo projeto, que também participa do desenvolvimento da aplicação.

Dessa forma, o grau de independência é limitado.

Apesar disso, a avaliação deverá ser conduzida de forma crítica e baseada no comportamento observado na aplicação.

## Técnicas de Design de Teste

As principais técnicas serão:

- **Particionamento de Equivalência (PE);**
- **Análise de Valor-Limite (AVL / BVA);**
- **Tabela de Decisão;**
- **Testes Exploratórios;**
- **Testes Baseados em Heurísticas.**

As técnicas serão selecionadas de acordo com os riscos e características de cada requisito.

## Ambiente de Teste

Os testes serão executados no ambiente local da aplicação.

### Configuração principal

- **Aplicação:** ArenaCup;
- **Servidor:** Node.js + Express;
- **Frontend:** HTML, CSS, JavaScript e EJS;
- **Framework de interface:** Bootstrap 5;
- **Armazenamento:** dados em memória;
- **Execução:** ambiente local;
- **Navegador:** navegador Web compatível utilizado durante a execução;
- **Automação Web:** Playwright.

Como os dados são armazenados em memória, a reinicialização da aplicação poderá eliminar os dados utilizados nos testes.

## Métricas a serem coletadas

As principais métricas de teste de sistema serão:

- quantidade de cenários especificados;
- quantidade de casos de teste;
- quantidade de casos executados;
- quantidade de casos aprovados;
- quantidade de casos reprovados;
- quantidade de casos bloqueados;
- quantidade de defeitos identificados;
- distribuição dos defeitos por severidade;
- cobertura dos requisitos;
- cobertura das regras de negócio;
- quantidade de testes por técnica;
- quantidade de testes automatizados;
- quantidade de testes manuais;
- resultados de retestes;
- resultados de testes de regressão.

## Retestes e Testes de Regressão

Os retestes serão realizados após alterações ou correções que possam afetar um defeito anteriormente identificado.

Os testes de regressão serão utilizados para verificar se alterações realizadas na aplicação introduziram novos defeitos em funcionalidades previamente avaliadas.

Quando aplicável, os casos de teste existentes serão reutilizados para verificar o comportamento após alterações.

Os scripts automatizados desenvolvidos com Playwright poderão ser reutilizados nas execuções de regressão dos fluxos cobertos pela automação.

---

# 8. Estratégia de Testes Funcionais

Os testes funcionais serão baseados nos requisitos funcionais e regras de negócio documentados para o ArenaCup.

A cobertura será organizada por funcionalidade, mantendo rastreabilidade entre:

**Requisito → Cenário de Teste → Caso de Teste → Execução → Resultado → Defeito**

Os testes considerarão tanto fluxos positivos quanto negativos.

---

# 9. Estratégia de Testes Exploratórios

Os testes exploratórios serão utilizados como complemento aos testes estruturados e automatizados.

A exploração será direcionada principalmente para áreas consideradas de maior risco ou que apresentem comportamentos inesperados durante a execução dos casos de teste.

Poderão ser explorados:

- entradas inesperadas;
- repetição de ações;
- navegação;
- mensagens de erro;
- limites;
- permissões;
- alterações de dados;
- estados diferentes das funcionalidades;
- inconsistências entre funcionalidades.

Os defeitos encontrados durante a exploração serão registrados nas GitHub Issues.

---

# 10. Estratégia de Testes de Regressão

Os testes de regressão serão realizados quando houver alterações relevantes na aplicação.

A seleção dos testes de regressão considerará:

- funcionalidades modificadas;
- funcionalidades dependentes;
- requisitos de maior risco;
- defeitos anteriormente identificados;
- fluxos críticos.

Os casos de teste já existentes poderão ser reutilizados para verificar se o comportamento anteriormente validado permanece funcionando.

Os scripts de automação Web desenvolvidos com Playwright poderão ser utilizados como apoio às execuções de regressão, especialmente nos fluxos automatizados e estáveis.

---

# 11. Estratégia de Automação

A automação será tratada como uma atividade complementar aos testes manuais.

O projeto já possui automação de testes Web utilizando **Playwright**, aplicada a casos de teste selecionados da funcionalidade de Torneios.

A seleção dos cenários para automação considerará:

- frequência de execução;
- estabilidade do fluxo;
- criticidade;
- repetitividade;
- custo-benefício;
- potencial de reutilização em testes de regressão.

Os testes automatizados serão mantidos no repositório GitHub juntamente com os demais artefatos de Testware.

A automação terá como foco principal os testes Web e os fluxos adequados para execução repetitiva.

Os testes automatizados não substituirão os testes exploratórios e manuais, sendo utilizados como complemento à estratégia de qualidade.

---

# 12. Perfis de Usuário

A estratégia considerará os perfis existentes na aplicação.

## Organizador

Serão avaliadas funcionalidades como:

- criação e gerenciamento de torneios;
- gerenciamento das inscrições;
- aprovação e recusa de inscrições;
- geração de partidas;
- registro de resultados;
- acompanhamento da classificação.

## Participante

Serão avaliadas funcionalidades como:

- gerenciamento de equipes;
- inscrição em torneios;
- acompanhamento das inscrições;
- visualização de partidas;
- visualização de resultados;
- acompanhamento da classificação.

Também serão avaliadas as restrições de acesso entre os perfis.

---

# 13. Riscos e Limitações da Estratégia

A estratégia considera as seguintes limitações:

- aplicação com escopo reduzido;
- armazenamento de dados em memória;
- ausência de persistência em banco de dados;
- tempo limitado para desenvolvimento e execução;
- cobertura de automação limitada aos fluxos selecionados;
- automação dependente da estabilidade dos fluxos e disponibilidade de tempo;
- aplicação desenvolvida com auxílio de Inteligência Artificial;
- possibilidade de alterações durante a execução dos testes;
- grau limitado de independência dos testes.

Essas limitações deverão ser consideradas durante a análise dos resultados.

---

# 14. Considerações Finais

A Estratégia de Testes do ArenaCup estabelece uma abordagem baseada em riscos, requisitos e regras de negócio, combinando testes manuais e automatizados.

As principais técnicas utilizadas serão:

- **Particionamento de Equivalência (PE);**
- **Análise de Valor-Limite (AVL / BVA);**
- **Tabela de Decisão;**
- **Testes Exploratórios;**
- **Testes Baseados em Heurísticas.**

Os testes de sistema terão maior destaque devido ao objetivo do projeto de avaliar o comportamento da aplicação Web completa.

A automação Web com **Playwright** será utilizada de forma complementar, principalmente para fluxos repetitivos, estáveis e adequados à execução de regressão.

Os testes manuais continuarão sendo utilizados para exploração, investigação de comportamentos inesperados e cenários que não sejam adequados à automação.

A estratégia poderá ser revisada conforme mudanças no escopo, nos requisitos, nos riscos ou na abordagem de testes adotada.