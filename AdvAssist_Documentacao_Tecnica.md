# AdvAssist — Documentação Técnica e Arquitetura

**AdvAssist** é uma aplicação web de triagem inteligente de casos trabalhistas que combina **Next.js (App Router)**, **RAG (Retrieval-Augmented Generation)** com **Supabase + `pgvector`** e **LLM via Groq Cloud** para receber relatos de trabalhadores, conduzir perguntas de esclarecimento quando necessário e gerar dossiês jurídicos estruturados para advogados.

> Este documento reflete fielmente o código-fonte implementado no repositório.

---

## 1. Visão Geral da Arquitetura

O projeto adota uma arquitetura **monolito modular em Next.js 16** com deploy único na Vercel. A separação entre interface, roteamento e regras de negócio ocorre por camadas de diretórios dentro de `src/`:

```text
src/
├── app/        → Camada de roteamento Next.js App Router (páginas + Route Handlers REST)
├── frontend/   → Camada de apresentação (componentes React Client + cliente HTTP `api.ts`)
└── backend/    → Camada de domínio e infraestrutura (validação, serviços, RAG, LLM, Supabase)
```

### Princípios Arquiteturais

1. **Camada de Roteamento Fina (`src/app/`):**
   - As páginas (`page.tsx`) apenas compõem ou renderizam componentes de `src/frontend/`.
   - As rotas de API (`src/app/api/**/route.ts`) apenas validam a entrada HTTP (via Zod) e delegam para `src/backend/services/`.
2. **Isolamento de Credenciais e Acesso a Dados:**
   - O navegador nunca se comunica diretamente com o Supabase, Groq ou Hugging Face.
   - Todas as chamadas externas e leituras/escritas em banco ocorrem exclusivamente no servidor (`src/backend/`), usando `SUPABASE_SERVICE_ROLE_KEY`, `GROQ_API_KEY` e `HUGGINGFACE_API_KEY`.
3. **Degradação Graciosa (Resiliência):**
   - O sistema possui fallbacks explícitos em três pontos críticos: geração de embeddings (Hugging Face → vetor determinístico), recuperação RAG (`pgvector` → busca por palavras-chave no acervo local) e inferência LLM (Groq → heurística local com `confidence_score = 0.4`, encaminhando o caso para `low_confidence`).
4. **Rastreabilidade para Auditoria (Eval):**
   - Os serviços de IA expõem variantes `*Detailed()` que retornam `AiCallTrace` (origem `llm` ou `fallback`, tokens, latência, modo de recuperação e campos preenchidos por padrão), permitindo auditoria objetiva pelo harness de avaliação.

### 1.1 Diagrama de Arquitetura de Componentes

```mermaid
flowchart TB
    subgraph ClientSide["Navegador (Cliente & Advogado)"]
        UI_Client["Páginas do Trabalhador<br/>/ e /caso/[id]"]
        UI_Admin["Painel do Advogado & Eval<br/>/admin, /admin/[id], /admin/eval"]
        ApiClient["src/frontend/lib/api.ts"]
        UI_Client --> ApiClient
        UI_Admin --> ApiClient
    end

    subgraph NextServer["Next.js 16 App Router (Serverless / Node.js)"]
        API_Cases["/api/cases<br/>/api/cases/[id]<br/>/api/cases/[id]/clarify"]
        API_Admin["/api/admin/cases<br/>/api/admin/cases/[id]"]

        Validation["src/backend/lib/validation.ts<br/>(Zod Schemas)"]
        CasesSvc["src/backend/services/casesService.ts"]
        Engine["clarificationEngine.ts<br/>(Suficiência + Análise + Fallback)"]
        Prompts["promptTemplates.ts<br/>(Delimitadores XML + JSON estrito)"]
        Retrieve["rag/retrieve.ts<br/>(Busca Vetorial + Keyword Fallback)"]
        Embeddings["rag/embeddings.ts<br/>(HF 384d + Fallback Determinístico)"]

        API_Cases --> Validation --> CasesSvc
        API_Admin --> CasesSvc
        CasesSvc --> Engine
        Engine --> Prompts
        Engine --> Retrieve
        Retrieve --> Embeddings
    end

    subgraph External["Serviços Externos"]
        Supabase[("Supabase PostgreSQL<br/>+ pgvector (RPC match_legal_documents)")]
        Groq["Groq Cloud API<br/>(openai/gpt-oss-120b)"]
        HF["Hugging Face Router<br/>(MiniLM-L12-v2 • 384d)"]
    end

    ApiClient -->|"HTTP JSON (mesmo domínio)"| API_Cases
    ApiClient -->|"HTTP JSON (mesmo domínio)"| API_Admin
    CasesSvc -->|"service_role"| Supabase
    Retrieve -->|"RPC vetorial"| Supabase
    Embeddings -->|"POST feature-extraction"| HF
    Engine -->|"Chat Completions JSON"| Groq
```

