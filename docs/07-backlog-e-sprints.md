# 07 — Backlog Enxuto e Guia de Prompts para Lovable (Plano Gratuito)

Este documento foi dimensionado especificamente para as limitações da conta gratuita do Lovable. O objetivo é entregar o MVP completo em **apenas 5 prompts diretos e autocontidos**, com integridade referencial, validações temporais e persistência de sessão.

---

## 🎯 Estratégia de Execução (Meta: 5 Prompts)

No plano gratuito do Lovable, interações curtas e fragmentadas (ex: "crie um botão", "agora faça a validação") esgotam a cota rapidamente. A estratégia adotada aqui é o **Prompting Modular Completo**:
1. Cada prompt entrega um módulo visual e funcional 100% testável.
2. Cada prompt já contém as regras de negócio, tabelas do Supabase com constraints e `ON DELETE CASCADE`, validações e estilização.
3. Não há refações; apenas acréscimos progressivos na aplicação.

---

## 🗺️ Mapa de Execução em 5 Blocos

| Bloco / Etapa | Módulo | O que entrega | Prompts |
|---|---|---|:---:|
| **Bloco 1** | Setup + Multi-Obras + Template Residencial + Despesas | Navegação base, tema escuro, persistência de `obra_id` no `localStorage`, cadastro de obras com opção de carregar as 7 etapas padrão, e CRUD de despesas com validações ($>0$). | **1** |
| **Bloco 2** | Atividades + Linha de Base + Kanban Operacional | Cadastro de atividades com validação de datas (`fim >= inicio`), linha de base imutável, Kanban de 6 colunas, drag-and-drop e modal de justificativa para bloqueio. | **1** |
| **Bloco 3** | Progresso Físico + Gráfico de Evolução | Registro de avanço acumulativo (0-100%), curva planejada vs. realizada com salvaguardas de cálculo e histórico imutável. | **1** |
| **Bloco 4** | Dashboard Consolidado + Alertas + Saúde Financeira | Painel executivo com cards financeiros (Orçamento, Gasto, Saldo com cores), média geral que ignora atividades canceladas e alertas de atraso/impacto. | **1** |
| **Bloco 5** | Dependências (sem ciclo) + Ações Corretivas + Replanejamento | Prevenção de dependência circular, registro de pendências/ações corretivas e replanejamento com validação de datas sem afetar a linha de base. | **1** |
| **Total** | | | **5** |

---

## 📋 Os 5 Prompts Prontos para Copiar e Colar

### 🚀 Prompt 1 — Setup, Minhas Obras (com Macroetapas da PLS) e Despesas
> **Objetivo:** Criar a estrutura inicial, o gerenciador de obras com modelo oficial da PLS e o módulo financeiro.
>
> **Copie e cole no Lovable:**
> ```text
> Crie um aplicativo web moderno de Gestão de Obras Residenciais usando React, TypeScript, Tailwind CSS, shadcn/ui e Supabase.
> 
> 1. Layout, Sessão e Navegação:
> - Tema escuro profissional moderno (sidebar escura, cards com bordas suaves e tipografia Inter do Google Fonts).
> - Sidebar retrátil com navegação: "Minhas Obras", "Dashboard", "Quadro Kanban", "Despesas" e um seletor dropdown da obra ativa no topo.
> - Persistência de contexto: Guardar o id da obra selecionada no localStorage (`obra_ativa_id`). Ao abrir o app ou dar F5, recuperar automaticamente a obra ativa. Se não houver obra selecionada, redirecionar para "Minhas Obras".
> 
> 2. Módulo "Minhas Obras" e "Atividades Base" (Tabelas Supabase: `obras`, `orcamento_etapas` e `atividades`):
> - Tabela `obras`: id uuid primary key default gen_random_uuid(), criado_por uuid references auth.users(id), nome text not null, endereco text, data_inicio date, data_prevista_termino date, orcamento_previsto numeric not null check (orcamento_previsto > 0), antecedencia_alerta_dias int default 5, tolerancia_desvio_progresso numeric default 10.
> - Tabela `orcamento_etapas`: id uuid primary key default gen_random_uuid(), obra_id uuid references obras(id) on delete cascade not null, etapa_nome text not null, valor_previsto numeric default 0, ordem int.
> - Tabela `atividades` (criada junto para integridade de chaves estrangeiras): id uuid primary key default gen_random_uuid(), obra_id uuid references obras(id) on delete cascade not null, nome text not null, descricao text, responsavel text, inicio_linha_base date, fim_linha_base date, inicio_previsto_atual date, fim_previsto_atual date, status text not null default 'Em Fila', progresso_atual numeric default 0.
> - Tela "Minhas Obras": Lista de cards das obras cadastradas com botão "Nova Obra".
> - Modal "Nova Obra":
>   - Campos básicos (nome, endereço, datas de início e término previsto).
>   - Orçamento Previsto: opção de preenchimento global OU botão/toggle "Orçamento Detalhado por Etapas (PLS da CAIXA)". Ao abrir, exibir tabela com inputs individuais em R$ para as 20 macroetapas oficiais da PLS:
>     1. Serviços Preliminares e Gerais, 2. Infraestrutura, 3. Supra estrutura, 4. Paredes e Painéis, 5. Esquadrias, 6. Vidros e Plásticos, 7. Coberturas, 8. Impermeabilizações, 9. Revestimentos Internos, 10. Forros, 11. Revestimentos Externos, 12. Pintura, 13. Pisos, 14. Acabamentos, 15. Inst. Elétricas e Telefônicas, 16. Instalações Hidráulicas, 17. Inst. Esgoto e Águas Pluviais, 18. Louças e Metais, 19. Complementos, 20. Outros Serviços.
>     A soma automática dessas etapas preenche o campo "Orçamento Previsto Total" da obra e salva em `orcamento_etapas`.
>   - Checkbox selecionado por padrão: "[X] Criar com modelo padrão de 20 macroetapas da PLS".
>   - Ao salvar com a opção marcada, inserir automaticamente na tabela `atividades` vinculada à obra as 20 etapas acima com status 'Em Fila'.
> 
> 3. Módulo "Despesas" (Tabela Supabase: `despesas`):
> - Schema: id uuid primary key default gen_random_uuid(), obra_id uuid references obras(id) on delete cascade not null, atividade_id uuid references atividades(id) on delete set null, descricao text not null, categoria text not null check (categoria in ('Material', 'Mão de Obra', 'Equipamento', 'Projetos/Taxas', 'Outros')), valor numeric not null check (valor > 0), data_despesa date not null, quantidade numeric, unidade_medida text, esta_paga boolean default true, forma_pagamento text default 'PIX', data_debito_vencimento date, tipo_pagamento text default 'A vista', numero_parcelas int default 1, observacao text, criada_em timestamp default now().
> - Topo da tela: cards resumo ("Orçamento Previsto", "Total Gasto", "Saldo Restante") e botão "Exportar para Excel".
> - Tabela de despesas com busca, filtros por categoria/status de pagamento e modal "Nova Despesa" com suporte a insumos de materiais e parcelamentos.
> ```

