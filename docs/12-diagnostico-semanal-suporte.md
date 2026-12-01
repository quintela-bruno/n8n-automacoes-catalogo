# 12 — Diagnóstico semanal do suporte (pré-vestibular)

## Objetivo

Transformar cinco semanas de tickets de suporte da unidade de pré-vestibular num relatório executivo semanal:
quais problemas cresceram, quais se repetem, o que leva alunos a cancelar e o que exige ação imediata (risco
jurídico, aluno pagante sem acesso, problema financeiro). Antes, isso exigia ler centenas de tickets à mão.

## Resumo

| Item | Valor |
|---|---|
| Gatilho | toda segunda-feira, 06:00 |
| Fonte | API do sistema de tickets (5 semanas de tickets externos da unidade) + Snowflake (contrato dos alunos que cancelaram) |
| Processamento | código para dataset e séries; 4 agentes `gpt-5` com saída estruturada; regras fixas de severidade |
| Memória entre semanas | PostgreSQL (Supabase): relatórios, catálogo de problemas recorrentes, ocorrências de cada problema por relatório, churn semanal |
| Saída | PDF curto no Google Drive e no Slack, com os pontos graves no comentário |
| Idempotência | rerodar a mesma semana sobrescreve o registro, sem duplicar |
| Nós | 34 funcionais + 5 notas |

## Fluxo

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    T["Segunda-feira 06:00"] --> CFG["Config<br/>janela 7 dias, 5 semanas,<br/>unidade, só externos, limites do PDF"]
    CFG --> LBL["Rótulos de categoria e tipo"]
    LBL --> TK["Tickets de 35 dias"]
    TK --> DS["Montar dataset<br/>séries semanais, cancelamentos,<br/>cadeia reclamação → cancelamento,<br/>menções jurídicas"]
    DS --> CAT["Problemas conhecidos<br/>catálogo no Postgres"]
    CAT --> A1["Agente Problemas"]
    A1 --> SF["Snowflake<br/>contrato de quem cancelou"]
    SF --> A2["Agente Churn"]
    A2 --> SEV["Calcular severidade<br/>regra fixa, fora do LLM"]
    SEV --> CTX["Contexto da semana anterior"]
    CTX --> A3["Agente Síntese"]
    A3 --> A4["Agente Revisor"]
    A4 --> FIN["Diagnóstico final<br/>valida referências"]
    FIN --> DB["Persistir<br/>upsert por semana"]
    DB --> HTML["Montar HTML"]
    HTML --> DOC["Google Doc temporário<br/>conversão HTML → Doc"]
    DOC --> PDF["Exportar PDF"]
    PDF --> GD["Drive<br/>pasta de versões finais"]
    GD --> LNK["Gravar link do PDF"]
    LNK --> SL["Slack<br/>PDF + pontos graves"]
    SL --> DEL["Apagar Doc temporário"]
    class T canal
    class CFG,DS,FIN,HTML,PDF,DEL app
    class CAT,SF,CTX,DB,LNK dados
    class A1,A2,A3,A4 ia
    class GD,SL obs
    class LBL,TK,DOC ext
    class SEV destaque
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## Etapas em detalhe

### Dataset (código, sem IA)

O nó "Montar dataset" normaliza os tickets e calcula tudo o que é número:

- limpeza de descrições (artefatos de formulário, valores `undefined`, marcadores de imagem);
- totais da semana atual e da anterior, variação percentual;
- **séries semanais por categoria** nas cinco semanas, para mostrar tendência;
- subconjunto de **cancelamentos**;
- **cadeia reclamação → cancelamento**: cruza cada cancelamento com chamados anteriores do mesmo aluno dentro
  das cinco semanas (quem reclamou e depois cancelou);
- **menções jurídicas** por expressão regular (órgãos de defesa do consumidor, processo, justiça, advogado,
  sites de reclamação);
- a cláusula de consulta ao Snowflake.

O cruzamento é feito por e-mail **dentro do n8n**. Nenhum payload enviado a modelo de linguagem contém e-mail
de aluno.

### Catálogo de problemas conhecidos

Uma tabela no Postgres guarda cada problema já visto, com uma **chave estável**, área, categoria, primeira e
última semana e quantas semanas apareceu. Os 40 problemas ativos mais recorrentes entram no contexto do
primeiro agente, para ele reutilizar as chaves em vez de inventar nomes novos para o mesmo problema.

