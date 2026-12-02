<p align="center">
  <img src=".github/readme/banner.svg" alt="Easy Finance" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-3.41-02569B?logo=flutter&logoColor=white" alt="Flutter">
  <img src="https://img.shields.io/badge/Dart-3.11-0175C2?logo=dart&logoColor=white" alt="Dart">
  <img src="https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white" alt="Redis">
  <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Gemini-8E75B2?logo=googlegemini&logoColor=white" alt="Gemini">
  <img src="https://img.shields.io/badge/Groq-F55036" alt="Groq">
  <img src="https://img.shields.io/badge/Agno-agente%20de%20IA-111111" alt="Agno">
</p>

<p align="center">
  <a href="Documentacao_Easy_Finance.pdf"><b>📄 Documentação completa (PDF)</b></a> ·
  <a href="#-telas">Telas</a> ·
  <a href="#-arquitetura">Arquitetura</a> ·
  <a href="#-como-rodar">Como rodar</a> ·
  <a href="#-endpoints">Endpoints</a>
</p>

---

## 💡 A ideia

Quem investe pouco costuma acompanhar a carteira espalhado por vários lugares: o home broker para a cotação, sites de notícias, uma planilha com os ativos que quer acompanhar e fóruns para entender o que significam P/L, ROE ou Dividend Yield. E a carteira mistura ações da B3, ações americanas e cripto, cada uma com seu jeito de escrever o ticker e sua moeda.

O **Easy Finance** junta tudo isso num app só:

- você monta uma **watchlist** com ativos de qualquer mercado (`PETR4`, `AAPL`, `BTC`), e o ticker é formatado sozinho (`PETR4 → PETR4.SA`, `BTC → BTC-USD`);
- a tela inicial mostra **cotação, tendência, gráfico e notícias** de cada ativo;
- um **Consultor de Ativos com IA** já conhece a sua watchlist e o seu perfil de investidor, consulta dados reais de mercado, explica os indicadores e até mexe na watchlist quando você pede.

> O conteúdo do consultor é educativo e não é recomendação de compra ou venda.

## ✨ Destaques

| Recurso | O que faz |
|---|---|
| 📈 **Mercado em tempo real** | Cotação, tendência (alta/baixa/estável) e moeda de cada ativo |
| 📊 **Gráficos** | Histórico por ativo com filtro de período que vale para todos (1D, 1S, 1M, 1A, MAX) |
| 📰 **Notícias** | Carrossel com as últimas notícias dos ativos acompanhados |
| 🤖 **Consultor de IA** | Respostas em streaming, com Markdown e tabelas, a partir de dados reais e de uma base de conhecimento em PT-BR (RAG) |
| ✍️ **IA que age** | “Adiciona VALE3 na minha watchlist”: o agente faz a alteração |
| 🔁 **Fallback de modelo** | Usa o Gemini e passa para a Groq automaticamente se ele cair ou estourar a cota |
| 🔐 **Segurança** | JWT com validade de 1 h, senhas com bcrypt e conversas isoladas por usuário |
| 🌗 **Tema e idioma** | Modo escuro OLED ou claro, em PT-BR ou EN-US |

## 📱 Telas

<table>
  <tr>
    <td align="center"><img src=".github/readme/login.png" width="210"><br><sub>Login</sub></td>
    <td align="center"><img src=".github/readme/cadastro.png" width="210"><br><sub>Cadastro com perfil de investidor</sub></td>
    <td align="center"><img src=".github/readme/watchlist.png" width="210"><br><sub>Busca global e watchlist</sub></td>
    <td align="center"><img src=".github/readme/home.png" width="210"><br><sub>Cotações e gráficos</sub></td>
  </tr>
  <tr>
    <td align="center"><img src=".github/readme/chat.png" width="210"><br><sub>Consultor de IA explicando P/L</sub></td>
    <td align="center"><img src=".github/readme/chat-watchlist.png" width="210"><br><sub>IA alterando a watchlist</sub></td>
    <td align="center"><img src=".github/readme/chat-historico.png" width="210"><br><sub>Histórico de conversas</sub></td>
    <td align="center"><img src=".github/readme/tema-claro.png" width="210"><br><sub>Tema claro</sub></td>
  </tr>
</table>

## 🏗 Arquitetura

```mermaid
flowchart TB
    APP["📱 App Flutter<br/>MVVM + Riverpod"] -- "REST + SSE<br/>Bearer JWT" --> API["⚡ API FastAPI<br/>routers → services → infra"]

    subgraph DADOS["Dados"]
        direction LR
        PG[("🐘 PostgreSQL<br/>usuários e watchlist")]
        VEC[("🧠 pgvector<br/>conversas e RAG")]
        RD[("🟥 Redis<br/>cache")]
    end

    subgraph EXT["Serviços externos"]
        direction LR
        YF["📈 Yahoo Finance"]
        GM["✨ Gemini"] -. fallback .-> GQ["⚙️ Groq"]
    end

    API --> DADOS
    API --> YF
    API --> GM
```

