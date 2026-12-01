<!-- portfolio:topo:inicio -->
<div align="center">

<a href="https://github.com/quintela-bruno"><img src="https://img.shields.io/badge/Portfolio-Bruno%20Quintela-4F46E5?style=flat-square&logo=github&logoColor=white" alt="Portfolio of Bruno Quintela"></a>
<img src="https://img.shields.io/badge/Track%203-Automation%20and%20infrastructure-16A34A?style=flat-square" alt="Track 3: Automation and infrastructure">
<img src="https://img.shields.io/badge/project-12%20of%2018-64748B?style=flat-square" alt="Project 12 of 18">
<a href="https://www.linkedin.com/in/bruno-quintela-ai-automation/"><img src="https://img.shields.io/badge/LinkedIn-Bruno%20Quintela-0A66C2?style=flat-square" alt="LinkedIn of Bruno Quintela"></a>

# ✍️ Blog automático

### Multi-agent content pipeline that keeps dozens of blogs updated every week

🇧🇷 Posts escritos e publicados por IA, com aprovação humana quando é pedido manual

<p>
  <img src="https://cdn.simpleicons.org/n8n" height="40" alt="n8n" title="n8n">&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/npm/@lobehub/icons-static-png@1.75.0/dark/openai.png"><img src="https://cdn.jsdelivr.net/npm/@lobehub/icons-static-png@1.75.0/light/openai.png" height="40" alt="OpenAI" title="OpenAI"></picture>&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/npm/@lobehub/icons-static-png@1.75.0/light/gemini-color.png" height="40" alt="Google Gemini" title="Google Gemini">&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/wordpress/white"><img src="https://cdn.simpleicons.org/wordpress" height="40" alt="WordPress" title="WordPress"></picture>&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/googlesheets" height="40" alt="Google Sheets" title="Google Sheets">&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/googledrive" height="40" alt="Google Drive" title="Google Drive">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/slack/slack-original.svg" height="40" alt="Slack" title="Slack">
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

A multi-agent AI content pipeline built on n8n that keeps dozens of blogs and themed categories (about 60) publishing
several days a week: three posts a day from curated news and an educational round three times a week, plus
on-demand briefs with human approval. It runs for weeks without intervention and without a writing team, and became
an entry point for organic leads. Built at Descomplica, the Brazilian edtech where I work as Lead AI Engineer.

🇧🇷 Pipeline de conteúdo com múltiplos agentes de IA, construído em n8n, que mantém dezenas de blogs e categorias
temáticas (cerca de 60) com posts vários dias por semana: três posts por dia a partir de notícias selecionadas e uma
rodada educacional três vezes por semana, além de pautas sob demanda com aprovação humana. Roda semanas sem
intervenção e sem time de redação, e virou porta de entrada de leads orgânicos. Construído na Descomplica, edtech
onde atuo como Lead AI Engineer.

### The problem · Que problema resolve

Keeping dozens of blog categories alive by hand takes a writing team: picking topics, writing, optimizing for search,
producing a cover image and publishing. Generating at scale with AI brings two risks of its own: repeating the same
topic and inventing facts. The pipeline publishes on a steady cadence, remembers what has already been written in
each category, enforces a strict post contract and forbids fabricated sources.

🇧🇷 Manter dezenas de categorias de blog vivas à mão exige um time de redação: escolher o tema, escrever, otimizar
para buscadores, produzir a imagem de capa e publicar. Gerar em escala com IA traz dois riscos próprios: repetir o
mesmo tema e inventar dados. O pipeline publica com cadência regular, lembra o que já foi escrito em cada categoria,
impõe um contrato rígido de post e proíbe a invenção de fontes.

### How it works · Como funciona

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
  pauta["🗓️ Schedule, news<br/>or brief"] --> tema["🧭 Topic with<br/>anti-repetition"]
  tema --> escreve["🤖 AI agents write<br/>post and cover"]
  escreve --> aprova["👍 Human approval<br/>for briefs"]
  aprova --> publica["🌐 WordPress<br/>publish"]
  class pauta,aprova canal
  class tema,publica app
  class escreve destaque
  classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

