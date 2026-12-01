# 03 — Catálogo de fluxos

Retrato de novembro de 2026. Contagem de nós sem as notas adesivas. "Em validação" indica fluxo ativo
marcado na instância como teste ou teste em produção.

## 1. Visão geral

| Fluxo | Área | Gatilho | Nós | IA | Situação | Detalhe |
|---|---|---|---|---|---|---|
| Monitor de landing pages de concorrentes | marketing / inteligência competitiva | diário, 08:30 | 24 | OpenAI com visão (2 etapas) | ativo | [10](10-monitor-concorrentes-lp.md) |
| Monitor de incidentes por tickets de falha técnica | atendimento / plataforma | a cada 30 min | 16 | agente gpt-5-mini (só descreve) | em validação | [11](11-monitor-incidentes-tickets.md) |
| Diagnóstico semanal do suporte (pré-vestibular) | atendimento / produto | segunda-feira, 06:00 | 34 | 4 agentes gpt-5 | em validação | [12](12-diagnostico-semanal-suporte.md) |
| Carga do RAG da base de conhecimento | atendimento com IA | manual ou webhook (menu da planilha) | 55 | embeddings OpenAI | produção | [13](13-rag-base-de-conhecimento.md) |
| Screenshot das landing pages da empresa | marketing | diário, 08:15 | 13 | — | produção | §2.1 |
| Agente de vendas de pós-graduação (AndreIA) | vendas | webhook por mensagem | 56 | agentes OpenAI/Gemini com ferramentas e RAG | produção | §2.2 |
| Notícias do Enem (Inep e governo) | marketing / conteúdo | a cada 30 min e horários fixos | 34 | — | ativo | §2.3 |
| Newsletter | marketing / CRM | diário, 10:51 | 39 | agente editor-chefe com subagentes via MCP | em validação | §2.4 |
| Backup de workflows no GitHub (2 cópias) | time de dados | 12:00 e 23:01 | 16 cada | — | produção | §2.5 |

**Fluxos com pasta própria neste portfólio** (citados só para referência):

- Anonimização LGPD (duas versões ativas) — ver `n8n-lgpd-anonimizacao`.
- Postagem automática e postagem educacional no blog — ver `n8n-blog-postagem-automatica`. O fluxo de notícias
  do Enem (§2.3) alimenta a postagem educacional por webhook.

## 2. Fluxos não detalhados em documento próprio

### 2.1 Screenshot das landing pages da empresa

**Objetivo.** Guardar um print diário de página inteira das principais landing pages da empresa (oito páginas:
home, graduação, pós-graduação, Enem, redação, cursos livres, conteúdos gratuitos e medicina), criando um
histórico visual de campanhas.

**Etapas.**

1. Agendamento às 08:15 (ou manual) → nó de configuração com a lista de páginas e a pasta de destino de cada uma.
2. Loop de uma página por vez.
3. Pedido ao **Firecrawl** com uma sequência de ações no navegador: espera 2 s, injeta um script que esconde a
   roleta de cupom, o banner de cookies e qualquer overlay fixo que cubra 40% ou mais da tela (e continua
   vigiando com um `MutationObserver`), rola até o fim para disparar o lazy-load, espera 15 s (a roleta abre em
   cerca de 13 s), volta ao topo e tira o print de página inteira.
4. Validação: descarta o print se a página respondeu HTTP ≥ 400 (página de bloqueio do WAF, não a landing) e
   traduz erros do Firecrawl em motivos legíveis (créditos esgotados, limite de requisições, timeout, chave
   inválida).
5. Baixa o PNG, sobe no Drive com o nome `AAAAMMDD_<página>` e volta ao loop.
6. No fim, um placar no Slack: "8/8 OK" ou "N de 8 falharam", com link para cada print e o motivo de cada falha.

**Decisões.** Custo previsível (consumo fixo do Firecrawl por página); retentativa em 2 tentativas com
5 s de espera; erro numa página não derruba as outras; o placar diário é enviado mesmo sem falha, porque a
ausência de print também precisa ser vista.

### 2.2 Agente de vendas de pós-graduação (AndreIA)

**Objetivo.** Responder leads de pós-graduação no WhatsApp com informações de cursos, preços, combos e cupons,
como uma consultora de vendas, integrada à plataforma SaaS de atendimento usada pela empresa.

**Etapas.**

1. **Webhook** recebe cada mensagem da plataforma de atendimento. Um `If` descarta chamadas de origem não
   reconhecida antes de seguir.
2. Nó de variáveis iniciais: mensagem, sessão, canal, contato e o prompt de sistema (persona e regras).
3. Filtro de números de teste internacionais (prefixo de numeração fictícia): encerra a conversa na hora.
4. **Agente principal** (seletor de modelo OpenAI gpt-5-mini / Gemini) com:
   - memória em PostgreSQL por sessão (janela de 20 mensagens);
   - ferramenta de busca vetorial em pgvector (top 5) sobre a base de cursos (disciplinas, carga horária,
     método, avaliação, microcertificados), alimentada pela carga do RAG ([13](13-rag-base-de-conhecimento.md));
   - ferramentas de planilha: informações de curso, cupons ativos, FAQ, cursos livres e checkout da campanha
     vigente;
   - sub-fluxo de consulta ao Mixpanel;
   - ferramenta *Think* para revisar a resposta antes de enviar.
