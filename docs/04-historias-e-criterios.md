# 04 — Histórias de Usuário e Critérios de Aceite

Este documento define as histórias de usuário e os critérios de aceite do MVP de Gestão de Obras, alinhados ao processo To-Be (v2) e ao modelo de dados (v3).

---

## US01 — Cadastrar obra e configurações

**Como** responsável pela obra,
**quero** cadastrar uma obra com suas configurações iniciais,
**para que** o sistema possa calcular alertas e organizar o acompanhamento com os parâmetros corretos para aquela obra.

**Critérios de aceite:**
- [ ] Permitir cadastrar nome da obra, endereço (opcional), data de início e data prevista de término.
- [ ] Permitir definir a antecedência (em dias) do alerta de atividade próxima do início.
- [ ] Permitir definir a tolerância de desvio de progresso (em pontos percentuais) que dispara o alerta.
- [ ] Toda obra recém-criada fica disponível para seleção na lista de obras.

---

## US02 — Cadastrar atividades e planejamento

**Como** responsável pela obra,
**quero** cadastrar as atividades com datas planejadas e informações de planejamento,
**para que** o sistema possa acompanhar o progresso e calcular desvios.

**Critérios de aceite:**
- [ ] Permitir cadastrar nome, descrição (opcional), responsável, data de início e data de término planejadas.
- [ ] Toda atividade recém-criada recebe automaticamente o status **Em Fila**.
- [ ] As datas informadas no cadastro são salvas como linha de base e não podem ser sobrescritas durante um replanejamento.
- [ ] A data de início prevista atual e a data de término prevista atual são armazenadas separadamente da linha de base.

---

## US03 — Registrar dependências entre atividades

**Como** responsável pela obra,
**quero** indicar que uma atividade depende de outra,
**para que** o sistema possa sinalizar atividades sucessoras potencialmente impactadas quando uma predecessora atrasar.

**Critérios de aceite:**
- [ ] Permitir vincular uma atividade predecessora a uma atividade sucessora.
- [ ] Permitir que uma atividade não tenha predecessoras (execução independente ou paralela).
- [ ] Exibir as relações de dependência registradas.
- [ ] Quando uma predecessora estiver atrasada, o sistema sinaliza as sucessoras como potencialmente impactadas — sem afirmar automaticamente que todas atrasarão.

---

## US04 — Atualizar progresso da atividade

**Como** responsável pela obra,
**quero** registrar semanalmente o percentual realizado de cada atividade,
**para que** o sistema possa comparar com o progresso planejado e calcular desvios.

**Critérios de aceite:**
- [ ] Permitir registrar o percentual realizado de uma atividade com data e observação opcional.
- [ ] Cada registro gera um novo histórico de progresso, sem substituir registros anteriores.
- [ ] O sistema exibe a data da última atualização de progresso de cada atividade.
- [ ] O sistema compara o percentual realizado com o percentual planejado para a data de referência.

---

## US05 — Visualizar curva de progresso planejado

**Como** responsável pela obra,
**quero** que o sistema calcule e exiba o progresso planejado ao longo do tempo,
**para que** eu possa comparar com o realizado e identificar desvios.

**Critérios de aceite:**
- [ ] O sistema calcula por padrão uma curva linear proporcional à duração da atividade (modelo padrão).
- [ ] O usuário pode ajustar manualmente o percentual planejado em datas específicas (modelo híbrido).
- [ ] O sistema registra a origem de cada ponto da curva: padrão linear ou ajuste manual.
- [ ] A curva é exibida graficamente para acompanhamento visual do progresso.

---

## US06 — Gerenciar status das atividades no quadro Kanban

**Como** responsável pela obra,
**quero** mover atividades entre colunas de status no quadro visual,
**para que** o estado atual de cada atividade fique visível e organizado.

**Critérios de aceite:**
- [ ] O quadro exibe colunas para os status: **Em Fila**, **Em Preparação**, **Em andamento**, **Bloqueada**, **Concluída** e **Cancelada**.
- [ ] O usuário pode alterar o status arrastando o cartão para outra coluna ou selecionando o status no menu do cartão.
- [ ] Ao mover uma atividade para **Bloqueada** ou **Cancelada**, o sistema solicita uma justificativa obrigatória antes de confirmar.
- [ ] Se a justificativa não for informada, a mudança para **Bloqueada** ou **Cancelada** não é salva.
- [ ] Cada alteração confirmada registra no histórico: status anterior, novo status, data/hora e justificativa quando exigida.
- [ ] **Atrasada** não é um status nem uma coluna; é um alerta calculado, exibido independentemente do status atual.
- [ ] A mudança de status não altera as datas da linha de base nem as datas previstas atuais.

---

## US07 — Visualizar alertas no painel