---

### 🚀 Prompt 2 — Atividades, Linha de Base e Quadro Kanban com Justificativa
> **Objetivo:** Adicionar o motor de atividades com validação temporal de datas e o quadro Kanban com regras de governança.
>
> **Copie e cole no Lovable:**
> ```text
> Na aplicação de Gestão de Obras já criada, implemente o módulo completo de Atividades e Quadro Kanban para a obra ativa:
> 
> 1. Banco de Dados Supabase:
> - Tabela `atividades`: id uuid primary key default gen_random_uuid(), obra_id uuid references obras(id) on delete cascade not null, nome text not null, descricao text, responsavel text, inicio_linha_base date not null, fim_linha_base date not null, inicio_previsto_atual date not null, fim_previsto_atual date not null, status text not null default 'Em Fila' check (status in ('Em Fila', 'Em Preparação', 'Em andamento', 'Bloqueada', 'Concluída', 'Cancelada')), progresso_atual numeric default 0, constraint datas_linha_base_check check (fim_linha_base >= inicio_linha_base), constraint datas_previstas_check check (fim_previsto_atual >= inicio_previsto_atual).
> - Tabela `historico_alteracao`: id uuid primary key default gen_random_uuid(), atividade_id uuid references atividades(id) on delete cascade not null, data_hora timestamp default now(), tipo_alteracao text not null, valor_anterior text, valor_novo text, justificativa text.
> 
> 2. Cadastro de Atividades:
> - Modal "Nova Atividade": nome, descrição, responsável, data de início e término planejadas.
> - Validação temporal no formulário: bloquear o salvamento se data de término for anterior à data de início.
> - Ao salvar, `inicio_linha_base` e `fim_linha_base` recebem essas datas (são a linha de base original e nunca serão alteradas). `inicio_previsto_atual` e `fim_previsto_atual` iniciam iguais à linha de base. Status inicial automático: "Em Fila".
> 
> 3. Tela "Quadro Kanban" (Usabilidade, Cores Temáticas e Layout Blindado):
> - 6 colunas visuais: "Em Fila", "Em Preparação", "Em andamento", "Bloqueada", "Concluída" e "Cancelada".
> - Cartões das atividades com leiaute blindado para que nenhuma informação vaze ou seja cortada: usar `max-w-full`, `overflow-hidden`, título com `line-clamp-2` e truncamento suave nos metadados.
> - Cores temáticas por status:
>   * Em Fila: borda lateral cinza ardósia (`border-l-4 border-l-slate-400 bg-slate-900/60`).
>   * Em Preparação: borda lateral ciano (`border-l-4 border-l-sky-400 bg-sky-950/30`).
>   * Em andamento: borda lateral azul (`border-l-4 border-l-blue-500 bg-blue-950/30`).
>   * Bloqueada: borda lateral âmbar de alerta (`border-l-4 border-l-amber-500 bg-amber-950/40`).
>   * Concluída: borda lateral verde esmeralda (`border-l-4 border-l-emerald-500 bg-emerald-950/30`).
>   * Cancelada: borda lateral rosa escuro/vermelho (`border-l-4 border-l-rose-500 bg-rose-950/30 opacity-75`).
> - Gráfico de Planejado vs. Realizado no Cartão intuitivo e de fácil compreensão:
>   * Barra dual compacta: barra superior azul clara (% Planejado linear calculado até hoje) e barra inferior verde (% Realizado atual).
>   * Badge de status do desvio: "No Prazo" (verde) ou "Atrasado X%" (vermelho/amarelo com o delta de pontos percentuais).
> - Quick Progress: no próprio cartão, botões pequenos de incremento rápido (`+10%`, `+25%`) para medição ágil. Se o usuário tiver papel 'leitor', botões e drag-and-drop ficam desabilitados.
> - Regra Crítica: "Atrasada" NÃO é status. Se (fim_previsto_atual < hoje E status não for 'Concluída' nem 'Cancelada'), renderizar badge vermelho "Atrasada" dentro do card.
> - Sincronização Automática: Ao mover para "Concluída", atualizar automaticamente `progresso_atual = 100` e inserir no histórico de progresso.
> - Modal de Justificativa com "Quick Tags" (1 toque):
>   a) Ao mover para "Bloqueada" ou "Cancelada", abrir modal com chips clicáveis de motivos frequentes: 🌧️ Chuva/Clima, 🚚 Atraso de Material, 👷 Falta de Equipe, 📐 Projeto/Cliente, 💰 Verba. Clicar em um chip já preenche o texto da justificativa.
>   b) Se a atividade já estava em "Concluída" ou "Cancelada" e for reaberta, exigir justificativa de reabertura obrigatória com chips similares.
>   c) Se o modal for cancelado, reverter a posição do cartão. Ao confirmar, salvar no `historico_alteracao`.
> - Notificações Toast com Ação "Desfazer" (Undo): toda movimentação de status ou exclusão deve exibir toast temporário (5s) com botão "Desfazer" para reverter o status anterior.
> - Empty States: colunas ou listas vazias exibem ilustração/card amigável com botão de ação direta ("Nova Atividade").
> ```

