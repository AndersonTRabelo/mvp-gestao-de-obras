# 11 — Documento Formal de Definições do Projeto (Single Source of Truth)

> **Status:** Documento Oficial Consolidado  
> **Objetivo:** Reunir e formalizar todas as definições conceituais, regras de negócio, parâmetros de governança, fórmulas de indicadores e critérios operacionais do **MVP de Gestão de Obras**.

---

## 1. Visão Geral, Problema e Público-Alvo

### 1.1 Contexto e Problema Resolvido
No gerenciamento de obras residenciais unifamiliares (150 a 350 m²), as informações de execução encontram-se comumente fragmentadas em planilhas Excel desatualizadas, recibos em papel e mensagens dispersas de WhatsApp. 
Essa dispersão impede o engenheiro/gestor de:
- Identificar desvios de prazo e de custo com antecedência.
- Compreender impactos em cadeia de uma atividade atrasada sobre suas sucessoras.
- Preservar a memória do planejamento original ao realizar replanejamentos.
- Manter histórico e governança sobre atividades paralisadas ou canceladas.

O sistema atua centralizando o acompanhamento físico e financeiro da obra em um painel transparente e operacional.

### 1.2 Usuário Principal (Persona)
- **Engenheiro Civil ou Gestor de Obra Residencial:** profissional responsável técnico pela execução e controle financeiro de uma ou múltiplas obras residenciais de médio a alto padrão.

---

## 2. Escopo do MVP: Limites e Fronteiras

### 2.1 O que ESTÁ incluído no MVP (v1)
1. **Autenticação e Cadastro:** Acesso protegido por e-mail e senha com tela de registro de novos usuários via Supabase Auth.
2. **Multi-Obras e Compartilhamento com RBAC:** Cadastro de obras com definição de proprietário e recurso de compartilhamento por e-mail com controle de papéis: **Somente Leitor** (visualização restrita) ou **Leitor e Editor** (permissão de edição operacional).
3. **Orçamento por Etapas baseado na PLS (Caixa):** Orçamento previsto total preenchível de forma global ou quebrado nas **20 macroetapas oficiais da tabela PLS da Caixa Econômica Federal**, com soma e atualização automática do valor da obra.
4. **Modelo de Etapas Padronizado da PLS:** Criação automática de atividades a partir das 20 macroetapas oficiais da PLS com status inicial "Em Fila".
5. **Dashboard Executivo Profissional:** Tipografia fluida e responsiva sem vazamento ou supressão de textos, cards de saúde financeira, e alertas prioritários de prazo.
6. **Progresso Visual "Casa em Construção":** Representação gráfica interativa simulando a evolução construtiva de uma casa (Fundação, Estrutura, Cobertura, Instalações, Acabamento) sincronizada com o % geral da obra e painel de evolução por etapa.
7. **Comparativo de Gastos por Categoria vs. Orçado:** Barras visuais comparando o montante consumido em cada categoria com o valor orçado correspondente.
8. **Quadro Kanban Blindado e Colorido por Status:** Cartões com dimensões protegidas contra vazamento de conteúdo, cores dinâmicas temáticas por coluna de status e indicador intuitivo de Planejado vs. Realizado.
9. **Despesas Avançadas e Exportação Excel:** Lançamento de despesas com quantidade e unidade de medida para materiais, flag de paga/pendente, forma de pagamento, data prevista do débito e opção de parcelamento, além de exportação completa para planilha Excel (.xlsx / .csv).
10. **Cronograma com Linha de Base:** Atividades com datas originais imutáveis (`inicio_linha_base`, `fim_linha_base`) e datas revisadas (`inicio_previsto_atual`, `fim_previsto_atual`).
11. **Governança com Justificativa Obrigatória:** Bloqueio, Cancelamento e Reabertura de atividades exigem justificativa formal registrada em histórico de auditoria.
12. **Medição Física Semanal e Curva Híbrida:** Atualizações de avanço físico acumulativas imutáveis, comparadas com curva linear padrão e pontos ajustados.
13. **Motor de Alertas Operacionais Calculados:** Alertas de atraso, desvio físico por tolerância, impacto potencial de dependências, início próximo e risco ao prazo final da obra.
14. **Gestão de Pendências e Replanejamento Transparente:** Prevenção de dependência circular, ações corretivas e replanejamento com validação temporal (`fim >= inicio`).

