# 08 — Estratégia de Desenvolvimento no Lovable

Este documento orienta como usar o Lovable de forma eficiente para desenvolver o MVP de Gestão de Obras dentro das limitações de uma conta gratuita.

---

## O que é o Lovable

[Lovable](https://lovable.dev) é uma plataforma de desenvolvimento assistido por IA que gera aplicações web React com Supabase (banco de dados + autenticação) a partir de prompts em linguagem natural. Cada mensagem enviada consome uma interação da cota.

---

## Limitações da conta gratuita

- Número fixo de mensagens/interações por mês.
- Projeto hospedado publicamente no domínio do Lovable (suficiente para portfólio).
- Banco de dados Supabase gratuito associado ao projeto.
- Sem domínio personalizado na conta gratuita.

---

## Princípios de uso eficiente

### 1. Um prompt = uma funcionalidade completa
Nunca peça metade de uma funcionalidade. Descreva tudo que a feature precisa fazer — incluindo validações, regras de negócio e comportamento de borda — em uma única mensagem.

**❌ Ineficiente:**
> Crie o formulário de atividade.

> (próximo prompt) Adicione validação ao formulário.

> (próximo prompt) Salve no banco de dados.

**✅ Eficiente:**
> Crie o formulário de cadastro de atividade com os campos: nome (obrigatório), descrição (opcional), responsável (texto), data de início da linha de base, data de término da linha de base. Ao salvar, a data de início prevista atual e a data de término prevista atual devem ser inicializadas com os mesmos valores da linha de base. O status inicial deve ser definido automaticamente como "Em Fila". Exibir mensagem de erro se o nome não for preenchido ou se a data de término for anterior à data de início.

---

### 2. Inclua as regras de negócio no prompt
O Lovable não conhece as regras específicas do seu produto. Qualquer regra omitida precisará de uma interação extra para ser corrigida.

**Regras críticas a sempre mencionar:**
- Justificativa obrigatória para status **Bloqueada** e **Cancelada**.
- Linha de base **imutável** — replanejamento só atualiza previsão atual.
- Progresso acumulativo — cada registro é novo, não substitui o anterior.
- **Atrasada é alerta calculado**, não status selecionável.

---

### 3. Descreva o modelo de dados junto com a tela
O Lovable cria as tabelas do Supabase automaticamente. Ao pedir uma funcionalidade, inclua os campos que precisam ser persistidos.

**Exemplo:**
> ... Salvar no Supabase nas tabelas: `atividades` (id, obra_id, nome, descricao, responsavel, inicio_linha_base, termino_linha_base, inicio_previsto_atual, termino_previsto_atual, status) e `historico_status` (id, atividade_id, status_anterior, status_novo, data_hora_alteracao, justificativa).

---

### 4. Corrija com precisão cirúrgica
Quando algo estiver errado, descreva exatamente o que mudar — não peça para refazer a tela toda.

**❌ Desperdiça interação:**
> Refaça o Kanban.

**✅ Cirúrgico:**
> No Kanban, o badge "Atrasada" está aparecendo em atividades com status "Concluída". Corrija a condição: o badge deve aparecer apenas quando a data de término prevista atual for anterior a hoje E o status não for "Concluída" nem "Cancelada".

---

### 5. Peça explicação antes de mudar o que funciona
Se uma feature está correta, não a inclua em prompts futuros. Sempre contextualize o que já existe e diga o que quer adicionar/mudar.

---

---

## Sequência em 5 Blocos (Plano Gratuito)

Para viabilizar a criação na conta gratuita do Lovable, o desenvolvimento foi consolidado em **5 blocos temáticos** (1 prompt estruturado por bloco), documentados com prompts prontos para copiar e colar em [`07-backlog-e-sprints.md`](./07-backlog-e-sprints.md):

1. **Bloco 1 (Setup + Obras + Despesas):** layout moderno com tema escuro, cadastro de obras com orçamento previsto e módulo de despesas por categoria com validações.
2. **Bloco 2 (Atividades + Linha de Base + Kanban):** cadastro com linha de base imutável, quadro Kanban de 6 colunas, drag-and-drop e modal de justificativa obrigatória para Bloqueada/Cancelada.
3. **Bloco 3 (Progresso Semanal + Gráfico):** medição física acumulativa imutável, comparação com curva linear planejada e histórico.
4. **Bloco 4 (Dashboard + Alertas + Finanças):** cards financeiros destacados (Orçamento, Gasto, Saldo com cores de alerta), contadores do Kanban e alertas dinâmicos de atraso e impacto.
5. **Bloco 5 (Dependências + Ações Corretivas + Replanejamento):** cadeia de predecessoras, registro de pendências com prazos e replanejamento sem sobrescrever a linha de base original.

### Checklist antes de enviar cada prompt

- [ ] A funcionalidade está completamente descrita (campos do Supabase, validações, regras de bloqueio)?
- [ ] As regras críticas (justificativa obrigatória, linha de base imutável, alertas calculados) estão explícitas?
- [ ] Testei a entrega do prompt anterior antes de avançar para a próxima etapa?
- [ ] Evitei pedir correções visuais triviais via chat (fazendo-as no editor visual ou no código exportado)?

---

## Stack técnica gerada pelo Lovable

| Camada | Tecnologia |
|---|---|
| Frontend | React + TypeScript |
| Estilização | Tailwind CSS + shadcn/ui |
| Backend | Supabase (PostgreSQL + API REST) |
| Autenticação | Supabase Auth (opcional no MVP) |
| Hospedagem | Lovable (deploy automático) |
| Repositório | GitHub (export disponível no Lovable) |

---

## Exportar para o GitHub

O Lovable permite exportar o código-fonte para um repositório GitHub:

1. No projeto Lovable, acesse **Settings → GitHub**.
2. Conecte sua conta GitHub.
3. Escolha um repositório novo ou existente.
4. O código é sincronizado automaticamente a cada mudança.

> Isso garante que o projeto fique no seu portfólio mesmo após o período da conta gratuita.

---

## Estrutura de pastas esperada no GitHub

```
mvp-gestao-obras/
├── README.md               ← Apresentação do portfólio
├── docs/                   ← Documentação do produto
│   ├── 01-problema-e-objetivo.md
│   ├── 02-escopo-e-requisitos.md
│   ├── 03-processos-as-is-to-be.md
│   ├── 04-historias-e-criterios.md
│   ├── 05-telas-e-navegacao.md
│   ├── 06-modelo-de-dados.md
│   ├── 07-backlog-e-sprints.md
│   ├── 08-estrategia-lovable.md
│   ├── 09-casos-de-teste.md
│   ├── 10-erd.md
│   ├── 11-definicoes-do-projeto.md
│   └── _referencias/
│       ├── 04-mapeamento-processo-to-be-v2.md
│       └── 05-modelo-de-dados-v3.md
├── src/                    ← Código-fonte (gerado pelo Lovable)
├── supabase/               ← Migrations e configurações do banco
└── ...
```

---

## Referências

- [Lovable — Documentação oficial](https://docs.lovable.dev)
- [Supabase — Documentação](https://supabase.com/docs)
- [shadcn/ui — Componentes](https://ui.shadcn.com)
