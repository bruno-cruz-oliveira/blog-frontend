# Blog Frontend

Este é um projeto de Blog moderno construído com **Next.js 16** e **React 19**, servindo como interface (frontend) para um backend desenvolvido em **NestJS**.

## 🚀 Tecnologias Utilizadas

O projeto utiliza uma stack robusta e moderna:

*   **[Next.js 16](https://nextjs.org/)** - O framework React para a Web.
*   **[Tailwind CSS 4](https://tailwindcss.com/)** - Framework de utilitários CSS para estilização rápida.
*   **[Drizzle ORM](https://orm.drizzle.team/)** - ORM TypeScript leve e performático.
*   **[SQLite](https://www.sqlite.org/index.html)** - Banco de dados SQL embutido (via `better-sqlite3`).
*   **[React Markdown](https://github.com/remarkjs/react-markdown)** - Para renderização de conteúdo Markdown.
*   **[Zod](https://zod.dev/)** - Validação de schemas TypeScript.
*   **[Lucide React](https://lucide.dev/)** - Ícones bonitos e consistentes.

## 🛠️ Pré-requisitos

Antes de começar, certifique-se de ter instalado em sua máquina:

*   [Node.js](https://nodejs.org/) (versão 20 ou superior recomendada)
*   npm (geralmente vem com o Node.js)

## 📦 Instalação

1.  Clone o repositório:
    ```bash
    git clone https://github.com/seu-usuario/blog-frontend.git
    cd blog-frontend
    ```

2.  Instale as dependências:
    ```bash
    npm install
    # ou
    yarn install
    # ou
    pnpm install
    ```

## ⚙️ Configuração

1.  Copie o arquivo de exemplo de variáveis de ambiente:
    ```bash
    cp .env.local-EXAMPLE .env.local
    ```

2.  Abra o arquivo `.env.local` e preencha as variáveis necessárias (se houver alguma configuração específica pendente).

## 🗄️ Banco de Dados

Este projeto usa SQLite com Drizzle ORM. Para configurar o banco de dados:

1.  Execute as migrações para criar as tabelas:
    ```bash
    npm run migrate
    ```

2.  Popule o banco de dados com dados iniciais (Seed):
    ```bash
    npm run seed
    ```

## ▶️ Como Rodar

Para iniciar o servidor de desenvolvimento:

```bash
npm run dev
```

Abra [http://localhost:3000](http://localhost:3000) no seu navegador para ver o resultado.

## 📜 Scripts do Projeto

*   `npm run dev`: Inicia o ambiente de desenvolvimento.
*   `npm run build`: Cria a build de produção.
*   `npm run start`: Inicia o servidor de produção.
*   `npm run lint`: Executa o linter para verificar o código.
*   `npm run migrate`: Executa migrações do banco de dados (Drizzle Kit).
*   `npm run seed`: Popula o banco de dados com dados de teste.

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo LICENSE para mais detalhes.