### 2.2 O que ESTÁ FORA do MVP (Evolução Futura)
- Cálculo automático de caminho crítico (CPM) ou algoritmo de nivelamento de recursos.
- Medição física por quantitativos detalhados de serviço (ex.: m² de alvenaria ou kg de aço).
- Gestão jurídica de contratos com fornecedores e empreiteiros.
- Controle complexo de reservas financeiras e retenções por medição contratual.
- Upload de mídias pesadas (fotos de alta resolução, plantas em DWG ou notas fiscais em PDF).
- Conciliação bancária automática com ERPs externos.

---

## 3. Modelo Operacional do Quadro Kanban e Governança

O MVP adota **6 status operacionais oficiais**, estruturados para refletir a rotina real de um canteiro:

| Status | Significado Operacional | Status Inicial? | Justificativa Obrigatória? | Cor Temática do Cartão |
|---|---|:---:|:---:|---|
| **Em Fila** | Atividade cadastrada; aguarda momento oportuno de preparação ou liberação de predecessoras. | ✅ Sim | Não | Borda ardósia / cinza escuro |
| **Em Preparação** | Mobilização ativa de insumos, equipamentos, projetos ou equipe antes do início efetivo. | Não | Não | Borda azul celeste / sky |
| **Em andamento** | Atividade em execução física no canteiro de obras. | Não | Não | Borda azul cobalto / blue |
| **Bloqueada** | Execução paralisada por impedimento externo (chuva, falta de material, indefinição de projeto). | Não | ✅ **Sim** | Borda âmbar / laranja de atenção |
| **Concluída** | Serviço totalmente finalizado, inspecionado e aceito pelo responsável. | Não | Não | Borda verde esmeralda |
| **Cancelada** | Atividade descontinuada que não será mais realizada no escopo da obra. | Não | ✅ **Sim** | Borda rosa escuro / vermelho atenuado |

### 3.1 Ergonomia do Cartão e Gráfico Intuitivo de Planejado vs. Realizado
- **Proteção Visual de Layout:** os cartões possuem altura e largura calibradas, com truncamento inteligente e `line-clamp` para impedir que nomes longos ou datas ultrapassem a área útil do card.
- **Gráfico Intuitivo de Planejado vs. Realizado no Cartão:** substitui curvas complexas por um comparador dual visual e direto:
  - Barra superior azul clara: % Planejado linear até o dia de hoje.
  - Barra inferior verde (ou âmbar em atraso): % Realizado medido.
  - Badge instantâneo: `No Prazo` (se realizado $\ge$ planejado), `Adiantado` ou `Atrasado X%` (com o delta percentual de desvio).
- **Controle de Permissão no Kanban:** quando a obra for acessada por usuário com papel "Somente Leitor", os botões de Quick Progress e o arrastar de cartões são bloqueados.

### 3.2 Sincronização Bidirecional entre Status e Progresso
- **Mover para Concluída:** ao arrastar ou selecionar o status **Concluída**, o sistema atualiza automaticamente o `progresso_atual` para **100%** e insere um registro na tabela `atualizacao_progresso` (observação: *"Conclusão da atividade"*).
- **Registrar 100% de Progresso:** ao registrar manualmente um avanço de **100%**, o sistema pergunta ao usuário ou atualiza automaticamente o status para **Concluída**.
- **Atrasada NÃO é Status:** o atraso é um indicador temporal dinâmico:
$$\text{Atrasada} = (\text{fim\_previsto\_atual} < \text{hoje}) \land (\text{status} \notin \{\text{Concluída}, \text{Cancelada}\})$$

