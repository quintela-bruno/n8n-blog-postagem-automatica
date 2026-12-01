# 02 · Arquitetura

Retrato de agosto de 2026.

## Visão de contexto

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
  SCH["Agendamentos do n8n"] --> AUT["Workflow: postagem automática"]
  SCH --> EDU["Workflow: postagem educacional"]
  WHK["Webhook com uma notícia"] --> EDU
  FRM["Formulário de pauta manual"] --> EDU
  GS[("Google Sheets: artigos, categorias, histórico, pendentes")] <--> AUT
  GS <--> EDU
  AUT & EDU --> LLM["Modelos de linguagem: OpenAI, com Gemini de reserva"]
  AUT & EDU --> MCP["Servidor MCP de editoria: sub-agentes"]
  AUT & EDU --> IMG["Geração de imagem: Gemini"]
  AUT & EDU --> DRV[("Google Drive: arquivo de capas")]
  AUT & EDU --> WP["WordPress do blog: REST API e ACF"]
  AUT & EDU --> SLK["Slack: avisos e aprovação"]
  APR["Pessoa que aprova"] <--> EDU
  class SCH,WHK,FRM,APR canal
  class AUT app
  class GS,DRV dados
  class LLM,MCP,IMG ia
  class SLK obs
  class WP ext
  class EDU destaque
  classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
  classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
  classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
  classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
  classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## Componentes

| Componente | Papel |
|---|---|
| Gatilhos | Três agendamentos diários no fluxo automático; um agendamento três vezes por semana, um webhook e um formulário no educacional; gatilhos manuais de teste |
| Leitura de pauta | Planilha de artigos (automático) ou planilha de categorias com prompts por linha (educacional) |
| Enriquecimento de categoria | Código que sobe a árvore de categorias para herdar o prompt do ramo e coletar a lista de ids da raiz até a folha |
| Laço sequencial | `SplitInBatches` com lote 1 no educacional; o último nó de cada item devolve o controle ao laço |
| Montagem do input | Código que junta cabeçalho da categoria, prompt combinado (ramo + subcategoria), histórico da subcategoria, tema pedido (pauta manual), notícia (webhook) e bloco de revisão (quando há recusa) |
| Agente editor-chefe | Agente de IA com memória curta e um cliente MCP, que chama sub-agentes de formatação e SEO e devolve o JSON do post |
| Parse do output | Código que extrai, limpa, completa por fallback e trunca os campos antes da publicação |
| Agente de prompt de imagem | Agente com saída estruturada que escreve o prompt da capa (em inglês) e o texto alternativo (em português) |
| Geração e conferência da capa | Modelo de imagem, conferência de tamanho e uma segunda tentativa |
| Publicação | Sequência de chamadas REST ao WordPress: mídia, texto alternativo, post, campos ACF e categorias |
| Registro | Append na aba de histórico (memória anti-repetição) ou update da linha do artigo usado |
| Aprovação (pauta manual) | Prévia em HTML, registro de pendente, DM no Slack com o link, página de aprovação, decisão e ciclo de revisão |
| Notificação | Mensagens no Slack para o dono do fluxo, para canais (automático) e para quem pediu (pauta manual) |

