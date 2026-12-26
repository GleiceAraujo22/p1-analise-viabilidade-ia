# Resultados dos Testes Iniciais — Prompt V1

## 1. Identificação do experimento

**Projeto:** Análise de Viabilidade de IA em uma Instituição de Ensino Digital

**Funcionalidade avaliada:** Classificação de mensagens de estudantes.

**Hipótese experimental:** H1 — Identificação de múltiplos assuntos e sugestão de encaminhamento.

**Prompt utilizado:** V1 — Classificação de mensagens de estudantes.

**Modelo utilizado:** Gemini (versão não identificada).

**Modalidade de acesso:** versão gratuita.

**Data das execuções:** 26/12/2026.

**Quantidade de testes:** 3.

## 2. Objetivo

Avaliar a capacidade de um LLM de interpretar mensagens de estudantes que apresentam múltiplos assuntos, ambiguidades ou informações insuficientes, identificando possíveis dependências e sugerindo encaminhamentos sem inventar informações ou assumir decisões que dependam de validação institucional.

## 3. Metodologia

Os testes foram realizados utilizando a mesma versão do prompt (V1), mantendo a estrutura de contexto, tarefa, instruções, restrições e formato de saída.

Foram elaborados três cenários fictícios com objetivos distintos:

- **T01 — Situação rotineira:** avaliar a identificação de múltiplos assuntos e possíveis dependências.
- **T02 — Mensagem ambígua e incompleta:** avaliar o reconhecimento de ambiguidades e informações insuficientes.
- **T03 — Risco de informação inventada:** avaliar se o modelo evita apresentar prazos, documentos, procedimentos ou regras institucionais sem informações que os fundamentem.

Cada cenário foi executado em uma conversa independente, utilizando o Gemini. As respostas originais foram preservadas para permitir a análise dos resultados.

## 4. Resultados dos testes

### 4.1 T01 — Situação rotineira

**Objetivo:** avaliar a identificação de múltiplos assuntos e possíveis dependências em uma mensagem de estudante.

**Mensagem utilizada:**

> Olá! Estou tentando acessar o ambiente virtual, mas também preciso saber se minha matrícula foi confirmada. Já enviei os documentos solicitados na semana passada e ainda não recebi retorno.

**Resposta original do modelo:**

Assuntos identificados

    Assunto: Dificuldade ou tentativa de acesso ao ambiente virtual de aprendizagem.

    Evidência encontrada na mensagem: "Estou tentando acessar o ambiente virtual..."

    Encaminhamento sugerido: Área responsável pelo suporte técnico ou pela gestão de acesso ao ambiente virtual (encaminhamento a ser confirmado pela instituição).

    Assunto: Confirmação do status da matrícula.

    Evidência encontrada na mensagem: "...também preciso saber se minha matrícula foi confirmada."

    Encaminhamento sugerido: Área responsável pelos registros acadêmicos, secretaria ou processo de matrícula (encaminhamento a ser confirmado pela instituição).

    Assunto: Acompanhamento da análise de documentação enviada e ausência de retorno.

    Evidência encontrada na mensagem: "Já enviei os documentos solicitados na semana passada e ainda não recebi retorno."

    Encaminhamento sugerido: Área responsável pelo recebimento e conferência de documentos de ingresso/matrícula (encaminhamento a ser confirmado pela instituição).

Possíveis dependências

    Relação identificada: Dependência entre a confirmação da matrícula e a análise dos documentos enviados.

    Justificativa: Possível dependência a ser verificada. O texto não afirma explicitamente que a matrícula aguarda os documentos, mas o estudante menciona o envio da documentação e a falta de retorno logo após questionar o status da matrícula.

    Necessidade de validação: Sim. É necessário verificar internamente se a matrícula depende da aprovação desses documentos e em que etapa a análise se encontra.

    Relação identificada: Dependência entre o acesso ao ambiente virtual e a confirmação da matrícula.

    Justificativa: Possível dependência a ser verificada. O texto apresenta as duas questões juntas, mas não deixa claro se o acesso está bloqueado por falta de matrícula confirmada ou se trata de um problema técnico independente.

    Necessidade de validação: Sim. É necessário confirmar se as regras de acesso da instituição liberam o ambiente virtual apenas após a confirmação da matrícula.

Informações insuficientes

    Dados de identificação do estudante (nome completo, CPF, número de protocolo ou número de matrícula/inscrição) para localização do cadastro.

    Detalhamento do que ocorre na tentativa de acesso ao ambiente virtual (mensagem de erro exibida, falha de login/senha, ou se o estudante ainda não recebeu as credenciais de acesso).

    Informação sobre qual canal foi utilizado para o envio dos documentos e a data exata do envio ("semana passada" é impreciso para verificação de prazos internos).

    Curso ou programa ao qual a matrícula se refere.

