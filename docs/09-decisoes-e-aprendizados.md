# 09 · Decisões e aprendizados

Retrato de agosto de 2026.

## Decisões (ADRs resumidos)

### ADR-01 · Dois workflows, uma metade de publicação

Notícia curada e conteúdo perene têm pautas, volumes e regras editoriais diferentes, mas a publicação é a mesma. A
separação deixou cada workflow simples e permitiu evoluir o educacional sem tocar no automático.

### ADR-02 · Configuração editorial na planilha

Prompt do ramo e prompt da subcategoria vivem numa planilha editada fora do fluxo. Ganho: ajustar tom e regras
sem mexer no workflow. Custo: o comportamento editorial muda sem commit, e o diagnóstico precisa ler o input real do
agente e datar a leitura da planilha.

### ADR-03 · Laço sequencial com lote 1

Um item por vez evita limite de taxa no WordPress, na planilha e nas APIs de IA. Aumentar o lote para 2 ou 3
aceleraria a rodada, com esse risco.

### ADR-04 · Memória anti-repetição por tags de abordagem

Cada post registra um tema central e tags de abordagem, e a lista da subcategoria volta ao agente na próxima
execução. É uma proteção por instrução, não por regra determinística, e está documentada como tal.

### ADR-05 · Regra de credibilidade no conteúdo educacional

Proibir invenção de fontes e exigir citações reconhecidas no corpo trocou o bloco de "fonte" no rodapé, que faz
sentido para notícia, por citação no texto, que faz sentido para conteúdo perene.

### ADR-06 · Pauta manual como terceira entrada, não como workflow novo

- **Opções:** um workflow separado para a pauta manual, ou uma entrada nova no educacional.
- **Decisão:** entrada nova, que converge no mesmo laço, com desvio para aprovação decidido pelo campo de origem.
- **Porquê:** reaproveita a cadeia inteira de geração, capa e publicação já estável. Os caminhos automáticos ganham
  só um nó de roteamento.

### ADR-07 · Prévia antes da imagem e do WordPress

O gate de aprovação fica logo depois do parse do agente. Recusar não gasta geração de capa nem cria nada no blog.

### ADR-08 · Formulário de página única, com opções geradas por build

Campos do gatilho de formulário do n8n são estáticos. Um formulário de várias páginas permitiria opções dinâmicas, ao
custo de mais telas. A escolha foi uma página só, com um dropdown cujo rótulo inclui a categoria pai (resolvendo os
nomes repetidos) e opções geradas a partir de um snapshot da planilha. Os dados (id, prompts, árvore) continuam vindo
da planilha ao vivo; o snapshot só alimenta os rótulos.

### ADR-09 · Aprovação na aba ou pelo link do Slack, sem tela final

O formulário de entrada não tem resposta imediata: sem ela, o n8n redireciona a própria aba para a página de
aprovação quando a prévia fica pronta, e a descrição e o botão avisam que a geração leva alguns minutos. Em paralelo,
quem pediu recebe por DM o link da mesma página, que é o caminho garantido se a aba for fechada. A tela de conclusão
no navegador foi removida, porque todo nó de conclusão deixa a execução em espera eterna e polui a lista de
execuções; quem aprova recebe o link do post por DM.

### ADR-10 · Uma execução só

Responder ao formulário na hora **e** continuar trabalhando exigiria quebrar a publicação numa segunda execução, com
webhook próprio, e reescrever as referências de cerca de oito nós da cadeia compartilhada com os caminhos
automáticos, justamente a parte estável. Ficou como opção, não como pendência.

### ADR-11 · Duas barreiras antes de publicar uma pauta manual

O formulário tem controle de acesso na entrada, com comparação tolerante a maiúsculas e espaços, coberta por teste,
e nenhuma pauta manual é publicada sem a aprovação humana do texto.

## Desafios de engenharia resolvidos

| Desafio | Restrição | Solução |
|---|---|---|
| Isolar falha de capa numa rodada de cerca de 25 posts | O gerador de imagem pode devolver um arquivo de zero bytes com status de sucesso, e o Drive responde "recurso não encontrado"; com o tratamento de erro padrão, um item pararia o laço | Conferência de tamanho com uma segunda tentativa, e saída de erro do Drive de volta ao laço |
| Referência de dados na cadeia de aprovação | `$json` é a saída do nó imediatamente anterior (Sheets ou Slack), não a prévia | Referência explícita ao nó da prévia; teste offline que reprova `$json` nesses nós |
| Visibilidade das escritas na planilha | O append do Sheets recusa a escrita quando o cabeçalho diverge do esquema do nó, e o nó de registro segue em erro por desenho | Cabeçalho alinhado ao esquema e status do registro exposto na cópia do Slack |
| Mudanças seguras num workflow em produção | O editor web guarda a própria cópia do rascunho e pode salvar por cima de mudanças feitas pela API | Reler antes de operar, publicar só após atualização confirmada e reconciliar por diff idempotente |
| Link de aprovação acessível pelo navegador | O n8n gera o link de retomada com o host da API, não o da interface | Troca de host no link, coberta por teste |
| Remover um banner fixo de todos os posts | Varredura de todos os nós mostrou uma única origem por workflow: o system message do agente | Remoção só no prompt, em todos os pontos onde a regra se repetia; teste que reprova qualquer nó que volte a referenciar o banner; confirmação em execução real |
| Disparo pelo MCP num workflow com vários gatilhos | O disparo pelo MCP usa o primeiro gatilho da lista de nós, que é o formulário | Desativar o gatilho de formulário só no rascunho e rodar o rascunho em modo manual |

## Lições

1. **Num laço de N itens, todo nó externo precisa de saída de erro de volta ao laço**, para que uma falha pontual
   custe um item, e não a lista.
2. **`$json` só serve para o nó imediatamente anterior.** Numa cadeia com Sheets ou Slack no meio, referencie a
   origem.
3. **Varrer os nós não cobre o prompt inteiro** quando metade dele vem de uma planilha em tempo de execução.
4. **Antes de "corrigir" um erro do validador, rode o nó original de produção por ele.** Dois falsos positivos foram
   identificados assim.
5. **Nó de conclusão de formulário encerra a execução.** Não há como responder e continuar na mesma execução.
6. **Teste real cedo, checagem offline para sempre.** Pontos de integração com a plataforma aparecem em execução
   real; cada um vira uma checagem offline permanente.

## Próximos passos registrados

- Liberar a resolução do destinatário por nome e e-mail, adicionando o escopo de leitura de usuários ao app do Slack.
- Ampliar o caminho A para os demais ramos de categorias (falta ajustar o filtro; a herança de prompt já resolve o
  resto).
- Exercitar o caminho de webhook com o gate de aprovação no lugar.
