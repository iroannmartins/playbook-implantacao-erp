# 03 — Roteiro de Capacitação e Acompanhamento de Autonomia

> **Aviso:** Modelo educacional criado com **cenário e dados 100% fictícios** para fins de portfólio (*AgroExemplo Comércio Ltda.*). Não contém materiais de treinamento, telas, clientes ou informações internas de empresas reais.

## Objetivo
Estruturar o treinamento dos 6 usuários finais (Matriz + Filial 01) antes da virada do ERP, garantindo que a equipe saia da operação antiga para o fluxo TO-BE com **segurança prática, menor resistência à mudança e autonomia documentada** — reduzindo a dependência de uma única pessoa-chave.

---

## Metodologia de aprendizagem (da teoria à autonomia)

Treinamentos baseados apenas em vídeos ou demonstrações passivas geram baixa retenção e insegurança nos primeiros atendimentos reais. Por isso, este roteiro combina cinco etapas progressivas:

```mermaid
flowchart LR
    A["1. Trilha modular por perfil"] --> B["2. Pratica em loja ficticia"]
    B --> C["3. Simulado assistido"]
    C --> D["4. Registro de duvidas e guia rapido"]
    D --> E["5. Validacao de autonomia"]
```

---

## 1. Matriz de capacitação por perfil

| Perfil (qtd.) | Módulos obrigatórios | Exercício prático na loja fictícia | Critério de conclusão |
| --- | --- | --- | --- |
| **Caixa / Atendimento** (2) | Visão geral do ERP, vendas, vínculo de receituário agronômico, emissão de **NFC-e** e fechamento de caixa | Registrar 5 vendas (com e sem receituário), 1 cancelamento e 1 fechamento completo | Executa o fluxo sem erro crítico e sabe acionar o suporte em caso de rejeição fiscal |
| **Estoque / Compras** (2) | Importação de **XML**, entrada de mercadorias, ajuste de estoque e transferência entre Matriz e Filial | Importar 2 XMLs de teste, conferir unidade/custo e transferir itens para a Filial 01 | Identifica divergência de cadastro antes de concluir a entrada |
| **Financeiro** (1) | Contas a pagar/receber, conciliação diária, relatórios e dashboards de conferência | Baixar títulos de vendas de teste e investigar 1 divergência simulada (sistema vs. operação) | Localiza a origem de uma divergência usando o relatório adequado |
| **Gestor / Sponsor** (1) | Visão gerencial, perfis de acesso, indicadores básicos, exportação de **XML** e conferência prévia para **SPED** | Consultar painel de faturamento/estoque e validar o pacote mensal de documentos para contabilidade | Consegue acompanhar pendências e cobrar responsáveis com clareza |

> **Regra contra dependência de pessoa-chave:** nenhuma rotina crítica (entrada fiscal, faturamento ou fechamento de caixa) deve ficar restrita a um único usuário. Matriz e Filial precisam ter ao menos um **substituto treinado** para cada frente.

---

## 2. Cronograma sugerido (10 dias úteis pré Go-Live)

| Período | Foco da etapa | Entregável / Atividade | Duração diária |
| --- | --- | --- | :---: |
| **Dias 1 a 2** | Nivelamento e navegação | Apresentação do projeto, login por perfil de acesso e trilha inicial em vídeos curtos | 1h30 |
| **Dias 3 a 4** | Ambiente de teste (*loja fictícia*) | Cada usuário executa as rotinas do próprio perfil usando dados fictícios, sem impacto real | 2h00 |
| **Dias 5 a 6** | Pontos críticos e exceções | Simulação de erros comuns: rejeição de nota, cadastro incompleto, devolução e divergência de caixa | 1h30 |
| **Dia 7** | Reunião de dúvidas e alinhamento | Sessão curta por área para destravar gargalos e revisar o **guia rápido de bolso** da loja | 1h00 |
| **Dias 8 a 9** | Operação assistida (sombra) | Execução ponta a ponta com acompanhamento próximo e feedback imediato, sem interferir no ritmo | 2h00 |
| **Dia 10** | Validação final (Go / No-Go) | Aplicação do checklist de prontidão por perfil e registro formal de pendências antes da virada | 1h00 |

---

## 3. Modelo de acompanhamento de autonomia (gestão da mudança)

Em implantações com equipes tradicionais, é comum que usuários sintam **receio de perguntar** e demorem a concluir tarefas por insegurança. Para evitar esse bloqueio, o acompanhamento segue quatro princípios:

1. **Ambiente seguro para dúvidas:** nos primeiros dias de prática, o ponto focal da implantação faz checagens ativas rápidas (ex.: duas passagens curtas por turno) em vez de esperar o usuário pedir ajuda.
2. **Anotações próprias e guia rápido:** cada usuário é incentivado a registrar passo a passo as orientações mais frequentes no próprio caderno ou documento compartilhado, consolidando uma base de consulta simples.
3. **Ajuste dinâmico do método:** se uma área apresentar lentidão recorrente ou travamento na mesma tela, o acompanhamento muda de formato (ex.: revisão guiada lado a lado em vez de novo vídeo).
4. **Escala objetiva de prontidão:** cada rotina crítica é avaliada conforme os níveis abaixo antes da virada:

| Nível | Descrição operacional | Próxima ação |
| :---: | --- | --- |
| **N1 — Em aprendizado** | Executa apenas seguindo instruções passo a passo | Repetir exercício em loja fictícia com apoio direto |
| **N2 — Assistido** | Conclui a tarefa, mas precisa validar o resultado antes de finalizar | Manter checagem rápida e reforçar anotações próprias |
| **N3 — Autônomo** | Executa o fluxo normal com segurança e reconhece exceções básicas | Liberado para Go-Live com suporte normal (*hypercare*) |
| **N4 — Multiplicador** | Domina o processo e consegue orientar colegas novos | Atua como ponto focal interno da loja |

---

## 4. Critérios Go / No-Go para avançar à validação final (QA fiscal)

O projeto só avança para a bateria final de pré-validação fiscal e virada quando todos os itens abaixo estiverem atendidos:

- [ ] Todos os 6 usuários concluíram os exercícios práticos na loja fictícia.
- [ ] Pelo menos **1 titular e 1 substituto** atingiram nível **N3 (Autônomo)** em cada rotina crítica (caixa, estoque/XML e financeiro).
- [ ] As principais dúvidas da equipe foram consolidadas em um **guia rápido de consulta** acessível na loja.
- [ ] Pontos de resistência à mudança ou limitações de equipamento/acesso foram registrados com responsável e prazo.
- [ ] O patrocinador validou que a equipe está apta a iniciar os testes finais pré Go-Live.

---

**Navegação:** [Anterior: 02-fluxo-as-is-to-be.md](./02-fluxo-as-is-to-be.md) | [Voltar ao README principal](./README.md) | *Próximo documento: `04-validacao-qa-fiscal.md` (em construção)*
