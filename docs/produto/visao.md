# Visão do Produto - ColumbinaMath

## Visão do Produto

Para estudantes do Ensino Médio que precisam revisar e fortalecer seus conhecimentos fundamentais de matemática, o ColumbinaMath é uma aplicação web de apoio à revisão e à prática que organiza os conteúdos em uma sequência de explicações, exemplos resolvidos e exercícios com correção imediata e resolução explicada.

Diferente de uma revisão baseada apenas em acompanhar uma playlist de videoaulas, nosso produto propõe um percurso de estudo em que o estudante consulta uma explicação, responde a exercícios e recebe a correção de suas respostas dentro da própria aplicação. Além disso, quando a resposta está errada, o produto indica qual erro comum provavelmente levou àquela alternativa.

## Público-alvo

Estudantes do Ensino Médio que precisam revisar ou fortalecer seus conhecimentos fundamentais de matemática, inclusive para acompanhar as aulas, preparar-se para provas e ingressar no Ensino Superior.

## Necessidade

A proposta surgiu da observação sobre dificuldades com operações básicas, regras de sinais, ordem das operações e frações entre colegas do Ensino Médio e da faculdade.

Os dados oficiais reforçam essa observação: no PISA 2022, 73% dos estudantes brasileiros ficaram abaixo do nível básico de proficiência em matemática (nível 2), enquanto a média dos países da OCDE foi de 31% ([Inep](https://www.gov.br/inep/pt-br/assuntos/noticias/acoes-internacionais/divulgados-os-resultados-do-pisa-2022)).

Essas observações motivam a investigação da necessidade de uma revisão organizada dos fundamentos matemáticos. Ainda será necessário conversar com estudantes do Ensino Médio para identificar suas principais dificuldades, conhecer seus hábitos de estudo e avaliar a utilidade da solução proposta.

## Categoria do produto

Aplicação web educacional de apoio à revisão e à prática de matemática básica, desenvolvida em Python com Django.

A experiência reúne explicações, exemplos resolvidos e exercícios organizados por conteúdo. Após enviar uma resposta, o estudante consulta a correção, o feedback do erro comum e uma resolução explicada.

A trilha atual oferece **Operações básicas** e **Regra de sinais**. Os demais conteúdos aparecem na trilha como "Em breve".

## Concorrência

A análise preliminar considera três alternativas que estudantes podem utilizar para revisar matemática básica.

| Alternativa | Recursos identificados |
|---|---|
| Khan Academy | Conteúdos de aritmética, exercícios e recursos de ajuda com dicas e explicações. |
| Professor Ferretto - curso gratuito de Matemática Básica | Videoaulas organizadas, exercícios e materiais de apoio. |
| Brasil Escola | Conteúdos explicativos e listas de exercícios com respostas comentadas, como a lista sobre expressões numéricas. |

As alternativas analisadas já oferecem recursos de explicação e prática. Portanto, a presença de exercícios com resolução explicada não constitui, isoladamente, um diferencial exclusivo do ColumbinaMath.

Por isso, a hipótese de diferenciação adotada na Sprint 1 é o **feedback por erro comum**: cada alternativa errada de um exercício é construída a partir de um erro típico (por exemplo, esquecer o "vai um" na adição ou o zero no quociente da divisão), e o feedback explica aquele erro específico, em vez de apenas mostrar a resposta correta. Essa hipótese ainda precisa ser validada com estudantes.

## Benefícios

Benefícios esperados, ainda sujeitos à validação com o público-alvo:

- Facilitar a revisão dos fundamentos por meio de uma sequência organizada de conteúdos.
- Apoiar a compreensão dos procedimentos matemáticos com explicações e exemplos resolvidos.
- Permitir que o estudante confira suas respostas e compare seu raciocínio com a resolução apresentada.
- Apoiar o estudo autônomo e a identificação de conteúdos que precisam ser revisados.
- Permitir o estudo no computador ou no celular, nos modos claro e escuro.

## Proposta de valor única

O ColumbinaMath propõe reunir revisão e prática dos fundamentos matemáticos em um percurso integrado: compreender uma explicação, acompanhar um exemplo, responder a exercícios e consultar a correção explicada.

O elemento central da proposta é o feedback por erro comum: ao errar, o estudante descobre qual raciocínio o levou à alternativa escolhida, o que ajuda a identificar a lacuna específica a ser revisada.

Os conteúdos são organizados em uma trilha de pré-requisitos (operações básicas, regra de sinais, ordem das operações, frações, porcentagem, potências e juros), já que cada fundamento depende dos anteriores.

A combinação desses recursos também está presente em outras soluções. Portanto, sua adequação ao público-alvo e sua diferenciação em relação às alternativas serão avaliadas por meio de comparação e testes com estudantes.

## Histórico

- **Sprint 1:** primeira versão em React, num repositório que foi excluído ([registro da Sprint 1](../scrum/sprints/sprint-01.md)).
- **Sprint 2:** migração para Python com Django, mantendo a proposta e o conteúdo da Sprint 1. A decisão está registrada no [ADR 0001](../arquitetura/adr/0001-troca-de-stack-para-django.md).
