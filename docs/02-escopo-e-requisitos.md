# Gestão de Obras — Escopo e Requisitos do MVP

## 1. Objetivo do MVP

Desenvolver uma aplicação de apoio ao engenheiro ou gestor de obras residenciais de 150 a 350 m², de padrão médio a alto padrão de acabamento, para acompanhar etapas, prazos e desvios de execução em um painel centralizado. O engenheiro pode ter mais de uma obra para acompanhar, portanto a aplicação deve permitir que ele possa alternar entre obras para acompanhar cada uma individualmente.

O MVP prioriza o acompanhamento de etapas e atrasos. Orçamento e suprimentos podem ser considerados informações complementares, mas não devem ampliar excessivamente a primeira versão.

## 2. Usuário principal

**Engenheiro ou gestor da obra.**

O usuário principal é o engenheiro ou gestor da obra, que precisa acompanhar o andamento das atividades, gerenciar prazos e custos, e tomar decisões para corrigir desvios do planejamento.

## 3. Escopo funcional inicial

### 3.1 Cronograma e atividades

- Disponibilizar modelo inicial de etapas baseado na tabela oficial da pasta PLS da Caixa Econômica Federal (20 macroetapas padronizadas).
- Permitir editar, excluir e adicionar atividades ao modelo.
- Permitir cadastrar atividades manualmente.
- Registrar nome da atividade, duração planejada, datas planejadas de início e término (linha de base), status e percentual de avanço.
- Toda atividade recém-criada recebe automaticamente o status **Em Fila**.
- Os status operacionais são: **Em Fila**, **Em Preparação**, **Em andamento**, **Bloqueada**, **Concluída** e **Cancelada**.
- Cartões do Kanban com cores dinâmicas conforme o status, layout ajustado sem vazamentos e indicador visual intuitivo de Planejado vs. Realizado.
- **Atrasada** não é um status; é um alerta calculado exibido independentemente do status atual.
- Permitir atualizar a situação da atividade durante a execução.

> *O modelo inicial é uma referência editável, baseada na lista oficial da PLS, adaptável a cada obra.*

### 3.2 Dependências entre atividades

- Permitir indicar que uma atividade depende da conclusão de outra.
- Permitir atividades sem dependências, possibilitando execução paralela quando apropriado.
- Exibir as relações entre atividades.
- Indicar quais atividades seguintes podem ser afetadas quando uma predecessora apresenta atraso.

> *Limitação da primeira versão: não calcular automaticamente o caminho crítico nem garantir a otimização do cronograma. Esses recursos dependem de regras e validações adicionais.*

### 3.3 Acompanhamento de prazos

- Comparar a data planejada de término com a data de referência e o status registrado.
- Identificar atividades cujo prazo planejado já venceu e que ainda não foram concluídas.
- Exibir o status das atividades.
- Distinguir atraso de prazo final de avanço físico inferior ao planejado.

### 3.4 Acompanhamento do avanço físico

- Permitir informar manualmente o percentual concluído de cada atividade.
- Comparar avanço planejado e realizado em uma data de referência, quando houver dados suficientes.
- Sinalizar diferenças entre avanço planejado e realizado.
- Reservar o cálculo por quantidades executadas para uma versão futura.

### 3.5 Dashboard Executivo Profissional

O painel inicial deverá resumir:
- Total de atividades cadastradas.
- Atividades concluídas, em andamento e pendentes com fluxo Kanban.
- Atividades atrasadas e alertas acionáveis.
- Atividades com avanço inferior ao planejado.
- Próximas atividades e dependências relevantes.
- **Progresso Visual da Obra ("Casa em Construção"):** representação visual e intuitiva simulando as etapas de uma casa sendo construída em sincronia com o progresso global (%), acompanhada da evolução individual por etapa da obra.
- **Saúde financeira destacada:** cards com tipografia profissional e responsiva (sem quebra ou supressão de dados), apresentando **Orçamento Previsto**, **Total Gasto** e **Saldo Restante**.
- **Comparativo de Gastos por Categoria vs. Orçado:** evidenciando visualmente quanto já foi consumido por categoria em relação ao montante orçado.
- Alerta visual no painel quando as despesas atingirem 80% do orçamento (atenção) e quando ultrapassarem 100% (estouro orçamentário).

### 3.6 Orçamento, Despesas e Exportação