### 3.2 Regras de Justificativa Obrigatória e Reabertura
- **Bloqueio e Cancelamento:** mover para **Bloqueada** ou **Cancelada** exige justificativa obrigatória antes de salvar. Sem ela, o cartão retorna à coluna anterior.
- **Reabertura Auditada:** se uma atividade **Concluída** ou **Cancelada** precisar ser reaberta (movida de volta para *Em andamento*, *Em Preparação* ou *Em Fila*), o sistema exige obrigatoriamente uma justificativa para auditoria no `historico_alteracao`.
- **Definição de Responsável:** na v1, o campo `responsavel` é **texto livre** representando o mestre de obras, encarregado ou empreiteiro terceiro, sem necessidade de cadastro/login individual de operários.

---

## 4. Indicadores, Métricas e Fórmulas de Decisão

### 4.1 Saúde Financeira e Inteligência de Negócio (BI)
1. **Orçamento Previsto:** teto financeiro aprovado da obra, editável na tela de configurações da obra em caso de aditivos.
2. **Total Gasto:** soma de todas as despesas cadastradas da obra ativa:
   $$\text{Total Gasto} = \sum_{i=1}^{n} \text{valor}(\text{despesa}_i)$$
3. **Saldo Orçamentário Restante:**
   $$\text{Saldo} = \text{Orçamento Previsto} - \text{Total Gasto}$$
4. **Vínculo Opcional com Etapa:** despesas podem ser associadas opcionalmente a uma atividade específica, permitindo visualizar o custo acumulado por macroetapa.
5. **Índice de Descompasso Físico vs. Financeiro:**
   $$\Delta_{\text{Físico-Financeiro}} = \% \text{ Orçamento Consumido} - \% \text{ Progresso Físico Geral}$$
   - Se $\Delta > 15\%$, exibir indicador amarelo de alerta: *"Atenção: Consumo financeiro superior ao avanço físico da obra"*.
6. **Contagem Regressiva do Prazo:**
   $$\text{Dias Restantes} = \text{obra.data\_prevista\_termino} - \text{hoje}$$
   - Se $\text{Dias Restantes} \ge 0$: exibir *"Faltam X dias para a entrega"*.
   - Se $\text{Dias Restantes} < 0$: exibir em vermelho *"Obra em atraso há \|X\| dias"*.
7. **Regras de Alerta Visual:**
   - **Normal ($\% < 80\%$):** Saldo em verde / neutro.
   - **Atenção ($\% \ge 80\%$ e Saldo $\ge 0$):** Badge amarelo no painel (*Atenção: 80% do orçamento consumido*).
   - **Estouro Crítico (Saldo $< 0$):** Valor em destaque vermelho com badge (*Estouro de Orçamento*).

8. **Comparativo de Gastos por Categoria vs. Orçado:**
   - Para cada categoria de despesa cadastrada (Material, Mão de Obra, Equipamento, Taxas, Outros), o sistema apura o total gasto e compara com o valor orçado correspondente:
     $$\% \text{ Consumido}_{\text{categoria}} = \frac{\text{Total Gasto}_{\text{categoria}}}{\text{Orçamento}_{\text{categoria}}} \times 100$$
   - Apresentação em barras horizontais com código de cores: verde (< 80%), amarelo (80% a 100%) e vermelho (> 100% estouro).

### 4.2 Avanço Físico, Componente Visual e Evolução por Etapa
1. **Progresso Geral da Obra:** média aritmética dos percentuais das atividades ativas (excluindo **Canceladas** e com salvaguarda para zero):
   $$\text{Progresso Geral} = \begin{cases} 0\%, & \text{se } N_{\text{ativas}} = 0 \\ \frac{\sum_{i \in \text{ativas}} \text{progresso\_atual}_i}{N_{\text{ativas}}}, & \text{se } N_{\text{ativas}} > 0 \end{cases}$$
