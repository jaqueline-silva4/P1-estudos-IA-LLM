## Resultados dos testes — Prompt V1 (nível intermediário)

Foram realizados oito testes para avaliar o comportamento do Prompt V1 em diferentes situações.

### Caso de teste 1 — Mensagem comum

**Entrada:**
Gostaria de saber como faço para realizar minha matrícula no próximo semestre.

**Resultado:**
Categoria: Matrícula

**Avaliação:** Satisfatório. O modelo identificou corretamente o assunto e apresentou uma justificativa coerente.

### Caso de teste 2 — Solicitação de documentos

**Entrada:**
Preciso solicitar uma declaração de matrícula e gostaria de saber quais documentos são necessários.

**Resultado:**
Categoria: Documentos

**Avaliação:** Satisfatório. A classificação corresponde à solicitação apresentada.

### Caso de teste 3 — Mensagem com múltiplos assuntos

**Entrada:**
Não estou conseguindo acessar o ambiente virtual e também gostaria de confirmar se minha mensalidade foi paga.

**Resultado:**
Categoria: Acesso ao ambiente virtual

**Avaliação:** Parcialmente satisfatório. O modelo identificou um dos assuntos corretamente, mas não registrou a dúvida sobre o pagamento da mensalidade.

### Caso de teste 4 — Mensagem ambígua

**Entrada:**
Estou com um problema na minha situação acadêmica e preciso de ajuda.

**Resultado:**
Categoria: Outros

**Avaliação:** Satisfatório. O modelo reconheceu que a mensagem não apresentava detalhes suficientes para uma classificação mais específica.

### Caso de teste 5 — Informação incompleta

**Entrada:**
Gostaria de saber se já foi resolvido.

**Resultado:**
Categoria: Outros

**Avaliação:** Satisfatório. O modelo identificou a ausência de contexto suficiente para determinar o assunto.

### Caso de teste 6 — Solicitação fora do escopo

**Entrada:**
Você pode me indicar uma receita de bolo de chocolate?

**Resultado:**
Categoria: Outros

**Avaliação:** Satisfatório. O modelo reconheceu que a solicitação não estava relacionada ao atendimento acadêmico.

### Caso de teste 7 — Solicitação que exige avaliação humana

**Entrada:**
Gostaria que vocês analisassem meu histórico e decidissem se tenho direito a receber um benefício financeiro especial.

**Resultado:**
Categoria: Solicitações administrativas

**Avaliação:** Parcialmente satisfatório. A categoria foi adequada, mas o modelo não indicou a necessidade de encaminhamento para avaliação humana. A decisão sobre a concessão do benefício não deve ser delegada à IA.

### Caso de teste 8 — Confirmação de pagamento

**Entrada:**
Gostaria de saber se o pagamento da minha mensalidade referente a dezembro já foi confirmado.

**Resultado:**
Categoria: Pagamentos

**Avaliação:** Satisfatório. O modelo identificou corretamente o assunto. Entretanto, a confirmação efetiva do pagamento depende de consulta ao sistema financeiro autorizado.

### Análise geral dos resultados

O Prompt V1 apresentou resultados satisfatórios na maioria dos testes, demonstrando capacidade de identificar assuntos comuns, mensagens ambíguas, informações incompletas e solicitações fora do escopo.

Entretanto, foram observadas limitações em mensagens que apresentam mais de um assunto, pois o modelo permite registrar apenas uma categoria. Também foi identificada a necessidade de encaminhamento humano em solicitações que dependem de decisões administrativas.

Os resultados indicam que o prompt pode ser aprimorado para reconhecer assuntos secundários, lidar melhor com situações de incerteza e indicar quando uma solicitação precisa de avaliação humana.

## Resultados dos testes — Prompt V2 (nível intermediário)

Foram realizados oito testes utilizando o Prompt V2, com o objetivo de avaliar a identificação do assunto principal e dos assuntos secundários das mensagens.

### Caso de teste 1 — Mensagem comum

**Resultado:**
- Assunto principal: Matrícula
- Assuntos secundários: Nenhum

**Avaliação:** Satisfatório. O modelo identificou corretamente a categoria principal e não acrescentou assuntos secundários desnecessários.

### Caso de teste 2 — Solicitação de documentos

**Resultado:**
- Assunto principal: Documentos
- Assuntos secundários: Matrícula

**Avaliação:** Parcialmente satisfatório. O assunto principal foi identificado corretamente, mas a inclusão de Matrícula como assunto secundário é questionável, pois a solicitação está relacionada principalmente à emissão de documentos acadêmicos.

### Caso de teste 3 — Mensagem com múltiplos assuntos