- O **app** segue MVVM: Views → ViewModels (Riverpod) → Repositórios → Dio. O token fica no `flutter_secure_storage`.
- A **API** é separada em camadas, com abstrações para o provedor de dados (`IAssetProvider`) e para o cache (`ICacheProvider`). O yfinance é síncrono e roda em thread pool para não travar o event loop.
- O **agente** (Agno) recebe o perfil e a watchlist do usuário. Ele usa ferramentas de mercado e de escrita na watchlist e consulta uma base de 11 documentos em português sobre indicadores e valuation.

## 🛠 Stack

| Camada | Tecnologias |
|---|---|
| **App** | Flutter 3.41 · Dart 3.11 · Riverpod · go_router · Dio · fl_chart · flutter_markdown · freezed · flutter_secure_storage · intl |
| **API** | Python 3.12 · FastAPI · Uvicorn · SQLAlchemy · Pydantic v2 · PyJWT · passlib/bcrypt · yfinance · httpx |
| **IA** | Agno · Google Gemini · Groq · pgvector · embeddings Gemini |
| **Infra** | PostgreSQL 17 · Redis · Docker · Docker Compose · uv |
| **Qualidade** | pytest (108 testes) · flutter_test + mocktail (160 testes) · Playwright (QA visual) |

## 📂 Estrutura do repositório

```
EASY-INVESTIMENT/
├── Documentacao_Easy_Finance.pdf   # requisitos, casos de uso, DER, endpoints e prints
├── App_Easy_Finance/               # app Flutter
│   ├── lib/
│   │   ├── core/                   # rotas, tema, idioma, validadores
│   │   ├── data/                   # Dio, storage, models, repositórios
│   │   ├── domain/                 # contratos dos repositórios
│   │   └── presentation/           # views + viewmodels
│   └── test/
└── API_Financeira/                 # API FastAPI
    ├── api/                        # routers: auth, user, profile, assets, ai
    ├── services/                   # regras de negócio + agente de IA
    ├── infrastructure/             # yfinance, Redis, SQLAlchemy, Agno
    ├── models/                     # ORM + schemas
    ├── knowledge_docs/             # base de conhecimento do agente
    └── tests/
```

## 🚀 Como rodar

### 1. API

Pré-requisitos: Docker e um PostgreSQL com o banco `easy_finace` na porta `5432`.

```bash
cd API_Financeira
cp .env.example .env              # defina SECRET_KEY, GOOGLE_API_KEY e GROQ_API_KEY
docker compose up --build         # API :8000 · Redis :6379 · Postgres/pgvector :5433
uv run python scripts/ingest_knowledge.py   # carrega a base de conhecimento (só uma vez)
```

O Swagger fica em **http://localhost:8000/docs**.

### 2. App

Pré-requisito: Flutter 3.41 ou mais recente.

```bash
cd App_Easy_Finance
flutter pub get
flutter run -d chrome             # ou um emulador Android/iOS
```

### 3. Testes

```bash
cd API_Financeira && uv run pytest        # backend, sem chamar LLM real
cd App_Easy_Finance && flutter test       # app
```

## 🔌 Endpoints

> Fora `/auth/login` e `/user/register`, todas as rotas exigem `Authorization: Bearer <token>`.

| Grupo | Rotas |
|---|---|
| **Auth / User** | `POST /auth/login` · `POST /user/register` · `PUT /user/update/{id}` · `DELETE /user/delete/{id}` |
| **Watchlist** | `GET /profile/watchlist` · `POST /profile/watchlist/add` · `POST /profile/watchlist/remove` |
| **Ativos** | `GET /assets?search=` · `GET /assets/{ticker}` · `/history` · `/financials` · `/dividends` · `/news` |
| **IA** | `POST /ai/chat` · `POST /ai/chat/stream` (SSE) · `GET /ai/sessions` · `GET /ai/sessions/{id}` · `/summary` · `DELETE /ai/sessions/{id}` |

<p align="center">
  <img src=".github/readme/swagger.png" width="70%" alt="Swagger UI">
</p>

## 📄 Documentação

O arquivo [`Documentacao_Easy_Finance.pdf`](Documentacao_Easy_Finance.pdf) traz motivação, requisitos funcionais e não funcionais, diagrama e especificação dos casos de uso, DER, tecnologias, endpoints e o feedback visual da aplicação, com prints dos fluxos corretos e de erro.

## 🔗 Repositórios de desenvolvimento

O histórico completo de commits está nos repositórios originais:

- App Flutter: [fenilonilo/easy_investment](https://github.com/fenilonilo/easy_investment)
- API FastAPI: [fenilonilo/easy_investment_back](https://github.com/fenilonilo/easy_investment_back)

---

<p align="center">
  Feito por <a href="https://github.com/fenilonilo"><b>Felipe Nilo M. de Faria</b></a>
</p>