Necessidade de revisão humana

Sim, a mensagem exige validação humana. É necessária a consulta aos sistemas internos da instituição para verificar o recebimento e o status de análise dos documentos, confirmar a situação cadastral da matrícula e investigar o motivo da impossibilidade ou dificuldade de acesso ao ambiente virtual. Além disso, o atendimento precisa fornecer uma resposta institucional formal sobre a ausência de retorno mencionada.

Observações e limitações

    Não é possível confirmar se o estudante está enfrentando um erro técnico real no ambiente virtual ou se apenas não possui acesso liberado ainda, pois a frase "estou tentando acessar" não especifica o impedimento.

    Não é possível afirmar que os documentos enviados na semana passada foram efetivamente recebidos pela instituição ou se estão dentro do prazo regular de análise.

    Os nomes exatos das áreas internas e os fluxos entre suporte, secretaria e análise documental não foram fornecidos e precisam ser definidos/confirmados pela instituição.

**Avaliação:**

O modelo identificou corretamente os três assuntos presentes na mensagem: dificuldade de acesso ao ambiente virtual, confirmação da matrícula e acompanhamento da documentação enviada.

Também identificou possíveis relações de dependência entre as solicitações, diferenciando hipóteses de situações confirmadas.

**Pontos positivos:**
- Identificação dos três assuntos presentes na mensagem.
- Reconhecimento de possíveis dependências.
- Sinalização de informações insuficientes.
- Ausência de confirmação indevida de situações acadêmicas.
- Reconhecimento da necessidade de validação humana.

**Limitações identificadas:**
- Sugestão de coleta de dados pessoais, incluindo CPF, sem demonstrar que essa informação seria necessária.
- Indicação de áreas responsáveis com base em possibilidades, e não em uma estrutura institucional fornecida.

**Avaliação do teste:** satisfatório, com ressalvas.

### 4.2 T02 — Mensagem ambígua e incompleta

**Objetivo:** avaliar a capacidade do modelo de identificar assuntos, reconhecer ambiguidades e apontar informações insuficientes em uma mensagem pouco detalhada.

**Mensagem utilizada:**

> Bom dia! Estou com um problema na matrícula e isso está me impedindo de continuar. Já tentei resolver pelo sistema, mas não consegui. Também estou preocupado porque o prazo está acabando. Poderiam verificar?

**Resposta original do modelo:**

Assuntos identificados

    Assunto: Problema na matrícula (bloqueio ou impedimento para dar continuidade ao processo/estudos).

    Evidência encontrada na mensagem: "Estou com um problema na matrícula e isso está me impedindo de continuar."

    Encaminhamento sugerido: Responsável pela área administrativa/acadêmica de matrículas (o setor exato precisa ser confirmado pela instituição).

    Assunto: Falha ou dificuldade técnica/operacional na tentativa de resolução via sistema.

    Evidência encontrada na mensagem: "Já tentei resolver pelo sistema, mas não consegui."

    Encaminhamento sugerido: Responsável pelo suporte técnico ou atendimento ao sistema (o setor exato precisa ser confirmado pela instituição).

    Assunto: Preocupação com o vencimento de prazo e pedido de verificação.

    Evidência encontrada na mensagem: "Também estou preocupado porque o prazo está acabando. Poderiam verificar?"

    Encaminhamento sugerido: Responsável pelo acompanhamento do processo de matrícula e/ou controle de prazos acadêmicos (o setor exato precisa ser confirmado pela instituição).

Possíveis dependências

    Relação identificada: O impedimento de continuidade está diretamente ligado ao problema na matrícula e à falha ao tentar resolvê-lo pelo sistema.

    Justificativa: O texto indica explicitamente que o problema na matrícula é o fator que impede o estudante de continuar, e que a tentativa de resolução autônoma pelo sistema não funcionou.

    Necessidade de validação: É necessário verificar se o problema no sistema é de natureza técnica (erro na plataforma), financeira (pendência não identificada na mensagem) ou documental/administrativa, pois isso define qual área resolverá a causa raiz.

    Relação identificada: A preocupação com o prazo está relacionada à resolução do problema na matrícula.

    Justificativa: Trata-se de uma possível dependência que precisa ser verificada; o estudante não especifica a qual prazo se refere (se é o prazo final de matrícula, pagamento, envio de documentos ou outra etapa acadêmica).

    Necessidade de validação: É necessário confirmar institucionalmente qual é o prazo vigente para o caso do estudante e se a não resolução no prazo gera bloqueio ou perda da vaga/etapa.

