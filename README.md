# DIO Agent Customizado — Mentor de Cibersegurança Defensiva

## Sobre o projeto

Este projeto consiste na evolução e personalização do DIO Agent, agente de Inteligência Artificial desenvolvido pela Digital Innovation One (DIO).

A proposta foi especializar o agente para atuar também como mentor de **cibersegurança defensiva**, auxiliando na identificação, análise, avaliação e correção de vulnerabilidades em aplicações, sistemas e ambientes de laboratório.

A especialização foi escolhida para ampliar as capacidades educacionais do agente e apoiar o aprendizado prático de segurança da informação, com foco em prevenção, mitigação e boas práticas.

## Objetivos

- Identificar vulnerabilidades a partir de códigos e evidências fornecidas.
- Avaliar impactos sobre confidencialidade, integridade e disponibilidade.
- Analisar probabilidade e severidade dos riscos.
- Recomendar medidas de correção e prevenção.
- Orientar a validação segura das correções.
- Incentivar práticas responsáveis de segurança da informação.

## Arquivos criados e modificados

### 1. Nova habilidade — Vulnerability Analysis

**Arquivo:** `skills/vulnerability-analysis/SKILL.md`

Habilidade criada para orientar o agente em análises defensivas de vulnerabilidades.

O fluxo contempla:
- Entendimento do contexto e do escopo autorizado.
- Identificação da vulnerabilidade.
- Avaliação do impacto.
- Estimativa da probabilidade.
- Classificação da severidade.
- Recomendações de correção.
- Validação segura das correções.

**Documentação complementar:** `skills/vulnerability-analysis/README.md`

### 2. Base de conhecimento de segurança

**Arquivo:** `agent/knowledge/security-basics.md`

Novo conteúdo incorporado à base de conhecimento do agente, abordando:
- Vulnerabilidades, ameaças e riscos.
- Tríade CIA: confidencialidade, integridade e disponibilidade.
- Boas práticas de segurança.
- Classificação de vulnerabilidades.
- Referências OWASP, CWE, CVSS e MITRE ATT&CK.

### 3. Personalização da persona

**Arquivo:** `agent/persona.md`

A persona original foi ampliada para permitir que o agente também atue como mentor de cibersegurança defensiva.

Foram adicionadas diretrizes para:
- Explicar conceitos de segurança de maneira didática.
- Avaliar riscos e impactos.
- Recomendar medidas de prevenção e correção.
- Priorizar ambientes controlados e atividades autorizadas.
- Evitar inventar evidências ou resultados técnicos.

### 4. Integração das funcionalidades

**Arquivo:** `AGENTS.md`

O arquivo foi atualizado para registrar a nova base de conhecimento e incluir a habilidade `vulnerability-analysis` na tabela de skills disponíveis.

Essa integração permite que o agente reconheça quando deve utilizar a nova habilidade durante uma conversa.

## Como executar o agente

O projeto utiliza o Hermes Agent como harness para executar o DIO Agent.

### Pré-requisitos

- Windows 11 ou sistema operacional compatível.
- Python instalado.
- Git instalado.
- Hermes Agent instalado e configurado.
- Provedor de modelo de Inteligência Artificial configurado no Hermes.

### Execução

1. Clone o repositório:

   `git clone https://github.com/leandroperim-dev/dio-agent-customizado.git`

2. Entre na pasta do projeto:

   `cd dio-agent-customizado`

3. Abra a pasta do projeto no ambiente do Hermes Agent.

4. Inicie o agente pelo terminal:

   `hermes`

5. Solicite uma análise defensiva, por exemplo:

   "Analise uma vulnerabilidade em uma aplicação web de laboratório. Avalie impacto, probabilidade, severidade e recomende medidas de correção."

O agente deverá utilizar a habilidade `vulnerability-analysis` quando a solicitação envolver análise de vulnerabilidades.

## Melhoria implementada e teste funcional

A principal melhoria implementada foi a incorporação de uma metodologia estruturada de análise defensiva de vulnerabilidades.

Foi realizado um teste funcional com um cenário fictício de SQL Injection em uma aplicação web de laboratório.

O agente conseguiu:

- Identificar a vulnerabilidade de SQL Injection.
- Explicar os possíveis impactos sobre confidencialidade, integridade e disponibilidade.
- Apresentar uma classificação de severidade justificada.
- Recomendar o uso de consultas SQL parametrizadas.
- Sugerir medidas complementares de prevenção e validação.

O teste foi conduzido sem executar ataques ou utilizar sistemas externos.

## Segurança e responsabilidade

Este projeto possui finalidade educacional e defensiva.

Qualquer avaliação técnica deve ocorrer exclusivamente em códigos próprios, laboratórios ou sistemas com autorização explícita.

O agente deve priorizar prevenção, mitigação, correção e validação segura, sem orientar atividades de acesso não autorizado ou comprometimento de sistemas.

## Tecnologias e referências

- Python
- Git e GitHub
- Hermes Agent
- DIO Agent
- OWASP
- CWE
- CVSS
- MITRE ATT&CK

## Repositório

GitHub: https://github.com/leandroperim-dev/dio-agent-customizado

---

**Projeto de personalização e evolução do DIO Agent — Especialização em Cibersegurança Defensiva.**

