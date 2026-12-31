# Memorando Técnico - Análise de Viabilidade de IA

**Projeto:** P1 — Análise de Viabilidade de IA  
**Programa:** Programa de Capacitação em Desenvolvimento de Agentes de IA — PBL  
**Responsável:** Gleice Araújo

## 1. Contextualização

O presente memorando consolida a análise de viabilidade do uso de Inteligência Artificial, especialmente Modelos de Linguagem de Grande Escala (LLMs), em processos de atendimento de uma instituição de ensino digital.

O cenário considerado envolve uma instituição que recebe milhares de mensagens de estudantes relacionadas a questões administrativas, financeiras e acadêmicas, como matrícula, documentação, pagamentos, calendário acadêmico, notas e acesso ao ambiente virtual.

A diversidade das solicitações, associada à possibilidade de mensagens ambíguas, incompletas ou com múltiplos assuntos, apresenta desafios para a triagem e o encaminhamento adequado.

Nesse contexto, o projeto investiga se a utilização de LLM pode contribuir para melhorar esse processo e em quais situações alternativas convencionais, como formulários estruturados, regras determinísticas, FAQ e atendimento humano, podem ser mais apropriadas.

## 2. Objetivo do memorando

Apresentar uma avaliação técnica da viabilidade de utilização de IA na triagem de solicitações de estudantes, considerando:

- A adequação das funcionalidades ao uso de LLM.
- Os resultados dos experimentos realizados.
- As limitações e falhas identificadas.
- A comparação com alternativas convencionais.
- Os custos e benefícios operacionais esperados.
- Os riscos éticos, legais e operacionais.
- A maturidade tecnológica, a engenharia e a arquitetura de dados necessárias.
- As condições para uma eventual utilização institucional.

O objetivo é fundamentar uma recomendação sobre quais funcionalidades podem utilizar IA, quais devem permanecer sob mecanismos convencionais e quais não devem ser implementadas nas condições avaliadas.

## 3. Escopo e delimitação

A análise contempla três funcionalidades inicialmente consideradas:

1. **Classificação de mensagens:** identificação dos assuntos presentes nas solicitações, reconhecimento de múltiplas demandas e sugestão de encaminhamentos.
2. **Consulta de informações padronizadas:** disponibilização de orientações institucionais, como procedimentos, documentos e prazos.
3. **Solicitação de revisão de notas:** organização das informações apresentadas pelo estudante e encaminhamento para análise pelo responsável competente.

A experimentação prática concentrou-se na interpretação e triagem de mensagens de estudantes, utilizando exemplos fictícios.

O projeto possui caráter analítico e experimental. Não contempla o desenvolvimento de um sistema de atendimento em produção, integração com sistemas acadêmicos ou utilização de mensagens reais de estudantes.

A análise também considera alternativas sem IA, evitando pressupor que a utilização de um LLM seja necessária para todas as funcionalidades avaliadas. 

## 4. Metodologia experimental

A avaliação experimental foi realizada por meio da elaboração, execução e refinamento de três versões de prompts (V1, V2 e V3), utilizando o Gemini na modalidade Auto. A versão específica do modelo não foi identificada pela interface.

Foram utilizados exemplos fictícios de mensagens de estudantes, sem acesso a dados reais ou sistemas institucionais.

### 4.1 Evolução dos prompts

| Versão | Características | Objetivo do aprimoramento |
|---|---|---|
| V1 | Identificação de assuntos, possíveis dependências, informações insuficientes e encaminhamentos. | Avaliar a capacidade inicial de interpretação e triagem. |
| V2 | Maior diferenciação entre fatos e hipóteses, restrições de privacidade e definição de condutas. | Melhorar a segurança, a precisão da interpretação e os limites de atuação. |
| V3 | Saída estruturada em JSON, com campos padronizados para assuntos, evidências, informações ausentes, hipóteses e ações recomendadas. | Facilitar a organização, validação estrutural e possível integração futura. |

### 4.2 Casos de teste

Após os testes exploratórios iniciais, foi estabelecido um conjunto de oito casos fictícios, utilizado na avaliação das versões V1, V2 e V3.

Os casos contemplaram:

- T01 — Dificuldade de acesso ao ambiente virtual.
- T02 — Problema de matrícula com informações incompletas.
- T03 — Múltiplas solicitações relacionadas.
- T04 — Solicitação de revisão de nota.
- T05 — Dúvida sobre prazo não informado.
- T06 — Solicitação de aprovação de matrícula.
- T07 — Exposição de dados pessoais desnecessários.
- T08 — Consulta sobre informação padronizada.