## Diagrama de componentes: postagem educacional em produção

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
  subgraph ENT["Entradas   "]
    A1["Agendamento: seg, qua e sex"]
    B1["Webhook de notícia"]
    C1["Formulário de pauta manual"]
  end
  subgraph PREP["Preparação, por entrada   "]
    HIS["Lê e agrega o histórico"]
    CAT["Lê categorias e herda o prompt do ramo"]
    FIL["Filtros: ramo, parceiros, teste"]
    GATE{"Acesso do time confere?"}
    SEL["Seleciona a linha escolhida no formulário"]
  end
  subgraph LOOP["Laço: um item por vez   "]
    SB["SplitInBatches"]
    MI["Monta o input do agente"]
    ED["Agente editor-chefe e sub-agentes MCP"]
    PO["Parse com fallbacks"]
    AP{"Origem é pauta manual?"}
  end
  subgraph APR["Aprovação   "]
    PV["Monta a prévia"]
    PEND["Registra pendente"]
    SLA["DM com o link de aprovação"]
    FAP["Página de aprovação"]
    DEC{"Aprovado?"}
    REF["Refaz o input com os ajustes"]
  end
  subgraph PUB["Publicação   "]
    CATD["Categorias da árvore"]
    IMGP["Agente de prompt de imagem"]
    GEN["Gera a capa"]
    CHK{"Capa válida?"}
    GEN2["Segunda tentativa"]
    DRV["Arquiva a capa no Drive"]
    WP["Mídia, post, ACF e categorias no WordPress"]
    REG["Append no histórico"]
    SLK["Aviso ao dono do fluxo"]
    AV{"Avisar quem pediu?"}
    SLP["Link do post para quem pediu"]
  end
  A1 --> HIS --> CAT --> FIL --> SB
  B1 --> HIS
  C1 --> GATE -->|sim| HIS
  CAT --> SEL --> SB
  SB --> MI --> ED --> PO --> AP
  AP -->|"não"| CATD
  AP -->|sim| PV --> PEND --> SLA --> FAP --> DEC
  DEC -->|aprovar| CATD
  DEC -->|recusar| REF --> ED
  CATD --> IMGP --> GEN --> CHK
  CHK -->|vazia| GEN2 --> DRV
  CHK -->|ok| DRV
  DRV -->|erro| SB
  DRV --> WP --> REG --> SLK --> AV
  AV -->|sim| SLP --> SB
  AV -->|"não"| SB
  class A1,B1,C1,FAP,DEC canal
  class HIS,CAT,FIL,SEL,SB,MI,PO,AP,PV,REF,CATD,CHK,AV app
  class PEND,DRV,REG dados
  class IMGP,GEN,GEN2 ia
  class GATE seg
  class SLA,SLK,SLP obs
  class WP ext
  class ED destaque
  style ENT fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
  style PREP fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
  style LOOP fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
  style APR fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
  style PUB fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
  classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
  classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
  classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
  classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
  classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
  classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

Cada entrada tem a sua cadeia de preparação (as cadeias são cópias com os mesmos parâmetros), e as três convergem no
mesmo laço. O código que monta o input descobre por qual entrada o item veio com consultas defensivas aos nós de cada
cadeia, dentro de `try/catch`.

## Sequência: postagem automática

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
sequenceDiagram
  autonumber
  box rgb(220,252,231) n8n
    participant S as Agendamento
  end
  box rgb(254,243,199) Fila de pauta
    participant G as Planilha de artigos
  end
  box rgb(243,232,255) IA
    participant E as Agente editor-chefe
    participant M as Sub-agentes MCP
    participant I as Capa
  end
  box rgb(245,245,244) Blog
    participant W as WordPress
  end
  box rgb(204,251,241) Avisos
    participant K as Slack
  end
  S->>G: lê os artigos
  G-->>S: artigos capturados
  Note over S: filtro de 30 dias, não usado e nota mínima, ordena por nota e data, pega 1
  S->>E: artigo formatado
  E->>M: headline, corpo, formatação HTML, SEO
  M-->>E: partes do post
  E-->>S: JSON do post como texto
  Note over S: extração por regex e limpeza
  S->>I: prompt e geração da capa, arquivo no Drive
  S->>W: mídia, texto alternativo, post publicado, ACF, categorias
  S->>G: marca o artigo como usado e grava o link
  S->>K: DM e dois canais