5. Se o agente principal falhar (saída de erro do nó), um **segundo agente** com as mesmas regras, as
   ferramentas essenciais (base vetorial, cursos, combos, cupons) e outro modelo assume. As duas saídas convergem num `Merge`.
6. Pós-processamento: extrai o texto da saída do modelo, normaliza quebras de linha e listas.
7. Envio da resposta pela API da plataforma de atendimento, com retentativa.

**Decisões.** Redundância de modelo no caminho do cliente; dados que mudam com frequência (preço, cupom,
campanha) ficam em planilhas consultadas como ferramenta, e não no prompt, para o time comercial atualizar
sem mexer no fluxo; campanhas promocionais são ligadas trocando o bloco de prompt e a ferramenta de checkout,
com instruções de ida e volta documentadas numa nota do fluxo.

### 2.3 Notícias do Enem (Inep e governo)

**Objetivo.** Avisar o time de marketing e conteúdo sobre comunicados oficiais relacionados ao Enem assim que
são publicados, e alimentar a geração de posts educacionais.

**Três monitores no mesmo fluxo.**

| Fonte | Frequência | Extração | Saída |
|---|---|---|---|
| Portal de notícias do governo federal | a cada 30 min | HTML parseado por expressão regular (título, link, data, descrição) | Slack + planilha |
| Página de notícias do Inep | a cada 30 min | idem | planilha + para cada notícia nova: leitura completa da página pelo Apify (crawler Playwright, saída em Markdown) e envio por webhook ao fluxo de postagem educacional do blog |
| Perfil oficial do Inep no Instagram | 9 horários nos dias úteis, 3 nos fins de semana | scraper de Instagram do Apify (último post) | Slack com bloco de imagem + planilha |

**Idempotência.** Cada ramo lê a planilha de itens já vistos, junta com o resultado novo e filtra por link;
só o que é novo segue. Sem novidade, o fluxo devolve um item vazio e para no `If`.

### 2.4 Newsletter

**Objetivo.** Montar a newsletter a partir dos melhores artigos recentes do blog e agendar o envio por e-mail.

**Etapas.**

1. Lê a planilha de artigos e filtra: publicados nos últimos 30 dias, já usados no blog, ainda não usados na
   newsletter e com nota de qualidade ≥ 5.
2. Ordena por nota e data, pega os 5 primeiros e exige no mínimo 3 (abaixo disso, falha de propósito).
3. **Agente editor-chefe** (seletor OpenAI/Gemini, memória curta) orquestra subagentes expostos por um servidor
   MCP do próprio n8n: curadoria, headline, corpo e imagens (com validação de 5 itens e campos obrigatórios),
   CTA, HTML e formatação do título. A saída é um JSON com título, HTML e texto.
4. Salva o HTML no Drive e marca os artigos como usados na planilha.
5. Para cada destinatário configurado: monta o payload da campanha (identificador
   `<unidade>_<campanha>_crm_<data>`, horário de Brasília convertido para UTC), grava o JSON em um bucket S3 de
   campanhas pendentes e cria um agendamento único no **EventBridge Scheduler** (`at(...)`, com `ClientToken`
   para idempotência) que aciona uma função de envio por SES.

**Situação.** Em validação: os destinatários configurados são internos.

**Decisão de destaque.** O n8n não envia o e-mail: ele prepara a campanha e agenda. O envio fica com um serviço
serverless da AWS, que garante o horário mesmo se a instância do n8n estiver ocupada ou fora do ar no momento.

### 2.5 Backup de workflows no GitHub

**Objetivo.** Versionar todos os workflows da instância em repositório Git privado.

**Etapas.**

1. Agendamento às 12:00 e às 23:01 (ou manual) → data e hora formatadas para a mensagem de commit.
2. Lista os arquivos já existentes no repositório.
3. Busca todos os workflows pela API do n8n (3 tentativas, para o fluxo se falhar).
4. Converte cada workflow em arquivo JSON e percorre um por vez.
5. Se o arquivo não existe, cria. Se existe, **lê o conteúdo atual e compara** com o workflow vivo; só faz
   commit se mudou.

**Origem e contribuição.** O esqueleto vem de um template público da comunidade n8n. Foram acrescentadas a
comparação de conteúdo antes do commit (só há commit quando o fluxo mudou de fato), as retentativas e a ligação
com o error workflow. Há duas cópias do fluxo, cada uma apontando para um repositório privado diferente.

**Escopo.** O backup versiona a lógica dos fluxos. As credenciais ficam fora do Git por desenho, criptografadas no
banco da instância, cuja proteção está descrita em `n8n-queue-mode-eks`.