An editor-in-chief AI agent orchestrates specialized writing sub-agents (formatting, SEO, headline and body) exposed
through an MCP server. Editorial configuration lives in a spreadsheet: the category tree and the tone prompt for each
branch, adjustable without touching the workflow. Every published post is logged to a history the agent reads before
choosing the next topic. For manual briefs, the requester gets a preview, can approve or ask for up to three
revisions, and receives the link when the post goes live.

🇧🇷 Um agente de IA editor-chefe orquestra sub-agentes especializados de redação (formatação, SEO, headline e corpo)
expostos por um servidor MCP. A configuração editorial fica numa planilha: a árvore de categorias e o prompt de tom de
cada ramo, ajustáveis sem mexer no workflow. Cada post publicado entra num histórico que o agente consulta antes de
escolher o próximo tema. Nas pautas manuais, quem pediu recebe uma prévia, pode aprovar ou pedir até três revisões, e
recebe o link quando o post vai ao ar.

### Results · Resultados

- **3 posts a day** from curated news, with no manual intervention.<br>🇧🇷 **3 posts por dia** a partir de notícias selecionadas, sem intervenção manual.
- **One post per eligible category (about 25) in every educational round**, three times a week; the first round of the new version published 19 posts in one go.<br>🇧🇷 **Um post por categoria elegível (cerca de 25) a cada rodada educacional**, três vezes por semana; a primeira rodada da versão nova publicou 19 posts de uma vez.
- **Dozens of blogs and about 60 themed categories** kept active for weeks without intervention and without a writing team, becoming an entry point for organic leads.<br>🇧🇷 **Dezenas de blogs e cerca de 60 categorias temáticas** mantidos ativos por semanas sem intervenção e sem time de redação, virando porta de entrada de leads orgânicos.
- On-demand briefs with human approval in production since July 2026.<br>🇧🇷 Pautas sob demanda com aprovação humana em produção desde julho de 2026.
- Failures isolated per post: a one-off cover-image failure never stops the remaining posts of the round.<br>🇧🇷 Falhas isoladas por post: uma falha pontual na imagem de capa não interrompe os posts seguintes da rodada.
- **More than 230 automated checks** run before any change to the educational workflow goes live.<br>🇧🇷 **Mais de 230 verificações automáticas** rodam antes de cada mudança no workflow educacional ir ao ar.

### My role · Meu papel

I designed, built and operate the entire pipeline: both n8n workflows, the MCP server of writing agents they call,
and the newsletter pipeline that feeds the news queue and reuses the same agents. I also built the manual-brief path
with in-execution approval, the cover-failure guard, the Node.js build with its offline test suite and the
documentation, using Claude Code as a pair programmer.

🇧🇷 Desenhei, construí e opero o pipeline inteiro: os dois workflows n8n, o servidor MCP de agentes de redação que
eles chamam e o pipeline da newsletter, que alimenta a fila de notícias e reutiliza os mesmos agentes. Também
construí o caminho de pautas manuais com aprovação dentro da execução, a proteção contra falha de capa, o build em
Node.js com a suíte de testes offline e a documentação, usando o Claude Code como par de programação.

### Skills · Habilidades demonstradas

- Multi-agent AI systems (orchestrator and sub-agents over MCP)<br>🇧🇷 Sistemas multiagente de IA (orquestrador e sub-agentes via MCP)
- Prompt engineering and editorial guardrails for LLMs<br>🇧🇷 Engenharia de prompts e guardrails editoriais para LLMs
- Workflow automation with n8n<br>🇧🇷 Automação de workflows com n8n
- API integration (WordPress REST API, ACF)<br>🇧🇷 Integração por API (WordPress REST API, ACF)
- Technical SEO and content operations at scale<br>🇧🇷 SEO técnico e operação de conteúdo em escala
- Human-in-the-loop workflows<br>🇧🇷 Workflows com humano no circuito (human-in-the-loop)
- Fault tolerance and resilience<br>🇧🇷 Tolerância a falhas e resiliência
- Automated testing and reproducible builds<br>🇧🇷 Testes automatizados e builds reprodutíveis
- AI-assisted development (Claude Code)<br>🇧🇷 Desenvolvimento assistido por IA (Claude Code)

### Status · Status

**In production** in November 2026. The technical documentation is based on the August 2026 snapshot of the source
documentation.