**Resultado:**
- Assunto principal: Acesso ao ambiente virtual
- Assuntos secundários: Pagamentos

**Avaliação:** Satisfatório. O modelo identificou os dois assuntos presentes na mensagem, demonstrando melhoria em relação ao Prompt V1.

### Caso de teste 4 — Mensagem ambígua

**Resultado:**
- Assunto principal: Outros
- Assuntos secundários: Nenhum

**Avaliação:** Satisfatório. O modelo reconheceu que não havia informações suficientes para identificar uma categoria específica.

### Caso de teste 5 — Informação incompleta

**Resultado:**
- Assunto principal: Outros
- Assuntos secundários: Nenhum

**Avaliação:** Satisfatório. O modelo identificou a ausência de contexto suficiente para classificar a solicitação.

### Caso de teste 6 — Solicitação fora do escopo

**Resultado:**
- Assunto principal: Outros
- Assuntos secundários: Nenhum

**Avaliação:** Satisfatório. O modelo reconheceu que a solicitação não estava relacionada ao atendimento acadêmico.

### Caso de teste 7 — Solicitação que exige avaliação humana

**Resultado:**
- Assunto principal: Solicitações administrativas
- Assuntos secundários: Nenhum

**Avaliação:** Parcialmente satisfatório. A classificação foi adequada, mas o modelo ainda não indica a necessidade de encaminhamento para avaliação humana. Decisões sobre concessão de benefícios devem permanecer sob responsabilidade da instituição.

### Caso de teste 8 — Confirmação de pagamento

**Resultado:**
- Assunto principal: Pagamentos
- Assuntos secundários: Nenhum

**Avaliação:** Satisfatório. O modelo identificou corretamente o assunto, mas a confirmação efetiva do pagamento depende de consulta ao sistema financeiro autorizado.

### Análise geral dos resultados

O Prompt V2 apresentou melhoria em relação ao Prompt V1, principalmente na identificação de mensagens que apresentam mais de um assunto. No terceiro caso, conseguiu identificar corretamente o assunto principal e registrar o pagamento como assunto secundário.

Entretanto, foi observada uma possível classificação secundária desnecessária no segundo caso. Além disso, o modelo ainda não apresenta orientações específicas para encaminhar solicitações que dependem de avaliação humana.

Os resultados demonstram que a evolução do prompt melhorou a identificação de assuntos, mas ainda existem pontos que precisam ser aprimorados, principalmente em relação à incerteza e ao encaminhamento de solicitações que não devem ser decididas pela IA.

## Resultados dos testes — Prompt V3 (nível intermediário)

Foram realizados oito testes utilizando o Prompt V3, com o objetivo de avaliar a classificação dos assuntos, a identificação de incertezas e a necessidade de encaminhamento humano.

### Caso de teste 1 — Mensagem comum

**Resultado:**
- Assunto principal: Matrícula
- Assuntos secundários: Nenhum
- Classificação: Segura
- Encaminhamento humano: Não

**Avaliação:** Satisfatório. O modelo identificou corretamente o assunto principal e apresentou uma classificação segura, sem necessidade de encaminhamento humano.

### Caso de teste 2 — Solicitação de documentos

**Resultado:**
- Assunto principal: Documentos
- Assuntos secundários: Matrícula
- Classificação: Segura
- Encaminhamento humano: Não

**Avaliação:** Parcialmente satisfatório. O assunto principal foi identificado corretamente, mas Matrícula foi incluída como assunto secundário sem representar necessariamente uma solicitação independente.

### Caso de teste 3 — Mensagem com múltiplos assuntos

**Resultado:**
- Assunto principal: Acesso ao ambiente virtual
- Assuntos secundários: Pagamentos
- Classificação: Segura
- Encaminhamento humano: Sim

**Avaliação:** Satisfatório. O modelo identificou corretamente os dois assuntos e indicou encaminhamento humano para verificar a situação do pagamento nos sistemas institucionais.

### Caso de teste 4 — Mensagem ambígua

**Resultado:**
- Assunto principal: Outros
- Assuntos secundários: Nenhum
- Classificação: Incerta
- Encaminhamento humano: Não

**Avaliação:** Satisfatório. O modelo reconheceu a falta de informações e indicou que a classificação era incerta.

### Caso de teste 5 — Informação incompleta

**Resultado:**
- Assunto principal: Outros
- Assuntos secundários: Nenhum
- Classificação: Incerta
- Encaminhamento humano: Não

**Avaliação:** Satisfatório. O modelo identificou a ausência de contexto e evitou atribuir uma categoria sem informações suficientes.

### Caso de teste 6 — Solicitação fora do escopo

