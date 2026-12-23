# Playbook de Implantação de ERP para Pequenas Lojas

> **Aviso:** Este projeto é um modelo educacional e de portfólio criado com **cenários e dados 100% fictícios** (empresa exemplo: *AgroExemplo Comércio*). Nenhum documento, print, CNPJ, cliente ou informação interna real é utilizado aqui.

## Objetivo
Demonstrar, de forma prática e versionada, um fluxo estruturado de **implantação, onboarding e pós-implantação (hypercare)** de um ERP web para pequenas lojas de varejo — reduzindo resistência à mudança, falhas de parametrização fiscal e dependência de pessoas-chave.

## Fluxo macro de implantação

```mermaid
flowchart LR
    A["1. Kickoff e Diagnóstico"] --> B["2. Parametrização Fiscal"]
    B --> C["3. Homologação em Loja Fictícia"]
    C --> D["4. Capacitação da Equipe"]
    D --> E["5. Go-Live e Hypercare"]
```

## Estrutura planejada do repositório
- [x] [`01-checklist-kickoff.md`](./01-checklist-kickoff.md) — Levantamento inicial de regime tributário, unidades, perfis de acesso e obrigações fiscais.
- [x] [`02-fluxo-as-is-to-be.md`](./02-fluxo-as-is-to-be.md) — Mapeamento de rotinas atuais vs. processo proposto no ERP (entradas, estoque, faturamento e financeiro).
- [x] [`03-roteiro-capacitacao.md`](./03-roteiro-capacitacao.md) — Cronograma de treinamento modular com exercícios práticos em ambiente de teste e acompanhamento de autonomia.
- [x] [`04-validacao-qa-fiscal.md`](./04-validacao-qa-fiscal.md) — Roteiro de pré-validação (notas fiscais, XML, SPED e cenários de erro mais frequentes) antes da virada.
- [x] [`05-kpis-e-hypercare.md`](./05-kpis-e-hypercare.md) — Proposta de indicadores (tempo médio de resposta, volume de chamados por tema, CSAT e fluxo de tratativa de problemas recorrentes).

## Acompanhamento visual (Kanban)
- **Quadro no GitHub Projects:** [Implantação ERP — AgroExemplo (Modelo)](https://github.com/users/iroannmartins/projects/2) *(simulação fictícia na reta final pré Go-Live)*

## Por que este projeto existe
Na prática de suporte e operação de ERPs, boa parte dos chamados críticos não nasce na programação — nasce de **falta de critérios claros, ausência de documentação e treinamento desconectado da rotina real da loja**. Este playbook organiza essas etapas em entregáveis simples e replicáveis.
