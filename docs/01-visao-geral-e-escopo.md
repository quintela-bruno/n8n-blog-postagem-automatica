# 01 · Visão geral e escopo

Retrato de agosto de 2026 (última atualização da documentação de origem no mesmo mês). **Status:** em produção em
novembro de 2026. Os dois workflows, o servidor MCP de editoria e o pipeline da newsletter foram desenhados,
construídos e são operados pelo Bruno.

## Contexto

O blog da empresa é um WordPress com um tipo de post próprio, uma taxonomia hierárquica de categorias e campos de SEO
gerenciados por ACF. Manter o blog ativo com conteúdo novo, em dezenas de categorias, exige pauta, redação, SEO,
imagem de capa, publicação e registro, sempre evitando repetir temas.

O projeto automatiza esse ciclo com **dois workflows n8n** que usam agentes de IA:

| Workflow | Natureza do conteúdo | De onde vem a pauta | Volume |
|---|---|---|---|
| **Postagem automática** | Curadoria de notícia externa | Planilha de artigos capturados pelo pipeline da newsletter, com nota de relevância | 1 post por execução, 3 execuções por dia |
| **Postagem educacional** | Conteúdo educacional perene, criado do zero | Planilha de categorias do blog, cada uma com um prompt editorial próprio | 1 post por subcategoria elegível a cada execução (cerca de 25), 3 dias por semana; mais as entradas sob demanda |

Os dois compartilham a mesma metade final: gerar a imagem de capa, arquivá-la, subir para o WordPress, publicar,
gravar SEO e categorias, registrar na planilha e avisar no Slack. A diferença está na metade inicial: de onde vem a
pauta e quem escolhe o tema.

## O problema

- **Produção manual não escala** para dezenas de subcategorias com publicação frequente.
- **Repetição de tema** é o risco natural de conteúdo gerado em série: sem memória, a IA tende a escrever o mesmo
  artigo várias vezes na mesma categoria.
- **Credibilidade**: um texto educacional com estatística, estudo ou citação inventados é pior que nenhum texto.
- **Categorias hierárquicas**: o post precisa aparecer na subcategoria e em todas as categorias acima dela, e cada
  ramo tem tom e regras editoriais próprios.
- **Pauta humana**: além do que é automático, pessoas da empresa precisavam pedir posts sobre temas específicos e
  aprovar o texto antes de ir ao ar.

## Objetivos

1. Publicar conteúdo novo com regularidade, sem intervenção, nos caminhos automáticos.
2. Evitar repetição de tema com memória por subcategoria.
3. Proibir a invenção de dados e fontes no conteúdo educacional.
4. Respeitar a hierarquia de categorias e o tom editorial de cada ramo, configuráveis numa planilha.
5. Oferecer um caminho de pauta manual com **aprovação humana da prévia** e ciclo de revisão.
6. Isolar falhas: uma falha num item não pode derrubar o resto da rodada.
7. Manter o workflow em produção como artefato gerado e testado, não editado à mão.

## Público

| Quem | O que recebe |
|---|---|
| Leitores do blog | Posts com SEO, capa e categorias corretas |
| Time de conteúdo e quem pede pauta | Um formulário para pedir post sobre um tema, uma prévia para aprovar ou pedir ajustes, e o link do post publicado no Slack |
| Dono do fluxo | Mensagem no Slack a cada publicação, com links do post e de edição |

## Escopo

**Dentro:**

- seleção de pauta (notícia de maior nota ainda não usada, ou subcategoria elegível, ou tema pedido por formulário);
- redação, formatação e SEO por agentes de IA com sub-agentes especializados;
- geração de imagem de capa por IA, com texto alternativo;
- publicação via REST API do WordPress, campos ACF de SEO e categorias da árvore inteira;
- memória anti-repetição em planilha;
- pauta manual com gate de autorização, prévia, aprovação e até três revisões;
- notificações no Slack.

**Fora:**

- revisão humana nos caminhos automáticos: eles publicam direto, por decisão de desenho (a revisão existe só no
  caminho de pauta manual);
- edição de posts já publicados;
- conteúdo das categorias raiz e de parceiros (filtradas por regra).

## Requisitos

**Funcionais**

| # | Requisito |
|---|---|
| RF1 | Selecionar a notícia elegível de maior nota (janela de 30 dias, não usada, nota mínima) e marcá-la como usada após publicar |
| RF2 | Percorrer as subcategorias elegíveis uma a uma e gerar um post de tema inédito para cada |
| RF3 | Herdar o prompt editorial do ramo quando a subcategoria não tem um próprio |
| RF4 | Enviar ao WordPress a lista de categorias da raiz até a subcategoria |
| RF5 | Gerar capa coerente com a categoria e texto alternativo em português |
| RF6 | Registrar cada post (título, tags de abordagem, links, ids) como memória da próxima execução |
| RF7 | Receber pauta manual por formulário, mostrar prévia, publicar só com aprovação e refazer com os ajustes pedidos |
| RF8 | Avisar no Slack o dono do fluxo e, na pauta manual, quem pediu |

**Não funcionais**

| # | Requisito |
|---|---|
| RNF1 | Execução sequencial (um item por vez) para não estourar limites de taxa do WordPress, da planilha e das APIs de IA |
| RNF2 | Nenhum JSON inválido chega ao WordPress: o parse do agente tem fallbacks e truncamento |
| RNF3 | Uma capa ou um upload com problema custa só o item, não a rodada |
| RNF4 | A prévia recusada não gasta geração de imagem nem cria nada no WordPress |
| RNF5 | Mudanças nascem num script de build e passam por testes offline antes de ir ao n8n |
