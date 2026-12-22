# MEMORANDO TÉCNICO

## 1. Contextualização do problema

O presente projeto analisa a viabilidade da utilização de Inteligência Artificial em uma instituição de ensino digital que recebe milhares de mensagens mensais de estudantes. Essas mensagens abordam diferentes assuntos, como matrícula, documentação, pagamentos, calendário acadêmico, revisão de notas, acesso ao ambiente virtual e solicitações administrativas.

Atualmente, a equipe de atendimento é responsável por ler as mensagens recebidas, identificar o assunto, encaminhar cada solicitação ao setor responsável e, quando necessário, preparar uma resposta inicial.

Diante do volume de solicitações, a instituição considera utilizar modelos de linguagem (LLMs) para auxiliar na classificação, priorização e encaminhamento das mensagens, além da elaboração de respostas. Entretanto, algumas atividades propostas envolvem informações pessoais, financeiras e acadêmicas, bem como decisões que podem afetar diretamente os estudantes.

Nesse contexto, torna-se necessário avaliar se a utilização de Inteligência Artificial é adequada para cada atividade, considerando seus benefícios, limitações, riscos e possíveis alternativas convencionais.

## 2. Objetivos da análise

### 2.1 Objetivo geral

Avaliar a viabilidade da utilização de Inteligência Artificial, especialmente modelos de linguagem (LLMs), no processo de atendimento de uma instituição de ensino digital, identificando as atividades em que essa tecnologia pode contribuir, suas limitações e os riscos envolvidos.

### 2.2 Objetivos específicos

- Analisar as funcionalidades propostas pela instituição e identificar quais podem se beneficiar da utilização de LLMs.
- Comparar o uso de Inteligência Artificial com alternativas convencionais, como regras fixas, formulários e encaminhamento manual.
- Desenvolver e testar prompts protótipos utilizando mensagens fictícias.
- Definir critérios para avaliar a qualidade e a confiabilidade dos resultados gerados pelos modelos.
- Identificar riscos relacionados à privacidade, segurança, possíveis erros e utilização indevida de dados pessoais.
- Propor medidas de mitigação e estabelecer a necessidade de supervisão humana.
- Elaborar recomendações técnicas sobre a utilização de IA em cada funcionalidade analisada.

## 3. Análise do cenário atual

### 3.1 Identificação dos envolvidos

O processo de atendimento envolve diferentes participantes, cada um com responsabilidades específicas:

- **Estudantes:** responsáveis pelo envio das mensagens e solicitações relacionadas à vida acadêmica e administrativa.
- **Equipe de atendimento:** responsável por receber, ler, identificar o assunto e encaminhar as mensagens aos setores correspondentes. Também pode preparar respostas iniciais quando necessário.
- **Setores responsáveis:** recebem as solicitações encaminhadas e ficam encarregados de tratar os assuntos de suas respectivas áreas.
- **Direção da instituição:** responsável por avaliar a proposta de utilização de Inteligência Artificial e autorizar ou não sua implementação.

### 3.2 Fluxo atual de atendimento

Atualmente, o atendimento ocorre por meio de um processo que depende da atuação da equipe responsável. O fluxo pode ser representado pelas seguintes etapas:

1. O estudante envia uma mensagem à instituição.
2. A equipe de atendimento recebe e realiza a leitura da mensagem.
3. O assunto da solicitação é identificado.
4. A mensagem é encaminhada ao setor responsável.
5. Quando necessário, é preparada uma resposta inicial para o estudante.

Esse processo envolve a análise manual das mensagens e a identificação de seus respectivos assuntos, considerando que a instituição recebe milhares de solicitações mensalmente.

### 3.3 Dificuldades e oportunidades de melhoria

O volume de mensagens recebidas representa um desafio para a equipe de atendimento, principalmente devido à necessidade de analisar individualmente as solicitações, identificar seus assuntos e realizar os encaminhamentos.

Entre as principais oportunidades de melhoria, destacam-se:

- Reduzir o tempo necessário para identificar o assunto das mensagens.
- Facilitar a organização e o encaminhamento das solicitações.
- Auxiliar na identificação de mensagens que necessitam de maior prioridade.
- Apoiar a elaboração de respostas iniciais.
- Diminuir atividades repetitivas realizadas pela equipe de atendimento.

Apesar dessas possibilidades, a adoção de Inteligência Artificial precisa ser avaliada cuidadosamente, pois nem todas as atividades apresentam o mesmo nível de complexidade ou risco.

## 4. Decomposição das funcionalidades propostas

A proposta apresentada pela instituição contempla diferentes atividades que poderiam receber algum tipo de apoio da Inteligência Artificial. Entretanto, cada uma possui características próprias e exige uma análise específica.

As funcionalidades foram classificadas de acordo com a natureza predominante da tarefa:

