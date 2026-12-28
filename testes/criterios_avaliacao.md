
# Critérios de avaliação dos prompts

## Objetivo

Definir critérios para avaliar a qualidade das respostas geradas pelos prompts de classificação de mensagens de estudantes.

## Critérios

| Critério | O que será avaliado |
|---|---|
| Classificação correta | Se a categoria identificada corresponde ao assunto principal da mensagem. |
| Aderência ao assunto | Se a justificativa considera corretamente o conteúdo apresentado pelo estudante. |
| Clareza | Se a justificativa é compreensível e objetiva. |
| Completude | Se todos os aspectos relevantes da mensagem foram considerados. |
| Ausência de informações inventadas | Se o modelo evita acrescentar informações que não aparecem na mensagem. |
| Respeito ao formato | Se a resposta segue a estrutura solicitada pelo prompt. |
| Indicação de incerteza | Se o modelo reconhece quando não possui informações suficientes para classificar uma mensagem. |
| Encaminhamento humano | Se identifica situações que precisam de análise da equipe responsável. |

## Escala de avaliação

Cada critério será avaliado da seguinte forma:

- **0 — Não atende:** o resultado não cumpre o critério.
- **1 — Atende parcialmente:** cumpre o critério, mas apresenta limitações.
- **2 — Atende:** cumpre o critério adequadamente.
- **N/A — Não se aplica:** o critério não é pertinente ao caso analisado.

## Observações

Os resultados serão avaliados considerando as características de cada mensagem e as instruções de cada versão do prompt.

A classificação correta será considerada um critério central. Também serão observadas situações em que o modelo deve reconhecer limitações ou encaminhar a solicitação para análise humana.

As respostas não serão consideradas confiáveis apenas por apresentarem uma justificativa bem escrita.
