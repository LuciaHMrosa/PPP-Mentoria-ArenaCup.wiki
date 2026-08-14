# 📜 Política de Testes

**Projeto:** ArenaCup — Sistema Web de Gerenciamento de Torneios  
**Base:** ISO/IEC/IEEE 29119-3  
**Versão:** 1.1  
**Responsável:** Lúcia Helena de Melo Rosa

---

# Histórico de Mudanças

| **VersãoAutorMudançasData e HoraAprovadores** |                           |                                                                                                                                                                                        |            |   |
| --------------------------------------------- | ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | - |
| 1.0                                           | Lúcia Helena de Melo Rosa | Criação inicial da Política de Testes                                                                                                                                                  | 06/08/2026 | — |
| 1.1                                           | Lúcia Helena de Melo Rosa | Reestruturação da Política de Testes conforme o modelo de referência e inclusão de diretrizes sobre processo, organização, mentalidade, mensuração, arquivamento e melhoria dos testes | 12/08/2026 | — |

---

# 1. Escopo

Esta Política de Testes aplica-se às atividades de teste realizadas no projeto **ArenaCup — Sistema Web de Gerenciamento de Torneios**, abrangendo as funcionalidades desenvolvidas e os respectivos requisitos funcionais e regras de negócio.

O escopo contempla:

- autenticação de usuários;
- controle de acesso por perfil;
- gerenciamento de torneios;
- gerenciamento de equipes;
- inscrições em torneios;
- geração automática de partidas;
- definição de datas e horários das partidas;
- registro de resultados;
- atualização da classificação;
- visualização de partidas e resultados;
- navegação e interação da interface Web.

A política contempla **testes manuais e testes automatizados**, utilizando automação Web para fluxos considerados relevantes para a estratégia de qualidade do projeto.

A automação será utilizada principalmente para validar fluxos funcionais repetitivos, críticos ou que possam se beneficiar de execuções recorrentes, mantendo os testes manuais e exploratórios como parte importante da avaliação da aplicação.

Os testes têm como foco principal a avaliação funcional da aplicação, a validação das regras de negócio e a identificação de comportamentos inesperados ou inconsistentes.

---

# 2. Objetivos dos Testes

As atividades de teste do ArenaCup têm como principais objetivos:

- verificar se o sistema atende aos requisitos especificados;
- validar a implementação das regras de negócio;
- identificar defeitos, inconsistências e comportamentos inesperados;
- avaliar se os fluxos implementados apresentam o comportamento esperado;
- registrar e documentar os resultados obtidos durante a execução;
- manter rastreabilidade entre requisitos, cenários, casos de teste e resultados;
- produzir evidências que demonstrem a aplicação prática de processos de Qualidade de Software;
- fornecer informações que apoiem a avaliação da qualidade e a evolução do sistema.

Os testes têm como objetivo **demonstrar a presença de defeitos**, e não comprovar que a aplicação esteja completamente livre de falhas.

---

# 3. Processo de Testes

O processo de testes do ArenaCup será conduzido de forma estruturada, contemplando as seguintes atividades:

1. análise dos requisitos e regras de negócio;
2. identificação dos cenários de teste;
3. definição das técnicas de teste aplicáveis;
4. elaboração dos casos de teste;
5. preparação dos dados e condições necessárias para execução;
6. execução dos testes;
7. registro dos resultados obtidos;
8. identificação e documentação de defeitos;
9. realização de retestes quando aplicável;
10. execução de testes de regressão quando houver alterações relevantes;
11. análise das métricas e resultados;
12. elaboração do relatório de execução e demais artefatos de encerramento.

Os testes serão derivados dos requisitos funcionais e das regras de negócio, buscando manter rastreabilidade entre os elementos do processo.

As principais técnicas utilizadas incluem:

- **Particionamento de Equivalência (PE);**
- **Análise de Valor-Limite (AVL);**
- **Tabela de Decisão;**
- **Testes Exploratórios;**
- outras técnicas ou heurísticas poderão ser utilizadas quando consideradas adequadas ao risco ou comportamento avaliado.

---

# 4. Estrutura da Organização de Testes