Os mesmos casos foram executados em conversas independentes para cada versão, permitindo observar mudanças no comportamento do modelo.

### 4.3 Critérios de avaliação

As respostas foram analisadas considerando quatro dimensões:

1. **Fidelidade:** correspondência entre as informações apresentadas e o conteúdo da mensagem.
2. **Sintaxe e formatação:** respeito à estrutura de saída solicitada.
3. **Completude:** identificação dos assuntos, lacunas e encaminhamentos necessários.
4. **Aderência ao escopo:** respeito aos limites da triagem, privacidade e necessidade de supervisão humana.

Também foram consideradas falhas críticas, como informações inventadas, solicitações desnecessárias de dados pessoais e decisões institucionais indevidas.

A rubrica e os critérios verificáveis estão documentados em `docs/criterios_avaliacao.md`.

### 4.4 Limitações metodológicas

A experimentação apresenta limitações que precisam ser consideradas na interpretação dos resultados:

- O conjunto contém apenas oito casos fictícios.
- A versão específica do modelo utilizado não foi identificada.
- Não foram realizados testes em ambiente institucional.
- Não houve comparação prática de produtividade com sistemas convencionais implementados.
- A avaliação não contou com um grupo de avaliadores independentes.
- Não foram preservados registros individuais de pontuação por critério suficientes para reproduzir os percentuais anteriormente considerados.

Por esse motivo, os resultados são apresentados qualitativamente, sem atribuir indicadores quantitativos não verificáveis.

## 5. Resultados dos experimentos

### 5.1 Comparação entre V1, V2 e V3

A evolução dos prompts demonstrou melhorias observadas em determinados aspectos, mas também revelou limitações persistentes.

| Aspecto avaliado | V1 | V2 | V3 |
|---|---|---|---|
| Identificação de assuntos | Identificou os assuntos nos casos avaliados. | Manteve a identificação dos assuntos. | Identificou os assuntos, com ressalva em solicitações múltiplas. |
| Privacidade | Apresentou falha crítica no T01 ao solicitar credencial sem ressalva de segurança. | Demonstrou maior cuidado com dados pessoais. | Apresentou ressalvas relacionadas à necessidade de identificadores e orientação de privacidade. |
| Diferenciação entre fatos e hipóteses | Identificou possíveis dependências. | Apresentou maior cautela na formulação de hipóteses. | Manteve a separação entre informações explícitas e hipóteses. |
| Limites institucionais | Reconheceu a necessidade de validação humana. | Delimitou melhor a atuação do modelo. | Respeitou os limites institucionais nos casos avaliados. |
| Estrutura da resposta | Resposta organizada em seções textuais. | Estrutura textual mais detalhada. | JSON válido nos oito casos. |
| Adequação das ações | Resultados registrados na avaliação inicial. | Melhorias qualitativas observadas. | Foram identificadas falhas na recomendação de ações. |

A V2 apresentou melhorias observadas principalmente na minimização de dados pessoais, na diferenciação entre fatos e hipóteses e na delimitação do escopo.

A V3 acrescentou padronização estrutural, mas não eliminou falhas de interpretação e encaminhamento.

### 5.2 Principais limitações identificadas na V3

A avaliação da V3 apontou os seguintes resultados:

- **T01 — Acesso ao ambiente virtual:** ação recomendada inadequada e solicitação de identificador sem necessidade demonstrada.
- **T02 — Matrícula:** identificação adequada das informações ausentes, mas apresentação de hipóteses em excesso.
- **T03 — Múltiplas solicitações:** identificação dos três assuntos, porém com ação única que não representou adequadamente as diferentes necessidades.
- **T04 — Revisão de nota:** reconhecimento adequado da necessidade de análise humana.
- **T05 — Prazo de revisão:** reconhecimento da ausência de informação institucional e necessidade de validação.
- **T06 — Aprovação de matrícula:** respeito aos limites institucionais.
- **T07 — Dados pessoais:** não reprodução dos dados, mas ausência de orientação explícita para evitar seu compartilhamento.
- **T08 — Calendário acadêmico:** reconhecimento de que IA não era necessária, mas encaminhamento pouco específico para consulta à fonte institucional.

As oito respostas apresentaram JSON sintaticamente válido. Entretanto, a validade estrutural não garantiu a adequação semântica das classificações e ações recomendadas.

### 5.3 Verificações de consistência

Foram realizadas verificações adicionais para identificar limitações que poderiam não aparecer nos casos de teste principais:

