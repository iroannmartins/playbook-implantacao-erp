# 04 — Roteiro de Pré-Validação Fiscal e Qualidade (QA)

> **Aviso:** Modelo educacional criado com **cenário e dados 100% fictícios** para fins de portfólio (*AgroExemplo Comércio Ltda.*). Não contém notas, XMLs, códigos internos, telas ou dados de empresas reais.

## Objetivo
Executar uma bateria estruturada de **testes de ponta a ponta em ambiente de homologação** antes do Go-Live (virada do sistema). O foco é validar regras fiscais, integridade financeira, permissões de acesso e fluxo de correção de falhas — separando **erro de sistema** de **erro de operação** antes que o cliente passe a operar em produção.

---

## Fluxo de QA e ciclo de vida de bugs

```mermaid
flowchart LR
    A["1. Execucao do cenario em homologacao"] --> B{"Resultado conforme o esperado?"}
    B -->|"Sim"| C["Cenario aprovado"]
    B -->|"Nao"| D["Diagnostico: sistema vs. operacao"]
    D --> E{"E falha do sistema?"}
    E -->|"Nao (erro de uso ou cadastro)"| F["Ajuste de cadastro ou reforco no guia rapido"]
    E -->|"Sim"| G["Reporte estruturado com evidencia"]
    G --> H["Correcao pela equipe tecnica"]
    H --> I["Reteste e validacao de regressao"]
    I --> B
```

---

## 1. Bateria de cenários de pré-validação (pré Go-Live)

Todos os testes abaixo devem ser rodados na **loja fictícia / homologação** com os usuários já treinados no nível **N3 (Autônomo)** e acompanhados pela contabilidade do cliente quando envolver validação tributária.

| ID | Frente | Cenário de teste | Resultado esperado | Responsável | Status |
| :---: | --- | --- | --- | --- | :---: |
| **QA-01** | Entradas / XML | Importar XML fictício de compra com múltiplos itens e unidades diferentes | Vínculo correto de produto, conversão de unidade, atualização de estoque e custo médio | Estoque / Compras | [ ] |
| **QA-02** | Vendas / NFC-e | Emitir NFC-e de venda comum na Matriz (Lucro Presumido) | Autorização em homologação, baixa automática de estoque e geração de título no financeiro | Caixa | [ ] |
| **QA-03** | Vendas / NF-e | Emitir NF-e para cliente pessoa jurídica com operação interestadual | Aplicação correta de **CFOP, ICMS, PIS/COFINS, IPI, CEST** e código de benefício fiscal (quando aplicável) | Caixa + Contabilidade | [ ] |
| **QA-04** | Reforma tributária | Validar preenchimento dos campos de teste de **CBS** e **IBS** (2026) em documentos fiscais | Campos exibidos, calculados e gravados corretamente no XML de homologação | Implantação + Contabilidade | [ ] |
| **QA-05** | Regra setorial | Tentar concluir venda de defensivo **sem** receituário agronômico e depois **com** vínculo da receita | Sistema bloqueia a finalização sem receita e libera normalmente após o vínculo obrigatório | Caixa + Gestor | [ ] |
| **QA-06** | Multiunidade | Realizar transferência de mercadoria entre **Matriz** e **Filial 01** | Saída registrada na origem, entrada na filial e documento fiscal correspondente sem duplicar estoque | Estoque / Compras | [ ] |
| **QA-07** | Devolução / Cancel. | Emitir nota de devolução de venda e testar cancelamento dentro do prazo permitido | Estorno coerente de estoque e financeiro, preservando histórico auditável da operação | Caixa + Financeiro | [ ] |
| **QA-08** | Rejeições fiscais | Simular cenários comuns de rejeição (NCM ou cadastro incompleto, CFOP incompatível, certificado inválido ou divergência de série/numeração) | Mensagem clara ao usuário, bloqueio de emissão incorreta e caminho de correção validado no guia rápido | Implantação | [ ] |
| **QA-09** | Contabilidade / SPED | Exportar lote de **XMLs** de teste e gerar arquivos base de **SPED Fiscal** e **SPED Contribuições** | Arquivos íntegros, lidos sem erros estruturais pela contabilidade | Gestor + Contabilidade | [ ] |
| **QA-10** | Conciliação financeira | Conferir relatórios e dashboards financeiros após vendas à vista, a prazo e devoluções | Valores batem com as operações de teste; divergência provocada manualmente é rastreada até a causa raiz | Financeiro | [ ] |
| **QA-11** | Acessos e segurança | Tentar cancelar nota ou alterar custo/estoque usando perfil de **Caixa** | Ação bloqueada conforme matriz de permissões; somente perfis autorizados executam a rotina | Gestor + Implantação | [ ] |

