<!-- portfolio:topo:inicio -->
<div align="center">

<a href="https://github.com/quintela-bruno"><img src="https://img.shields.io/badge/Portfolio-Bruno%20Quintela-4F46E5?style=flat-square&logo=github&logoColor=white" alt="Portfolio of Bruno Quintela"></a>
<img src="https://img.shields.io/badge/Track%203-Automation%20and%20infrastructure-16A34A?style=flat-square" alt="Track 3: Automation and infrastructure">
<img src="https://img.shields.io/badge/project-11%20of%2018-64748B?style=flat-square" alt="Project 11 of 18">
<a href="https://www.linkedin.com/in/bruno-quintela-ai-automation/"><img src="https://img.shields.io/badge/LinkedIn-Bruno%20Quintela-0A66C2?style=flat-square" alt="LinkedIn of Bruno Quintela"></a>

# ⚡ Catálogo de automações n8n

### Ten production AI workflows for marketing, support, sales and data

🇧🇷 Dez robôs de trabalho com IA para marketing, suporte, vendas e dados

<p>
  <img src="https://cdn.simpleicons.org/n8n" height="40" alt="n8n" title="n8n">&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/npm/@lobehub/icons-static-png@1.75.0/dark/openai.png"><img src="https://cdn.jsdelivr.net/npm/@lobehub/icons-static-png@1.75.0/light/openai.png" height="40" alt="OpenAI" title="OpenAI"></picture>&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/npm/@lobehub/icons-static-png@1.75.0/light/gemini-color.png" height="40" alt="Google Gemini" title="Google Gemini">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/postgresql/postgresql-original.svg" height="40" alt="PostgreSQL" title="PostgreSQL">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/supabase/supabase-original.svg" height="40" alt="Supabase" title="Supabase">&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/snowflake" height="40" alt="Snowflake" title="Snowflake">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/slack/slack-original.svg" height="40" alt="Slack" title="Slack">&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/googlesheets" height="40" alt="Google Sheets" title="Google Sheets">&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/googledrive" height="40" alt="Google Drive" title="Google Drive">
</p>

<img src="https://img.shields.io/badge/status-in%20production-16A34A?style=for-the-badge" alt="status: in production">
<img src="https://img.shields.io/badge/my%20role-author-4F46E5?style=for-the-badge" alt="my role: author">
<img src="https://img.shields.io/badge/snapshot-Nov%202026-475569?style=for-the-badge" alt="snapshot: Nov 2026">

