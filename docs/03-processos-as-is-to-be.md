# 03 — Processos As-Is e To-Be

Este documento consolida o mapeamento do processo atual de gestão e acompanhamento de obras (**As-Is**), suas fragilidades, lacunas e implicações diretas para a concepção do processo futuro (**To-Be**) suportado pelo MVP.

---

# Parte 1: Processo Atual (As-Is)

## 1. Objetivo

Documentar como o planejamento e o acompanhamento da execução de uma obra residencial acontecem atualmente, identificando o fluxo de trabalho, as decisões diante de desvios e as lacunas que o MVP de Gestão de Obras poderá ajudar a resolver.

Este documento foi elaborado com base nas informações fornecidas durante o mapeamento. Detalhes não informados são indicados como lacunas, sem presumir respostas.

## 2. Contexto do processo atual

- **Planejamento:** registrado em planilha Excel.
- **Responsável por consolidar informações e decidir ações:** responsável pela obra (engenheiro/gestor).
- **Fontes de atualização:** visitas e conversas com a equipe, fotos e mensagens (WhatsApp), medições e planilhas.
- **Frequência de comparação entre planejado e realizado:** não existe uma frequência definida.
- **Atualização do Excel:** ocorre após a identificação de desvios.
- **Investigação de causas:** realizada por uma combinação de formas, sem procedimento único detalhado.
- **Registro de decisões corretivas:** causas, ações corretivas, responsáveis e prazos acordados não são registrados formalmente.
- **Verificação das ações:** realizada por visitas à obra e conversas com a equipe de execução.

## 3. Como o planejamento é elaborado e acompanhado

O planejamento inicial utiliza a experiência de obras anteriores. A partir dele, os valores de mão de obra são distribuídos por quinzenas até a data prevista para o encerramento.

O planejamento considera deixar aproximadamente 5% do saldo para o final. O significado exato desse saldo — financeiro, contratual ou de outra natureza — ainda precisa ser esclarecido.

O progresso das atividades também é avaliado com base na experiência de obras anteriores. A avaliação dos desvios considera o saldo combinado com a mão de obra, mas a fórmula exata utilizada para calcular ou identificar o atraso não foi especificada.

## 4. Etapas do processo As Is

| Etapa | Descrição do processo atual |
|---|---|
| 1. Planejamento inicial | Utilizar a experiência de obras anteriores para definir atividades, prazos e previsão de encerramento. |
| 2. Distribuição do planejamento | Distribuir os valores de mão de obra por quinzena e considerar aproximadamente 5% do saldo para o final. |
| 3. Acompanhamento da execução | Obter informações por visitas, conversas com a equipe, fotos, mensagens, medições e planilhas. |
| 4. Identificação de desvios | Identificar atrasos ou desvios por uma combinação de formas de acompanhamento. |
| 5. Atualização do Excel | Atualizar a planilha após identificar um desvio. |
| 6. Investigação da causa | Investigar a causa utilizando uma combinação de formas, ainda não detalhadas. |
| 7. Decisão corretiva | Avaliar negociação de prazo com fornecedor, antecipação de outra atividade ou aceitação do atraso com reprogramação. |
| 8. Reprogramação | Quando necessário, criar uma nova versão do arquivo com as novas datas. As datas originais permanecem em uma versão anterior. |
| 9. Verificação posterior | Verificar a execução por visitas à obra e conversas com a equipe. |
| 10. Continuidade do acompanhamento | Continuar acompanhando a execução da obra. |

> **Observação:** a ordem exata entre a atualização do Excel e a investigação da causa, assim como o registro formal da decisão, não foi confirmada. O fluxo abaixo é uma representação conceitual do processo informado.

## 5. Fluxo do processo As Is

```mermaid
flowchart TD
    A["Usar experiência de obras anteriores"]
    B["Definir planejamento inicial e previsão de encerramento"]
    C["Distribuir valores de mão de obra por quinzena"]
    D["Considerar aproximadamente 5% do saldo para o final"]
    E["Acompanhar a execução por visitas, conversas, fotos, mensagens, medições e planilhas"]
    F["Avaliar andamento com base na experiência, no saldo e na mão de obra"]
    G{"Foi identificado um desvio?"}
    H["Atualizar o Excel após identificar o desvio"]
    I["Investigar a causa"]
    J["Responsável pela obra avalia alternativas"]
    K["Negociar prazo com fornecedor"]
    L["Estudar antecipação de outra atividade"]
    M["Assumir o atraso e reprogramar"]
    N["Salvar nova versão do cronograma"]
    O["Verificar a execução em visitas e conversas"]
    P["Continuar o acompanhamento"]

    A --> B --> C --> D --> E --> F --> G
    G -- "Não" --> P
    G -- "Sim" --> H --> I --> J
    J --> K
    J --> L
    J --> M
    K --> O
    L --> O
    M --> N --> O
    O --> P
    P --> E
```

