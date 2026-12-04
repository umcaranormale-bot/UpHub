# Prompts que falharam

**1. "Revise o login e o cadastro e aponte os erros que encontrar."** Na primeira revisão, a IA leu o código e não apontou nenhum erro. Quando a squad testou no navegador, o cadastro sempre mostrava "Selecione o seu perfil.", porque o seletor tinha saído da tela e a validação dele tinha ficado.
**Ajuste:** o prompt passou a pedir a revisão junto com o teste clicado no navegador, com os caminhos de erro (senha errada, código já usado) e o F5 numa página logada.
**Validação:** com o prompt novo, a revisão apontou os três erros (cadastro, login sem vínculo e nova organização). A squad corrigiu e testou do cadastro até a área de cada tipo de organização.

**2. "Documente os erros da auditoria."** O guia dizia 403 para a candidatura de outra organização, mas o servidor responde 404, para não revelar que ela existe. Também dizia que a atribuição de avaliador ia para a auditoria, e não ia.
**Ajuste:** o prompt passou a pedir o status real de cada chamada, conferido na API.
**Validação:** o script de teste da auditoria, rodado contra a API, e a correção do guia antes de ir para o front.

**3. "Transcreva o vídeo do ensaio."** A primeira transcrição (Gemini) corrigiu as palavras e escondeu os trechos em que a dicção embolou ("edital" saía "digital").
**Ajuste:** o pedido passou a ser uma transcrição literal (Whisper), comparada com a do Gemini.
**Validação:** as duas transcrições lado a lado, conferidas nos quadros do vídeo de 5 em 5 segundos.
