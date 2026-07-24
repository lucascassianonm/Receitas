# 🍳 ReceitasIA

> Seu assistente culinário inteligente movido a Inteligência Artificial.

**ReceitasIA** é uma aplicação web desenvolvida para gerar receitas personalizadas e criativas utilizando modelos avançados de IA (OpenAI / Google Gemini). O projeto foi construído com a versão mais recente do **Next.js**, estilizado com **Tailwind CSS** e escrito em **TypeScript**.

---

## 🚀 Tecnologias Utilizadas

O projeto utiliza as seguintes tecnologias e bibliotecas:

- **Framework:** [Next.js 15](https://nextjs.org/) (App Router)
- **Linguagem:** [TypeScript](https://www.typescriptlang.org/)
- **Biblioteca de UI / Estilização:** [React 18](https://react.dev/), [Tailwind CSS](https://tailwindcss.com/) & [Lucide React](https://lucide.dev/) (Ícones)
- **Inteligência Artificial:** [Vercel AI SDK](https://sdk.vercel.ai/docs) (`ai` e `@ai-sdk/openai`)
- **Renderização de Markdown:** `react-markdown` e `remark-gfm`

---

## 🛠️ Pré-requisitos

Antes de começar, certifique-se de ter instalado em sua máquina:
- [Node.js](https://nodejs.org/) (versão 18.x ou superior)
- `npm`, `yarn` ou `pnpm`

---

## 📦 Configuração e Instalação

1. Clone o repositório:
   ```bash
   git clone [https://github.com/lucascassiano/Receitas.git](https://github.com/lucascassiano/Receitas.git)
   cd Receitas

2. Instale as dependências:
Bash
npm install
# ou
yarn install

3. Configure as Variáveis de Ambiente:
Crie um arquivo .env.local na raiz do projeto com a sua chave da OpenAI (ou ajuste conforme o provedor utilizado):
Snippet de código
# Chave da API da OpenAI para geração de receitas
OPENAI_API_KEY=sua_chave_openai_aqui


⚙️ Executando o Projeto
Para rodar a aplicação em ambiente de desenvolvimento, execute:
Bash
npm run dev
# ou
yarn dev

Abra o navegador e acesse http://localhost:3000 para ver a aplicação em execução.


📜 Scripts Disponíveis
npm run dev: Inicia o servidor de desenvolvimento.
npm run build: Cria a versão de produção otimizada.
npm run start: Inicia o servidor de produção após o build.
npm run lint: Executa a verificação do ESLint para garantir a qualidade do código.


📄 Licença
Este projeto é de uso pessoal e educacional.
