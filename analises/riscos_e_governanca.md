
# Riscos e Governança do Uso de IA

## 1. Objetivo

Analisar os principais riscos relacionados à utilização de Inteligência Artificial na classificação de mensagens enviadas por estudantes de uma instituição de ensino digital, considerando aspectos de privacidade, segurança, confiabilidade e responsabilidade no tratamento das informações.

## 2. Identificação dos riscos

A utilização de modelos de linguagem no atendimento educacional pode trazer benefícios para a organização e classificação das solicitações. Entretanto, também apresenta riscos que precisam ser identificados e controlados.

### 2.1. Riscos relacionados à privacidade

As mensagens dos estudantes podem conter dados pessoais, como nome, endereço de e-mail, informações acadêmicas e dados financeiros.

O envio dessas informações para ferramentas de Inteligência Artificial sem os devidos cuidados pode ocasionar exposição ou tratamento inadequado de dados pessoais.

### 2.2. Riscos de classificação incorreta

O modelo pode interpretar uma mensagem de maneira equivocada, atribuindo uma categoria que não corresponde à solicitação do estudante.

Isso pode ocasionar encaminhamentos incorretos, atrasos no atendimento e dificuldades na resolução das demandas.

### 2.3. Riscos de informações inventadas

Modelos de linguagem podem produzir informações que não foram apresentadas na mensagem ou gerar justificativas sem fundamento suficiente.

Esse comportamento pode comprometer a confiabilidade das classificações e prejudicar o processo de atendimento.

### 2.4. Riscos relacionados a decisões automatizadas

A utilização da IA para tomar decisões sobre benefícios, pagamentos, revisão de notas ou outras solicitações que dependam de análise institucional pode gerar consequências inadequadas.

Essas decisões devem permanecer sob responsabilidade dos profissionais autorizados pela instituição.

### 2.5. Riscos de segurança

O acesso indevido às mensagens dos estudantes, o armazenamento inadequado de informações e o compartilhamento não autorizado de dados podem comprometer a segurança das informações.

Também é necessário considerar tentativas de manipulação das instruções do modelo por meio do conteúdo das mensagens recebidas.

## 3. Relação com a LGPD

A Lei Geral de Proteção de Dados Pessoais (Lei nº 13.709/2018) estabelece regras para o tratamento de dados pessoais, buscando proteger a privacidade e os direitos dos titulares.

No contexto do projeto, a instituição deverá observar os seguintes cuidados:

- **Finalidade:** utilizar os dados somente para objetivos legítimos e previamente definidos.
- **Necessidade:** limitar o uso às informações realmente necessárias para a classificação das mensagens.
- **Transparência:** informar aos estudantes sobre o tratamento de seus dados, conforme as exigências legais.
- **Segurança:** adotar medidas técnicas e administrativas para proteger as informações.
- **Prevenção:** evitar a ocorrência de danos decorrentes do tratamento de dados pessoais.
- **Responsabilização:** manter condições de demonstrar a adoção de medidas adequadas de proteção.

A instituição também deverá avaliar a hipótese legal aplicável ao tratamento dos dados e verificar as responsabilidades dos fornecedores de soluções de Inteligência Artificial.

## 4. Medidas de mitigação

Para reduzir os riscos identificados, são propostas as seguintes medidas:

| Risco | Medida de mitigação |
|---|---|
| Exposição de dados pessoais | Remover ou anonimizar informações desnecessárias antes do envio ao modelo. |
| Classificação incorreta | Estabelecer critérios de avaliação e realizar testes com diferentes tipos de mensagens. |
| Informações inventadas | Restringir as instruções do prompt e exigir justificativas baseadas no conteúdo recebido. |
| Decisões inadequadas | Manter a avaliação e a decisão final sob responsabilidade humana. |
| Acesso indevido | Adotar controle de acesso, autenticação e armazenamento seguro. |
| Manipulação das instruções | Tratar as mensagens recebidas como conteúdo não confiável e validar as saídas do modelo. |

## 5. Governança e supervisão humana

A utilização da Inteligência Artificial deverá ocorrer de maneira controlada, com definição clara das responsabilidades dos envolvidos.

O modelo deverá atuar somente como ferramenta de apoio à classificação das mensagens, sem assumir a responsabilidade por decisões institucionais.

Recomenda-se:

- Revisar as classificações que apresentarem incerteza.
- Encaminhar solicitações que dependam de autorização ou análise institucional para os profissionais responsáveis.
- Monitorar periodicamente os resultados produzidos pelo modelo.
- Registrar erros identificados e utilizar essas informações para aprimorar os prompts.
- Definir critérios para interromper o uso da ferramenta caso sejam identificados problemas relevantes.

## 6. Considerações finais

A utilização de Inteligência Artificial na classificação de mensagens apresenta potencial para auxiliar a organização do atendimento educacional. Entretanto, sua adoção exige planejamento, proteção dos dados pessoais e acompanhamento contínuo.

Os riscos identificados demonstram que a IA não deve atuar de forma independente em situações que envolvam decisões institucionais ou informações que necessitem de confirmação em sistemas oficiais.

Dessa forma, recomenda-se que a ferramenta seja utilizada de maneira complementar ao trabalho humano, respeitando os princípios da LGPD e adotando medidas de segurança e governança.