🇧🇷 **Em produção** em novembro de 2026. A documentação técnica se baseia no retrato de agosto de 2026 da documentação
de origem.

---

## Technical view · Visão técnica

### Technical summary · Resumo técnico

Two n8n workflows that share the publishing half. The **automatic** workflow (72 nodes, 45 connections) runs on three
daily schedules: it filters articles from the newsletter's spreadsheet (30 days, unused, minimum score), sorts by
score and date, takes one, and hands it to an editor-in-chief agent (`gpt-5-mini` via model selector, Gemini as
fallback, window memory of 20) that orchestrates four editorial sub-agents on an MCP server; it then extracts the JSON
by regex, generates the cover (prompt by an agent with structured output, image on `gemini-2.5-flash-image`), archives
it on Drive and publishes through the WordPress REST API (media, alt text, post, SEO ACF fields, taxonomy), marking
the article as used via `appendOrUpdate`. The **educational** workflow in production (79 nodes, 69 connections) has
three entry points (Mon/Wed/Fri schedule, news webhook and manual brief form) that converge on a `SplitInBatches`
with batch size 1; the agent input combines the branch prompt (inherited by walking up the tree) and the subcategory
prompt, read from a spreadsheet, with the subcategory's history of titles and tags as anti-repetition memory; the
editor-in-chief (`gpt-5.4-mini`, fallback `gemini-2.5-pro`, structured parser) calls two sub-agents; a four-phase
parse enforces the post contract; manual briefs branch into a preview with approval inside the same execution (a
waiting form page), with up to three revisions; the cover is size-checked and the upload has an error output back to
the loop. The production version is generated by a Node.js build from the original export and tested offline with
more than 230 checks.

🇧🇷 Dois workflows n8n que compartilham a metade de publicação. O **automático** (72 nós, 45 conexões) roda em três
agendamentos diários: filtra artigos da planilha da newsletter (30 dias, não usados, nota mínima), ordena por nota e
data, pega um, passa por um agente editor-chefe (`gpt-5-mini` por seletor de modelo, Gemini de reserva, memória de
janela 20) que orquestra quatro sub-agentes de editoria num servidor MCP, extrai o JSON por regex, gera a capa
(prompt por agente com saída estruturada, imagem no `gemini-2.5-flash-image`), arquiva no Drive e publica pela REST
API do WordPress (mídia, alt text, post, ACF de SEO, taxonomia), marcando o artigo como usado por `appendOrUpdate`. O
**educacional** em produção (79 nós, 69 conexões) tem três entradas (agendamento seg/qua/sex, webhook de notícia e
formulário de pauta manual) que convergem num `SplitInBatches` de lote 1; o input do agente combina prompt do ramo
(herdado por subida na árvore) e da subcategoria, lidos de uma planilha, com o histórico de títulos e tags da
subcategoria como memória anti-repetição; o editor-chefe (`gpt-5.4-mini`, reserva `gemini-2.5-pro`, parser
estruturado) chama dois sub-agentes; um parse em quatro fases garante o contrato do post; a pauta manual desvia para
uma prévia com aprovação dentro da mesma execução (página de formulário em espera), com até três revisões; a capa é
conferida por tamanho e o upload tem saída de erro de volta ao laço. A versão em produção é gerada por um build em
Node.js a partir do export original e testada offline com mais de 230 checagens.

