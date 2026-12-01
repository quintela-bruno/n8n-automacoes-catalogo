# 10 — Monitor de landing pages de concorrentes

## Objetivo

Saber, todo dia de manhã, se três concorrentes do segmento mudaram a oferta em destaque nas suas páginas
principais: preço, parcela, desconto, cupom, campanha, curso em evidência, prazo ou chamada principal. Antes,
isso dependia de alguém abrir os sites, tirar print e comparar de memória.

## Resumo

| Item | Valor |
|---|---|
| Gatilho | agendamento diário às 08:30 (e botão manual) |
| Escopo | 3 concorrentes, configuráveis num nó |
| Nós | 24 funcionais + 7 notas |
| Leitura do site | Firecrawl (navegador real, ações programadas, 2 prints) |
| Comparação | diferença determinística do HTML + IA com visão em duas etapas |
| Modelo | OpenAI `gpt-4.1-mini`, chamado por HTTP com saída JSON |
| Estado | Data Table do n8n com um registro por concorrente por dia |
| Evidência | prints do topo e da página inteira no Google Drive, por concorrente |
| Saída | uma mensagem no Slack **só** quando algum concorrente mudou ou não pôde ser lido |

## Fluxo

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    T["Agendamento 08:30<br/>ou manual"] --> CFG["Config<br/>nome, site e pasta de cada concorrente"]
    CFG --> LOOP{"Loop<br/>um concorrente por vez"}
    LOOP -->|"próximo"| PED["Montar pedido<br/>ações do navegador"]
    PED --> FC["Firecrawl<br/>2 tentativas, timeout 180 s"]
    FC --> extr["Extrair destaque<br/>valida status e prints"]
    extr --> OK{"Leitura OK?"}
    OK -->|"não"| LOOP
    OK -->|"sim"| ANT["Buscar registro anterior<br/>Data Table"]
    ANT --> DIFF["Comparar com anterior<br/>entrou e saiu por categoria"]
    DIFF --> IA1["IA etapa 1: leitura<br/>print + banners de hoje"]
    IA1 --> IA2["IA etapa 2: comparação<br/>leitura de hoje x anterior"]
    IA2 --> VER["Avaliar com IA<br/>veredito ou fallback do HTML"]
    VER --> PR["Prints para o Drive<br/>topo e página inteira"]
    PR --> HIST["Salvar no histórico<br/>Data Table"]
    HIST --> LOOP
    LOOP -->|"fim"| RES["Montar resumo"]
    RES --> AV{"Tem o que avisar?"}
    AV -->|"sim"| SL["Slack"]
    AV -->|"não"| FIM["Sem mensagem"]
    class T canal
    class CFG,LOOP,PED,extr,OK,DIFF,RES,AV app
    class ANT,PR,HIST dados
    class IA1,IA2,VER ia
    class SL,FIM obs
    class FC ext
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
```

## Etapas em detalhe

### ① Configuração e loop

Um nó de código guarda a lista de concorrentes (nome, URL, pasta no Drive). Incluir um concorrente é
acrescentar uma linha e criar a pasta. O loop processa um concorrente por vez: erro em um não afeta os outros.

### ② Leitura do site (Firecrawl)

O pedido ao Firecrawl é uma sequência de ações no navegador remoto:

| Ordem | Ação | Por quê |
|---|---|---|
| 1 | espera 2 s | carregamento inicial |
| 2 | injeta um script "limpa pop-ups" | esconde banners de cookies e consentimento de plataformas comuns por seletor e, por varredura, qualquer diálogo modal ou elemento fixo que cubra 40% ou mais da área visível; um `MutationObserver` e uma varredura a cada segundo pegam pop-ups que aparecem depois |
| 3 | espera 8 s | carrosséis e lazy-load |
| 4 | volta ao topo | o print do destaque precisa começar do início |
| 5 | espera 2 s | estabilizar |
| 6 | injeta o extrator | devolve, em JSON: título da página, textos visíveis do topo, imagens do topo (inclusive `background-image` e pôster de vídeo, com URLs de otimizador de imagem normalizadas para a original), preços, parcelas, percentuais de desconto, cupons e títulos de seção |
| 7 | print do topo (1366 × 900) | evidência do destaque |
| 8 | print da página inteira | evidência completa |

Timeout do pedido de 150 s, proxy automático, timeout HTTP de 180 s, 2 tentativas com 5 s de espera e
`onError` que segue o fluxo.

O nó "Extrair destaque" classifica o resultado: créditos esgotados, limite de requisições, timeout, HTTP ≥ 400
(página de bloqueio), ou resposta sem os dois prints e sem a extração. Qualquer um desses vira "não consegui
ler: motivo" no resumo final; o concorrente seguinte é processado normalmente.

### ③ Comparação determinística

O último registro do concorrente vem da Data Table. A comparação é feita por categoria, como diferença de
conjuntos (o que entrou e o que saiu):

| Categoria | Normalização |
|---|---|
| Preços (inclui parcelas) | parcelas reescritas num formato único |
| Promoções (% e cupons) | cupons prefixados para leitura |
| Textos do destaque | números mascarados, para contadores e datas não contarem como mudança |
| Banners e imagens do topo | comparados pelo nome do arquivo; vídeos ignorados |
| Títulos de seções e cursos | números mascarados |
| Título da página | — |

Um filtro de ruído descarta itens que são só número ou contagem regressiva ("3 dias", "12 h"). O resultado
serve de **pista** para a IA e de **reserva** se a IA falhar.

### ④ IA em duas etapas

A separação é deliberada: se a IA visse o dia anterior enquanto descreve o de hoje, tenderia a repetir a
descrição antiga.

| Etapa | Entrada | Saída |
|---|---|---|
| 1 — Leitura | print do topo em alta resolução, até 6 imagens de banner (as novas primeiro; texturas descartadas), dados extraídos do HTML de hoje | descrição padronizada: campanha, oferta principal, preços e parcelas, descontos e cupons, cursos em destaque, prazos, conteúdo de cada banner (com o texto lido dentro da imagem) |
| 2 — Comparação | leitura de hoje, leitura anterior, diferenças do HTML como pista | `mudou_relevante`, lista de mudanças com tipo, antes e depois, e um resumo |

Entre as duas etapas, uma regra fixa reforça a leitura: descontos, cupons e preços que a IA deixou só no texto
do banner são extraídos por expressão regular e copiados para os campos estruturados, sem duplicar. Assim a
saída é estável de um dia para o outro.

O que conta como mudança relevante está definido na instrução: preço ou parcela, desconto, cupom, campanha,
curso que entrou ou saiu do destaque, prazo de oferta, banner com mensagem nova, chamada principal. Não contam:
depoimentos, fotos e nomes de alunos, contadores, troca de slide.

### ⑤ Veredito e fallback

| Situação | Quem decide |
|---|---|
| Leitura e comparação da IA válidas e existe leitura anterior | a IA (exceto na primeira execução de um concorrente, que nunca gera alerta) |
| IA falhou ou ainda não há leitura anterior | a comparação determinística do passo ③, com a observação "análise de IA indisponível: motivo" |

O detalhe do alerta traz o resumo da IA, cada mudança como "antes → depois" e uma linha com a contagem de sinais
do HTML por categoria.

### ⑥ Persistência e aviso

- Os dois prints vão para a pasta do concorrente no Drive, com nome `AAAAMMDD_<concorrente>_hero` e
  `_pagina`. Falha no upload não interrompe o fluxo.
- A Data Table recebe o registro do dia: concorrente, data, URL, snapshot do HTML extraído, links dos prints,
  se mudou, as diferenças e a leitura da IA. É a base da comparação de amanhã.
- Depois do loop, uma única mensagem no Slack: para cada concorrente que mudou, link do site, print de hoje,
  print anterior com data e o detalhe; os que não mudaram aparecem numa linha; os que falharam, com o motivo.
  Dia sem mudança e sem falha: nenhuma mensagem.

## Decisões de design

| Decisão | Motivo |
|---|---|
| Navegador real (Firecrawl) em vez de requisição HTTP simples | as páginas montam o destaque em JavaScript, com carrossel, lazy-load e pop-ups |
| Extração estruturada no próprio navegador | preços e cupons saem do DOM renderizado, não de HTML cru |
| Diff determinístico **e** IA | o diff é barato e auditável mas ruidoso; a IA entende banner em imagem mas pode falhar; um cobre o outro |
| Duas chamadas de IA, sem histórico na primeira | evita viés de repetir a leitura anterior |
| Data Table do n8n como histórico | estado persistente sem banco externo nem credencial adicional |
| Prints como evidência com link "antes e depois" | quem recebe o alerta confere em segundos |
| Silêncio por padrão | o canal só recebe mensagem quando há ação possível |
