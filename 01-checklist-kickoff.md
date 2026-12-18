# 01 — Checklist de Kickoff e Diagnóstico de Implantação

> **Aviso:** Modelo educacional criado com **cenário e dados 100% fictícios** para fins de portfólio. Não contém informações, clientes, documentos ou regras internas de empresas reais.

## Objetivo
Padronizar a reunião inicial (kickoff) entre a equipe de implantação e o cliente antes da parametrização do ERP. Um kickoff bem documentado evita retrabalho fiscal, alinha expectativas de prazo e reduz a resistência da equipe à troca de sistema.

## Ficha do cenário fictício

| Campo | Informação de exemplo |
| --- | --- |
| **Empresa** | AgroExemplo Comércio Ltda. |
| **Segmento** | Varejo agropecuário (insumos, sementes, rações e defensivos) |
| **Unidades** | 2 lojas (Matriz + Filial 01) |
| **Regime tributário** | Lucro Presumido |
| **Usuários previstos** | 6 pessoas (2 caixa, 2 estoque/compras, 1 financeiro, 1 gestor) |
| **Meta de Go-Live** | 30 dias após a aprovação deste checklist |
| **Patrocinador (Sponsor)** | Proprietário / Gestor geral |

---

## Checklist de levantamento por frente

### A. Governança e alinhamento do projeto
- [ ] Definir o **patrocinador do projeto** (quem aprova mudanças de escopo e prazos) e os **pontos focais** de cada área.
- [ ] Alinhar agenda fixa de acompanhamento (ex.: reunião curta semanal de 20 min com ata objetiva).
- [ ] Definir o canal oficial de comunicação e o fluxo para dúvidas/pendências (responsável, prazo e acompanhamento).
- [ ] Confirmar critérios claros de **Go / No-Go** para avanço de fase e virada de sistema.
- [ ] Mapear nível de familiaridade da equipe com tecnologia e possíveis pontos de resistência à mudança.

### B. Fiscal, tributário e regulatório
- [ ] Confirmar regime tributário vigente (**Simples Nacional**, **Lucro Presumido** ou **Lucro Real**) junto ao contador do cliente.
- [ ] Validar tipo e validade do **Certificado Digital** (A1 ou A3) de cada CNPJ/unidade.
- [ ] Levantar modelos de documentos emitidos (**NF-e**, **NFC-e**, notas de devolução, transferência ou remessa), séries e numeração atual.
- [ ] Coletar com a contabilidade as regras fiscais principais: **CFOP**, **ICMS**, **PIS/COFINS**, **IPI**, **CEST** e **código de benefício fiscal** (quando aplicável).
- [ ] Verificar obrigações acessórias utilizadas (**SPED Fiscal**, **SPED Contribuições**) e formato esperado para exportação de **XML**.
- [ ] Conferir aderência e preenchimento dos campos de teste da reforma tributária de 2026 (**CBS** e **IBS**) nos documentos fiscais.
- [ ] Mapear exigências setoriais específicas (ex.: **receituário agronômico** obrigatório para comercialização de defensivos).
- [ ] Registrar contato direto da contabilidade responsável para validação na fase de homologação.

### C. Cadastros e migração de dados
- [ ] Identificar origem dos cadastros atuais (planilhas, ERP legado ou controle manual).
- [ ] Definir escopo da carga inicial: produtos (com **NCM**, unidade de venda e código de barras), clientes, fornecedores e formas de pagamento.
- [ ] Definir estratégia de saneamento prévio (remoção de duplicidades e revisão de produtos inativos).
- [ ] Agendar data de corte para levantamento de **estoque inicial** e **saldos financeiros em aberto** (contas a pagar e a receber).

### D. Infraestrutura, acessos e segurança
- [ ] Confirmar conexão de internet, computadores e equipamentos periféricos (impressora de cupom, leitor de código de barras, balança).
- [ ] Definir **perfis de acesso** por função (ex.: quem pode cancelar nota, conceder desconto ou alterar custo/estoque).
- [ ] Liberar ambiente de testes (**loja fictícia / homologação**) para validação de regras e treinamento sem risco à operação real.

---

## Riscos iniciais mapeados e mitigação

| Risco identificado | Probabilidade | Impacto | Ação preventiva |
| --- | :---: | :---: | --- |
| Resistência de usuários acostumados ao processo antigo | Alta | Alto | Envolver os usuários-chave desde os testes e estruturar treinamento prático por módulos |
| Dependência de uma única pessoa-chave na loja | Média | Alto | Capacitar ao menos dois pontos focais e documentar rotinas em base de conhecimento simples |
| Cadastros incompletos ou duplicados na migração | Alta | Médio | Enviar planilha-modelo padronizada e validar amostra antes da importação definitiva |
| Rejeições fiscais nos primeiros dias de operação | Média | Alto | Emitir notas de teste em homologação com validação prévia da contabilidade |
| Falta de clareza sobre quem decide pendências | Média | Médio | Registrar responsável e prazo em cada item aberto durante a reunião semanal |

---

## Critério Go / No-Go (Aprovação para a fase de Parametrização)
O projeto só avança para a etapa de parametrização quando todos os itens abaixo estiverem concluídos:
- [ ] Patrocinador e pontos focais confirmados.
- [ ] Certificado digital válido e contato da contabilidade confirmado.
- [ ] Regras fiscais básicas e exigências setoriais recebidas.
- [ ] Plano de entrega das planilhas de cadastro acordado com data definida.

---

**Navegação:** [Voltar ao README principal](./README.md) | *Próximo documento: `02-fluxo-as-is-to-be.md` (em construção)*