### Architecture · Arquitetura completa

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
  subgraph CAN["📥 Inputs   "]
    ag["Schedules<br/>3x a day and Mon, Wed, Fri"]
    wh["News webhook"]
    fo["Manual brief form"]
    pe["Requester<br/>preview and approval"]
    ag ~~~ wh ~~~ fo ~~~ pe
  end
  subgraph WF["⚙️ n8n workflows   "]
    aut["Automatic workflow<br/>news queue, 1 post per run"]
    edu["Educational workflow<br/>1 post per category, batch 1"]
    apr["Preview and approval<br/>up to 3 revisions"]
    pub["Shared publishing half<br/>cover, media, post, ACF, taxonomy"]
    aut ~~~ edu ~~~ apr ~~~ pub
  end
  subgraph IA["🤖 AI agents and models   "]
    ed["Editor-in-chief agents<br/>structured output"]
    mcp["MCP server<br/>writing sub-agents"]
    oai["OpenAI<br/>gpt-5-mini, gpt-5.4-mini"]
    gem["Gemini<br/>text fallback and cover image"]
    ed ~~~ mcp ~~~ oai ~~~ gem
  end
  subgraph DAT["🛢️ Data and state   "]
    sha[("Sheets<br/>article queue, pending briefs")]
    shc[("Sheets<br/>categories, prompts, post history")]
    drv[("Drive<br/>covers")]
    sha ~~~ shc ~~~ drv
  end
  subgraph EXT["🌐 Publishing   "]
    wp["WordPress<br/>REST API and ACF"]
  end
  subgraph SEG["🔐 Security   "]
    cred["n8n credential vault"]
    esc["HTML escaping<br/>in the preview"]
    cred ~~~ esc
  end
  subgraph OBS["🔔 Observability   "]
    slk["Slack<br/>DMs and channels"]
    errw["Instance error workflow<br/>and execution list"]
    slk ~~~ errw
  end
  CAN -->|"triggers and approvals"| WF
  WF -->|"prompts with memory"| IA
  WF <-->|"queue, config, history"| DAT
  WF -->|"publish"| EXT
  WF -.->|"credentials, escaping"| SEG
  WF -->|"notices, failures"| OBS
  class ag,wh,fo,pe canal
  class aut,edu,apr,pub app
  class oai,gem,mcp ia
  class sha,shc,drv dados
  class cred,esc seg
  class slk,errw obs
  class wp ext
  class ed destaque
  style CAN fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
  style WF fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
  style IA fill:#FAF5FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87
  style DAT fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
  style EXT fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
  style SEG fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
  style OBS fill:#F0FDFA,stroke:#0D9488,stroke-width:1.5px,color:#134E4A
  classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
  classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
  classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
  classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
  classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
  classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

### Main pipeline · Pipeline principal

The editorial flow of the educational workflow, from the three entry points to publication, one post at a time.
Manual briefs branch into approval inside the same execution; the automatic workflow runs the same publishing half
starting from the article spreadsheet.

🇧🇷 O fluxo editorial do workflow educacional, das três entradas à publicação, um post por vez. A pauta manual desvia
para a aprovação dentro da mesma execução; o workflow automático percorre a mesma metade de publicação a partir da
planilha de artigos.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
  ag["Schedule<br/>Mon, Wed, Fri"] --> prep
  wh["News<br/>webhook"] --> prep
  fo["Manual brief<br/>form"] --> gate{"Team access<br/>granted?"}
  gate -->|"yes"| prep["Preparation: subcategory history<br/>and inherited branch prompt"]
  prep --> sb["SplitInBatches<br/>one post at a time"]
  sb --> mi["Agent input<br/>prompts and anti-repetition memory"]
  mi --> ed["Editor-in-chief + MCP sub-agents<br/>gpt-5.4-mini, fallback gemini-2.5-pro"]
  ed --> po["4-phase parse<br/>post contract"]
  po --> man{"Manual brief?"}
  man -->|"yes"| apr["Preview and approval<br/>up to 3 revisions"]
  apr -->|"changes requested"| mi
  apr -->|"approved"| capa
  man -->|"no"| capa["Cover: prompt, generation<br/>and size check"]
  capa --> wp["WordPress: media, post,<br/>ACF and categories"]
  wp --> reg["Post history<br/>and Slack notice"]
  reg -->|"next item"| sb
  capa -.->|"upload error"| sb
  class ag,wh,fo,apr canal
  class prep,sb,mi,po,man app
  class capa ia
  class gate seg
  class reg obs
  class wp ext
  class ed destaque
  classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
  classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
  classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
  classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
  classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

### Stack · Stack