### Os quatro agentes

Os quatro usam o mesmo modelo (`gpt-5`) e cada um tem um parser de saída estruturada. Os payloads são compactos
de propósito: cada agente vê só o que precisa.

| Agente | Entrada | Saída | O que **não** faz |
|---|---|---|---|
| Problemas | tickets da semana + catálogo de chaves | problemas com chave, área, tickets e panorama por categoria | não decide severidade |
| Churn | só os cancelamentos + contrato do aluno (plano, tempo de casa, pagante) + cadeia reclamação → cancelamento | motivos agrupados em rótulos fixos, padrões, até 3 ações de retenção | não vê e-mail |
| Síntese | números fechados + saídas compactas dos dois primeiros + resumo da semana anterior | resumo executivo, alerta principal, destaques | não recalcula números |
| Revisor | números fechados, séries, o rascunho completo (síntese, problemas com severidade, categorias, churn) e o resumo da semana anterior | versão final do resumo e do alerta, nota de continuidade, lista de inconsistências | atua como editor-chefe: valida números, referências cruzadas e continuidade |

A consulta ao Snowflake agrega o resultado com `array_agg` e sempre devolve uma linha, mesmo em semana sem
cancelamento, para o fluxo não parar por falta de item.

### Severidade por regra

A severidade **não** é decidida por IA. O nó "Calcular severidade" aplica regras fixas sobre os tickets de cada
problema:

| Severidade | Regra |
|---|---|
| Alta | menção jurídica **ou** aluno pagante sem acesso **ou** problema financeiro (cobrança, estorno, reembolso, cobrança indevida ou duplicada) **ou** recorrência de 3 semanas ou mais |
| Média | segunda semana de recorrência **ou** 10 tickets ou mais |
| Baixa | demais casos |

A prioridade é a ordem de um *score*: quantidade × (1 + 0,5 × (recorrência − 1)) × peso, com peso 3 para
jurídico, 2,5 para pagante sem acesso ou financeiro e 1 para os demais. "Pagante sem acesso" exige os dois
sinais no mesmo texto (pagamento e bloqueio de acesso).

### Consolidação e validação

O "Diagnóstico final" junta dataset, saídas dos agentes e severidade num único objeto. Toda lista de tickets
citada por um agente é filtrada contra os tickets que realmente existem na semana: número inventado não chega ao
relatório.

### Persistência idempotente

Uma única consulta com CTEs grava o relatório com `INSERT … ON CONFLICT (semana_inicio, semana_fim) DO UPDATE`,
atualiza o catálogo de problemas (incrementando "semanas vistas" só quando a semana é nova), grava a ocorrência
de cada problema no relatório (quantidade, severidade, score, sinais, tickets) e registra o churn da semana,
todos com upsert pela chave natural. Rerodar a mesma semana sobrescreve.

### HTML → PDF sem serviço extra

| Passo | Como |
|---|---|
| 1 | upload multipart do HTML no Drive com conversão para Google Doc |
| 2 | ajuste das margens pela API do Docs (a conversão impõe 2,5 cm; se faltar o escopo, o fluxo segue com a margem padrão) |
| 3 | exportação do Doc como PDF |
| 4 | PDF para a pasta de versões finais no Drive; o link vai para o registro da semana |
| 5 | o bot entra no canal do Slack (idempotente) e faz uma segunda exportação, porque os nós de Drive e Postgres não repassam o binário adiante |
| 6 | upload do PDF no Slack com comentário: período, total de tickets, pontos graves e link do Drive |
| 7 | o Doc temporário é apagado |

## Decisões de design

| Decisão | Motivo |
|---|---|
| Números em código, interpretação em IA | totais, séries e variações precisam ser exatos e reproduzíveis |
| Severidade por regra | a mesma situação recebe a mesma severidade toda semana; o critério é explicável para a gestão |
| Catálogo de chaves estáveis | permite medir recorrência entre semanas, o que um LLM sem memória não faz |
| Quatro agentes com papéis estreitos, incluindo um revisor | resultados melhores e verificáveis do que um prompt único longo |
| Contexto da semana anterior | o relatório comenta continuidade ("o problema X segue pela terceira semana") |
| Dado pessoal fica no n8n | conformidade com a LGPD: o modelo recebe só o necessário |
| PDF via Google Docs | nenhum serviço de renderização a mais para manter |
