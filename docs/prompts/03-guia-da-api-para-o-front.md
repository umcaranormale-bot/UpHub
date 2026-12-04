# Guia da API para o front

## Prompt (v2)

```
Atualize o Guia da API para o front-end com os endereços do controller {nome}.

Para cada endereço: método e caminho, quem pode chamar, corpo, resposta, erros reais
(confira chamando a API, não pelo código) e a função TypeScript pronta para colar em
frontend/src/api/{arquivo}.ts, usando o `requisicao` do cliente.ts.
Traga só os .ts que ainda não existem na main do frontend.
Gere em PDF, com uma seção "Do cadastro ao primeiro acesso" quando mexer em login.
```

## Versões

| Versão | Mudança | Motivo |
|---|---|---|
| v1 | descrever os endereços | a frente de front não sabia transformar a descrição em código |
| v2 | função TypeScript pronta, erros conferidos na API e só os .ts novos | nomes de função errados no guia (`cadastrarSolicitacaoProvedor` em vez de `pedirPermissao`) |