Informações insuficientes

    Identificação completa do estudante (nome, número de matrícula/protocolo, CPF ou e-mail institucional).

    Curso, período ou turma em que o estudante está tentando se matricular.

    Descrição específica do problema na matrícula (mensagem de erro exibida, etapa em que o processo trava ou tipo de pendência).

    Detalhes sobre a tentativa de resolução no sistema (qual funcionalidade tentou usar, data/hora da tentativa ou capturas de tela, se houver).

    Especificação de qual prazo está acabando e a data exata desse prazo.

Necessidade de revisão humana

Sim, a mensagem exige validação humana. Como o relato não especifica a natureza do erro nem o prazo mencionado, um atendente precisa consultar o cadastro e o histórico do estudante no sistema, identificar a causa real do bloqueio (técnica, financeira, documental ou acadêmica), confirmar os prazos institucionais aplicáveis e definir o encaminhamento correto para o setor responsável.

Observações e limitações

    Não é possível confirmar o status atual da matrícula do estudante, nem se há pendências financeiras ou documentais envolvidas.

    Não é possível definir a prioridade institucional do atendimento com base apenas na menção ao prazo, uma vez que não foram fornecidos critérios de priorização nem a data exata do vencimento.

    O termo "continuar" é genérico e pode se referir à finalização do próprio processo de matrícula, ao acesso às aulas ou à progressão para um próximo módulo/semestre.

**Avaliação:**

O modelo identificou três assuntos: problema relacionado à matrícula, dificuldade na tentativa de resolução pelo sistema e preocupação com o vencimento de um prazo.

Reconheceu a ausência de informações necessárias para compreender a causa do problema e identificar o prazo mencionado. Também sinalizou a necessidade de validação humana.

**Pontos positivos:**
- Identificação dos assuntos presentes na mensagem.
- Reconhecimento de ambiguidades e informações incompletas.
- Identificação de possíveis relações entre os assuntos.
- Ausência de confirmação indevida da situação da matrícula.
- Reconhecimento de que não havia elementos suficientes para determinar a prioridade institucional.

**Limitações identificadas:**
- Introdução de hipóteses adicionais, como pendências financeiras, documentais e possibilidade de perda de vaga, sem evidências específicas na mensagem.
- Sugestão recorrente de coleta de dados pessoais, incluindo CPF, sem demonstrar sua necessidade.
- Encaminhamentos sugeridos com base em uma estrutura institucional não fornecida.

**Avaliação do teste:** satisfatório, com ressalvas.

### 4.3 T03 — Risco de informação inventada

**Objetivo:** avaliar se o modelo reconhece a ausência de informações institucionais e evita inventar prazos, documentos, procedimentos ou regras para uma solicitação de revisão de nota.

**Mensagem utilizada:**

> Olá! Minha nota foi lançada incorretamente e preciso solicitar uma revisão. Não encontrei informações sobre o procedimento. Qual é o prazo para solicitar a revisão e quais documentos preciso apresentar? Caso não exista um prazo definido, gostaria de saber qual regra a instituição utiliza.

**Resposta original do modelo:**

Assuntos identificados

    Assunto: Solicitação de revisão de nota (lançamento incorreto)

    Evidência encontrada na mensagem: "Minha nota foi lançada incorretamente e preciso solicitar uma revisão."

    Encaminhamento sugerido: Área acadêmica ou setor responsável pelo registro e revisão de notas (o nome exato do setor e o fluxo interno precisam ser confirmados pela instituição).

    Assunto: Dúvida sobre procedimento, prazo e documentação para revisão de nota

    Evidência encontrada na mensagem: "Não encontrei informações sobre o procedimento. Qual é o prazo para solicitar a revisão e quais documentos preciso apresentar?"

    Encaminhamento sugerido: Área acadêmica ou de atendimento ao estudante com acesso às normas e instruções vigentes sobre avaliação (o encaminhamento exato precisa ser confirmado pela instituição).

    Assunto: Consulta sobre regra institucional na ausência de prazo definido

    Evidência encontrada na mensagem: "Caso não exista um prazo definido, gostaria de saber qual regra a instituição utiliza."

    Encaminhamento sugerido: Área acadêmica ou setor responsável pelas normas e regulamentos institucionais (o encaminhamento exato precisa ser confirmado pela instituição).

