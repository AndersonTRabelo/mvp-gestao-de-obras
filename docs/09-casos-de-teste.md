# 09 — Casos de Teste

Este documento lista os casos de teste manuais do MVP de Gestão de Obras, alinhados às histórias de usuário e regras de negócio definidas.

> **Legenda de resultado:** ✅ Passou · ❌ Falhou · ⏳ Não testado

---

## CT01 — Cadastro de obra com configurações

**Objetivo:** Verificar que uma obra é criada corretamente com todas as configurações.

| # | Passo | Resultado esperado | Resultado |
|---|---|---|---|
| 1 | Acessar "Nova Obra" | Formulário exibido com campos: nome, endereço, data de início, data prevista de término, antecedência (dias), tolerância (%) | ⏳ |
| 2 | Tentar salvar sem preencher o nome | Mensagem de erro; obra não salva | ⏳ |
| 3 | Preencher todos os campos e salvar | Obra aparece na lista de obras | ⏳ |
| 4 | Selecionar a obra na lista | Dashboard da obra exibido | ⏳ |

---

## CT02 — Cadastro de atividade com linha de base

**Objetivo:** Verificar que a atividade é criada com status Em Fila e linha de base imutável.

| # | Passo | Resultado esperado | Resultado |
|---|---|---|---|
| 1 | Criar atividade com todos os campos | Status inicial = **Em Fila** | ⏳ |
| 2 | Verificar campos de data no banco | `inicio_linha_base` e `termino_linha_base` = datas informadas; `inicio_previsto_atual` e `termino_previsto_atual` = mesmos valores | ⏳ |
| 3 | Tentar salvar sem nome | Mensagem de erro; atividade não salva | ⏳ |

---

## CT03 — Mudança de status com justificativa obrigatória

**Objetivo:** Verificar que Bloqueada e Cancelada exigem justificativa.

| # | Passo | Resultado esperado | Resultado |
|---|---|---|---|
| 1 | Mover atividade para **Em Preparação** | Status atualizado sem modal | ⏳ |
| 2 | Mover atividade para **Bloqueada** sem preencher justificativa | Alteração não salva; mensagem de erro | ⏳ |
| 3 | Mover atividade para **Bloqueada** com justificativa preenchida | Status atualizado; justificativa registrada no histórico | ⏳ |
| 4 | Mover atividade para **Cancelada** sem justificativa | Alteração não salva | ⏳ |
| 5 | Verificar histórico de status | Registro contém: status anterior, novo status, data/hora, justificativa | ⏳ |

---

## CT04 — Alerta "Atrasada" como indicador calculado

**Objetivo:** Verificar que "Atrasada" é exibida como badge, não como status selecionável.

| # | Passo | Resultado esperado | Resultado |
|---|---|---|---|
| 1 | Criar atividade com data de término prevista no passado | Badge "Atrasada" aparece no card | ⏳ |
| 2 | Alterar o status para **Concluída** | Badge "Atrasada" desaparece | ⏳ |
| 3 | Verificar seletor de status | "Atrasada" não aparece como opção de status | ⏳ |

---

## CT05 — Registro de progresso acumulativo

**Objetivo:** Verificar que cada atualização gera um novo registro sem sobrescrever o anterior.

| # | Passo | Resultado esperado | Resultado |
|---|---|---|---|
| 1 | Registrar progresso de 30% | Histórico exibe 1 registro: data de hoje, 30% | ⏳ |
| 2 | Registrar progresso de 50% no dia seguinte | Histórico exibe 2 registros; nenhum foi removido | ⏳ |
| 3 | Verificar exibição da data da última atualização | Data exibida junto ao percentual atual e nos alertas | ⏳ |

---

## CT06 — Curva de progresso planejado vs. realizado

**Objetivo:** Verificar que o gráfico exibe a curva linear e os pontos realizados.

| # | Passo | Resultado esperado | Resultado |
|---|---|---|---|
| 1 | Acessar detalhes de atividade com datas definidas | Curva linear exibida de 0% a 100% entre as datas previstas | ⏳ |
| 2 | Registrar progresso abaixo da curva | Ponto realizado aparece abaixo da curva planejada | ⏳ |
| 3 | Ajustar manualmente um ponto da curva | Ponto ajustado reflete no gráfico com origem "manual" | ⏳ |

---

## CT07 — Alerta de progresso abaixo do planejado

**Objetivo:** Verificar que o alerta respeita a tolerância configurada na obra.

