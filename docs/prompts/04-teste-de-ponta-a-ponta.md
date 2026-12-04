# Teste de ponta a ponta

## Prompt (v2)

```
Antes do merge, teste o fluxo {fluxo} de ponta a ponta:
1. Suba o back-end da branch com um banco local novo e rode o seed da apresentação.
2. Suba o front da branch (npm run dev).
3. No Playwright, clique como uma pessoa: cada passo com o resultado esperado e o
   resultado real. Inclua os caminhos de erro (senha errada, código já usado, sem
   permissão) e o F5 numa página logada.
4. Rode tsc -b, lint e vite build.
Responda com a tabela de testes. Se algo falhar, mostre a linha do erro antes da
correção.
```

## Versões

| Versão | Mudança | Motivo |
|---|---|---|
| v1 | "revise o login e o cadastro e aponte os erros" | a IA leu o código e não apontou erro; na tela, o cadastro estava bloqueado (ver [falhas.md](falhas.md)) |
| v2 | clicar no navegador, com casos de erro e F5 | o F5 numa página logada mandava para /entrar, e só apareceu clicando |