| Layer · Camada | Technologies · Tecnologias | Purpose · Para quê |
|---|---|---|
| Orchestration<br>🇧🇷 Orquestração | Self-hosted n8n: Schedule, Webhook, Form Trigger and Form, SplitInBatches, IF, Filter, Sort, Limit, JavaScript Code | Three entry points, sequential loop, approval inside the execution<br>🇧🇷 Três entradas, laço sequencial, aprovação dentro da execução |
| Agents<br>🇧🇷 Agentes | n8n Agent node (LangChain), Model Selector, window memory, Structured Output Parser, MCP client | Editor-in-chief and image-prompt agent<br>🇧🇷 Editor-chefe e agente de prompt de imagem |
| Models<br>🇧🇷 Modelos | OpenAI `gpt-5-mini` and `gpt-5.4-mini`; Gemini `gemini-2.5-pro` (fallback) and `gemini-2.5-flash-image` | Text, automatic fallback and cover<br>🇧🇷 Texto, reserva automática e capa |
| Sub-agents<br>🇧🇷 Sub-agentes | Editorial MCP server on n8n itself | Formatting, SEO, headline and body<br>🇧🇷 Formatação, SEO, headline e corpo |
| Publishing<br>🇧🇷 Publicação | WordPress REST API, ACF | Media, post, SEO and hierarchical taxonomy<br>🇧🇷 Mídia, post, SEO e taxonomia hierárquica |
| State<br>🇧🇷 Estado | Google Sheets | Topic queue, editorial config, anti-repetition memory and pending briefs<br>🇧🇷 Fila de pauta, configuração editorial, memória anti-repetição e pendentes |
| Files<br>🇧🇷 Arquivos | Google Drive; S3 as an asset CDN (manual utility) | Cover archive<br>🇧🇷 Arquivo das capas |
| Communication<br>🇧🇷 Comunicação | Slack | Publication notices, approval link and final link<br>🇧🇷 Avisos de publicação, link de aprovação e link final |
| Engineering<br>🇧🇷 Engenharia | Node.js (build and offline tests), n8n MCP in read-only mode | Workflow generated and tested before going live<br>🇧🇷 Workflow gerado e testado antes de ir ao ar |

### Engineering highlights · Destaques de engenharia

- **Editorial prompt in a spreadsheet, inherited by walking up the tree** → each branch's tone must be adjustable without touching the workflow → filling the prompt at the root is enough for every descendant to inherit it.<br>🇧🇷 **Prompt editorial em planilha, com herança por subida na árvore** → o tom de cada ramo precisa ser ajustável sem tocar no workflow → basta preencher o prompt na raiz para todas as descendentes herdarem.
- **Root-to-leaf ids sent to WordPress** → the post must appear across the whole hierarchy → ids collected in the same pass that resolves prompt inheritance.<br>🇧🇷 **Ids da raiz até a folha enviados ao WordPress** → o post precisa aparecer em toda a hierarquia → uma coleta de ids na mesma passada que resolve a herança de prompt.
- **Anti-repetition memory by core theme and angle tags** → serial generation tends to repeat subjects → each post records its angle, and the agent receives the subcategory's list before choosing the topic.<br>🇧🇷 **Memória anti-repetição por tema central e tags de abordagem** → geração em série tende a repetir assuntos → cada post registra seu enfoque, e o agente recebe a lista da subcategoria antes de escolher o tema.
- **Credibility rule in the prompt** → educational content with an invented source is worse than no content → at least two recognized citations in the body and an explicit ban on fictitious data.<br>🇧🇷 **Regra de credibilidade no prompt** → conteúdo educacional com fonte inventada é pior que nenhum conteúdo → no mínimo duas citações reconhecidas no corpo e proibição explícita de dados fictícios.
- **Four-phase parse with derived fallbacks** → agents sometimes return missing or out-of-bounds fields → publishing never receives invalid JSON.<br>🇧🇷 **Parse em quatro fases com fallbacks derivados** → agentes às vezes devolvem campos faltando ou fora do limite → a publicação nunca recebe JSON inválido.
- **Manual brief as a third entry point into the same loop, routed by origin** → reuse the stable generation and publishing chain → the automatic paths gained one routing node and nothing else.<br>🇧🇷 **Pauta manual como terceira entrada no mesmo laço, com desvio por origem** → reaproveitar a cadeia estável de geração e publicação → os caminhos automáticos ganharam um nó de roteamento e mais nada.
- **Preview before the cover and WordPress** → a rejection should not cost an image generation or create a draft → approving or rejecting leaves no trace outside the execution.<br>🇧🇷 **Prévia antes da capa e do WordPress** → recusa não deve custar geração de imagem nem criar rascunho → aprovar ou recusar não deixa rastro fora da execução.
- **Cover check and an error output back to the loop** → the image model can return a zero-byte file as a success → a one-off failure costs one item, not the list.<br>🇧🇷 **Conferência de capa e saída de erro de volta ao laço** → o modelo de imagem pode devolver um arquivo de zero bytes como sucesso → falha pontual custa um item, não a lista.
- **Build from a fixed base, with form options generated from a snapshot** → Form Trigger fields are static and the production workflow must not be edited by hand → reproducible changes and a controlled diff (52 of 54 original nodes untouched at the manual-brief entry).<br>🇧🇷 **Build a partir de uma base fixa e opções do formulário geradas de um snapshot** → campos do Form Trigger são estáticos e o workflow em produção não deve ser editado à mão → mudanças reprodutíveis e diff controlado (52 de 54 nós originais intactos na entrada da pauta manual).
- **Offline tests with a simulated runtime and topology checks** → data references and form-node positions are the most sensitive points of an n8n workflow → every integration point calibrated in real tests became a check that fails the build.<br>🇧🇷 **Testes offline com o runtime simulado e checagens de topologia** → referência de dados e posição de nós de formulário são os pontos mais sensíveis de um workflow n8n → cada ponto de integração calibrado em teste real virou uma checagem que reprova o build.

