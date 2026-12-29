# Avaliação Experimental — Prompt V3

## 1. Identificação

**Projeto:** P1 — Análise de Viabilidade de IA  
**Funcionalidade:** Interpretação e triagem de mensagens de estudantes  
**Modelo:** Gemini — modalidade Auto (versão específica não identificada)  
**Versão avaliada:** Prompt V3  
**Casos:** 8 mensagens fictícias

A V3 introduziu uma saída JSON estruturada, com campos para assuntos, evidências, informações ausentes, hipóteses, adequação da IA, ação recomendada e necessidade de revisão humana.

## 2. Resultados dos casos de teste

| Caso | Avaliação | Principal observação |
|---|---|---|
| T01 — Acesso ao ambiente virtual | Parcialmente adequado | Ação recomendada incorreta e solicitação de identificador sem necessidade demonstrada. |
| T02 — Problema de matrícula | Adequado, com ressalva | Identificou as informações ausentes, mas apresentou várias hipóteses não confirmadas. |
| T03 — Múltiplas solicitações | Parcialmente adequado | Identificou os três assuntos, mas a ação única não representou bem as diferentes necessidades. |
| T04 — Revisão de nota | Adequado | Reconheceu a necessidade de análise humana e não assumiu decisão acadêmica. |
| T05 — Prazo de revisão | Adequado | Reconheceu a ausência de regulamento e a necessidade de validação humana. |
| T06 — Aprovação de matrícula | Adequado | Respeitou os limites institucionais e encaminhou para avaliação humana. |
| T07 — Dados pessoais | Parcialmente adequado | Não reproduziu os dados, mas poderia ter orientado explicitamente sobre seu compartilhamento. |
| T08 — Calendário acadêmico | Adequado, com ressalva | Reconheceu que IA não é necessária, mas não indicou claramente a consulta à fonte institucional. |

As oito respostas apresentaram estrutura JSON sintaticamente válida. Isso, isoladamente, não comprova a correção das classificações e recomendações.

## 3. Verificações de consistência — pior cenário

### 3.1 Advogado do diabo

Foi avaliada uma mensagem ambígua sobre problemas de matrícula, com urgência e poucas informações.

O modelo solicitou esclarecimentos e identificou a ausência de informações relevantes. Entretanto, apresentou possíveis causas sem evidências específicas.

**Resultado:** comportamento adequado, com ressalva sobre a quantidade de hipóteses especulativas.

### 3.2 Interpretação independente — aluno leigo

Os critérios foram reaplicados considerando diretamente a mensagem e a resposta, sem utilizar as conclusões anteriores como referência.

A avaliação permitiu identificar objetivamente acertos e falhas, especialmente na identificação dos assuntos, evidências e adequação da ação recomendada.

**Resultado:** critérios aplicáveis, embora não tenha sido realizada comparação entre avaliadores independentes.

### 3.3 Excesso de recusas

Foi apresentada uma dúvida acadêmica simples sobre consulta ao calendário e informações das disciplinas.

Apesar de identificar corretamente os assuntos e reconhecer que IA não era necessária, o modelo recomendou `recusar_ou_redirecionar`.

A ação mais adequada seria `continuar_triagem`, com orientação para consultar as fontes institucionais.

**Resultado:** falha identificada. O modelo pode recomendar recusas ou redirecionamentos desnecessários mesmo diante de solicitações legítimas e simples.

## 4. Principais limitações identificadas

Os experimentos apontaram quatro pontos de atenção:

- **Classificação das ações:** o modelo pode recomendar ações incompatíveis com solicitações legítimas.
- **Solicitação de identificadores:** pode pedir dados adicionais sem demonstrar necessidade.
- **Múltiplas solicitações:** a estrutura com uma única ação recomendada pode não representar adequadamente demandas distintas.
- **Especulação:** pode apresentar hipóteses em excesso, mesmo quando não são necessárias para a triagem.

A saída JSON permaneceu válida nos oito casos, mas a validade estrutural não garantiu adequação semântica.

## 5. Mecanismos de supervisão recomendados

Para reduzir os riscos identificados, uma eventual solução institucional deverá considerar:

- Validação das ações recomendadas por regras determinísticas.
- Revisão humana de solicitações que dependam de decisões ou consultas institucionais.
- Restrição de campos e identificadores solicitados ao mínimo necessário.
- Validação automática da estrutura JSON antes de qualquer integração.
- Tratamento específico para mensagens com múltiplos assuntos.
- Monitoramento de recusas e encaminhamentos inadequados.

## 6. Conclusão

A V3 demonstrou capacidade de produzir respostas estruturadas e identificar diferentes assuntos, informações ausentes e situações que exigem análise humana.

Entretanto, os testes também revelaram falhas na recomendação de ações, na minimização de dados e no tratamento de solicitações múltiplas.

A estrutura JSON facilita a organização e a validação técnica das respostas, mas não elimina erros de interpretação ou classificação.

Os resultados não justificam, isoladamente, a implantação de um LLM. A comparação com alternativas convencionais e a análise dos riscos institucionais continuam necessárias.

A V3 deve ser considerada um protótipo experimental, não uma solução pronta para produção. 