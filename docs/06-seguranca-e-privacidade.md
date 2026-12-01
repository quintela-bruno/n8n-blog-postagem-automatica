# 06 · Segurança, privacidade e integridade do conteúdo

Retrato de agosto de 2026. Os riscos principais deste projeto não são vazamento de dados pessoais, porque o conteúdo
publicado é público por natureza. São três: **publicar algo errado num site público**, **publicar algo inventado** e
**alterar a produção por engano**.

## Publicação pública sem revisão nos caminhos automáticos

Os caminhos automáticos publicam direto, sem rascunho. Isso é deliberado (volume e regularidade), e por isso as
proteções ficam antes da publicação:

| Proteção | Onde |
|---|---|
| Contrato do post garantido por parser estruturado e por parse em código com fallbacks e truncamento | Educacional |
| Texto alternativo serializado com `JSON.stringify`, com valor padrão | Educacional |
| Seleção determinística da pauta (filtro, ordenação, limite 1) e marcação de "usado" após publicar | Automático |
| Revisão humana obrigatória antes de publicar | Pauta manual |

## Integridade do conteúdo

O workflow educacional tem uma regra de credibilidade no system message do editor-chefe:

- proibido inventar dados, estudos, autores ou citações;
- pelo menos duas citações no corpo do texto, com fontes verificáveis e reconhecidas (órgãos oficiais de educação e
  estatística, organismos internacionais, normas técnicas, autores clássicos e livros didáticos de uso amplo);
- se não houver fonte segura para um ponto, reformular como princípio amplamente aceito, em vez de citar algo
  fictício;
- frases genéricas como "estudos mostram que" são proibidas;
- conteúdo perene: sem linguagem de notícia ("hoje", "esta semana") e sem chamada de venda no fechamento.

No automático, a atribuição é feita por um bloco de fonte com o link do artigo original no fim do post.

## Alterações em produção

Os dois workflows publicam conteúdo público. As regras de trabalho registradas no projeto:

- contra o n8n, usar apenas ferramentas de leitura (detalhes do workflow, busca de execuções, leitura de execução);
- atualizar, publicar, despublicar, arquivar ou executar só com pedido explícito;
- toda mudança nasce no build e é testada offline antes de ir ao n8n;
- testes de publicação real feitos com o filtro de teste ligado só no rascunho, sem publicar a versão;
- o workflow educacional em produção é tratado com o mesmo cuidado do automático: uma execução manual do caminho A
  publica um post por subcategoria elegível.

## Pauta manual: autorização e entrada de terceiros

| Ponto | Tratamento |
|---|---|
| Quem pode pedir | Formulário com acesso restrito ao time e aprovação humana do texto antes de publicar |
| Texto do agente na prévia | Título e valores passam por escape de HTML antes de ir para a página de aprovação; o agente não injeta marcação na tela |
| HTML da prévia | Só tags básicas, porque a descrição do formulário renderiza HTML de forma limitada |
| Destinatário da DM | ID de membro colado é usado direto; nome ou e-mail só com o escopo de leitura de usuários; correspondência ambígua é recusada com explicação, em vez de mandar para a pessoa errada |
| Falhas do Slack e da planilha | Os nós de notificação e de registro seguem em erro, para não impedir a tela de aprovação de abrir; a cópia ao dono do fluxo diz se a DM e o registro funcionaram |

## Dados pessoais

O fluxo não trata dado pessoal de aluno. Na pauta manual, o formulário recebe o nome e o ID do Slack de quem pediu,
que vão para a prévia, para a aba de pendentes e para as mensagens. As credenciais (WordPress, Google, OpenAI, Slack,
AWS) ficam no cofre do n8n e são referenciadas por nome.

## Falhas isoladas por desenho

| Falha | Tratamento |
|---|---|
| Capa de zero bytes devolvida como sucesso | Conferência de tamanho e uma segunda tentativa |
| Erro no upload da capa para o Drive | Saída de erro do nó volta ao laço: só aquela subcategoria fica sem post na rodada |
| Limite de revisões atingido | Erro explícito e nada é publicado, em vez de publicar algo recusado |
| Categoria renomeada na planilha | Erro explícito em vez de post na categoria errada |