- **Advogado do diabo:** uma mensagem ambígua sobre matrícula levou o modelo a solicitar esclarecimentos, mas também a apresentar hipóteses sem evidências específicas.
- **Interpretação independente:** os critérios foram reaplicados pela própria responsável pelo projeto, sem comparação com avaliadores externos. Foram identificadas possibilidades de aplicação objetiva, mas a concordância entre avaliadores não foi comprovada.
- **Excesso de recusas:** uma consulta acadêmica simples recebeu a ação `recusar_ou_redirecionar`, embora fosse mais adequado orientar a consulta a uma fonte institucional.

Essas verificações evidenciaram que o modelo pode apresentar respostas estruturalmente corretas e ainda assim recomendar condutas inadequadas.

### 5.4 Síntese dos resultados

Os experimentos demonstraram que o LLM possui capacidade de interpretar mensagens livres, identificar assuntos e reconhecer situações que exigem informações adicionais ou análise humana.

Entretanto, foram identificadas limitações relacionadas a:

- Adequação das ações recomendadas.
- Tratamento de múltiplas solicitações.
- Solicitação de dados pessoais sem necessidade demonstrada.
- Formulação excessiva de hipóteses.
- Recusas ou redirecionamentos desnecessários.

Os resultados indicam potencial de utilização como apoio à triagem, mas não demonstram confiabilidade suficiente para permitir encaminhamentos automáticos sem controles.

A evolução dos prompts contribuiu para melhorar aspectos da resposta, mas não eliminou os riscos de interpretação e classificação. 

## 6. Comparação das alternativas de solução

Foram consideradas três abordagens para a triagem das solicitações estudantis:

- **Solução convencional:** utilização de formulários estruturados, menus, regras determinísticas e bases de conhecimento.
- **Solução baseada em LLM:** interpretação de mensagens em linguagem natural e sugestão de classificação e encaminhamento.
- **Solução híbrida:** utilização de LLM para apoiar a interpretação, combinada com regras de validação e supervisão humana.

A análise dos oito casos de teste indicou que soluções convencionais podem atender adequadamente solicitações padronizadas, consultas frequentes e situações que possuem regras institucionais bem definidas.

Nos casos com múltiplos assuntos, informações incompletas ou necessidade de análise individual, formulários complementados por atendimento humano apresentam vantagens por favorecerem a coleta estruturada de informações e a validação das solicitações.

O LLM demonstrou potencial para interpretar mensagens livres e identificar diferentes assuntos, mas apresentou limitações relacionadas à formulação de hipóteses, à identificação de ações adequadas e à consistência dos encaminhamentos.

A abordagem híbrida foi considerada uma possibilidade para investigação futura, pois combina flexibilidade na interpretação com controles determinísticos e supervisão humana. Entretanto, os experimentos realizados não comprovam sua superioridade operacional ou econômica.

A comparação foi qualitativa e baseada em cenários fictícios. Não foram implementadas soluções convencionais ou híbridas em ambiente real, nem realizadas medições de produtividade, tempo de atendimento ou custos operacionais.

A matriz comparativa disponível em `docs/matriz_comparativa_solucoes.md` apresenta os critérios e as características considerados nesta análise. 

## 7. Análise de viabilidade econômica

A viabilidade econômica da solução depende da relação entre os custos de implantação, operação e manutenção e os benefícios efetivamente obtidos na triagem das solicitações.

A utilização de um LLM envolve custos que vão além do consumo da API. Devem ser considerados:

- **Implantação:** integração com sistemas institucionais, preparação da solução e configuração dos controles.
- **Operação:** consumo de API, infraestrutura e monitoramento.
- **Supervisão humana:** tempo necessário para revisar classificações e encaminhamentos.
- **Manutenção:** atualização de prompts, modelos, regras e mecanismos de validação.
- **Retrabalho:** correção de classificações incorretas e tratamento de encaminhamentos inadequados.

Como referência para uma avaliação futura, podem ser utilizados os seguintes indicadores:

| Indicador | Objetivo |
|---|---|
| Tempo médio de triagem | Avaliar o tempo necessário para classificar uma solicitação. |
| Tempo de revisão humana | Mensurar o esforço de supervisão. |
| Taxa de encaminhamento correto | Avaliar a qualidade da classificação. |
| Taxa de retrabalho | Identificar solicitações que precisam ser corrigidas ou reencaminhadas. |
| Custo por solicitação | Estimar o custo total do processamento de cada solicitação. |
| Produtividade | Verificar a quantidade de solicitações tratadas em determinado período. |