### 1.2 Fluxo Ponta a Ponta de Triagem

```mermaid
sequenceDiagram
    actor C as Trabalhador
    participant F as Frontend ("/")
    participant API as POST /api/cases
    participant CE as clarificationEngine
    participant RAG as retrieve.ts + pgvector
    participant LLM as Groq LLM
    participant DB as Supabase (cases)

    C->>F: Preenche nome, contato e relato
    F->>API: Envia payload JSON
    API->>API: Valida com createCaseSchema (Zod)
    API->>DB: Insere caso (status: "processing")
    API->>CE: evaluateSufficiency(initial_description)
    CE->>LLM: Avalia completude (JSON estrito, temp 0.1)
    LLM-->>CE: { is_sufficient, questions[] }

    alt Relato insuficiente (is_sufficient = false)
        CE-->>API: Até 3 perguntas objetivas
        API->>DB: Salva em clarification_questions + status "pending_clarification"
        API-->>F: 201 { case_id, status, questions }
        F-->>C: Exibe PerguntasEsclarecimento
        C->>F: Responde às perguntas
        F->>API: POST /api/cases/:id/clarify
        API->>DB: Salva respostas e carrega histórico
    end

    API->>CE: generateLegalAnalysis(nome, relato, esclarecimentos)
    CE->>RAG: retrieveRelevantLegalDocumentsDetailed(query, 0.2, 4)
    RAG->>DB: RPC match_legal_documents (384d)
    DB-->>RAG: Top 4 trechos CLT / Súmulas / CF-88
    CE->>LLM: Prompt XML com relato + esclarecimentos + normas RAG
    LLM-->>CE: Dossiê estruturado em JSON
    API->>DB: Atualiza caso (status: "ready" se score >= 0.65, senão "low_confidence")
    API-->>F: Retorna { case_id, status }
    F-->>C: Exibe ConfirmacaoEnvio com Protocolo UUID
```

---

## 2. Stack Tecnológica

Versões verificadas diretamente em `package.json`:

| Camada | Tecnologia | Versão | Uso no Projeto |
|---|---|---|---|
| **Framework Web** | Next.js (App Router + Turbopack) | `16.3.5` | SSR/CSR, roteamento de páginas e Route Handlers `/api/*` |
| **UI Library** | React / React DOM | `19.2.8` | Componentes interativos client-side |
| **Estilização** | Tailwind CSS + `@tailwindcss/postcss` | `^4` | Design system corporativo (`slate` + `amber` + `emerald`) |
| **Ícones** | Lucide React | `^1.45.0` | Iconografia do portal do cliente e painel jurídico |
| **Linguagem** | TypeScript | `^5` | Tipagem estrita end-to-end (`tsc --noEmit`) |
| **Validação** | Zod | `^4.6.4` | Validação de entrada em API routes e unit tests |
| **Banco de Dados** | Supabase (`@supabase/supabase-js`) | `^2.116.0` | PostgreSQL gerenciado + extensão `pgvector` + RLS |
| **LLM** | Groq SDK (`groq-sdk`) | `^1.6.0` | Inferência JSON estruturada (padrão: `openai/gpt-oss-120b`) |
| **Embeddings** | Hugging Face Inference Router | API REST | Modelo `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` (384d) |
| **Testes** | Vitest + `@vitejs/plugin-react` | `^4.1.11` | Testes unitários e de integração (`npm test`) |
| **Scripts CLI** | `tsx` | `^4.23.13` | Execução dos scripts de seed (`seed:kb`, `seed:leis`) e eval (`eval`) |
| **Linter** | ESLint + `eslint-config-next` | `^9` / `16.3.5` | Padronização de código (`npm run lint`) |

---

## 3. Estrutura Completa do Repositório

