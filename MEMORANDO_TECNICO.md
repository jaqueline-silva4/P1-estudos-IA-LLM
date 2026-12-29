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

**Revisão humana:** recomendada para mensagens ambíguas, com múltiplos assuntos ou quando o modelo apresentar incerteza na classificação.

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

## 6. Experimentos com prompts e avaliação dos resultados

Para avaliar a utilização de um modelo de linguagem na classificação de mensagens dos estudantes, foram desenvolvidas três versões de prompts. O objetivo foi observar como alterações nas instruções poderiam melhorar a identificação dos assuntos e o tratamento de situações que exigem atenção especial.

### 6.1 Prompt V1 — Identificação do assunto principal

A primeira versão foi desenvolvida para identificar o assunto principal de cada mensagem, selecionando apenas uma das categorias disponíveis.

Nos testes, apresentou bons resultados em mensagens simples, ambíguas e incompletas. Entretanto, demonstrou uma limitação em mensagens com mais de um assunto, pois não permitia registrar categorias secundárias.

### 6.2 Prompt V2 — Identificação de assuntos secundários

A segunda versão foi aprimorada para identificar o assunto principal e também outros assuntos relevantes presentes na mensagem.

A alteração melhorou o resultado de mensagens com múltiplas solicitações, permitindo registrar mais de uma categoria. Entretanto, foram observadas situações em que o modelo classificou informações contextuais como assuntos secundários, mesmo sem representarem solicitações independentes.

### 6.3 Prompt V3 — Incerteza e encaminhamento humano

A terceira versão acrescentou orientações para identificar situações de incerteza e indicar quando uma solicitação deveria ser encaminhada para avaliação humana.

Essa versão apresentou resultados mais completos, principalmente nos casos que dependiam de consulta a sistemas institucionais ou de decisões administrativas. Apesar da melhoria, ainda apresentou dificuldade para diferenciar assuntos secundários de informações que fazem parte do contexto da solicitação principal.

Na avaliação do V3, a indicação de classificação segura representa que existem informações suficientes para identificar o assunto da mensagem. Isso não significa que a solicitação possa ser resolvida automaticamente pela IA. Mesmo uma mensagem classificada com segurança pode exigir encaminhamento humano ou consulta a sistemas institucionais.

### 6.4 Critérios e casos de teste

Foram definidos critérios para avaliar a qualidade das classificações, considerando:

- Classificação correta;
- Aderência ao assunto;
- Clareza;
- Completude;
- Ausência de informações inventadas;
- Respeito ao formato solicitado;
- Indicação de incerteza;
- Encaminhamento humano adequado.

Para orientar a avaliação, foi definida uma escala de pontuação de 0 a 2, em que:

- **0:** o resultado não atende ao critério;
- **1:** o resultado atende parcialmente ao critério;
- **2:** o resultado atende ao critério;
- **N/A:** o critério não se aplica ao caso analisado.

Nos experimentos registrados, as avaliações foram apresentadas qualitativamente como satisfatórias ou parcialmente satisfatórias, conforme o desempenho observado em cada caso. A escala definida serve como referência para a avaliação dos critérios, não representando uma pontuação quantitativa consolidada dos experimentos.

Foram utilizados oito casos de teste fictícios, contemplando mensagens comuns, ambíguas, com múltiplos assuntos, informações incompletas, solicitações fora do escopo, decisões administrativas e situações que dependem de consulta a sistemas institucionais.

Os mesmos casos foram executados nas três versões, permitindo observar as mudanças no comportamento do modelo.

### 6.5 Comparação e resultados

A comparação demonstrou uma evolução entre as versões. O V1 apresentou uma classificação mais limitada, enquanto o V2 acrescentou a identificação de assuntos secundários. O V3 ampliou essa capacidade ao incluir indicações de incerteza e encaminhamento humano.

A principal melhoria observada foi a capacidade de reconhecer mais de um assunto na mesma mensagem e identificar situações que não devem ser resolvidas exclusivamente pelo modelo.

Entretanto, permaneceram limitações relacionadas à classificação excessiva de assuntos secundários. Os testes também demonstraram que a classificação de uma mensagem não significa que o modelo tenha condições de confirmar informações financeiras ou tomar decisões institucionais.

Um exemplo é a solicitação de confirmação de pagamento: o modelo pode identificar corretamente que a mensagem pertence à categoria Pagamentos, mas a confirmação efetiva da situação financeira deve ser realizada por meio de consulta ao sistema financeiro institucional autorizado, e não por inferência do modelo.

### 6.6 Conclusão dos experimentos

Entre as três versões, o Prompt V3 foi considerado o mais completo para a finalidade analisada, pois reúne a identificação do assunto principal, dos assuntos secundários, da incerteza e da necessidade de encaminhamento humano.

Os resultados indicam que um modelo de linguagem pode auxiliar na classificação inicial das mensagens, desde que existam critérios de avaliação, acompanhamento dos resultados e supervisão humana.

A utilização do modelo não deve substituir consultas a sistemas institucionais nem decisões relacionadas a benefícios, notas ou outras questões acadêmicas e financeiras.

## 7. Recomendações técnicas

Com base nas análises realizadas, recomenda-se que a utilização de Inteligência Artificial seja considerada principalmente em atividades que envolvam interpretação de linguagem natural, como a classificação inicial das mensagens dos estudantes.

