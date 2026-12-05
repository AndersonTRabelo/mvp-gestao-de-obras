# Dia 5 — Modelo de Dados do MVP de Gestão de Obras

## 1. Objetivo

Definir as principais entidades e relações necessárias para a primeira versão funcional do MVP, priorizando acompanhamento de atividades, progresso, atrasos, dependências e ações corretivas.

## 2. Limites do MVP

### Incluído na primeira versão
- Cadastro da obra e suas configurações.
- Cadastro de atividades e planejamento.
- Registro de dependências entre atividades.
- Atualizações periódicas do progresso.
- Curva planejada de progresso no modelo híbrido.
- Preservação da linha de base e histórico de alterações de datas.
- Registro de ações corretivas.
- Cálculo de alertas a partir dos dados e configurações cadastrados.

### Fora da primeira versão — evolução futura
- Cadastro e gestão de contratos.
- Controle de reservas financeiras por serviço.
- Fluxo de aceite e liberação de reservas.

As regras discutidas para reservas financeiras permanecem como referência para uma versão futura: a reserva será definida por serviço contratado, calculada sobre o valor total contratado e liberada somente após o aceite do responsável pela obra. Não implementar esse fluxo no MVP inicial.

## 3. Entidades propostas

| Entidade | Finalidade | Campos iniciais sugeridos |
|---|---|---|
| Obra | Representar o projeto de construção | id, nome, endereço (opcional), data de início, data prevista de término, antecedência de alerta, tolerância de desvio |
| Atividade | Representar uma etapa ou serviço a executar | id, obra_id, nome, descrição (opcional), responsável, data de início da linha de base, data de término da linha de base, início previsto atual, término previsto atual, status (padrão: Em Fila) |
| Dependência | Representar a relação entre atividades | id, atividade_predecessora_id, atividade_sucessora_id, tipo de dependência |
| Atualização de progresso | Manter histórico do avanço informado | id, atividade_id, data da atualização, percentual realizado, observação (opcional), registrado_por |
| Ponto da curva planejada | Permitir a curva híbrida | id, atividade_id, data de referência, percentual planejado, origem do valor (padrão linear ou ajuste manual) |
| Histórico de alterações | Preservar alterações de planejamento | id, atividade_id, data da alteração, datas anteriores, novas datas, justificativa (quando aplicável) |
| Ação corretiva | Registrar resposta a desvios | id, atividade_id, causa, ação definida, responsável, prazo, status e resultado (opcional) |

Os campos são uma proposta inicial para validação, não um esquema técnico definitivo.

## 4. Regras de modelagem

1. **Linha de base separada da previsão atual:** as datas originais não podem ser sobrescritas durante um replanejamento.
2. **Histórico de alterações:** registrar a data da alteração, datas anteriores e novas, além da justificativa quando aplicável.
3. **Histórico de progresso:** cada atualização gera um novo registro, em vez de substituir o registro anterior.
4. **Atualização semanal:** o responsável pela obra consolida e atualiza o progresso semanalmente.
5. **Curva híbrida:** usar uma curva linear como padrão e permitir ajustes manuais para atividades que não evoluem linearmente.
6. **Tolerância configurável:** alertar quando o progresso realizado ficar abaixo do planejado além da tolerância configurada para a obra.
7. **Antecedência configurável:** o usuário define com quantos dias de antecedência o alerta de início próximo deve aparecer.
8. **Dependências e risco:** sinalizar sucessoras potencialmente impactadas, sem afirmar automaticamente que todas sofrerão atraso.
9. **Alertas calculados:** na primeira versão, calcular alertas a partir das datas, progresso, dependências e configurações, sem exigir uma entidade própria de alertas.
10. **Status inicial:** toda atividade recém-criada começa com o status **Em Fila**.
11. **Status da atividade:** usar os status **Em Fila**, **Em Preparação**, **Em andamento**, **Bloqueada**, **Concluída** e **Cancelada**.
12. **Atraso é um alerta, não um status:** uma atividade pode estar Em andamento ou Bloqueada e, ao mesmo tempo, estar atrasada segundo as datas planejadas.
13. **Justificativa obrigatória:** ao alterar o status de uma atividade para **Bloqueada** ou **Cancelada**, o sistema deverá solicitar uma justificativa e registrá-la no histórico da atividade.
14. **Escopo financeiro:** contratos e reservas não fazem parte da primeira versão funcional.