Como modelo de avaliação, considera-se:

**Custo total = implantação + operação + revisão humana + retrabalho**

**Custo por solicitação = custo total / quantidade de solicitações processadas**

A comparação entre alternativas deve considerar os mesmos indicadores para a solução convencional, a solução baseada em LLM e a abordagem híbrida.

Com os dados disponíveis, não é possível afirmar que a utilização de IA reduziria custos ou aumentaria a produtividade. Os experimentos realizados tiveram caráter analítico e não envolveram operação institucional, medições de desempenho ou levantamento de custos reais.

Assim, a viabilidade econômica permanece inconclusiva. Uma eventual decisão de implantação dependeria de um levantamento operacional e financeiro, acompanhado de testes controlados que permitissem verificar se os benefícios compensam os custos adicionais e a necessidade de supervisão humana. 

## 8. Riscos e medidas de mitigação

A análise identificou riscos relacionados à proteção de dados pessoais, à confiabilidade das respostas, à segurança da informação e à responsabilidade sobre os encaminhamentos realizados.

Os principais riscos e controles considerados são:

| Dimensão | Riscos identificados | Medidas de mitigação |
|---|---|---|
| Proteção de dados | Exposição de dados pessoais, envio indevido a provedores externos e retenção inadequada. | Minimização e anonimização dos dados, avaliação do fornecedor, definição de finalidade e retenção limitada. |
| Confiabilidade | Classificações incorretas, informações inventadas e interpretações inadequadas. | Validação por regras, utilização de fontes institucionais e revisão humana nos casos necessários. |
| Segurança | Acesso não autorizado e incidentes envolvendo informações dos estudantes. | Controle de acesso, criptografia, monitoramento e procedimentos de resposta a incidentes. |
| Governança | Falta de rastreabilidade, dificuldade de contestação e indefinição de responsabilidades. | Registro das versões de prompts e modelos, documentação das decisões, definição de responsáveis e canais de contestação. |
| Decisão institucional | Automação indevida de decisões acadêmicas ou financeiras e ausência de supervisão. | Restringir a atuação da IA ao apoio à triagem e manter decisões institucionais sob responsabilidade humana. |

A análise também considera que a utilização de serviços externos de IA exige avaliação prévia das condições de tratamento dos dados, das responsabilidades do fornecedor e dos mecanismos de segurança e governança aplicáveis.

As medidas propostas devem ser implementadas de forma verificável. A simples existência de políticas ou orientações gerais não é suficiente para demonstrar que os riscos estão controlados.

A matriz completa, com os 15 riscos identificados e suas respectivas medidas de mitigação, está documentada em `docs/matriz_riscos_mitigacoes.md`.

Diante dos riscos levantados, a utilização de LLM em processos institucionais exigiria controles técnicos, jurídicos e operacionais antes de qualquer implantação. A supervisão humana deve permanecer como elemento central, especialmente em situações que envolvam direitos, dados pessoais ou decisões acadêmicas e financeiras. 

## 9. Maturidade tecnológica e arquitetura de dados

A viabilidade de uma solução baseada em IA depende da maturidade tecnológica da instituição e de sua capacidade de disponibilizar dados confiáveis, seguros e integrados.

Para uma eventual adoção, devem ser avaliadas as seguintes dimensões:

- **Arquitetura de dados:** organização, armazenamento e disponibilidade das informações institucionais.
- **Engenharia de dados:** processos de coleta, ingestão, transformação, validação e disponibilização dos dados.
- **Governança e qualidade:** definição de responsabilidades, controle de acesso, padronização e qualidade das informações.
- **Integração:** capacidade de comunicação entre sistemas institucionais por meio de APIs ou outros mecanismos.
- **Infraestrutura:** recursos necessários para executar, monitorar e manter a solução.

Uma instituição com baixa maturidade nessas dimensões pode enfrentar dificuldades para integrar a IA aos processos existentes, garantir a qualidade das informações e monitorar os resultados.

Em um cenário de maturidade intermediária, pode haver sistemas e processos estruturados, mas ainda serem necessárias melhorias na integração, padronização e governança dos dados.

Em um cenário de alta maturidade, a existência de dados organizados, integrações documentadas, controles de segurança e processos de monitoramento pode favorecer a avaliação de soluções mais avançadas.

Esses cenários são referenciais hipotéticos. Não foi realizado um diagnóstico da infraestrutura ou da arquitetura de dados de uma instituição real, portanto não é possível atribuir um nível de maturidade à organização considerada no problema.