O Prompt V3 apresentou o comportamento mais completo entre as versões testadas, sendo uma alternativa para apoiar a triagem inicial das solicitações. Entretanto, antes de qualquer implementação, é necessário continuar aprimorando as instruções, especialmente para reduzir a classificação de assuntos secundários que aparecem apenas como contexto.

Para o encaminhamento das mensagens, recomenda-se priorizar regras previamente definidas e tabelas de correspondência entre assuntos e setores responsáveis. O uso de IA pode ser considerado como apoio em situações mais complexas, mas não precisa substituir mecanismos convencionais.

Nas atividades que envolvem revisão de notas, concessão de benefícios e outras decisões institucionais, a IA deve ficar restrita ao apoio na organização e análise inicial das informações. A decisão final deve permanecer sob responsabilidade dos profissionais autorizados.

Da mesma forma, consultas sobre pagamentos, situação acadêmica ou outras informações que dependem de registros institucionais devem ser realizadas nos sistemas oficiais, garantindo que as respostas sejam baseadas em dados atualizados e autorizados.

A adoção de qualquer solução também deve considerar a proteção dos dados pessoais e acadêmicos dos estudantes, o controle de acesso às informações, a transparência sobre o uso da tecnologia e a possibilidade de revisão humana dos resultados.

## 8. Conclusão

A análise realizada demonstra que a Inteligência Artificial pode contribuir para melhorar determinadas atividades do atendimento de uma instituição de ensino digital, principalmente aquelas que envolvem interpretação de mensagens e organização das solicitações.

Os experimentos com os três prompts permitiram observar a evolução das instruções e identificar tanto melhorias quanto limitações na classificação das mensagens. O Prompt V3 apresentou os resultados mais completos, mas ainda necessita de aprimoramentos para evitar classificações secundárias desnecessárias.

Conclui-se que a utilização de LLMs pode ser adequada como ferramenta de apoio à triagem inicial, desde que seja acompanhada por critérios de avaliação, supervisão humana e medidas de proteção das informações.

Entretanto, atividades que dependem de consultas a sistemas institucionais ou decisões que podem afetar a vida acadêmica e financeira dos estudantes não devem ser delegadas exclusivamente à Inteligência Artificial.

Dessa forma, recomenda-se uma adoção criteriosa da tecnologia, priorizando as atividades de menor risco e mantendo a responsabilidade das decisões institucionais sob controle dos profissionais autorizados.


## 9. Riscos, Governança e Proteção de Dados

A utilização de Inteligência Artificial na classificação de mensagens apresenta riscos relacionados à privacidade, segurança, confiabilidade e interpretação incorreta das solicitações dos estudantes.

Entre os principais riscos identificados estão a exposição de dados pessoais, classificações equivocadas, geração de informações inventadas e utilização inadequada da IA em decisões institucionais.

Considerando a Lei Geral de Proteção de Dados Pessoais (Lei nº 13.709/2018), a instituição deverá observar princípios como finalidade, adequação, necessidade, transparência, segurança, prevenção e responsabilização no tratamento dos dados pessoais.

Como medidas de mitigação, recomenda-se limitar a utilização de dados às informações necessárias, proteger as informações armazenadas, controlar os acessos, avaliar os resultados produzidos pelo modelo e manter supervisão humana.

Também é necessário verificar as condições de tratamento e armazenamento de dados oferecidas pelos fornecedores das ferramentas de Inteligência Artificial, além de definir as responsabilidades dos envolvidos.

A IA deverá atuar como ferramenta de apoio, sem assumir decisões relacionadas à concessão de benefícios, confirmação de pagamentos, revisão de notas ou outras solicitações que dependam de análise institucional.

A análise detalhada dos riscos e das medidas de mitigação está documentada em `analises/riscos_e_governanca.md`.

## 10. Recomendação Técnica Final

Com base nos experimentos realizados, na análise das funcionalidades e nos riscos identificados, recomenda-se a utilização da Inteligência Artificial como ferramenta de apoio à classificação de mensagens dos estudantes.

O uso de IA é considerado adequado para interpretar textos e identificar assuntos principais e secundários, desde que existam critérios de avaliação, monitoramento dos resultados e possibilidade de revisão humana.

Para atividades como confirmação de pagamentos, recomenda-se a utilização de sistemas convencionais que consultem as bases oficiais da instituição. Já as decisões sobre concessão de benefícios e revisão de notas devem permanecer sob responsabilidade dos profissionais autorizados.

Também se recomenda a realização de um projeto-piloto controlado, inicialmente utilizando dados fictícios, para avaliar a qualidade das classificações, identificar erros e verificar os riscos antes de qualquer utilização ampliada com informações reais.

Antes de utilizar dados pessoais de estudantes, deverão ser avaliados os requisitos da LGPD, a hipótese legal aplicável e as condições de segurança e proteção das informações.

A ampliação do uso da ferramenta somente deverá ocorrer após a análise dos resultados do piloto e a verificação das condições técnicas, operacionais e legais necessárias.

Dessa forma, a adoção da Inteligência Artificial deverá ocorrer gradualmente, mantendo a tecnologia como ferramenta de apoio e preservando a participação humana nas decisões que exigem análise e autorização institucional.

A recomendação detalhada está documentada em `analises/recomendacao_final.md`.
