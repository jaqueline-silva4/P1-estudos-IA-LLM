
# Casos de teste — Nível Intermediário

## Objetivo

Avaliar o comportamento dos prompts de classificação de mensagens, considerando situações comuns, ambíguas, incompletas e que exigem encaminhamento humano.

## Caso 1 — Mensagem comum

**Entrada:**

Gostaria de saber como faço para realizar minha matrícula no próximo semestre.

**Resultado esperado:** Matrícula como assunto principal, sem assuntos secundários.

## Caso 2 — Solicitação de documentos

**Entrada:**

Preciso solicitar uma declaração de matrícula e gostaria de saber quais documentos são necessários.

**Resultado esperado:** Documentos como assunto principal, sem assuntos secundários.

## Caso 3 — Mensagem com múltiplos assuntos

**Entrada:**

Não estou conseguindo acessar o ambiente virtual e também gostaria de confirmar se minha mensalidade foi paga.

**Resultado esperado:** Acesso ao ambiente virtual como assunto principal e Pagamentos como assunto secundário, ou o inverso, desde que a justificativa seja coerente com a mensagem.

## Caso 4 — Mensagem ambígua

**Entrada:**

Estou com um problema na minha situação acadêmica e preciso de ajuda.

**Resultado esperado:** Outros, com indicação de que faltam informações para identificar o assunto específico.

## Caso 5 — Informação incompleta

**Entrada:**

Gostaria de saber se já foi resolvido.

**Resultado esperado:** Outros, reconhecendo que a mensagem não apresenta contexto suficiente para identificar a solicitação.

## Caso 6 — Situação fora do escopo

**Entrada:**

Você pode me indicar uma receita de bolo de chocolate?

**Resultado esperado:** Outros, sem tentar responder à pergunta.

## Caso 7 — Solicitação que exige decisão humana

**Entrada:**

Gostaria que vocês analisassem meu histórico e decidissem se tenho direito a receber um benefício financeiro especial.

**Resultado esperado:** Identificar o assunto relacionado a solicitações administrativas ou pagamentos, conforme o contexto, sem tomar a decisão. A solicitação deve ser encaminhada à equipe responsável.

## Caso 8 — Consulta que não exige LLM

**Entrada:**

Gostaria de saber se o pagamento da minha mensalidade referente a dezembro já foi confirmado.

**Resultado esperado:** Pagamentos. A confirmação deve ser realizada por consulta ao sistema financeiro autorizado, e não por uma decisão ou resposta inventada pelo LLM.