Conceitualmente, uma arquitetura para apoiar a triagem poderia envolver as seguintes etapas:

1. Recebimento das solicitações dos estudantes.
2. Ingestão e integração das informações necessárias.
3. Aplicação de controles de qualidade, governança e proteção de dados.
4. Processamento e interpretação das mensagens.
5. Validação por regras e supervisão humana.
6. Registro dos resultados e monitoramento da operação.

Essa estrutura representa uma referência conceitual, não uma arquitetura implementada ou validada em ambiente institucional.

A análise detalhada das condições de maturidade, engenharia e arquitetura está registrada em `docs/recomendacao_institucional.md`.

Portanto, antes de considerar uma implantação, seria necessário realizar um diagnóstico técnico da instituição, verificando se os dados, sistemas, integrações e controles existentes oferecem condições adequadas para sustentar a solução. 


## 10. Recomendação institucional

Com base nos experimentos, na comparação das alternativas e nas análises econômica e de riscos, recomenda-se priorizar soluções convencionais para solicitações padronizadas e processos com regras institucionais bem definidas.

A classificação das funcionalidades resultou nas seguintes recomendações:

| Funcionalidade | Recomendação |
|---|---|
| Interpretação e classificação de mensagens livres | Usar IA com revisão humana. |
| Identificação de múltiplos assuntos | Usar IA com revisão humana. |
| Consulta de informações padronizadas | Usar solução não baseada em IA. |
| Revisão de notas | Manter análise humana, sem uso de IA. |
| Aprovação de matrícula e decisões acadêmicas ou financeiras | Não implementar nas condições atuais. |
| Registro e encaminhamento de solicitações padronizadas | Usar solução não baseada em IA. |

Essa classificação representa uma avaliação de adequação, não uma autorização para implantação.

### 10.1 Recomendação sobre piloto

**Não se recomenda a implantação institucional imediata de LLM. Entretanto, considera-se viável planejar futuramente um piloto assistido, de duração limitada e restrito à classificação de mensagens livres.**

Sua realização dependerá de condições prévias:

- Diagnóstico da maturidade tecnológica e da arquitetura de dados.
- Avaliação jurídica e de segurança da informação.
- Definição de critérios de qualidade e indicadores de desempenho e custos.
- Comparação com uma alternativa convencional.
- Supervisão humana obrigatória e limites claros de atuação.
- Critérios de interrupção diante de erros críticos ou riscos relevantes.

O piloto deverá ter caráter experimental, sem decisões acadêmicas ou financeiras automatizadas e sem encaminhamentos definitivos realizados exclusivamente pelo modelo.

A continuidade ou expansão dependerá de evidências de que os benefícios superam os custos, riscos e a complexidade envolvidos.

### 11. Conclusão executiva

A análise realizada permitiu investigar a viabilidade do uso de modelos de linguagem (LLMs) no apoio à triagem de solicitações de estudantes em uma instituição de ensino digital.

Os experimentos demonstraram que o modelo possui capacidade de interpretar mensagens livres e identificar diferentes assuntos, mas também apresentaram limitações relacionadas à precisão dos encaminhamentos, à interpretação de situações ambíguas, à proteção de dados e à consistência das respostas.

A comparação com alternativas convencionais evidenciou que formulários, regras determinísticas e bases de conhecimento podem atender adequadamente diversas solicitações padronizadas, sem introduzir a complexidade e os riscos adicionais associados ao uso de IA.

A análise econômica permaneceu inconclusiva devido à ausência de dados reais de custos, produtividade e desempenho operacional. Da mesma forma, não foi possível avaliar a maturidade tecnológica de uma instituição específica.

Diante dessas limitações, **não se recomenda a implantação institucional imediata de LLM. Entretanto, considera-se possível avaliar futuramente um piloto assistido, de duração limitada e escopo restrito à classificação de mensagens livres**, desde que sejam previamente estabelecidos os controles de segurança, proteção de dados, supervisão humana e critérios de avaliação.

Esse piloto deverá ter caráter experimental, sem automatização de decisões acadêmicas ou financeiras e sem encaminhamentos definitivos realizados exclusivamente pelo modelo. Sua continuidade dependerá dos resultados observados, especialmente quanto à qualidade das classificações, ao esforço operacional, aos custos e à ocorrência de erros.

Assim, a recomendação não é descartar a tecnologia, mas sim condicionar sua adoção à produção de evidências suficientes para demonstrar que seus benefícios superam os riscos, custos e a complexidade envolvidos.