- Permitir cadastrar o **Orçamento Previsto Total** da obra, com opção de inserção quebrado pelas 20 macroetapas oficiais da PLS (tabela da Caixa) para preenchimento individualizado e totalização automática.
- Permitir registrar **Despesas Realizadas** vinculadas à obra e opcionalmente à etapa:
  - Campos condicionais para materiais: **unidade de medida** (m², m³, kg, un, etc.) e **quantidade**.
  - Controle de pagamento: flag indicando se **está paga** ou **pendente**.
  - **Forma de pagamento utilizada** (PIX, Boleto, Cartão de Crédito/Débito, Transferência, Dinheiro).
  - Caso não esteja paga: previsão de **data do débito / vencimento** e condição (**à vista** ou **parcelado** com número de parcelas).
- Validação: valor estritamente positivo (> 0), campos obrigatórios (descrição, categoria, valor, data).
- Recalcular em tempo real no Dashboard o Total Gasto, Saldo e comparativos por categoria.
- **Exportação para Excel:** permitir exportar a listagem completa de despesas para arquivo de planilha Excel (.xlsx / .csv).

### 3.7 Acesso, Autenticação e Compartilhamento de Obras

- Controle de acesso com autenticação: login com e-mail e senha e tela de cadastro de novos usuários.
- **Compartilhamento de Obra com Controle de Papéis (RBAC):**
  - O usuário criador/proprietário da obra pode compartilhá-la com outros usuários cadastrados.
  - O criador define o nível de permissão de cada convidado:
    - **Somente Leitor:** visualiza todas as informações (dashboard, kanban, despesas, alertas), mas não pode editar, criar ou excluir dados.
    - **Leitor e Editor:** pode visualizar, lançar despesas, atualizar atividades, progresso e replanejamentos.

## 4. Requisitos funcionais iniciais

- **RF01**: O sistema deve permitir iniciar o cronograma a partir de um modelo de etapas residenciais.
- **RF02**: O sistema deve permitir editar, excluir e adicionar atividades ao cronograma.
- **RF03**: O sistema deve permitir cadastrar atividades manualmente.
- **RF04**: O sistema deve permitir registrar duração e datas planejadas de cada atividade, preservando-as como linha de base.
- **RF05**: O sistema deve permitir registrar dependências entre atividades.
- **RF06**: O sistema deve representar atividades que podem ocorrer em paralelo, quando não houver dependências que impeçam sua execução.
- **RF07**: O sistema deve permitir atualizar status e percentual de avanço.
- **RF08**: O sistema deve comparar o prazo planejado com a situação registrada e a data de referência.
- **RF09**: O sistema deve comparar avanço planejado e realizado quando houver dados suficientes, utilizando uma curva híbrida (linear como padrão, com possibilidade de ajuste manual).
- **RF10**: O dashboard deve apresentar atividades atrasadas e desvios de avanço identificados.
- **RF11**: O sistema deve indicar atividades sucessoras potencialmente afetadas por uma atividade atrasada, sem afirmar automaticamente que todas atrasarão.
- **RF12**: O sistema deve exibir um quadro Kanban com colunas para cada status operacional: Em Fila, Em Preparação, Em andamento, Bloqueada, Concluída e Cancelada.
- **RF13**: Toda atividade recém-criada deve receber automaticamente o status Em Fila.
- **RF14**: Ao alterar o status de uma atividade para Bloqueada ou Cancelada, o sistema deve solicitar uma justificativa obrigatória e registrá-la no histórico antes de confirmar a alteração.
- **RF15**: O sistema deve registrar o histórico de cada mudança de status com status anterior, novo status, data/hora e justificativa quando aplicável.
- **RF16**: O sistema deve permitir replanejar datas de uma atividade sem sobrescrever a linha de base, registrando no histórico de alterações as datas anteriores, as novas datas, a data da alteração e a justificativa.
- **RF17**: O sistema deve permitir registrar ações corretivas vinculadas a uma atividade, com causa, ação definida, responsável, prazo e status.
- **RF18**: O sistema deve permitir configurar por obra: antecedência do alerta de início próximo (em dias) e tolerância de desvio de progresso (em pontos percentuais).
- **RF19**: O sistema deve permitir definir o orçamento previsto total da obra e registrar despesas com descrição, categoria, valor, data, vínculo opcional a uma atividade/etapa, campos de quantidade e unidade de medida para materiais, status de pagamento (paga / pendente), forma de pagamento, e previsão de débito e parcelamento quando pendente.
- **RF20**: O dashboard deve exibir os indicadores financeiros: Orçamento Previsto, Total Gasto, Saldo Restante, alertas visuais de consumo orçamentário (atenção a ≥ 80% e estouro a > 100%), comparativo de gastos por categoria vs. orçado, e alerta executivo de comprometimento do prazo final da obra quando aplicável, com fontes e espaçamentos adaptados para evitar evasão ou supressão de textos.
- **RF21**: O sistema deve permitir criar a obra com um modelo inicial de etapas residenciais baseado na tabela oficial da pasta PLS da Caixa Econômica Federal (20 macroetapas padrão) pré-carregadas automaticamente através de opção no cadastro.
- **RF22**: Ao mover uma atividade para o status Concluída, o sistema deve atualizar automaticamente seu progresso atual para 100%; e ao registrar 100% de progresso, deve sincronizar o status para Concluída.
- **RF23**: A reabertura de uma atividade Concluída ou Cancelada deve exigir justificativa obrigatória registrada no histórico de alterações.
- **RF24**: O sistema deve exigir autenticação de usuários com login e senha para acesso, disponibilizando tela de cadastro de novos usuários.
- **RF25**: O criador da obra deve poder compartilhá-la com outros usuários cadastrados, definindo o nível de acesso como "Somente Leitor" ou "Leitor e Editor".
- **RF26**: No cadastro de Nova Obra, o campo de Orçamento Previsto deve disponibilizar a opção de inserção detalhada por etapas utilizando a lista da tabela PLS da Caixa (20 macroetapas), totalizando o orçamento da obra automaticamente.
- **RF27**: O Dashboard deve apresentar o progresso da obra com componente visual representativo de uma "Casa em Construção" sincronizado com o avanço global e exibição da evolução percentual por etapa.
- **RF28**: O Dashboard deve exibir comparativo visual de Gastos por Categoria vs. Valor Orçado, evidenciando o percentual consumido e alertando sobre riscos de estouro.
- **RF29**: No Quadro Kanban, os cartões devem ter leiaute responsivo sem vazamento de informações, cores dinâmicas correspondentes ao status da coluna e indicador visual de fácil entendimento de Planejado vs. Realizado.
- **RF30**: O sistema deve permitir a exportação da relação de despesas para arquivo Excel (.xlsx / .csv).
- **RF31**: O cadastro de obra deve permitir informar área construída (m²), pavimentos e padrão de acabamento para gerar cronograma e distribuição orçamentária assistidos por IA, além de configurar antecedência de aviso de vencimento de parcelas.

