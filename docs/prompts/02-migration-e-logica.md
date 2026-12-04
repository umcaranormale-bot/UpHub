# Migration e lógica do back-end

## Prompt (v2)

```
Crie a V{n} ({tabela}) e a lógica em cima dela, para entrar num PR só (banco + back-end).

Contexto: Java 21, Spring Boot 4, Flyway com out-of-order=true, PostgreSQL 16.
Pacotes: controller (sem regra), service, repository, dto, e os motores em pacotes
próprios.

Regras:
- A migration é a fonte da verdade: chaves, CHECK e índices no SQL, não só na entidade.
- Erros com o status certo: 400 entrada inválida, 403 sem permissão, 404 não existe ou
  não é visível, 409 conflito de estado.
- Toda mudança de estado da candidatura passa pela MaquinaDeEstados.
- Escreva o teste JUnit da regra nova e rode `mvn verify` com banco limpo.
- Liste o que mudou no guia da API (função TypeScript, erros possíveis).
```

## Versões

| Versão | Mudança | Motivo |
|---|---|---|
| v1 | só "crie a tabela X" | a tabela saía sem CHECK e a regra ficava só no Java |
| v2 | regras de status HTTP, máquina de estados e teste obrigatório | dois serviços mudavam o estado da candidatura por fora da máquina |
