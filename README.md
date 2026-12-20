# AppSaúde — Gestão editorial de conteúdo em saúde preventiva

![AppSaúde — Gestão editorial de conteúdo em saúde preventiva](docs/thumbnail.webp)

Painel web para planejar, gerar com IA e aprovar posts de saúde preventiva voltados ao ambiente de trabalho. Todo texto passa por revisão humana antes de ser publicado.

![Next.js](https://img.shields.io/badge/Next.js-14-black?logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-API-412991?logo=openai&logoColor=white)
![Notion](https://img.shields.io/badge/Notion-API-000000?logo=notion&logoColor=white)
![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-green)

> Contexto: projeto pessoal desenvolvido em 2026 para apoiar a rotina de uma enfermeira que produz conteúdo de saúde corporativa para o LinkedIn.

## Sobre

Manter uma linha editorial de saúde preventiva é trabalhoso, e textos gerados por IA sem controle tendem a sair genéricos ou, pior, sugerir diagnósticos e medicamentos. O AppSaúde organiza esse trabalho num painel único, que junta:

1. **Curadoria de fontes oficiais**: leitura do feed RSS de notícias da Organização Mundial da Saúde (OMS) para inspirar pautas de atualidade.
2. **Geração assistida com regras**: os prompts definem uma persona de enfermeira de saúde corporativa e proíbem citar medicamentos, prometer cura, fazer diagnósticos ou usar tom alarmista.
3. **Notion como CMS**: as pautas e os textos ficam num banco do Notion, com status editorial (`Ideia` → `Gerado` → `Aprovado`).
4. **Revisão humana obrigatória**: nada é publicado automaticamente. A profissional aprova ou reprova cada texto no painel, e a publicação nas redes continua manual.

## Funcionalidades

- **Painel de ideias**: lista as pautas do Notion com contadores por status, gera o texto de uma ideia com IA, aprova, reprova (arquiva no Notion) e copia o texto aprovado.
- **Gerar 2 ideias inéditas**: cria duas pautas já com texto, evitando temas que já existem no banco.
- **Notícias (RSS)**: mostra as notícias recentes da OMS com link para a fonte.
- **Minha ideia**: transforma um rascunho livre (até 500 caracteres) num post estruturado e permite salvá-lo no Notion.
- **Robô seeder** (`npm run seed`): script de linha de comando que gera lotes de posts, valida a estrutura e grava no Notion.
- **Proteção das rotas**: token administrativo no cabeçalho `x-admin-token` (exigido em produção) e limite de requisições por IP em todas as rotas de API.

### Estrutura padrão dos textos

Os prompts exigem cinco blocos: gancho com uma situação comum do trabalhador, explicação simples, lista de ações práticas em tópicos, recomendação de procurar um profissional de saúde e fechamento. O robô seeder rejeita respostas que não tenham exatamente cinco parágrafos ou que não tragam tópicos.

## Demonstração

![Painel de ideias](docs/screenshots/01-painel-ideias.png)

| Notícias da OMS (RSS) | Minha ideia |
|---|---|
| ![Aba de notícias](docs/screenshots/02-noticias.png) | ![Aba Minha ideia](docs/screenshots/03-minha-ideia.png) |

<p align="center"><img src="docs/screenshots/04-mobile.png" alt="Versão para celular" width="300"></p>

> Capturas feitas localmente. As notícias vêm do feed real da OMS. Como o print foi feito sem acesso ao Notion, a lista de ideias usa três pautas de exemplo.

### Diagramas

![Arquitetura da plataforma](evidencias/arquitetura_editorial_saude.png)

![Ciclo de vida editorial e guardrails](evidencias/ciclo_vida_editorial_guardrails.png)

## Arquitetura

```mermaid
flowchart TD
    subgraph Curadoria ["1. Ingestão e curadoria"]
        RSS["Feed RSS da OMS"] --> News["GET /api/news"]
        Manual["Ideia manual"] --> Transform["POST /api/transform"]
        Robot["Robô seeder (scripts/robot.ts)"]
    end

    subgraph IA ["2. Geração com IA"]
        Guard["Persona + regras editoriais"] --> Prompt["Prompt estruturado"]
        Blacklist["Temas já existentes"] --> Prompt
        Prompt --> OpenAI["OpenAI API"]
    end

    subgraph API ["3. Rotas do Next.js"]
        Sec["x-admin-token + rate limit"]
        Sec --> Generate["POST /api/generate"]
        Sec --> Ideas["GET /api/ideas"]
        Sec --> Approve["POST /api/approve"]
        Sec --> Reject["POST /api/reject"]
        Sec --> Seed["POST /api/seed"]
        Generate --> OpenAI
        Transform --> OpenAI
        Seed --> OpenAI
        Robot --> OpenAI
    end

    subgraph CMS ["4. Persistência"]
        Notion[("Banco no Notion")]
        Ideas --> Notion
        Generate --> Notion
        Approve --> Notion
        Reject --> Notion
        Seed --> Notion
        Robot --> Notion
    end

    Painel["Painel (app/page.tsx)"] --> Ideas & Generate & Approve & Reject & News & Transform & Seed
```

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Front-end | Next.js 14 (App Router), React 18, CSS com variáveis customizadas |
| Back-end | Route Handlers do Next.js |
| IA | OpenAI Node SDK (`gpt-4o-mini` e `gpt-4.1-mini`, com Structured Outputs no robô) |
| Persistência | Notion API (`@notionhq/client`) |
| Notícias | `rss-parser` |
| Linguagem | TypeScript |

## Estrutura do projeto

```
├── app/
│   ├── page.tsx           # painel com as abas Ideias, Notícias e Minha ideia
│   ├── components/        # Button, Card, Badge, Input, Toast, Layout
│   └── api/               # approve, generate, ideas, ideas/create, news, reject, seed, transform
├── lib/
│   ├── notion.ts          # consultas e escrita no banco do Notion
│   ├── openai.ts          # geração do texto de uma ideia
│   ├── rss.ts             # leitura dos feeds
│   ├── admin.ts           # verificação do x-admin-token
│   └── rateLimit.ts       # limite de requisições em memória
├── scripts/robot.ts       # robô seeder (CLI)
├── evidencias/            # diagramas e log de execução
└── docs/screenshots/
```

## Modelagem no Notion

O banco do Notion precisa destas propriedades:

| Propriedade | Tipo | Uso |
|---|---|---|
| `Tema` | Title | Tema central do post |
| `Subtema` | Rich text | Recorte da abordagem |
| `Status` | Select | `Ideia`, `Gerado`, `Aprovado`, `Postado` |
| `Tipo` | Select | `Base`, `Atualidade`, `Pilar Basico` |
| `Texto` | Rich text | Texto completo do post |
| `Data Postagem` | Date | Data planejada ou realizada |
| `Tags` | Multi-select | Classificação temática (ex.: Sono, Ergonomia) |

## Como executar

### Pré-requisitos

- Node.js 18.18 ou superior
- Uma integração do Notion com acesso de leitura e escrita ao banco
- Uma chave da API da OpenAI (só para as funções de geração)

### Instalação

```bash
git clone https://github.com/EduardoLazaroo/appsaude.git
cd appsaude
npm install
```

### Variáveis de ambiente

```bash
cp .env.example .env.local
```

| Variável | Descrição |
|---|---|
| `NOTION_API_KEY` | Token da integração do Notion |
| `NOTION_DATABASE_ID` | ID do banco de pautas |
| `OPENAI_API_KEY` | Chave da OpenAI |
| `ADMIN_TOKEN` | Token exigido no cabeçalho `x-admin-token` em produção |

Em desenvolvimento (`npm run dev`), a verificação do token fica desligada para facilitar os testes.

### Rodando

```bash
npm run dev          # http://localhost:3000
npm run seed         # robô seeder (usa OpenAI e Notion)
npm run build && npm start
```

A aba de notícias funciona mesmo sem as chaves, já que só lê o RSS público da OMS.

## API

| Rota | Método | Corpo | Descrição |
|---|---|---|---|
| `/api/ideas` | GET | — | Lista até 50 pautas com status `Ideia`, `Gerado` ou `Aprovado` |
| `/api/ideas/create` | POST | `{ theme, text }` | Cria uma pauta já com texto |
| `/api/generate` | POST | `{ pageId }` | Gera o texto de uma pauta com IA e atualiza o Notion |
| `/api/approve` | POST | `{ pageId }` | Muda o status para `Aprovado` |
| `/api/reject` | POST | `{ pageId }` | Arquiva a página no Notion |
| `/api/transform` | POST | `{ input }` | Transforma um rascunho num post em cinco blocos |
| `/api/news` | GET | — | Notícias recentes do RSS da OMS |
| `/api/seed` | POST | — | Gera duas pautas inéditas (até 3 vezes por hora por IP) |

## Validação

O arquivo [`evidencias/log_execucao_real.txt`](evidencias/log_execucao_real.txt) registra um teste feito em modo de produção: build concluído, leitura do RSS da OMS e respostas `401` nas rotas chamadas sem `x-admin-token`.

## Autor

**Eduardo Lázaro** — [GitHub](https://github.com/EduardoLazaroo) · [LinkedIn](https://www.linkedin.com/in/eduardo-lazaroo/)

## Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE).