---

### 🚀 Prompt 3 — Progresso Semanal e Gráfico Comparativo
> **Objetivo:** Adicionar tela de detalhes da atividade, medição física acumulativa e curva de evolução com proteção matemática.
>
> **Copie e cole no Lovable:**
> ```text
> Implemente a tela de "Detalhes da Atividade" (aberta ao clicar em qualquer cartão do Kanban ou item de lista):
> 
> 1. Banco de Dados Supabase:
> - Tabela `atualizacao_progresso`: id uuid primary key default gen_random_uuid(), atividade_id uuid references atividades(id) on delete cascade not null, data_hora timestamp default now(), percentual numeric not null check (percentual >= 0 and percentual <= 100), observacao text.
> 
> 2. Funcionalidades na Tela de Detalhes:
> - Cabeçalho: nome da atividade, status atual com badge, responsável e exibição comparativa:
>   "Linha de Base Original: [inicio_linha_base] a [fim_linha_base]" | "Previsão Atual: [inicio_previsto_atual] a [fim_previsto_atual]".
> - Registro de Progresso: Botão "Atualizar Progresso" abrindo modal com percentual (slider ou input 0 a 100%) e observação opcional. Ao salvar:
>   a) Insere novo registro na tabela `atualizacao_progresso` (o histórico nunca é sobrescrito).
>   b) Atualiza o campo `progresso_atual` na tabela `atividades`.
> - Gráfico de Evolução (usando Recharts):
>   - Linha 1 (Planejado): cálculo linear do progresso (0% em inicio_previsto_atual até 100% em fim_previsto_atual). Salvaguarda: se fim_previsto_atual == inicio_previsto_atual, considerar 100% na data.
>   - Linha 2 (Realizado): pontos reais registrados na tabela `atualizacao_progresso`.
>   - Exibir abaixo do gráfico: "Última atualização registrada em: [data da medição mais recente]".
> - Tabela/Timeline com o histórico de medições anteriores com data, percentual e observação.
> ```

---

