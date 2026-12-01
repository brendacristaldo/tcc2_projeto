# Tesouraria Digital

Sistema web de gestão financeira desenvolvido como Trabalho de Conclusão de Curso (TCC), com o objetivo de auxiliar na organização, no controle e no acompanhamento das movimentações financeiras da congregação de Águas de Canindú 2, em São José dos Campos – SP (ADBrás – Ministério de Madureira).

A aplicação digitaliza processos anteriormente realizados de forma manual, permitindo maior organização dos registros financeiros, rastreabilidade das operações e acompanhamento das informações pelos responsáveis pela administração da igreja.

---

## Sobre o projeto

O **Tesouraria Digital** foi desenvolvido considerando as necessidades dos tesoureiros e do pastor da congregação, buscando centralizar as informações financeiras e facilitar o gerenciamento dos recursos.

O sistema possui diferentes níveis de acesso, permitindo que cada usuário visualize e execute operações de acordo com seu perfil e suas permissões.

## Funcionalidades

### Gestão financeira
- Cadastro e consulta de entradas e saídas financeiras.
- Associação de movimentações a grupos, categorias e formas de pagamento.
- Vinculação de movimentações a eventos.
- Anexação e consulta de comprovantes financeiros.
- Consulta do histórico de movimentações.

### Gestão de grupos e usuários
- Cadastro e gerenciamento de usuários.
- Cadastro e gerenciamento de grupos da congregação.
- Associação de tesoureiros aos respectivos grupos.
- Controle de acesso conforme o perfil do usuário.

### Painel de acompanhamento
- Dashboard financeiro para acompanhamento das movimentações.
- Painel consolidado para visualização das informações pelo pastor.
- Indicadores e gráficos para facilitar a análise financeira.

### Relatórios e auditoria
- Geração de relatórios financeiros em PDF e Excel.
- Registro de alterações e exclusões de movimentações.
- Consulta ao histórico de auditoria, permitindo identificar os responsáveis pelas operações e acompanhar as alterações realizadas.

---

## Tecnologias utilizadas

O projeto foi desenvolvido utilizando tecnologias para construção da interface, implementação das regras de negócio, comunicação entre frontend e backend e persistência dos dados.

| Categoria | Tecnologias |
|---|---|
| Frontend | React, JavaScript, HTML5 e CSS3 |
| Estilização | Tailwind CSS |
| Backend | Node.js e Express |
| Banco de dados | PostgreSQL |
| Autenticação | JSON Web Token (JWT) e bcrypt |
| Upload de arquivos | Multer |
| Gráficos | Recharts |
| Relatórios PDF | jsPDF e jsPDF-AutoTable |
| Relatórios Excel | SheetJS (xlsx) |
| Versionamento | Git e GitHub |

---

## Arquitetura do projeto

A aplicação utiliza uma arquitetura cliente-servidor, organizada em duas partes principais:

- **Frontend:** responsável pela interface de interação com os usuários, desenvolvido com React.
- **Backend:** responsável pelo processamento das requisições, implementação das regras de negócio, autenticação e comunicação com o banco de dados, utilizando Node.js e Express.

A comunicação entre as duas camadas ocorre por meio de requisições HTTP, utilizando uma API REST.

### Estrutura de diretórios

```text
tcc2_projeto/
│
├── backend/
│   ├── src/
│   │   ├── config/
│   │   │   ├── database.js
│   │   │   └── upload.js
│   │   │
│   │   ├── controllers/
│   │   ├── middlewares/
│   │   └── routes/
│   │
│   ├── server.js
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── routes/
│   │   └── services/
│   │
│   └── package.json
│
├── package.json
└── README.md
```

---

## Como executar o projeto

### Pré-requisitos

Antes de iniciar, é necessário ter instalado:

- [Node.js](https://nodejs.org/)
- [PostgreSQL](https://www.postgresql.org/)
- [Git](https://git-scm.com/)

### 1. Clonar o repositório

```bash
git clone https://github.com/brendacristaldo/tcc2_projeto.git
```

Acesse a pasta do projeto:

```bash
cd tcc2_projeto
```

### 2. Configurar o backend

Acesse a pasta do backend:

```bash
cd backend
```

Instale as dependências:

```bash
npm install
```

Crie um arquivo `.env` na pasta `backend` com as configurações de conexão ao PostgreSQL:

```env
PORT=3000

DB_HOST=localhost
DB_PORT=5432
DB_NAME=nome_do_banco
DB_USER=seu_usuario
DB_PASSWORD=sua_senha
```

Substitua os valores pelas configurações do seu ambiente.

Inicie o servidor em modo de desenvolvimento:

```bash
npm run dev
```

O backend estará disponível em:

```text
http://localhost:3000
```

### 3. Configurar o frontend

Abra outro terminal e acesse a pasta do frontend:

```bash
cd frontend
```

Instale as dependências:

```bash
npm install
```

Inicie a aplicação:

```bash
npm run dev
```

O Vite disponibilizará o endereço local indicado no terminal, normalmente:

```text
http://localhost:5173
```

**Observação:** para executar a aplicação completamente, é necessário configurar o banco PostgreSQL com a estrutura de tabelas utilizada pelo sistema e manter o backend em execução. As configurações locais devem ser ajustadas conforme o ambiente de desenvolvimento.

---

## Autoria

Projeto desenvolvido por **Brenda Beatriz Cristaldo** como Trabalho de Conclusão de Curso do curso de Engenharia de Software da Universidade Tecnológica Federal do Paraná (UTFPR).

**Instituição:** Universidade Tecnológica Federal do Paraná – UTFPR

**Curso:** Engenharia de Software

**Finalidade:** Trabalho de Conclusão de Curso (TCC).

---

## Licença

Este projeto está disponibilizado sob a licença [MIT](LICENSE).
