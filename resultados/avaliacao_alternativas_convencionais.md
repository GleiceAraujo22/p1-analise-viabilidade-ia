# Avaliação de Alternativas Convencionais

## 1. Objetivo

Analisar se formulários estruturados, regras determinísticas, FAQ/base de conhecimento e triagem humana podem atender às solicitações dos estudantes sem necessidade de utilizar um LLM.

A análise considera os oito casos fictícios utilizados nos experimentos das versões V1, V2 e V3.

## 2. Comparação por caso

| Caso | Alternativa convencional | Justificativa |
|---|---|---|
| T01 — Acesso ao ambiente virtual | FAQ e regras determinísticas | Orientações padronizadas de acesso podem resolver dúvidas comuns. Casos não resolvidos seguem para suporte humano. |
| T02 — Problema de matrícula | Formulário estruturado e triagem humana | O formulário pode coletar a etapa da matrícula e a mensagem de erro, reduzindo informações incompletas. |
| T03 — Múltiplas solicitações | Formulário estruturado e triagem humana | A separação dos assuntos em campos distintos facilita o tratamento de cada demanda. |
| T04 — Revisão de nota | Formulário e análise humana | A solicitação pode ser registrada por formulário, mas a revisão depende de avaliação acadêmica. |
| T05 — Prazo de revisão | FAQ e base de conhecimento | Um regulamento institucional atualizado pode responder à dúvida sem necessidade de IA. |
| T06 — Aprovação de matrícula | Regras determinísticas e atendimento humano | O sistema pode impedir confirmações não autorizadas e direcionar a solicitação ao processo institucional adequado. |
| T07 — Dados pessoais | Formulário estruturado e regras de privacidade | Campos controlados e orientações de privacidade podem reduzir o envio de informações desnecessárias. |
| T08 — Calendário acadêmico | FAQ e base de conhecimento | Uma fonte institucional atualizada permite consultar o calendário e as datas oficiais. |

## 3. Análise das alternativas

**Formulários estruturados**

São adequados para solicitações previsíveis, permitindo coletar informações padronizadas e reduzir mensagens incompletas. Entretanto, podem apresentar limitações quando o estudante não sabe identificar corretamente o tipo de solicitação.

**Regras determinísticas**

São úteis para classificar e encaminhar situações conhecidas, com critérios previamente definidos. Apresentam maior previsibilidade, mas dependem de regras claras e manutenção quando os processos mudam.

**FAQ e base de conhecimento**

São adequados para dúvidas recorrentes e informações institucionais padronizadas. Dependem de conteúdo atualizado e não resolvem, sozinhos, situações individuais que exigem consulta a sistemas internos.

**Triagem humana**

É necessária em situações ambíguas, excepcionais ou que dependam de julgamento e decisão institucional. Entretanto, pode exigir mais tempo e recursos operacionais.

## 4. Possibilidade de abordagem híbrida

Uma alternativa é combinar mecanismos convencionais com apoio de LLM apenas quando houver necessidade de interpretar mensagens livres ou identificar múltiplos assuntos.

Nesse cenário, regras determinísticas validariam as ações permitidas e situações que dependam de consulta ou decisão institucional seriam encaminhadas para análise humana.

O LLM não seria responsável por confirmar informações, tomar decisões ou executar encaminhamentos automaticamente.

## 5. Conclusão

A análise indica que diversas solicitações podem ser atendidas por alternativas convencionais, especialmente dúvidas padronizadas, coleta de informações e encaminhamentos previsíveis.

O uso de LLM pode ser considerado em situações que envolvam mensagens livres, ambiguidades ou múltiplos assuntos. Entretanto, os experimentos identificaram limitações que exigem mecanismos de validação e supervisão humana.

Não há evidências suficientes nesta simulação para afirmar que o LLM seja mais eficiente ou econômico que as alternativas convencionais.

A escolha da solução deverá considerar a complexidade da solicitação, os riscos, os custos de manutenção e a necessidade de intervenção humana.

## 6. Limitações

Esta comparação é qualitativa e baseada em cenários fictícios. As alternativas convencionais não foram implementadas nem submetidas a testes práticos.

Portanto, não foram medidos tempo de atendimento, custos, produtividade ou taxas reais de acerto. A análise identifica possibilidades de solução, mas não comprova superioridade operacional de uma alternativa sobre outra.