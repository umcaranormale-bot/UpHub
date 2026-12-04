# Revisão de PR

## Prompt (v3)

```
Revise o PR #{número} do {autor} no repositório umcaranormale-bot/UpHub.

1. Baixe a branch e rode `mvn -q verify` com o banco de teste local. Diga quantos testes
   passaram.
2. Compare com o PDF do desafio, as decisões dos mentores e o guia da API. Aponte só o
   que está errado ou faltando, com o motivo.
3. Teste cada endereço novo pela API, com o seed: o caso certo, o sem permissão (403),
   o que não existe (404) e o conflito (409). Anote o status real, não o esperado.
4. Entregue:
   - review em .md, agrupado por arquivo (📄), com "Mudança N": Onde, código
     // antes e // depois, imports e Por quê;
   - tabela de testes no Postman com o resultado esperado;
   - zip só com os arquivos alterados, já corrigidos e testados;
   - texto do PR em .md separado.
Não faça commit nem push.
```

## Versões

| Versão | Mudança | Motivo |
|---|---|---|
| v1 | "revise o PR e diga se está certo" | a resposta vinha genérica e sem o código que faltava |
| v2 | formato do review por arquivo, com antes/depois e tabela do Postman | o membro precisava copiar a correção sem adivinhar onde |
| v3 | passo 3: anotar o **status real** de cada teste | o guia afirmava 403 para candidatura de outra organização, e o servidor devolvia 404 (ver [falhas.md](falhas.md)) |