**Como** responsável pela obra,
**quero** visualizar no painel os alertas de desvio e risco,
**para que** eu possa identificar rapidamente onde é necessário agir.

**Critérios de aceite:**
- [ ] Exibir alerta de **atividade atrasada**: data planejada ultrapassada e atividade não concluída.
- [ ] Exibir alerta de **progresso abaixo do planejado**: percentual realizado abaixo do planejado além da tolerância configurada.
- [ ] Exibir alerta de **dependência potencialmente impactada**: predecessora atrasada com sucessoras cadastradas.
- [ ] Exibir alerta de **atividade próxima do início sem pré-requisitos atendidos**: dentro da janela de antecedência configurada.
- [ ] Os alertas exibem a data da última atualização de progresso para apoiar a avaliação da atualidade da informação.

---

## US08 — Registrar ação corretiva

**Como** responsável pela obra,
**quero** registrar ações corretivas para os desvios identificados,
**para que** fique documentado o que foi decidido, quem é responsável e qual é o prazo.

**Critérios de aceite:**
- [ ] Permitir registrar causa, ação definida, responsável, prazo e status da ação corretiva vinculada a uma atividade.
- [ ] Permitir registrar o resultado da ação corretiva (opcional).
- [ ] Uma atividade pode ter várias ações corretivas registradas.

---

## US09 — Replanejar atividade preservando a linha de base

**Como** responsável pela obra,
**quero** registrar novas datas previstas para uma atividade,
**para que** o histórico das alterações fique preservado sem perder as datas originais.

**Critérios de aceite:**
- [ ] Permitir registrar novas datas previstas (início e término) sem sobrescrever a linha de base.
- [ ] O sistema registra no histórico de alterações: data da alteração, datas anteriores, novas datas e justificativa quando aplicável.
- [ ] O painel distingue claramente o planejamento original (linha de base) da previsão revisada.
- [ ] Uma atividade pode ter vários registros de histórico de alterações.

---

## US10 — Selecionar e alternar entre obras

**Como** responsável por mais de uma obra,
**quero** selecionar e alternar entre obras cadastradas,
**para que** eu possa acompanhar cada obra individualmente no mesmo sistema.

**Critérios de aceite:**
- [ ] Listar as obras cadastradas.
- [ ] Permitir selecionar uma obra e visualizar seus dados no painel.
- [ ] A alternância entre obras não mistura dados de obras diferentes.

---

## US11 — Cadastrar despesas e gerenciar orçamento

**Como** responsável pela obra,  
**quero** cadastrar o orçamento previsto e lançar despesas realizadas por categoria,  
**para que** eu possa acompanhar o custo real da obra e evitar desvios financeiros.

**Critérios de aceite:**
- [ ] Permitir definir e editar o orçamento previsto total da obra.
- [ ] Permitir cadastrar despesas com descrição, categoria (Material, Mão de Obra, Equipamento, Taxas, Outros), valor em R$ e data da despesa.
- [ ] Bloquear cadastros com valores negativos ou zerados (valor deve ser > 0).
- [ ] Validar obrigatoriedade de descrição, categoria, valor e data antes de salvar.
- [ ] Listar as despesas cadastradas com opção de excluir e editar.

---

## US12 — Acompanhar saldo orçamentário no painel

**Como** responsável pela obra,  
**quero** visualizar no Dashboard o orçamento previsto, o total gasto e o saldo disponível,  
**para que** eu saiba rapidamente se a obra está dentro do limite financeiro e identifique risco de estouro.

**Critérios de aceite:**
- [ ] Exibir no Dashboard: Orçamento Previsto, Total Gasto (soma das despesas) e Saldo Restante (`Orçamento - Gasto`).
- [ ] Atualizar os indicadores imediatamente após a inclusão, edição ou exclusão de qualquer despesa.
- [ ] Destacar visualmente com alerta de atenção quando o gasto atingir 80% do orçamento previsto.
- [ ] Destacar visualmente com alerta crítico quando o saldo for negativo (gasto > 100% do orçamento).

---

## US13 — Autenticação e Cadastro de Usuários

**Como** usuário do sistema,  
**quero** criar uma conta com e-mail e senha e realizar login,  
**para que** meus dados fiquem protegidos e apenas pessoas autorizadas acessem as obras.

**Critérios de aceite:**
- [ ] Disponibilizar tela com abas para Login e Cadastro.
- [ ] Validar e-mail e senha mínima de 6 caracteres.
- [ ] Redirecionar usuários não autenticados para a tela de login.
- [ ] Manter a sessão ativa e permitir logout seguro a qualquer momento.

---

## US14 — Compartilhar Obra com Outros Usuários (RBAC)

