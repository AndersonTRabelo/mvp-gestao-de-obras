# 05 — Telas e Navegação

Este documento descreve a arquitetura de telas do MVP de Gestão de Obras, alinhada ao processo To-Be (v2), ao modelo de dados (v3) e aos novos requisitos operacionais de acesso, colaboração e visualização de dados.

---

## 0. Autenticação (Login e Cadastro)

Porta de entrada obrigatória da aplicação:

- **Tela de Login / Cadastro:**
  - Alternância rápida entre abas "Entrar" e "Cadastrar-se".
  - **Login:** campos E-mail e Senha, com validação de formato e botão "Acessar Plataforma".
  - **Cadastro:** campos Nome Completo, E-mail, Senha (mínimo 6 caracteres) e Confirmação de Senha.
  - Mensagens de erro amigáveis para credenciais inválidas ou e-mail já cadastrado.
  - Ao autenticar com sucesso, direciona para "Minhas Obras" ou recupera o contexto da última obra ativa do usuário.
  - Botão de logout no rodapé da barra lateral de navegação.

---

## 1. Minhas Obras e Gestão de Acesso

Tela inicial do sistema pós-login:

- **Lista de Obras:** cards modernos exibindo nome, endereço, período, percentual geral concluído e badge de papel do usuário na obra:
  - `Proprietário` (criador da obra)
  - `Editor` (compartilhada com permissão de edição)
  - `Leitor` (compartilhada em modo somente leitura)
- **Botão "Nova Obra":** abre modal para cadastro (detalhado na Seção 6).
- **Ação "Compartilhar Obra" (disponível para o criador):**
  - Modal para inserir o e-mail do usuário convidado (que deve se cadastrar no app).
  - Seletor de permissão: **"Somente Leitor"** (visualização de painéis sem permissão de alteração) ou **"Leitor e Editor"** (permissão para lançar despesas, progresso e gerenciar atividades).
  - Listagem dos membros que já possuem acesso com opção de alterar papel ou revogar compartilhamento.
- Ao selecionar uma obra, o contexto `obra_ativa_id` é persistido e o usuário é conduzido ao Dashboard.

---

## 2. Dashboard Executivo da Obra

Painel executivo de alto impacto visual, desenhado para leitura instantânea e tomada de decisão ágil:

- **Cabeçalho Executivo de Contexto:**
  - Nome da obra ativa, papel do usuário (`Proprietário`, `Editor`, `Leitor`) e botão "Compartilhar Obra".
  - Indicador de confiabilidade: `Última atualização: DD/MM/AAAA, HH:MM` e período planejado.
  - **Contagem Regressiva:** badge em destaque "Faltam X dias para a entrega" (ou vermelho crítico "Obra em atraso há Y dias").
  - Tipografia responsiva com ajuste dinâmico de tamanho de fonte para evitar corte de números monetários ou textos longos.

- **Linha 1 — KPIs Financeiros e Fluxo de Pagamentos:**
  - **Cards com Hierarquia Profissional:**
    - Card 1: **Orçamento Previsto** (R$, subtítulo "Teto aprovado").
    - Card 2: **Total Gasto** (soma das despesas) com badge de percentual consumido.
    - Card 3: **Saldo Disponível** com badge de status: verde (`Saudável`), amarelo (`Atenção ≥ 80%`) e vermelho (`Estouro de Orçamento`).
    - Card 4: **Progresso Geral** (% físico) com comparativo `Físico X% vs Financeiro Y%`.
    - Card 5: **Fluxo de Pagamentos** destacando **Já Pago** (verde) e **Pendente / A Pagar** (âmbar).

- **Linha 2 — Evolução Visual da Obra ("Casa em Construção") e Etapas:**
  - **Componente Visual "Casa em Construção":**
    - Ilustração esquemática e elegante de uma residência cujos elementos estruturais se completam conforme o avanço físico geral da obra:
      * Solo e Fundação (0% a 15%)
      * Estrutura e Alvenaria (16% a 40%)
      * Cobertura e Telhado (41% a 65%)
      * Esquadrias e Instalações (66% a 85%)
      * Pintura e Acabamento Final (86% a 100%)
    - Indicador central com a porcentagem geral de conclusão da obra.
  - **Painel "Evolução por Etapa":**
    - Lista sanfonada ou barras de progresso dedicadas para cada uma das macroetapas cadastradas, evidenciando o percentual individual executado (0% a 100%) e o status atual.

