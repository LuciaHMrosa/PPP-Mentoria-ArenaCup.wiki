# 📜 Política de Testes

**Projeto:** ArenaCup — Sistema Web de Gerenciamento de Torneios

## Histórico de Mudanças

| Versão | Data | Autor | Descrição da alteração |
|--------|------|-------|------------------------|
| 1.0 | 06/08/2026 | Lúcia Helena de Melo Rosa | Criação inicial da Política de Testes |

---

# 1. Objetivo

Esta Política de Testes estabelece os princípios, diretrizes e responsabilidades relacionados às atividades de testes do projeto **ArenaCup**, definindo a abordagem de qualidade adotada durante o desenvolvimento e a avaliação da aplicação.

O documento tem como finalidade orientar a elaboração dos demais artefatos de teste e servir como referência para o planejamento, especificação, execução, documentação e análise dos resultados obtidos ao longo do projeto.

---

# 2. Escopo

Esta política aplica-se a todas as funcionalidades desenvolvidas para o ArenaCup, incluindo:

- autenticação de usuários;
- controle de acesso por perfil;
- gerenciamento de equipes;
- gerenciamento de torneios;
- inscrições em torneios;
- geração automática de partidas;
- registro de resultados;
- atualização da classificação;
- navegação e interação da interface Web.

A política contempla tanto as atividades de testes manuais quanto as atividades de automação previstas para etapas posteriores do projeto.

---

# 3. Objetivos da Qualidade

As atividades de teste do ArenaCup têm como objetivos principais:

- verificar se o sistema atende aos requisitos especificados;
- validar as regras de negócio definidas para o projeto;
- identificar defeitos antes de eventuais evoluções da aplicação;
- documentar de forma estruturada os resultados dos testes;
- produzir evidências que demonstrem a aplicação prática de processos de Qualidade de Software.

---

# 4. Princípios de Teste

O processo de testes do ArenaCup será orientado pelos seguintes princípios:

## 4.1 Testes demonstram a presença de defeitos

Os testes têm como finalidade identificar comportamentos incorretos, inconsistências e defeitos existentes na aplicação. A ausência de falhas durante os testes não garante que o sistema esteja livre de defeitos.

## 4.2 Base em requisitos

Todos os testes deverão possuir rastreabilidade com os requisitos funcionais e regras de negócio definidos para o projeto.

## 4.3 Documentação estruturada

As atividades de teste deverão ser registradas por meio de artefatos formais, permitindo repetibilidade, rastreabilidade e consulta posterior.

## 4.4 Independência da avaliação

Os resultados dos testes deverão refletir o comportamento observado na aplicação, independentemente da intenção original do desenvolvimento.

## 4.5 Evolução incremental

Os artefatos de teste poderão ser refinados ao longo do projeto conforme novas funcionalidades ou riscos forem identificados.

---

# 5. Abordagem de Testes

O projeto adotará uma abordagem composta por testes manuais e automação gradual.

Inicialmente serão priorizados os testes manuais baseados em requisitos e regras de negócio. Posteriormente serão selecionados fluxos críticos para automação dos testes Web.

As principais abordagens previstas incluem:

- testes funcionais;
- testes baseados em regras de negócio;
- testes de autorização e autenticação;
- testes de interface Web;
- testes de regressão em funcionalidades automatizadas.

---

# 6. Registro de Defeitos

Todos os defeitos identificados durante a execução dos testes deverão ser registrados nas **GitHub Issues** do repositório do projeto.

Cada defeito deverá conter, no mínimo:

- título;
- ambiente;
- pré-condições;
- passos para reprodução;
- resultado esperado;
- resultado obtido;
- evidências;
- severidade;
- prioridade.

Conforme a proposta do Projeto de Portfólio (PPP), os defeitos encontrados **não serão obrigatoriamente corrigidos durante a etapa de avaliação**, sendo utilizados como evidências do processo de testes.

---

# 7. Artefatos de Teste

O processo de Qualidade de Software do ArenaCup utilizará os seguintes artefatos principais:

- Política de Testes;
- Estratégia de Testes;
- Plano de Testes;
- Requisitos do Sistema;
- Cenários de Teste;
- Casos de Teste;
- Matriz de Rastreabilidade;
- Relatório de Execução;
- Métricas;
- Relatório Final de Testes.

Todos os artefatos serão mantidos na **Wiki do repositório GitHub** do projeto.

---

# 8. Ferramentas

As principais ferramentas previstas para o projeto são:

- Git;
- GitHub;
- GitHub Wiki;
- GitHub Issues;
- Visual Studio Code;
- Node.js;
- Express;
- Playwright ou Cypress (automação Web, quando aplicável).

---

# 9. Responsabilidades

Durante o desenvolvimento do Projeto de Portfólio, as atividades de testes são de responsabilidade da autora do projeto, abrangendo:

- planejamento dos testes;
- elaboração dos artefatos;
- execução dos testes manuais;
- registro dos defeitos;
- análise dos resultados;
- definição das métricas;
- elaboração do relatório final.

---

# 10. Revisão da Política

Esta Política de Testes poderá ser revisada sempre que ocorrerem mudanças significativas no escopo do projeto, na estratégia de testes ou na abordagem de Qualidade de Software adotada pelo ArenaCup.

---

# 11. Referências

- ISO/IEC/IEEE 29119 — Software and Systems Engineering — Software Testing.
- Documentação do projeto ArenaCup.
- Requisitos do Sistema do ArenaCup.
- Estratégia de Testes do ArenaCup (quando disponível).