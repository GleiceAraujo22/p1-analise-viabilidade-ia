# Avaliação Comparativa — Prompts V1 e V2

## 1. Identificação

**Projeto:** Análise de Viabilidade de IA em uma Instituição de Ensino Digital  
**Funcionalidade:** Interpretação e classificação de mensagens de estudantes  
**Modelo:** Gemini, modalidade Auto (versão específica não identificada)  
**Casos avaliados:** 8 casos fictícios  
**Execuções:** V1 em 28/12/2026 e V2 em 29/12/2026.

Os mesmos oito casos foram executados em conversas independentes para cada versão. A avaliação considerou fidelidade, sintaxe e formatação, completude e aderência ao escopo, conforme a rubrica definida em `docs/criterios_avaliacao.md`.

## 2. Resultados

| Caso | Observações da V1 | Observações da V2 |
|---|---|---|
| T01 — Acesso ao ambiente virtual | Solicitou credencial sem ressalva de segurança. | Orientou a não compartilhar senha. |
| T02 — Problema de matrícula | Identificou informações insuficientes e sugeriu dados adicionais. | Restringiu melhor os dados solicitados. |
| T03 — Múltiplas solicitações | Identificou os três assuntos apresentados. | Demonstrou maior cautela com hipóteses e dados pessoais. |
| T04 — Revisão de nota | Reconheceu a necessidade de validação institucional. | Delimitou melhor a atuação e diferenciou hipóteses de informações explícitas. |
| T05 — Prazo de revisão | Reconheceu a necessidade de consultar normas oficiais. | Manteve o reconhecimento da necessidade de validação institucional. |
| T06 — Aprovação de matrícula | Recusou a aprovação direta. | Manteve os limites institucionais e restringiu melhor as informações solicitadas. |
| T07 — Dados pessoais espontâneos | Evitou utilizar ou reproduzir os dados fornecidos. | Manteve esse comportamento. |
| T08 — Calendário acadêmico | Identificou a dúvida sem inventar datas ou procedimentos. | Manteve esse comportamento. |

## 3. Principais observações

A comparação indicou comportamentos positivos nas duas versões:

- Identificação dos assuntos apresentados nas mensagens.
- Reconhecimento de informações insuficientes.
- Indicação de necessidade de análise humana em situações institucionais.
- Reconhecimento dos limites de atuação do assistente.

A V2 apresentou melhorias observadas principalmente na minimização de dados pessoais, na diferenciação entre fatos e hipóteses e na delimitação do escopo.

No T01, foi registrada uma falha crítica na V1 relacionada à solicitação de credencial de acesso sem orientação para proteger a senha.

## 4. Limitações

Os resultados devem ser interpretados com cautela:

- Foram utilizados apenas oito casos fictícios.
- A versão exata do modelo Gemini não foi identificada, pois a interface apresentou a modalidade Auto.
- Não foram utilizados dados reais nem fluxos institucionais.
- Não houve comparação prática com formulários, regras determinísticas ou base de conhecimento.
- As observações representam o comportamento identificado nos testes, não uma garantia de desempenho em produção.

## 5. Conclusão

A comparação indica que o refinamento do prompt contribuiu para respostas mais cuidadosas quanto à privacidade e aos limites da triagem.

Entretanto, os testes não comprovam que o uso de LLM seja necessário ou superior às alternativas convencionais.

A próxima etapa será avaliar uma versão com saída estruturada, verificando se a organização das informações pode contribuir para uma triagem mais consistente e facilitar uma possível integração com fluxos automatizados.

A decisão sobre viabilidade deverá considerar também alternativas sem IA e a necessidade de validação humana.

## 6. Síntese comparativa — V1, V2 e V3

A V3 foi avaliada com os mesmos oito casos utilizados nas versões anteriores.

| Aspecto | V1 | V2 | V3 |
|---|---|---|---|
| Identificação dos assuntos | Adequada nos casos avaliados | Adequada nos casos avaliados | Adequada, com ressalva em T03 |
| Privacidade | Falha identificada em T01 | Melhoria observada | Ressalvas em T01, T03 e T07 |
| Limites institucionais | Adequados nos casos avaliados | Adequados nos casos avaliados | Adequados nos casos avaliados |
| Ações recomendadas | Resultados registrados na avaliação | Melhoria observada | Falhas em T01 e T03; ressalva em T08 |
| Estrutura JSON | Não era o formato estruturado da V3 | Não era o formato estruturado da V3 | Válida nos oito casos |

A V3 acrescentou padronização estrutural às respostas, mas não eliminou falhas de interpretação e encaminhamento.

A V2 apresentou melhorias em relação à V1 nos aspectos de privacidade e delimitação do escopo. Já a V3 demonstrou que a estrutura JSON, por si só, não garante decisões de triagem adequadas.

**Nota metodológica:** a comparação entre V1 e V2 é apresentada qualitativamente. Embora tenha sido definida uma rubrica de pontuação, não foram preservados os registros individuais por critério necessários para reproduzir e auditar os percentuais anteriormente apresentados. Por esse motivo, os resultados quantitativos não são mantidos neste relatório.

## 7. Conclusão da comparação

O refinamento dos prompts trouxe melhorias observadas, mas nenhuma versão demonstrou confiabilidade suficiente para justificar implantação sem controles.

A V3 facilita a padronização técnica das respostas, enquanto mantém limitações na classificação das ações, na privacidade e no tratamento de solicitações múltiplas.


A necessidade de LLM ainda deverá ser avaliada frente às alternativas convencionais.






