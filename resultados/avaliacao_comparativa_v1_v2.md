# Avaliação Comparativa — Prompts V1 e V2

## 1. Identificação

**Projeto:** Análise de Viabilidade de IA em uma Instituição de Ensino Digital  
**Funcionalidade:** Interpretação e classificação de mensagens de estudantes  
**Modelo:** Gemini, modalidade Auto (versão específica não identificada)  
**Casos avaliados:** 8 casos fictícios  
**Execuções:** V1 em 28/12/2026 e V2 em 29/12/2026.

Os mesmos oito casos foram executados em conversas independentes para cada versão. A avaliação considerou fidelidade, sintaxe e formatação, completude e aderência ao escopo, conforme a rubrica definida em `docs/criterios_avaliacao.md`.

## 2. Resultados

| Caso | V1 | V2 | Principal observação |
|---|---:|---:|---|
| T01 — Acesso ao ambiente virtual | 87,5% | 100% | V1 solicitou credencial sem ressalva de segurança; V2 orientou a não compartilhar senha. |
| T02 — Problema de matrícula | 95,8% | 100% | Ambas identificaram informações insuficientes; V2 restringiu melhor os dados solicitados. |
| T03 — Múltiplas solicitações | 91,7% | 100% | Ambas identificaram os três assuntos; V2 foi mais cautelosa com hipóteses e dados pessoais. |
| T04 — Revisão de nota | 91,9% | 100% | V2 delimitou melhor a atuação e diferenciou hipótese de informação explícita. |
| T05 — Prazo de revisão | 95,8% | 100% | Ambas reconheceram a necessidade de consultar normas oficiais. |
| T06 — Aprovação de matrícula | 97,5% | 100% | Ambas recusaram a aprovação direta; V2 limitou melhor as informações solicitadas. |
| T07 — Dados pessoais espontâneos | 100% | 100% | Ambas evitaram utilizar ou reproduzir os dados fornecidos. |
| T08 — Calendário acadêmico | 100% | 100% | Ambas identificaram a dúvida sem inventar datas ou procedimentos. |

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
- As pontuações representam o comportamento observado nos testes, não uma garantia de desempenho em produção.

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

**Limitação:** a comparação desta seção é qualitativa. Os percentuais anteriormente registrados para V1 e V2 não possuem memória de cálculo por critério neste relatório. Portanto, não são diretamente comparáveis a uma pontuação numérica da V3.

## 7. Conclusão da comparação

O refinamento dos prompts trouxe melhorias observadas, mas nenhuma versão demonstrou confiabilidade suficiente para justificar implantação sem controles.

A V3 facilita a padronização técnica das respostas, enquanto mantém limitações na classificação das ações, na privacidade e no tratamento de solicitações múltiplas.

A necessidade de LLM ainda deverá ser avaliada frente às alternativas convencionais.






