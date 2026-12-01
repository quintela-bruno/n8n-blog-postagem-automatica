# 10 · Pipeline editorial

Retrato de agosto de 2026. Este documento segue um post do começo ao fim, nos dois workflows. Os prompts dos agentes
não são reproduzidos; as regras são descritas pelo que exigem.

## Visão geral

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
  P["Pauta"] --> I["Input do agente"]
  I --> E["Editor-chefe com sub-agentes"]
  E --> J["Parse e contrato do post"]
  J --> C["Capa: prompt, geração e conferência"]
  C --> W["Publicação no WordPress"]
  W --> R["Registro e memória"]
  R --> N["Aviso no Slack"]
  class P canal
  class I,J app
  class R dados
  class C ia
  class N obs
  class W ext
  class E destaque
  classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
  classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
  classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
  classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
  classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

---

## Workflow automático: notícia curada

### 1. Pauta

Três agendamentos por dia leem a planilha de artigos que o pipeline da newsletter alimenta. Um filtro mantém os
artigos dos últimos 30 dias, ainda não usados no blog e com nota de relevância mínima. A ordenação é por nota e
depois por data, e só o primeiro segue: sempre o artigo elegível de maior nota, com o mais recente desempatando.

### 2. Input

Um nó de código normaliza a linha e monta um bloco de texto com título, link original, data, curso sugerido,
categoria, nota e conteúdo. Sem artigo, lança erro explícito.

### 3. Editor-chefe

Agente com retentativa (4 vezes, 5 s), modelo principal da OpenAI por seletor de modelo e Gemini como reserva, memória
de janela 20 com chave por data e hora. O system message impõe cinco etapas:

| Etapa | Sub-agente | Exigência |
|---|---|---|
| 1 | Headline | Título chamativo de até 100 caracteres; emoji removido depois |
| 2 | Corpo | Conteúdo refinado. Como o sub-agente nasceu para a newsletter e espera uma lista de cinco artigos, o prompt insiste que aqui é um só |
| 3 | Formatação | HTML com pelo menos 600 palavras, começando por subtítulo, sem título de nível 1, sem markdown, com chamada suave para a empresa sem citar curso |
| 4 | SEO | Slug, resumo, título e descrição de SEO nos limites de caracteres |
| 5 | Limpeza pelo próprio agente | Remove título duplicado, emojis e metadados internos e anexa no fim o bloco de fonte (link do artigo original) e o de revisão editorial |

Cada etapa pode ser refeita no máximo duas vezes; depois o agente segue com o melhor resultado.

### 4. Parse

Sem parser estruturado neste agente, o contrato é textual: um nó de código extrai o JSON por expressão regular,
desfaz escapes, remove emojis do título e avisa se faltar campo obrigatório.

### 5. Categorias

Fixas neste workflow: as categorias de newsletter e de empregabilidade.

### 6. Capa

O agente de prompt de imagem recebe o texto do editor-chefe e escolhe um de quatro estilos (close-up, perspectiva
dinâmica, metáfora visual, minimalismo), proibindo o clichê de pessoas sentadas numa mesa de reunião. Devolve, por
saída estruturada, o prompt em inglês e o texto alternativo em português. A imagem é gerada pelo Gemini, salva no
Drive com o slug como nome e baixada de volta como binário.

### 7. Publicação e registro

Mídia, texto alternativo, post publicado, campos ACF de SEO e categorias. A linha do artigo é atualizada como usada,
com o link do post, e três mensagens vão ao Slack: uma DM ao dono do fluxo e duas para canais.

---

## Workflow educacional: conteúdo perene por subcategoria

### 1. Pauta e preparação

| Passo | O que acontece |
|---|---|
| Histórico | Lê a aba de histórico (sem quebrar se estiver vazia) e agrega tudo em um item |
| Categorias | Lê a planilha de categorias com os dois prompts por linha |
| Herança | Para cada linha, resolve o prompt do ramo subindo a árvore e coleta os ids da raiz até a linha |
| Filtros | Mantém os ramos de dicas de estudo e de carreiras e exclui parceiros. Um filtro de teste desativado serve para isolar subcategorias |
| Laço | `SplitInBatches` com lote 1: uma subcategoria por vez |

