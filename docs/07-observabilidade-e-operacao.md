# 07 · Observabilidade e operação

Retrato de agosto de 2026.

## O que se acompanha

| Sinal | Onde | O que mostra |
|---|---|---|
| Aviso de publicação | DM do Slack ao dono do fluxo (e dois canais, no automático) | Título, link público, link de edição e fonte |
| Histórico de posts | Planilha | Tudo o que o educacional publicou, por subcategoria |
| Artigos usados | Planilha | Quais notícias já viraram post e o link |
| Pendentes da pauta manual | Planilha | Cada tentativa, com o texto em markdown; serve para auditoria e para recuperar o texto se a execução for interrompida na aprovação |
| Cópia da aprovação | DM ao dono do fluxo | Se a DM para quem pediu foi entregue e se o registro na planilha funcionou |
| Execuções | Lista de execuções do n8n | Estado de cada rodada; o workflow de erro da instância cobre falhas não tratadas |
| Log do nó de seleção | Execução | Aviso quando a planilha tem mais subcategorias selecionáveis do que o formulário oferece |

## Leitura correta das execuções

Alguns comportamentos do n8n mudam a leitura do que aconteceu:

- **Execução em "waiting" para sempre.** Um nó de formulário de conclusão estaciona a execução com espera até o ano
  3000, mesmo depois de ela ter feito todo o trabalho. Por isso a tela final de conclusão foi removida do caminho de
  sucesso. A página de recusa de acesso ainda usa esse nó: muitas execuções "waiting" de poucos milissegundos indicam
  pedidos recusados, não falha do fluxo.
- **Escrita recusada pela planilha.** O append do Google Sheets recusa a escrita se o cabeçalho da aba não bate com
  o esquema salvo no nó, e o nó de registro segue em erro por desenho (para não travar a aprovação). Por isso a cópia
  do Slack traz uma linha com o status do registro.
- **Mensagem de erro do Drive.** Uma capa de zero bytes faz o Drive responder "recurso não encontrado", como se a
  pasta não existisse; a conferência de tamanho barra esse caso antes do upload.

## Runbooks

**Uma rodada do caminho A foi interrompida.** Ver na execução o último item processado. Com a proteção de capa, uma
falha no upload volta ao laço e só aquela subcategoria fica sem post. Se a falha foi em outro nó com tratamento
padrão, a rodada parou: as subcategorias restantes entram na rodada seguinte.

**Categoria nova ou renomeada na planilha.** Atualizar o snapshot de categorias, rodar o build, rodar os testes e
atualizar os campos do formulário. Até isso ser feito, o nó de seleção avisa no log, e uma categoria renomeada gera
erro explícito.

**Trocar o limite de revisões.** É parâmetro do script de build; regerar e testar.

**DM de aprovação não chegou.** Conferir a cópia enviada ao dono do fluxo: ela diz se a entrega direta falhou e traz
o link para repassar. Sem o escopo de leitura de usuários no app do Slack, só o ID de membro funciona.

**Rodapé do post mudou sem mudança no fluxo.** O prompt da subcategoria vem da planilha em tempo de execução e pode
ser editado por fora. Para diagnosticar, ler o input real do agente numa execução e datar a leitura da planilha.

**Testar uma subcategoria sem disparar a rodada inteira.** Apertar o filtro de teste para um id, habilitá-lo só no
rascunho, executar o rascunho em modo manual e restaurar, sem publicar a versão.

## Rotina

| Rotina | Frequência |
|---|---|
| Publicação automática | 3 vezes por dia |
| Rodada educacional | segunda, quarta e sexta |
| Regerar as opções do formulário | quando a planilha de categorias muda |