**[👀 Quick view](#quick-view--visão-rápida)** &nbsp;·&nbsp; **[🛠️ Technical view](#technical-view--visão-técnica)** &nbsp;·&nbsp; **[📚 Docs](#full-documentation--documentação-completa)** &nbsp;·&nbsp; **[🧭 Other projects](#keep-exploring--continue-navegando)**

</div>

> [!NOTE]
> This repository documents the project: what it does, how it was built and what my role was. The source code is
> proprietary and not published; identifiers, secrets and personal data were removed.
>
> 🇧🇷 Este repositório documenta o projeto: o que ele faz, como foi construído e qual foi o meu papel. O código-fonte
> é proprietário e não é publicado; identificadores, segredos e dados pessoais foram removidos.

<!-- portfolio:topo:fim -->
## Quick view · Visão rápida

### What it is · O que é

Ten production n8n workflows that I designed, built and operate at Descomplica, the Brazilian edtech where I work as
Lead AI Engineer. They monitor competitors' landing pages, detect platform incidents from support
tickets, produce weekly support diagnostics with AI agents, power a RAG-based sales agent, track ENEM news, run the
newsletter and back up every workflow to GitHub.

🇧🇷 Dez workflows n8n em produção que desenhei, construí e opero na Descomplica, edtech onde atuo como Lead AI Engineer. Eles monitoram as landing pages de concorrentes, detectam incidentes da plataforma a partir
dos tickets de suporte, produzem diagnósticos semanais do suporte com agentes de IA, sustentam um agente de vendas
com RAG, acompanham as notícias do ENEM, rodam a newsletter e fazem backup de todos os workflows no GitHub.

### The problem · Que problema resolve

Several business-critical routines depended on someone remembering to do them: checking every competitor's site each
day, reading hundreds of tickets to understand why students complain and cancel, noticing that a video service broke
before it turned into a flood of complaints, and keeping the sales assistant's knowledge of each course up to date.
Done by hand, this was slow, inconsistent and error-prone.

🇧🇷 Várias rotinas críticas dependiam de alguém lembrar de fazer: abrir o site de cada concorrente todo dia, ler
centenas de tickets para entender por que alunos reclamam e cancelam, perceber que um serviço de vídeo quebrou antes
de virar uma avalanche de reclamações e manter atualizado o que o assistente de vendas sabe sobre cada curso. Feito à
mão, isso era lento, inconsistente e sujeito a erro.

### How it works · Como funciona

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    trig["⏰ Schedules<br/>and webhooks"] --> collect["🔎 Collection<br/>APIs, crawlers"]
    collect --> rules["📐 Deterministic<br/>rules"]
    rules --> ai["🧠 AI agents<br/>typed output"]
    ai --> out["🔔 Slack alerts<br/>only when needed"]
    class trig canal
    class collect,rules app
    class out obs
    class ai destaque
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

Each workflow runs on a schedule or on an event. Deterministic rules handle what must be exact (counts, severity,
when to alert) and act as a cost gate; AI agents handle what requires reading and judgment (interpreting a banner,
summarizing complaints, talking to a prospect), always with a structured output contract. Results are persisted for
history and audit, and the team is only notified when there is something to act on.

🇧🇷 Cada workflow roda por agendamento ou por evento. Regras determinísticas cuidam do que precisa ser exato
(contagens, gravidade, quando alertar) e funcionam como gate de custo; agentes de IA cuidam do que exige leitura e
julgamento (interpretar um banner, resumir reclamações, conversar com um interessado), sempre com contrato de saída
estruturada. O resultado fica persistido para histórico e auditoria, e o time só é avisado quando há algo a fazer.

### Results · Resultados

- **10 active workflows** (the backup runs as two copies), totaling about **300 nodes**.<br>🇧🇷 **10 workflows ativos** (o backup roda em duas cópias), somando cerca de **300 nós**.
- **3 competitors** monitored daily, with before-and-after screenshots of every offer change.<br>🇧🇷 **3 concorrentes** monitorados todo dia, com print de antes e depois de cada mudança de oferta.
- Platform incidents checked **every 30 minutes**, comparing ticket volume against each service's 30-day baseline.<br>🇧🇷 Incidentes da plataforma verificados **a cada 30 minutos**, comparando o volume de tickets com a linha de base de 30 dias de cada serviço.
- Weekly PDF report built from **5 weeks of tickets**, with churn drivers and priorities.<br>🇧🇷 Relatório semanal em PDF a partir de **5 semanas de tickets**, com causas de cancelamento e prioridades.
- RAG knowledge base of **61 graduate courses** (about 1,000 chunks) loaded from Sheets and PDFs, with zero downtime for the sales agent during reloads.<br>🇧🇷 Base de conhecimento em RAG de **61 cursos de pós-graduação** (cerca de mil trechos) carregada de planilhas e PDFs, sem deixar o agente de vendas fora do ar durante a recarga.

### My role · Meu papel

I designed, built and operate all ten workflows, from gathering requirements with marketing, support and sales to
running them in production, including the graduate sales agent (AndreIA) and the ENEM news workflow. I build and
evolve them with AI assistants (Claude connected to n8n over MCP), with explicit quality rules recorded inside each
workflow. The workflow backup started from a public community template, which I adapted.

🇧🇷 Desenhei, construí e opero os dez workflows, do levantamento de requisitos com marketing, atendimento e vendas até
a operação em produção, incluindo o agente de vendas de pós-graduação (AndreIA) e o workflow de notícias do ENEM.
Construo e evoluo os fluxos com assistentes de IA (Claude conectado ao n8n por MCP), com regras explícitas de
qualidade registradas dentro de cada workflow. O backup de workflows partiu de um modelo público da comunidade, que
adaptei.

### Skills · Habilidades demonstradas

- Workflow automation with n8n<br>🇧🇷 Automação de workflows com n8n
- Applied generative AI (AI agents, computer vision, RAG)<br>🇧🇷 IA generativa aplicada (agentes de IA, visão computacional, RAG)
- Data engineering and API integrations<br>🇧🇷 Engenharia de dados e integrações por API
- Competitive intelligence<br>🇧🇷 Inteligência competitiva
- Monitoring and incident detection<br>🇧🇷 Monitoramento e detecção de incidentes
- Data protection (LGPD)<br>🇧🇷 Proteção de dados (LGPD)
- Reliability and idempotency of automated processes<br>🇧🇷 Confiabilidade e idempotência de processos automatizados
- Stakeholder management with business areas (marketing, support, sales)<br>🇧🇷 Relacionamento com áreas de negócio (marketing, atendimento, vendas)

### Status · Status

In production on the company's n8n instance: seven workflows in operation and three active in validation (incidents,
weekly diagnostics and newsletter). Snapshot of November 2026.

