# 06 — Modelo de Dados

Este documento descreve o modelo conceitual de dados do MVP de Gestão de Obras. Os campos listados são uma proposta inicial para validação — não um esquema técnico definitivo.

---

## 1. Limites do MVP

### Incluído na primeira versão
- Cadastro da obra e suas configurações (alertas e tolerância).
- Cadastro de atividades com linha de base e planejamento.
- Registro de dependências entre atividades.
- Atualizações periódicas de progresso (histórico acumulativo).
- Curva planejada de progresso no modelo híbrido.
- Preservação da linha de base e histórico de alterações de datas.
- Registro de ações corretivas.
- Cálculo de alertas a partir dos dados e configurações cadastrados.

### Fora da primeira versão — evolução futura
- Cadastro e gestão de contratos.
- Controle de reservas financeiras por serviço.
- Fluxo de aceite e liberação de reservas.
- Gestão documental (notas fiscais, recibos, fotos).
- Alertas com entidade própria e histórico persistido.

---

## 2. Entidades

### Perfil / Usuário (`perfis` ou `auth.users`)
Representa a conta do usuário autenticado no sistema (engenheiro, gestor, cliente ou parceiro).

| Campo | Tipo | Notas |
|---|---|---|
| id | UUID | Chave primária (vinculada ao `auth.uid()`) |
| email | texto | Obrigatório, único |
| nome | texto | Nome do usuário para identificação e avatares |
| criado_em | datetime | Timestamp de cadastro |

---

### Obra
Representa o projeto de construção e suas configurações globais.

| Campo | Tipo | Notas |
|---|---|---|
| id | UUID | Chave primária |
| criado_por | UUID | FK → `auth.users` (identifica o proprietário da obra) |
| nome | texto | Obrigatório |
| endereco | texto | Opcional |
| data_inicio | data | — |
| data_prevista_termino | data | — |
| antecedencia_alerta_dias | inteiro | Janela para alerta de início próximo (padrão: 5 dias) |
| tolerancia_desvio_progresso | decimal | Limite percentual de desvio (padrão: 10%) |
| aviso_parcela_dias | inteiro | Antecedência para aviso de vencimento de parcela (padrão: 3 dias) |
| area_construida_m2 | decimal | Área construída total em m² (para estimativa com IA) |
| pavimentos | inteiro | Quantidade de pavimentos (padrão: 1) |
| padrao_acabamento | texto | Padrão de acabamento (ex.: Popular, Médio, Alto) |
| orcamento_previsto | decimal | Valor monetário previsto para a obra (R$) |

---

### Compartilhamento de Obra (`obra_compartilhamentos`)
Permite ao criador da obra compartilhar o acesso com outros usuários cadastrados com controle de perfil.

| Campo | Tipo | Notas |
|---|---|---|
| id | UUID | Chave primária |
| obra_id | UUID | FK → Obra (`ON DELETE CASCADE`) |
| usuario_email | texto | E-mail do usuário convidado |
| usuario_id | UUID | FK opcional → `auth.users` (vinculado após aceite/registro) |
| papel | enum/texto | `leitor` (somente visualização) ou `editor` (leitura e edição) |
| criado_em | datetime | Timestamp do compartilhamento |

---

### Orçamento por Etapa (`orcamento_etapas`)
Guarda a discriminação orçamentária detalhada por etapa da obra baseada na tabela oficial da PLS da Caixa.

| Campo | Tipo | Notas |
|---|---|---|
| id | UUID | Chave primária |
| obra_id | UUID | FK → Obra (`ON DELETE CASCADE`) |
| etapa_nome | texto | Nome oficial da macroetapa da PLS |
| valor_previsto | decimal | Valor orçado para a etapa (R$ >= 0) |
| ordem | inteiro | Sequência de exibição (1 a 20) |
| criado_em | datetime | Timestamp |

---

### Despesa
Representa um custo ou gasto realizado na obra, com dados de controle de materiais, pagamento e parcelamento.

