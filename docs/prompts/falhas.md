# Prompts que falharam

**1. "Complete todas as telas do front."** A IA trocou a pasta `frontend/src` inteira (176 arquivos) num PR só. O código funcionava, mas passava por cima das telas que o Chrystian estava fazendo, e a squad perdia a autoria do trabalho.
**Ajuste:** o PR foi revertido (#82), e o prompt passou a pedir uma tela por vez, um PR por assunto e nenhuma mudança em telas de outro membro.
**Validação:** `git diff` vazio contra o commit anterior, CI verde e, quando o front completo voltou (#83), o roteiro inteiro clicado no Playwright (37 de 37 passos).

**2. "Veja se o login e o cadastro funcionam."** A IA leu o código e respondeu que estava tudo certo. No navegador, o cadastro sempre mostrava "Selecione o seu perfil.", porque o seletor tinha saído da tela e a validação dele tinha ficado.
**Ajuste:** o prompt passou a exigir o clique no navegador, com os caminhos de erro e o F5.
**Validação:** o teste no Playwright mostrou os três erros (cadastro, login sem vínculo e nova organização). A correção foi testada do cadastro até a área do papel.

**3. "Documente os erros da auditoria."** O guia dizia 403 para a candidatura de outra organização, mas o servidor responde 404, para não revelar que ela existe. Também dizia que a atribuição de avaliador ia para a auditoria, e não ia.
**Ajuste:** o prompt passou a pedir o status real de cada chamada, conferido na API.
**Validação:** o script de teste da auditoria, rodado contra a API, e a correção do guia antes de ir para o front.

**4. "Transcreva o vídeo do ensaio."** A primeira transcrição (Gemini) corrigiu as palavras e escondeu os trechos em que a dicção embolou ("edital" saía "digital").
**Ajuste:** o pedido passou a ser uma transcrição literal (Whisper), comparada com a do Gemini.
**Validação:** as duas transcrições lado a lado, conferidas nos quadros do vídeo de 5 em 5 segundos.
