# Sprint 01 - ColumbinaMath

> **Registro reconstruído em 29/11/2026.** O documento original estava no repositório `columbinamath-v1`, que foi excluído. Este registro reúne o que os documentos do repositório atual contam sobre a Sprint 1. O que não foi registrado aparece como "não registrado".

## Datas

- Início: não registrado.
- Sprint Review: 07/10/2026.

## Contexto

Primeira sprint do ColumbinaMath em Extensão I. O produto foi construído em React e JavaScript, num repositório próprio, sem as práticas adotadas a partir da Sprint 2 (issues, Pull Requests, CI e documentação em `docs/`).

## Meta da Sprint

Não registrada. Pelo que foi entregue, a sprint cobriu o percurso de Operações básicas: ver os conteúdos, estudar uma explicação e praticar com correção explicada.

## Itens entregues

| Item | História | MoSCoW | Estimativa | Resultado |
|---|---|---|---|---|
| US01 | Visualizar conteúdos | Must | 2 SP | Concluído |
| US02 | Acessar uma explicação | Must | 3 SP | Concluído |
| US03 | Resolver exercícios e receber correção explicada | Must | 5 SP | Concluído |

**Story Points:** 10 SP entregues. O total planejado não foi registrado.

Os critérios de aceitação de cada história estão no [Product Backlog](../product-backlog.md).

## O que foi construído

- A trilha de conteúdos, com Operações básicas disponível (adição, subtração, multiplicação e divisão).
- A explicação de cada operação, com exemplo resolvido.
- Exercícios de múltipla escolha com a resolução explicada.
- A hipótese de diferenciação do produto: o **feedback por erro comum**. Cada alternativa errada nasce de um erro típico, como esquecer o "vai um" na adição ou o zero no quociente da divisão ([Visão do produto](../../produto/visao.md)).

## O que a Sprint 1 deixou para as seguintes

- **Correção no navegador:** as respostas corretas eram enviadas ao navegador, onde o estudante podia consultá-las. Isso pesou na troca de stack e na correção no servidor ([ADR 0001](../../arquitetura/adr/0001-troca-de-stack-para-django.md)).
- **Migração:** a visão do produto, o backlog e os conteúdos de Operações básicas foram migrados para o repositório atual na [Sprint 2](sprint-02.md) (#4, #5 e #6).

## Retrospectiva

O registro original da retrospectiva se perdeu com o repositório. A ação conhecida, aplicada na Sprint 2, foi **planejar a sprint antes de começar a implementação**.
