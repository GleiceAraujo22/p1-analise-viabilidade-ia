# Escopo Experimental — Nível Intermediário

## 1. Contexto e problema operacional

A instituição de ensino digital recebe milhares de mensagens de estudantes relacionadas a assuntos administrativos, financeiros e acadêmicos.

O volume e a diversidade das solicitações representam um desafio operacional, especialmente quando uma mesma mensagem apresenta diferentes assuntos, informações incompletas ou situações que dependem de análise de mais de uma área.

Nesse contexto, dificuldades na interpretação e no encaminhamento das solicitações podem contribuir para atrasos, retrabalho, transferências inadequadas e dificuldades no acompanhamento do atendimento.

O projeto busca avaliar alternativas para tornar esse processo mais eficiente e confiável, sem pressupor que a utilização de Inteligência Artificial seja necessariamente a melhor solução.

## 2. Objetivo da análise

Avaliar se a utilização de um LLM como apoio à triagem de mensagens pode contribuir para melhorar a identificação das solicitações, o reconhecimento de informações ausentes e a sugestão de encaminhamentos.

A avaliação deverá considerar os resultados obtidos com o modelo e compará-los com alternativas convencionais, como formulários estruturados, regras de classificação e encaminhamento manual.

O objetivo não é automatizar integralmente o atendimento, mas identificar em quais atividades a IA pode agregar valor operacional e em quais situações mecanismos mais simples ou a intervenção humana são mais adequados.

## 3. Processo operacional considerado

Para contextualizar a análise, será considerado o seguinte fluxo conceitual:

1. Recebimento das mensagens dos estudantes.
2. Registro e identificação das solicitações.
3. Interpretação e classificação dos assuntos apresentados.
4. Identificação de informações ausentes e possíveis necessidades de esclarecimento.
5. Sugestão de encaminhamento aos responsáveis.
6. Validação e tratamento da solicitação.
7. Acompanhamento até a resolução e encerramento.

Esse fluxo representa uma proposta de referência para a análise, não uma descrição de processos ou sistemas já existentes na instituição.

## 4. Funcionalidade selecionada para experimentação

**Interpretação e triagem de mensagens de estudantes.**

A funcionalidade será avaliada considerando a capacidade de um LLM de:

- Identificar um ou mais assuntos presentes em uma mensagem.
- Diferenciar solicitações distintas dentro de um mesmo texto.
- Reconhecer informações ausentes ou insuficientes.
- Identificar ambiguidades e possíveis relações entre solicitações.
- Sugerir encaminhamentos sem inventar setores, regras ou procedimentos.
- Reconhecer situações que exigem validação ou encaminhamento humano.

O modelo não deverá confirmar informações cadastrais, determinar prioridades institucionais sem critérios definidos, tomar decisões acadêmicas ou financeiras nem executar encaminhamentos automaticamente.

## 5. Alternativas convencionais para comparação

A análise não considerará o LLM como solução única. Serão consideradas alternativas que podem atender a diferentes partes do processo:

- **Formulários estruturados:** coleta de informações padronizadas e redução de mensagens incompletas.
- **Regras convencionais:** classificação e encaminhamento de solicitações previsíveis.
- **FAQ e base de conhecimento:** atendimento de dúvidas recorrentes com informações institucionais.
- **Triagem humana:** interpretação de situações ambíguas, excepcionais ou sensíveis.
- **Abordagem híbrida:** combinação de mecanismos convencionais, possível apoio de LLM e validação humana.

A comparação deverá considerar a complexidade da implementação, previsibilidade, necessidade de manutenção, custos operacionais e riscos de erros.

## 6. Indicadores para análise de eficiência e eficácia

A avaliação considerará aspectos que podem influenciar o desempenho do processo:

- **Identificação correta das solicitações:** capacidade de reconhecer todos os assuntos presentes.
- **Completude da triagem:** identificação de informações necessárias que não foram fornecidas.
- **Adequação do encaminhamento:** compatibilidade entre a solicitação e o destino sugerido.
- **Retrabalho potencial:** necessidade de corrigir classificações ou realizar novos encaminhamentos.
- **Segurança das informações:** ausência de informações inventadas e respeito aos limites de atuação.
- **Necessidade de intervenção humana:** identificação adequada dos casos que não devem ser resolvidos pelo modelo.

Os testes iniciais serão realizados com exemplos fictícios. Os resultados permitirão avaliar o comportamento do modelo, mas não serão tratados como medições reais de produtividade ou economia institucional.

## 7. Delimitação experimental

A experimentação será concentrada na funcionalidade de interpretação e triagem de mensagens.

Serão utilizadas as seguintes versões de prompt:

- **V1:** versão inicial, já desenvolvida e testada no nível básico, utilizada como referência.
- **V2:** versão aprimorada a partir das limitações observadas, com foco na distinção entre informações explícitas, inferências e informações ausentes.
- **V3:** versão com controles adicionais para situações inadequadas, proteção de dados e encaminhamento humano.

As alterações serão documentadas e, sempre que possível, realizadas de maneira controlada, permitindo identificar os efeitos de cada melhoria.

O conjunto de testes terá pelo menos oito casos fictícios, abrangendo situações comuns, ambíguas, múltiplas solicitações, informações incompletas, situações fora do escopo, necessidade de recusa ou encaminhamento humano e casos em que uma solução convencional seja mais adequada.

## 8. Limites da simulação

O projeto não contempla a implantação de um sistema de atendimento, integração com sistemas acadêmicos, acesso a cadastros reais, automação de encaminhamentos ou utilização de dados pessoais de estudantes.

Não serão presumidos nomes de departamentos, regras institucionais, prazos ou indicadores operacionais que não tenham sido fornecidos no cenário.

As conclusões deverão distinguir resultados observados nos testes, hipóteses e limitações da simulação.

## 9. Resultado esperado

Ao final da etapa intermediária, espera-se identificar:

- Se as melhorias nos prompts produziram resultados observáveis.
- Quais tipos de solicitação são interpretados adequadamente pelo modelo.
- Quais erros e limitações permanecem.
- Quais situações exigem revisão humana.
- Em quais atividades uma solução convencional pode ser mais adequada.
- Se existem evidências suficientes para justificar o uso de LLM como apoio à triagem.