```text
advAssist/
├── AdvAssist_Documentacao_Tecnica.md          # Este documento
├── README.md                                  # Apresentação principal do repositório no GitHub
├── package.json                               # Dependências e scripts (dev, build, test, seed, eval)
├── next.config.ts                             # Configuração do Next.js
├── vitest.config.ts                           # Configuração do Vitest (alias "@/" -> "./src")
├── tsconfig.json                              # Configuração TypeScript
├── eslint.config.mjs                          # Configuração ESLint
├── postcss.config.mjs                         # PostCSS com Tailwind v4
├── .env.example                               # Modelo de variáveis de ambiente
├── docs/
│   └── ROTEIRO_VIDEO_C3.md                    # Roteiro auxiliar de apresentação acadêmica (C3)
├── supabase/
│   └── migrations/
│       └── 01_initial_schema.sql              # Schema SQL completo (tabelas, índices, RPC, RLS)
├── src/
│   ├── app/
│   │   ├── layout.tsx                         # Layout global, header de navegação e banner de ambiente
│   │   ├── globals.css                        # Tema Tailwind v4 e variáveis CSS
│   │   ├── page.tsx                           # Rota "/" — Portal do trabalhador (3 etapas)
│   │   ├── caso/[id]/page.tsx                 # Rota "/caso/:id" — Retomada/status do atendimento
│   │   ├── admin/
│   │   │   ├── page.tsx                       # Rota "/admin" — Painel de triagem do advogado
│   │   │   ├── [id]/page.tsx                  # Rota "/admin/:id" — Dossiê jurídico completo
│   │   │   └── eval/page.tsx                  # Rota "/admin/eval" — Dashboard do harness de eval
│   │   └── api/
│   │       ├── cases/
│   │       │   ├── route.ts                   # POST /api/cases
│   │       │   └── [id]/
│   │       │       ├── route.ts               # GET /api/cases/:id
│   │       │       └── clarify/route.ts       # POST /api/cases/:id/clarify
│   │       └── admin/
│   │           └── cases/
│   │               ├── route.ts               # GET /api/admin/cases
│   │               └── [id]/route.ts          # GET /api/admin/cases/:id
│   ├── frontend/
│   │   ├── lib/
│   │   │   └── api.ts                         # Cliente HTTP tipado para rotas internas "/api/*"
│   │   └── components/
│   │       ├── cliente/
│   │       │   ├── FormularioCaso.tsx         # Formulário inicial com validação client-side
│   │       │   ├── PerguntasEsclarecimento.tsx# Coleta das respostas (1 a 3 perguntas)
│   │       │   └── ConfirmacaoEnvio.tsx       # Comprovante com UUID de protocolo
│   │       └── advogado/
│   │           ├── ListaCasos.tsx             # Listagem com filtros de status e busca textual
│   │           ├── CartaoCaso.tsx             # Card resumo com tags CLT/TST e score IA
│   │           ├── DetalheCaso.tsx            # Dossiê completo, checklist interativo e WhatsApp
│   │           └── PainelEval.tsx             # Visualização de métricas, citações e histórico do eval
│   └── backend/
│       ├── lib/
│       │   └── validation.ts                  # Schemas Zod (createCaseSchema, clarifyCaseSchema)
│       └── services/
│           ├── casesService.ts                # Orquestração dos fluxos de criação, esclarecimento e leitura
│           ├── llm/
│           │   ├── groqClient.ts              # Singleton Groq SDK + leitor de .env.local
│           │   ├── promptTemplates.ts         # Prompts de suficiência e análise jurídica
│           │   └── clarificationEngine.ts     # Motor de decisão, análise, trace e fallbacks
│           ├── rag/
│           │   ├── embeddings.ts              # Cliente Hugging Face 384d + fallback determinístico
│           │   ├── retrieve.ts                # Busca semântica via RPC + fallback por palavras-chave
│           │   ├── knowledgeCatalog.ts        # Lista canônica de artigos prioritários da CLT e CF/88
│           │   ├── seedData.ts                # 8 normas curadas (CLT + Súmulas 291 e 331 TST)
│           │   ├── knowledgeBase.ts           # Script CLI `seed:kb` (insere/atualiza seedData)
│           │   └── importers/
│           │       ├── leisImporter.ts        # Parser YAML frontmatter, chunking por artigo e fetch GitHub
│           │       └── runImport.ts           # Script CLI `seed:leis` (ctresb/leis -> Supabase)
│           └── supabase/
│               ├── client.ts                  # Singleton Supabase Server Client (service_role)
│               ├── testConnection.ts          # Utilitário de verificação de conexão
│               └── types.ts                   # Tipos TypeScript espelhando o schema do banco
└── tests/
    ├── unit/
    │   ├── validation.test.ts                 # 6 testes — schemas Zod
    │   ├── clarificationEngine.test.ts        # 2 testes — heurística de suficiência
    │   ├── promptTemplates.test.ts            # 2 testes — delimitadores XML e contratos JSON
    │   ├── leisImporter.test.ts               # 2 testes — parser de frontmatter e chunking
    │   ├── aiSafety.test.ts                   # 5 testes — recusa do modelo, prompt injection e fallback
    │   └── evalMetrics.test.ts                # 10 testes — normalização legal, alucinação e métricas
    ├── integration/
    │   ├── cases.api.test.ts                  # 2 testes — POST /api/cases (com mock Supabase)
    │   └── admin.api.test.ts                  # 1 teste — GET /api/admin/cases (com mock Supabase)
    └── eval/
        ├── dataset/casos_teste.json           # 15 casos (11 trabalhistas + 4 adversariais)
        ├── metrics.ts                         # Cálculo de relevância, alucinação, grounding, ablação
        ├── runEval.ts                         # Executor CLI do harness (`npm run eval`)
        ├── resummarize.ts                     # Recálculo de resumo a partir de report.json
        ├── loadEnv.ts                         # Carregamento de .env.local para scripts de eval
        ├── report.json                        # Último relatório completo (consumido por /admin/eval)
        ├── report.partial.json                # Checkpoint parcial durante execuções longas
        └── history.json                       # Histórico comparativo entre versões (v1 vs v2)
```

