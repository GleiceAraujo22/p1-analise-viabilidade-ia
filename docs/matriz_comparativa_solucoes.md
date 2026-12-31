# Matriz Comparativa de Soluções — Nível Avançado

## 1. Objetivo

Comparar alternativas para automatizar a triagem de solicitações de estudantes, considerando eficiência operacional, custos, qualidade, riscos e necessidade de supervisão humana.

## 2. Cenários avaliados

- **Cenário A — Convencional:** formulários estruturados, menus, FAQ e regras determinísticas.
- **Cenário B — LLM:** utilização de modelo de linguagem para interpretar mensagens livres e sugerir classificações e encaminhamentos.
- **Cenário C — Híbrido:** combinação de regras convencionais, automação de processos e LLM para situações em que a interpretação de linguagem natural possa agregar valor.

## 3. Comparação qualitativa

| Critério | Convencional | LLM | Híbrido |
|---|---|---|---|
| Mensagens padronizadas | Adequado | Pode ser desnecessário | Adequado |
| Mensagens ambíguas | Limitado | Potencialmente adequado | Potencialmente adequado |
| Múltiplas solicitações | Depende da estrutura do formulário | Pode identificar múltiplos assuntos, mas apresentou limitações nos testes | Pode combinar interpretação e regras |
| Previsibilidade | Alta quando as regras são claras | Variável | Depende dos controles |
| Custo de operação | Depende da infraestrutura e manutenção | Inclui consumo de API e revisão | Inclui custos dos componentes utilizados |
| Supervisão humana | Necessária em exceções | Necessária conforme risco | Necessária conforme risco |
| Automação de etapas | Sim | Sim, mediante integração e controles | Sim |
| Risco de respostas incorretas | Dependente das regras e fontes | Risco de interpretação e geração incorreta | Depende da divisão de responsabilidades |

## 4. Potencial de automação de processos

A automação pode gerar benefícios mesmo sem utilização de LLM, por meio de:

- Registro automático de solicitações.
- Identificação de categorias previamente definidas.
- Encaminhamento conforme regras institucionais.
- Consulta a informações em bases oficiais.
- Notificação sobre recebimento e andamento.
- Direcionamento de exceções para atendimento humano.

O LLM poderá ser considerado como componente complementar quando a mensagem livre exigir interpretação, identificação de múltiplos assuntos ou reconhecimento de informações ausentes.


## 5. Avaliação econômica e operacional

Não foram realizadas medições em ambiente institucional real. Portanto, não é possível afirmar qual cenário apresenta menor custo ou maior produtividade. A comparação econômica deverá considerar os custos diretos, o esforço operacional e os benefícios obtidos em cada alternativa.

### 5.1. Componentes de custo

| Componente | Solução convencional | Solução com LLM | Solução híbrida |
|---|---|---|---|
| Implantação | Configuração de formulários, regras e fluxos | Integração do modelo e configuração dos prompts | Integração dos componentes convencionais e do LLM |
| Operação | Manutenção dos fluxos e sistemas | Consumo de API e infraestrutura | Custos dos componentes utilizados |
| Trabalho humano | Análise de exceções e solicitações complexas | Revisão de classificações e correção de erros | Revisão de exceções e resultados incertos |
| Manutenção | Atualização de regras e formulários | Ajustes de prompts, modelos e controles | Manutenção dos dois componentes |
| Retrabalho | Correção de dados e encaminhamentos incorretos | Correção de interpretações e classificações incorretas | Correção de falhas de integração e classificação |

### 5.2. Indicadores para comparação

A avaliação deverá considerar:

- **Tempo médio de atendimento:** tempo necessário para processar uma solicitação.
- **Tempo de revisão humana:** esforço necessário para conferir ou corrigir o resultado.
- **Taxa de encaminhamento correto:** proporção de solicitações direcionadas adequadamente.
- **Taxa de retrabalho:** proporção de solicitações que precisam ser corrigidas ou processadas novamente.
- **Custo por solicitação:** custo total da operação dividido pelo volume de solicitações processadas.
- **Produtividade:** quantidade de solicitações processadas em determinado período, considerando a qualidade do resultado.