🇧🇷 Em produção na instância n8n da empresa: sete workflows em operação e três ativos em validação (incidentes,
diagnóstico semanal e newsletter). Retrato de novembro de 2026.

---

## Technical view · Visão técnica

### Technical summary · Resumo técnico

Ten n8n workflows (303 functional nodes) in production on a queue-mode instance on EKS. Shared patterns: a single
config node, one-item-at-a-time `Split in Batches` loops with `onError` and error classification, retries on every
external call, a central error workflow, idempotency (`ON CONFLICT` upserts, write-before-delete with `EXISTS`,
dedup by link, diff before commit, cooldown in static data, `ClientToken`) and silence by default. AI is used under
contract: Structured Output Parser or JSON `response_format`, minimal payload per agent, personal data kept out of
prompts, deterministic rules for severity and decisions, a cost gate before the LLM and fallbacks (deterministic or
model). Highlights: a competitor monitor with Firecrawl (browser actions, DOM extraction, two screenshots),
per-category diff and two-step `gpt-4.1-mini` vision; incident detection by ratio against a 30-day per-service
baseline, with a semantic whitelist and `gpt-5-mini` used only to describe; a weekly diagnosis with four `gpt-5`
agents (problems, churn, synthesis, reviewer), rule-based severity, Snowflake and history in Postgres; and a RAG load
into pgvector with per-course guards, write-then-delete replacement and a deletion ceiling.

🇧🇷 Dez workflows n8n (303 nós funcionais) em produção numa instância em queue mode no EKS. Padrões comuns: nó de
configuração único, loops `Split in Batches` de um item por vez com `onError` e classificação do erro, retentativa em
toda chamada externa, error workflow central, idempotência (upsert `ON CONFLICT`, gravar antes de apagar com
`EXISTS`, deduplicação por link, diff antes de commit, cooldown em static data, `ClientToken`) e silêncio por padrão.
A IA é usada com contrato: Structured Output Parser ou `response_format` JSON, payload mínimo por agente, dado pessoal
fora do prompt, regras determinísticas para severidade e decisão, gate de custo antes do LLM e fallback
(determinístico ou de modelo). Destaques: monitor de concorrentes com Firecrawl (ações de navegador, extração no DOM,
dois prints), diff por categoria e `gpt-4.1-mini` com visão em duas etapas; detecção de incidente por razão contra a
linha de base de 30 dias por serviço, com whitelist semântica e `gpt-5-mini` só para descrever; diagnóstico semanal
com quatro agentes `gpt-5` (problemas, churn, síntese, revisor), severidade por regra, Snowflake e histórico em
Postgres; e carga de RAG em pgvector com travas por curso, substituição gravar-apagar e teto de exclusão.

