# 05 — KPIs, Hypercare e Tratativa de Problemas Recorrentes

> **Aviso:** Modelo educacional criado com **cenário, metas e números 100% fictícios** para fins de portfólio (*AgroExemplo Comércio Ltda.*). Não contém chamados, métricas, documentos ou informações internas de empresas reais.

## Objetivo
Conduzir os **30 dias de operação assistida (hypercare)** após o Go-Live do ERP, substituindo o acompanhamento informal por **indicadores mensuráveis (KPIs)**, ritos curtos de gestão, tratativa formal de problemas recorrentes e critérios claros de passagem para o suporte regular (*handover*).

---

## Fluxo de Hypercare e encerramento

```mermaid
flowchart TD
    A["Go-Live (Dia 0)"] --> B["Hypercare: Monitoramento e KPIs"]
    B --> C["Classificacao: Uso vs. Cadastro vs. Bug"]
    C --> D{"Ocorreu 3 ou mais vezes em 7 dias?"}
    D -->|"Sim"| E["Plano de acao: responsavel, prazo e causa raiz"]
    E --> F["Atualiza guia rapido e base de conhecimento"]
    D -->|"Nao"| G["Resolucao padrao e registro no chamado"]
    F --> H["Revisao semanal com sponsor e KPIs"]
    G --> H
    H --> I{"Criterios de saida atingidos?"}
    I -->|"Nao"| B
    I -->|"Sim"| J["Handover para suporte regular (BAU)"]
```

---

## 1. Cronograma e ritos do Hypercare (30 dias pós Go-Live)

No varejo, o volume de demandas tende a ser **sazonal**: os primeiros dias do mês (virada de período) e o fechamento mensal (envio fiscal para a contabilidade) concentram mais dúvidas. O cronograma abaixo cobre um ciclo mensal completo.

| Período | Foco operacional | Rito de gestão | Entregável |
| --- | --- | --- | --- |
| **Semana 1** | Estabilização crítica: caixa, **NFC-e/NF-e**, receituário e importação de **XML** | Alinhamento diário rápido (10–15 min) com pontos focais | Lista diária de pendências priorizadas por severidade |
| **Semana 2** | Rotinas completas: transferências entre Matriz e Filial, devoluções e baixa financeira | Reunião semanal (20 min) com a liderança | Revisão de reincidências e atualização do guia rápido |
| **Semana 3** | Conciliação e consolidação: relatórios/dashboards financeiros e uso autônomo | Reunião semanal (20 min) com a liderança | Auditoria de perfis de acesso e erros operacionais |
| **Semana 4** | Primeiro fechamento mensal: **XMLs**, **SPED Fiscal/Contribuições** e validação de **CBS/IBS** | Reunião de encerramento (30 min) | Ata de **Handover** e relatório final de KPIs |

> **Regra de comunicação:** toda reunião gera um registro curto (máximo de 1 página) com prioridades da semana, riscos abertos, responsável e prazo — mantendo a operação alinhada às decisões da liderança.

---

## 2. Painel de KPIs recomendados

| Indicador (KPI) | Fórmula / Forma de medição | Meta de referência* | Periodicidade | Para que serve na gestão |
| --- | --- | :---: | :---: | --- |
| **TMR (Tempo Médio de 1ª Resposta)** | Soma dos tempos até a 1ª resposta ÷ total de chamados | Crítico: ≤ 15 min<br>Demais: ≤ 2 h úteis | Semanal | Mede agilidade inicial e cumprimento de expectativa (SLA) |
| **TMA (Tempo Médio de Resolução)** | Soma dos tempos da abertura ao fechamento ÷ total de chamados | ≤ 1 dia útil (sem bug crítico) | Semanal | Evidencia gargalos na fila ou falta de documentação |
| **Volume de chamados por tema** | Contagem agrupada por categoria (Fiscal, Estoque/XML, Financeiro, Cadastro, Acesso, Sistema) | Tendência de queda semanal | Semanal | Direciona reforços de treinamento e melhorias de produto |
| **Origem da causa raiz** | % dividido entre **Uso/Dúvida**, **Cadastro/Parametrização** e **Bug de Sistema** | Redução de uso/cadastro após Semana 2 | Semanal | Separa falha de implantação/operação de defeito técnico |
| **FCR (Resolução no 1º Contato)** | Chamados resolvidos sem escalonamento ÷ total de chamados | ≥ 70% | Semanal | Avalia autonomia da equipe de atendimento e qualidade da base |
| **Taxa de Reabertura** | Chamados reabertos em até 7 dias ÷ chamados encerrados | ≤ 5% | Mensal | Indica soluções apressadas ou falha na validação da causa raiz |
| **CSAT (Satisfação do Cliente)** | Respostas positivas (notas 4 e 5 em 5) ÷ total de avaliações | ≥ 85% | Semanal / Mensal | Captura percepção real dos usuários da loja, sem depender de achismo |

