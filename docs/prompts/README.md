# Prompts do Up Hub

Os prompts que a Squad 3 usou com IA para construir o Up Hub. O produto **não chama nenhuma API de IA**: o matching, a elegibilidade e a máquina de estados são regras explícitas, com testes, porque o desafio pede que cada nota e cada recusa tenham explicação. A IA entrou no **desenvolvimento**: escrever e revisar código, gerar guias para as frentes, testar e preparar a apresentação.

## Ferramentas

| Ferramenta | Plano | Uso |
|---|---|---|
| Claude (Anthropic) | Pro, conta do Scrum Master | revisão de PRs, lógica do back-end, migrations, guias da API para o front, testes de ponta a ponta, roteiro e ensaio da apresentação |
| Gemini (Google) | gratuito | transcrição e avaliação do vídeo de ensaio, comparada com a transcrição do Whisper |
| Whisper medium (local, sherpa-onnx) | gratuito | transcrição literal do ensaio, para achar dicção e muletas |

## Os arquivos

| Arquivo | Para quê |
|---|---|
| [00-instrucoes-de-sistema.md](00-instrucoes-de-sistema.md) | as instruções fixas (o "prompt de sistema") usadas em toda conversa |
| [01-revisao-de-pr.md](01-revisao-de-pr.md) | revisar o PR de um membro e devolver o review no formato da squad |
| [02-migration-e-logica.md](02-migration-e-logica.md) | gerar a migration do Flyway e a lógica do back-end em cima dela |
| [03-guia-da-api-para-o-front.md](03-guia-da-api-para-o-front.md) | gerar o guia em PDF com as funções TypeScript de cada endereço |
| [04-teste-de-ponta-a-ponta.md](04-teste-de-ponta-a-ponta.md) | testar um fluxo na API e no navegador antes do merge |
| [05-roteiro-e-ensaio.md](05-roteiro-e-ensaio.md) | montar o roteiro da apresentação e avaliar o vídeo do ensaio |
| [06-telas-do-front.md](06-telas-do-front.md) | ligar telas na API e deixar responsivo |
| [falhas.md](falhas.md) | prompts que falharam, como foram ajustados e como o resultado foi validado |

## Rastreabilidade

Cada prompt (arquivos 00 a 06) tem uma seção **Versões**, com o que mudou e o motivo. As mudanças entram por pull request, então o histórico do Git mostra quem mudou o quê e quando:

```
git log --follow -p docs/prompts/01-revisao-de-pr.md
```

## Regras que valem para todos

- Nenhuma senha, token ou `.env` vai no prompt. Linha de conexão vai com a senha em asteriscos.
- Toda saída da IA é conferida antes de entrar na `main`: compilação, testes do `mvn verify`, CI do PR e teste manual (Postman, Swagger ou navegador).
- A IA não decide regra de negócio: as regras vêm do PDF do desafio e das respostas dos mentores. Quando a IA propõe uma regra, ela vira pergunta para os mentores.
