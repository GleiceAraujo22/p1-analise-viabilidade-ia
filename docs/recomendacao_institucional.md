# Recomendação Institucional — Nível Avançado

## 1. Objetivo

Apresentar uma recomendação sobre o uso de inteligência artificial na triagem de solicitações de estudantes, considerando os resultados experimentais, as alternativas convencionais, os riscos identificados, a maturidade tecnológica e as condições necessárias para uma eventual adoção institucional.

## 2. Classificação das funcionalidades

| Funcionalidade | Recomendação | Justificativa |
|---|---|---|
| Interpretação e classificação de mensagens livres | Usar IA com revisão humana | Os testes demonstraram capacidade de identificar assuntos, mas também apontaram limitações em mensagens ambíguas, múltiplas solicitações e sugestões de encaminhamento. |
| Identificação de múltiplos assuntos | Usar IA com revisão humana | O modelo conseguiu identificar diferentes assuntos, mas nem sempre apresentou uma ação adequada para todos eles. |
| Consulta de informações padronizadas, como calendário acadêmico | Usar solução não baseada em IA | Informações factuais e previamente definidas podem ser disponibilizadas por FAQ, bases institucionais e regras determinísticas, reduzindo a necessidade de geração por LLM. |
| Solicitações de revisão de notas | Usar solução não baseada em IA | A análise e eventual alteração de resultados acadêmicos dependem de procedimentos e autoridade institucional, não devendo ser delegadas ao LLM. |
| Aprovação de matrícula e decisões acadêmicas ou financeiras | Não implementar nas condições atuais | O modelo não deve assumir decisões que dependem de validação e responsabilidade institucional. |
| Registro e encaminhamento de solicitações padronizadas | Usar solução não baseada em IA | Regras determinísticas e integrações podem executar essas tarefas de maneira previsível, sem necessidade de interpretação generativa. |

## 3. Justificativa da recomendação

Os experimentos demonstraram que o LLM pode contribuir para interpretar mensagens livres e sugerir classificações. Entretanto, também foram identificadas limitações relacionadas à interpretação de solicitações múltiplas, à formulação de ações e ao reconhecimento de situações que exigem intervenção humana.

As alternativas convencionais apresentam maior adequação para tarefas padronizadas, consultas factuais e procedimentos que dependem de regras institucionais previamente estabelecidas.

Dessa forma, a utilização de LLM deve ser restrita às funcionalidades em que a interpretação da linguagem natural possa agregar valor, mantendo validação por regras e supervisão humana.

## 4. Avaliação econômica e operacional

A análise econômica realizada identificou os principais componentes de custo e os indicadores necessários para comparar as alternativas, mas não existem dados operacionais reais suficientes para comprovar ganhos de produtividade ou redução de custos.

A avaliação futura deverá considerar:

- Tempo médio de triagem e revisão humana.
- Taxa de encaminhamento correto.
- Volume de retrabalho.
- Custo por solicitação.
- Consumo de API e infraestrutura.
- Custos de integração, manutenção e supervisão.
- Impacto operacional dos erros.

A adoção de LLM somente deverá ser considerada vantajosa se os benefícios obtidos superarem os custos adicionais de implantação, operação, manutenção e revisão humana.

## 5. Recomendação sobre um possível piloto

Os resultados atuais não são suficientes para justificar a implantação de um piloto operacional institucional.

Embora a classificação de mensagens livres seja uma funcionalidade candidata a investigação adicional, ainda faltam evidências sobre produtividade, custos reais, integração tecnológica e desempenho em condições operacionais.

Uma eventual reconsideração deverá depender das seguintes condições:

- Diagnóstico da maturidade tecnológica e da arquitetura de dados da instituição.
- Avaliação de segurança, privacidade e requisitos da LGPD.
- Definição de critérios objetivos de qualidade e encaminhamento.
- Comparação controlada com uma alternativa convencional.
- Definição de responsáveis pela supervisão e validação.
- Estabelecimento de critérios de interrupção diante de erros relevantes.
- Avaliação dos custos de operação, integração, manutenção e revisão humana.

Caso essas condições sejam atendidas, poderá ser avaliado um experimento controlado e de baixo risco, inicialmente sem execução automática de decisões institucionais.

## 6. Condições de maturidade tecnológica, engenharia e arquitetura de dados

A viabilidade de uma solução de IA não depende exclusivamente da capacidade do modelo utilizado. Também depende da estrutura tecnológica da instituição, da qualidade dos dados disponíveis, da organização dos processos e da capacidade de integração entre os sistemas.