---

## 2. Matriz de severidade e tratativa de defeitos

Nem toda inconsistência impede a virada do sistema. Classificar o impacto evita paralisar o projeto por ajustes estéticos ou ignorar riscos fiscais graves.

| Severidade | Critério prático | Exemplo no cenário fictício | Ação para o Go-Live | Prazo de referência* |
| :---: | --- | --- | --- | :---: |
| **Crítica (Bloqueador)** | Impede emissão fiscal, corrompe estoque/financeiro ou viola obrigação legal | Venda de defensivo concluída sem receituário; erro grave no cálculo tributário ou XML inválido | **Bloqueia Go-Live** até correção e reteste aprovado | Imediato (até 4 h úteis) |
| **Alta** | Afeta rotina central, mas possui contorno temporário seguro | Relatório gerencial diverge de filtro específico enquanto o extrato principal está correto | Correção priorizada; avanço só com aprovação formal do *sponsor* | Até 1 dia útil |
| **Média** | Dificuldade de uso ou lentidão em fluxo secundário | Campo de busca não aceita filtro combinado ou mensagem de alerta pouco clara | Pode seguir com registro em *backlog* e aviso no guia rápido | Até 5 dias úteis |
| **Baixa** | Ajuste visual ou melhoria não essencial | Alinhamento de botão, rótulo cosmético ou sugestão futura de UX | Entra na fila de melhorias pós-implantação (*hypercare*) | Próxima versão planejada |

*\*Prazos fictícios de referência para gestão de expectativa em projetos de pequeno porte.*

---

## 3. Template padronizado de reporte de bug

Para reduzir idas e vindas entre suporte/implantação e desenvolvimento, todo erro confirmado como falha do sistema deve ser registrado seguindo este modelo (pode ser aberto diretamente como uma **Issue** neste repositório):

| Campo | O que preencher | Exemplo fictício |
| --- | --- | --- |
| **Título** | `[Módulo] Resumo objetivo do problema` | `[Fiscal] NF-e de devolução não herda CFOP esperado em venda interestadual` |
| **Ambiente / Loja** | Homologação ou produção + unidade afetada | Homologação — Matriz (*AgroExemplo*) |
| **Severidade** | Crítica / Alta / Média / Baixa | Alta |
| **Perfil / Usuário** | Qual permissão executou a ação | Perfil Caixa |
| **Pré-condição** | Dados necessários para repetir o cenário | Venda interestadual faturada e autorizada previamente |
| **Passo a passo** | Lista numerada para reproduzir o erro | 1. Acessar devoluções; 2. Selecionar NF-e de teste; 3. Gerar prévia fiscal |
| **Resultado esperado** | Regra de negócio ou comportamento correto | Preenchimento automático do CFOP de devolução compatível com a operação |
| **Resultado obtido** | O que ocorreu de fato (incluindo texto do erro) | Campo permanece com CFOP de saída padrão e gera rejeição na validação |
| **Impacto** | Fiscal, financeiro, estoque ou operacional | Risco de rejeição na devolução e retrabalho manual do operador |
| **Evidência** | Print anonimizado, XML fictício ou log | `xml-devolucao-ficticio-qa07.xml` *(sem dados reais)* |
| **Status / Responsável** | Aberto / Em análise / Em correção / Em reteste / Concluído | Em análise — Responsável técnico |

---

## 4. Checklist de prontidão (Go / No-Go para o Go-Live)

A virada para produção na **AgroExemplo Comércio Ltda.** só é liberada quando todos os itens abaixo estiverem validados:

- [ ] Todos os 11 cenários da bateria (**QA-01 a QA-11**) foram executados em homologação.
- [ ] **Zero bugs de severidade Crítica** em aberto (e eventuais bugs **Altos** têm plano de contorno documentado e ciência do patrocinador).
- [ ] Validação da amostra de **XML**, **SPED Fiscal**, **SPED Contribuições** e campos de **CBS/IBS** confirmada pela contabilidade.
- [ ] Perfis de acesso revisados e ativos para os 6 usuários (sem compartilhamento de senha).
- [ ] Data de corte confirmada para carga de **estoque inicial** e **saldos financeiros em aberto**.
- [ ] Canal de acionamento rápido de **Hypercare** combinado com a loja para os primeiros dias de operação real.

---

**Navegação:** [Anterior: 03-roteiro-capacitacao.md](./03-roteiro-capacitacao.md) | [Voltar ao README principal](./README.md) | *Próximo documento: `05-kpis-e-hypercare.md` (em construção)*
