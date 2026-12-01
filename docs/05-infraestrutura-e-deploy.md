# 05 · Infraestrutura e deploy

Retrato de agosto de 2026.

## Hospedagem

| Peça | Onde roda |
|---|---|
| Workflows | Instância self-hosted do n8n do time de dados (ver `n8n-queue-mode-eks` neste portfólio) |
| Sub-agentes de editoria | Servidor MCP publicado por outro workflow da mesma instância |
| Blog | WordPress da empresa, acessado pela REST API |
| Estado e configuração | Google Sheets |
| Arquivo de capas | Google Drive |
| CDN de assets (utilitário manual) | Bucket S3 |
| Modelos | APIs da OpenAI e do Gemini |

Configuração dos workflows: fuso de São Paulo, ordem de execução v1, workflow de erro da instância e política de
chamada restrita ao mesmo dono.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
  subgraph N8N["Instância self-hosted do n8n do time de dados   "]
    CFG["Configuração: fuso de São Paulo, ordem v1, chamada restrita ao mesmo dono"]
    WF1["Workflow automático"]
    WF2["Workflow educacional"]
    MCPS["Servidor MCP de editoria, publicado por outro workflow"]
    ERR["Workflow de erro da instância"]
  end
  subgraph MOD["APIs de modelos   "]
    OAI["OpenAI"]
    GEM["Gemini"]
  end
  subgraph GOO["Google   "]
    SH[("Sheets: estado e configuração")]
    DR[("Drive: arquivo de capas")]
  end
  WP["WordPress da empresa: REST API"]
  S3[("Bucket S3: CDN de assets, utilitário manual")]
  CFG -.-> WF1 & WF2
  WF1 & WF2 --> MCPS
  WF1 & WF2 --> OAI & GEM
  WF1 & WF2 --> SH & DR
  WF1 & WF2 --> WP
  WF1 & WF2 -.-> ERR
  class WF1 app
  class SH,DR dados
  class MCPS,OAI,GEM ia
  class S3 infra
  class CFG seg
  class ERR obs
  class WP ext
  class WF2 destaque
  style N8N fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
  style MOD fill:#FAF5FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87
  style GOO fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
  classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
  classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
  classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
  classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
  classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
  classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## Como uma mudança vai para produção

A versão em produção do workflow educacional é **gerada por um script**, a partir do export do workflow original:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TD
  EXP["Export do workflow original: base limpa e fixa"] --> SNAP["Snapshot da planilha de categorias"]
  SNAP --> BLD["Script de build em Node.js"]
  EXP --> BLD
  BLD --> OUT["JSON do workflow com as três entradas"]
  OUT --> TST["Testes offline: nós de código e expressões"]
  TST --> VAL["Validação de cada nó novo contra a instância (MCP, só leitura)"]
  VAL --> OK{"OK explícito?"}
  OK -->|"não"| BLD
  OK -->|sim| REL["Relê o rascunho atual no n8n"]
  REL --> UPD["Operações de atualização no rascunho"]
  UPD --> CHK{"Rascunho igual ao esperado?"}
  CHK -->|"não"| REC["Reconcilia por diff"] --> CHK
  CHK -->|sim| PUB["Publica"]
  PUB --> VER{"versão ativa = rascunho?"}
  VER -->|sim| PROD["Produção"]
  class OK canal
  class EXP,BLD,OUT app
  class SNAP dados
  class REL,UPD,REC,PUB infra
  class TST,VAL,CHK,VER obs
  class PROD destaque
  classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
  classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
  classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
  classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

**Pontos que importam:**

- **A base do build não muda.** O export do workflow original fica guardado como base limpa. Sobrescrevê-lo com a
  versão em produção faria o build reaplicar as mudanças por cima delas mesmas.
- **O formulário depende de um snapshot.** Campos do gatilho de formulário são estáticos no n8n; as opções do
  dropdown vêm de um snapshot da planilha de categorias, e o build as gera. Categoria nova na planilha exige regerar.
- **Rascunho e versão publicada.** A instância versiona cada workflow: o rascunho é o que se edita, a versão
  publicada é o que as URLs de produção (inclusive a do formulário) executam. Toda atualização confere se o id do
  rascunho é igual ao da versão ativa.
- **Releitura antes de cada operação.** O editor web do n8n guarda a própria cópia do rascunho, e uma aba aberta
  pode salvar por cima de mudanças feitas pela API. Por isso: reler o rascunho imediatamente antes de gerar
  operações, publicar só depois de uma atualização confirmada, e reconciliar por diff (nós que faltam, parâmetros
  divergentes e conexões) com um script idempotente, cuja segunda passada devolve zero operações.

## Virada da pauta manual (julho de 2026)

A versão com a pauta manual foi construída e testada numa cópia do workflow, sem gatilho, que não publicava sozinha.
No dia da virada:

1. a cópia recebeu de volta os três gatilhos de produção (agendamento, webhook e manual), além do formulário;
2. o workflow original foi desativado no mesmo dia, sem agenda duplicada nem conflito de path de webhook;
3. a cópia foi conferida nó a nó contra o original: os 54 nós antigos com os mesmos parâmetros e o mesmo estado de
   desativação, e as conexões dos caminhos A e B preservadas.

Regra registrada: nunca importar o JSON gerado como workflow novo. Ele tem o mesmo path de webhook e a mesma agenda
do que está no ar, e o blog receberia tudo em dobro.

## Ambientes e teste

Não existe modo de simulação: os nós do WordPress publicam de verdade. As formas seguras de testar:

| Situação | Como |
|---|---|
| Lógica dos nós de código | Testes offline com o runtime simulado |
| Pauta manual até a prévia | Disparo pelo MCP com dados de formulário: a execução roda agente, Slack e planilha e para na espera da aprovação, sem chamar o WordPress |
| Aprovação e recusa | Só pelo navegador. Um POST montado à mão retoma a execução com contexto vazio e gera um erro enganoso |
| Uma subcategoria do caminho A | Habilitar o filtro de teste só no rascunho, apertado para um id, e rodar o rascunho em modo manual, sem publicar a versão |
