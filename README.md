# P1 - Análise de Viabilidade de IA

![Status](https://img.shields.io/badge/Status-Em%20finaliza%C3%A7%C3%A3o-orange)
![IA](https://img.shields.io/badge/Intelig%C3%AAncia%20Artificial-LLM-purple)
![Análise](https://img.shields.io/badge/Projeto-An%C3%A1lise%20de%20Viabilidade-blue)
![GitHub](https://img.shields.io/badge/GitHub-Versionamento-black?logo=github)

## Sobre o projeto

Projeto desenvolvido como parte do **Programa de Capacitação em Desenvolvimento de Agentes de IA**, utilizando a metodologia PBL (Problem-Based Learning).

O P1 tem como propósito analisar a viabilidade do uso de Inteligência Artificial, especialmente Modelos de Linguagem de Grande Escala (LLMs), em processos de atendimento de uma instituição de ensino digital.

A proposta parte de um cenário organizacional no qual a instituição recebe milhares de mensagens de estudantes relacionadas a questões administrativas, financeiras e acadêmicas, considerando a possibilidade de utilizar IA para apoiar atividades de atendimento, classificação e encaminhamento.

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

As possibilidades de automação apresentam diferentes níveis de complexidade e impacto. Por isso, cada funcionalidade é analisada individualmente, considerando sua finalidade, entradas, resultados esperados, riscos e possíveis alternativas.

## Metodologia

O projeto foi desenvolvido em três níveis sucessivos:

### Nível Básico - Concluído

Compreensão e decomposição do problema, análise inicial de funcionalidades e elaboração de um primeiro prompt protótipo, com execução de exemplos fictícios.

### Nível Intermediário - Concluído

Experimentação e aprimoramento de prompts V1, V2 e V3, definição de critérios de avaliação, construção de casos de teste e análise dos resultados obtidos.

### Nível Avançado - Em finalização

Consolidação da análise de viabilidade, comparação entre alternativas, avaliação econômica, identificação de riscos e medidas de mitigação, análise de maturidade tecnológica e elaboração da recomendação institucional.

## Escopo e cuidados

O projeto possui caráter analítico e experimental. Não contempla o desenvolvimento de um sistema de atendimento em produção ou a integração com sistemas acadêmicos.

Os experimentos foram realizados exclusivamente com mensagens fictícias, sem utilização de dados reais de estudantes.

Também foram consideradas alternativas convencionais, como regras determinísticas, formulários estruturados, menus de atendimento, perguntas frequentes e encaminhamento humano.

## Estrutura do repositório

```text
p1-analise-viabilidade-ia/
│
├── docs/
│   ├── analise_funcionalidades.md
│   ├── escopo_experimental_intermediario.md
│   ├── criterios_avaliacao.md
│   ├── matriz_comparativa_solucoes.md
│   ├── matriz_riscos_mitigacoes.md
│   └── recomendacao_institucional.md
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
├── MEMORANDO_TECNICO.md
└── README.md
```

## Ferramentas utilizadas

- **Git e GitHub:** versionamento e documentação do projeto.
- **Markdown:** elaboração dos documentos técnicos.
- **Gemini:** execução dos prompts e experimentos.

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
- [x] Nível Intermediário
- [x] Nível Avançado — documentação e análise técnica concluídas
- [ ] Revisão final e apresentação do projeto

## Entregáveis

O principal artefato do projeto é o **[Memorando Técnico](MEMORANDO_TECNICO.md)**, que consolida as análises, experimentos, evidências, limitações e recomendações desenvolvidas ao longo dos três níveis.

O repositório também reúne os prompts, casos de teste, avaliações, matrizes de comparação e riscos, além dos materiais complementares de apresentação.

## Status

Projeto em fase de finalização documental e preparação da apresentação. Os três níveis de análise foram desenvolvidos, com recomendação institucional fundamentada nos experimentos e nas limitações identificadas.

---

**Autora:** Gleice Araújo

**Programa:** Capacitação em Desenvolvimento de Agentes de IA — PBL

**Projeto:** P1 — Análise de Viabilidade de IA
