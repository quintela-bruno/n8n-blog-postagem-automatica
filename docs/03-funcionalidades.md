# 03 · Funcionalidades

Catálogo do que os dois workflows fazem, por função. O passo a passo editorial, com as regras de cada agente, está em
[10-pipeline-editorial.md](10-pipeline-editorial.md).

## Entradas

| Função | Workflow | O que faz |
|---|---|---|
| Agendamento diário | Automático | Três horários por dia (manhã, almoço e fim de tarde, no fuso de São Paulo), todos na mesma leitura de pauta. Agendamentos antigos de teste ficam desativados no canvas |
| Agendamento semanal (caminho A) | Educacional | Segunda, quarta e sexta de manhã; percorre todas as subcategorias elegíveis |
| Webhook de notícia (caminho B) | Educacional | Recebe URL, título, descrição e texto de uma notícia e gera um post numa categoria fixa, usando a notícia como gancho factual e citando a fonte |
| Formulário de pauta manual (caminho C) | Educacional | Página única, com acesso restrito ao time, com categoria, tema, nome e ID do Slack; gera um post sobre o tema pedido, com aprovação antes de publicar |
| Gatilhos manuais | Ambos | Para testes, com filtro de teste desativado por padrão |

## Pauta

| Função | O que faz |
|---|---|
| Seleção de notícia | Filtra artigos dos últimos 30 dias, ainda não usados no blog e com nota mínima; ordena por nota e depois por data; pega o primeiro. Sem artigo elegível, a execução falha de forma explícita |
| Leitura de categorias | Lê a planilha de categorias: id no WordPress, nome, nível, categoria pai, prompt do ramo e prompt da subcategoria |
| Herança de prompt | Se a linha não tem prompt do ramo, sobe a árvore pela categoria pai (até 5 níveis) até achar um |
| Árvore de ids | Coleta os ids da raiz até a subcategoria (até 6 níveis), para o post aparecer em toda a hierarquia |
| Filtros de elegibilidade | Mantém só os ramos escolhidos e exclui a categoria de parceiros. Um filtro de teste, desativado, serve para isolar uma subcategoria |
| Seleção da linha do formulário | Na pauta manual, acha a linha da categoria escolhida pelo par nome e categoria pai (há nomes repetidos em ramos diferentes) e avisa no log se a planilha e o formulário divergirem |
| Histórico agregado | Lê a aba de histórico e colapsa tudo em um item, para não multiplicar execuções nos nós seguintes |

## Geração do texto

| Função | O que faz |
|---|---|
| Montagem do input | Junta categoria, prompt combinado, histórico de títulos e tags da subcategoria, tema obrigatório (pauta manual), notícia (webhook) e bloco de revisão (recusa) |
| Agente editor-chefe | Orquestra os sub-agentes de editoria por MCP e devolve o JSON do post |
| Modelo com reserva | Modelo principal da OpenAI e modelo do Gemini como reserva automática |
| Memória curta | Janela de 20 mensagens; no educacional, isolada por subcategoria |
| Parse robusto | Extrai o JSON (objeto, string com JSON embutido ou item cru), limpa escapes, emojis e markdown do título, completa campos faltantes por derivação e trunca nos limites de SEO |

## Capa

| Função | O que faz |
|---|---|
| Agente de prompt de imagem | No automático, escolhe entre quatro estilos visuais a partir do texto. No educacional, recebe só metadados (ramo, categoria, título e tema central) e segue um mapa de estilo por matéria ou profissão. Ambos proíbem clichês visuais e texto na imagem |
| Geração | Modelo de imagem do Gemini, com retentativa |
| Conferência | Mede o tamanho do arquivo gerado; se for zero bytes, gera de novo uma vez. Na dúvida (sem sinal de tamanho), assume válida |
| Arquivo | Salva a capa no Drive com o slug como nome e baixa de volta o binário para o upload |

## Publicação

| Função | O que faz |
|---|---|
| Mídia | Upload multipart para a biblioteca de mídia e atualização do texto alternativo |
| Post | Criação do post no tipo de post do blog, já publicado, com título, slug, conteúdo e resumo |
| SEO | Campos ACF de título e descrição de SEO, imagem, texto alternativo, indexação e canonical |
| Categorias | Atualização da taxonomia com a lista de ids da árvore (educacional) ou com as categorias fixas (automático) |
| Resultado | Consolida id do post, links público, de edição e da API, id da imagem e SEO |

## Registro e memória

| Função | Workflow | O que faz |
|---|---|---|
| Marcação do artigo | Automático | Atualiza a linha do artigo (casando pelo link) como usado e grava o link do post. É o que impede o mesmo artigo de voltar |
| Histórico de posts | Educacional | Append de data, categoria, título, tags de abordagem, tema central, slug, links e ids. É a memória anti-repetição da próxima execução |
| Pendentes | Educacional, pauta manual | Uma linha por tentativa com a prévia em markdown, antes da aprovação |

## Aprovação (pauta manual)

| Função | O que faz |
|---|---|
| Controle de acesso | Quem não passa vê uma página de recusa explicando que nada foi gerado |
| Prévia | Duas versões do post: HTML para a tela (com escape de HTML no que vem do agente) e markdown para a planilha |
| Resolução do destinatário | Aceita ID de membro do Slack colado direto; resolve e-mail, nome e handle quando a credencial tem o escopo de leitura de usuários |
| Link de aprovação | DM para quem pediu e cópia para o dono do fluxo, que informa se a DM e o registro funcionaram |
| Página de aprovação | Prévia renderizada, decisão (aprovar ou recusar) e campo de ajustes |
| Revisão | Refaz o input com a versão recusada e os ajustes pedidos; instrução genérica se os ajustes vierem vazios; limite de três revisões |
| Aviso final | Depois de publicar, manda o link do post a quem pediu |

## Notificações

| Workflow | Mensagens |
|---|---|
| Automático | Três mensagens em paralelo: DM ao dono do fluxo e dois canais, com título, link do post e link da fonte |
| Educacional | DM ao dono do fluxo a cada post, com ramo, título, link do post e link de edição; na pauta manual, também o link de aprovação e o aviso de publicação a quem pediu |

No educacional, todas as mensagens vão sem preview de link.

## Utilitários fora do pipeline

O workflow automático guarda no canvas três pequenas cadeias manuais, sem gatilho, usadas para publicar assets num
bucket S3 que serve de CDN: subir uma imagem a partir de uma URL, subir a imagem mais recente de uma pasta do Drive e
listar o conteúdo do bucket com URL, tamanho e data. Não fazem parte da publicação.