### 🚀 Prompt 4 — Dashboard Consolidado com Alertas, Progresso Visual e Comparativo Orçamentário
> **Objetivo:** Entregar o painel executivo da obra com visão integrada de prazos, custos, representação visual da evolução e layout responsivo de alto padrão.
>
> **Copie e cole no Lovable:**
> ```text
> Implemente a tela "Dashboard" da obra ativa, reunindo inteligência executiva de prazos, custos e alertas acionáveis:
> 
> 1. Cabeçalho Executivo de Contexto e Tipografia Responsiva:
> - Nome da obra ativa, período e badge de contagem regressiva: "Faltam X dias para a entrega" (ou em vermelho "Obra em atraso há X dias" se a data já expirou).
> - Ajuste profissional de tipografia: fontes com tamanhos responsivos usando Tailwind (`text-lg md:text-2xl font-bold tracking-tight text-white`), valores monetários e textos protegidos contra quebra indesejada (`truncate` e tooltip no hover) para garantir que nenhuma informação evada o campo ou seja suprimida em qualquer tela.
> - Badge discreto: "Modo Demonstração / Dados Fictícios" e badge do papel ativo (ex.: "Modo Leitura" caso o usuário logado seja somente leitor).
> 
> 2. Topo - Cards de Indicadores Financeiros e Descompasso:
> - Card 1: "Orçamento Previsto" (R$)
> - Card 2: "Total Gasto" (soma das despesas) com % consumido
> - Card 3: "Saldo Disponível" (Orçamento - Gasto). Se saldo < 0, badge vermelho "Estouro de Orçamento". Se Gasto >= 80%, badge amarelo "Atenção: 80% consumido".
> - Card 4 (Descompasso Físico vs. Financeiro): Comparador visual com duas barras de progresso (% Físico Realizado vs. % Orçamento Consumido). Se % Financeiro for maior que % Físico em mais de 15 pontos, exibir alerta amarelo: "Ritmo de gastos acima do avanço físico".
> 
> 3. Centro - Progresso Visual da Obra ("Casa em Construção") e Evolução por Etapa:
> - Componente Visual "Casa em Construção": Ilustração/SVG estilizado de uma residência com preenchimento progressivo em cores vibrantes de acordo com o % global concluído da obra:
>   * 0% a 15%: Fundação e Terreno
>   * 16% a 40%: Estrutura e Paredes
>   * 41% a 65%: Cobertura e Telhado
>   * 66% a 85%: Esquadrias e Instalações
>   * 86% a 100%: Revestimentos e Acabamento Final
>   * No centro da ilustração: percentual global em destaque.
> - Ao lado: painel sanfonado ou lista "Evolução por Etapa", exibindo a lista das etapas da obra com barra de progresso individual (0% a 100%) e status atual.
> 
> 4. Comparativo de Gastos por Categoria vs. Orçado:
> - Gráfico ou barras horizontais comparativas para cada categoria (Material, Mão de Obra, Equipamento, Taxas, Outros):
>   * Exibir lado a lado: "Orçado: R$ X" vs. "Gasto Realizado: R$ Y".
>   * Barra de progresso visual indicando a porcentagem consumida (`Gasto / Orçado * 100%`).
>   * Cores: verde (< 80%), amarelo (80% a 100%), vermelho (> 100% com indicador de estouro orçamentário).
> 
> 5. Distribuição do Kanban & Painel de Alertas Prioritários Acionáveis (Top 5):
> - Linha de contadores por coluna do Kanban (Em Fila, Preparação, Andamento, Bloqueada, Concluída, Cancelada).
> - Alerta Crítico Executivo: "Prazo da Obra Comprometido" (se fim_previsto_atual de qualquer atividade > obra.data_prevista_termino).
> - Alertas operacionais de Atraso, Desvio por tolerância e Dependências com risco potencial.
> - Cada alerta com botão direto "Ver Detalhes / Ação" que abre o modal da atividade para registrar ação corretiva imediatamente.
> ```

---