**Como** criador/proprietário da obra,  
**quero** compartilhar o acesso da minha obra com outros usuários cadastrados definindo se serão leitores ou editores,  
**para que** minha equipe, parceiros ou clientes possam acompanhar ou atualizar o projeto de forma controlada.

**Critérios de aceite:**
- [ ] Permitir ao criador convidar usuários pelo e-mail com seleção de papel: "Somente Leitor" ou "Leitor e Editor".
- [ ] Usuários com papel "Somente Leitor" têm acesso visual a todas as telas, mas os botões de criação, edição, exclusão e drag-and-drop são desabilitados.
- [ ] Usuários com papel "Leitor e Editor" podem criar/editar despesas, atividades e medições.
- [ ] Listar membros que possuem acesso à obra com opção para o criador alterar o papel ou revogar o acesso.

---

## US15 — Orçamento por Etapas da PLS e Criação com Modelo Padronizado

**Como** gestor da obra,  
**quero** detalhar o orçamento previsto pelas 20 macroetapas oficiais da tabela PLS da Caixa e gerar as etapas automaticamente,  
**para que** o planejamento orçamentário e físico siga o padrão oficial de habitação unifamiliar.

**Critérios de aceite:**
- [ ] Disponibilizar grade de preenchimento com as 20 macroetapas da PLS da Caixa no cadastro da obra.
- [ ] Calcular automaticamente o Orçamento Previsto Total como a soma dos valores informados nas etapas.
- [ ] Opção de checkbox para criar a obra já pré-carregada com as 20 macroetapas oficiais como atividades "Em Fila".

---

## US16 — Visualizar Evolução da Obra com "Casa em Construção"

**Como** gestor ou cliente da obra,  
**quero** visualizar uma ilustração de uma "Casa em Construção" sincronizada com o progresso físico e ver o avanço individual de cada etapa,  
**para que** o estágio atual da obra seja compreendido de imediato de forma visual e intuitiva.

**Critérios de aceite:**
- [ ] Ilustração visual/esquemática de uma residência cujas camadas (fundação, estrutura/paredes, cobertura, instalações, acabamentos) se completam de acordo com a faixa percentual global da obra.
- [ ] Exibir o percentual global de evolução em destaque.
- [ ] Painel lateral ou inferior com a barra de progresso (0 a 100%) individual de cada etapa da obra.

---

## US17 — Comparativo de Gastos por Categoria vs. Orçado

**Como** gestor da obra,  
**quero** visualizar no Dashboard o valor orçado em comparação com o valor realizado por categoria de despesa,  
**para que** eu saiba exatamente quanto do orçamento de cada categoria foi consumido.

**Critérios de aceite:**
- [ ] Exibir comparativo visual de barras para cada categoria (Material, Mão de Obra, Equipamento, Taxas, Outros): Orçado vs. Gasto Realizado.
- [ ] Exibir o percentual consumido com coloração indicativa (verde < 80%, amarelo 80%-100%, vermelho > 100%).

---

## US18 — Quadro Kanban com Leiaute Blindado, Cores por Status e Indicador Intuitivo

**Como** responsável pelo canteiro,  
**quero** visualizar os cartões do Kanban com cores claras por status, sem quebra ou vazamento de texto, e com um medidor intuitivo de planejado vs. realizado,  
**para que** a gestão visual do fluxo diário seja rápida, limpa e legível.

**Critérios de aceite:**
- [ ] Cartões com altura/largura calibradas e `line-clamp` para não estourar texto nem quebrar o layout.
- [ ] Borda e tonalidade lateral correspondente ao status da coluna (Em Fila, Em Preparação, Em andamento, Bloqueada, Concluída, Cancelada).
- [ ] Mini gráfico dual ou medidor claro e legível comparando % Planejado vs. % Realizado com badge informativo do desvio no próprio cartão.

---

## US19 — Detalhar Despesas com Insumos, Pagamento e Exportação para Excel

**Como** gestor financeiro da obra,  
**quero** registrar unidade de medida e quantidade de materiais, controlar o status e forma de pagamento, e exportar as despesas para Excel,  
**para que** eu tenha auditoria rigorosa de contas a pagar/pagas e consiga integrar os dados em planilhas externas.

**Critérios de aceite:**
- [ ] Exibir campos de quantidade e unidade de medida quando a despesa for da categoria "Material".
- [ ] Flag de controle: despesa Paga ou Pendente.
- [ ] Seleção da forma de pagamento (PIX, Boleto, Cartão, TED, Dinheiro).
- [ ] Se pendente, registrar data de débito/vencimento e condição (à vista ou parcelado com quantidade de parcelas).
- [ ] Botão "Exportar para Excel" na tela de despesas que gera planilha (.xlsx / .csv) completa com filtros e colunas formatadas.
