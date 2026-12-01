# 13 — Carga do RAG da base de conhecimento

## Objetivo

Manter atualizadas as bases vetoriais consultadas pelos agentes de atendimento com IA: os de pré-vestibular do
DescoFlow (plataforma de atendimento omnichannel, ver `descoflow-atendimento-omnichannel-ia` neste portfólio) e
a AndreIA, agente de vendas de pós-graduação ([03 §2.2](03-catalogo.md)). As fontes são planilhas mantidas
pelos times de negócio e os PDFs de plano de curso.

O problema central de uma carga de RAG em produção não é gerar embeddings, é **não quebrar o agente durante a
carga**: base vazia por alguns segundos, planilha com aba renomeada, PDF trocado por engano. Este fluxo foi
desenhado em torno disso.

## Resumo

| Item | Valor |
|---|---|
| Gatilhos | 4 ramos independentes, cada um com gatilho manual e webhook (chamado por um menu na própria planilha) |
| Bases | 4 tabelas com pgvector no banco do DescoFlow: catálogo de cursos, duração de cursos, FAQ (pré-vestibular) e cursos de pós-graduação |
| Embeddings | OpenAI `text-embedding-3-small`, 1536 dimensões, lote de 100 |
| Fragmentação | um documento por linha ou por trecho montado, sem divisão automática (divisor em 8000 caracteres, sem sobreposição) |
| Volume de pós-graduação | 61 cursos: 61 fichas, 61 "sobre", 61 ementas completas, 61 avaliações e cerca de 760 trechos de disciplina |
| Nós | 55 funcionais + 4 notas |

## Fluxo

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph R1["Ramos 1 a 3 — pré-vestibular   "]
        direction TB
        M1["Manual ou webhook"] --> C1["Marcar carga<br/>timestamp"]
        C1 --> S1["Ler aba da planilha"]
        S1 --> T1["Montar texto<br/>1 documento por linha"]
        T1 --> L1{"Um por vez"}
        L1 -->|"item"| V1["Gravar no pgvector"]
        V1 --> L1
        L1 -->|"fim"| D1["Apagar carga anterior<br/>só se a nova existe"]
    end

    subgraph R4["Ramo 4 — pós-graduação   "]
        direction TB
        M4["Manual ou webhook"] --> C4["Marcar carga"]
        C4 --> S4["Ler aba de cursos"]
        S4 --> VAL["Validar planilha<br/>colunas obrigatórias"]
        VAL --> L4{"Um curso por vez"}
        L4 -->|"curso"| PDF["Baixar PDF do curso<br/>3 tentativas"]
        PDF --> EX["Extrair texto<br/>uma string por página"]
        EX --> CH["Montar trechos<br/>ficha, sobre, disciplinas,<br/>ementa, avaliação"]
        CH --> TR{"Curso bloqueado<br/>por alguma trava?"}
        TR -->|"sim"| KEEP["Mantém a versão anterior<br/>registra o motivo"]
        TR -->|"não"| INS["Gravar trechos novos"]
        INS --> DEL["Apagar versão anterior<br/>deste curso"]
        KEEP --> L4
        DEL --> L4
        L4 -->|"fim"| REL["Relatório da carga"]
        REL --> ORF["Apagar cursos fora da planilha<br/>com teto"]
        ORF --> CHK["Conferir base<br/>contagem por tipo"]
        CHK --> RES["Resultado<br/>carregados, barrados e por quê"]
    end
    class M1,M4 canal
    class C1,T1,L1,D1,C4,VAL,L4,EX,CH app
    class S1,V1,S4,INS,DEL,ORF dados
    class KEEP,REL,CHK,RES obs
    class PDF ext
    class TR destaque
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
    style R1 fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style R4 fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