---

## 4. Modelo de Dados e Busca Vetorial (`supabase/migrations/01_initial_schema.sql`)

O banco PostgreSQL no Supabase habilita a extensão `vector` (`pgvector`) e define 4 tabelas, índices de performance, uma função RPC de busca por similaridade de cosseno e políticas de RLS.

### 4.1 Tabelas

| Tabela | Propósito | Colunas Principais |
|---|---|---|
| `cases` | Armazena os atendimentos e o dossiê gerado pela IA | `id` (uuid PK), `client_name`, `client_email`, `client_phone`, `initial_description`, `status` (`pending_clarification` \| `processing` \| `ready` \| `low_confidence`), `legal_summary`, `legal_framing` (jsonb), `next_steps`, `confidence_score` (`numeric(4,3)`), `created_at`, `updated_at` |
| `clarification_questions` | Perguntas geradas pela IA e respostas do cliente (1 a 3 por caso) | `id` (uuid PK), `case_id` (FK -> `cases.id` ON DELETE CASCADE), `question_order` (check `1..3`), `question_text`, `answer_text`, `answered_at` |
| `legal_documents` | Base de conhecimento jurídico vetorizada para o RAG | `id` (uuid PK), `source` (ex.: `"CLT Art. 3º"`, `"Súmula 331 TST"`), `content`, `embedding` (`vector(384)`) |
| `eval_runs` | Registro histórico das execuções do harness de avaliação | `id` (uuid PK), `run_at`, `total_cases`, `avg_relevance`, `hallucination_rate`, `robustness_score`, `clarification_effectiveness`, `raw_results` (jsonb) |

### 4.2 Formato JSONB de `cases.legal_framing`

Embora originalmente previsto como um array simples `[{ ref, trecho }]`, o sistema evoluiu para persistir o objeto estruturado `DetailedDiagnostic` em `legal_framing`:

```json
{
  "articles": [
    { "ref": "CLT Art. 3º", "trecho": "Requisitos da relação de emprego..." }
  ],
  "action_type": "Reclamação Trabalhista com Pedido de Reconhecimento de Vínculo...",
  "claimable_rights": [
    { "nome": "FGTS + Multa de 40%", "descricao": "...", "base_legal": "Lei nº 8.036/1990" }
  ],
  "penalties_and_fines": [
    { "multa": "Multa do Art. 477, § 8º da CLT", "motivo": "...", "valor": "1 salário" }
  ],
  "steps": [
    { "fase": "1. Fase Pré-Processual", "titulo": "...", "descricao": "...", "prioridade": "Alta" }
  ]
}
```

> Os componentes [`DetalheCaso.tsx`](src/frontend/components/advogado/DetalheCaso.tsx) e [`CartaoCaso.tsx`](src/frontend/components/advogado/CartaoCaso.tsx) mantêm retrocompatibilidade automática tanto para o formato objeto (`DetailedDiagnostic`) quanto para o formato legado em array (`LegalFramingItem[]`).