| # | Passo | Resultado esperado | Resultado |
|---|---|---|---|
| 1 | Configurar tolerância de 10% na obra | — | ⏳ |
| 2 | Registrar progresso 8% abaixo do planejado | Alerta **não** exibido (dentro da tolerância) | ⏳ |
| 3 | Registrar progresso 12% abaixo do planejado | Alerta **exibido** no Dashboard | ⏳ |

---

## CT08 — Dependências e alerta de impacto potencial

**Objetivo:** Verificar que sucessoras são sinalizadas quando a predecessora está atrasada.

| # | Passo | Resultado esperado | Resultado |
|---|---|---|---|
| 1 | Cadastrar dependência: Atividade A → Atividade B | Relação registrada | ⏳ |
| 2 | Deixar Atividade A atrasada (data vencida, não concluída) | Dashboard exibe "Atividade B — potencialmente impactada" | ⏳ |
| 3 | Verificar linguagem do alerta | Mensagem indica risco potencial, não certeza de atraso | ⏳ |

---

## CT09 — Replanejamento preservando linha de base

**Objetivo:** Verificar que a linha de base não é alterada ao replanejar.

| # | Passo | Resultado esperado | Resultado |
|---|---|---|---|
| 1 | Anotar as datas da linha de base | — | ⏳ |
| 2 | Usar "Replanejar datas" com novas datas + justificativa | Previsão atual atualizada; linha de base inalterada | ⏳ |
| 3 | Verificar histórico de alterações | Registro com datas anteriores, novas datas, data da alteração e justificativa | ⏳ |
| 4 | Na tela de detalhes, verificar exibição das datas | "Linha de base: [original]" e "Previsão atual: [revisada]" exibidos separadamente | ⏳ |

---

## CT10 — Alternância entre obras

**Objetivo:** Verificar que a alternância de obras não mistura dados.

| # | Passo | Resultado esperado | Resultado |
|---|---|---|---|
| 1 | Cadastrar duas obras com atividades distintas | — | ⏳ |
| 2 | Navegar da Obra 1 para a Obra 2 | Dashboard e Kanban exibem apenas atividades da Obra 2 | ⏳ |
| 3 | Retornar para a Obra 1 | Dados da Obra 1 restaurados corretamente | ⏳ |

---

## CT11 — Cadastro de despesas com validações

**Objetivo:** Verificar inclusão de despesas, campos obrigatórios e rejeição de valores negativos/zerados.

| # | Passo | Resultado esperado | Resultado |
|---|---|---|---|
| 1 | Acessar tela de Despesas e abrir "Nova Despesa" | Formulário com: Descrição, Categoria, Valor (R$), Data e Observação | ⏳ |
| 2 | Tentar salvar com valor negativo (-50.00) ou zerado (0.00) | Bloqueio com mensagem de erro; despesa não cadastrada | ⏳ |
| 3 | Tentar salvar sem descrição ou sem categoria | Mensagem de campo obrigatório; não permite salvar | ⏳ |
| 4 | Preencher descrição "Cimento CP-II", categoria "Material", valor "1200.00", data de hoje e salvar | Despesa adicionada à lista com sucesso | ⏳ |
| 5 | Recarregar a página (F5) | Despesa continua na lista com todos os dados persistidos | ⏳ |

---

## CT12 — Recálculo de orçamento, total gasto e alertas no Dashboard

**Objetivo:** Verificar que inclusões e alterações de despesas atualizam o saldo e disparam alertas visuais.

| # | Passo | Resultado esperado | Resultado |
|---|---|---|---|
| 1 | Cadastrar obra com Orçamento Previsto de R$ 100.000,00 | Dashboard exibe: Orçamento R$ 100k, Gasto R$ 0, Saldo R$ 100k (verde) | ⏳ |
| 2 | Cadastrar despesa de R$ 50.000,00 | Dashboard recalcula: Gasto R$ 50k, Saldo R$ 50k (sem alerta) | ⏳ |
| 3 | Cadastrar outra despesa de R$ 35.000,00 (Total gasto = R$ 85.000 = 85%) | Alerta visual amarelo de atenção ativado (consumo ≥ 80%) | ⏳ |
| 4 | Cadastrar despesa adicional de R$ 20.000,00 (Total gasto = R$ 105.000) | Saldo fica negativo (-R$ 5.000,00); destaque crítico em vermelho | ⏳ |