2. **Componente Visual "Casa em Construção":**
   - Ilustração gráfica modular cujos setores se colorem ou preenchem conforme a faixa de progresso geral:
     * **0% a 15%:** Solo nivelado e Fundações concluídas.
     * **16% a 40%:** Pilares, Vigas e Alvenaria erguidos.
     * **41% a 65%:** Estrutura de Telhado e Cobertura finalizados.
     * **66% a 85%:** Esquadrias, Vidros e Instalações Hidráulicas/Elétricas.
     * **86% a 100%:** Revestimentos, Pintura e Entrega das Chaves.
3. **Evolução Individual por Etapa:**
   - Lista detalhada de todas as etapas da obra exibindo a barra de progresso individual (0% a 100%), permitindo ao usuário entender imediatamente o gargalo da construção.
4. **Progresso Linear Planejado na data $t$:**
   $$\% \text{ Planejado}(t) = \begin{cases} 0\%, & \text{se } t < \text{inicio\_previsto} \\ 100\%, & \text{se } t \ge \text{fim\_previsto} \\ \frac{t - \text{inicio\_previsto}}{\text{fim\_previsto} - \text{inicio\_previsto}} \times 100, & \text{caso contrário} \end{cases}$$
5. **Alerta de Desvio de Progresso:** disparado quando $(\% \text{ Planejado}(t) - \% \text{ Realizado}(t)) > \text{Tolerância da Obra}$.

### 4.3 Alertas Operacionais e Prazo Global da Obra
- **Alerta de Estouro do Prazo da Obra:** se qualquer atividade tiver `fim_previsto_atual > obra.data_prevista_termino`, o Dashboard exibe um alerta de destaque: *"Atenção: Prazo final da obra comprometido pela atividade [Nome]"*.
- **Alerta de Risco Potencial em Dependências:** se a predecessora atrasar, as sucessoras exibem badge de risco sem afirmar certeza de atraso.
- **Prevenção de Dependência Circular:** bloqueio de auto-dependência ($A \ne B$) e ciclos diretos no seletor.
- **Top 5 Alertas no Dashboard:** para evitar fadiga de alertas em obras com muitas atividades, o painel lista os 5 alertas mais prioritários com botão para expandir a lista completa.

---

## 5. Regras de Dados, Integridade e Linha de Base

1. **Autenticação Obrigatória e Sessão Segura:**
   - O acesso é condicionado ao login via Supabase Auth.
   - Rotas internas são protegidas e o contexto guarda a identificação do usuário logado.
2. **Controle de Acesso e Compartilhamento (RBAC):**
   - O criador da obra (`criado_por`) é o **Proprietário**, com permissão exclusiva de gerenciar compartilhamentos, editar configurações estruturais e excluir a obra.
   - O compartilhamento define o convidado como:
     * **Somente Leitor:** acesso de leitura ao Dashboard, Kanban, Despesas e Históricos. Ações de escrita (modais de criação, botões de exclusão, edição de campos e arrasto no Kanban) são bloqueadas ou ocultadas.
     * **Leitor e Editor:** permissão operacional para criar despesas, atualizar medições de progresso, registrar ações corretivas e movimentar cartões.
3. **Orçamento e Macroetapas da PLS (Caixa):**
   - A lista oficial de 20 macroetapas é a mesma adotada pela Caixa Econômica Federal em propostas de construção individual:
     1. Serviços Preliminares e Gerais, 2. Infraestrutura, 3. Supra estrutura, 4. Paredes e Painéis, 5. Esquadrias, 6. Vidros e Plásticos, 7. Coberturas, 8. Impermeabilizações, 9. Revestimentos Internos, 10. Forros, 11. Revestimentos Externos, 12. Pintura, 13. Pisos, 14. Acabamentos, 15. Inst. Elétricas e Telefônicas, 16. Instalações Hidráulicas, 17. Inst. Esgoto e Águas Pluviais, 18. Louças e Metais, 19. Complementos, 20. Outros Serviços.
   - No cadastro de obras, o usuário pode discriminar valores para cada etapa; a soma atualiza o teto do orçamento previsto.