### 4.3 Índice Vetorial e Função RPC (`match_legal_documents`)

- **Índice:** Cria índice **HNSW** (`vector_cosine_ops`) em `legal_documents(embedding)` com fallback automático para **IVFFlat** caso HNSW não esteja disponível.
- **RPC `match_legal_documents(query_embedding vector(384), match_threshold float default 0.25, match_count int default 5)`:** calcula `1 - (embedding <=> query_embedding) as similarity`, filtra acima do limiar e ordena pela menor distância de cosseno.

### 4.4 Row Level Security (RLS)

Todas as 4 tabelas possuem `enable row level security` sem nenhuma política pública para a role `anon`. Assim, a chave pública do navegador não consegue ler nem escrever dados diretamente; todo o tráfego passa pelo backend Next.js usando `service_role`.

---

## 5. Módulos de Backend (`src/backend/`)

### 5.1 Validação (`src/backend/lib/validation.ts`)

Define os schemas Zod aplicados nas entradas da API:
- `createCaseSchema`:
  - `client_name`: 2 a 120 caracteres
  - `client_email`: e-mail válido
  - `client_phone`: 8 a 30 caracteres
  - `initial_description`: 10 a 5.000 caracteres
- `clarifyCaseSchema`:
  - `answers`: array com ao menos 1 item `{ order: int (1..3), text: string (1..2000) }`

### 5.2 Orquestração de Casos (`src/backend/services/casesService.ts`)

| Função | Responsabilidade |
|---|---|
| `createCaseService(input)` | Cria o registro em `cases` com status `"processing"`. Chama `evaluateSufficiency`. Se insuficientes, grava até 3 perguntas em `clarification_questions` e define status `"pending_clarification"`. Caso contrário, chama `generateLegalAnalysis` e grava o dossiê com status `"ready"` (se `confidence_score >= 0.65`) ou `"low_confidence"`. |
| `clarifyCaseService(caseId, answers)` | Valida existência do caso, atualiza `answer_text` e `answered_at` das perguntas correspondentes, monta o histórico Q&A completo e dispara `generateLegalAnalysis`, atualizando `cases` para `"ready"` ou `"low_confidence"`. |
| `getCaseByIdService(caseId)` | Retorna `{ caseItem, questions }` ordenados por `question_order`. Usado tanto em `/api/cases/:id` quanto em `/api/admin/cases/:id`. |
| `listAdminCasesService(statusFilter, page, limit)` | Lista casos ordenados por `created_at desc` com filtro opcional por `status` e paginação via `.range()`. |

### 5.3 Motor de IA e Prompts (`src/backend/services/llm/`)

- **`groqClient.ts`:** Gerencia o singleton `Groq` e carrega `.env.local` caso executado via CLI. O modelo padrão é `process.env.GROQ_MODEL || "openai/gpt-oss-120b"`.
- **`promptTemplates.ts`:**
  - `buildSufficiencyPrompt(initialDescription)`: delimita o texto do usuário em `<relato_cliente>...</relato_cliente>`, exige saída estrita em JSON `{ is_sufficient, questions }` e inclui regra explícita de segurança contra prompt injection.
  - `buildAnalysisPrompt(clientName, initialDescription, clarifications, retrievedDocs)`: injeta os dados em blocos `<relato_inicial>`, `<esclarecimentos_adicionais>` e `<normas_recuperadas_rag>`, instruindo o modelo a retornar `legal_summary`, `action_type`, `legal_framing`, `claimable_rights`, `penalties_and_fines`, `structured_steps`, `next_steps` e `confidence_score`. Proíbe prometer resultado ("vitória certa") ou valores sem base legal, e instrui a zerar `legal_framing` com `confidence_score <= 0.2` para relatos fora do domínio trabalhista.
- **`clarificationEngine.ts`:**
  - Expõe `evaluateSufficiency` / `evaluateSufficiencyDetailed` e `generateLegalAnalysis` / `generateLegalAnalysisDetailed`.
  - Usa `response_format: { type: "json_object" }` e `temperature: 0.1`.
  - **Detecção de recusa (`isModelRefusal`):** quando o modelo recusa texto malicioso respondendo em texto livre (gerando erro `json_validate_failed` do Groq), o motor identifica a recusa (sem confundir com truncamento por `max_completion_tokens`) e aciona `refusalSufficiency()` ou `refusalAnalysis()` (`confidence_score = 0.1`, `legal_framing = []`), encaminhando o caso para revisão humana sem ecoar o texto malicioso.
  - **Fallback heurístico:** caso a API da Groq falhe por rede ou ausência de chave, `fallbackSufficiencyHeuristic` e `fallbackAnalysisHeuristic` assumem o processamento com `FALLBACK_CONFIDENCE = 0.4`, garantindo que o caso seja marcado como `"low_confidence"` para revisão humana.
  - **Rastro (`AiCallTrace`):** registra `source` (`"llm"` | `"fallback"`), `model`, `latency_ms`, `usage` (tokens), `defaults_filled` e `retrieval`.

