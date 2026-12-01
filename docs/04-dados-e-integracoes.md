# 04 · Dados e integrações

Retrato de agosto de 2026. Ids de planilha, pasta, canal e categoria não aparecem; os objetos são descritos pela
função.

## Pipeline de dados

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
  subgraph FON["Fontes   "]
    NEWS["Pipeline da newsletter"]
    ART[("Sheets: artigos")]
    CAT[("Sheets: categorias e<br/>prompts")]
    HIS[("Sheets: histórico de<br/>posts")]
    ENT["Formulário de pauta e<br/>webhook de notícia"]
  end
  subgraph TRF["Transformação nos workflows n8n   "]
    FIL["Filtro: 30 dias, não<br/>usado, nota mínima"]
    INP["Input do agente: prompt<br/>do ramo, da subcategoria<br/>e histórico"]
    AGT["Editor-chefe e<br/>sub-agentes MCP: OpenAI,<br/>Gemini de reserva"]
    PAR["Parse e contrato do post"]
    IMG["Prompt de imagem e capa<br/>no Gemini"]
  end
  subgraph DST["Destinos   "]
    WP["WordPress: mídia, post,<br/>ACF e categorias"]
    DRV[("Drive: capas")]
    USO[("Sheets: artigos, marca<br/>usado e link")]
    HAP[("Sheets: histórico,<br/>append")]
    PEN[("Sheets: pendentes")]
    SLK["Slack: avisos e<br/>aprovação"]
  end
  NEWS --> ART -->|"automático"| FIL --> AGT
  CAT -->|"educacional"| INP
  HIS -->|"memória anti-repetição"| INP
  ENT --> INP
  INP --> AGT --> PAR --> IMG
  PAR -->|"pauta manual"| PEN
  PAR -->|"pauta manual"| SLK
  IMG --> DRV
  IMG --> WP
  WP --> USO
  WP --> HAP
  WP --> SLK
  class ENT canal
  class FIL,INP,PAR app
  class ART,CAT,HIS,DRV,USO,HAP,PEN dados
  class IMG ia
  class SLK obs
  class NEWS,WP ext
  class AGT destaque
  style FON fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
  style TRF fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
  style DST fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
  classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
  classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
  classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
  classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
  classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

O histórico gravado no fim de cada post volta como memória na execução seguinte, e a marca de "usado" tira o artigo
da fila do workflow automático.

## Planilhas (estado e configuração)

O Google Sheets faz três papéis: **fila de pauta**, **configuração editorial** e **memória**.

| Planilha / aba | Papel | Colunas principais | Quem escreve |
|---|---|---|---|
| Artigos | Fila de pauta do workflow automático | data de publicação, título, link, resumo, conteúdo, curso sugerido, categoria, nota do artigo, usado no blog, link do post | Pipeline da newsletter (insere); workflow automático (marca usado e grava link) |
| Categorias e prompts | Configuração editorial do educacional | id no WordPress, nome, nível, categoria pai, quantidade de posts, prompt do ramo, prompt da subcategoria | Edição manual, fora do fluxo |
| Histórico de posts | Memória anti-repetição do educacional | data, id e nome da categoria, ramo, título, tags de abordagem, slug, link, id do post, SEO, id da imagem, status | Workflow educacional (append) |
| Postagens pendentes | Auditoria da pauta manual | data, tentativa, quem pediu, categoria, tema sugerido, título, tema central, tags, slug, SEO, palavras, status, conteúdo em markdown (16 colunas) | Workflow educacional (append por tentativa) |

**Modelo de categorias:** uma árvore de cerca de 60 linhas, com 7 raízes. Cada linha aponta para a categoria pai. O
nome não é único (há o mesmo nome em ramos diferentes), por isso a identificação usa o par nome e categoria pai. O
formulário de pauta manual oferece 52 subcategorias selecionáveis.

**Prompt em duas camadas:** o prompt do ramo define o tom da raiz e é herdado por subida na árvore; o prompt da
subcategoria define as particularidades. Os dois são concatenados no input do agente **com o mesmo peso do system
message**. Consequência: o comportamento editorial depende também do que está na planilha no momento da execução, e
não só dos nós do workflow.

## Memória anti-repetição

| Workflow | Mecanismo | Força |
|---|---|---|
| Automático | Flag de "usado" na linha do artigo, escrita por `appendOrUpdate` casando pelo link | Determinística: um artigo usado não passa mais pelo filtro |
| Educacional | Lista de títulos e tags de abordagem já publicados na subcategoria, entregue ao agente no input, com a ordem de criar um tema que não coincida | Probabilística: a proteção contra tema repetido depende do agente seguir a instrução |

