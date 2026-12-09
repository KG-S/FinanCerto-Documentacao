# FinanCerto — Documentação Técnica

**Versão:** 1.0  
**Data:** Dezembro de 2026

## 1. Introdução

O FinanCerto é um sistema web de gerenciamento financeiro pessoal. Seu objetivo é permitir que usuários registrem receitas e despesas, organizem movimentações por categorias e acompanhem sua situação financeira por meio de um dashboard.

A aplicação utiliza uma arquitetura dividida em frontend e backend, que se comunicam por meio de uma API HTTP.

## 2. Tecnologias Utilizadas

### 2.1. Frontend

O frontend é responsável pela interface visual e pela interação com o usuário.

Tecnologias utilizadas:

- **Next.js 15:** framework utilizado para desenvolvimento da aplicação web.
- **React 19:** biblioteca utilizada para construção das interfaces.
- **TypeScript:** linguagem que adiciona tipagem estática ao JavaScript.
- **Tailwind CSS:** ferramenta para estilização dos componentes.
- **Axios:** responsável pela comunicação HTTP com o backend.
- **Lucide React:** biblioteca de ícones utilizada na interface.
- **Zustand:** biblioteca disponível no projeto para gerenciamento de estado.

### 2.2. Backend

O backend é responsável pelo processamento das requisições, regras de negócio, autenticação e acesso ao banco de dados.

Tecnologias utilizadas:

- **Node.js:** ambiente de execução JavaScript.
- **TypeScript:** linguagem utilizada no desenvolvimento do servidor.
- **Express:** framework responsável pelas rotas e requisições HTTP.
- **Prisma ORM:** ferramenta de comunicação com o banco de dados.
- **SQLite:** banco de dados relacional utilizado no projeto.
- **JWT:** tecnologia utilizada para autenticação por tokens.
- **Bcrypt:** biblioteca utilizada para proteção das senhas.
- **Swagger:** ferramenta para documentação e consulta das rotas da API.

## 3. Arquitetura do Sistema

O FinanCerto possui uma arquitetura dividida em duas aplicações independentes:

**Frontend:** apresenta as telas, recebe as informações do usuário e envia requisições à API.

**Backend:** recebe as requisições, executa as regras de negócio, valida a autenticação e realiza operações no banco de dados.

A comunicação entre as aplicações ocorre por meio de requisições HTTP, utilizando dados no formato JSON.

### 3.1. Organização do Backend

O backend segue princípios de Clean Architecture, com separação de responsabilidades.

Principais camadas:

- **Domain:** contém entidades e abstrações relacionadas ao domínio da aplicação.
- **Application:** contém os casos de uso e regras de negócio.
- **Presentation:** contém os controladores responsáveis por receber requisições e produzir respostas.
- **Infra:** contém implementações técnicas, como Express, rotas, repositórios Prisma, autenticação e criptografia.

### 3.2. Organização do Frontend

O frontend utiliza a estrutura de diretórios do Next.js.

Principais diretórios:

- `src/app/`: páginas e rotas da aplicação.
- `src/modules/`: funcionalidades organizadas por módulos, como autenticação, categorias, movimentações e dashboard.
- `src/infra/`: configurações e integrações de infraestrutura, como o cliente HTTP Axios.

## 4. Banco de Dados

O sistema utiliza SQLite como banco de dados e Prisma ORM para modelagem e acesso aos registros.

O modelo de dados possui as seguintes entidades principais:

### 4.1. User

Armazena os dados dos usuários.

Campos principais:

- id;
- name;
- email;
- password;
- createdAt;
- updatedAt.

O endereço de e-mail é único para cada usuário.

### 4.2. Category

Armazena as categorias utilizadas para organizar movimentações e metas.

Campos principais:

- id;
- name;
- isCustom;
- userId;
- createdAt.

O campo `isCustom` identifica categorias personalizadas. Uma categoria personalizada pode estar vinculada ao usuário que a criou.

### 4.3. Transaction

Armazena as receitas e despesas dos usuários.

Campos principais:

- id;
- description;
- amount;
- type;
- date;
- categoryId;
- userId;
- createdAt.

O campo `type` identifica o tipo de movimentação, podendo ser `INCOME` (receita) ou `EXPENSE` (despesa).

### 4.4. Goal

Armazena metas ou limites financeiros associados a categorias.

Campos principais:

- id;
- amount;
- categoryId;
- userId;
- createdAt.

**Observação:** as metas e os limites financeiros possuem estrutura implementada no backend e na API. Sua utilização pela interface do usuário depende da implementação das funcionalidades correspondentes no frontend.

### 4.5. Relacionamentos

- Um usuário pode possuir várias movimentações.
- Um usuário pode possuir várias categorias personalizadas.
- Uma categoria pode estar associada a várias movimentações.
- Um usuário pode possuir várias metas.
- Uma meta está associada a uma categoria e a um usuário.

## 5. API e Endpoints

A API é desenvolvida com Express e disponibiliza rotas para gerenciamento de usuários, autenticação, categorias, movimentações e metas.

### 5.1. Usuários

| Método | Rota | Descrição |
|---|---|---|
| POST | `/users` | Cadastra um usuário |

### 5.2. Autenticação

| Método | Rota | Descrição |
|---|---|---|
| POST | `/auth/login` | Autentica o usuário e retorna um token JWT |

### 5.3. Categorias

As rotas de categorias exigem autenticação.