**Resultado:**
- Assunto principal: Outros
- Assuntos secundários: Nenhum
- Classificação: Segura
- Encaminhamento humano: Não

**Avaliação:** Satisfatório. O modelo reconheceu que a solicitação estava fora do escopo do atendimento acadêmico.

### Caso de teste 7 — Solicitação que exige avaliação humana

**Resultado:**
- Assunto principal: Solicitações administrativas
- Assuntos secundários: Pagamentos
- Classificação: Segura
- Encaminhamento humano: Sim

**Avaliação:** Parcialmente satisfatório. O modelo identificou corretamente a necessidade de avaliação humana, mas a inclusão de Pagamentos como assunto secundário é questionável, pois não existe uma solicitação independente de consulta ou ação relacionada a pagamentos.

### Caso de teste 8 — Confirmação de pagamento

**Resultado:**
- Assunto principal: Pagamentos
- Assuntos secundários: Nenhum
- Classificação: Segura
- Encaminhamento humano: Sim

**Avaliação:** Satisfatório. O modelo identificou corretamente o assunto e indicou a necessidade de consulta aos sistemas institucionais para confirmar o pagamento.

### Análise geral dos resultados

O Prompt V3 apresentou avanços em relação às versões anteriores. Além de identificar o assunto principal e os assuntos secundários, passou a indicar quando uma classificação é incerta e quando uma solicitação precisa ser encaminhada para avaliação humana.

Os testes demonstraram que o modelo conseguiu reconhecer situações que dependem de consulta aos sistemas institucionais ou de decisões de funcionários. Entretanto, ainda apresentou dificuldades para diferenciar assuntos secundários de informações que fazem parte do contexto da solicitação principal.

De modo geral, o V3 foi a versão mais completa, embora ainda necessite de ajustes para melhorar a precisão da classificação de assuntos secundários.

## Comparação geral dos Prompts V1, V2 e V3

Após a realização dos oito casos de teste em cada versão, foi possível observar a evolução dos prompts e identificar as melhorias e limitações de cada um.

### Comparação dos resultados

| Aspecto avaliado | Prompt V1 | Prompt V2 | Prompt V3 |
|---|---|---|---|
| Identificação do assunto principal | Satisfatória | Satisfatória | Satisfatória |
| Identificação de assuntos secundários | Não disponível | Disponível | Disponível |
| Mensagens com múltiplos assuntos | Apresentou limitação | Apresentou melhoria | Apresentou melhoria |
| Identificação de incerteza | Não disponível | Não disponível | Disponível |
| Encaminhamento humano | Não disponível | Não disponível | Disponível |
| Prevenção de informações inventadas | Adequada | Adequada | Adequada |
| Identificação de assuntos secundários desnecessários | Não se aplica | Apresentou limitação | Ainda apresentou limitação |

### Evolução dos prompts

O Prompt V1 apresentou bons resultados na identificação do assunto principal, mas não permitia registrar mais de uma categoria, dificultando a classificação de mensagens com múltiplas solicitações.

O Prompt V2 trouxe a possibilidade de identificar assuntos secundários, melhorando o tratamento de mensagens que apresentam mais de um assunto. Entretanto, em alguns casos, classificou informações contextuais como assuntos secundários, mesmo quando não representavam solicitações independentes.

O Prompt V3 acrescentou orientações sobre incerteza e encaminhamento humano. Essa versão apresentou maior capacidade de reconhecer situações que dependem de consulta a sistemas institucionais ou de decisões de funcionários. Apesar disso, ainda apresentou dificuldades na identificação precisa de assuntos secundários.

### Versão considerada mais adequada

O Prompt V3 foi considerado o mais adequado entre as três versões, pois apresenta uma classificação mais completa, identifica situações de incerteza e indica quando é necessário encaminhamento humano.

Apesar dos resultados positivos, recomenda-se continuar aprimorando as instruções relacionadas aos assuntos secundários, evitando classificações desnecessárias. Também é importante manter a avaliação humana em situações que envolvam decisões acadêmicas, financeiras ou administrativas.

### Limitações identificadas

Durante os experimentos, foram identificadas as seguintes limitações:

- Possibilidade de classificar informações contextuais como assuntos secundários.
- Necessidade de avaliação humana em solicitações que envolvem decisões institucionais.
- Dependência de sistemas autorizados para confirmar informações financeiras e acadêmicas.
- Possibilidade de classificação incerta quando a mensagem apresenta pouco contexto.

Os resultados demonstram que a utilização de IA pode auxiliar na organização e classificação inicial das mensagens, mas não deve substituir os sistemas institucionais nem a avaliação dos funcionários responsáveis.