Cada post do educacional gera também um **tema central** (uma frase) e de três a cinco **tags de abordagem**. As tags
são o principal sinal de "já escrevi sobre isso" para a próxima execução.

## Contrato do post (saída do agente)

| Campo | Regra |
|---|---|
| título | sem emoji e sem markdown |
| conteúdo | HTML, começa com subtítulo, sem título de nível 1, sem emoji, com pelo menos 600 palavras |
| slug | até 60 caracteres |
| resumo | até 140 caracteres |
| título de SEO | até 60 caracteres |
| descrição de SEO | até 155 caracteres |
| tags de abordagem | três a cinco, só no educacional |
| tema central | uma frase, só no educacional |
| status | publicar |

No educacional, o contrato é garantido por um parser de saída estruturada no agente **e** por um parse em código com
fallbacks: slug derivado do título (normalização, remoção de acento, kebab-case), resumo e descrição derivados do
conteúdo sem HTML, título de SEO derivado do título, placeholders para campos vazios e truncamento final. O objetivo
declarado é que a publicação **nunca** receba JSON inválido. No automático, sem parser estruturado, o código extrai o
JSON do texto por expressão regular e avisa se faltar campo.

## Integrações

### WordPress (REST API)

| Chamada | Para quê |
|---|---|
| `POST` de mídia (multipart) | Sobe a capa para a biblioteca de mídia |
| `POST` na mídia | Grava o texto alternativo |
| `POST` no tipo de post do blog | Cria o post já publicado, com título, slug, conteúdo, resumo e categorias |
| `POST` nos campos ACF do post | Título e descrição de SEO, imagem, texto alternativo, indexação e canonical |
| `PUT` no post | Reforça a taxonomia de categorias |

Autenticação por credencial nativa de WordPress do n8n. No educacional, o texto alternativo vai serializado com
`JSON.stringify`, com valor padrão, para que aspas no texto não quebrem o corpo da requisição.

### Modelos de IA

| Uso | Modelo |
|---|---|
| Editor-chefe do automático | OpenAI `gpt-5-mini` por seletor de modelo, com Gemini de reserva |
| Editor-chefe do educacional | OpenAI `gpt-5.4-mini`, com `gemini-2.5-pro` de reserva |
| Prompt de imagem | OpenAI `gpt-5-mini` com saída estruturada |
| Imagem de capa | `gemini-2.5-flash-image` |

### Servidor MCP de editoria

Os agentes editor-chefe usam um cliente MCP (timeout de 100 s) apontado para um servidor MCP publicado por outro
workflow do n8n, também construído pelo Bruno. Ele expõe sub-agentes de editoria que atendem ainda o pipeline da
newsletter, do mesmo autor: headline, corpo, formatação de texto, metadados de SEO, design de HTML, chamada para ação
e curadoria. Cada editor-chefe tem permissão para um subconjunto:

| Sub-agente | Automático | Educacional |
|---|---|---|
| Headline | sim | não |
| Corpo | sim | não |
| Formatação de texto | sim | sim |
| Metadados de SEO | sim | sim |
| Design de HTML, chamada para ação, curadoria | não | não |

Como os sub-agentes nasceram para a newsletter, os prompts dos editores sobrescrevem expectativas herdadas dela (por
exemplo, "isto não é um artigo de newsletter nem de notícia", ou "aqui é um artigo só, não uma lista").

### Google Drive

Pasta de capas: cada capa é salva com o slug como nome e baixada de volta como binário. O arquivo fica guardado e o
upload para o WordPress usa um binário com nome normalizado.

### Slack

Credencial de app do Slack. Mensagens com `unfurl_links: false` no educacional. A resolução de destinatário por nome
ou e-mail depende do escopo de leitura de usuários do app; com o ID de membro colado, a DM funciona sem consultar a
API.

## Volume

| Medida | Ordem de grandeza |
|---|---|
| Automático | 1 post por execução, 3 execuções por dia |
| Educacional, caminho A | um post por subcategoria elegível, cerca de 25 por rodada, 3 rodadas por semana; a primeira rodada agendada da versão nova publicou 19 posts |
| Pauta manual | sob demanda, 1 post por pedido, até 4 versões |
| Tempo de uma pauta manual depois da aprovação | 2 a 5 minutos (capa e publicação) |