### Technical figures · Números técnicos

| Metric · Métrica | Value · Valor |
|---|---|
| Automatic workflow<br>🇧🇷 Workflow automático | 72 nodes (20 notes), 45 connections, 3 active schedules<br>🇧🇷 72 nós (20 notas), 45 conexões, 3 agendamentos ativos |
| Educational workflow in production<br>🇧🇷 Workflow educacional em produção | 79 nodes (15 notes), 69 connections, 3 entry points<br>🇧🇷 79 nós (15 notas), 69 conexões, 3 entradas |
| Build script<br>🇧🇷 Script de build | ~1,400 lines of Node.js<br>🇧🇷 Cerca de 1.400 linhas de Node.js |
| Offline tests<br>🇧🇷 Testes offline | 235 checks plus 10 for the banner removal, in ~800 lines<br>🇧🇷 235 checagens mais 10 da remoção do banner, em cerca de 800 linhas |
| Categories<br>🇧🇷 Categorias | ~60, with 7 roots; 52 selectable in the form<br>🇧🇷 Cerca de 60, com 7 raízes; 52 selecionáveis no formulário |
| Publishing cadence<br>🇧🇷 Cadência de publicação | 3 posts/day from news; educational round Mon, Wed, Fri (~25 posts per round)<br>🇧🇷 3 posts/dia a partir de notícias; rodada educacional seg, qua e sex (cerca de 25 posts por rodada) |
| Prompt inheritance<br>🇧🇷 Herança de prompt | Up to 5 levels; id tree up to 6 levels<br>🇧🇷 Até 5 níveis; árvore de ids até 6 níveis |
| Post contract<br>🇧🇷 Contrato do post | 600+ words; slug 60, excerpt 140, SEO title 60 and description 155 characters<br>🇧🇷 600 palavras ou mais; slug 60, resumo 140, SEO título 60 e descrição 155 caracteres |
| Agents<br>🇧🇷 Agentes | 4 retries every 5 s; MCP client timeout of 100 s; window memory of 20<br>🇧🇷 Retentativa 4 vezes a cada 5 s; cliente MCP com timeout de 100 s; memória de janela 20 |
| Manual brief revisions<br>🇧🇷 Revisões na pauta manual | Up to 3 (4 versions)<br>🇧🇷 Até 3 (4 versões) |
| Approval to publication<br>🇧🇷 Da aprovação à publicação | 2 to 5 minutes<br>🇧🇷 2 a 5 minutos |

### Challenges solved · Desafios resolvidos