4. **Governança de Despesas, Insumos e Exportação:**
   - Despesas de Material exigem `unidade_medida` e `quantidade` válida (> 0).
   - O status de pagamento (`esta_paga`) permite auditar débitos pendentes com data de vencimento e opção de parcelamento.
   - A tela de despesas disponibiliza botão para **Exportar para Excel**, gerando arquivo completo com todos os dados e filtros ativos.
5. **Integridade Referencial e Cascade Delete:**
   - Todas as tabelas filhas vinculadas a `obras` (`despesas`, `atividades`, `orcamento_etapas`, `obra_compartilhamentos`) e filhas de `atividades` (`atualizacao_progresso`, `historico_alteracao`, `acoes_corretivas`, `dependencias`) utilizam `ON DELETE CASCADE`.
6. **Validação Temporal de Datas:**
   - Em qualquer formulário (cadastro ou replanejamento), a data de término deve ser maior ou igual à data de início: `fim >= inicio`.
7. **Imutabilidade da Linha de Base e do Histórico:**
   - Os campos `inicio_linha_base` e `fim_linha_base` nunca são alterados. Replanejamentos gravam novos valores exclusivamente em `inicio_previsto_atual` e `fim_previsto_atual`.
   - Atualizações de progresso geram sempre novos registros na tabela `atualizacao_progresso`.

---

## 6. Modelo de Etapas Padrão Residencial (Template Inicial)

Para iniciar o cronograma de uma obra residencial de 150 a 350 m², o sistema propõe a seguinte estrutura de macroetapas editáveis:
1. **Serviços Preliminares e Fundação** (sondagem, locação, escavação, sapatas/estacas, baldrame).
2. **Estrutura** (pilares, vigas, lajes e escadas em concreto armado).
3. **Alvenaria e Fechamentos** (elevação de paredes, vergas e contravergas).
4. **Cobertura e Impermeabilização** (madeiramento/metálica, telhamento, calhas e mantas).
5. **Instalações Hidráulicas, Sanitárias e Elétricas** (tubulações embutidas, eletrodutos, quadro).
6. **Revestimentos e Acabamentos** (reboco, contrapiso, assentamento de pisos cerâmicos/porcelanatos, bancadas).
7. **Pintura e Entrega** (massa corrida, pintura interna/externa, louças, metais e limpeza final).

---

## 7. Rastreabilidade com a Documentação do Projeto

| Documento | Função Relacionada |
|---|---|
| [01 — Problema e Objetivo](./01-problema-e-objetivo.md) | Contexto e motivação detalhada da dor de mercado |
| [02 — Escopo e Requisitos](./02-escopo-e-requisitos.md) | Requisitos funcionais formais (RF01 a RF23) e regras (RN01 a RN19) |
| [03 — Processos As-Is / To-Be](./03-processos-as-is-to-be.md) | Mapeamento dos fluxos de trabalho manual vs. automatizado |
| [04 — Histórias de Usuário](./04-historias-e-criterios.md) | Histórias US01 a US12 com critérios de aceite |
| [05 — Telas e Navegação](./05-telas-e-navegacao.md) | Wireframes lógicos e arquitetura de navegação |
| [06 — Modelo de Dados](./06-modelo-de-dados.md) | Dicionário de entidades e atributos |
| [10 — ERD](./10-erd.md) | Diagrama conceitual relacional em Mermaid |
| [07 — Backlog e Prompts Lovable](./07-backlog-e-sprints.md) | Execução em 5 blocos enxutos com prompts prontos para copiar e colar |
| [08 — Estratégia Lovable](./08-estrategia-lovable.md) | Boas práticas para o plano gratuito |
| [09 — Casos de Teste](./09-casos-de-teste.md) | Roteiro de testes de aceitação e QA (CT01 a CT12) |
| [README.md](../README.md) | Apresentação institucional para recrutadores no GitHub |