| Funcionalidade | Natureza da tarefa |
|---|---|
| Classificar mensagens por assunto | Interpretação de linguagem |
| Identificar a prioridade da solicitação | Interpretação e aplicação de critérios |
| Encaminhar a mensagem ao setor responsável | Aplicação de regras |
| Produzir um rascunho de resposta | Geração de texto |
| Enviar automaticamente respostas simples | Geração de texto e aplicação de regras |
| Apoiar decisões sobre revisão de notas e benefícios financeiros | Análise e decisão de impacto relevante |

Essa decomposição permite observar que nem todas as atividades exigem um modelo de linguagem. Algumas podem ser realizadas por mecanismos convencionais, enquanto outras necessitam de avaliação e responsabilidade humana.

A partir dessa classificação, serão selecionadas funcionalidades para uma análise mais aprofundada, considerando sua adequação ao uso de LLMs, os possíveis erros, os impactos envolvidos e a existência de alternativas mais simples.

## 5. Análise das funcionalidades selecionadas

### 5.1 Classificação de mensagens por assunto

**Objetivo:** identificar o assunto principal de cada mensagem enviada pelos estudantes, permitindo sua organização conforme a natureza da solicitação.

**Entrada:** mensagem textual enviada pelo estudante, contendo uma dúvida, solicitação ou relato relacionado à instituição.

**Resultado esperado:** identificação do assunto da mensagem, como matrícula, documentos, pagamentos, calendário acadêmico, revisão de notas, acesso ao ambiente virtual ou solicitações administrativas.

**Possível uso de IA:** a utilização de um LLM pode ser adequada, pois essa atividade exige interpretação de linguagem natural. O modelo pode identificar o contexto da mensagem e reconhecer o assunto mesmo quando o estudante utiliza expressões informais ou apresenta informações de maneira pouco estruturada.

**Possíveis erros:** classificação incorreta, identificação de um assunto secundário como principal ou dificuldade para interpretar mensagens ambíguas e que abordam mais de um tema.

**Impacto dos erros:** o encaminhamento incorreto pode atrasar o atendimento e dificultar a resolução da solicitação do estudante.

**Alternativa mais simples:** utilização de formulários estruturados, menus de atendimento ou regras baseadas em palavras-chave.

**Revisão humana:** recomendada para mensagens ambíguas, com múltiplos assuntos ou quando o modelo apresentar baixa confiança na classificação.

### 5.2 Encaminhamento da mensagem ao setor responsável

**Objetivo:** direcionar cada solicitação ao setor responsável por tratar o assunto identificado.

**Entrada:** mensagem recebida e assunto identificado durante a triagem.

**Resultado esperado:** encaminhamento da solicitação ao departamento correspondente.

**Possível uso de IA:** um LLM poderia auxiliar na identificação do setor quando a mensagem apresentar informações complexas ou envolver diferentes assuntos. Entretanto, sua utilização não é necessariamente indispensável.

**Possíveis erros:** direcionamento para um setor incorreto, interpretação equivocada das responsabilidades dos departamentos ou encaminhamento sem informações suficientes.

**Impacto dos erros:** atrasos no atendimento, retrabalho da equipe e dificuldade para solucionar a solicitação.

**Alternativa mais simples:** criação de uma tabela de correspondência entre categorias de solicitações e setores responsáveis, utilizando regras fixas para realizar o encaminhamento.

**Revisão humana:** necessária nos casos em que a solicitação não se enquadrar nas regras estabelecidas ou envolver mais de um setor.

### 5.3 Apoio a decisões sobre revisão de notas e benefícios financeiros

**Objetivo:** analisar solicitações relacionadas à revisão de notas e à concessão de benefícios financeiros aos estudantes.

**Entrada:** mensagem do estudante, acompanhada, quando necessário, de informações acadêmicas, financeiras e documentos relacionados à solicitação.

**Resultado esperado:** análise da solicitação conforme os critérios e regulamentos estabelecidos pela instituição, com decisão tomada pelos responsáveis autorizados.

**Possível uso de IA:** um LLM poderia auxiliar na organização das informações apresentadas, resumir solicitações e identificar documentos ou dados que precisam ser verificados. Entretanto, não deve ser responsável pela decisão final.

**Possíveis erros:** interpretação incorreta das informações, desconsideração de documentos relevantes, apresentação de justificativas inadequadas ou geração de conclusões sem fundamentação suficiente.

**Impacto dos erros:** prejuízos acadêmicos ou financeiros, tratamento injusto dos estudantes e comprometimento da confiança na instituição.

**Alternativa mais simples:** utilização de procedimentos administrativos, critérios previamente estabelecidos e análise realizada pelos profissionais responsáveis.

**Revisão humana:** indispensável. A decisão final deve permanecer sob responsabilidade dos profissionais autorizados, com possibilidade de análise dos documentos e justificativas apresentados pelo estudante.