Antes de considerar uma implantação, recomenda-se realizar um diagnóstico da maturidade institucional nos seguintes aspectos:

| Dimensão | Aspectos a avaliar | Importância para a solução |
|---|---|---|
| Arquitetura de dados | Organização das fontes, integração, centralização ou distribuição dos dados e disponibilidade das informações. | Permite identificar se os dados necessários estão acessíveis e organizados para apoiar a triagem. |
| Engenharia de dados | Processos de coleta, ingestão, transformação, validação e disponibilização dos dados. | Contribui para garantir que as informações utilizadas sejam consistentes, atualizadas e confiáveis. |
| Governança e qualidade | Responsáveis pelos dados, padrões de qualidade, controle de acesso, rastreabilidade e políticas de utilização. | Reduz riscos relacionados ao uso inadequado, à inconsistência e à exposição de informações. |
| Integração de sistemas | Disponibilidade de APIs, mecanismos de comunicação e integração entre plataformas institucionais. | Permite automatizar registros, consultas e encaminhamentos sem depender de operações manuais. |
| Infraestrutura tecnológica | Capacidade de processamento, armazenamento, monitoramento, segurança e manutenção. | Determina se a instituição possui condições técnicas para sustentar a solução. |

### 6.1. Recomendações conforme o nível de maturidade

| Nível de maturidade | Características | Direcionamento recomendado |
|---|---|---|
| Baixa | Sistemas isolados, dados descentralizados, processos pouco padronizados e ausência de integração consistente. | Priorizar organização e qualidade dos dados, padronização dos processos e automação convencional. Evitar integração operacional de LLM antes de estruturar os requisitos básicos. |
| Intermediária | Processos documentados, bases organizadas, controles de acesso e algumas integrações disponíveis. | Evoluir a arquitetura de dados, fortalecer a governança e avaliar o LLM em ambiente controlado, com validações e supervisão humana. |
| Alta | Sistemas integrados, dados governados, APIs disponíveis, infraestrutura estruturada e processos monitorados. | Considerar uma arquitetura híbrida, utilizando automação convencional para tarefas previsíveis e LLM para interpretação de mensagens livres, desde que os testes demonstrem benefícios. |

Esses níveis representam cenários hipotéticos de referência e não uma classificação da instituição analisada. A definição do nível real dependeria de diagnóstico técnico.

### 6.2. Implicações para a arquitetura da solução

Uma possível arquitetura deverá considerar a integração entre os canais de atendimento, as fontes de dados institucionais, os mecanismos de processamento e as etapas de validação.

O fluxo conceitual poderá envolver:

1. **Entrada de dados:** recebimento das solicitações pelos canais institucionais.
2. **Ingestão e integração:** coleta e organização das informações provenientes dos diferentes canais e sistemas.
3. **Camada de dados:** armazenamento e disponibilização de informações conforme regras de acesso e governança.
4. **Processamento:** aplicação de regras determinísticas e utilização de LLM quando a interpretação de linguagem natural for necessária.
5. **Validação:** conferência dos resultados, identificação de inconsistências e encaminhamento de situações complexas para análise humana.
6. **Integração operacional:** registro e encaminhamento das solicitações aos sistemas responsáveis.
7. **Monitoramento:** acompanhamento da qualidade, dos erros, dos custos e do desempenho da solução.

A arquitetura deverá ser definida conforme a realidade tecnológica da instituição, evitando introduzir complexidade ou componentes de IA que não apresentem benefício demonstrável.

## 7. Conclusão e posicionamento institucional

A análise não demonstra que a adoção de LLM seja necessária para todas as funcionalidades avaliadas.

As soluções convencionais apresentam adequação para processos padronizados e previsíveis, enquanto o LLM apresenta potencial complementar na interpretação de mensagens livres, desde que seus resultados sejam supervisionados.

Além disso, a adoção de qualquer solução deverá considerar a maturidade da engenharia e arquitetura de dados, a qualidade das informações, a integração entre sistemas e a capacidade institucional de manter os controles necessários.

Portanto, recomenda-se priorizar a automação convencional e não autorizar a implantação institucional de LLM nas condições atualmente avaliadas.

Uma possível utilização futura deverá ser precedida de validação técnica, econômica, jurídica e operacional, incluindo diagnóstico da infraestrutura e da maturidade de dados. A tecnologia deverá ser incorporada somente quando houver evidências de que seus benefícios superam os custos, riscos e complexidade envolvidos.