- **Linha 3 — Comparativo de Gastos por Categoria vs. Orçado:**
  - Gráfico de barras horizontais duplas ou medidores por categoria (Material, Mão de Obra, Equipamento, Taxas, Outros):
    - Exibição paralela: **Valor Orçado (R$)** vs. **Gasto Realizado (R$)**.
    - Barra visual indicando o percentual consumido com transição de cor: verde (< 80%), amarelo (80%–100%) e vermelho (> 100% com indicação de estouro).

- **Linha 4 — Fluxo Kanban e Alertas Prioritários:**
  - Barra de contadores consolidados por status operacional do Kanban.
  - **Painel de Alertas Prioritários (Top 5 Acionáveis):**
    - Alerta crítico de prazo da obra, atrasos de término e risco de dependências.
    - Botão direto "Ver Detalhes / Ação" para agir sem sair do Dashboard.

---

## 3. Quadro de Atividades (Kanban Operacional Aprimorado)

Quadro Kanban com 6 colunas operacionais, foco em ergonomia visual e governança:

- **Colunas Oficiais:** Em Fila · Em Preparação · Em andamento · Bloqueada · Concluída · Cancelada.
- **Cartões com Leiaute Blindado e Cores Temáticas por Status:**
  - Largura e altura calibradas com proteção contra overflow (`line-clamp-2` no título e truncamento com tooltip), impedindo informações de vazarem o cartão.
  - **Cores Dinâmicas dos Cartões:**
    * **Em Fila:** borda lateral cinza ardósia (`border-l-slate-400 bg-slate-900/60`).
    * **Em Preparação:** borda lateral azul celeste (`border-l-sky-400 bg-sky-950/30`).
    * **Em andamento:** borda lateral azul cobalto (`border-l-blue-500 bg-blue-950/30`).
    * **Bloqueada:** borda lateral âmbar e badge de atenção (`border-l-amber-500 bg-amber-950/40`).
    * **Concluída:** borda lateral verde esmeralda (`border-l-emerald-500 bg-emerald-950/30`).
    * **Cancelada:** borda lateral rosa escuro/vermelho com opacidade atenuada (`border-l-rose-500 bg-rose-950/30`).
- **Gráfico Intuitivo de Planejado vs. Realizado no Cartão:**
  - Medidor dual minimalista de leitura instantânea: barra superior de avanço planejado linear vs. barra inferior de avanço realizado real, acompanhada de badge resumido (`No Prazo`, `Adiantado` ou `Atrasado X%`).
- **Ações Rápidas no Cartão:**
  - Botões de Quick Progress (`+10%`, `+25%`) para avanço de medição com 1 clique.
  - Avatar do responsável, badge de dias restantes e badge vermelho dinâmico "Atrasada" quando aplicável.
  - Caso o usuário conectado seja `Somente Leitor`, os controles de movimentação drag-and-drop e botões de Quick Progress são desabilitados.
- **Modal de Justificativa com Quick Tags (1-Click):**
  - Exigência mandatória ao mover para Bloqueada, Cancelada ou ao reabrir tarefas finalizadas.
- **Toasts com Ação "Desfazer" (Undo):** feedback de 5s para reverter movimentações indesejadas.

---

## 4. Detalhes da Atividade

Tela/modal aberta ao clicar no cartão da atividade:

- Dados cadastrais: nome, descrição, responsável e status atual.
- Comparativo temporal: datas da linha de base imutável vs. previsão atual revisada.
- Histórico imutável de medições de progresso com observações.
- Gráfico de curva de evolução temporal (Recharts).
- Gestão de dependências sem ciclos e ações corretivas/pendências vinculadas.
- Replanejamento de datas com justificativa obrigatória e validação `fim >= inicio`.

---

## 5. Cadastro e Edição de Atividade

- Nome da atividade, descrição e responsável.
- Datas planejadas de início e término (estabelecem a linha de base original).
- Vínculo com predecessoras da mesma obra.
- Status inicial automático: **Em Fila**.

---

## 6. Cadastro e Edição de Obra (com Tabela PLS da Caixa)

Formulário modernizado para criar ou editar uma obra:

- Nome da obra (obrigatório) e endereço completo.
- Data de início e data prevista de término.
- **Cronograma e Orçamento Estimados (com IA):**
  - Campos `Área construída total (m²)`, `Pavimentos` (padrão 1) e `Padrão de acabamento` (ex.: Médio).
  - Botão `Gerar cronograma e distribuição com IA` para preenchimento assistido.