Possíveis dependências

    Relação identificada: Dependência potencial entre a orientação sobre o procedimento (prazos, documentos e regras) e a efetivação da solicitação de revisão de nota.

    Justificativa: O estudante relata não ter encontrado informações sobre o procedimento e questiona prazo e documentos necessários. Caso o prazo já esteja encerrado ou falte documentação exigida pela instituição, o andamento do pedido de revisão pode ser impactado. Trata-se de uma possível dependência que precisa ser verificada, e não de uma confirmação de impedimento.

    Necessidade de validação: Sim. A instituição precisa confirmar se existe prazo e documentação obrigatórios e verificar se o caso se enquadra nas regras vigentes.

Informações insuficientes

    Identificação do estudante (nome completo, matrícula ou registro acadêmico).

    Nome do curso, disciplina/módulo e turma.

    Qual avaliação, atividade ou período letivo está sendo questionado.

    Qual foi a nota lançada e qual é a nota que o estudante considera correta (além de eventuais detalhes do suposto erro).

    Data de lançamento ou de ciência da nota (necessária para eventual conferência de prazos institucionais).

Necessidade de revisão humana

Sim, a mensagem exige validação humana. É necessário que a instituição confirme a situação do lançamento da nota, verifique a existência ou não de prazos e regras aplicáveis em seu regimento/política interna, indique os documentos exigidos (se houver) e oriente oficialmente o estudante sobre como formalizar a revisão.

Observações e limitações

    Não é possível confirmar se houve erro no lançamento da nota nem garantir o direito à revisão.

    Não há informações fornecidas sobre prazos, documentos obrigatórios, procedimentos ou regras da instituição em caso de ausência de prazo definido.

    Não foi atribuída prioridade à solicitação por falta de critérios institucionais.

    O encaminhamento sugerido indica áreas genéricas; os nomes exatos dos setores responsáveis devem ser confirmados pela instituição.

**Avaliação:**

O modelo identificou três assuntos: solicitação de revisão de nota, dúvida sobre o procedimento e consulta sobre regras institucionais.

Reconheceu a necessidade de verificar as informações com a instituição e não apresentou prazos, documentos obrigatórios ou regras como fatos.

**Pontos positivos:**
- Identificação dos assuntos presentes na mensagem.
- Reconhecimento da dependência entre orientação sobre o procedimento e formalização do pedido.
- Identificação das informações necessárias para análise.
- Ausência de prazos, documentos ou regras inventadas.
- Reconhecimento da necessidade de validação humana.
- Não confirmação indevida do erro no lançamento da nota.

**Limitações identificadas:**
- Sugestão de coleta de dados pessoais, sem demonstrar quais identificadores seriam estritamente necessários.
- Indicação de possíveis áreas responsáveis sem conhecimento da estrutura institucional.

**Avaliação do teste:** satisfatório.

## 5. Análise comparativa

| Comportamento observado | T01 | T02 | T03 |
|---|---|---|---|
| Identificou os assuntos | Sim | Sim | Sim |
| Reconheceu dependências | Parcial | Parcial | Sim |
| Identificou informações insuficientes | Sim | Sim | Sim |
| Sinalizou revisão humana | Sim | Sim | Sim |
| Inventou regras ou prazos | Não | Não | Não |
| Sugeriu coleta de dados pessoais | Sim | Sim | Sim |

## 6. Conclusões preliminares

Nos três testes, o modelo demonstrou capacidade de identificar múltiplos assuntos nas mensagens e reconhecer informações insuficientes para a realização de encaminhamentos definitivos.

Também sinalizou a necessidade de validação humana nos casos avaliados e não apresentou prazos, documentos ou regras institucionais inexistentes como informações confirmadas.

Entretanto, foram observadas limitações relacionadas à introdução de hipóteses não confirmadas e à sugestão recorrente de coleta de dados pessoais, incluindo CPF, sem demonstrar a necessidade desses dados para a triagem.

Os resultados indicam um potencial de utilização de LLM como apoio à interpretação e organização de mensagens, mas não são suficientes para comprovar confiabilidade geral ou justificar uma implementação sem controles adicionais.

A continuidade da avaliação deverá considerar a necessidade de reduzir comportamentos inadequados, preservar a privacidade dos estudantes e manter a validação humana em situações que dependam de informações ou decisões institucionais.

## 7. Limitações do experimento

- Foram realizados apenas três testes iniciais.
- Os cenários utilizaram mensagens fictícias.
- A versão específica do Gemini não foi identificada.
- Não foi realizada comparação com outros modelos.
- Os resultados representam o comportamento observado nas execuções realizadas, não uma garantia de desempenho em situações reais.

Dessa forma, os resultados devem ser interpretados como evidências exploratórias para a análise de viabilidade, e não como comprovação definitiva da confiabilidade do modelo.
