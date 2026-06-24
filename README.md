# Persistência com Rust, MySQL e Repositório Genérico

Este projeto é uma aplicação CLI em Rust que demonstra um CRUD completo de clientes com persistência em banco de dados MySQL, utilizando conceitos de generics, macros e uma camada de repositório abstraída.

## 📚 O que é este projeto?

A ideia central é mostrar como realizar persistência de dados em Rust de forma organizada, separando responsabilidades em módulos e aproveitando recursos como:

- conexão com MySQL
- repositório genérico para operações CRUD
- macro para geração de SQL
- interface interativa em terminal

## 🎯 Pontos principais

### 1. Persistência em banco de dados
O projeto conecta a uma instância de MySQL e executa operações de criação, leitura, atualização e exclusão de clientes.

### 2. Repositório genérico
A lógica de acesso a dados foi abstraída em um repositório genérico, permitindo reutilizar operações para diferentes modelos.

### 3. Macro para geração de SQL
O subprojeto model-macro define uma macro que gera automaticamente a estrutura do modelo e o SQL básico para:

- criação de tabela
- inserção
- atualização
- exclusão
- seleção

### 4. Interface de terminal
A aplicação oferece um menu interativo para executar as operações CRUD diretamente no console.

---

## 🧱 Estrutura do projeto

```text
rust-persistencia-orm-generics/
├── Cargo.toml
├── model-macro/
│   ├── Cargo.toml
│   └── src/
│       └── lib.rs
└── src/
    ├── main.rs
    ├── config/
    │   └── cnn.rs
    ├── models/
    │   └── cliente.rs
    ├── repositorios/
    │   └── generico_repositorio.rs
    └── tela/
        └── display.rs
```

---

## ⚙️ Pré-requisitos

Antes de executar o projeto, você precisará de:

- Rust e Cargo instalados
- MySQL rodando localmente
- uma base de dados criada

## 🔧 Configuração do banco

Crie um arquivo .env na raiz do projeto com uma variável chamada DATABASE_URL, por exemplo:

```env
DATABASE_URL=mysql://root:senha@localhost:3306/rust_db
```

Se preferir, você também pode definir a mesma variável diretamente no ambiente do sistema.

> O projeto usa a crate dotenv para carregar essa configuração automaticamente.

---

## ▶️ Como executar

No terminal, rode:

```bash
cargo run
```

Ao iniciar, você verá um menu semelhante a este:

```text
CRUD Clientes
1. Criar Cliente
2. Listar Clientes
3. Atualizar Cliente
4. Excluir Cliente
5. Sair
```

---

## 🗄️ Observações importantes

O modelo Cliente está definido com os campos:

- id
- nome
- telefone

A estrutura da tabela é gerada pelo macro presente em model-macro, e a lógica para criar a tabela aparece no código principal como parte de exemplos de uso.

Se necessário, você pode descomentar as linhas de criação/remoção da tabela em src/main.rs para inicializar o schema da aplicação.

---

## 🧠 Conceitos Rust utilizados

Este projeto aborda de forma prática:

- generics
- traits
- macros
- tratamento de erros com Result
- conexão com banco de dados
- modularização de código
- interação com entrada/saída no terminal

---

## 📝 Licença

Este projeto é de caráter educacional e pode ser usado como base para estudos de persistência em Rust.