- **Parâmetros de Alertas:** `Alerta (dias antes)` (padrão 5), `Tolerância desvio (%)` (padrão 10) e `Aviso de parcela (dias antes)` (padrão 3).
- **Orçamento Previsto:** opção de valor global, `Orçamento por Categoria` expansível ou `Orçar detalhado por etapas (PLS da CAIXA)`.
- **Modelo Padrão de Etapas:** checkbox `[X] Criar com modelo padrão de 16 macroetapas da PLS`.
  - Opção para digitar o valor total global OU abrir a **"Grade de Orçamento Detalhado por Etapas (PLS da CAIXA)"**.
  - A grade lista individualmente as **20 macroetapas oficiais da PLS**:
    1. Serviços Preliminares e Gerais
    2. Infraestrutura
    3. Supra estrutura
    4. Paredes e Painéis
    5. Esquadrias
    6. Vidros e Plásticos
    7. Coberturas
    8. Impermeabilizações
    9. Revestimentos Internos
    10. Forros
    11. Revestimentos Externos
    12. Pintura
    13. Pisos
    14. Acabamentos
    15. Inst. Elétricas e Telefônicas
    16. Instalações Hidráulicas
    17. Inst. Esgoto e Águas Pluviais
    18. Louças e Metais
    19. Complementos
    20. Outros Serviços
  - Campo numérico em R$ para cada etapa; o campo de Orçamento Previsto Total é recalculado e preenchido em tempo real pela soma de todas as etapas.
- **Modelo Padrão de Etapas:**
  - Checkbox selecionado por padrão: `[X] Criar com modelo padrão de etapas da PLS (20 macroetapas Caixa)`.
  - Ao salvar com a opção marcada, gera automaticamente na tabela de atividades as 20 etapas padronizadas da PLS prontas para o fluxo operacional.

---

## 7. Despesas, Gestão Financeira e Exportação Excel

Tela especializada para registro, auditoria e exportação de gastos da obra:

- **Cards Resumo:** Orçamento Total, Total Gasto, Saldo Disponível e Alertas de Consumo.
- **Botão "Exportar para Excel":**
  - Exporta instantaneamente a relação integral de despesas da obra para arquivo Excel (.xlsx / .csv formatado), contendo:
    * Data da despesa
    * Descrição
    * Categoria
    * Etapa vinculada
    * Quantidade e Unidade de Medida (para materiais)
    * Valor Total (R$)
    * Status de Pagamento (Paga / Pendente)
    * Forma de Pagamento
    * Data de Vencimento / Débito
    * Condição de Pagamento (À vista / Parcelado com nº de parcelas)
    * Observações
- **Modal "Nova Despesa" com Novos Controles:**
  - Descrição, Categoria e Valor (R$ > 0).
  - Vínculo opcional a uma etapa/atividade cadastrada.
  - **Campos Condicionais para Categoria "Material":**
    * Quantidade (numérico).
    * Unidade de Medida (select: m², m³, un, kg, saco, litro, barra, metro, caixa, etc.).
  - **Controle de Pagamento:**
    * Flag/Switch: `Despesa Paga?` (Sim / Não).
    * Forma de Pagamento (PIX, Boleto, Cartão de Crédito, Cartão de Débito, TED, Dinheiro).
    * Se `Não Paga` (Pendente):
      - Data prevista do débito / vencimento.
      - Modalidade: `À vista` ou `Parcelado` (com campo para número de parcelas).
- **Tabela de Despesas:**
  - Filtros por categoria, status de pagamento (Pagas / Pendentes) e busca textual.
  - Badges visuais de pagamento e formas utilizadas.
  - Ações de edição e exclusão (restritas a usuários com papel Editor ou Proprietário).

---

## 8. Navegação Geral e Proteção de Rotas

| Rota / Origem | Destino | Regra de Acesso | Ação |
|---|---|---|---|
| `/login` | `/obras` | Público | Autenticar usuário |
| `/obras` | `/dashboard` | Autenticado | Selecionar obra ativa |
| `/obras` | Modal Compartilhar | Proprietário | Gerenciar leitores e editores |
| `/dashboard` | `/kanban` | Autenticado | Acessar gestão de tarefas |
| `/dashboard` | `/despesas` | Autenticado | Acessar fluxo financeiro |
| `/despesas` | Download Excel | Autenticado | Exportar relatório de despesas |
| `/kanban` | Detalhes Atividade | Autenticado | Abrir medição e replanejamento |
| Qualquer tela | Troca de Obra | Autenticado | Seletor na barra de navegação |
| Sidebar | Logout | Autenticado | Encerra sessão e volta para `/login` |

---

## 9. Fora do Escopo de Telas Desta Versão

- Emissão de notas fiscais ou boletos diretamente pelo app.
- Conciliação bancária via Open Finance ou API bancária.
- Upload de arquivos pesados de imagens ou projetos CAD.
- Portal de autoatendimento para empreiteiros externos.