### Architecture · Arquitetura completa

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    subgraph TRG["⏰ Triggers   "]
        cron["Cron schedules<br/>08:15, 08:30, 30 min, weekly, 2x a day"]
        whk["Webhooks<br/>Sheets menu, news workflow"]
        chat["SaaS support platform<br/>WhatsApp messages"]
        cron ~~~ whk ~~~ chat
    end
    subgraph WF["⚙️ n8n workflows   "]
        mon["Monitors<br/>competitors, screenshots, incidents, ENEM news"]
        rep["Reports and content<br/>weekly diagnosis, newsletter"]
        agt["Sales agent AndreIA<br/>+ RAG load, 4 bases"]
        bkp["Workflow backup<br/>to GitHub"]
        mon ~~~ rep ~~~ agt ~~~ bkp
    end
    subgraph IA["🤖 AI models   "]
        oai["OpenAI<br/>gpt-5, gpt-5-mini, gpt-4.1-mini, text-embedding-3-small"]
        gem["Google Gemini"]
        oai ~~~ gem
    end
    subgraph DAT["🛢️ Data and state   "]
        dt[("n8n Data Tables<br/>and static data")]
        pg[("PostgreSQL / Supabase<br/>pgvector, memory, history")]
        sf[("Snowflake<br/>contracts")]
        gs["Google Sheets<br/>sources and editorial queues"]
        dt ~~~ pg ~~~ sf ~~~ gs
    end
    subgraph EXT["🔗 External services   "]
        fc["Firecrawl and Apify<br/>remote browser, crawler"]
        tck["Ticketing system<br/>REST API"]
        gh["Private GitHub"]
        aws["AWS S3, EventBridge<br/>Scheduler, SES"]
        fc ~~~ tck ~~~ gh ~~~ aws
    end
    subgraph OBS["🔔 Output and observability   "]
        sl["Slack<br/>alerts, scoreboards, PDFs"]
        gd["Google Drive and Docs<br/>screenshots, reports"]
        ewf["Central error workflow"]
        sl ~~~ gd ~~~ ewf
    end
    TRG -->|"start"| WF
    WF -->|"structured prompts"| IA
    WF <-->|"state and history"| DAT
    WF -->|"APIs"| EXT
    WF -->|"alerts, files, errors"| OBS
    class cron,whk,chat canal
    class mon,rep,bkp app
    class dt,pg,sf,gs dados
    class oai,gem ia
    class sl,gd,ewf obs
    class fc,tck,gh,aws ext
    class agt destaque
    style TRG fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    style WF fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style IA fill:#FAF5FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87
    style DAT fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style EXT fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
    style OBS fill:#F0FDFA,stroke:#0D9488,stroke-width:1.5px,color:#134E4A
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

### Main pipeline · Pipeline principal

Every workflow goes through the same stages, one item at a time; each row of the diagram shows examples from the
flagship workflows. Deterministic rules run before AI and act as a cost gate, and the output stays silent when there
is nothing to report.