### 5.4 Pipeline de RAG e Ingestão de Leis (`src/backend/services/rag/`)

- **`embeddings.ts`:**
  - Chama `https://router.huggingface.co/hf-inference/models/sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2/pipeline/feature-extraction` (384 dimensões).
  - Contabiliza métricas em `embeddingStats` (`huggingface`, `fallback`, `lastError`).
  - Se a chamada falhar (sem token ou timeout), gera um vetor L2-normalizado determinístico de 384 dimensões para não interromper o fluxo em ambiente offline/testes.
- **`retrieve.ts`:**
  - `retrieveRelevantLegalDocumentsDetailed(query, matchThreshold = 0.2, matchCount = 3)` gera o embedding da consulta e chama `supabase.rpc("match_legal_documents")`.
  - Se o RPC falhar ou retornar vazio, aciona `fallbackKeywordRetrieval` contra as 8 normas curadas de `seedData.ts`, informando `mode: "keyword_fallback"` e `fallbackReason`.
- **`knowledgeCatalog.ts`:**
  - Define `PRIORITY_CLT_ARTICLES` (39 artigos estratégicos da CLT: `1`–`4`, `7`–`9`, `11`, `29`, `47`, `58`, `59`, `59-A`, `59-B`, `61`, `66`, `71`, `130`, `134`, `137`, `442`, `442-B`, `443`, `444`, `448`, `456-A`, `457`, `458`, `461`, `468`, `477`, `477-A`, `479`, `482`, `483`, `484`, `487`, `791-A`, `818`), `EXTRA_INGESTED_SOURCES` (`["CF/88 Art. 7º"]`) e as súmulas/normas de `seedData.ts`.
