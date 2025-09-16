# 📚 Sistema de Biblioteca Online

Este é um projeto acadêmico simples que simula um **sistema de biblioteca**, permitindo gerenciar **livros** e **usuários**.  

O foco é demonstrar o uso de **testes automatizados** (Unitários e de Integração) utilizando apenas **Node.js puro**, sem frameworks de teste (como Jest ou Mocha).  

---

## 🚀 Funcionalidades

- **Classe Livro**
  - Criar livros com título e status de disponibilidade.  
  - Emprestar e devolver livros.  
  - Impede emprestar um livro já emprestado.  

- **Classe Usuário**
  - Criar usuários com nome e lista de livros emprestados.  
  - Emprestar até **3 livros por usuário**.  
  - Impede pegar livros indisponíveis.  
  - Permite devolver livros específicos.  

---

## 📂 Estrutura do Projeto

📦 bibliotecaTestesSoftware
┣ 📂 src
┃ ┣ 📜 livro.js
┃ ┗ 📜 usuario.js
┣ 📂 tests
┃ ┣ 📜 livro.test.js
┃ ┗ 📜 usuario.test.js
┣ 📜 package.json
┗ 📜 README.md

yaml
Copiar código

---

## 🛠️ Pré-requisitos

- **Node.js** instalado (versão 18 ou superior recomendada).  
- Nenhuma dependência externa é necessária.  

---

## ▶️ Como rodar o projeto

1. Clone este repositório:
   ```sh
   git clone https://github.com/seuusuario/bibliotecaTestesSoftware.git
   cd bibliotecaTestesSoftware
Execute os arquivos de teste diretamente com Node:

sh
Copiar código
node tests/livro.test.js
node tests/usuario.test.js
O console mostrará o resultado de cada teste:

python-repl
Copiar código
✅ deve criar um livro com título e como disponível true
✅ retorna indisponível após emprestar
❌ deve lançar erro ao emprestar livro indisponível
...
🧪 Sobre os Testes
Os testes foram escritos sem frameworks.

Cada teste usa console.assert e exibe ✅ (sucesso) ou ❌ (falha) no terminal.

Estão divididos em dois arquivos:

livro.test.js → valida a classe Livro

usuario.test.js → valida a classe Usuário

📌 Melhorias Futuras
Implementar uma interface de linha de comando (CLI) para interação com usuários e livros.

Adicionar persistência de dados (JSON ou banco de dados).

Migrar os testes para Jest ou Mocha para relatórios mais completos.

👨‍💻 Autor
Projeto desenvolvido por Kristen como prática de Testes de Software em um sistema simples de Biblioteca Online.