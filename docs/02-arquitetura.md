# 02 — Arquitetura e padrões comuns

Os dez fluxos são independentes, mas seguem os mesmos padrões de construção. Este documento mostra onde eles
rodam, com o que se integram e quais decisões se repetem em todos.

## 1. Visão de contexto

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    subgraph Gatilhos["Gatilhos   "]
        CRON["Agendamentos<br/>(cron)"]
        WHK["Webhooks<br/>(planilha, outros fluxos)"]
        CHAT["Plataforma de atendimento<br/>(mensagens de WhatsApp)"]
        MAN["Execução manual"]
    end

    subgraph N8N["Instância n8n de produção (queue mode)   "]
        FL["10 fluxos deste catálogo"]
        EWF["Error workflow central"]
        DT[("Data Tables e<br/>static data do n8n")]
    end

    subgraph g_ia["Modelos de IA   "]
        OAI["OpenAI<br/>(chat, visão, embeddings)"]
        GEM["Google Gemini"]
    end

    subgraph Fontes["Fontes de dados   "]
        TCK["Sistema de tickets<br/>(API REST)"]
        SF["Snowflake"]
        GS["Google Sheets"]
        WEB["Sites públicos<br/>(Firecrawl, Apify)"]
    end

    subgraph Destinos["Destinos   "]
        SL["Slack"]
        GD["Google Drive e Docs"]
        PG[("PostgreSQL / Supabase<br/>pgvector, memória, histórico")]
        GH["GitHub privado"]
        AWS["AWS S3 e<br/>EventBridge Scheduler"]
    end

    CRON --> FL
    WHK --> FL
    CHAT --> FL
    MAN --> FL
    FL -.->|"falha não tratada"| EWF
    FL <--> DT
    FL <--> OAI
    FL <--> GEM
    TCK --> FL
    SF --> FL
    GS <--> FL
    WEB --> FL
    FL --> SL
    FL --> GD
    FL <--> PG
    FL --> GH
    FL --> AWS
    FL -->|"resposta ao lead"| CHAT
    class CRON,WHK,CHAT,MAN canal
    class DT,SF,GS,PG dados
    class OAI,GEM ia
    class EWF,SL,GD obs
    class TCK,WEB,GH,AWS ext
    class FL destaque
    style Gatilhos fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    style N8N fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style g_ia fill:#FAF5FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87
    style Fontes fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
    style Destinos fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## 2. Esqueleto comum de um fluxo

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    T["Gatilho<br/>agendado, webhook ou manual"] --> C["Nó de configuração<br/>único lugar para editar"]
    C --> F["Busca<br/>API, planilha, banco"]
    F --> L{"Loop<br/>um item por vez"}
    L -->|"próximo item"| P["Processa<br/>código, IA, HTTP"]
    P --> OK{"Deu certo?"}
    OK -->|"sim"| S["Persiste<br/>histórico, arquivo, vetor"]
    OK -->|"não"| R["Registra o motivo"]
    S --> L
    R --> L
    L -->|"fim"| M["Resumo<br/>um único resultado"]
    M --> N{"Há o que avisar?"}
    N -->|"sim"| SL["Slack"]
    N -->|"não"| X["Silêncio"]
    class T canal
    class C,F,L,P,OK,M,N app
    class S dados
    class R,SL,X obs
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
```

## 3. Padrões e decisões repetidas

### 3.1 Configuração em um nó

Quase todos os fluxos começam com um nó `Set` ou `Code` chamado "Config" (ou "(config)") que concentra o que
muda com o tempo: lista de concorrentes ou de páginas, janela de tempo, limiares de alerta, filtros, destino da
mensagem. Quem mantém o fluxo edita só esse nó; o resto não precisa ser tocado. As notas adesivas do fluxo
dizem isso explicitamente ("para incluir um concorrente, edite só esta lista").

### 3.2 Loops que isolam falhas

Dez nós `Split in Batches` nos dez fluxos processam **um item por vez** (um concorrente, uma página, um curso,
um workflow). Em cada iteração:

- as chamadas externas usam `onError: continueRegularOutput` — o erro vira dado, não exceção;
- um nó de código classifica o erro (créditos esgotados, limite de requisições, timeout, HTTP ≥ 400, resposta
  sem o conteúdo esperado);
- um `If` decide se o item segue ou se volta ao loop com o motivo registrado.

Resultado: uma página fora do ar ou um PDF corrompido aparece no resumo como "não consegui ler: motivo", e os
demais itens são processados normalmente.

### 3.3 Retentativas

18 nós têm `retryOnFail` (2 ou 3 tentativas, 1 a 5 s de espera) e 18 têm `onError` configurado. A regra
prática: toda chamada HTTP a serviço externo tem retentativa; toda chamada que pode falhar por motivo de negócio
(página bloqueada, arquivo ausente) tem `onError` e um ramo de tratamento.

### 3.4 Error workflow central

Oito dos dez fluxos apontam, nas configurações, para o mesmo *error workflow* da instância, que registra
falhas não tratadas. Os dois fluxos mais novos (monitor de concorrentes e screenshot) tratam todos os erros
dentro do próprio loop e reportam no Slack, sem depender dele.

### 3.5 Onde o estado fica

| Necessidade | Mecanismo | Exemplo |
|---|---|---|
| Comparar com a execução anterior | Data Table do n8n | último registro de cada concorrente |
| Silenciar alerta repetido | static data do workflow | cooldown por serviço no monitor de incidentes |
| Histórico consultável e catálogo de problemas | PostgreSQL (Supabase) | diagnóstico semanal com upsert por semana |
| Memória de conversa | PostgreSQL (`memoryPostgresChat`) | 20 mensagens por sessão no agente de vendas |
| Base vetorial | PostgreSQL com pgvector | bases de cursos, duração e FAQ |
| Fila editorial e deduplicação | Google Sheets | notícias já vistas, artigos já usados na newsletter |
| Evidência visual e relatórios | Google Drive | prints diários, PDFs semanais |
| Versão dos fluxos | GitHub privado | um arquivo JSON por workflow |

Um comportamento da plataforma documentado no próprio fluxo: o static data do n8n **só persiste em execução de produção**
(fluxo ativo); em execução manual o cooldown não é gravado.

### 3.6 IA com contrato

| Padrão | Onde | Por quê |
|---|---|---|
| Saída estruturada (Structured Output Parser ou `response_format` JSON) | diagnóstico, incidentes, monitor de concorrentes | o passo seguinte lê campos, não texto livre |
| Duas etapas separadas: *ler* e depois *comparar* | monitor de concorrentes | a IA não "copia" a leitura de ontem ao descrever a página de hoje |
| Regra fixa fora do LLM | severidade do diagnóstico, decisão de alertar em incidentes, fallback do monitor | resultado auditável e estável de uma semana para outra |
| LLM só descreve | monitor de incidentes | números e lista de tickets saem do código, não do modelo |
| Payload mínimo por agente | diagnóstico (4 agentes) | cada agente vê só o que precisa; menos custo e menos alucinação |
| Dado pessoal nunca no prompt | diagnóstico | o cruzamento por e-mail acontece no n8n e no Snowflake; o modelo recebe agregados |
| Gate de custo | monitor de incidentes | sem candidato a incidente, nenhum token é gasto |
| Validação da resposta | diagnóstico | referências a tickets que não existem no dataset são descartadas |
| Fallback de modelo | agente de vendas | um segundo agente, com as mesmas regras e outro modelo, assume se o primeiro falhar |
| Modelos | — | OpenAI gpt-5, gpt-5-mini e gpt-4.1-mini (visão); Gemini via seletor de modelo; `text-embedding-3-small` (1536 dimensões) |

### 3.7 Idempotência

| Técnica | Fluxo |
|---|---|
| `INSERT … ON CONFLICT DO UPDATE` por semana | diagnóstico semanal: rerodar a semana sobrescreve |
| Inserir antes, apagar a versão anterior depois, com trava `EXISTS` | carga do RAG |
| Comparar o conteúdo do arquivo antes de commitar | backup no GitHub: sem commit vazio |
| Deduplicar por link contra a planilha | notícias do Enem |
| Cooldown por serviço | monitor de incidentes |
| `ClientToken` no agendamento | newsletter (EventBridge Scheduler) |

### 3.8 Silêncio por padrão

Os monitores só falam quando há algo a dizer: o de concorrentes não manda mensagem em dia sem mudança; o de
incidentes para antes do LLM quando nenhum serviço passa do limiar; o de notícias só notifica link novo. O
screenshot é a exceção deliberada: manda um placar diário (✅/❌ por página), porque a ausência de print
também é informação.

### 3.9 Documentação dentro do fluxo

Os fluxos mais recentes têm notas adesivas numeradas por etapa (① quando e quem, ② leitura, ③ comparação,
④ IA, ⑤ persistência, ⑥ aviso), explicando o porquê de cada decisão e como estender. O fluxo vira o próprio
manual de operação.

### 3.10 Configurações de instância

Todos os fluxos usam fuso `America/Sao_Paulo`, ordem de execução `v1`, binários em modo separado, política de
chamada restrita a fluxos do mesmo dono e publicação para MCP. A metadata de exportação indica construção
assistida por IA via MCP: os fluxos foram criados e editados com um assistente conectado ao servidor MCP do
n8n, o que motivou o projeto de infraestrutura `n8n-queue-mode-eks`.

## 4. Sequência típica: um monitor com IA

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
sequenceDiagram
    autonumber
    box rgb(224,242,254) Gatilho
        participant CR as Agendamento diário
    end
    box rgb(220,252,231) n8n
        participant N8N as Fluxo
    end
    box rgb(245,245,244) Coleta
        participant FC as Firecrawl
    end
    box rgb(254,243,199) Estado
        participant DT as Data Table
    end
    box rgb(243,232,255) IA
        participant AI as OpenAI
    end
    box rgb(204,251,241) Saída
        participant GD as Google Drive
        participant SL as Slack
    end

    CR->>N8N: dispara
    loop um site por vez
        N8N->>FC: abre a página, esconde pop-ups, extrai sinais, tira 2 prints
        FC-->>N8N: HTML estruturado + prints
        N8N->>DT: busca o registro anterior
        N8N->>N8N: diferença determinística (preços, cupons, banners)
        N8N->>AI: etapa 1 — descreve o destaque de hoje (imagem + dados)
        N8N->>AI: etapa 2 — compara com a leitura anterior
        N8N->>GD: salva os prints
        N8N->>DT: grava o registro de hoje
    end
    N8N->>N8N: monta um resumo único
    alt algum site mudou ou falhou
        N8N->>SL: mensagem com antes e depois
    else nada mudou
        N8N->>N8N: encerra sem mensagem
    end
```

## 5. Implantação

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph Edicao["Construção e versionamento   "]
        AS["Assistente de IA<br/>via servidor MCP do n8n"]
        ED["Editor web do n8n"]
        BK["Fluxo de backup<br/>2 vezes ao dia"]
        GH["Repositórios Git privados<br/>um JSON por workflow"]
    end

    subgraph Runtime["Instância n8n — EKS, queue mode   "]
        MAIN["main<br/>agendador e editor"]
        WH["webhook<br/>gatilhos HTTP"]
        WK["workers<br/>executam os fluxos"]
        RD[("Redis<br/>fila")]
        DB[("PostgreSQL<br/>workflows, credenciais, execuções")]
    end

    AS --> MAIN
    ED --> MAIN
    MAIN --> RD
    WH --> RD
    RD --> WK
    WK --> DB
    MAIN --> DB
    BK -->|"lê todos os workflows pela API do n8n"| MAIN
    BK --> GH
    class ED canal
    class BK,MAIN,WH,WK app
    class RD,DB dados
    class AS ia
    class GH ext
    style Edicao fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style Runtime fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
```
