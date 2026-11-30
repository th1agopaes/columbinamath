# Métricas do projeto

Levantamento de 29/11/2026, feito na `main` no commit `0d3603a`, antes deste registro. Os números vêm do `git log`, da API do GitHub e do `pytest --cov`. As horas são estimadas, como explica a seção [Como as horas foram estimadas](#como-as-horas-foram-estimadas).

## Resumo

| Métrica | Valor |
|---|---|
| Período no repositório atual | 03/11 a 29/11/2026 (Sprints 2 e 3) |
| Horas de trabalho (estimadas) | 25 h: 22 h de Thiago e 3 h de Mônica |
| Commits na `main` | 46: 42 de Thiago e 4 do Dependabot |
| Pull Requests integrados | 44: 40 de Thiago e 4 do Dependabot |
| Issues | 32: 28 fechadas e 4 abertas |
| Story Points entregues | Sprint 1: 10 SP · Sprint 2: 14 de 24 SP · Sprint 3: 40 de 50 SP, em 29/11 |
| Testes automatizados | 97, com 98,9% de cobertura (o CI exige no mínimo 90%) |
| Linhas de código Python | 1.485 da aplicação e 851 de testes, sem contar as migrações |

## Métricas por membro

| Métrica | Thiago Paes de Barros Costa | Mônica Diglianne Paes de Barros Costa |
|---|---|---|
| Papel | Gestão do projeto, requisitos, modelagem, arquitetura e desenvolvimento | Validação do produto, demonstração de uso e elaboração das questões e respostas |
| Horas (estimadas) | 22 h | 3 h |
| Commits | 42 | 0 |
| Pull Requests | 40 | 0 |
| Linhas adicionadas e removidas | +10.941 e −3.905 | 0 |
| Tarefas | 32 issues abertas no GitHub, 28 delas concluídas | 2 tarefas fora do GitHub: as questões e respostas da Regra de sinais (US04) e a validação do produto |

As linhas não contam o `uv.lock`, os PDFs e as imagens, e incluem a documentação. O trabalho de Mônica não aparece no Git: as questões e respostas que ela elaborou entraram no projeto pelos commits de Thiago.

## Horas por fase

```mermaid
pie showData title Horas por fase (equipe, 25 h)
    "Planejamento" : 5.5
    "Requisitos, modelagem e arquitetura" : 2
    "Conteúdo" : 1.5
    "Implementação e testes" : 4.5
    "Configuração, qualidade e infraestrutura" : 5
    "Validação do produto" : 1.5
    "Documentação e apresentação" : 5
```

| Fase | Thiago | Mônica | Total |
|---|---|---|---|
| Planejamento (Scrum) | 5,5 h | — | 5,5 h |
| Requisitos, modelagem e arquitetura | 2,0 h | — | 2,0 h |
| Conteúdo (questões e respostas) | — | 1,5 h | 1,5 h |
| Implementação e testes | 4,5 h | — | 4,5 h |
| Configuração, qualidade e infraestrutura | 5,0 h | — | 5,0 h |
| Validação do produto | — | 1,5 h | 1,5 h |
| Documentação e apresentação | 5,0 h | — | 5,0 h |
| **Total** | **22,0 h** | **3,0 h** | **25,0 h** |

### Sessões de trabalho de Thiago

| Data | Horário aproximado | Horas | O que foi feito | Fases |
|---|---|---|---|---|
| 03/11 | 19h30 às 22h | 2,5 | Repositório, ferramentas e planejamento da Sprint 2 | Configuração (1,5) e planejamento (1,0) |
| 04/11 | 16h às 19h | 3,0 | ADR 0001, projeto Django com uv, Ruff e pre-commit | Arquitetura (0,5) e configuração (2,5) |
| 05/11 | 14h30 às 16h30 | 2,0 | Modelo de usuário e modelos de conteúdo | Implementação (2,0) |
| 09/11 | 12h às 14h | 2,0 | Correção com testes, páginas e Regra de sinais; visão, backlog e README; Sprint Review 2 | Implementação (1,5) e documentação (0,5) |
| 11 e 12/11 | noite | 3,0 | Auditoria do projeto, retrospectiva da Sprint 2 e plano da Sprint 3 | Planejamento (3,0) |
| 16/11 | 15h50 às 18h50 | 3,0 | Planejamento e replanejamento da Sprint 3, CI, Dependabot, requisitos e casos de uso | Planejamento (1,5), qualidade (0,5) e requisitos (1,0) |
| 25 e 26/11 | 23h30 à 1h20 | 2,0 | UC1 a UC4, API REST, containers, monitoramento e diagramas | Implementação (1,0), infraestrutura (0,5) e modelagem (0,5) |
| 26/11 | 11h50 às 12h30 e 13h às 15h50 | 3,5 | Estudo do código e demonstração no laboratório, na aula de Programação Web | Apresentação (3,5) |
| 29/11 | 21h às 22h | 1,0 | Métricas e ADR 0006 | Documentação (1,0) |

## Tamanho do código

| Parte | Linhas | Onde |
|---|---|---|
| Python: aplicação | 1.485 | `backend/`, sem migrações e testes |
| Python: testes | 851 | `tests.py` de cada app e `conftest.py` |
| Python: migrações | 388 | Geradas pelo Django |
| Templates HTML | 398 | `frontend/templates/` |
| CSS | 323 | `frontend/static/css/` |
| Configuração e infraestrutura | 902 | TOML, YAML, painel do Grafana, Dockerfile e scripts |
| Conteúdo (fixtures) | 497 | `backend/conteudos/fixtures/` |
| Documentação (Markdown) | 2.118 | `docs/` e arquivos README |

São 0,57 linha de teste para cada linha de Python da aplicação.

## Commits por tipo

| Tipo (Conventional Commits) | Commits | Exemplo |
|---|---|---|
| `feat` | 15 | `feat(turmas): criar turma e entrar com código de acesso` |
| `docs` | 14 | `docs(requisitos): registrar requisitos, casos de uso e rastreabilidade` |
| `chore` | 8 | `chore: configurar Ruff e pre-commit` |
| `fix` | 2 | `fix(infra): usar o worker gthread do Gunicorn e encerrar em até 5 s` |
| `ci` | 2 | `ci: verificar a aplicação no GitHub Actions` |
| `refactor` | 1 | `refactor: separar a camada de apresentação na pasta frontend` |

O pre-commit verifica o padrão desde 04/11. O único commit fora do padrão (`chore/frontend setup`, de 03/11) é anterior ao hook.

## Planejado e entregue por sprint

| Sprint | Período | Planejado | Entregue | Observação |
|---|---|---|---|---|
| 1 | Até 07/10/2026 | Não registrado | 10 SP | US01 a US03, no repositório v1, em React ([Sprint 1](../scrum/sprints/sprint-01.md)) |
| 2 | 10/10 a 09/11/2026 | 24 SP | 14 SP | Troca de stack no meio da sprint ([Sprint 2](../scrum/sprints/sprint-02.md)) |
| 3 | 10/11 a 07/12/2026 | 50 SP | 40 SP, em 29/11 | Faltam a #49 (5 SP, Must) e a #9 (5 SP, Should) ([Sprint 3](../scrum/sprints/sprint-03.md)) |

Na Sprint 3, os itens técnicos e de documentação passaram a ter estimativa, uma ação da retrospectiva da Sprint 2. Por isso, parte do aumento da velocidade vem de trabalho que antes ficava fora da conta.

## Qualidade

| Indicador | Valor |
|---|---|
| Testes por app | `conteudos` 25, `turmas` 25, `progresso` 18, `usuarios` 15, `api` 8, `config` 6 |
| Cobertura | 98,9% |
| Integração contínua | Hooks do pre-commit e testes com cobertura em todo Pull Request e em toda mudança na `main` |
| Dependências | 4 Pull Requests do Dependabot integrados |
| Tempo de resposta (RNF001) | 100% das respostas em até 2 s, com percentil 95 de 47,5 ms, no painel do Grafana em 26/11 ([ADR 0005](../arquitetura/adr/0005-monitoramento-com-prometheus-e-grafana.md)) |

## Como as horas foram estimadas

- **Thiago:** as sessões foram reconstruídas pelos horários dos commits e das conversas de trabalho, arredondadas para meia hora. Cada sessão foi dividida entre as fases do que foi feito nela.
- **Mônica:** estimativa informada pela equipe em 29/11/2026.
- **Fora da contagem:** a Sprint 1 (repositório v1), as Modelagens Parte I e II, feitas para Programação Web, o estudo individual e a gravação do vídeo da apresentação final (#49).

## Como recontar

Na raiz do repositório:

```bash
git shortlog -sne main
git log main --numstat --format= -- . ':!*uv.lock' ':!*.pdf' ':!*.png' | awk '{a+=$1; r+=$2} END {print "+" a, "-" r}'
gh issue list --state all --limit 200 | wc -l
```

Na pasta `backend/`:

```bash
uv run pytest --cov -q
```
