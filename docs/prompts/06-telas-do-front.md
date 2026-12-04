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
| v1 | ligar a tela na API, com carregando, vazio e erro | primeira versão |
| v2 | regra de responsividade: nada passa da largura em 360, 390 e 768px, e o desktop fica igual pixel a pixel | a auditoria no celular achou telas passando da largura (até 887px numa tela de 390px) |
