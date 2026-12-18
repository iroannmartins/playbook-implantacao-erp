# 02 — Mapeamento de Processos: AS-IS vs. TO-BE

> **Aviso:** Modelo educacional criado com **cenário e dados 100% fictícios** para fins de portfólio (*AgroExemplo Comércio Ltda.*). Não contém processos, capturas de tela ou informações internas de empresas reais.

## Objetivo
Comparar a rotina operacional **atual (AS-IS)** de uma pequena loja agropecuária com o **processo proposto (TO-BE)** após a implantação do ERP em nuvem. Esse mapeamento evidencia gargalos, retrabalhos manuais, riscos fiscais e pontos de dependência de pessoas-chave antes da etapa de capacitação.

---

## 1. Fluxo atual (AS-IS) — Operação fragmentada

Antes do ERP integrado, entradas, estoque, faturamento e financeiro operam em ferramentas desconectadas (papel, planilhas paralelas e memória dos funcionários), gerando conferências tardias e risco de divergência.

```mermaid
flowchart TD
    A["Compra recebida na loja"] --> B["Entrada digitada em planilha ou papel"]
    B --> C["Estoque conferido apenas por contagem fisica"]
    C --> D["Venda registrada no caixa sem integracao"]
    D --> E["Emissao fiscal isolada e sujeita a rejeicoes"]
    D --> F["Controle financeiro em planilha paralela"]
    E --> G["Retrabalho manual no envio de XML para contabilidade"]
    F --> H["Divergencias percebidas so no fechamento do mes"]
```

### Principais dores do AS-IS
* **Retrabalho e erro de digitação:** os mesmos dados de produtos e notas são redigitados em mais de um lugar.
* **Estoque pouco confiável:** divergências entre o físico e a planilha provocam rupturas ou compras desnecessárias.
* **Exposição fiscal:** regras tributárias aplicadas manualmente aumentam a chance de rejeições na autorização de notas e inconsistências no fechamento mensal.
* **Dependência de pessoa-chave:** o conhecimento das rotinas e exceções fica concentrado em uma ou duas pessoas, sem documentação padronizada.
* **Baixa visibilidade gerencial:** o gestor não acompanha margens, pendências financeiras ou volume de erros em tempo real.

---

## 2. Fluxo proposto (TO-BE) — Operação integrada no ERP

No modelo proposto, cada etapa alimenta automaticamente a próxima, com validações prévias de regra de negócio, perfis de acesso definidos e rastreabilidade ponta a ponta.

```mermaid
flowchart TD
    A["Compra com XML do fornecedor"] --> B["Importacao automatica no ERP"]
    B --> C["Atualizacao integrada de estoque e custo"]
    C --> D["Venda no ERP com validacao de regras"]
    D --> E{"Exige receituario agronomico?"}
    E -->|"Sim"| F["Vincula receita obrigatoria"]
    E -->|"Nao"| G["Segue para faturamento"]
    F --> G
    G --> H["Emissao de NF-e ou NFC-e com tributacao validada"]
    H --> I["Baixa de estoque e lancamento financeiro automatico"]
    I --> J["Exportacao de XML e SPED para contabilidade"]
    I --> K["Dashboards e conciliacao em tempo real"]
```

---

## 3. Comparativo por frente operacional

| Frente | Como funciona hoje (AS-IS) | Como passa a funcionar (TO-BE) | Ganho principal |
| --- | --- | --- | --- |
| **Entradas e compras** | Conferência visual da nota impressa e lançamento manual de itens e custos em planilha | Importação direta do arquivo **XML** do fornecedor, com vínculo ao cadastro de produtos e entrada padronizada | Redução de erros de digitação e agilidade no recebimento |
| **Estoque** | Saldo atualizado com atraso; ajustes dependem de contagem física frequente | Baixa automática na venda, movimentação entre Matriz e Filial registrada e histórico auditável por usuário | Confiabilidade de saldo e menor risco de perda ou ruptura |
| **Faturamento e fiscal** | Preenchimento repetitivo de códigos fiscais, alto índice de rejeição e conferência reativa no fim do mês | Parametrização prévia de **CFOP, CEST, ICMS, PIS/COFINS, IPI**, benefício fiscal e campos de teste **CBS/IBS** (2026), além de trava para **receituário agronômico** e exportação organizada de **XML** e **SPED** | Menos rejeições na emissão e fechamento fiscal previsível |
| **Financeiro e gestão** | Contas a pagar/receber controladas em planilha separada; divergências descobertas tardiamente | Títulos gerados automaticamente a partir das vendas e compras, com relatórios e dashboards para distinguir erro operacional de falha do sistema | Decisão rápida e conciliação diária simplificada |
| **Governança e acessos** | Senhas compartilhadas e conhecimento tácito sem registro escrito | Perfis de acesso por função (caixa, estoque, financeiro, gestor) e rotinas críticas documentadas | Menor risco operacional e autonomia na troca ou entrada de equipe |

---

## 4. Critérios de validação antes de avançar para capacitação
Antes de liberar o treinamento dos usuários finais sobre o fluxo TO-BE, o time de implantação deve confirmar em ambiente de homologação (loja fictícia):

- [ ] Importação de pelo menos uma nota de compra via XML com conferência de unidade de venda e custo.
- [ ] Ciclo completo de venda com e sem exigência de receituário agronômico.
- [ ] Emissão de teste de **NF-e** e **NFC-e** validada junto à contabilidade (incluindo devolução e transferência entre Matriz e Filial).
- [ ] Conferência automática da baixa de estoque e geração correspondente no contas a receber.
- [ ] Exportação de amostra de XML e validação dos dados base para **SPED Fiscal** e **SPED Contribuições**.

---

**Navegação:** [Anterior: 01-checklist-kickoff.md](./01-checklist-kickoff.md) | [Voltar ao README principal](./README.md) | *Próximo documento: `03-roteiro-capacitacao.md` (em construção)*
