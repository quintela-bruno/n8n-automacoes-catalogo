# 09 — Decisões e aprendizados

## 1. Decisões que se repetem (ADRs resumidos)

### ADR-01 — Número em código, interpretação em IA
- **Contexto:** relatórios e alertas precisam de números exatos e de critérios explicáveis.
- **Decisão:** totais, séries, razões, severidade e decisão de alertar ficam em nós de código; o modelo de
  linguagem descreve, classifica e resume.
- **Consequência:** a mesma entrada gera a mesma severidade e o mesmo alerta; a IA não inventa número.

### ADR-02 — Saída estruturada sempre
- **Contexto:** o passo seguinte de cada fluxo lê campos, não texto livre.
- **Decisão:** Structured Output Parser nos agentes LangChain e `response_format` JSON nas chamadas HTTP diretas.
- **Consequência:** falha de formato vira erro tratável ("leitura da IA inválida"), com fallback.

### ADR-03 — Falha isolada por item
- **Contexto:** fluxos que percorrem listas (sites, páginas, cursos, workflows) não podem parar no primeiro erro.
- **Decisão:** loop de um item por vez, `onError` que segue o fluxo, classificação do erro e ramo "deu certo?".
- **Consequência:** o resumo final lista o que deu certo e o que falhou, com motivo.

### ADR-04 — Estado no lugar mais simples que resolve
- **Contexto:** cada fluxo precisa lembrar algo da execução anterior.
- **Decisão:** Data Table do n8n para histórico simples, static data para cooldown, Postgres quando o histórico
  precisa de consulta, catálogo e upsert, planilha quando o time de negócio precisa ver e editar.
- **Consequência:** nenhum banco novo só para um monitor; Postgres só onde agrega.

### ADR-05 — Gravar antes de apagar
- **Contexto:** bases consultadas em produção por agentes de atendimento.
- **Decisão:** toda recarga insere a versão nova e só então apaga a anterior, condicionada à existência da nova.
- **Consequência:** a base nunca fica vazia; planilha vazia não destrói nada.

### ADR-06 — Silêncio por padrão
- **Contexto:** canais de Slack com mensagens diárias sem novidade deixam de ser lidos.
- **Decisão:** monitores só falam quando há mudança, incidente ou falha.
- **Consequência:** cada mensagem pede uma ação.

## 2. Desafios e riscos tratados

Registrados nas notas e nos comentários dos próprios fluxos.

| Desafio ou risco | Fluxo | Solução |
|---|---|---|
| Serviços administrativos (cadastro, prazo, liberação) sobem por sazonalidade sem indicar falha técnica | incidentes | whitelist de 28 serviços de falha técnica aplicada na própria consulta, que concentra o filtro semântico |
| Janela de 3 h com gatilho a cada 30 min veria o mesmo incidente várias vezes | incidentes | cooldown de 3 h por serviço em static data |
| Static data só persiste em execução de produção: em teste manual o cooldown não grava | incidentes | comportamento documentado na nota do fluxo |
| Risco de a IA "copiar" a descrição do dia anterior | concorrentes | leitura e comparação em duas chamadas separadas |
| Desconto e cupom escritos só dentro do banner, fora dos campos estruturados | concorrentes | extração por expressão regular do texto do banner e mescla sem duplicar |
| Contadores e datas fariam a página "mudar" todo dia | concorrentes | números mascarados e filtro de ruído no diff |
| Roleta de cupom e banner de cookies cobriam o print | screenshot e concorrentes | script injetado que esconde overlays fixos ≥ 40% da tela e continua vigiando; espera calibrada (a roleta abre em cerca de 13 s) |
| Página de bloqueio do WAF no lugar da landing | screenshot | descarte de resposta com HTTP ≥ 400, com motivo no placar |
| O template da comunidade fazia commit a cada execução, mesmo sem mudança | backup | comparação do conteúdo remoto antes do commit |
| Cinco paráfrases da mesma pergunta ocupavam todo o `top_k` | RAG | um documento por resposta, com as variações no texto embeddado |
| Apagar antes de inserir deixaria a base vazia durante a carga | RAG | gravar antes, apagar depois, com `EXISTS` |
| Nomes de curso com vírgula na consulta parametrizada (o nó separa parâmetros por vírgula) | RAG | parâmetros enviados como um único JSON |
| Risco de um agente citar ticket inexistente | diagnóstico | filtro de toda referência contra o dataset da semana |
| Os nós de Drive e Postgres não repassam o binário do PDF adiante | diagnóstico | segunda exportação do PDF imediatamente antes do upload no Slack |
| O upload no Slack exige o bot como membro do canal | diagnóstico | chamada idempotente para entrar no canal antes do upload |
| A conversão para Google Docs impunha margens largas | diagnóstico | ajuste de margens pela API do Docs, com fallback se faltar escopo |

## 3. Lições

1. **O valor de um monitor está no que ele não manda.** Cada mensagem dos monitores corresponde a algo que pede
   ação; dia sem novidade não gera ruído.
2. **Gate barato antes de IA cara.** O monitor de incidentes foi desenhado para que execução sem suspeita termine
   antes do modelo. O custo de IA acompanha a quantidade de suspeitas, não a de execuções.
3. **Fallback determinístico mantém o fluxo útil quando o modelo não responde.** O monitor de concorrentes continua
   avisando mudança de preço mesmo sem resposta do modelo.
4. **RAG em produção é engenharia de carga, não de embedding.** As travas por curso, o teto de exclusão e a
   ordem gravar-apagar protegem contra as falhas que importam: agente respondendo "não encontrei" ou com dado
   de outro curso.
5. **Dado pessoal não precisa ir para o modelo.** Cruzar por e-mail dentro do n8n e mandar só agregados resolveu
   o diagnóstico de churn sem expor aluno.
6. **Documentar dentro do fluxo.** Notas numeradas por etapa, com o porquê de cada decisão, deixaram os fluxos
   operáveis por quem não os construiu.
7. **Construir com IA exige critério de aceitação explícito.** Os fluxos foram criados e editados com um
   assistente via MCP; as regras de estrutura, idempotência e travas ficaram registradas nas notas de cada
   fluxo, onde servem de contrato para a próxima edição.

## 4. Próximos passos

| Item | Motivo |
|---|---|
| Estender o error workflow central aos dois fluxos mais novos | camada adicional ao tratamento de erro que eles já fazem no próprio loop |
| Promover os fluxos em validação (incidentes, diagnóstico, newsletter) | já ativos; o passo seguinte é a marcação e o destino definitivo |
| Métrica de custo de IA por fluxo | acompanhar tokens por execução, principalmente nos agentes |
| Testes de regressão com execuções fixadas | travar o comportamento de diffs e regras antes de cada mudança |