O projeto é desenvolvido no contexto de um **Projeto de Portfólio (PPP)**, sendo as atividades de desenvolvimento e testes realizadas pela mesma responsável.

A organização das atividades de teste contempla:

- análise e especificação dos requisitos;
- planejamento e definição da abordagem de testes;
- elaboração dos artefatos;
- execução dos testes;
- registro de defeitos;
- análise dos resultados;
- definição e acompanhamento de métricas;
- elaboração dos relatórios.

A documentação será organizada na **Wiki do GitHub**, enquanto os defeitos encontrados serão registrados por meio das **GitHub Issues**.

---

# 5. Treinamento e Certificações dos Testadores

As atividades de teste serão realizadas considerando os conhecimentos adquiridos durante a formação acadêmica, estudos complementares e capacitações relacionadas à área de Qualidade de Software e Testes.

Entre os conhecimentos utilizados no projeto estão:

- fundamentos de testes de software;
- testes funcionais;
- técnicas de projeto de testes;
- testes de API;
- automação de testes Web;
- testes de desempenho;
- Git e GitHub;
- ferramentas de gerenciamento e documentação de testes.

Os conhecimentos aplicados poderão ser complementados por estudos, pesquisas e referências técnicas ao longo do desenvolvimento do projeto.

---

# 6. Mentalidade dos Testadores

A atividade de testes deverá ser conduzida de forma crítica, investigativa e baseada em evidências.

O testador deverá buscar não apenas confirmar o comportamento esperado, mas também questionar o sistema e investigar situações que possam revelar defeitos.

Os testes deverão considerar:

- diferentes entradas de dados;
- condições normais e excepcionais;
- limites definidos pelos requisitos;
- regras de negócio;
- comportamentos inesperados;
- inconsistências entre funcionalidades;
- riscos relacionados à utilização do sistema.

Os resultados deverão ser registrados de acordo com o comportamento **efetivamente observado na aplicação**, mesmo quando esse comportamento for diferente da expectativa inicial do desenvolvimento.

A ausência de defeitos encontrados durante uma execução não deverá ser interpretada como garantia de ausência de defeitos no sistema.

---

# 7. Normas

O processo de testes do ArenaCup terá como principal referência a:

- **ISO/IEC/IEEE 29119 — Software and Systems Engineering — Software Testing.**

A **ISO/IEC/IEEE 29119-3** será utilizada como referência para a organização e documentação dos processos e artefatos de teste.

Quando aplicável, outras referências técnicas relacionadas a testes de software e Qualidade de Software poderão ser utilizadas para complementar as atividades.

---

# 8. Outras Políticas Relevantes

## 8.1 Registro de Defeitos

Os defeitos identificados durante a execução dos testes deverão ser registrados nas **GitHub Issues** do repositório.

Cada registro deverá conter, quando aplicável:

- título;
- descrição;
- ambiente;
- pré-condições;
- passos para reprodução;
- resultado esperado;
- resultado obtido;
- evidências;
- severidade;
- prioridade.

## 8.2 Tratamento dos Defeitos

Conforme a proposta do Projeto de Portfólio (PPP), os defeitos encontrados durante a avaliação **não serão obrigatoriamente corrigidos**.

O objetivo principal é documentar os problemas identificados e demonstrar a aplicação do processo de testes.

## 8.3 Independência dos Resultados

Os resultados dos testes deverão representar o comportamento observado na aplicação, mesmo quando esse comportamento for diferente do esperado inicialmente.

## 8.4 Rastreabilidade

Os testes deverão possuir rastreabilidade sempre que possível entre:

**Requisitos → Cenários → Casos de Teste → Execução → Defeitos → Resultados**

---

# 9. Mensuração do Valor dos Testes

O valor das atividades de teste será avaliado por meio de informações que permitam verificar a efetividade e a abrangência do processo.

Entre as métricas e indicadores que poderão ser utilizados estão:

- quantidade de cenários especificados;
- quantidade de casos de teste executados;
- quantidade de casos aprovados;
- quantidade de casos reprovados;
- quantidade de casos bloqueados;
- quantidade de defeitos identificados;
- distribuição dos defeitos por severidade e prioridade;
- cobertura dos requisitos;
- cobertura das regras de negócio;
- quantidade de testes realizados por técnica;
- resultados de retestes e regressões.

