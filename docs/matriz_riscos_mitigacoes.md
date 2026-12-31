# Matriz de Riscos e Medidas de Mitigação - Nível Avançado

## 1. Objetivo

Identificar os principais riscos associados à possível utilização de LLM na triagem de solicitações de estudantes e estabelecer controles concretos para reduzir seus impactos.

## 2. Matriz de riscos

| Risco | Situação de risco | Impacto potencial | Medida concreta de mitigação |
|---|---|---|---|
| Exposição de dados pessoais | Mensagens podem conter CPF, matrícula, telefone e outros identificadores. | Tratamento excessivo ou exposição indevida de informações. | Implementar detecção e remoção de identificadores desnecessários antes do envio ao LLM. |
| Envio a provedor externo | Mensagens podem ser processadas por serviços de IA de terceiros. | Acesso ou retenção de informações fora do ambiente institucional. | Avaliar contratos, configurações de retenção, finalidade do tratamento e condições de segurança do fornecedor antes da contratação. |
| Classificação incorreta | O modelo pode identificar assuntos ou encaminhamentos inadequados. | Atrasos, retrabalho e prejuízo ao estudante. | Validar categorias e ações permitidas por regras determinísticas e encaminhar casos incertos para revisão humana. |
| Informações inventadas | O modelo pode apresentar prazos, procedimentos ou orientações sem fonte institucional. | Orientação incorreta e perda de prazos. | Restringir respostas a fontes institucionais verificadas e impedir a apresentação de informações não confirmadas. |
| Viés no tratamento | Mensagens com linguagem, escrita ou contexto diferentes podem receber classificações inconsistentes. | Tratamento desigual entre estudantes. | Avaliar erros por categoria e características relevantes das mensagens, utilizando dados de teste representativos e sem discriminação. |
| Automação de decisões | O modelo pode sugerir ou executar ações que dependem de autoridade institucional. | Decisões acadêmicas ou financeiras indevidas. | Proibir que o LLM aprove matrículas, altere notas, conceda benefícios ou determine decisões institucionais. |
| Ausência de supervisão humana | Encaminhamentos podem ser executados sem validação adequada. | Erros podem chegar ao estudante sem correção. | Exigir revisão humana em casos ambíguos, incompletos, sensíveis ou de maior impacto. |
| Falhas de rastreabilidade | Alterações de prompts, modelos e configurações podem não ser registradas. | Dificuldade para investigar erros e reproduzir resultados. | Registrar versões dos prompts, modelo utilizado, configurações e resultados das avaliações, evitando armazenar dados pessoais desnecessários. | 
| Tratamento sem finalidade ou necessidade definida | Dados pessoais podem ser enviados ao LLM sem relação direta com a finalidade de triagem. | Tratamento excessivo e incompatível com os princípios da LGPD. | Documentar a finalidade de cada tratamento, definir os dados estritamente necessários e impedir o envio de campos sem justificativa. |
| Base legal inadequada | A instituição pode utilizar dados pessoais sem identificar e avaliar a hipótese legal aplicável. | Tratamento irregular de dados pessoais. | Realizar avaliação jurídica prévia da base legal aplicável, considerando a finalidade e as características de cada tratamento. |
| Armazenamento e retenção indevidos | Mensagens e respostas podem permanecer armazenadas por período superior ao necessário. | Exposição prolongada e utilização indevida das informações. | Definir prazos de retenção, regras de descarte e verificar as políticas de armazenamento do provedor de IA. |
| Acesso não autorizado | Pessoas sem autorização podem acessar mensagens, resultados ou registros da triagem. | Vazamento, alteração ou uso indevido de informações. | Aplicar controle de acesso por função, autenticação adequada, registros de acesso e revisão periódica das permissões. |
| Incidente de segurança | Informações pessoais podem ser expostas durante transmissão, processamento ou armazenamento. | Violação de confidencialidade e possíveis danos aos titulares. | Utilizar comunicação criptografada, proteger credenciais, restringir permissões e estabelecer procedimento de resposta a incidentes. | 
| Dificuldade de explicabilidade | A classificação ou recomendação gerada pelo LLM pode não apresentar justificativa clara ou verificável. | Dificuldade de auditoria, contestação e identificação da origem de decisões incorretas. | Registrar a classificação, a justificativa apresentada pelo modelo, a versão do prompt e do modelo utilizados. Exigir validação humana em situações complexas e permitir contestação do encaminhamento. |
| Responsabilidade por erros | Uma classificação ou recomendação incorreta pode ser utilizada no fluxo institucional sem identificação clara dos responsáveis pela validação. | Encaminhamentos inadequados, prejuízos aos estudantes e dificuldade de responsabilização. | Definir formalmente os responsáveis pela operação, validação e supervisão. Não permitir que o LLM tome decisões acadêmicas ou financeiras e manter registro das intervenções humanas. |

## 3. Controles operacionais adicionais

- Definir prazo de retenção para mensagens e registros.
- Limitar acessos conforme a função dos profissionais.
- Disponibilizar canal para contestação de classificações e encaminhamentos.
- Monitorar erros e encaminhamentos inadequados por categoria.
- Estabelecer critérios de interrupção da automação quando os limites de qualidade ou segurança forem ultrapassados.

## 4. Conclusão

A utilização de LLM na triagem de solicitações exige controles técnicos, administrativos e humanos.

A minimização de dados, a validação por regras, a rastreabilidade e a supervisão humana são condições importantes para reduzir os riscos identificados.

A existência desses controles não elimina todos os riscos nem comprova, isoladamente, a viabilidade da solução. A implantação dependerá da avaliação dos benefícios, custos e condições institucionais.