### 🚀 Prompt 5 — Dependências (sem Ciclos), Ações Corretivas e Replanejamento
> **Objetivo:** Fechar o ciclo operacional com prevenção de dependência circular, registro de pendências e replanejamento com validação de datas.
>
> **Copie e cole no Lovable:**
> ```text
> Finalize a aplicação implementando na tela de "Detalhes da Atividade" as seções de Dependências, Pendências/Ações Corretivas e Replanejamento:
> 
> 1. Tabela Supabase `dependencias`:
> - Schema: id uuid primary key default gen_random_uuid(), predecessora_id uuid references atividades(id) on delete cascade not null, sucessora_id uuid references atividades(id) on delete cascade not null, tipo text default 'Término-Início', check (predecessora_id != sucessora_id).
> - Na tela de detalhes da atividade, permitir selecionar uma atividade predecessora da mesma obra. No dropdown de seleção, desabilitar e não permitir selecionar a própria atividade e nem atividades que já dependam dela (evitar dependência circular direta).
> - No Dashboard, se uma predecessora estiver atrasada, exibir alerta na sucessora: "Risco Potencial: Predecessora atrasada".
> 
> 2. Tabela Supabase `acoes_corretivas`:
> - Schema: id uuid primary key default gen_random_uuid(), atividade_id uuid references atividades(id) on delete cascade not null, descricao text not null, responsavel text, prazo date, status text not null default 'Aberta' check (status in ('Aberta', 'Em Execução', 'Concluída')), criada_em timestamp default now().
> - Seção "Ações Corretivas e Pendências" nos detalhes da atividade com formulário simples (descrição, responsável, prazo) e lista com toggle para marcar como concluída.
> 
> 3. Replanejamento de Prazos:
> - Botão "Replanejar Datas" na tela de detalhes: abre modal com campos `nova_data_inicio` e `nova_data_termino` e `justificativa` (obrigatória).
> - Validação temporal: `nova_data_termino >= nova_data_inicio`. Bloquear salvamento se inválido.
> - Regra inviolável: NUNCA alterar `inicio_linha_base` nem `fim_linha_base`. Atualizar apenas `inicio_previsto_atual` e `fim_previsto_atual`.
> - Gravar no `historico_alteracao`: tipo_alteracao 'replanejamento', datas anteriores, novas datas e a justificativa preenchida.
> - Exibir na tela a lista com o histórico completo de replanejamentos da atividade.
> ```

---

---

## 🔄 Sprints de Atualização e Refinamento (Para quem já rodou os 5 Prompts no Lovable)

Se você já executou os 5 prompts iniciais e o aplicativo base está funcionando no Lovable, utilize os prompts a seguir para aplicar as **11 melhorias solicitadas**.

Você pode escolher entre duas estratégias de envio:
- **Estratégia A (Recomendada — 1 Único Prompt Consolidado):** Aplica todas as 11 alterações de uma só vez, economizando créditos da cota mensal do Lovable.
- **Estratégia B (Modular em 2 Passos):** Aplica primeiro o módulo de Acesso/Compartilhamento e PLS (Passo 1), e depois o Dashboard Visual, Kanban e Despesas/Excel (Passo 2).

---

### 🌟 Estratégia A: Prompt Mestre Consolidado (Tudo em 1 Prompt)