### 5.3. Modelo de cálculo do custo operacional

Para comparar os cenários, poderá ser utilizada a seguinte estrutura:

**Custo total = custos de implantação + custos operacionais + custos de revisão humana + custos de retrabalho.**

O custo por solicitação poderá ser estimado por:

**Custo por solicitação = custo total do período / quantidade de solicitações processadas.**

No cenário com LLM, também deverão ser considerados o consumo de API, a infraestrutura necessária, a integração com sistemas institucionais e o tempo de revisão humana.

### 5.4. Benefícios e limitações esperados

A automação convencional pode reduzir tarefas repetitivas, padronizar registros e acelerar encaminhamentos previsíveis.

O LLM pode contribuir para interpretar mensagens livres e identificar múltiplos assuntos, mas seus resultados podem exigir revisão humana, gerando custos adicionais.

O cenário híbrido pode combinar a previsibilidade das regras com a capacidade de interpretação do LLM. Entretanto, sua viabilidade dependerá do equilíbrio entre os ganhos operacionais, os custos de integração e manutenção e o esforço de supervisão.

### 5.5. Limitações da análise

Como não existem dados operacionais reais disponíveis, os benefícios e custos apresentados representam aspectos que deverão ser investigados, e não resultados comprovados.

Uma avaliação conclusiva exigiria dados de volume de solicitações, tempo de atendimento, custos de infraestrutura, consumo de API, retrabalho e qualidade dos encaminhamentos. Esses dados permitiriam verificar se a utilização de LLM oferece vantagem econômica em relação às alternativas convencionais.

## 6. Maturidade tecnológica, arquitetura de dados e condições para automação

A viabilidade das alternativas analisadas depende também da maturidade tecnológica da instituição, da organização dos dados e do nível de integração entre os sistemas. Portanto, não é possível pressupor que uma solução com LLM possa ser integrada diretamente aos processos institucionais.

| Nível de maturidade | Características | Solução mais adequada |
|---|---|---|
| Baixa | Sistemas isolados, dados descentralizados e processos pouco padronizados. | Priorizar padronização, formulários, regras determinísticas e organização dos dados. O uso de LLM deve permanecer restrito a experimentos isolados, sem integração operacional. |
| Intermediária | Processos documentados, bases organizadas e algumas integrações disponíveis. | Automatizar tarefas previsíveis e avaliar o uso de LLM para interpretar mensagens livres, mantendo validações por regras e supervisão humana. |
| Alta | Sistemas integrados, dados governados, APIs disponíveis e infraestrutura estruturada. | Avaliar automações mais abrangentes, utilizando LLM para interpretação e extração de informações, com controles, monitoramento e limites definidos. |

## 7. Arquitetura conceitual

Uma possível arquitetura para o cenário analisado envolveria:

1. **Entrada:** recebimento das solicitações pelos canais institucionais.
2. **Integração e ingestão:** organização das informações recebidas.
3. **Camada de dados e governança:** controle de acesso, qualidade, finalidade e proteção dos dados.
4. **Processamento:** aplicação de regras determinísticas e, quando justificado, interpretação por LLM.
5. **Validação e supervisão:** conferência dos resultados e encaminhamento de situações complexas para análise humana.
6. **Saída e monitoramento:** registro, encaminhamento e acompanhamento das solicitações.

Essa arquitetura é conceitual e não representa uma descrição da infraestrutura atual da instituição. A escolha da solução dependeria de um diagnóstico técnico prévio.

## 8. Conclusão preliminar

A automação de processos apresenta potencial de melhoria operacional, mas não depende necessariamente de inteligência artificial generativa.

O cenário híbrido merece investigação por permitir que tarefas previsíveis sejam executadas por mecanismos convencionais, reservando o LLM para situações em que a interpretação de mensagens livres possa agregar valor.

Entretanto, os resultados experimentais disponíveis ainda não comprovam superioridade econômica ou operacional do cenário híbrido. Sua adoção deverá depender de avaliação controlada, critérios de qualidade e mecanismos de supervisão humana.