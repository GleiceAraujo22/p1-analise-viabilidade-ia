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

- Objetivo:
- Entrada:
- Resultado esperado:
- Adequação de LLM:
- Erros possíveis:
- Impacto dos erros:
- Alternativa sem IA:
- Necessidade de revisão humana:

### 2.3 Solicitação de revisão de notas

- Objetivo:
- Entrada:
- Resultado esperado:
- Adequação de LLM:
- Erros possíveis:
- Impacto dos erros:
- Alternativa sem IA:
- Necessidade de revisão humana:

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
