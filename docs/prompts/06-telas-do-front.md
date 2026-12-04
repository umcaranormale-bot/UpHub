# Telas do front

## Prompt (v2)

```
Ligue a tela {tela} na API, sem mudar o visual do Figma.
- Use as funções de frontend/src/api; não chame fetch direto.
- Trate carregando, vazio e erro (a mensagem vem da API).
- Responsivo: nada pode passar da largura em 360, 390 e 768px; em 1440px, a tela
  tem que ficar igual, pixel a pixel.
- Entregue a branch com um PR por assunto. Não mexa em telas que outro membro está
  fazendo.
```

## Versões

| Versão | Mudança | Motivo |
|---|---|---|
| v1 | "complete todas as telas" | gerou um PR com 176 arquivos, que passou por cima do trabalho de um membro e foi revertido (PR #82) |
| v2 | uma tela por vez, um PR por assunto, e a regra de não mexer no trabalho dos outros | o front completo voltou depois por decisão da squad (PR #83), já revisado e testado |