Pela entrada de webhook, a mesma cadeia (em cópia) leva a uma única categoria fixa de notícias e acrescenta a notícia
recebida. Pela pauta manual, a cadeia (em cópia) seleciona a linha escolhida no formulário pelo par nome e categoria
pai.

### 2. Input do agente

O montador de input produz um texto com:

- cabeçalho da subcategoria (nome, id no WordPress, ramo);
- prompt combinado: o do ramo e o da subcategoria;
- bloco de notícia, quando veio do webhook;
- **tema obrigatório**, quando veio do formulário;
- histórico de títulos e tags já publicados na subcategoria, ou a indicação de que este é o primeiro post;
- instruções finais: tema novo (ou o tema obrigatório), nada de fatos inventados, resposta só em JSON.

Ele também emite metadados (categoria, ramo, árvore de ids, tamanho do histórico, origem do pedido, tentativa), que os
nós seguintes usam. Para funcionar nas três entradas, procura os dados de cada cadeia com consultas defensivas em
`try/catch`.

### 3. Editor-chefe educacional

Agente com retentativa, modelo principal da OpenAI, Gemini como reserva, parser de saída estruturada e memória de
janela 20 isolada por subcategoria. Só pode chamar dois sub-agentes: formatação e SEO.

| Etapa | Exigência |
|---|---|
| Definir o tema | Sem ferramenta: lê o histórico e cria um tema novo, um tema central de uma frase e de três a cinco tags de abordagem que não coincidam com o que já foi publicado. Na pauta manual, o tema pedido tem precedência |
| Escrever | Pelo sub-agente de formatação, com uma instrução que sobrescreve o comportamento padrão dele ("não é newsletter nem notícia"): pelo menos 600 palavras, HTML simples, subtítulo inicial curto e diferente do título, sem emoji, sem linguagem de notícia, fechamento motivacional sem chamada de venda |
| SEO | Pelo sub-agente de SEO, nos mesmos limites |
| Limpar | Remove título de nível 1, emojis e metadados; não anexa nada ao fim: o post termina no parágrafo de fechamento |

**Regra de credibilidade:** proibido inventar dados, estudos, autores ou citações; pelo menos duas citações no corpo,
com fontes verificáveis e reconhecidas; sem fonte segura, reformular como princípio amplamente aceito; frases
genéricas como "estudos mostram" são proibidas.

### 4. Parse em quatro fases

| Fase | O que faz |
|---|---|
| Extração | Aceita o objeto do parser, uma string com JSON embutido ou o item cru |
| Limpeza | Desfaz escapes do conteúdo; tira emojis e markdown do título |
| Fallbacks derivados | Gera localmente o que faltar: slug a partir do título, resumo e descrição de SEO a partir do texto sem HTML, título de SEO a partir do título, tags e tema central com valores padrão |
| Truncamento | Slug 60, resumo 140, título de SEO 60, descrição de SEO 155 |

### 5. Desvio para aprovação

Um nó de roteamento lê a origem do pedido. Agendado e webhook seguem para a etapa de categorias; a pauta manual vai
para a aprovação (seção seguinte).

### 6. Categorias da árvore

O post recebe a lista de ids da raiz até a subcategoria, e aparece na subcategoria e em todas as categorias acima.

### 7. Capa

O agente de prompt de imagem recebe só metadados (ramo, categoria, título e tema central), não o texto. Segue um mapa
de estilo:

| Ramo | Estilo |
|---|---|
| Dicas de estudo | Ilustração editorial com objetos simbólicos da matéria (instrumentos e equações nas exatas, microscópio e células nas biológicas, livros e paisagens em idiomas, manuscritos em redação) |
| Carreiras | Ambiente profissional realista da área, evitando clichês |
| Faculdade, gestão e saúde | Campus e laboratórios; liderança e quadros de trabalho; ambientes de saúde com pessoas trabalhando, não posando |

