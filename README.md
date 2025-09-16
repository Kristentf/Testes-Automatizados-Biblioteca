📚 Biblioteca com Testes Automatizados em JavaScript

Este repositório é um exemplo prático e educativo de como implementar testes automatizados em JavaScript usando Jest.
O projeto demonstra uma aplicação simples de gerenciamento de empréstimo de livros, servindo como base para aprender conceitos de testes unitários, integração e end-to-end.

🚀 Funcionalidades

Cadastro de livros e usuários

Empréstimo de livros com controle de limite (máximo 3 por usuário)

Devolução de livros

Validações de disponibilidade e regras de negócio

O foco não é a complexidade da aplicação, mas sim as boas práticas de testes.

🛠️ Tecnologias Utilizadas

Node.js – Ambiente de execução JavaScript

Jest – Framework de testes para JavaScript

Babel – Transpilador para compatibilidade ES6+

JavaScript ES6+ – Versão moderna da linguagem

🧪 Estrutura de Testes

O projeto inclui diferentes níveis de testes:

Tipo de Teste	Descrição
Unitário	Verifica o comportamento de cada classe isoladamente (Livro, Usuario, Biblioteca).
Integração	Garante que os módulos funcionem corretamente quando combinados.
End-to-End (E2E)	Simula fluxos completos do sistema, como cadastro, empréstimo e devolução.
📂 Estrutura do Projeto
├── src/                 # Código-fonte da aplicação
│   ├── livro.js
│   ├── usuario.js
│   └── biblioteca.js
├── tests/
│   ├── unit/           # Testes unitários
│   ├── integration/    # Testes de integração
│   └── e2e/            # Testes end-to-end
├── .babelrc            # Configuração do Babel
├── .gitignore          # Arquivos e pastas ignorados pelo Git
├── package.json        # Configurações e scripts do projeto
└── README.md           # Documentação

⚡ Como Executar
1️⃣ Pré-requisitos

Node.js
 instalado (versão LTS recomendada)

2️⃣ Instalação
git clone <URL_DO_REPOSITORIO>
cd nome-do-projeto
npm install


Rodar um teste específico:

npm test -- caminho/do/arquivo.test.js

⚙️ Configuração do Babel (.babelrc)

Exemplo de configuração mínima para transpilar código ES6+:

{
  "presets": ["@babel/preset-env"]
}

🧹 Arquivos Ignorados (.gitignore)

Exemplo de itens ignorados:

node_modules/
coverage/
.env

💡 Sugestões de Uso

Este repositório pode servir como base de estudo para:

Boas práticas de testes em JavaScript

Estrutura de pastas e organização de código

Integração com ferramentas de CI/CD para testes automatizados