> **Copie e cole no chat do seu projeto existente no Lovable:**
> ```text
> Atualize nossa aplicação existente de Gestão de Obras mantendo todas as funcionalidades anteriores 100% intactas (replanejamento sem sobrescrever linha de base, dependências sem ciclo, histórico imutável de medições, Recharts e governança de justificativas), aplicando com precisão cirúrgica as 11 alterações e novos recursos a seguir:
> 
> 1. AUTENTICAÇÃO E CADASTRO (Supabase Auth):
> - Criar tela de autenticação (/login) com abas alternáveis "Entrar" e "Cadastrar-se".
> - Cadastro com Nome Completo, E-mail, Senha (mín. 6 caracteres). Login com E-mail e Senha.
> - Proteger todas as rotas internas: redirecionar para /login caso o usuário não esteja autenticado.
> - Adicionar botão discreto de Logout no rodapé da Sidebar.
> - Salvar o id do usuário logado na tabela 'obras' no campo: criado_por uuid references auth.users(id) default auth.uid().
> 
> 2. COMPARTILHAMENTO DE OBRAS COM CONTROLE DE ACESSO (RBAC):
> - Nova tabela Supabase 'obra_compartilhamentos':
>   id uuid primary key default gen_random_uuid(), obra_id uuid references obras(id) on delete cascade not null, usuario_email text not null, papel text not null check (papel in ('leitor', 'editor')), criado_em timestamp default now().
> - Em "Minhas Obras", listar as obras criadas pelo usuário logado (onde criado_por = auth.uid()) e as obras compartilhadas com seu e-mail.
> - No card da obra e no topo do Dashboard, se o usuário for o criador (Proprietário), exibir botão "Compartilhar Obra":
>   * Modal para digitar o e-mail do usuário convidado e selecionar papel: "Somente Leitor" ou "Leitor e Editor".
>   * Lista de membros já compartilhados com botão para alterar papel ou revogar o acesso.
> - Regra de Acesso:
>   * Se papel do usuário logado for 'leitor': exibir badge "Modo Leitura", e ocultar/desabilitar botões de criar/editar despesa, botões de ação e arrasto do Kanban (drag-and-drop e botões +10%/+25% desabilitados), criar atividades e replanejar datas.
>   * Se for 'editor' ou 'proprietário': permissão total de edição operacional.
> 
> 3. ORÇAMENTO DETALHADO POR ETAPAS (TABELA DA PASTA PLS DA CAIXA):
> - Nova tabela Supabase 'orcamento_etapas':
>   id uuid primary key default gen_random_uuid(), obra_id uuid references obras(id) on delete cascade not null, etapa_nome text not null, valor_previsto numeric default 0, ordem int, criado_em timestamp default now().
> - Lista oficial das 20 macroetapas da PLS da Caixa Econômica Federal:
>   1. Serviços Preliminares e Gerais, 2. Infraestrutura, 3. Supra estrutura, 4. Paredes e Painéis, 5. Esquadrias, 6. Vidros e Plásticos, 7. Coberturas, 8. Impermeabilizações, 9. Revestimentos Internos, 10. Forros, 11. Revestimentos Externos, 12. Pintura, 13. Pisos, 14. Acabamentos, 15. Inst. Elétricas e Telefônicas, 16. Instalações Hidráulicas, 17. Inst. Esgoto e Águas Pluviais, 18. Louças e Metais, 19. Complementos, 20. Outros Serviços.
> - No modal "Nova Obra", no campo "Orçamento Previsto": permitir digitar o valor global OU clicar no botão "Orçar detalhado por etapas (PLS da CAIXA)".
> - Ao clicar, abrir grade expansível com as 20 macroetapas oficiais da PLS acima, com input numérico em R$ para cada uma. Conforme o usuário preenche, recalcular automaticamente o campo "Orçamento Previsto Total" da obra pela soma das 20 etapas. Ao salvar, gravar os registros em 'orcamento_etapas'.
> 
> 4. MODELO PADRÃO DE ETAPAS BASEADO NA PLS:
> - No modal "Nova Obra", alterar o antigo checkbox de 7 etapas para: "[X] Criar com modelo padrão de 20 macroetapas da PLS".
> - Ao salvar com o checkbox marcado, inserir automaticamente na tabela 'atividades' as 20 macroetapas da lista PLS oficial com status 'Em Fila' associadas à obra criada.
> 
> 5. DASHBOARD EXECUTIVO COM TIPOGRAFIA PROFISSIONAL E RESPONSIVA:
> - Ajustar os tamanhos de fonte dos cards e cabeçalhos usando Tailwind com breakpoints fluidos (text-lg md:text-2xl font-bold tracking-tight text-white) e classes de proteção (truncate, min-w-0, overflow-hidden com tooltip no hover para valores monetários e nomes longos), garantindo que nenhuma informação evada o card ou seja cortada em qualquer resolução de tela.
> - Grid calibrado e acabamento de alto padrão executivo.
> 
> 6. PROGRESSO DA OBRA VISUAL ("CASA EM CONSTRUÇÃO") E EVOLUÇÃO POR ETAPA:
> - No Dashboard, na seção de Progresso da Obra, substituir a barra genérica por um componente visual ilustrativo interativo de uma "Casa em Construção":
>   * Ilustração estilizada em SVG/JSX cujos elementos se acendem e preenchem com cores conforme a faixa do % global concluído:
>     - 0% a 15%: Solo preparado e Fundação concluída
>     - 16% a 40%: Estrutura e Paredes erguidas
>     - 41% a 65%: Cobertura e Telhado instalados
>     - 66% a 85%: Esquadrias, Vidros e Instalações Hidráulicas/Elétricas
>     - 86% a 100%: Revestimentos, Pintura e Entrega Completa
>   * Indicador numérico central em destaque com o percentual geral concluído (ex.: "48% Concluída").
> - Ao lado da ilustração da casa, criar o painel sanfonado/lista "Evolução por Etapa": lista de todas as etapas cadastradas da obra com barra de progresso individual (0% a 100%) e badge de status.
> 
> 7. COMPARATIVO DE GASTOS POR CATEGORIA VS. ORÇADO:
> - No Dashboard, na seção de Gastos por Categoria (Material, Mão de Obra, Equipamento, Taxas, Outros):
>   * Exibir barras horizontais comparativas demonstrando lado a lado: "Orçado: R$ X" vs. "Gasto Realizado: R$ Y".
>   * Barra visual demonstrando a porcentagem consumida (Gasto / Orçado * 100%).
>   * Indicador de cores: verde (< 80%), amarelo (80% a 100%), vermelho (> 100% com badge "Estouro na Categoria").
> 
> 8. QUADRO KANBAN COM LEIAUTE BLINDADO E CORES POR STATUS:
> - No Quadro Kanban, ajustar os cartões para dimensões blindadas (max-w-full, overflow-hidden, título com line-clamp-2) para que títulos longos, datas ou responsáveis nunca vazem a borda do cartão.
> - Cores temáticas nos cartões conforme o status da coluna:
>   * Em Fila: borda lateral cinza ardósia (border-l-4 border-l-slate-400 bg-slate-900/60).
>   * Em Preparação: borda lateral ciano/sky (border-l-4 border-l-sky-400 bg-sky-950/30).
>   * Em andamento: borda lateral azul (border-l-4 border-l-blue-500 bg-blue-950/30).
>   * Bloqueada: borda lateral âmbar com badge de atenção (border-l-4 border-l-amber-500 bg-amber-950/40).
>   * Concluída: borda lateral verde esmeralda (border-l-4 border-l-emerald-500 bg-emerald-950/30).
>   * Cancelada: borda lateral rosa escuro/vermelho (border-l-4 border-l-rose-500 bg-rose-950/30 opacity-75).
> 
> 9. GRÁFICO INTUITIVO DE PLANEJADO VS. REALIZADO NO CARTÃO KANBAN:
> - No corpo do cartão, substituir o gráfico anterior por um medidor visual duplo, limpo e direto de ler:
>   * Barra superior azul suave: "Planejado: X%" (baseado no tempo transcorrido até hoje).
>   * Barra inferior verde/âmbar: "Realizado: Y%" (avanço físico real medido).
>   * Badge compacto ao lado: "No Prazo" (verde) ou "Atrasado Z%" (vermelho/amarelo com o desvio percentual).
> 
> 10. TELA DE DESPESAS AVANÇADA (QUANTIDADE, UNIDADE, FORMA DE PAGAMENTO E PARCELAMENTO):
> - Alterar a tabela 'despesas' adicionando colunas:
>   quantidade numeric, unidade_medida text, esta_paga boolean default true, forma_pagamento text default 'PIX', data_debito_vencimento date, tipo_pagamento text default 'A vista', numero_parcelas int default 1.
> - No modal "Nova Despesa":
>   * Se categoria selecionada for "Material": exibir campos adicionais "Quantidade" (input numérico) e "Unidade de Medida" (dropdown: m², m³, un, kg, saco, litro, barra, m, caixa, tonelada).
>   * Controle de pagamento: switch/toggle "Despesa Paga?" (Sim / Não).
>   * Dropdown "Forma de Pagamento": PIX, Boleto, Cartão de Crédito, Cartão de Débito, Transferência (TED), Dinheiro.
>   * Se "Não Paga" (Pendente):
>     - Campo "Data Prevista do Débito / Vencimento" (date).
>     - Seletor "Condição": "À vista" ou "Parcelado".
>     - Se "Parcelado": campo "Número de Parcelas" com cálculo automático e exibição de "Valor por Parcela (R$)".
> - Na tabela de despesas: exibir badges claros de status de pagamento ("Paga" em verde, "Pendente - Vence em DD/MM" em amarelo/vermelho), forma de pagamento e detalhes de parcelamento.
> 
> 11. EXPORTAÇÃO DE DESPESAS PARA O EXCEL:
> - Na tela de Despesas, no topo da tabela ao lado do botão "Nova Despesa", adicionar botão destacado "Exportar para Excel" (com ícone de planilha/download).
> - Ao clicar, gerar download imediato do arquivo despesas_[nome_da_obra].xlsx (ou .csv formatado em UTF-8 com BOM e separador ';' compatível nativamente com Excel), contendo todas as colunas: Data, Descrição, Categoria, Etapa Vinculada, Quantidade, Unidade, Valor (R$), Status de Pagamento, Forma de Pagamento, Data de Débito/Vencimento, Condição, Parcelas, Observações.
> ```