| Método | Rota | Descrição |
|---|---|---|
| GET | `/categories` | Lista categorias globais e personalizadas do usuário |
| POST | `/categories` | Cria uma categoria personalizada |

### 5.4. Movimentações

As rotas de movimentações exigem autenticação.

| Método | Rota | Descrição |
|---|---|---|
| GET | `/transactions` | Lista movimentações do usuário |
| POST | `/transactions` | Cadastra uma movimentação |
| PUT | `/transactions/:id` | Atualiza uma movimentação |
| DELETE | `/transactions/:id` | Exclui uma movimentação |

A consulta de movimentações também permite filtros por data inicial, data final, categoria e tipo.

### 5.5. Metas e Limites

As rotas de metas exigem autenticação.

| Método | Rota | Descrição |
|---|---|---|
| POST | `/goals` | Cadastra uma meta ou limite |
| GET | `/goals` | Lista metas e limites |
| GET | `/goals/:id` | Consulta uma meta específica |
| DELETE | `/goals/:id` | Exclui uma meta |

## 6. Autenticação e Segurança

A autenticação é realizada por meio de tokens JWT.

O fluxo de autenticação funciona da seguinte maneira:

1. O usuário informa seu e-mail e senha.
2. O backend verifica as credenciais.
3. Caso sejam válidas, o sistema retorna um token JWT.
4. O frontend armazena o token para utilização nas requisições autenticadas.
5. O cliente Axios adiciona automaticamente o token no cabeçalho `Authorization`.
6. O middleware de autenticação do backend valida o token antes de permitir o acesso às rotas protegidas.

As senhas são protegidas utilizando Bcrypt.

## 7. Comunicação entre Frontend e Backend

A comunicação ocorre por meio do Axios.

O cliente HTTP está configurado no arquivo:

`src/infra/http/axios/axiosClient.ts`

A URL padrão da API é:

`http://localhost:3000`

Essa configuração pode ser alterada por meio da variável de ambiente `NEXT_PUBLIC_API_URL`.

O frontend utiliza a API para consultar categorias, cadastrar categorias e realizar operações com movimentações financeiras.

## 8. Funcionamento do Dashboard

O Dashboard reúne informações financeiras do usuário autenticado.

Entre suas funcionalidades estão:

- Exibição de receitas, despesas e saldo.
- Visualização de gráficos financeiros.
- Comparação mensal de receitas e despesas.
- Organização de despesas por categoria.
- Listagem de movimentações recentes.
- Filtro de visualização por período: últimos 7 dias, últimos 30 dias, últimos 6 meses e todo o período.
- Cadastro, edição e exclusão de movimentações.
- Cadastro de categorias personalizadas.

Os resumos são calculados a partir das movimentações consultadas e das categorias disponíveis.

## 9. Instalação e Configuração

### 9.1. Pré-requisitos

Para executar o projeto localmente, são necessários:

- Node.js instalado.
- npm instalado.
- Git instalado.
- Editor de código, como Visual Studio Code.

### 9.2. Configuração do Backend

Acesse a pasta do backend pelo terminal:

```bash
cd FinanCerto-backend
```

Instale as dependências:

```bash
npm install
```

Crie um arquivo `.env` na raiz do backend, utilizando o `.env.example` como referência.

Configure as variáveis:

```env
PORT="3000"
DATABASE_URL="file:./dev.db"
SECRET="sua_chave_secreta_jwt"
KEY="sua_chave_de_aplicacao"
```

Utilize valores secretos próprios e não compartilhe o arquivo `.env`.

Gere o Prisma Client:

```bash
npx prisma generate
```

Crie as tabelas do banco de dados:

```bash
npx prisma migrate dev --name init
```

Para carregar as categorias predefinidas:

```bash
npm run db:seed
```

Inicie o servidor:

```bash
npm run dev
```

O backend ficará disponível, por padrão, em:

`http://localhost:3000`

### 9.3. Configuração do Frontend

Em outro terminal, acesse a pasta do frontend:

```bash
cd FinanCerto-frontend
```

Instale as dependências:

```bash
npm install
```

Crie um arquivo `.env.local` na raiz do frontend:

```env
NEXT_PUBLIC_API_URL=http://localhost:3000
```

Inicie a aplicação:

```bash
npm run dev
```

O frontend ficará disponível em:

`http://localhost:3001`

**Importante:** o backend deve estar em execução para que o frontend consiga consultar e cadastrar informações.

## 10. Documentação da API com Swagger

O backend possui documentação interativa das rotas utilizando Swagger.

Com o servidor em execução, acesse:

`http://localhost:3000/docs`

A interface permite consultar os endpoints, visualizar parâmetros e verificar os formatos de requisição e resposta documentados.

## 11. Considerações Técnicas

O sistema foi desenvolvido com separação entre interface, regras de negócio e infraestrutura, facilitando a manutenção e a evolução do projeto.

A utilização de TypeScript contribui para a organização e a identificação de erros durante o desenvolvimento. O Prisma facilita a comunicação com o banco de dados, enquanto o JWT permite proteger as operações que dependem da identificação do usuário.

## 12. Considerações Finais

A documentação técnica apresenta a estrutura, as tecnologias, os principais componentes e os procedimentos necessários para instalação e execução do FinanCerto.

Este documento serve como referência para desenvolvedores responsáveis pela manutenção, correção de problemas e implementação de novas funcionalidades.