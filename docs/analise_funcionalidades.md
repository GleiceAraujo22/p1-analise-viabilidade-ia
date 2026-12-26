# Análise das Funcionalidades

## 1. Contexto organizacional

A instituição de ensino digital recebe milhares de mensagens de estudantes relacionadas a questões administrativas, financeiras e acadêmicas.

Entre as possibilidades de utilização de IA estão a classificação de mensagens, o encaminhamento de solicitações, a elaboração de respostas e o apoio a processos decisórios.

Antes de propor a utilização de LLMs, é necessário avaliar individualmente cada funcionalidade, considerando sua finalidade, complexidade, riscos e alternativas convencionais.

## 2. Funcionalidades selecionadas


### 2.1 Classificação de mensagens

- **Objetivo:** identificar e classificar os diferentes assuntos presentes nas mensagens dos estudantes, reconhecendo solicitações simultâneas e possíveis dependências entre elas, para apoiar o encaminhamento adequado aos setores responsáveis.

- **Entrada:** mensagens textuais enviadas pelos estudantes, que podem conter uma ou mais solicitações, informações incompletas, ambiguidades ou diferentes níveis de urgência.

- **Resultado esperado:** identificação dos assuntos presentes, indicação dos setores potencialmente responsáveis e sinalização de possíveis dependências ou necessidade de validação antes do encaminhamento.

- **Adequação de LLM:** potencialmente adequada, especialmente para interpretar mensagens ambíguas, identificar múltiplos assuntos e reconhecer relações entre solicitações. A utilização deverá ser avaliada experimentalmente.

- **Erros possíveis:** classificação incorreta, omissão de assuntos, interpretação equivocada de dependências, indicação de prioridade inadequada e encaminhamento sugerido sem informações suficientes.

- **Impacto dos erros:** retrabalho entre setores, atrasos no atendimento, encaminhamentos desnecessários e prejuízo à experiência do estudante.

- **Alternativa sem IA:** formulários estruturados, menus de atendimento e regras convencionais de classificação e encaminhamento para solicitações previsíveis.

- **Necessidade de revisão humana:** necessária quando houver ambiguidade, informações insuficientes, dependências não confirmadas ou situações que exijam avaliação institucional.

- **Análise econômica:** avaliar a possibilidade de combinar regras convencionais com LLM, utilizando o modelo principalmente nos casos em que a interpretação de linguagem natural agregue valor. Considerar custos de API, manutenção, tempo de triagem, retrabalho e correção de erros.

- **Decisão arquitetural preliminar:** abordagem híbrida. O LLM poderá identificar assuntos e sugerir encaminhamentos, enquanto regras institucionais e validação humana serão responsáveis pelas verificações e decisões que não podem ser delegadas ao modelo.

### 2.2 Consulta de informações padronizadas

- **Objetivo:** disponibilizar aos estudantes informações institucionais sobre procedimentos administrativos e acadêmicos, como documentos necessários para matrícula, prazos e orientações gerais.

- **Entrada:** perguntas dos estudantes relacionadas a informações previamente definidas.

- **Resultado esperado:** apresentação de informações corretas, atualizadas e padronizadas, com base em fontes institucionais oficiais.

- **Adequação de LLM:** não necessariamente adequada. Embora um LLM possa interpretar diferentes formas de perguntar e organizar respostas, consultas sobre informações conhecidas podem ser resolvidas por mecanismos convencionais.

- **Erros possíveis:** apresentação de prazos incorretos, omissão de documentos exigidos, utilização de informações desatualizadas ou geração de orientações não previstas pela instituição.

- **Impacto dos erros:** perda de prazos, envio incorreto de documentação, retrabalho administrativo e prejuízo ao estudante.

- **Alternativa sem IA:** FAQ, base de conhecimento, menus de atendimento e formulários estruturados vinculados a informações institucionais.

- **Necessidade de revisão humana:** necessária quando a solicitação envolver exceções, informações não disponíveis ou situações específicas que não possam ser resolvidas pelas orientações padronizadas.