## 6. Dependências e exemplos observados na obra

As relações entre atividades são detalhadas principalmente pelo conhecimento do responsável. A planilha contém uma visão mais macro das dependências.

### 6.1 Esquadrias
**Sequência observada:** requadro do vão → medição final → fabricação das esquadrias → instalação.

O fornecedor precisa das medidas finais do vão após o requadro para produzir as peças. Um atraso nessa preparação pode postergar a medição, a fabricação e a instalação.

### 6.2 Pias, bancadas e pisos de escada
**Sequência observada:** preparação do local e medidas finais → produção → instalação.

A produção costuma ocorrer somente depois de obter as medidas finais do local, e o prazo de produção normalmente é longo. Ainda não foi confirmado como a contratação e a programação da medição são previstas no cronograma.

### 6.3 Telhado, fechamento das esquadrias e gesso
**Condição observada:** conclusão do telhado e fechamento das esquadrias → proteção contra chuva → aplicação do gesso.

O gesso não deve ficar exposto à umidade após a aplicação. Sem os fechamentos necessários, a execução pode precisar aguardar para evitar exposição à chuva.

Esses exemplos indicam a importância de representar no MVP as dependências entre atividades e, quando aplicável, as condições necessárias para liberar uma próxima etapa. Não foi informado se essas dependências já estão registradas detalhadamente no Excel.

## 7. Principais fragilidades e oportunidades de melhoria

1. **Conhecimento concentrado no responsável:** parte importante da estimativa de progresso e das dependências depende da experiência individual.
2. **Progresso físico e financeiro pouco diferenciados:** o acompanhamento utiliza saldo e mão de obra, mas não foi esclarecido como o avanço físico é comparado ao gasto financeiro.
3. **Histórico de mudanças distribuído entre arquivos:** as datas originais ficam em versões anteriores do Excel, e as novas datas são registradas em novas versões.
4. **Ausência de registro formal de ações corretivas:** causas, ações, responsáveis e prazos acordados não são registrados atualmente.
5. **Impactos de dependências exigem análise manual:** as dependências detalhadas ficam principalmente no conhecimento do responsável, enquanto a planilha oferece uma visão macro.
6. **Frequência de comparação não definida:** não existe uma periodicidade estabelecida para comparar o planejado com o realizado.

## 8. Lacunas que permanecem

| Lacuna | Informação ainda necessária |
|---|---|
| Frequência de acompanhamento | Não há frequência definida para comparar planejado e realizado, embora existam visitas e conversas. |
| Registro do progresso | Não foi especificado se o progresso é registrado em percentual por atividade nem como essa estimativa é calculada. |
| Cálculo de desvios | A lógica geral considera saldo e mão de obra, mas a fórmula exata não foi informada. |
| Dependências | Não foi detalhado quais dependências estão na planilha e quais permanecem apenas no conhecimento do responsável. |
| Reprogramação | As datas originais ficam em uma versão anterior; não foi informado se existe uma linha de base formal dentro da planilha. |
| Registro de decisões | Não há registro formal atual de causas, ações corretivas, responsáveis e prazos acordados. |
| Verificação da solução | A verificação ocorre em visitas e conversas, mas não foi descrito um critério formal de encerramento da ação corretiva. |
| Reserva de 5% | É necessário esclarecer a que tipo de saldo se refere essa reserva. |

## 9. Implicações para o MVP

A primeira versão do MVP deve priorizar:
- Registro de atividades, datas previstas, progresso realizado e status.
- Comparação entre progresso planejado e realizado na mesma data de referência.
- Cadastro de dependências e indicação das atividades potencialmente impactadas por atrasos.
- Preservação das datas originais e registro das reprogramações (linha de base).
- Registro simples da causa do desvio, ação corretiva, responsável e prazo acordado.
- Painel com indicadores de atraso, atividades pendentes e próximas entregas.

---

# Parte 2: Processo Futuro (To-Be)

## 1. Objetivo

Definir o processo futuro de acompanhamento de etapas, progresso e atrasos de uma obra residencial, estabelecendo regras para atualização das informações, identificação de desvios, alertas, replanejamento e controle da reserva financeira dos serviços contratados.

O MVP prioriza a identificação de atrasos e a visualização de atividades sucessoras potencialmente impactadas. Não pretende, nesta versão, automatizar o cálculo do caminho crítico nem garantir que uma atividade sucessora atrasará apenas porque sua predecessora está atrasada.

## 2. Processo To-Be proposto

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

A referência de aproximadamente 5% identificada no processo As-Is não será transformada em percentual padrão obrigatório do sistema. A regra To-Be é a configuração manual por serviço, com liberação condicionada ao aceite.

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

---

## 12. Interação do quadro de atividades — estilo Trello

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