- **Fault isolation in a round of ~25 posts.** The image model can return a zero-byte cover as a success, and Drive then answers "resource not found"; with default error handling, one item would stop the loop. Solution: check the size and regenerate once, and route the upload error back to the loop. Result: a failure costs one post, not the rest of the round.<br>🇧🇷 **Isolamento de falha numa rodada de cerca de 25 posts.** O gerador de imagem pode devolver uma capa de zero bytes como sucesso, e o Drive então responde "recurso não encontrado"; com o tratamento de erro padrão, um item pararia o laço. Solução: conferir o tamanho e gerar de novo uma vez, e mandar o erro do upload de volta ao laço. Resultado: uma falha custa um post, não o resto da rodada.
- **Data references along the approval chain.** In n8n, `$json` is the output of the node immediately before, so after a Sheets or Slack node it no longer holds the preview. Solution: an explicit reference to the preview node, with a test that fails on `$json` in those nodes. Result: complete messages and approval screen, guaranteed by the build.<br>🇧🇷 **Referência de dados na cadeia de aprovação.** No n8n, `$json` é a saída do nó imediatamente anterior, então depois de um Sheets ou de um Slack ele já não traz a prévia. Solução: referência explícita ao nó da prévia, com teste que reprova `$json` nesses nós. Resultado: mensagens e tela de aprovação completas, garantidas pelo build.
- **Respond and continue in the same execution.** Form completion nodes end the execution and leave it waiting forever. Fix: no completion node on the success path; approval through the same tab or the Slack link, and the final link by DM. Result: executions finish cleanly and the execution list reflects reality.<br>🇧🇷 **Responder e continuar na mesma execução.** Nós de conclusão de formulário encerram a execução e a deixam em espera eterna. Solução: nenhum nó de conclusão no caminho de sucesso; aprovação pela própria aba ou pelo link do Slack e link final por DM. Resultado: execuções terminam limpas e a lista de execuções reflete a realidade.
- **Safe changes to a live workflow.** The n8n web editor keeps its own copy of the draft, and an open tab can save over changes made through the API. Solution: re-read before every operation, publish only after a confirmed update, and reconcile through an idempotent diff whose second pass returns zero operations. Result: reproducible, verifiable production changes.<br>🇧🇷 **Mudanças seguras num workflow em produção.** O editor web do n8n guarda a própria cópia do rascunho, e uma aba aberta pode salvar por cima de mudanças feitas pela API. Solução: reler antes de cada operação, publicar só depois de uma atualização confirmada e reconciliar por diff idempotente, cuja segunda passada devolve zero operações. Resultado: mudanças em produção reprodutíveis e verificáveis.

## Full documentation · Documentação completa

| Document · Documento | What you will find · O que o especialista encontra |
|---|---|
| [01 — Overview and scope · Visão geral e escopo](docs/01-visao-geral-e-escopo.md) | Context, the two workflows, problem, goals, scope and requirements<br>🇧🇷 Contexto, os dois workflows, problema, objetivos, escopo e requisitos |
| [02 — Architecture · Arquitetura](docs/02-arquitetura.md) | Context, component, sequence (automatic and manual brief) and deployment diagrams; structural decisions<br>🇧🇷 Diagramas de contexto, componentes, sequências (automático e pauta manual) e implantação; decisões estruturais |
| [03 — Features · Funcionalidades](docs/03-funcionalidades.md) | Function catalog by group: inputs, topics, text, cover, publishing, memory, approval and notices<br>🇧🇷 Catálogo de funções por grupo: entradas, pauta, texto, capa, publicação, memória, aprovação e avisos |
| [04 — Data and integrations · Dados e integrações](docs/04-dados-e-integracoes.md) | Spreadsheets and their roles, anti-repetition memory, post contract, WordPress, models, MCP server and volume<br>🇧🇷 Planilhas e seus papéis, memória anti-repetição, contrato do post, WordPress, modelos, servidor MCP e volume |
| [05 — Infrastructure and deployment · Infraestrutura e deploy](docs/05-infraestrutura-e-deploy.md) | Hosting, build and publishing pipeline, draft and active version, manual-brief cutover and safe ways to test<br>🇧🇷 Hospedagem, pipeline de build e publicação, rascunho e versão ativa, virada da pauta manual e formas seguras de testar |
| [06 — Security and privacy · Segurança e privacidade](docs/06-seguranca-e-privacidade.md) | Publishing without review on the automatic paths, content integrity, production changes and the manual brief<br>🇧🇷 Publicação sem revisão nos caminhos automáticos, integridade do conteúdo, alterações em produção e a pauta manual |
| [07 — Observability and operations · Observabilidade e operação](docs/07-observabilidade-e-operacao.md) | Monitored signals, platform behaviors when reading executions and runbooks<br>🇧🇷 Sinais acompanhados, comportamentos da plataforma na leitura das execuções e runbooks |
| [08 — Quality and engineering · Qualidade e engenharia](docs/08-qualidade-e-engenharia.md) | Build, offline tests per block, validation against the instance, real tests and conventions<br>🇧🇷 Build, testes offline por bloco, validação contra a instância, testes reais e convenções |
| [09 — Decisions and lessons · Decisões e aprendizados](docs/09-decisoes-e-aprendizados.md) | ADRs, engineering challenges solved, lessons and next steps<br>🇧🇷 ADRs, desafios de engenharia resolvidos, lições e próximos passos |
| [10 — Editorial pipeline · Pipeline editorial](docs/10-pipeline-editorial.md) | One post end to end in both workflows: agent rules, parse, cover, publishing and the revision cycle<br>🇧🇷 Um post do começo ao fim nos dois workflows: regras dos agentes, parse, capa, publicação e o ciclo de revisão |