---

### 📦 Estratégia B: Prompts Modulares em 2 Passos (Opcional)

Caso prefira rodar em duas etapas menores:

#### 🔹 Passo 1 — Autenticação, Compartilhamento com Papéis e Orçamento PLS
```text
Na nossa aplicação de Gestão de Obras, implemente o sistema de acesso, colaboração e orçamento por etapas da Caixa:

1. Autenticação e Cadastro com Supabase Auth:
- Criar tela /login com alternância entre Login e Cadastro (Nome, E-mail, Senha).
- Proteger rotas privadas redirecionando para /login se não autenticado. Botão de Logout na Sidebar.
- Na tabela 'obras': adicionar coluna criado_por uuid references auth.users(id) default auth.uid().

2. Compartilhamento de Obras com RBAC:
- Criar tabela 'obra_compartilhamentos' (id uuid primary key default gen_random_uuid(), obra_id uuid references obras(id) on delete cascade, usuario_email text not null, papel text not null check (papel in ('leitor', 'editor')), criado_em timestamp default now()).
- O criador da obra é o Proprietário.
- Modal "Compartilhar Obra" no card da obra e no Dashboard: inserir e-mail do usuário convidado, selecionar papel ('Somente Leitor' ou 'Leitor e Editor') e gerenciar membros com acesso.
- Usuários com papel 'leitor' visualizam todas as telas com badge "Modo Leitura", mas têm botões de criação, edição, drag-and-drop e exclusão desabilitados/ocultados. Usuários 'editor' possuem permissão de escrita operacional.

3. Orçamento Detalhado por Etapas da PLS e Modelo de 20 Etapas:
- Criar tabela 'orcamento_etapas' (id uuid primary key default gen_random_uuid(), obra_id uuid references obras(id) on delete cascade, etapa_nome text not null, valor_previsto numeric default 0, ordem int).
- No modal "Nova Obra", disponibilizar opção de preencher o orçamento quebrado nas 20 macroetapas oficiais da PLS da Caixa:
  1. Serviços Preliminares e Gerais, 2. Infraestrutura, 3. Supra estrutura, 4. Paredes e Painéis, 5. Esquadrias, 6. Vidros e Plásticos, 7. Coberturas, 8. Impermeabilizações, 9. Revestimentos Internos, 10. Forros, 11. Revestimentos Externos, 12. Pintura, 13. Pisos, 14. Acabamentos, 15. Inst. Elétricas e Telefônicas, 16. Instalações Hidráulicas, 17. Inst. Esgoto e Águas Pluviais, 18. Louças e Metais, 19. Complementos, 20. Outros Serviços.
- A soma dos valores inseridos preenche automaticamente o campo "Orçamento Previsto Total" da obra.
- Checkbox "[X] Criar com modelo padrão de 20 macroetapas da PLS" no cadastro da obra: ao salvar, insere as 20 etapas na tabela 'atividades' com status 'Em Fila'.
```

