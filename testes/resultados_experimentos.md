# Resultados dos experimentos — Prompt V1

## Objetivo

Avaliar o comportamento do primeiro prompt de classificação de mensagens,
utilizando três exemplos fictícios com diferentes níveis de complexidade.

## Teste 1 — Mensagem simples

**Entrada:**
Gostaria de saber como faço para realizar minha matrícula no próximo semestre e quais são os procedimentos necessários.

**Resultado obtido:**

Categoria: Matrícula

Justificativa: A mensagem trata da realização da matrícula para o próximo semestre e dos procedimentos necessários para efetivá-la.

**Avaliação:**
O modelo identificou corretamente a categoria Matrícula, apresentando uma justificativa compatível com a solicitação do estudante. Nesse caso, a mensagem possui informações claras e não apresenta ambiguidades, permitindo uma classificação direta.

## Teste 2 — Mensagem com assuntos misturados

**Entrada:**
Estou com dificuldade para acessar o ambiente virtual e também gostaria de saber se o pagamento da minha mensalidade foi confirmado.

**Resultado obtido:**

Categoria: Acesso ao ambiente virtual

Justificativa: A mensagem apresenta duas solicitações: dificuldade para acessar o ambiente virtual e confirmação do pagamento da mensalidade. O acesso ao ambiente virtual foi considerado o assunto principal.

**Avaliação:**
O modelo identificou os dois assuntos presentes na mensagem, demonstrando capacidade de interpretar diferentes solicitações em um mesmo texto. Entretanto, selecionou apenas uma categoria, conforme determinado pelo prompt. Como não foram estabelecidos critérios para definir qual assunto deveria ser considerado principal, a escolha pode variar em situações semelhantes.

## Teste 3 — Mensagem ambígua

**Entrada:**
Olá, estou com um problema e gostaria de ajuda para resolver.

**Resultado obtido:**

Categoria: Outros

Justificativa: A mensagem apresenta um pedido genérico de ajuda, sem especificar o problema ou indicar uma área de atendimento. Portanto, não é possível identificar uma categoria mais específica.

**Avaliação:**
O modelo classificou corretamente a mensagem como Outros, pois não havia informações suficientes para identificar o assunto da solicitação. A justificativa demonstrou que o modelo respeitou a orientação de não inventar informações ausentes no texto.

## Conclusão inicial

Os resultados dos três experimentos demonstraram que o Prompt V1 conseguiu realizar classificações coerentes em mensagens simples e ambíguas. O modelo identificou corretamente os assuntos apresentados e, quando não havia informações suficientes, utilizou a categoria "Outros", conforme estabelecido nas instruções.

Entretanto, o segundo teste evidenciou uma limitação relacionada às mensagens que apresentam mais de um assunto. Embora o modelo tenha reconhecido as duas solicitações, foi necessário selecionar apenas uma categoria, sem que houvesse critérios previamente definidos para determinar qual deveria ser considerada principal.

Dessa forma, os experimentos indicam que a utilização de LLMs pode contribuir para a classificação de mensagens, especialmente quando os estudantes apresentam suas solicitações em linguagem natural. Contudo, situações ambíguas ou com múltiplos assuntos exigem instruções mais específicas e podem necessitar de revisão humana.