## 5. Regras de negócio preliminares

- **RN01**: Uma atividade concluída não deve ser apresentada como pendente de execução.
- **RN02**: Uma atividade cujo prazo planejado terminou e que não está concluída deve ser sinalizada como atrasada — como alerta calculado, não como status.
- **RN03**: O desvio de avanço físico deve comparar percentuais planejado e realizado na mesma data de referência.
- **RN04**: Uma atividade pode ter uma ou mais predecessoras, ou nenhuma.
- **RN05**: Uma relação de dependência representa uma restrição de sequência definida pelo usuário; atividades sem essa restrição podem ser planejadas em paralelo, quando tecnicamente apropriado.
- **RN06**: O sistema deve diferenciar dados informados pelo usuário de indicadores calculados.
- **RN07**: O modelo de etapas é editável e não é uma sequência obrigatória para toda obra.
- **RN08**: O sistema não deve afirmar que calculou o caminho crítico na primeira versão.
- **RN09**: A mudança de status para Bloqueada, Cancelada ou a reabertura de Concluída/Cancelada exige justificativa obrigatória; sem ela, a alteração não é salva.
- **RN10**: As datas da linha de base não podem ser sobrescritas; novas datas são registradas como previsão revisada.
- **RN11**: Cada atualização de progresso gera um novo registro histórico, em vez de substituir o anterior.
- **RN12**: A atualização de progresso é responsabilidade do responsável pela obra e ocorre semanalmente.
- **RN13**: Despesas cadastradas não podem ter valor zero ou negativo. Campos descrição, categoria, valor e data são de preenchimento obrigatório. O campo atividade_id é opcional.
- **RN14**: O saldo orçamentário é calculado como `Orçamento Previsto - Total Gasto`. Pode ser negativo (indicando estouro de orçamento).
- **RN15**: Validação temporal obrigatória: para qualquer atividade ou replanejamento, a data de término deve ser igual ou posterior à data de início (`fim >= inicio`).
- **RN16**: O cálculo do progresso geral da obra ignora atividades com status **Cancelada** e trata adequadamente obras sem atividades ($N=0 \rightarrow 0\%$).
- **RN17**: Uma atividade não pode ser predecessora de si mesma e o sistema deve bloquear ciclos diretos de dependência.
- **RN18**: Exclusão em cascata: excluir uma obra remove suas atividades e despesas associadas; excluir uma atividade remove seus históricos, progresso, dependências e ações corretivas (`ON DELETE CASCADE`). Despesas vinculadas a uma atividade excluída mantêm-se associadas à obra com `atividade_id` nulo (`ON DELETE SET NULL`).
- **RN19**: Se o término previsto de qualquer atividade for posterior à `data_prevista_termino` da obra, o sistema deve exibir alerta de comprometimento do prazo de entrega no Dashboard.
- **RN20**: Somente usuários autenticados podem acessar a aplicação. Rotas internas são protegidas e redirecionam para a tela de autenticação quando não logado.
- **RN21**: Controle de permissões por papel: usuários com papel "Somente Leitor" visualizam todos os dados, mas não possuem permissão para criar, editar, excluir ou mover itens no Kanban; usuários com papel "Leitor e Editor" podem manipular dados operacionais; somente o criador pode compartilhar ou excluir a obra.
- **RN22**: Ao orçar por etapas na tabela PLS, o montante total da obra é a soma exata dos valores informados para cada uma das 20 macroetapas.
- **RN23**: Despesas de materiais exigem o preenchimento de unidade de medida e quantidade válida (> 0).
- **RN24**: Despesas não pagas (pendentes) exigem indicação de data de débito/vencimento e modalidade (à vista ou parcelado com quantidade de parcelas).
- **RN25**: Os cartões do Kanban devem adotar coloração temática por status: Em Fila (ardósia/cinza), Em Preparação (ciano/sky), Em andamento (azul), Bloqueada (âmbar/laranja), Concluída (verde esmeralda) e Cancelada (rosa/vermelho escuro).