🇧🇷 Todos os workflows percorrem as mesmas etapas, um item por vez; cada linha do diagrama traz exemplos dos fluxos de
destaque. As regras determinísticas vêm antes da IA e funcionam como gate de custo, e a saída fica em silêncio quando
não há o que avisar.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph E1["1 · Trigger   "]
        cron["Cron schedule<br/>08:15, 08:30, 30 min, weekly"]
        whk["Webhook or<br/>manual run"]
        cron ~~~ whk
    end
    subgraph E2["2 · Collection, one item at a time   "]
        fc["Firecrawl and Apify<br/>sites and screenshots"]
        tck["Ticketing API<br/>cursor pagination"]
        gs["Course Sheets<br/>and PDFs"]
        sf[("Snowflake<br/>contracts")]
        fc ~~~ tck ~~~ gs ~~~ sf
    end
    subgraph E3["3 · Deterministic rules   "]
        diff["Per-category diff<br/>prices, coupons, banners"]
        base["Ratio against the<br/>30-day baseline"]
        sev["Rule-based severity<br/>weighted score"]
        trava["Per-course guards<br/>and deletion ceiling"]
        diff ~~~ base ~~~ sev ~~~ trava
    end
    subgraph E4["4 · AI under contract   "]
        vis["Two-step vision<br/>gpt-4.1-mini"]
        agt["gpt-5 and gpt-5-mini agents<br/>structured output"]
        emb["Embeddings<br/>text-embedding-3-small"]
        vis ~~~ agt ~~~ emb
    end
    subgraph E5["5 · State and history   "]
        dt[("Data Tables and static data<br/>history and cooldown")]
        pg[("PostgreSQL + pgvector<br/>catalog, history, RAG")]
        dt ~~~ pg
    end
    subgraph E6["6 · Output, silent by default   "]
        sl["Slack<br/>only when there is news"]
        gd["Google Drive and Docs<br/>screenshots and PDFs"]
        sl ~~~ gd
    end
    ewf["Central error workflow"]
    E1 --> E2 --> E3
    E3 -->|"cost gate before the LLM"| E4
    E4 --> E5 --> E6
    E4 -.->|"unhandled failure"| ewf
    class cron,whk canal
    class diff,base,sev,trava app
    class sf,dt,pg,gs dados
    class vis,agt,emb ia
    class sl,gd,ewf obs
    class fc,tck ext
    style E1 fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    style E2 fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
    style E3 fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style E4 fill:#FAF5FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87
    style E5 fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style E6 fill:#F0FDFA,stroke:#0D9488,stroke-width:1.5px,color:#134E4A
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
```

### Stack · Stack

| Layer · Camada | Technologies · Tecnologias | Purpose · Para quê |
|---|---|---|
| Orchestration<br>🇧🇷 Orquestração | n8n (queue mode, EKS) | Run and schedule the workflows<br>🇧🇷 Executar e agendar os fluxos |
| AI: language and vision<br>🇧🇷 IA: linguagem e visão | OpenAI `gpt-5`, `gpt-5-mini`, `gpt-4.1-mini`; Google Gemini | Read screenshots and banners, classify tickets, summarize, converse<br>🇧🇷 Ler prints e banners, classificar tickets, resumir, conversar |
| AI: agents<br>🇧🇷 IA: agentes | n8n LangChain nodes: AI Agent, Structured Output Parser, Model Selector, Think, MCP Client | Tool-using agents, typed output and model fallback<br>🇧🇷 Agentes com ferramentas, saída tipada e fallback de modelo |
| AI: semantic search<br>🇧🇷 IA: busca semântica | `text-embedding-3-small` (1536 d), PostgreSQL + pgvector | RAG over courses and FAQ<br>🇧🇷 RAG de cursos e FAQ |
| State<br>🇧🇷 Estado | n8n Data Tables, static data, PostgreSQL (Supabase), Google Sheets | History, cooldown, problem catalog, editorial queues<br>🇧🇷 Histórico, cooldown, catálogo de problemas, filas editoriais |
| Corporate data<br>🇧🇷 Dados corporativos | Snowflake | Student contracts for the churn diagnosis<br>🇧🇷 Contrato dos alunos no diagnóstico de churn |
| Web collection<br>🇧🇷 Coleta web | Firecrawl, Apify | Remote browser with actions; crawler and Instagram scraper<br>🇧🇷 Navegador remoto com ações; crawler e scraper de Instagram |
| Operational source<br>🇧🇷 Fonte operacional | Ticketing system REST API | Support tickets<br>🇧🇷 Tickets de suporte |
| Output<br>🇧🇷 Saída | Slack, Google Drive, Google Docs | Alerts, PDFs, evidence<br>🇧🇷 Alertas, PDFs, evidências |
| Email delivery<br>🇧🇷 Envio de e-mail | AWS S3, EventBridge Scheduler, SES | Serverless newsletter scheduling<br>🇧🇷 Agendamento serverless da newsletter |
| Versioning<br>🇧🇷 Versionamento | GitHub (private repositories) | Workflow backup<br>🇧🇷 Backup dos workflows |

### Engineering highlights · Destaques de engenharia

- **Two-step vision AI (read, then compare)** → without the history in the first call, the model does not echo the previous reading → alerts only for real commercial changes.<br>🇧🇷 **IA de visão em duas etapas (ler, depois comparar)** → sem o histórico na primeira chamada, o modelo não repete a leitura anterior → alerta só para mudança comercial real.
- **Deterministic per-category diff as hint and fallback** → resilience does not depend on the model → the monitor still reports price and coupon changes when the model does not respond.<br>🇧🇷 **Diff determinístico por categoria como pista e reserva** → a resiliência não depende do modelo → o monitor continua avisando mudança de preço e cupom quando o modelo não responde.
- **Anomaly relative to each service** (ratio ≥ 3× against 240 windows over 30 days, minimum of 4 tickets) → normal volumes vary widely between services → comparable, explainable alerts.<br>🇧🇷 **Anomalia relativa ao próprio serviço** (razão ≥ 3× contra 240 janelas de 30 dias, mínimo de 4 tickets) → volumes normais variam muito entre serviços → alerta comparável e explicável.
- **Gate before the LLM** → a service without 4 tickets in the window ends the run → AI cost proportional to suspicions.<br>🇧🇷 **Gate antes do LLM** → serviço sem 4 tickets na janela encerra o fluxo → custo de IA proporcional às suspeitas.
- **Rule-based severity outside the LLM** (legal, paying customer without access, billing, recurrence) with a weighted score → the same situation gets the same priority every week.<br>🇧🇷 **Severidade por regra fora do LLM** (jurídico, pagante sem acesso, financeiro, recorrência) com score ponderado → a mesma situação recebe a mesma prioridade toda semana.
- **Problem catalog with stable keys in Postgres** → the LLM reuses the key → recurrence measured across weeks.<br>🇧🇷 **Catálogo de problemas com chave estável em Postgres** → o LLM reutiliza a chave → recorrência medida entre semanas.
- **Personal data kept out of the prompt** → the complaint → cancellation join by email happens inside n8n → LGPD-compliant churn diagnosis.<br>🇧🇷 **Dado pessoal fora do prompt** → o cruzamento reclamação → cancelamento por e-mail acontece no n8n → diagnóstico de churn em conformidade com a LGPD.
- **RAG with write-before-delete and `EXISTS`** → a reload never leaves the base empty, and an empty sheet becomes a no-op.<br>🇧🇷 **RAG com gravar-antes-de-apagar e `EXISTS`** → recarga nunca deixa a base vazia, e planilha vazia vira no-op.
- **Six per-course guards and a deletion ceiling of max(3, 20%)** → a swapped PDF or a truncated sheet cannot corrupt the sales agent's base.<br>🇧🇷 **Seis travas por curso e teto de exclusão de max(3, 20%)** → PDF trocado ou planilha truncada não corrompe a base do agente de vendas.
- **Paraphrase collapsing in the FAQ** → one document per answer, with the variations embedded → `top_k = 5` returns five distinct answers.<br>🇧🇷 **Colapso de paráfrases no FAQ** → um documento por resposta, com as variações no texto embeddado → `top_k = 5` devolve cinco respostas distintas.
- **Newsletter scheduled on EventBridge Scheduler with `ClientToken`** → delivery does not depend on the instance being free at send time.<br>🇧🇷 **Newsletter agendada no EventBridge Scheduler com `ClientToken`** → o envio não depende de a instância estar livre no horário.
- **Backup with diff before commit** → Git history contains only real changes.<br>🇧🇷 **Backup com diff antes do commit** → histórico Git só com mudanças reais.

### Technical figures · Números técnicos

| Metric · Métrica | Value · Valor |
|---|---|
| Documented workflows<br>🇧🇷 Fluxos documentados | 10 (of 34 active on the instance, November 2026)<br>🇧🇷 10 (de 34 ativos na instância, novembro de 2026) |
| Functional nodes<br>🇧🇷 Nós funcionais | 303 (56 Code, 32 HTTP Request, 10 AI Agent, 10 Split in Batches) |
| Retries / error handling<br>🇧🇷 Retentativas / tratamentos de erro | 18 nodes with `retryOnFail`, 18 with `onError`<br>🇧🇷 18 nós com `retryOnFail`, 18 com `onError` |
| Workflows wired to the central error workflow<br>🇧🇷 Fluxos ligados ao error workflow central | 8 of 10; the other 2 handle every error inside their own loop<br>🇧🇷 8 de 10; os outros 2 tratam todo erro no próprio loop |
| Incident monitor<br>🇧🇷 Monitor de incidentes | 28 services, 180-min window, 30-day baseline, 180-min cooldown<br>🇧🇷 28 serviços, janela de 180 min, linha de base de 30 dias, cooldown de 180 min |
| Weekly diagnosis<br>🇧🇷 Diagnóstico semanal | 5 weeks of tickets, 4 agents, up to 40 known problems in context<br>🇧🇷 5 semanas de tickets, 4 agentes, até 40 problemas conhecidos no contexto |
| Graduate RAG<br>🇧🇷 RAG de pós-graduação | 61 courses, ~1,000 chunks, 5 chunk types<br>🇧🇷 61 cursos, cerca de 1.000 trechos, 5 tipos de trecho |
| Test-prep FAQ<br>🇧🇷 FAQ de pré-vestibular | 123 rows → ~105 documents<br>🇧🇷 123 linhas → cerca de 105 documentos |
| Sales agent<br>🇧🇷 Agente de vendas | 20-message memory per session, top 5 in vector search, 2 agents with fallback<br>🇧🇷 Memória de 20 mensagens por sessão, top 5 na busca vetorial, 2 agentes com fallback |

### Challenges solved · Desafios resolvidos

1. **Clean screenshots of dynamic pages.** Coupon wheels, cookie banners and WAF block pages get in the way of a faithful screenshot. A script injected into the remote browser hides overlays and keeps watching, the wait is calibrated to after the coupon wheel, and HTTP responses ≥ 400 are discarded with a reason in the daily scoreboard.<br>🇧🇷 **Prints limpos de páginas dinâmicas.** Roleta de cupom, banner de cookies e página de bloqueio do WAF atrapalham um print fiel. Um script injetado no navegador remoto esconde overlays e continua vigiando, a espera é calibrada para depois da roleta, e respostas HTTP ≥ 400 são descartadas com motivo no placar diário.
2. **Signal over seasonal noise.** Administrative services rise seasonally without any technical failure. The monitor looks only at 28 technical-failure services, filtered directly in the query, and each service is compared against its own normal.<br>🇧🇷 **Sinal acima do ruído sazonal.** Serviços administrativos sobem por sazonalidade sem que haja falha técnica. O monitor olha só 28 serviços de falha técnica, filtrados direto na consulta, e cada serviço é comparado com o seu próprio normal.
3. **Reloading the assistant's knowledge without taking it down.** The RAG load writes the new version before deleting the old one, per course, with content guards and a deletion ceiling; a course with a bad PDF keeps its previous version instead of disappearing.<br>🇧🇷 **Atualizar a base do assistente sem derrubá-lo.** A carga do RAG grava a versão nova antes de apagar a anterior, por curso, com travas de conteúdo e teto de exclusão; um curso com PDF ruim mantém a versão anterior em vez de sumir.
4. **A report management can audit.** Numbers and severity come from code; four agents interpret, one of them reviews the others, and every ticket citation is checked against the dataset before it reaches the PDF.<br>🇧🇷 **Relatório que a gestão pode auditar.** Números e severidade saem de código; quatro agentes interpretam, um deles revisa os outros, e toda citação de ticket é conferida contra o dataset antes de ir para o PDF.

## Full documentation · Documentação completa

| Document · Documento | What you will find · O que o especialista encontra |
|---|---|
| [01 — Overview and scope · Visão geral e escopo](docs/01-visao-geral-e-escopo.md) | Context, original problems, goals, audience, scope and cross-cutting requirements<br>🇧🇷 Contexto, problemas de origem, objetivos, público, escopo e requisitos transversais |
| [02 — Architecture and patterns · Arquitetura e padrões](docs/02-arquitetura.md) | Context diagrams, common skeleton, a monitor's sequence and deployment; config, loop, retry, error workflow, state, AI and idempotency patterns<br>🇧🇷 Diagramas de contexto, esqueleto comum, sequência de um monitor e implantação; padrões de configuração, loops, retentativa, error workflow, estado, IA e idempotência |
| [03 — Catalog · Catálogo](docs/03-catalogo.md) | Table of the 10 workflows and descriptions of screenshots, sales agent, ENEM news, newsletter and backup<br>🇧🇷 Tabela dos 10 fluxos e descrição de screenshot, agente de vendas, notícias do Enem, newsletter e backup |
| [09 — Decisions and lessons · Decisões e aprendizados](docs/09-decisoes-e-aprendizados.md) | ADRs, challenges and risks addressed, lessons, next steps<br>🇧🇷 ADRs, desafios e riscos tratados, lições, próximos passos |
| [10 — Competitor monitor · Monitor de concorrentes](docs/10-monitor-concorrentes-lp.md) | Browser actions, per-category diff, two-step vision AI, fallback<br>🇧🇷 Ações de navegador, diff por categoria, IA de visão em duas etapas, fallback |
| [11 — Incident monitor · Monitor de incidentes](docs/11-monitor-incidentes-tickets.md) | Whitelist, baseline, ratio calculation, cooldown, an agent that only describes<br>🇧🇷 Whitelist, linha de base, cálculo da razão, cooldown, agente que só descreve |
| [12 — Weekly diagnosis · Diagnóstico semanal](docs/12-diagnostico-semanal-suporte.md) | Dataset, four agents, rule-based severity, idempotent persistence, HTML → PDF<br>🇧🇷 Dataset, quatro agentes, severidade por regra, persistência idempotente, HTML → PDF |
| [13 — RAG load · Carga do RAG](docs/13-rag-base-de-conhecimento.md) | Branches, paraphrase collapsing, per-course guards, write-before-delete, ceiling-limited cleanup<br>🇧🇷 Ramos, colapso de paráfrases, travas por curso, gravar antes de apagar, limpeza com teto |

<!-- portfolio:rodape:inicio -->

---

<div align="center">

## Keep exploring · Continue navegando

<a href="https://github.com/quintela-bruno/n8n-queue-mode-eks">⬅️ ☸️ <b>n8n no Amazon EKS</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/quintela-bruno">🏠 <b>Full portfolio · Portfólio completo</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://www.linkedin.com/in/bruno-quintela-ai-automation/">💼 <b>LinkedIn</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/quintela-bruno/n8n-blog-postagem-automatica"><b>Blog automático</b> ✍️ ➡️</a>

</div>

| 🚀 **Product platforms**<br>🇧🇷 Plataformas de produto | 📊 **Data, BI and governance**<br>🇧🇷 Dados, BI e governança | ⚙️ **Automation and infrastructure**<br>🇧🇷 Automação e infraestrutura | 🤖 **Applied AI and agents**<br>🇧🇷 IA aplicada e agentes |
|:--|:--|:--|:--|
| [💬 DescoFlow](https://github.com/quintela-bruno/descoflow-atendimento-omnichannel-ia) | [🗄️ Dataverse](https://github.com/quintela-bruno/dataverse-plataforma-de-dados) | [☸️ n8n no Amazon EKS](https://github.com/quintela-bruno/n8n-queue-mode-eks) | [📣 HQ Agents](https://github.com/quintela-bruno/agentes-marketing-social) |
| [📈 Desco Business](https://github.com/quintela-bruno/desco-business-plataforma-kpis) | [📊 CLI do Power BI](https://github.com/quintela-bruno/power-bi-cli-e-migracao) | 📍 **⚡ Catálogo de automações n8n** | [🔎 Auditoria SEO, GEO e AEO](https://github.com/quintela-bruno/agentes-auditoria-seo-geo-aeo) |
| [🎯 Zé Spot](https://github.com/quintela-bruno/zespot-crm-e-analytics) | [💸 Lens](https://github.com/quintela-bruno/lens-finops-ia) | [✍️ Blog automático](https://github.com/quintela-bruno/n8n-blog-postagem-automatica) | [🧪 Matrix](https://github.com/quintela-bruno/matrix-simulacao-de-publico) |
| [📝 MeuCurri](https://github.com/quintela-bruno/meucurri-curriculo-com-ia) | [🔐 Automação LGPD](https://github.com/quintela-bruno/n8n-lgpd-anonimizacao) | [📱 Agente da Meta](https://github.com/quintela-bruno/meta-business-agente-operacional) | [🧠 AndreIA Analyst](https://github.com/quintela-bruno/andreia-analyst-extensao-chrome) |
| [🏆 Arena](https://github.com/quintela-bruno/arena-jogo-educacional) |   |   | [🎨 Brand kit para IA](https://github.com/quintela-bruno/brand-kit-design-system-para-ia) |

<p align="center"><sub>Portfolio documentation by Bruno Quintela · proprietary source code, publication authorized by the company · snapshot of Nov 2026<br>🇧🇷 Documentação de portfólio de Bruno Quintela · código-fonte proprietário, publicação autorizada pela empresa · retrato de nov/2026</sub></p>

<!-- portfolio:rodape:fim -->
