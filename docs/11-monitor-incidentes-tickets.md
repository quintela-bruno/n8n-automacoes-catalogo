# 11 — Monitor de incidentes por tickets de falha técnica

## Objetivo

Detectar uma falha de plataforma (vídeo travando, página que não carrega, erro de servidor, conteúdo
indisponível) pelo aumento anormal de tickets de suporte sobre o mesmo serviço, e avisar o time em minutos, em
vez de esperar alguém perceber o volume.

## Resumo

| Item | Valor |
|---|---|
| Gatilho | a cada 30 minutos |
| Fonte | API REST do sistema de tickets do suporte (paginação por cursor) |
| Janela analisada | últimos 180 minutos |
| Linha de base | mesmo serviço nos últimos 30 dias |
| Regra de alerta | ≥ 4 tickets do mesmo serviço na janela **e** ≥ 3× o normal daquele serviço |
| Silêncio após alerta | 180 minutos por serviço |
| Universo monitorado | 28 serviços que só existem para reportar falha técnica |
| IA | agente `gpt-5-mini` com saída estruturada, só para descrever o problema |
| Saída | mensagem num canal do Slack e mensagem direta para o responsável |
| Nós | 16 funcionais + 6 notas |

## Fluxo

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    T["A cada 30 min"] --> CFG["Config e Filtros<br/>janela, limiares, BU excluída"]
    CFG --> SV["Serviços monitorados<br/>whitelist de 28 serviços"]
    SV --> LBL["Buscar rótulos<br/>categoria e tipo"]
    LBL --> TK["Buscar tickets da janela<br/>paginação por cursor"]
    TK --> REL["Montar relatório<br/>normaliza e resolve rótulos"]
    REL --> CL{"Clusters candidatos<br/>serviço com 4+ tickets?"}
    CL -->|"nenhum"| STOP["Para aqui<br/>sem custo de LLM"]
    CL -->|"um item por cluster"| BL["Baseline do serviço<br/>1 requisição por candidato"]
    BL --> SIG{"Avaliar sinal<br/>razão vs normal e cooldown"}
    SIG -->|"nenhum passa"| STOP
    SIG -->|"suspeitos"| AG["Agente IA<br/>descreve em 1 a 2 frases"]
    AG --> DET{"Problema detectado?"}
    DET -->|"sim"| REG["Registrar alerta<br/>grava cooldown, monta mensagem"]
    REG --> SL1["Slack: canal"]
    REG --> SL2["Slack: mensagem direta"]
    class T canal
    class CFG,SV,REL,CL,DET,REG app
    class AG ia
    class STOP,SL1,SL2 obs
    class LBL,TK,BL ext
    class SIG destaque
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## Etapas em detalhe

### Configuração

Tudo que se ajusta fica num nó:

| Parâmetro | Valor | Observação |
|---|---|---|
| `janela_minutos` | 180 | maior que o intervalo do gatilho de propósito: um incidente se acumula em horas; a sobreposição entre execuções é resolvida pelo cooldown |
| `min_tickets_cluster` | 4 | mínimo de tickets do mesmo serviço na janela |
| `fator_alerta` | 3 | quantas vezes acima do normal daquele serviço |
| `dias_baseline` | 30 | período que define o normal |
| `cooldown_minutos` | 180 | silêncio por serviço depois de alertar |
| `excluir_bu` | uma unidade de negócio | filtro de **exclusão** (não de seleção); aceita lista; vazio = todas; vale na janela e na linha de base |
| filtros de categoria, tipo e assunto | vazios | "texto contido", opcionais |

### Whitelist de serviços

O sistema de tickets classifica cada chamado por serviço. O fluxo monitora só os 28 serviços que existem para
reportar **falha técnica**: aula ou vídeo travando, aba que não carrega, erro de servidor, instabilidade de
acesso, progresso zerado, conteúdo indisponível, divergência entre site e app, e afins.

Ficaram de fora, de propósito, os serviços de cadastro, prazo, liberação de acesso e curadoria de conteúdo. Eles
sobem por sazonalidade sem indicar falha técnica. Os IDs dos serviços vão direto no filtro da consulta, então a API
já devolve só sinal.

### Busca

- Rótulos de categoria e tipo vêm como referência na API; uma consulta separada (167 registros, duas páginas)
  monta o dicionário ID → nome.
- Os tickets da janela vêm com filtros na própria consulta (data de criação, serviço na whitelist, unidade de
  negócio fora da lista de exclusão), paginados por cursor até `remaining = 0`, trazendo assunto e descrição do
  relato.

### Clusters candidatos (gate de custo)

Os tickets da janela são agrupados por serviço. Só passa o serviço com pelo menos 4 tickets. Sem candidato, o
fluxo termina ali: **nenhuma chamada de LLM** na grande maioria das execuções.

### Linha de base

Para cada candidato, uma única requisição conta o mesmo serviço nos últimos 30 dias usando `limit=1`: o par
`count + remaining` da resposta já é o total, sem paginar.

### Avaliação do sinal

| Grandeza | Cálculo |
|---|---|
| Janelas no período | 30 dias × 24 h × 60 min ÷ 180 min = 240 |
| Normal por janela | (total em 30 dias − tickets da janela atual) ÷ (240 − 1) |
| Razão contra o normal | tickets na janela ÷ normal por janela (999 se o normal for zero) |
| Passa | razão ≥ 3 **e** serviço fora de cooldown |

### Agente de IA

O agente recebe só o necessário: janela, regra aplicada e, por cluster, serviço, quantidade, normal, razão,
horários, unidades de negócio e até 4 exemplos de descrição. Números e links dos tickets **não** vão para o
modelo. A saída estruturada tem três campos: avaliação (1 a 2 frases sobre o que está quebrado), problema
detectado (booleano) e quantidade.

### Alerta

- O cooldown é gravado por serviço no *static data* do workflow, e entradas com mais de 24 h são limpas.
- A mensagem tem formato fixo: bullets, valores em formatação de código, janela no formato curto
  (dia/mês e horário de início e fim), a avaliação do agente e a lista de tickets **uma única vez**, no fim, com o link
  embutido em cada número.
- Envio em dois destinos: o canal do time e uma mensagem direta.

## Decisões de design

| Decisão | Motivo |
|---|---|
| Anomalia relativa ao próprio serviço, não volume absoluto | serviços têm volumes normais muito diferentes |
| Mínimo absoluto de 4 tickets | evita alerta por razão alta sobre base minúscula |
| Whitelist semântica de serviços | separa a sazonalidade dos serviços administrativos do sinal de falha técnica |
| Janela de 3 h com gatilho de 30 min + cooldown | detecta cedo sem repetir o mesmo alerta a cada meia hora |
| LLM só descreve; código decide e formata | a decisão é auditável e os números nunca são inventados |
| Gate antes do LLM | custo de IA só quando há suspeita real |
| Exclusão aplicada também na linha de base | a razão compara grandezas equivalentes |

## Comportamento da plataforma registrado

O *static data* do n8n só persiste em execução de produção (fluxo ativo). Em execução manual, o cooldown é
calculado mas não gravado, e o mesmo alerta pode sair de novo no teste seguinte.