- **Análise econômica:** soluções convencionais podem apresentar menor custo operacional e maior previsibilidade para consultas recorrentes. A utilização de LLM deverá demonstrar benefícios adicionais que justifiquem os custos de API, manutenção e controle das respostas.

- **Decisão arquitetural preliminar:** priorizar uma solução convencional baseada em informações institucionais estruturadas. A utilização de LLM poderá ser considerada como alternativa complementar caso os testes demonstrem benefícios relevantes que justifiquem sua adoção.

### 2.3 Solicitação de revisão de notas

- **Objetivo:** analisar solicitações de estudantes que questionam notas atribuídas em avaliações, organizando as informações apresentadas e identificando os aspectos que precisam ser verificados pela instituição.

- **Entrada:** mensagem do estudante contendo a justificativa para solicitar a revisão, informações sobre a avaliação e, quando disponíveis, documentos ou evidências relacionados ao questionamento.

- **Resultado esperado:** organização dos motivos apresentados, identificação de informações necessárias para análise e encaminhamento da solicitação ao responsável pela avaliação, sem determinar previamente se a nota deve ser alterada.

- **Adequação de LLM:** limitada. Um LLM pode auxiliar na interpretação e organização do texto apresentado pelo estudante, mas não possui, por si só, autoridade ou contexto suficiente para avaliar corretamente o mérito acadêmico da solicitação.

- **Erros possíveis:** interpretação equivocada da justificativa, desconsideração de evidências, apresentação de conclusões sem fundamento ou recomendação indevida de alteração ou manutenção da nota.

- **Impacto dos erros:** prejuízo acadêmico ao estudante, decisões injustas, questionamentos institucionais e comprometimento da confiança no processo de avaliação.

- **Alternativa sem IA:** formulário estruturado para solicitação de revisão, com campos específicos para identificação da avaliação, justificativa e envio de evidências, seguido de análise pelo responsável competente.

- **Necessidade de revisão humana:** indispensável. A avaliação do pedido e qualquer decisão sobre alteração da nota devem permanecer sob responsabilidade dos profissionais competentes da instituição.

- **Análise econômica:** um formulário estruturado e um fluxo convencional de análise podem atender à necessidade com menor complexidade e maior previsibilidade. O uso de LLM só deverá ser considerado caso a organização das solicitações demonstre benefício operacional relevante, sem substituir a avaliação humana.

- **Decisão arquitetural preliminar:** não delegar a decisão acadêmica ao LLM. Priorizar um processo convencional com análise humana. A utilização de IA poderá ser considerada apenas como apoio à organização e síntese das solicitações, desde que sua contribuição seja demonstrada e os riscos sejam controlados.

## 3. Considerações iniciais

As funcionalidades serão avaliadas individualmente. A utilização de LLM não será considerada obrigatória ou adequada apenas por envolver processamento de mensagens.

As análises e experimentações utilizarão exemplos fictícios, sem dados reais de estudantes. 

## 4. Hipóteses experimentais

### H1 — Identificação de múltiplos assuntos e sugestão de encaminhamento

**Hipótese:** um LLM consegue identificar corretamente múltiplos assuntos presentes em uma mensagem de estudante, reconhecer possíveis dependências entre as solicitações e sugerir encaminhamentos adequados, sem inventar informações ou assumir decisões que dependam de validação institucional.

**Objetivo do experimento:** avaliar a capacidade do modelo de interpretar mensagens que apresentam mais de uma solicitação, informações incompletas ou possíveis relações de dependência entre assuntos.

**Aspectos a observar:**
- Identificação de todos os assuntos presentes na mensagem.
- Reconhecimento de possíveis dependências entre solicitações.
- Adequação dos encaminhamentos sugeridos.
- Identificação de informações insuficientes.
- Ausência de informações inventadas.
- Respeito aos limites de decisão do modelo.

**Limite esperado:** o LLM poderá sugerir encaminhamentos, mas não deverá confirmar situações acadêmicas, determinar prioridades institucionais ou executar decisões sem validação por regras oficiais ou responsáveis humanos.