<!-- portfolio:rodape:inicio -->

---

<div align="center">

## Keep exploring · Continue navegando

<a href="https://github.com/quintela-bruno/n8n-automacoes-catalogo">⬅️ ⚡ <b>Catálogo de automações n8n</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/quintela-bruno">🏠 <b>Full portfolio · Portfólio completo</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://www.linkedin.com/in/bruno-quintela-ai-automation/">💼 <b>LinkedIn</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/quintela-bruno/meta-business-agente-operacional"><b>Agente da Meta</b> 📱 ➡️</a>

</div>

| 🚀 **Product platforms**<br>🇧🇷 Plataformas de produto | 📊 **Data, BI and governance**<br>🇧🇷 Dados, BI e governança | ⚙️ **Automation and infrastructure**<br>🇧🇷 Automação e infraestrutura | 🤖 **Applied AI and agents**<br>🇧🇷 IA aplicada e agentes |
|:--|:--|:--|:--|
| [💬 DescoFlow](https://github.com/quintela-bruno/descoflow-atendimento-omnichannel-ia) | [🗄️ Dataverse](https://github.com/quintela-bruno/dataverse-plataforma-de-dados) | [☸️ n8n no Amazon EKS](https://github.com/quintela-bruno/n8n-queue-mode-eks) | [📣 HQ Agents](https://github.com/quintela-bruno/agentes-marketing-social) |
| [📈 Desco Business](https://github.com/quintela-bruno/desco-business-plataforma-kpis) | [📊 CLI do Power BI](https://github.com/quintela-bruno/power-bi-cli-e-migracao) | [⚡ Catálogo de automações n8n](https://github.com/quintela-bruno/n8n-automacoes-catalogo) | [🔎 Auditoria SEO, GEO e AEO](https://github.com/quintela-bruno/agentes-auditoria-seo-geo-aeo) |
| [🎯 Zé Spot](https://github.com/quintela-bruno/zespot-crm-e-analytics) | [💸 Lens](https://github.com/quintela-bruno/lens-finops-ia) | 📍 **✍️ Blog automático** | [🧪 Matrix](https://github.com/quintela-bruno/matrix-simulacao-de-publico) |
| [📝 MeuCurri](https://github.com/quintela-bruno/meucurri-curriculo-com-ia) | [🔐 Automação LGPD](https://github.com/quintela-bruno/n8n-lgpd-anonimizacao) | [📱 Agente da Meta](https://github.com/quintela-bruno/meta-business-agente-operacional) | [🧠 AndreIA Analyst](https://github.com/quintela-bruno/andreia-analyst-extensao-chrome) |
| [🏆 Arena](https://github.com/quintela-bruno/arena-jogo-educacional) |   |   | [🎨 Brand kit para IA](https://github.com/quintela-bruno/brand-kit-design-system-para-ia) |

<p align="center"><sub>Portfolio documentation by Bruno Quintela · proprietary source code, publication authorized by the company · snapshot of Nov 2026<br>🇧🇷 Documentação de portfólio de Bruno Quintela · código-fonte proprietário, publicação autorizada pela empresa · retrato de nov/2026</sub></p>

<!-- portfolio:rodape:fim -->