| Campo | Tipo | Notas |
|---|---|---|
| id | UUID | Chave primária |
| obra_id | UUID | FK → Obra (`ON DELETE CASCADE`) |
| atividade_id | UUID | FK → Atividade (`ON DELETE SET NULL`, opcional) |
| descricao | texto | Obrigatório — identificação do gasto |
| categoria | enum/texto | Obrigatório — Material, Mão de Obra, Equipamento, Taxas, Outros |
| valor | decimal | Obrigatório — estritamente positivo (> 0) |
| data_despesa | data | Obrigatório — data da despesa/pagamento |
| quantidade | decimal | Quantidade adquirida (obrigatório se categoria = Material) |
| unidade_medida | texto | Unidade de medida (m², m³, un, kg, saco, litro, barra, etc.) |
| esta_paga | boolean | Flag de liquidação: `true` (paga) ou `false` (pendente) |
| forma_pagamento | texto | PIX, Boleto, Cartão de Crédito, Cartão de Débito, TED, Dinheiro |
| data_debito_vencimento | data | Data do débito/vencimento quando `esta_paga = false` |
| tipo_pagamento | texto | `A vista` ou `Parcelado` (quando pendente) |
| numero_parcelas | inteiro | Quantidade de parcelas (se parcelado) |
| observacao | texto | Opcional |
| criada_em | datetime | Timestamp de criação |

---

### Atividade
Representa uma etapa ou serviço a executar dentro de uma obra.

| Campo | Tipo | Notas |
|---|---|---|
| id | UUID | Chave primária |
| obra_id | UUID | FK → Obra |
| nome | texto | Obrigatório |
| descricao | texto | Opcional |
| responsavel | texto | Nome/texto na primeira versão |
| inicio_linha_base | data | Imutável após o cadastro |
| fim_linha_base | data | Imutável após o cadastro |
| inicio_previsto_atual | data | Atualizado em replanejamentos |
| fim_previsto_atual | data | Atualizado em replanejamentos |
| status | enum | Ver seção 4 |
| progresso_atual | decimal | Conveniência — sincronizado com o registro mais recente de Atualização de Progresso |
| ultima_atualizacao_progresso | datetime | Exibida junto aos alertas para avaliar atualidade da informação |

> A linha de base não pode ser sobrescrita. Replanejamentos atualizam apenas os campos de previsão atual e geram um registro no Histórico de Alterações.

---

### Dependência
Representa a relação de predecessão entre atividades.

| Campo | Tipo | Notas |
|---|---|---|
| id | UUID | Chave primária |
| atividade_predecessora_id | UUID | FK → Atividade |
| atividade_sucessora_id | UUID | FK → Atividade |
| tipo_dependencia | texto | Padrão: Término–Início |
| observacao | texto | Opcional |

> Um único registro representa a relação completa — não dois registros separados. A implementação deve impedir que uma atividade dependa de si mesma e detectar ciclos de dependência.

---

### Atualização de Progresso
Mantém o histórico acumulativo do avanço informado para cada atividade.

| Campo | Tipo | Notas |
|---|---|---|
| id | UUID | Chave primária |
| atividade_id | UUID | FK → Atividade |
| data_atualizacao | data | — |
| percentual_realizado | decimal | 0–100 |
| observacao | texto | Opcional |
| registrado_por | texto | Nome/texto na primeira versão |

> Cada atualização gera um novo registro. O registro anterior não é substituído.

---

### Ponto da Curva Planejada
Permite o modelo híbrido de curva de progresso (linear padrão + ajuste manual).

| Campo | Tipo | Notas |
|---|---|---|
| id | UUID | Chave primária |
| atividade_id | UUID | FK → Atividade |
| data_referencia | data | — |
| percentual_planejado | decimal | 0–100 |
| origem | enum | `linear` ou `manual` |

---

### Histórico de Alterações
Entidade unificada que registra qualquer mudança relevante na atividade: mudança de status, replanejamento de datas, ou qualquer outra informação que precise de rastreabilidade.

| Campo | Tipo | Notas |
|---|---|---|
| id | UUID | Chave primária |
| atividade_id | UUID | FK → Atividade |
| data_hora | datetime | Data e hora da alteração |
| tipo_alteracao | texto | Ex.: `status`, `datas_previstas`, `responsavel` |
| valor_anterior | texto | Valor antes da alteração (como texto) |
| valor_novo | texto | Novo valor (como texto) |
| justificativa | texto | Obrigatório para mudanças para Bloqueada e Cancelada; opcional nos demais casos |

> Esta entidade substitui os antigos Histórico de Alterações de Datas e Histórico de Status em uma única tabela genérica. `valor_anterior` e `valor_novo` são texto para aceitar qualquer tipo de dado; na implementação, o campo `tipo_alteracao` identifica o que foi alterado.

---

### Histórico de Status

> **Nota:** Na modelagem reconciliada com o ERD (ver [`10-erd.md`](./10-erd.md)), o Histórico de Status foi unificado com o Histórico de Alterações em uma única entidade genérica usando o campo `tipo_alteracao = 'status'`. Isso simplifica o banco de dados sem perder rastreabilidade.

### Ação Corretiva
Registra a resposta a um desvio identificado em uma atividade.