> *As regras são preliminares e deverão ser verificadas durante a prototipação e os testes.*

## 6. Fora do escopo da primeira versão

- Cálculo automático do caminho crítico.
- Simulação avançada de produtividade e dimensionamento de equipes.
- Medição de avanço físico baseada em quantidades executadas.
- Gestão documental completa de notas fiscais, recibos, fotos e conversas.
- Automação completa de compras e conciliação bancária automática.
- Integração com sistemas externos de ERP contábil ou fornecedores.
- Cadastro e gestão jurídica de contratos com fornecedores.
- Controle complexo de reservas financeiras com retenções contratuais por medição.

## 7. Critérios de sucesso iniciais

O MVP deverá permitir que o usuário:
- Cadastre ou adapte um cronograma de obra.
- Registre dependências entre atividades.
- Atualize status e percentual de avanço.
- Acompanhe o orçamento previsto, total gasto e saldo em tempo real no dashboard.
- Identifique atividades com prazo vencido e não concluídas.
- Identifique atividades com avanço inferior ao planejado quando houver dados suficientes.
- Visualize no dashboard as principais situações que exigem atenção (prazos e orçamento).
- Entenda quais atividades seguintes podem ser impactadas por um atraso.

> *As metas quantitativas de sucesso serão definidas após testes com cenários representativos.*

## 8. Questões em aberto

1. ~~Como será definido o avanço planejado ao longo do tempo: distribuição simples entre datas ou planejamento por marcos?~~ **Decidido:** curva híbrida — linear como padrão, com possibilidade de ajuste manual por atividade. Ver modelo de dados (v3) e processo To-Be (v2).
2. ~~O usuário poderá alterar datas planejadas depois do início da execução? Como será preservado o plano original?~~ **Decidido:** as datas originais são preservadas como linha de base; novas datas são registradas como previsão revisada, com histórico de alterações.
3. Como serão tratadas dependências circulares ou inconsistentes?
4. O MVP utilizará armazenamento local, banco de dados ou serviço gerenciado?
5. Quais etapas farão parte do modelo inicial de obra residencial?
6. ~~O orçamento será exibido no primeiro protótipo ou ficará para uma iteração posterior?~~ **Decidido:** incluído modelo de Orçamento Previsto e Despesas Simples com cálculo de saldo e indicadores no Dashboard.
7. Qual o valor padrão inicial da tolerância de desvio de progresso?
8. Quais transições de status serão permitidas e como representar reabertura de atividades concluídas ou canceladas?
9. O responsável pela atividade será cadastrado como usuário do sistema ou armazenado inicialmente como nome/texto?

## 9. Próxima etapa

Validar os campos e relacionamentos do modelo de dados, atualizar o diagrama de entidades e relacionamentos (ERD) e avançar para a definição da arquitetura técnica e implementação.