## 5. Relacionamentos conceituais

- Uma obra possui muitas atividades.
- Uma atividade pode ter muitas atualizações de progresso.
- Uma atividade pode ter vários pontos na curva planejada.
- Uma atividade pode ter vários registros de histórico de alterações.
- Uma atividade pode ter várias ações corretivas.
- Uma atividade pode depender de outras atividades e ser predecessora de outras; essa relação é representada pela entidade Dependência.

## 6. Status das atividades

| Status | Significado proposto |
|---|---|
| Em Fila | Status atribuído automaticamente quando a atividade é criada; aguarda preparação ou início do trabalho. |
| Em Preparação | A atividade está sendo preparada, por exemplo, com organização de equipe, materiais, informações ou pré-requisitos. |
| Em andamento | A execução da atividade já começou e ainda não foi concluída. |
| Bloqueada | A atividade não pode avançar temporariamente por um impedimento, como falta de material, equipe ou pré-requisito. |
| Concluída | A execução foi finalizada. |
| Cancelada | A atividade deixou de ser executada conforme o planejamento. |

**Regra importante:** “Atrasada” não será um status selecionado manualmente. Será um alerta calculado com base nas datas e nos dados de progresso; portanto, uma atividade pode estar, por exemplo, **Em andamento** e **Atrasada**, ou **Bloqueada** e **Atrasada**.

**Justificativa obrigatória:** ao selecionar **Bloqueada** ou **Cancelada**, o sistema deverá solicitar uma justificativa antes de salvar a alteração. A justificativa ficará registrada no histórico da atividade.

### Interação do quadro de atividades (estilo Trello)

- O usuário poderá alterar o status de uma atividade de duas formas: arrastando o cartão para outra coluna ou selecionando o status em um menu no cartão.
- Cada status terá sua própria coluna, incluindo **Bloqueada**.
- Toda atividade recém-criada terá o status inicial **Em Fila**.
- Ao mover uma atividade para **Bloqueada** ou **Cancelada**, o sistema deverá solicitar uma justificativa obrigatória antes de confirmar a alteração.
- A mudança confirmada deverá registrar no histórico: status anterior, novo status, data/hora da alteração e justificativa quando exigida.
- Se a justificativa não for informada, a mudança para **Bloqueada** ou **Cancelada** não será salva.
- O alerta **Atrasada** será calculado independentemente do status e não será uma coluna/status operacional.

## 7. Alertas previstos

- Atividade atrasada.
- Progresso abaixo do planejado, respeitando a tolerância configurada.
- Atividades sucessoras potencialmente impactadas por dependências.
- Atividade próxima do início sem pré-requisitos atendidos.

Os alertas devem usar os dados registrados e exibir a data da última atualização de progresso, para que o usuário avalie a atualidade da informação.

## 8. Decisões ainda a validar na modelagem

- Quais transições entre os status serão permitidas e como registrar no histórico a justificativa obrigatória ao marcar uma atividade como Bloqueada ou Cancelada.
- Se o responsável será cadastrado como usuário do sistema ou armazenado inicialmente como nome/texto.
- Como tratar atividades concluídas, canceladas ou reabertas.
- Como representar atividades com início ou término real.
- Qual será o valor padrão inicial da tolerância, mantendo a possibilidade de configuração.
- Se será necessário armazenar histórico de alertas em uma versão posterior.

## 9. Próxima etapa

Validar os campos e relacionamentos, depois produzir um diagrama de entidades e relacionamentos (ERD) antes de avançar para a implementação.