```

## Ramos de pré-vestibular

| Ramo | Fonte | Montagem |
|---|---|---|
| 1 — Catálogo | aba de informações dos cursos | um trecho por curso, com o nome do curso na primeira linha |
| 2 — Duração | aba de duração | separada do catálogo de propósito: é o campo que muda com mais frequência, e recarregá-lo não mexe no resto |
| 3 — FAQ | aba de perguntas e respostas | **colapso de paráfrases** (abaixo) |

**Colapso de paráfrases no FAQ.** A planilha traz, de propósito, várias formas de perguntar a mesma coisa (até
5 variações com resposta idêntica), para o retrieval casar com o jeito que o lead fala. Como linhas separadas,
um `top_k = 5` devolveria cinco vezes a mesma resposta e gastaria todos os slots. O fluxo agrupa por resposta e
gera **um documento por resposta**, com a pergunta principal e as variações dentro do texto embeddado: o vetor
cobre todas as formas de perguntar. 123 linhas viram cerca de 105 documentos. Se a aba vier vazia, o fluxo
falha com mensagem explícita.

## Ramo de pós-graduação

### Montagem dos trechos

Para cada curso: baixa o PDF do plano de curso (link numa coluna da planilha), extrai o texto com *Join Pages*
desligado (uma string por página) e monta trechos de cinco tipos: ficha, sobre, disciplina (um por disciplina),
ementa completa e avaliação. A normalização trata ligaduras de PDF, marcadores de lista e espaços.

O agente que consome a base recebe **só o texto** do trecho, não os metadados. Por isso todo trecho começa com
um cabeçalho dizendo de que curso ele é. Os metadados (`carga`, chave do curso, tipo, versão do montador) servem
para recarga, deduplicação e auditoria.

O nome curto do curso segue a mesma grafia da aba de preços (é como o agente de vendas escreve o curso); uma
coluna opcional permite sobrepor esse nome quando a regra automática não bate.

### Travas por curso

O curso **não** é gravado, e a versão anterior dele permanece na base, se:

| Trava | O que pega |
|---|---|
| capa de outro curso | PDF trocado por engano |
| soma das cargas horárias das disciplinas ≠ carga horária do curso | PDF desatualizado ou extração incompleta |
| menos de 5 disciplinas | extração quebrada |
| WhatsApp ou e-mail de outro canal no texto | contato de atendimento que não é o do canal de vendas |
| PDF que não baixou ou não abriu | link quebrado, permissão |
| trecho com mais de 8000 caracteres | estrutura inesperada que viraria um vetor ruim |

### Gravar antes, apagar depois

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
sequenceDiagram
    autonumber
    box rgb(220,252,231) n8n
        participant F as Fluxo
    end
    box rgb(254,243,199) Banco vetorial
        participant DB as pgvector
    end

    F->>DB: grava os trechos novos do curso (carga = agora)
    Note over DB: a base tem as duas versões por um instante, nunca nenhuma
    F->>DB: apaga trechos do mesmo curso com carga diferente, SE existir trecho da carga atual
    Note over F,DB: se nada foi gravado, o DELETE não apaga nada
```

O mesmo princípio vale nos ramos de pré-vestibular: apagar antes de inserir deixaria a base vazia durante a
carga, e um lead que perguntasse nesse intervalo ouviria "não encontrei essa informação". A cláusula `EXISTS`
é a trava contra planilha vazia: se a aba voltar sem linhas (renomeada ou sem permissão), nada é inserido com
a carga nova e o `DELETE` vira no-op.

### Limpeza de cursos que saíram

Ao fim da carga, cursos presentes na base e ausentes da planilha são apagados, com três travas:

1. só com a lista completa de cursos desta execução;
2. nunca com a lista vazia;
3. no máximo o maior entre 3 cursos e 20% dos cursos da base por execução. Acima disso é mais provável a
   planilha estar errada do que tantos cursos terem sido descontinuados, e **nada** é apagado.

### Conferência e relatório

Uma consulta final conta trechos e cursos por tipo e quantos são desta carga. O nó "Resultado" diz o que foi
carregado, o que foi barrado e por quê. A nota do fluxo registra os números esperados com a planilha correta
(61 de cada tipo de curso e cerca de 760 disciplinas).

## Detalhes de robustez

| Detalhe | Por quê |
|---|---|
| Modelo de embedding fixo (`text-embedding-3-small`) | trocar o modelo gera vetores incompatíveis com os já gravados: a busca devolve resultado sem sentido e nenhum erro aparece |
| *Join Pages* desligado | o montador depende de saber onde cada página começa |
| Divisor em 8000 caracteres sem sobreposição | cada trecho é montado à mão; o divisor não deve cortar nada |
| Parâmetros do Postgres passados como um JSON | o nó Postgres do n8n separa parâmetros por vírgula, e há curso com vírgula no nome |
| Colunas obrigatórias validadas antes de tudo | parar no início não apaga nada; a limpeza só roda no fim |
| Ramos independentes | recarregar a duração não toca no catálogo nem no FAQ; o ramo de pós não dispara nada do pré-vestibular |
| Aviso na nota do fluxo | rodar o ramo de pós troca a base que a AndreIA consulta em produção |

## Decisões de design

| Decisão | Motivo |
|---|---|
| Planilha como fonte de verdade, com botão de recarga | os times de negócio atualizam conteúdo sem depender de engenharia |
| Documento montado à mão em vez de divisão automática | cada trecho é uma unidade de sentido (um curso, uma disciplina, uma resposta) |
| Substituição por curso, não da base inteira | um PDF ruim afeta só aquele curso, e ainda assim mantém a versão anterior |
| Teto de exclusão por execução | protege contra o erro mais destrutivo: uma planilha truncada apagando a base |