*\*Metas fictícias adotadas como referência didática para implantação em pequenas lojas.*

---

## 3. Visão simulada de evolução mensal (exemplo fictício)

Os números abaixo ilustram como o gestor e o time de implantação leem o avanço do **Hypercare** ao longo das 4 semanas da **AgroExemplo Comércio Ltda.**:

| Semana | Chamados totais | Uso / Dúvida | Cadastro / Parametr. | Bug de sistema | TMR médio | CSAT |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Semana 1** | 40 | 22 (55%) | 12 (30%) | 6 (15%) | 42 min | 80% |
| **Semana 2** | 25 | 13 (52%) | 8 (32%) | 4 (16%) | 28 min | 87% |
| **Semana 3** | 20 | 13 (65%) | 5 (25%) | 2 (10%) | 22 min | 92% |
| **Semana 4** | 15 | 12 (80%) | 3 (20%) | 0 (0%) | 18 min | 95% |
| **Total / Mês** | **100** | **60 (60%)** | **28 (28%)** | **12 (12%)** | — | — |

### Leitura executiva dos dados fictícios
* **Queda de 62,5% no volume total** entre a Semana 1 (40) e a Semana 4 (15), refletindo ganho de autonomia da equipe após o reforço prático.
* **Maioria das ocorrências ligadas a uso e cadastro (88% no mês):** confirma que investir em onboarding, saneamento prévio e guia rápido gera mais retorno do que apenas acionar o time de desenvolvimento.
* **Bugs zerados na Semana 4 e CSAT em 95%:** evidenciam estabilidade técnica para encerramento do Hypercare e passagem ao atendimento regular.

---

## 4. Tratativa formal de problemas recorrentes

Para evitar que erros repetidos sejam apenas "contornados" no dia a dia sem solução definitiva, qualquer tema que atingir **3 ou mais ocorrências em 7 dias** (ou gerar risco fiscal/financeiro relevante) entra no registro abaixo até a verificação de eficácia:

| ID | Tema recorrente | Ocorrências | Causa raiz identificada | Ação corretiva / preventiva | Responsável | Prazo | Status |
| :---: | --- | :---: | --- | --- | --- | :---: | :---: |
| **PR-01** | Rejeição de NFC-e em produto recém-cadastrado | 5x (Sem. 1) | Cadastro manual sem preenchimento de NCM/CEST obrigatórios | Tornar campos obrigatórios no cadastro e incluir checklist no guia rápido de compras | Implantação + Estoque | Dia 10 | Concluído |
| **PR-02** | Divergência aparente no saldo de caixa diário | 4x (Sem. 2) | Operador conferia venda a prazo no relatório de movimentação imediata | Publicar artigo ilustrado (*"qual relatório usar em cada conferência"*) e revisar com o perfil Financeiro | Financeiro + Implantação | Dia 17 | Concluído |

---

## 5. Governança da base de conhecimento (redução de risco de pessoa-chave)

Todo atendimento inédito ou contorno técnico relevante deve virar um registro curto e pesquisável, garantindo que o conhecimento não fique retido em uma única pessoa:

```markdown
### [Módulo] Título objetivo do procedimento ou erro
- **Sintoma / Mensagem:** o que o usuário vê na tela ou qual rejeição ocorre.
- **Diagnóstico rápido:** como diferenciar erro de operação/cadastro de falha do sistema.
- **Passo a passo de resolução:** instruções numeradas e diretas.
- **Quando escalar:** evidências obrigatórias (ex.: XML fictício, perfil, print anonimizado).
- **Última revisão:** mês/ano | Responsável pela função (cargo).
```

---

## 6. Checklist de Handover (Saída do Hypercare para Suporte Regular)

O projeto é oficialmente encerrado e transferido para o suporte contínuo (*Business as Usual*) quando todos os itens abaixo forem cumpridos:

- [ ] Indicadores **TMR, Reabertura e CSAT** dentro da meta por **2 semanas consecutivas**.
- [ ] Primeiro fechamento mensal concluído com envio e validação de **XMLs**, **SPED Fiscal**, **SPED Contribuições** e campos de **CBS/IBS** junto à contabilidade.
- [ ] **Zero bugs Críticos** abertos (e eventual pendência Baixa/Média priorizada no *backlog* com responsável e prazo).
- [ ] Todos os registros de **problemas recorrentes** da fase inicial tratados e documentados.
- [ ] **Base de conhecimento** e guia rápido da loja atualizados e acessíveis aos 6 usuários.
- [ ] Aceite formal do **patrocinador (*sponsor*)** e dos pontos focais da Matriz e da Filial 01.

---

**Navegação:** [Anterior: 04-validacao-qa-fiscal.md](./04-validacao-qa-fiscal.md) | [Voltar ao README principal](./README.md)
