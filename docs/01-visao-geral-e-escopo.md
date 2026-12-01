# 01 — Visão geral e escopo

## Contexto

A empresa mantém uma instância de produção do n8n usada pelo time de dados e por outras áreas (marketing,
atendimento, vendas, operação acadêmica). A infraestrutura dessa instância está descrita em
`n8n-queue-mode-eks` neste portfólio. Este repositório documenta **os fluxos** que o Bruno construiu e mantém nela.

O retrato vem de uma exportação feita em **novembro de 2026**, pelo servidor MCP do próprio n8n, da
versão ativa de cada fluxo publicado para MCP. Naquele momento a instância tinha 34 fluxos ativos; 14 estavam
publicados para MCP e foram exportados. Destes:

- 2 são o fluxo de anonimização LGPD, documentado em `n8n-lgpd-anonimizacao`;
- 2 são os fluxos de postagem automática no blog, documentados em `n8n-blog-postagem-automatica`;
- **10 são o objeto deste catálogo**.

## Problema comum

Cada fluxo nasceu de uma tarefa manual, repetitiva ou impossível de fazer na frequência necessária:

| Tarefa antes | Fluxo |
|---|---|
| Abrir os sites de concorrentes todo dia, tirar print e anotar o que mudou na oferta | monitor de concorrentes |
| Tirar print diário das páginas da própria empresa para histórico de campanhas | screenshot das landing pages |
| Perceber uma falha de plataforma só quando o volume de reclamações já é grande | monitor de incidentes por tickets |
| Ler centenas de tickets por semana para montar um relatório de problemas e cancelamentos | diagnóstico semanal do suporte |
| Manter a base de conhecimento dos agentes de IA de atendimento sincronizada com planilhas e PDFs de curso | carga do RAG |
| Responder leads de pós-graduação no WhatsApp com informação correta de curso, preço e cupom | agente de vendas AndreIA |
| Acompanhar comunicados do Inep e do governo sobre o Enem | notícias do Enem |
| Montar e agendar a newsletter a partir dos artigos do blog | newsletter |
| Versionar todos os fluxos fora da instância, com histórico de cada mudança | backup de workflows no GitHub |

## Objetivos

- Automatizar tarefas recorrentes de inteligência competitiva, suporte, conteúdo e atendimento.
- Usar IA generativa onde ela agrega (ler imagem, resumir, classificar, conversar) e regras determinísticas
  onde o resultado precisa ser auditável (severidade, decisão de alertar, travas de carga).
- Falhar de forma visível e isolada: um item com erro não derruba os outros, e falhas chegam ao Slack.
- Ser operável por quem não é engenheiro: configuração num único nó, documentação dentro do próprio fluxo.

## Público

| Quem | O que recebe |
|---|---|
| Marketing e inteligência competitiva | alertas de mudança de oferta dos concorrentes; prints diários das páginas da empresa; notícias do Enem |
| Atendimento e operação acadêmica | alerta de incidente técnico; diagnóstico semanal em PDF |
| Leads de pós-graduação | atendimento conversacional no WhatsApp |
| Time de dados | bases vetoriais atualizadas; backup dos fluxos |
| Assinantes da newsletter | e-mail agendado com os melhores artigos do blog |

## Escopo

**Dentro:** os 10 fluxos listados em [03](03-catalogo.md), seus padrões de arquitetura ([02](02-arquitetura.md))
e o detalhamento de quatro deles ([10](10-monitor-concorrentes-lp.md) a [13](13-rag-base-de-conhecimento.md)).

**Fora:** a infraestrutura da instância (`n8n-queue-mode-eks`), os fluxos LGPD e de blog (pastas próprias), os
fluxos de outras pessoas da instância e o código das aplicações que consomem as bases vetoriais.

## Requisitos transversais

| Requisito | Como aparece nos fluxos |
|---|---|
| Idempotência | reexecutar não duplica: upsert por chave, deduplicação por link, comparação antes de commit, cooldown por serviço |
| Isolamento de falha | loops de um item por vez, `onError` que segue o fluxo, ramo "deu certo?" antes de seguir |
| Silêncio por padrão | só há mensagem quando há algo a dizer (mudança, incidente, falha) |
| Dados pessoais fora do LLM | e-mails e identificadores de alunos nunca entram em payload de modelo |
| Configuração explícita | um nó de configuração no início de cada fluxo |
| Rastreabilidade | histórico em Data Table, Postgres ou planilha; prints e PDFs no Drive |
