# Dia 4 — Mapeamento do Processo To Be

## 1. Objetivo

Definir o processo futuro de acompanhamento de etapas, progresso e atrasos de uma obra residencial, estabelecendo regras para atualização das informações, identificação de desvios, alertas, replanejamento e controle da reserva financeira dos serviços contratados.

O MVP prioriza a identificação de atrasos e a visualização de atividades sucessoras potencialmente impactadas. Não pretende, nesta versão, automatizar o cálculo do caminho crítico nem garantir que uma atividade sucessora atrasará apenas porque sua predecessora está atrasada.

## 2. Processo To Be proposto

1. **Cadastrar a obra e o planejamento inicial:** registrar atividades, datas planejadas, dependências e pré-requisitos relevantes.
2. **Preservar a linha de base:** guardar as datas originais do planejamento para comparação futura.
3. **Atualizar o progresso semanalmente:** o responsável pela obra consolida as informações e atualiza o percentual realizado de cada atividade.
4. **Calcular e comparar:** o sistema compara o progresso realizado com o progresso planejado para a data de referência.
5. **Exibir alertas:** o painel apresenta atividades atrasadas, progresso abaixo do planejado, sucessoras potencialmente impactadas e atividades próximas do início sem pré-requisitos atendidos.
6. **Investigar os desvios:** o responsável verifica a situação na obra e conversa com a equipe ou fornecedores, quando necessário.
7. **Definir ações corretivas:** registrar a ação, o responsável e o prazo, quando aplicável.
8. **Replanejar quando necessário:** registrar novas datas previstas sem apagar a linha de base, mantendo o histórico das alterações.
9. **Verificar os resultados:** acompanhar a execução e repetir o ciclo de atualização.

## 3. Regras de negócio

| ID | Regra |
|---|---|
| RN01 | A atualização do progresso será semanal. |
| RN02 | O responsável pela obra consolidará as informações e atualizará o progresso das atividades. |
| RN03 | Na primeira versão, o progresso físico será informado manualmente em percentual. A apuração por quantidades fica para uma versão futura. |
| RN04 | O planejamento original será preservado como linha de base. Novas datas serão registradas como previsão revisada. |
| RN05 | O painel deverá sinalizar: atividade atrasada; progresso abaixo do planejado; dependência potencialmente impactada; atividade próxima do início sem pré-requisitos atendidos. |
| RN06 | Os alertas serão calculados com base nas datas e nos dados registrados, inclusive entre atualizações semanais. |
| RN07 | O sistema exibirá a data da última atualização do progresso de cada atividade. |
| RN08 | Cada atividade terá uma curva de progresso planejado para permitir comparação com o percentual realizado. O modelo será híbrido: curva linear como padrão, com possibilidade de ajuste manual. |
| RN09 | A tolerância para o alerta de progresso abaixo do planejado será configurável pelo usuário. Se a diferença desfavorável ultrapassar a tolerância definida, o alerta será exibido. O valor padrão inicial deverá ser definido na implementação. |
| RN10 | Para cada serviço contratado, o usuário poderá definir manualmente uma reserva financeira calculada sobre o valor total contratado. A reserva somente poderá ser liberada após o aceite do responsável pela obra. |
| RN11 | O prazo de antecedência do alerta de atividade próxima do início será configurável pelo usuário. |
| RN12 | Quando uma predecessora estiver atrasada, o sistema indicará as atividades sucessoras potencialmente impactadas, sem afirmar automaticamente que todas atrasarão. |
| RN13 | O histórico de replanejamento registrará a data da alteração, as datas anteriores e as novas datas, além da justificativa quando aplicável. |

## 4. Curva de progresso planejado

O MVP adotará um modelo híbrido:

- **Padrão linear:** o sistema distribui o progresso planejado proporcionalmente à duração da atividade.
- **Ajuste manual:** o usuário poderá ajustar o progresso planejado em datas específicas para atividades cuja evolução não seja linear.
- **Comparação:** o percentual realizado será comparado com o percentual planejado para a data considerada.
- **Limitação:** a curva é uma referência de acompanhamento e não garante que o trabalho físico evolua de forma proporcional ao tempo.

## 5. Alertas e dependências

O painel deverá contemplar:

- **Atividade atrasada:** a data planejada foi ultrapassada e a atividade não está concluída, conforme os dados registrados.
- **Progresso abaixo do planejado:** o percentual realizado está abaixo do planejado além da tolerância configurada.
- **Dependência potencialmente impactada:** uma predecessora atrasada pode afetar uma ou mais sucessoras cadastradas. O sistema apresenta risco potencial, não uma certeza de atraso.
- **Atividade próxima do início sem pré-requisitos atendidos:** a atividade está dentro da janela de antecedência configurada e ainda há pré-requisitos não atendidos.

Os alertas dependem da qualidade e da atualidade dos dados informados. A data da última atualização do progresso deve permanecer visível para apoiar a interpretação dos indicadores.

## 6. Replanejamento e histórico

Quando houver necessidade de replanejar:

1. manter as datas da linha de base;
2. registrar as novas datas previstas;
3. registrar a data da alteração;
4. manter as datas anteriores e novas;
5. registrar a justificativa quando aplicável.

O painel e os registros deverão distinguir o planejamento original da previsão revisada.

## 7. Reserva financeira por serviço contratado

A reserva será configurada manualmente para cada serviço contratado. Sua base de cálculo será o valor total contratado, e o percentual ou valor reservado será definido pelo usuário para aquele serviço.

A reserva somente poderá ser liberada após o aceite do responsável pela obra. A liberação da reserva não significa, por si só, que o pagamento foi realizado; o registro de pagamento é um evento distinto, caso venha a integrar o escopo do produto.

A referência de aproximadamente 5% identificada no processo As Is não será transformada em percentual padrão obrigatório do sistema. A regra To Be é a configuração manual por serviço, com liberação condicionada ao aceite.

## 8. Responsabilidades e decisões

- **Responsável pela obra:** consolida informações, atualiza o progresso, avalia alertas, decide ações corretivas, revisa previsões e dá o aceite para liberação da reserva do serviço.
- **Sistema:** compara dados planejados e realizados, apresenta alertas, preserva a linha de base e registra o histórico de alterações.
- **Usuário configurador da obra:** define a antecedência dos alertas, a tolerância de desvio e a reserva de cada serviço contratado.

## 9. Fora do escopo da primeira versão

- Cálculo automático do caminho crítico.
- Garantir que todas as sucessoras de uma predecessora atrasada também atrasarão.
- Apuração do progresso físico por quantidades medidas; prevista para versão futura.
- Tratar a reserva como regra fixa e automática de 5% para todos os serviços.

## 10. Pontos para detalhamento na etapa de requisitos e implementação

1. Definir o valor padrão inicial da tolerância de progresso, mantendo-a configurável.
2. Definir como a curva linear será calculada em situações de calendário, dias não úteis e atividades com duração zero ou alterada.
3. Detalhar os estados possíveis dos pré-requisitos e como o usuário registra seu atendimento.
4. Definir os campos e o fluxo de aprovação para o aceite e a liberação da reserva.
5. Definir se a ação corretiva terá campos obrigatórios para causa, responsável e prazo.

## 11. Critério geral de sucesso do processo

O responsável pela obra consegue atualizar semanalmente o progresso, identificar desvios e riscos de dependência, entender quais atividades podem ser afetadas, registrar ações corretivas e replanejar sem perder o histórico nem as datas originais.


## Interação do quadro de atividades — estilo Trello

O MVP terá um quadro visual com uma coluna para cada status operacional:

- **Em Fila**
- **Em Preparação**
- **Em andamento**
- **Bloqueada**
- **Concluída**
- **Cancelada**

### Regras de interação

1. Toda atividade nova será criada automaticamente com status **Em Fila**.
2. O usuário poderá mudar o status arrastando o cartão para outra coluna ou escolhendo o novo status em um menu do próprio cartão.
3. A coluna **Bloqueada** será própria, para tornar impedimentos visíveis no quadro.
4. Ao tentar mover uma atividade para **Bloqueada** ou **Cancelada**, o sistema abrirá uma solicitação de justificativa obrigatória. A alteração só será confirmada após o preenchimento.
5. Cada alteração confirmada será registrada no histórico da atividade com status anterior, novo status, data/hora e justificativa quando aplicável.
6. **Atrasada** não será um status nem uma coluna; será um alerta calculado com base nas datas e no progresso, independente do status atual.
7. A mudança de status não altera automaticamente as datas de linha de base nem as datas previstas atuais. Replanejamento de datas será uma ação separada e deverá preservar a linha de base.
