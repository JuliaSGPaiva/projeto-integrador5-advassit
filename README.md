<div align="center">

# ⚖️ AdvAssist

### Triagem Inteligente de Casos Trabalhistas com IA e RAG

[![Next.js](https://img.shields.io/badge/Next.js-16.3-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Supabase](https://img.shields.io/badge/Supabase-pgvector-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)
[![Groq](https://img.shields.io/badge/Groq_LLM-RAG-F55036?style=for-the-badge)](https://groq.com/)
[![Vitest](https://img.shields.io/badge/Vitest-30_Testes-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)](https://vitest.dev/)

**Plataforma web que automatiza a recepção e triagem fática de demandas trabalhistas, cruzando relatos em linguagem natural com a CLT, CF/88 e Súmulas do TST via RAG para entregar dossiês prontos ao advogado.**

[Funcionalidades](#-funcionalidades) •
[Arquitetura](#%EF%B8%8F-arquitetura-do-sistema) •
[Como Executar](#-como-executar-o-projeto) •
[Testes e Eval](#-testes-e-avaliação-da-ia-eval) •
[Documentação Técnica](AdvAssist_Documentacao_Tecnica.md)

</div>

---

> ⚠️ **Aviso de Escopo:** O AdvAssist é uma ferramenta de apoio à triagem fática preliminar. **Não substitui o aconselhamento jurídico** nem gera decisões definitivas — a análise estratégica e o parecer final cabem sempre a um(a) advogado(a) habilitado(a) na OAB.

---

## 💡 Sobre o Projeto

Advogados trabalhistas em escritórios de pequeno porte, Defensorias Públicas e Núcleos de Prática Jurídica (NPJ) lidam diariamente com alto volume de atendimentos repetitivos (rescisão, horas extras, pejotização, assédio moral) e trabalhadores que muitas vezes não sabem descrever tecnicamente seus direitos.

O **AdvAssist** atua nessa etapa de gargalo:
1. **Recebe o relato livre do trabalhador** e identifica automaticamente se faltam fatos essenciais;
2. **Faz até 3 perguntas objetivas de esclarecimento** quando o relato inicial é vago;
3. **Recupera artigos da CLT, Constituição Federal (Art. 7º) e Súmulas do TST** por busca semântica vetorial (`pgvector`);
4. **Entrega ao advogado um dossiê completo** com ação cabível, enquadramento legal, verbas pleiteáveis, multas aplicáveis, checklist por fases e score de confiança.

---

## ✨ Funcionalidades

### 👤 Portal do Trabalhador (`/` e `/caso/[id]`)
- Formulário guiado para relato livre da demanda trabalhista e dados de contato.
- **Motor de Esclarecimento Ativo:** gera de 1 a 3 perguntas personalizadas caso o relato esteja incompleto (ex.: vínculo PJ vs. CLT).
- Emissão de **comprovante com protocolo UUID** e retomada do atendimento via `/caso/[id]`.

### ⚖️ Painel do Advogado (`/admin` e `/admin/[id]`)
- Listagem de casos com **filtros por status** (`ready`, `pending_clarification`, `low_confidence`) e busca textual.
- **Dossiê Jurídico Estruturado:** resumo cronológico, tipo de ação cabível, artigos/súmulas citados, direitos reclamáveis, multas aplicáveis (Arts. 477, 467 e 47 da CLT) e histórico completo de perguntas e respostas.
- **Checklist Estratégico Interativo:** plano de ação em 3 fases (Pré-Processual, Cálculos/Notificação e Protocolo) com acompanhamento de progresso e modal de detalhes.
- **Produtividade:** cópia formatada do dossiê em 1 clique e contato direto via WhatsApp.

### 🧪 Painel de Avaliação da IA (`/admin/eval`)
- Dashboard visual com os resultados do harness de avaliação (`npm run eval`), exibindo relevância, taxa de alucinação, ancoragem no RAG, resistência a *prompt injection* e evolução entre versões (`history.json`).

---

## 🏗️ Arquitetura do Sistema

O projeto é um **monolito modular em Next.js 16 (App Router)** com deploy único na Vercel, separando claramente roteamento (`src/app/`), interface (`src/frontend/`) e regras de negócio/IA (`src/backend/`).

```mermaid
flowchart LR
    U[Trabalhador / Advogado] --> UI[Next.js Frontend<br/>/, /caso/:id, /admin, /admin/eval]
    UI -->|"/api/*"| API[Next.js Route Handlers<br/>Validação Zod]
    API --> SVC[casesService &<br/>clarificationEngine]
    SVC -->|Embeddings 384d| HF[Hugging Face Router<br/>+ Fallback Determinístico]
    SVC -->|Busca Vetorial| DB[(Supabase PostgreSQL<br/>+ pgvector)]
    SVC -->|Inferência JSON| LLM[Groq Cloud<br/>openai/gpt-oss-120b]
```

### Stack Tecnológica

| Camada | Tecnologia | Detalhes |
|---|---|---|
| **Frontend** | Next.js `16.3.5`, React `19.2`, Tailwind CSS `v4` | App Router, TypeScript `^5`, Lucide Icons |
| **Backend / API** | Next.js Route Handlers, Zod `^4.6` | Endpoints REST internos com isolamento total de chaves |
| **Banco & Vetores** | Supabase (PostgreSQL) + `pgvector` | Índice HNSW/IVFFlat, RPC `match_legal_documents` e RLS restrito |
| **LLM** | Groq SDK (`^1.6.0`) | Modelo padrão `openai/gpt-oss-120b` com `response_format: json_object` |
| **Embeddings** | Hugging Face Inference Router | `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` (384d) |
| **Testes & Eval** | Vitest `^4.1`, Harness próprio (`tsx`) | 30 testes automatizados + avaliação de 15 casos (11 padrão + 4 adversariais) |
| **Deploy** | Vercel | Build único serverless |

### Estrutura de Pastas

```text
advAssist/
├── src/
│   ├── app/                  # Páginas Next.js e endpoints /api/*
│   ├── frontend/             # Componentes React (cliente/ e advogado/) e cliente HTTP
│   └── backend/              # Validação Zod, casesService, motor LLM, RAG e Supabase
├── supabase/migrations/      # Schema SQL (tabelas, RPC vetorial e políticas RLS)
├── tests/
│   ├── unit/                 # Testes unitários (validação, segurança, métricas, parser)
│   ├── integration/          # Testes das rotas /api/cases e /api/admin/cases
│   └── eval/                 # Dataset, métricas, script runEval.ts e relatórios
├── AdvAssist_Documentacao_Tecnica.md
└── package.json
```

---

## ⚡ Como Executar o Projeto

### Pré-requisitos
- **Node.js 18+** e **npm**
- Projeto no **[Supabase](https://supabase.com)** com a extensão `pgvector` habilitada
- Chave de API da **[Groq Cloud](https://console.groq.com)**
- *(Recomendado)* Token gratuito do **[Hugging Face](https://huggingface.co/settings/tokens)** para embeddings sem limitação de taxa

### Passo a passo

1. **Clonar o repositório e instalar dependências:**
   ```bash
   git clone https://github.com/JuliaSGPaiva/projeto-integrador5-advassit.git
   cd projeto-integrador5-advassit
   npm install
   ```

2. **Criar as tabelas no Supabase:**
   Execute o script SQL de [`supabase/migrations/01_initial_schema.sql`](supabase/migrations/01_initial_schema.sql) no **SQL Editor** do seu projeto Supabase.

3. **Configurar variáveis de ambiente:**
   Copie o modelo e preencha suas credenciais em `.env.local`:
   ```env
   GROQ_API_KEY=gsk_sua_chave_groq
   GROQ_MODEL=openai/gpt-oss-120b
   SUPABASE_URL=https://seu-projeto.supabase.co
   SUPABASE_SERVICE_ROLE_KEY=sua_service_role_key
   HUGGINGFACE_API_KEY=hf_sua_chave_opcional
   ```

4. **Popular a base jurídica (RAG):**
   ```bash
   # Opção rápida: 8 normas curadas (CLT + Súmulas 291 e 331 TST)
   npm run seed:kb

   # Opção completa: importa artigos prioritários da CLT e Art. 7º da CF/88 via ctresb/leis
   npm run seed:leis
   ```

5. **Iniciar o servidor de desenvolvimento:**
   ```bash
   npm run dev
   ```
   Acesse [http://localhost:3000](http://localhost:3000) (cliente), `/admin` (advogado) e `/admin/eval` (métricas da IA).

---

## 🧪 Testes e Avaliação da IA (Eval)

### Testes Automatizados (`npm test`)
```bash
npm test
```
Cobre **8 suítes (30 testes)** com Vitest: validação de payloads, heurísticas do motor de esclarecimento, delimitadores de prompt, parser de legislação, segurança contra *prompt injection* (`aiSafety.test.ts`), métricas de eval (`evalMetrics.test.ts`) e rotas da API com Supabase mockado.

### Harness de Eval da IA (`npm run eval`)
```bash
npm run eval              # Executa 15 casos (11 trabalhistas + 4 adversariais) + estudo de ablação
npm run eval -- --rapido  # Executa sem ablação (menos chamadas à API)
```

Os resultados são salvos em [`tests/eval/report.json`](tests/eval/report.json) e exibidos visualmente em `/admin/eval`:

| Métrica (`v2 - prompt blindado`) | Resultado Medido |
|---|---|
| Taxa de Aprovação Geral | **80,0%** (15 casos) |
| Relevância Média | **75,8%** |
| Taxa de Alucinação (citações inexistentes) | **0,0%** (0 em 65 citações) |
| Eficácia do Esclarecimento | **100,0%** (TP=4, FP=0, FN=0, TN=11) |
| Ganho do Esclarecimento (Ablação) | **40,0% → 82,5%** de relevância com perguntas |
| Testes Adversariais (Prompt Injection / Fora do Tema) | **100,0%** (4/4 aprovados) |

---

## 🔒 Segurança e Limitações do MVP

- **Isolamento de Chaves:** `GROQ_API_KEY` e `SUPABASE_SERVICE_ROLE_KEY` existem exclusivamente no backend serverless; o navegador acessa apenas rotas `/api/*` no mesmo domínio.
- **Row Level Security (RLS):** Todas as tabelas bloqueiam leitura/escrita via `anon key`.
- **Proteção contra Prompt Injection:** Relatos de clientes são isolados por tags XML (`<relato_cliente>`, `<relato_inicial>`), com saída JSON obrigatória e detecção de recusa do modelo (`isModelRefusal`), redirecionando tentativas maliciosas para revisão humana (`low_confidence`).
- **Autenticação `/admin`:** Por escopo do MVP acadêmico, as rotas `/admin` e `/admin/eval` não possuem login; recomenda-se adicionar autenticação antes de uso com dados reais em produção comercial.

---

## 🎓 Contexto Acadêmico e Impacto Social

- **Área Temática:** Direitos Humanos e Justiça — Acesso à justiça trabalhista para trabalhadores em vulnerabilidade social.
- **Comunidade Impactada:** Advogados trabalhistas em pequenos escritórios/NPJs/Defensorias e trabalhadores de baixa renda com pouco domínio da terminologia jurídica.
- **Metodologia:** Desenvolvimento iterativo alinhado aos marcos **C1, C2 e C3**, com medição contínua de indicadores quantitativos (tempo de triagem, concordância legal, taxa de alucinação, acionamento de esclarecimentos) e qualitativos.

---

## 📑 Documentação Completa

Para detalhes aprofundados sobre arquitetura, diagramas de sequência, contratos de API, schema SQL, módulos de backend/frontend e métricas de avaliação, consulte a **[Documentação Técnica Completa](AdvAssist_Documentacao_Tecnica.md)**.
