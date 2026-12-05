# 🏗️ Canteiro — MVP Gestão de Obras

> Aplicação web para acompanhamento de obras residenciais: atividades, prazos, progresso e desvios em um painel centralizado.

[![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)](.)
[![Metodologia](https://img.shields.io/badge/metodologia-Scrum-blue)](./docs/07-backlog-e-sprints.md)
[![Plataforma](https://img.shields.io/badge/desenvolvido%20no-Lovable-purple)](https://lovable.dev)

---

## 📌 Sobre o projeto

Engenheiros e gestores de obras residenciais acompanham a execução com planilhas Excel, mensagens no WhatsApp e visitas ao canteiro — informações dispersas que dificultam identificar desvios a tempo.

Este MVP centraliza o acompanhamento de atividades, prazos e progresso em um painel único, com alertas automáticos e quadro Kanban para facilitar decisões corretivas.

**Usuário principal:** Engenheiro ou gestor de obra residencial (150–350 m²).

---

## ✨ Funcionalidades do MVP

| Funcionalidade | Status |
|---|---|
| Autenticação completa de usuários (Login e Cadastro com senha) | ⏳ Planejado |
| Compartilhamento de obras por e-mail com controle de papéis (Leitor vs. Editor) | ⏳ Planejado |
| Cadastro de obras com modelo oficial de macroetapas da PLS da Caixa (16 macroetapas) | ✅ Implementado |
| Geração automática de cronograma e distribuição orçamentária com IA (área, pavimentos e padrão) | ✅ Implementado |
| Orçamento previsto com opção de detalhamento por etapas da PLS e por categoria | ✅ Implementado |
| Dashboard Executivo BI com Fluxo de Pagamentos (Já Pago vs. A Pagar) e Última Atualização | ✅ Implementado |
| Progresso visual interativo da obra ("Casa em Construção") e evolução individual por etapa | ⏳ Planejado |
| Comparativo visual no Dashboard de Gastos por Categoria vs. Orçado (% consumido) | ⏳ Planejado |
| Quadro Kanban blindado contra vazamentos, cores temáticas por status e gráfico intuitivo | ⏳ Planejado |
| Despesas com quantidade/unidade para materiais, status pago/pendente e parcelamento | ⏳ Planejado |
| Exportação da relação de despesas para planilha Excel (.xlsx / .csv) | ⏳ Planejado |
| Atividades com linha de base imutável e validação temporal de datas (`fim >= inicio`) | ⏳ Planejado |
| Quadro Kanban (6 status com sincronia Concluída ↔ 100% e justificativa auditada) | ⏳ Planejado |
| Progresso semanal com histórico acumulativo imutável | ⏳ Planejado |
| Curva de progresso planejado vs. realizado com salvaguarda matemática | ⏳ Planejado |
| Índice de Descompasso Físico vs. Financeiro (% Físico vs. % Consumido) | ⏳ Planejado |
| Dependências entre atividades com bloqueio de ciclos diretos | ⏳ Planejado |
| Painel de alertas acionáveis (atraso, desvio, risco em cadeia e prazo da obra) | ⏳ Planejado |
| Ações corretivas e pendências vinculadas a atividades | ⏳ Planejado |
| Replanejamento transparente com histórico de alterações | ⏳ Planejado |
| Alternância entre múltiplas obras persistida em sessão (`localStorage`) | ⏳ Planejado |

---

## 🗂️ Status das atividades

O MVP adota 6 status operacionais — gerenciados via quadro Kanban:

| Status | Descrição |
|---|---|
| **Em Fila** | Status inicial automático ao criar a atividade |
| **Em Preparação** | Organização de equipe, materiais ou pré-requisitos |
| **Em andamento** | Execução iniciada |
| **Bloqueada** | Impedimento temporário — **requer justificativa (com Quick Tags de 1 toque)** |
| **Concluída** | Execução finalizada — **sincroniza automaticamente progresso para 100%** |
| **Cancelada** | Atividade descontinuada — **requer justificativa obrigatória** |

> ⚠️ **Regras de Governança & UX:**
> - **Quick Progress no Card:** Botões de incremento rápido (`+10%`, `+25%`) para medição ágil sem abrir modais.
> - **"Atrasada" não é status:** é um alerta temporal calculado dinamicamente com base nas datas e no progresso.
> - **Reabertura Auditada:** mover uma atividade já finalizada ou cancelada de volta para andamento exige justificativa registrada no histórico.
> - **Toasts com "Desfazer" (Undo):** feedback visual imediato para reversão segura de movimentações indesejadas.

---

## 🚀 Stack tecnológica

| Camada | Tecnologia |
|---|---|
| Frontend | React + TypeScript |
| UI Components | Tailwind CSS + shadcn/ui |
| Backend | Supabase (PostgreSQL) |
| Plataforma de desenvolvimento | Lovable |
| Hospedagem | Lovable (deploy automático) |

---

## 🗃️ Documentação

| Documento | Descrição |
|---|---|
| [01 — Problema e Objetivo](./docs/01-problema-e-objetivo.md) | Contexto, problema identificado e objetivos do MVP |
| [02 — Escopo e Requisitos](./docs/02-escopo-e-requisitos.md) | Requisitos funcionais (RF01–RF23) e regras de negócio |
| [03 — Processos As-Is / To-Be](./docs/03-processos-as-is-to-be.md) | Processo atual e processo futuro com regras e fluxos |
| [04 — Histórias de Usuário](./docs/04-historias-e-criterios.md) | 12 histórias de usuário com critérios de aceite |
| [05 — Telas e Navegação](./docs/05-telas-e-navegacao.md) | Arquitetura de telas e fluxo de navegação |
| [06 — Modelo de Dados](./docs/06-modelo-de-dados.md) | Entidades, campos, relacionamentos e alertas calculados |
| [10 — ERD](./docs/10-erd.md) | Diagrama de entidades e relacionamentos (Mermaid) |
| [07 — Backlog e Prompts Lovable](./docs/07-backlog-e-sprints.md) | Backlog enxuto e 5 prompts prontos para Lovable |
| [08 — Estratégia Lovable](./docs/08-estrategia-lovable.md) | Como usar o Lovable eficientemente com conta gratuita |
| [09 — Casos de Teste](./docs/09-casos-de-teste.md) | 12 casos de teste manuais alinhados às histórias de usuário |
| [11 — Definições do Projeto](./docs/11-definicoes-do-projeto.md) | Documento formal de todas as definições, regras e fórmulas |

---

## 📋 Metodologia de Desenvolvimento Ágil

O projeto foi estruturado com base no **Scrum**, organizado para viabilizar a implementação em **5 blocos modulares enxutos** (máximo de 5 a 6 interações no plano gratuito do Lovable):

```
Bloco 1 → Setup + Multi-Obras + Gestão Financeira (Orçamento e Despesas)
Bloco 2 → Atividades + Linha de Base Imutável + Quadro Kanban com Justificativa
Bloco 3 → Progresso Semanal Acumulativo + Curva de Evolução (Linear vs. Realizado)
Bloco 4 → Dashboard Consolidado + Alertas Operacionais e Teto Orçamentário
Bloco 5 → Dependências + Ações Corretivas + Replanejamento Rastreável
(Reserva) → Polimento, Testes e Exportação Oficial para o GitHub
```

Consulte [`07-backlog-e-sprints.md`](./docs/07-backlog-e-sprints.md) para os **prompts completos prontos para copiar e colar**.

---

## 🏛️ Arquitetura do projeto

```
mvp-gestao-obras/
├── README.md
├── docs/
│   ├── 01-problema-e-objetivo.md
│   ├── 02-escopo-e-requisitos.md
│   ├── 03-processos-as-is-to-be.md
│   ├── 04-historias-e-criterios.md
│   ├── 05-telas-e-navegacao.md
│   ├── 06-modelo-de-dados.md
│   ├── 07-backlog-e-sprints.md
│   ├── 08-estrategia-lovable.md
│   ├── 09-casos-de-teste.md
│   ├── 10-erd.md                ← Diagrama de Entidades e Relacionamentos (Mermaid)
│   ├── 11-definicoes-do-projeto.md ← Documento formal consolidado (Single Source of Truth)
│   └── _referencias/            ← Documentos de referência e versões anteriores
├── src/                         ← Código-fonte React + TypeScript (gerado pelo Lovable)
└── supabase/                    ← Configurações e migrations do banco
```

---

## 🔮 Evolução futura (fora do MVP)

- Cálculo automático do caminho crítico.
- Cadastro e gestão de contratos com fornecedores.
- Controle de reserva financeira por serviço com fluxo de aceite.
- Medição de progresso físico por quantidades executadas.
- Integração com sistemas de orçamento e ERP.
- Gestão documental (notas fiscais, fotos, recibos).

---

## 👤 Autor

Desenvolvido como projeto de portfólio aplicando análise de requisitos, modelagem de processos e desenvolvimento ágil com Scrum.
