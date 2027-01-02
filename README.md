# P1 — Análise de viabilidade para um caso real

## 1. Apresentação do projeto

Este projeto foi desenvolvido como parte da atividade P1 da trilha de estudos em Inteligência Artificial e Modelos de Linguagem (LLMs), com o objetivo de analisar a aplicação de modelos de linguagem em um cenário de atendimento de uma instituição de ensino digital.

O estudo considera mensagens enviadas por estudantes e investiga como a inteligência artificial pode auxiliar na identificação dos assuntos, na classificação das solicitações e no apoio ao encaminhamento para os setores responsáveis.

O trabalho foi desenvolvido em três níveis de aprofundamento: básico, intermediário e avançado, documentando a evolução das análises, dos prompts, dos testes e das recomendações técnicas.

## 2. Objetivo

Analisar as possibilidades de utilização de modelos de linguagem no apoio ao atendimento de estudantes, identificando tarefas adequadas à inteligência artificial, limitações, riscos e situações que exigem avaliação humana.

A proposta busca compreender como os prompts podem ser aprimorados para produzir classificações mais consistentes, sem atribuir ao modelo decisões que dependem de autorização, validação ou responsabilidade institucional.

## 3. Funcionalidades analisadas

Durante o desenvolvimento, foram analisadas três funcionalidades principais:

- **Classificação de mensagens:** identificação do assunto principal e de possíveis assuntos secundários nas solicitações dos estudantes.
- **Encaminhamento de solicitações:** identificação do setor ou da equipe responsável pelo atendimento, considerando a necessidade de avaliação humana.
- **Análise de solicitações que envolvem decisões importantes:** identificação de situações relacionadas a benefícios, revisão de notas e confirmações financeiras, que não devem ser decididas exclusivamente por um modelo de linguagem.

A análise considerou a adequação de cada funcionalidade ao uso de LLMs, alternativas convencionais e os possíveis impactos de erros.

## 4. Evolução do projeto

O desenvolvimento foi organizado em três níveis, permitindo aprofundar gradualmente a análise da aplicação de modelos de linguagem.

### Nível básico

- Análise inicial do cenário de atendimento.
- Identificação e avaliação das funcionalidades.
- Elaboração do primeiro protótipo de prompt (V1).
- Criação de exemplos fictícios para os testes iniciais.

### Nível intermediário

- Desenvolvimento e aprimoramento dos prompts V2 e V3.
- Definição de critérios de avaliação antes da realização dos experimentos.
- Elaboração de oito casos de teste fictícios, contemplando situações comuns, ambíguas, incompletas e solicitações com múltiplos assuntos.
- Comparação das respostas obtidas com as três versões dos prompts.
- Identificação de limitações e situações que exigem encaminhamento humano.

### Nível avançado

- Análise dos riscos relacionados ao uso de modelos de linguagem.
- Considerações sobre privacidade e proteção de dados, com base na LGPD.
- Definição de medidas de mitigação e práticas de governança.
- Elaboração de uma recomendação técnica sobre a utilização da inteligência artificial no cenário analisado.
- Avaliação da possibilidade de implantação de um projeto-piloto controlado.

## 5. Estrutura de arquivos

```text
P1-TrendsIA/
├── analises/
│   ├── recomendacao_final.md
│   └── riscos_e_governanca.md
├── prompts/
│   ├── prompt_v1.md
│   ├── prompt_v2.md
│   └── prompt_v3.md
├── testes/
│   ├── casos_de_teste.md
│   ├── criterios_avaliacao.md
│   └── resultados_experimentos.md
├── MEMORANDO_TECNICO.md
└── README.md
```

## 6. Ferramentas e modelos utilizados

- **ChatGPT:** utilizado na execução dos experimentos com os prompts V1, V2 e V3, na análise das respostas e na comparação dos resultados.
- **Markdown:** utilizado na elaboração e organização dos documentos, prompts e registros dos experimentos.
- **Git:** utilizado para o controle de versão e acompanhamento da evolução do projeto.
- **GitHub:** utilizado para armazenar e disponibilizar publicamente o repositório, além de organizar branches, commits, pull requests e releases.

## 7. Como reproduzir os experimentos

Os experimentos podem ser reproduzidos utilizando o ChatGPT, seguindo as etapas:

1. Acessar os arquivos da pasta `prompts/`.
2. Selecionar a versão do prompt que será avaliada (V1, V2 ou V3).
3. Copiar o conteúdo do prompt e utilizá-lo em uma conversa no ChatGPT.
4. Selecionar um dos casos fictícios disponíveis em `testes/casos_de_teste.md`.
5. Enviar a mensagem ao modelo e registrar a resposta obtida.
6. Comparar o resultado com os critérios definidos em `testes/criterios_avaliacao.md`.
7. Consultar `testes/resultados_experimentos.md` para verificar os resultados e as comparações realizadas durante o projeto.

Os testes utilizam exclusivamente situações fictícias, sem informações reais de estudantes.

## 8. Memorando técnico

O documento **[MEMORANDO TÉCNICO](MEMORANDO_TECNICO.md)** reúne a análise do cenário, a decomposição das funcionalidades, os experimentos realizados, os riscos identificados, as recomendações técnicas e a conclusão do estudo.

## 9. Vídeo de apresentação

Link do Vídeo: https://youtu.be/rcnnynFBwQ0

## 10. Autoria

**Jaqueline da Silva Miranda**


