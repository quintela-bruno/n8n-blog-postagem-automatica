# 08 · Qualidade e engenharia

Retrato de agosto de 2026.

## Workflow gerado por build

A versão em produção do workflow educacional (79 nós, 15 deles notas, 69 conexões) não é editada no editor do n8n.
Ela sai de um **script de build em Node.js** (cerca de 1.400 linhas) que lê o export do workflow original e aplica,
em seções numeradas:

| Seção do build | O que acrescenta ou altera |
|---|---|
| Opções do formulário | Gera as opções do dropdown a partir do snapshot da planilha, sem raízes e sem parceiros, com o pai no rótulo |
| Clones | Copia a cadeia de leitura do caminho agendado, com os mesmos parâmetros e credenciais, para a entrada do formulário |
| Entrada e gate | Formulário de página única com acesso restrito ao time e página de recusa |
| Aprovação | Prévia, registro de pendente, resolução do destinatário, mensagens, página de aprovação, decisão e ciclo de revisão |
| Proteção da capa | Conferência de tamanho, segunda tentativa e saída de erro do Drive de volta ao laço, nos três caminhos |
| Notas | Notas de documentação no canvas |
| Patch no montador de input | Tema obrigatório, origem e tentativa, de forma inerte nos outros caminhos |
| Patch no system message | Regra de precedência da pauta manual e instruções de revisão, aditivas |
| Remoção do banner | Retira do prompt todas as menções a um banner fixo que era anexado ao fim de cada post |
| Slack sem preview | `unfurl_links: false` em todas as mensagens |
| Sanidade | Checagens finais antes de gravar o arquivo |

**Diff contra o original, na entrada da pauta manual:** nenhum nó removido ou movido, `settings` idênticos, 52 dos 54
nós byte a byte iguais e uma conexão redirecionada (o parse do agente passou a ir para o nó de roteamento da aprovação
antes da etapa de categorias). Depois, mais dois nós existentes ganharam ajustes pontuais (o aviso a quem pediu e o
preview do Slack).

## Testes offline

Um script de teste em Node.js (cerca de 800 linhas) roda os nós de código do workflow gerado com o runtime do n8n
simulado (`$input`, `$('nó')`, `$runIndex`), avalia as expressões dos nós IF e de formulário e checa a topologia.
**235 checagens**, mais um bloco de 10 asserções para a remoção do banner, todas passando:

| Bloco | O que prova |
|---|---|
| Formulário | Ordem e tipo dos 5 campos, um dropdown só, as 52 opções sem raízes e sem parceiros, rótulos únicos, homônimos desambiguados, aviso de espera na descrição e no botão, e a **ausência** de resposta imediata (que quebraria o redirecionamento) |
| Gate | Palavra certa, com espaços, toda minúscula, toda maiúscula, sem o arroba, errada, vazia e ausente; ramo de recusa isolado |
| Capa | Zero bytes reprovado, tamanho normal aprovado, vírgula decimal, ausência de sinal assumindo válida, binário intacto, retry único sem ciclo, saída de erro do Drive voltando ao laço |
| Categoria | Herança de prompt, árvore de ids, os dois homônimos resolvendo para ids diferentes com o prompt do seu ramo |
| Prévia | Escape anti-injeção, ausência de tags não suportadas, markdown sem HTML residual, contagem de palavras, marcação de revisão |
| Aprovação | Prévia resolvendo para o corpo do post, opções da decisão, roteamento aprovar e recusar, e aprovação **antes** de imagem e WordPress |
| Nós de conclusão | Nenhum no caminho de sucesso, nenhum com ramo irmão, nenhum com formulário entre os descendentes |
| Referência de dados | Nenhum dos nós depois da prévia usa `$json`; todos leem do nó da prévia, e as mensagens e a descrição do formulário são resolvidas com dados de exemplo para garantir que nenhum rótulo sai vazio |
| Slack | Link de retomada presente, troca de host do link aplicada, DM pelo id resolvido, cópia ao dono do fluxo e tratamento de erro nos nós |
| Resolução do destinatário | ID colado (maiúsculo, minúsculo, com espaços), e-mail, nome de exibição, nome real e handle; ambiguidade recusada; mensagem específica de escopo faltando |
| Pendentes | Nó ativo, aba correta, coluna de quem pediu e tratamento de erro |
| Revisão | Bloco de revisão com ajustes e título recusado, preservação do tema, ajustes vazios e o limite parando sem publicar |
| Regressão | Montador de input nas três origens, gatilhos automáticos, convergência no laço e a cadeia do WordPress inteira |
| Banner | Nenhum nó do workflow referencia o banner removido |

Testes de regressão são obrigatórios quando se mexe num nó compartilhado pelos três caminhos, como o montador de
input.

## Validação contra a instância

Cada nó novo foi validado pela ferramenta de validação de configuração do MCP do n8n, só leitura. Dois falsos
positivos conhecidos foram documentados com o mesmo procedimento: rodar o nó **intocado do export** pelo validador
antes de "corrigir". Se o original de produção também falha, é rigor da ferramenta, não defeito.

## Testes reais

O teste offline não cobre renderização de formulário, chamadas de API e comportamento dos agentes. Três rodadas de
teste real calibraram quatro pontos de integração com a plataforma, e cada um virou uma checagem offline permanente:

1. o host do link de retomada do formulário: o n8n gera o da API, e o navegador precisa do da interface;
2. a referência de dados depois de um Sheets ou de um Slack: `$json` é a saída do nó imediatamente anterior, então
   os nós seguintes leem a prévia por referência explícita;
3. o preview de link do Slack, que precisa ser desligado além do preview de mídia;
4. a posição dos nós de conclusão, que o n8n não aceita no meio da cadeia quando o laço volta a um formulário.

Validações ponta a ponta registradas: uma execução disparada pelo MCP com dados de formulário (parou na espera, sem
tocar no WordPress), uma submissão real pelo navegador com 42 nós executados e o post publicado, duas rodadas
exercitando o ciclo de revisão e uma execução real confirmando a remoção do banner.

## Convenções

- **Nome de nó é contrato.** Expressões e o montador de input referenciam nós por nome; renomear exige varrer todas
  as referências.
- **Referência explícita à origem** em vez de `$json` sempre que houver Sheets ou Slack no meio da cadeia.
- **Notas do canvas não são fonte de verdade**; o parâmetro do nó é.
- **Prompt é comportamento.** Mudanças no system message alteram o resultado publicado mais do que mudanças de
  topologia. Uma regra repetida em vários pontos do prompt (bloco, checklist, descrição do output, parser e
  proibições) precisa ser alterada em todos, senão o agente recebe instrução contraditória.
- **Ler o input real do agente**, e não só os nós, porque parte do prompt vem da planilha em tempo de execução.

## Desenvolvimento com IA

A pauta manual, a proteção de capa, os testes e a documentação foram desenvolvidos com Claude Code como par de
programação, usando o MCP do n8n em modo leitura para inspecionar workflows e execuções e o validador de nós antes de
gerar qualquer configuração.