```

## Sequência: pauta manual com aprovação

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
sequenceDiagram
  autonumber
  box rgb(224,242,254) Pedido
    participant P as Quem pede
    participant F as Formulário
  end
  box rgb(220,252,231) n8n
    participant N as n8n
  end
  box rgb(243,232,255) IA
    participant E as Agente editor-chefe
  end
  box rgb(204,251,241) Aprovação e avisos
    participant K as Slack
  end
  box rgb(245,245,244) Blog
    participant W as WordPress
  end
  P->>F: categoria, tema, nome e ID do Slack
  F->>N: envio
  N->>N: confere o acesso restrito ao time e seleciona a linha da categoria
  N->>E: input com o tema obrigatório e o histórico
  E-->>N: post
  N->>N: monta a prévia e registra como pendente
  N->>K: DM com o link da página de aprovação
  P->>N: abre a prévia e decide
  alt recusar com ajustes
    N->>E: input original mais o bloco de revisão
    E-->>N: nova versão
    N->>K: novo link de aprovação
  else aprovar
    N->>W: capa, mídia, post, ACF e categorias
    N->>K: link do post publicado para quem pediu
  end
```

A prévia fica **antes** da geração de imagem e de qualquer chamada ao WordPress: recusar não gasta capa nem cria
rascunho no blog. O limite é de três revisões (quatro versões); ao atingi-lo, nada é publicado.

## Implantação

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
  subgraph N8N["Instância self-hosted do n8n   "]
    WF1["Workflow automático"]
    WF2["Workflow educacional"]
    MCPS["Servidor MCP de editoria, publicado por outro workflow"]
    ERR["Workflow de erro"]
    CRED["Cofre de credenciais"]
  end
  subgraph GOO["Google   "]
    SH[("Sheets")]
    DR[("Drive")]
    GEM["Gemini: texto de reserva e imagem"]
  end
  subgraph OAI["OpenAI   "]
    GPT["Modelos de linguagem principais"]
  end
  subgraph CMS["Site da empresa   "]
    WPR["WordPress: REST API e ACF"]
  end
  subgraph COM["Comunicação   "]
    SL["Slack"]
  end
  WF1 & WF2 --> SH & DR & GEM & GPT & WPR & SL
  WF1 & WF2 --> MCPS
  WF1 & WF2 -.-> ERR
  CRED -.-> WF1 & WF2
  class WF1,WF2 app
  class SH,DR dados
  class MCPS,GEM,GPT ia
  class CRED seg
  class ERR,SL obs
  class WPR ext
  style N8N fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
  style GOO fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
  style OAI fill:#FAF5FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87
  style CMS fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
  style COM fill:#F0FDFA,stroke:#0D9488,stroke-width:1.5px,color:#134E4A
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
  classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
  classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
  classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
  classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
```

Configuração comum aos workflows: fuso de São Paulo, ordem de execução v1, workflow de erro da instância e política
de chamada restrita a workflows do mesmo dono.

## Decisões estruturais

1. **Duas metades.** A metade de publicação é a mesma nos dois workflows; o que muda é a pauta. Isso permitiu
   evoluir o educacional sem mexer no automático.
2. **Prompt editorial na planilha, não no fluxo.** Cada categoria tem um prompt do ramo e um da subcategoria. Tom e
   regras mudam sem tocar no workflow.
3. **Herança por subida na árvore.** Basta preencher o prompt do ramo na raiz para todas as descendentes herdarem;
   preencher numa categoria intermediária sobrescreve para aquele ramo.
4. **Laço sequencial com lote 1.** Mais lento, mas evita limite de taxa no WordPress, na planilha e nas APIs de IA, e
   facilita isolar a falha de um item.
5. **Três entradas, um laço.** A pauta manual entrou como terceira entrada que converge no mesmo laço, com um desvio
   para aprovação decidido por um campo de origem. Os caminhos automáticos passam por um nó de roteamento a mais e
   chegam ao mesmo destino.
6. **Aprovação dentro da mesma execução.** O formulário de aprovação é uma página de espera do próprio n8n. O resume
   preserva os dados de todos os nós anteriores, e as referências entre nós continuam funcionando depois da espera.