| Campo | Tipo | Notas |
|---|---|---|
| id | UUID | Chave primária |
| atividade_id | UUID | FK → Atividade |
| causa | texto | — |
| acao_definida | texto | — |
| responsavel | texto | — |
| prazo | data | — |
| status_acao | texto | Ex.: Aberta, Em execução, Concluída |
| resultado | texto | Opcional |

---

## 3. Relacionamentos

```
Usuario (auth.users) ──< Obra (criado_por)
Usuario (auth.users) ──< ObraCompartilhamento

Obra ──< ObraCompartilhamento (ON DELETE CASCADE)
Obra ──< OrcamentoEtapa (ON DELETE CASCADE)
Obra ──< Despesa (ON DELETE CASCADE)
Obra ──< Atividade (ON DELETE CASCADE)
             ──< Atualização de Progresso (ON DELETE CASCADE)
             ──< Ponto da Curva Planejada (ON DELETE CASCADE)
             ──< Histórico de Alterações (ON DELETE CASCADE)
             ──< Ação Corretiva (ON DELETE CASCADE)
             ──< Despesa (ON DELETE SET NULL, vínculo opcional)

Atividade >──< Atividade  (via Dependência)
```

- Um usuário pode ser proprietário de várias obras e ter acesso a obras compartilhadas como leitor ou editor.
- Uma obra possui muitas atividades, orçamentos por etapa (PLS), despesas e membros compartilhados.
- Uma atividade pode ter muitas atualizações de progresso, pontos de curva, registros de histórico e ações corretivas.
- Uma atividade pode depender de outras e ser predecessora de outras — relação representada pela entidade Dependência.
- As 20 macroetapas oficiais da PLS são:
  1. Serviços Preliminares e Gerais, 2. Infraestrutura, 3. Supra estrutura, 4. Paredes e Painéis, 5. Esquadrias, 6. Vidros e Plásticos, 7. Coberturas, 8. Impermeabilizações, 9. Revestimentos Internos, 10. Forros, 11. Revestimentos Externos, 12. Pintura, 13. Pisos, 14. Acabamentos, 15. Inst. Elétricas e Telefônicas, 16. Instalações Hidráulicas, 17. Inst. Esgoto e Águas Pluviais, 18. Louças e Metais, 19. Complementos, 20. Outros Serviços.

---

## 4. Status das atividades

| Status | Status inicial? | Justificativa obrigatória? | Significado |
|---|---|---|---|
| Em Fila | ✅ Sim | Não | Atividade criada; aguarda preparação ou início |
| Em Preparação | Não | Não | Em organização de equipe, materiais ou pré-requisitos |
| Em andamento | Não | Não | Execução iniciada e não concluída |
| Bloqueada | Não | ✅ Sim | Impedimento temporário (falta de material, equipe, pré-requisito) |
| Concluída | Não | Não | Execução finalizada |
| Cancelada | Não | ✅ Sim | Atividade deixou de ser executada |

> **Atrasada não é um status.** É um alerta calculado com base nas datas e no progresso, exibido independentemente do status atual. Uma atividade pode estar **Em andamento** e **Atrasada** simultaneamente.

---

## 5. Alertas calculados (sem entidade própria no MVP)

| Alerta | Condição de disparo |
|---|---|
| Atividade atrasada | Data de término prevista atual < hoje e status ≠ Concluída e ≠ Cancelada |
| Progresso abaixo do planejado | (% planejado − % realizado) > tolerância configurada na obra |
| Dependência potencialmente impactada | Predecessora está atrasada e há sucessoras cadastradas |
| Início próximo sem pré-requisitos | Início previsto ≤ hoje + antecedência configurada e há pré-requisitos não atendidos |

> Os alertas são calculados dinamicamente a partir dos dados registrados. A data da última atualização de progresso deve ser exibida junto ao alerta para apoiar a avaliação da atualidade da informação.

---

## 6. Decisões em aberto

| Questão | Impacto |
|---|---|
| Valor padrão inicial da tolerância de desvio | Configuração da obra |
| Transições de status permitidas | Regras de negócio e UX |
| Responsável: usuário do sistema ou texto livre | Autenticação e perfis |
| Atividades com início ou término real registrado | Campo adicional em Atividade |
| Como tratar reabertura de atividades concluídas ou canceladas | Regra de negócio |
| Histórico de alertas em versão futura | Entidade nova |

---

## 7. Próxima etapa

O diagrama de entidades e relacionamentos (ERD) já foi produzido — consulte [`10-erd.md`](./10-erd.md) para o diagrama Mermaid completo, as notas por entidade e a tabela de decisões de modelagem a validar na implementação.