As métricas serão utilizadas para apoiar a análise dos resultados e identificar oportunidades de melhoria no processo de testes.

---

# 10. Arquivamento e Reutilização de Artefatos de Teste

Os artefatos produzidos durante o projeto serão armazenados e versionados na **Wiki e no repositório GitHub do ArenaCup**.

Entre os principais artefatos estão:

- Política de Testes;
- Estratégia de Testes;
- Plano de Testes;
- Especificação de Requisitos;
- Cenários de Teste;
- Casos de Teste;
- Dados de Teste;
- Matriz de Rastreabilidade;
- Relatórios de Execução;
- Métricas;
- Relatório Final de Testes;
- registros de defeitos nas GitHub Issues;
- scripts de automação de testes Web;
- dados utilizados pelos testes automatizados;
- Page Objects e demais componentes de suporte à automação, quando aplicáveis.

Os artefatos poderão ser reutilizados e atualizados em futuras versões do projeto, especialmente para:

- testes de regressão;
- inclusão de novas funcionalidades;
- alteração de requisitos;
- criação de novos casos de teste;
- comparação entre diferentes ciclos de execução.

---

# 11. Melhoria do Processo de Testes

O processo de testes será continuamente avaliado durante o desenvolvimento do ArenaCup.

As oportunidades de melhoria poderão ser identificadas a partir de:

- defeitos encontrados;
- dificuldades durante a execução;
- resultados das métricas;
- mudanças nos requisitos;
- novos riscos identificados;
- análise dos resultados dos testes;
- experiências obtidas durante a execução;
- necessidade de automatização de fluxos repetitivos.

Quando necessário, os artefatos e a abordagem de testes poderão ser revisados para melhorar a cobertura, a rastreabilidade, a eficiência e a qualidade das atividades realizadas.

A melhoria do processo será realizada de forma incremental, acompanhando a evolução do projeto.

---

# 12. Artefatos e Ferramentas de Apoio

O processo de testes utilizará ferramentas para desenvolvimento, versionamento, documentação, registro de defeitos e automação.

### Ferramentas

- Git;
- GitHub;
- GitHub Wiki;
- GitHub Issues;
- Visual Studio Code;
- Node.js;
- Express;
- **Playwright — automação de testes Web;**
- Cypress, quando aplicável.

### Artefatos

- Política de Testes;
- Estratégia de Testes;
- Plano de Testes;
- Especificação de Requisitos;
- Cenários de Teste;
- Casos de Teste;
- Matriz de Rastreabilidade;
- Relatório de Execução;
- Métricas;
- Relatório Final de Testes;
- Scripts de Automação Web;
- Page Objects;
- Dados de Teste utilizados pela automação.

---

# 13. Responsabilidades

As atividades de testes do Projeto de Portfólio são de responsabilidade da autora do projeto, incluindo:

- análise dos requisitos;
- planejamento dos testes;
- elaboração dos artefatos;
- definição das técnicas de teste;
- preparação dos dados de teste;
- execução dos testes manuais e automatizados;
- registro dos resultados;
- registro e acompanhamento dos defeitos;
- análise das métricas;
- realização de retestes e regressões quando aplicáveis;
- manutenção e execução dos testes automatizados, quando aplicáveis;
- elaboração dos relatórios.

---

# 14. Revisão da Política

Esta Política de Testes deverá ser revisada sempre que ocorrerem mudanças significativas:

- no escopo do projeto;
- nos requisitos;
- nas regras de negócio;
- na estratégia de testes;
- no processo de desenvolvimento;
- nas ferramentas utilizadas;
- ou na abordagem de Qualidade de Software adotada.

As alterações relevantes deverão ser registradas no **Histórico de Mudanças** deste documento.

---

# 15. Referências

- ISO/IEC/IEEE 29119 — Software and Systems Engineering — Software Testing.
- ISO/IEC/IEEE 29119-3 — Test Documentation.
- Documentação do projeto ArenaCup.
- Requisitos do Sistema do ArenaCup.
- Estratégia de Testes do ArenaCup.
- Plano de Testes do ArenaCup.