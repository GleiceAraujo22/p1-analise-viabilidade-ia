# P1 - Análise de Viabilidade de IA

![Status](https://img.shields.io/badge/Status-Em%20desenvolvimento-orange)
![IA](https://img.shields.io/badge/Intelig%C3%AAncia%20Artificial-LLM-purple)
![Análise](https://img.shields.io/badge/Projeto-An%C3%A1lise%20de%20Viabilidade-blue)
![GitHub](https://img.shields.io/badge/GitHub-Versionamento-black?logo=github)

## Sobre o projeto

Projeto desenvolvido como parte do **Programa de Capacitação em Desenvolvimento de Agentes de IA**, utilizando a metodologia PBL (Problem-Based Learning).

**O P1 tem como propósito analisar a viabilidade do uso de Inteligência Artificial, especialmente Modelos de Linguagem de Grande Escala (LLMs), em processos de atendimento de uma instituição de ensino digital.**

A proposta parte de um cenário organizacional no qual a instituição recebe milhares de mensagens de estudantes relacionadas a questões administrativas e acadêmicas, considerando a possibilidade de utilizar IA para apoiar atividades de atendimento, classificação, encaminhamento e elaboração de respostas.

## Objetivo

Avaliar criticamente quais atividades podem se beneficiar da utilização de inteligência artificial, considerando seus benefícios, limitações, riscos e alternativas convencionais.

O projeto busca produzir uma recomendação técnica fundamentada, identificando quando utilizar IA, quando exigir supervisão humana, quando adotar soluções não baseadas em IA e quando não implementar determinadas funcionalidades nas condições atuais.

## Contexto do problema

A instituição de ensino digital recebe solicitações relacionadas a diferentes assuntos, entre eles:

- Matrícula e documentação;
- Pagamentos e questões financeiras;
- Calendário acadêmico;
- Notas e avaliações;
- Acesso ao ambiente virtual;
- Outras solicitações administrativas.

A proposta institucional considera diferentes possibilidades de automação, desde a classificação de mensagens até o apoio a decisões acadêmicas e financeiras.

Entretanto, essas atividades apresentam diferentes níveis de complexidade e impacto. Por isso, cada funcionalidade deverá ser analisada individualmente, considerando sua finalidade, entradas, resultados esperados, riscos e possíveis alternativas.

## Metodologia

O projeto está sendo desenvolvido em três níveis sucessivos:

### Nível Básico — Concluído

Compreensão e decomposição do problema, análise inicial de funcionalidades e elaboração de um primeiro prompt protótipo, com execução de exemplos fictícios.

### Nível Intermediário — Em validação final

Experimentação e aprimoramento de prompts, definição de critérios de avaliação, construção de casos de teste e comparação dos resultados obtidos.

### Nível Avançado — Pendente

Consolidação da análise de riscos éticos, legais e operacionais, definição de medidas de mitigação e elaboração da recomendação técnica final, incluindo a avaliação da viabilidade de um piloto de baixo risco.

## Escopo e cuidados

O projeto tem caráter analítico e experimental. Não prevê o desenvolvimento de um sistema de atendimento em produção ou a integração com sistemas acadêmicos.

Os experimentos utilizarão exclusivamente dados fictícios ou adequadamente anonimizados, sem o envio de mensagens reais de estudantes.

Também serão consideradas alternativas convencionais, como regras fixas, formulários estruturados, menus de atendimento, perguntas frequentes e encaminhamento manual.

## Estrutura do repositório

A organização dos arquivos acompanhará a evolução das atividades e dos entregáveis do projeto.

```text

p1-analise-viabilidade-ia/
│
├── docs/
│   ├── analise_funcionalidades.md
│   ├── escopo_experimental_intermediario.md
│   └── criterios_avaliacao.md
│
├── prompts/
│   ├── prompt_v1_classificacao.md
│   ├── prompt_v2_classificacao.md
│   └── prompt_v3_classificacao.md
│
├── testes/
│   └── casos_teste_intermediario.md
│
├── resultados/
│   ├── testes_iniciais.md
│   ├── avaliacao_comparativa_v1_v2.md
│   ├── avaliacao_v3.md
│   └── avaliacao_alternativas_convencionais.md
│
└── README.md
```

*Estrutura prevista, sujeita a ajustes conforme a evolução das atividades.*

## Ferramentas utilizadas

- Git e GitHub — versionamento e documentação do projeto;
- Markdown — elaboração dos documentos técnicos;
- Gemini (execução dos prompts e testes). 

### Reprodução dos experimentos

Para reproduzir os testes:

1. Acesse os arquivos dos prompts V1, V2 e V3 na pasta `prompts/`.
2. Utilize o Gemini para executar cada versão.
3. Insira as mensagens disponíveis em `testes/casos_teste_intermediario.md`, mantendo o conteúdo original.
4. Registre as respostas geradas.
5. Compare os resultados utilizando os critérios definidos em `docs/criterios_avaliacao.md`.
6. Consulte os relatórios da pasta `resultados/` para verificar as avaliações realizadas.

**Observação:** os experimentos foram realizados no Gemini, na modalidade Auto. A versão específica do modelo não foi identificada.

## Evolução do projeto

- [x] Nível Básico
- [ ] Nível Intermediário
- [ ] Nível Avançado

## Entregáveis

O principal artefato do projeto será o **[Memorando Técnico](MEMORANDO_TECNICO.md)**, reunindo as análises, experimentos, evidências e recomendações desenvolvidas ao longo dos três níveis.

O repositório também conterá os materiais auxiliares utilizados nos experimentos, o vídeo de apresentação e as tags ou releases correspondentes a cada nível.

## Status

Projeto em desenvolvimento, com os níveis Básico e Intermediário em fase de validação final. O próximo passo será a análise de riscos, governança e recomendação institucional, correspondente ao Nível Avançado.

---

**Autora:** Gleice Araújo

**Programa:** Capacitação em Desenvolvimento de Agentes de IA — PBL

**Projeto:** P1 — Análise de Viabilidade de IA