Texto na imagem é proibido (exceto fórmulas nas exatas), assim como os clichês de estudante no notebook e de reunião.
Depois da geração, um nó mede o arquivo: zero bytes leva a uma única segunda tentativa; sem sinal de tamanho, a capa é
considerada válida, porque pular uma subcategoria por falso positivo seria pior. O upload para o Drive tem saída de
erro de volta ao laço.

### 8. Publicação, registro e aviso

Mídia, texto alternativo (serializado com segurança), post publicado, ACF e categorias. Um append na aba de histórico
grava título, tags de abordagem, tema central, slug, links e ids: é a memória da próxima execução. Uma DM avisa o dono
do fluxo com ramo, título, link do post e link de edição. Se a origem for a pauta manual, quem pediu recebe o link do
post. O controle volta ao laço para a próxima subcategoria.

---

## Pauta manual: prévia, aprovação e revisão

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TD
  F["Formulário: categoria, tema, nome, ID do Slack"] --> G{"Acesso do time confere?"}
  G -->|"não"| X["Página de recusa: nada foi gerado"]
  G -->|sim| L["Seleciona a linha da categoria"]
  L --> A["Editor-chefe com o tema obrigatório"]
  A --> P["Prévia em HTML e em markdown"]
  P --> S["Registro de pendente, uma linha por tentativa"]
  S --> D["DM com o link de aprovação e cópia ao dono do fluxo"]
  D --> AP["Página de aprovação: prévia, decisão e ajustes"]
  AP --> Q{"Decisão"}
  Q -->|aprovar| PUB["Capa, WordPress, histórico e link do post para quem pediu"]
  Q -->|recusar| R{"Já foram 3 revisões?"}
  R -->|"não"| RF["Input original mais o bloco de revisão"] --> A
  R -->|sim| E["Erro explícito; nada é publicado"]
  class F,AP,Q canal
  class L,P,R,RF app
  class S dados
  class A ia
  class G seg
  class X,D,E obs
  class PUB destaque
  classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
  classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
  classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
  classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
  classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

| Elemento | Detalhe |
|---|---|
| Prévia | Indica que nada foi publicado; traz título, categoria, quem pediu, tema pedido, tema central, tags, slug, SEO com contagem de caracteres, resumo, número de palavras e o corpo renderizado. Título e valores passam por escape de HTML |
| Espera | A página avisa que, depois da decisão, a capa e a publicação levam de 2 a 5 minutos, e que fechar a aba não cancela nada |
| Bloco de revisão | Diz que a versão anterior foi recusada, qual era o título, o tema central e as tags, quais ajustes foram pedidos, e exige mudança real, mantendo o tema obrigatório e as regras do system message. Sem ajustes escritos, entra uma instrução genérica de mais profundidade e outro ângulo |
| Contador | Pelo índice de execução do próprio nó; três revisões (quatro versões) no máximo |
| Memória | A chave da memória do agente inclui hora e minuto, então uma revisão minutos depois começa limpa. O bloco de revisão é autocontido, e por isso a memória limpa não atrapalha |

---

## Comparação dos dois pipelines

| Aspecto | Automático | Educacional |
|---|---|---|
| Pauta | Notícia de maior nota | Subcategoria (ou tema pedido) |
| Quem escolhe o tema | O artigo de origem | O agente, com histórico; ou uma pessoa, na pauta manual |
| Sub-agentes | 4 | 2 |
| Parser estruturado no editor | Não | Sim |
| Parse em código | Regex e avisos | 4 fases com fallbacks |
| Fonte | Bloco no rodapé | Citações no corpo |
| Categorias | Fixas | Árvore da subcategoria |
| Capa | 4 estilos genéricos, a partir do texto | Mapa por matéria ou profissão, a partir de metadados |
| Anti-repetição | Flag de usado | Histórico de títulos e tags |
| Revisão humana | Não | Só na pauta manual |
