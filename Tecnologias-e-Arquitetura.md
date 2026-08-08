## 🛠️ Tecnologias e Arquitetura

## 🏆 ArenaCup

O ArenaCup é uma aplicação Web desenvolvida utilizando JavaScript e Node.js, com o framework Express responsável pelo servidor e pelo gerenciamento das rotas da aplicação.

A aplicação utiliza renderização de páginas por meio de templates EJS.

---

# 💻 Stack tecnológica

## Backend

### Node.js

Ambiente de execução utilizado para executar o JavaScript no lado do servidor.

### Express

Framework utilizado para construção do servidor Web, gerenciamento de rotas, sessões e processamento das requisições da aplicação.

---

## Frontend

### HTML

Utilizado para estruturar as páginas da aplicação.

### CSS

Utilizado para personalizações visuais e estilos específicos da aplicação.

### JavaScript

Utilizado para comportamentos e interações da aplicação.

### EJS

Template engine utilizada para renderização dinâmica das páginas HTML no servidor.

---

## 🎨 Interface

### Bootstrap 5

Framework CSS utilizado para construção da interface e componentes visuais da aplicação.

O Bootstrap também auxilia na construção de uma interface responsiva para diferentes tamanhos de tela.

---

## 💾 Armazenamento

O ArenaCup utiliza armazenamento **em memória**, utilizando estruturas de dados JavaScript, como arrays e objetos.

Não existe banco de dados persistente no MVP.

### ⚠️ Importante

Os dados armazenados são perdidos quando a aplicação é reiniciada.

A utilização de armazenamento em memória foi adotada para manter o escopo do projeto controlado e concentrar os esforços da mentoria nas atividades de Qualidade de Software.

---

# 🏗️ Estrutura da aplicação

A aplicação possui uma organização baseada em responsabilidades.

```text
ArenaCup/
│
├── app.js
├── package.json
├── README.md
│
├── data/
│   └── store.js
│
├── middleware/
│   └── auth.js
│
├── services/
│   └── tournamentService.js
│
├── views/
│   └── *.ejs
│
└── public/
    └── css/
        └── style.css