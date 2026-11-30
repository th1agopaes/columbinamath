# ADR 0006: Começar por um monólito modular, sem microsserviços

- **Status:** Aceito
- **Data:** 2026-11-29 (registro de uma decisão em vigor desde 04/11/2026)
- **Autor:** Thiago Paes de Barros Costa

## Contexto

A disciplina de Engenharia de Software apresenta a arquitetura orientada a microsserviços. O material mostra os benefícios, como escalabilidade, uso adequado de recursos e liberdade de linguagem, e também os desafios: as oito falácias da computação distribuída, as transações distribuídas, a troca de ACID por consistência eventual, o monitoramento de cada serviço, o versionamento e a maturidade em DevOps que tudo isso exige.

O ColumbinaMath tem um desenvolvedor, quatro partes de domínio (usuários, conteúdos, progresso e turmas) e a carga de uma turma de escola. Essas partes são muito ligadas:

- Uma tentativa liga um aluno a um exercício.
- O desempenho de uma turma junta usuários, turmas e tentativas numa única consulta.

Desde a troca de stack ([ADR 0001](0001-troca-de-stack-para-django.md)), o projeto é uma aplicação Django só. Esta decisão registra por que ela continua assim.

## Decisão

O ColumbinaMath é um **monólito modular**: um processo, um banco de dados e uma implantação, divididos em apps do Django por domínio.

| App | Responsabilidade |
|---|---|
| `usuarios` | Contas, login por e-mail e perfis ([ADR 0003](0003-perfis-de-usuario-em-tabela-unica.md)) |
| `conteudos` | Trilha, exercícios, erros comuns e correção |
| `progresso` | Tentativas e cálculo do progresso |
| `turmas` | Turmas, código de acesso e desempenho |
| `api` | API REST somente leitura, a fronteira para clientes externos |

Cada app tem seus models, views, rotas e testes, e os templates ficam numa pasta por app em `frontend/` ([ADR 0002](0002-camada-de-apresentacao-na-pasta-frontend.md)). Se um dia for preciso separar um serviço, a separação começa por uma app, a partir de uma fronteira que o uso já mostrou.

## Alternativas consideradas

- **Microsserviços por domínio (usuários, conteúdos, progresso e turmas).**
  Descartada: o desempenho da turma, hoje uma consulta, viraria chamadas entre três serviços pela rede. A gravação de uma tentativa precisaria de consistência entre serviços. Seriam quatro implantações e quatro bancos para monitorar, num projeto de uma pessoa com prazo de um mês. O custo extra dos microsserviços, que o material cita como *Microservice Premium*, só compensa em sistemas bem mais complexos.
- **Front-end separado consumindo uma API.**
  Tratada no [ADR 0002](0002-camada-de-apresentacao-na-pasta-frontend.md): descartada para a interface; a API REST existe para outros clientes.

## Consequências

### Positivas

- Uma implantação: o container da aplicação e o do banco ([ADR 0004](0004-postgresql-e-containers.md)).
- As transações e as chaves estrangeiras do banco garantem a consistência, como na tentativa ligada ao aluno e ao exercício.
- Os testes rodam juntos e rápido: 97 testes em menos de 20 segundos.
- As apps deixam as fronteiras visíveis, o que prepara uma separação futura.

### Negativas

- A aplicação escala como um bloco. Hoje roda com um processo do Gunicorn ([ADR 0005](0005-monitoramento-com-prometheus-e-grafana.md)).
- Uma falha grave derruba o produto inteiro.
- As fronteiras dependem de disciplina, não da rede. Já existem duas dependências no sentido contrário: `Aluno.calcular_progresso()` e `Aluno.entrar_turma()`, em `usuarios`, usam `progresso` e `turmas`, com import local, para seguir o diagrama de classes. Numa separação, elas seriam as primeiras a revisar.

## Referências

- Material da disciplina: *Arquitetura orientada a microsserviços*.
- Martin Fowler, [Monolith First](https://martinfowler.com/bliki/MonolithFirst.html) (2015): sistemas de microsserviços bem-sucedidos costumam começar como monólitos, e as fronteiras certas aparecem com o uso.
- Martin Fowler, [Microservice Premium](https://martinfowler.com/bliki/MicroservicePremium.html).