#### 🔹 Passo 2 — Dashboard Visual, Kanban Aprimorado, Despesas com Materiais e Exportação Excel
```text
Finalize os aprimoramentos visuais e operacionais da aplicação:

1. Dashboard Executivo e Progresso Visual ("Casa em Construção"):
- Ajustar tipografia com Tailwind (text-lg md:text-2xl font-bold tracking-tight text-white) com truncate e tooltips para que nenhuma informação evada os cards ou seja suprimida.
- Na seção de Progresso da Obra, incluir componente visual em SVG/JSX de uma "Casa em Construção" cujos elementos se iluminam conforme a evolução geral da obra (0-15% fundação, 16-40% paredes/estrutura, 41-65% telhado, 66-85% esquadrias/instalações, 86-100% acabamento) com percentual global em destaque.
- Ao lado, incluir lista/painel "Evolução por Etapa" com barras de progresso individuais (0% a 100%) para cada macroetapa.
- Na seção financeira do Dashboard, incluir comparativo visual de "Gastos por Categoria vs. Orçado" com barras horizontais e código de cores (verde < 80%, amarelo 80-100%, vermelho > 100% estouro).

2. Quadro Kanban com Cores por Status e Gráfico Intuitivo de Planejado vs. Realizado:
- Ajustar cartões com max-w-full e line-clamp-2 no título para eliminar vazamentos de texto.
- Cores dinâmicas nos cartões por status: Em Fila (borda ardósia), Em Preparação (borda ciano/sky), Em andamento (borda azul), Bloqueada (borda âmbar), Concluída (borda verde esmeralda), Cancelada (borda rosa escuro).
- Gráfico intuitivo no cartão: barra dual com % Planejado (azul clara) vs. % Realizado (verde) e badge de status do desvio ("No Prazo" ou "Atrasado X%"). Desabilitar arrasto e botões +10%/+25% para usuários com papel 'leitor'.

3. Despesas com Quantidade/Unidade, Pagamento/Parcelamento e Exportação Excel:
- Na tabela 'despesas', adicionar colunas: quantidade numeric, unidade_medida text, esta_paga boolean default true, forma_pagamento text default 'PIX', data_debito_vencimento date, tipo_pagamento text default 'A vista', numero_parcelas int default 1.
- No modal "Nova Despesa": se categoria for "Material", exibir campos de quantidade e unidade de medida (m², m³, un, kg, saco, litro, barra, etc.); switch "Despesa Paga?" (Sim/Não); seleção de forma de pagamento (PIX, Boleto, Cartão de Crédito/Débito, TED, Dinheiro); se pendente, data de débito/vencimento e condição (à vista ou parcelado com número de parcelas e cálculo do valor de cada parcela).
- Botão "Exportar para Excel" na tela de despesas que gera e baixa arquivo Excel (.xlsx ou .csv formatado) completo com todos os dados e filtros.
```

---

## ⚡ Guia Rápido para Evitar Gastar Créditos Extras

1. **Nunca peça ajustes estéticos pequenos pelo chat:** Se um texto estiver desalinhado ou uma cor precisar de ajuste fino, use a ferramenta de edição visual do próprio Lovable ou altere diretamente no código do GitHub após exportar.
2. **Faça testes completos antes do próximo prompt:** Antes de avançar do Prompt 1 para o Prompt 2, cadastre uma obra de teste e uma despesa. Se houver algum bug sério, corrija no mesmo contexto.
3. **Se o Lovable gerar um erro de TypeScript ou compilação:** Cole apenas a mensagem de erro exata e escreva: *"Corrija apenas o erro acima sem alterar a estrutura das telas."*
4. **Exportação imediata para o GitHub:** Assim que o Bloco 5 for concluído, sincronize o repositório com o GitHub pelo botão oficial do Lovable. O projeto estará pronto para figurar no seu portfólio.