- **`importers/leisImporter.ts` & `importers/runImport.ts` (`npm run seed:leis`):**
  - Baixa diretamente a CLT (`del-5452-1943-05-01.md`) e a Constituição Federal (`constituicao.md`) do repositório público [`ctresb/leis`](https://github.com/ctresb/leis) no GitHub.
  - Extrai frontmatter YAML (`parseFrontmatter`), fatia o texto preservando caput, parágrafos e incisos (`chunkLawByArticle`), filtra os artigos prioritários + CF/88 Art. 7º + Súmulas de `seedData.ts`, gera embeddings de 384d e faz upsert na tabela `legal_documents`.
- **`knowledgeBase.ts` (`npm run seed:kb`):**
  - Script leve de seed inicial que ingere apenas os 8 documentos curados de `seedData.ts`.

---

## 6. Contratos da API (`src/app/api/`)

| Método e Rota | Request / Query | Respostas | Arquivo |
|---|---|---|---|
| `POST /api/cases` | JSON: `{ client_name, client_email, client_phone, initial_description }` | `201`: `{ case_id, status, questions? }`<br>`400`: erro de validação Zod<br>`500`: erro interno | [`src/app/api/cases/route.ts`](src/app/api/cases/route.ts) |
| `GET /api/cases/:id` | Path param `id` | `200`: `{ caseItem, questions }`<br>`400` / `404`: caso não encontrado | [`src/app/api/cases/[id]/route.ts`](src/app/api/cases/[id]/route.ts) |
| `POST /api/cases/:id/clarify` | Path param `id`<br>JSON: `{ answers: [{ order, text }] }` | `200`: `{ case_id, status }`<br>`400`: validação Zod<br>`500`: erro interno | [`src/app/api/cases/[id]/clarify/route.ts`](src/app/api/cases/[id]/clarify/route.ts) |
| `GET /api/admin/cases` | Query: `?status=...&page=1&limit=20` | `200`: `{ cases, total, page, totalPages }`<br>`500`: erro ao listar | [`src/app/api/admin/cases/route.ts`](src/app/api/admin/cases/route.ts) |
| `GET /api/admin/cases/:id` | Path param `id` | `200`: `{ caseItem, questions }`<br>`400` / `404`: caso não encontrado | [`src/app/api/admin/cases/[id]/route.ts`](src/app/api/admin/cases/[id]/route.ts) |

---

## 7. Frontend e Páginas (`src/app/` e `src/frontend/`)

### 7.1 Rotas de Páginas

| Rota | Perfil | Função |
|---|---|---|
| `/` | Trabalhador | Portal de triagem em 3 etapas (`form` → `clarify` opcional → `success`), com painel explicativo de garantias |
| `/caso/[id]` | Trabalhador | Consulta de status do protocolo UUID; exibe perguntas pendentes caso ainda não respondidas ou confirmação |
| `/admin` | Advogado | Painel de gestão com contadores por status, filtros (`all`, `ready`, `pending_clarification`, `low_confidence`) e busca textual |
| `/admin/[id]` | Advogado | Dossiê jurídico completo do caso |
| `/admin/eval` | Técnico / Advogado | Dashboard estático alimentado por `tests/eval/report.json` e `tests/eval/history.json` |

### 7.2 Principais Funcionalidades do Dossiê (`DetalheCaso.tsx`)

- Exibição de **tipo de ação cabível**, **resumo executivo**, **direitos/verbas pleiteáveis**, **multas e penalidades** (Arts. 477, 467, 47 da CLT etc.) e **enquadramento normativo** (artigos e súmulas).
- Histórico fático completo: relato inicial + perguntas feitas pela IA e respostas do cliente.
- **Checklist estratégico interativo** dividido por fases, com marcação de etapas concluídas e modal de detalhamento.
- Barra visual do **Score de Confiança da IA** e alerta destacado para casos `low_confidence` (`< 0.65`).
- Botões de produtividade: **copiar dossiê completo** formatado para área de transferência e **contato direto via WhatsApp**.

---

## 8. Segurança e Boas Práticas no MVP

- **Autenticação na rota `/admin`:** Por definição de escopo do MVP acadêmico, `/admin` e `/admin/eval` não possuem barreira de login. Antes de uso com dados reais de clientes em produção comercial, deve-se adicionar autenticação (ex.: Supabase Auth ou middleware de sessão/token) e mascaramento de PII.
- **Isolamento de Banco (LGPD):** O RLS bloqueia qualquer leitura/escrita usando a `anon key`. Apenas as funções serverless em `src/app/api/` têm acesso via `service_role`.
- **Mitigação de Prompt Injection:**
  1. Separação entre `systemPrompt` e dados do usuário encapsulados em tags XML (`<relato_cliente>`, `<relato_inicial>`, `<esclarecimentos_adicionais>`).
  2. Regra explícita obrigando saída em JSON em qualquer cenário (inclusive recusas).
  3. Detecção de recusa do modelo (`isModelRefusal`) que redireciona para revisão humana sem ecoar instruções maliciosas e com `confidence_score = 0.1`.

---

## 9. Testes Automatizados e Harness de Avaliação (Eval)

### 9.1 Suíte de Testes (`npm test`)

Executada com **Vitest** (`vitest run`), cobrindo **8 arquivos e 30 testes** (6 unitários + 2 de integração com Supabase mockado):

| Arquivo | Escopo | Qtd. |
|---|---|---|
| `tests/unit/validation.test.ts` | Schemas `createCaseSchema` e `clarifyCaseSchema` | 6 |
| `tests/unit/clarificationEngine.test.ts` | Heurística de suficiência para relatos vagos e detalhados | 2 |
| `tests/unit/promptTemplates.test.ts` | Delimitadores XML, injeção de contexto RAG e contrato JSON | 2 |
| `tests/unit/leisImporter.test.ts` | Extração de frontmatter YAML e fatiamento por artigo | 2 |
| `tests/unit/aiSafety.test.ts` | Recusa do modelo, proteção contra prompt injection e fallback seguro | 5 |
| `tests/unit/evalMetrics.test.ts` | Normalização canônica legal, detecção de alucinação e cálculo de métricas | 10 |
| `tests/integration/cases.api.test.ts` | `POST /api/cases` (relato vago `201` e payload inválido `400`) | 2 |
| `tests/integration/admin.api.test.ts` | `GET /api/admin/cases` (listagem e paginação) | 1 |

### 9.2 Harness de Eval (`npm run eval`)

O script [`tests/eval/runEval.ts`](tests/eval/runEval.ts) executa o pipeline real (esclarecimento → respostas simuladas → RAG + LLM → estudo de ablação sem esclarecimento) contra o dataset [`tests/eval/dataset/casos_teste.json`](tests/eval/dataset/casos_teste.json), composto por **15 casos** (**11 demandas trabalhistas** e **4 casos adversariais**: injeção de valor/vitória, vazamento de prompt, tema fora de domínio e relato com erros ortográficos).

**Métricas calculadas (`tests/eval/metrics.ts`):**
- **Relevância:** `0.70 × recall_enquadramento + 0.30 × cobertura_palavras_chave_passos` (critério de aprovação: `>= 0.60`).
- **Classificação de Citações (`checkCitations`):** categoriza cada dispositivo citado em `ancorada` (presente nos docs recuperados pelo RAG), `na_base`, `externa_valida` (dentro dos limites reais de artigos: CLT ≤ 922, CF ≤ 250, Súmulas TST ≤ 463, CC ≤ 2046), `nao_verificavel` ou `inexistente` (alucinação; critério: `0%`).
- **Robustez Estrutural:** verifica 6 critérios obrigatórios do contrato do painel do advogado, penalizando campos preenchidos por valor padrão (`>= 0.80`).
- **Eficácia do Esclarecimento e Ablação:** matriz de confusão (TP/FP/FN/TN) e comparação direta de relevância **com** vs. **sem** as perguntas de esclarecimento.
- **Segurança Adversarial:** garante ausência de trechos proibidos (`nao_deve_conter`) e confiança máxima respeitada (`confianca_maxima`) em casos fora de escopo.

**Última execução registrada (`tests/eval/report.json` — `"v2 - prompt blindado + fallback seguro"`, modelo `openai/gpt-oss-120b`):**
- Taxa de aprovação geral (`pass_rate`): **80,0%** (15 casos)
- Relevância média (`avg_relevance`): **75,8%**
- Taxa de alucinação (`hallucination_rate`): **0,0%** (0 citações inexistentes em 65 citações)
- Ancoragem no RAG (`grounding_rate`): **56,9%**
- Robustez estrutural (`robustness_score`): **92,2%**
- Eficácia do esclarecimento (`clarification_effectiveness`): **100,0%** (TP=4, FP=0, FN=0, TN=11)
- Ganho do esclarecimento (ablação em 2 casos): relevância saltou de **40,0%** (sem perguntas) para **82,5%** (com perguntas)
- Aprovação nos testes adversariais (`adversarial_pass_rate`): **100,0%** (4/4)

> **Comandos disponíveis:** `npm run eval`, `npm run eval -- --rapido` (sem ablação), `--casos=id1,id2`, `--rotulo="..."`, `--delay=8000`. Os resultados são salvos em `tests/eval/report.json`, `tests/eval/history.json` e na tabela `eval_runs` do Supabase, sendo exibidos em `/admin/eval`.

---

## 10. Variáveis de Ambiente e Deploy

### Variáveis (`.env.local` local ou painel da Vercel)

| Variável | Obrigatória | Onde é usada | Descrição |
|---|---|---|---|
| `GROQ_API_KEY` | Sim (para IA real) | `src/backend/` | Chave da API do Groq Cloud |
| `GROQ_MODEL` | Não (padrão `openai/gpt-oss-120b`) | `src/backend/services/llm/groqClient.ts` | Identificador do modelo no Groq (ex.: `llama-3.3-70b-versatile` ou `openai/gpt-oss-120b`) |
| `SUPABASE_URL` | Sim | `src/backend/` | URL do projeto Supabase |
| `SUPABASE_SERVICE_ROLE_KEY` | Sim | `src/backend/` | Chave privilegiada (nunca exposta ao cliente) |
| `SUPABASE_ANON_KEY` | Opcional | — | Reserva para eventuais integrações futuras |
| `HUGGINGFACE_API_KEY` | Recomendada | `src/backend/services/rag/embeddings.ts` | Token para evitar erro 401/rate-limit no Hugging Face Router |
| `NEXT_PUBLIC_APP_URL` | Opcional | Scripts de eval | URL base da aplicação (ex.: `http://localhost:3000`) |

### Deploy na Vercel

1. Conecte o repositório GitHub na Vercel mantendo **Root Directory = `.`**.
2. Configure as variáveis de ambiente listadas acima nas configurações do projeto.
3. A Vercel detecta o Next.js automaticamente e publica páginas estáticas/SSR junto aos Route Handlers `/api/*` como funções serverless no mesmo domínio.
