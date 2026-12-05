# 10 — Diagrama de Entidades e Relacionamentos (ERD)

MVP de Gestão de Obras — modelo conceitual de dados antes da implementação do banco.

---

## 1. Objetivo

Representar como os principais dados do MVP se relacionam antes da implementação do banco de dados. O modelo prioriza acompanhamento de atividades, progresso, dependências, alertas e histórico de alterações.

---

## 2. Diagrama

```mermaid
erDiagram
    USUARIO ||--o{ OBRA : cria_e_possui
    USUARIO ||--o{ OBRA_COMPARTILHAMENTO : recebe_compartilhamento
    OBRA ||--o{ OBRA_COMPARTILHAMENTO : compartilhada_com
    OBRA ||--o{ ORCAMENTO_ETAPA : desdobra_etapas_pls
    OBRA ||--o{ ATIVIDADE : possui
    OBRA ||--o{ DESPESA : registra
    ATIVIDADE ||--o{ DESPESA : vincula_opcional
    ATIVIDADE ||--o{ DEPENDENCIA : predecessora_ou_sucessora
    ATIVIDADE ||--o{ ATUALIZACAO_PROGRESSO : recebe
    ATIVIDADE ||--o{ PONTO_CURVA_PLANEJADA : possui
    ATIVIDADE ||--o{ HISTORICO_ALTERACAO : registra
    ATIVIDADE ||--o{ ACAO_CORRETIVA : pode_gerar

    USUARIO {
        uuid id PK
        string email
        string nome
        datetime criado_em
    }

    OBRA {
        uuid id PK
        uuid criado_por FK
        string nome
        string endereco_opcional
        date data_inicio
        date data_prevista_termino
        int antecedencia_alerta_dias
        decimal tolerancia_desvio_progresso
        decimal orcamento_previsto
    }

    OBRA_COMPARTILHAMENTO {
        uuid id PK
        uuid obra_id FK
        string usuario_email
        uuid usuario_id_opcional FK
        string papel
        datetime criado_em
    }

    ORCAMENTO_ETAPA {
        uuid id PK
        uuid obra_id FK
        string etapa_nome
        decimal valor_previsto
        int ordem
        datetime criado_em
    }

    DESPESA {
        uuid id PK
        uuid obra_id FK
        uuid atividade_id_opcional FK
        string descricao
        string categoria
        decimal valor
        date data_despesa
        decimal quantidade_opcional
        string unidade_medida_opcional
        boolean esta_paga
        string forma_pagamento
        date data_debito_vencimento_opcional
        string tipo_pagamento_opcional
        int numero_parcelas_opcional
        string observacao_opcional
        datetime criada_em
    }

    ATIVIDADE {
        uuid id PK
        uuid obra_id FK
        string nome
        string descricao_opcional
        string responsavel_opcional
        date inicio_linha_base
        date fim_linha_base
        date inicio_previsto_atual
        date fim_previsto_atual
        string status
        decimal progresso_atual
        datetime ultima_atualizacao_progresso
    }

    DEPENDENCIA {
        uuid id PK
        uuid atividade_predecessora_id FK
        uuid atividade_sucessora_id FK
        string tipo
        string observacao_opcional
    }

    ATUALIZACAO_PROGRESSO {
        uuid id PK
        uuid atividade_id FK
        datetime data_hora
        decimal percentual
        string observacao_opcional
    }

    PONTO_CURVA_PLANEJADA {
        uuid id PK
        uuid atividade_id FK
        date data_referencia
        decimal percentual_planejado
        string origem
    }

    HISTORICO_ALTERACAO {
        uuid id PK
        uuid atividade_id FK
        datetime data_hora
        string tipo_alteracao
        string valor_anterior
        string valor_novo
        string justificativa_opcional
    }

    ACAO_CORRETIVA {
        uuid id PK
        uuid atividade_id FK
        string descricao
        string responsavel_opcional
        date prazo_opcional
        string status
        datetime criada_em
    }
```

---

## 3. Notas sobre o diagrama

### USUARIO
- Representa o usuário autenticado via Supabase Auth (`auth.users`). Possui `id`, `email`, `nome` e data de cadastro. Permite isolamento de dados e governança de acessos.

### OBRA
- `criado_por`: FK vinculada ao usuário proprietário que criou a obra.
- `data_prevista_termino` e os campos de configuração (`antecedencia_alerta_dias`, `tolerancia_desvio_progresso`, `orcamento_previsto`) foram adicionados ao ERD para refletir as regras de negócio definidas no processo To-Be e no MVP.
- `orcamento_previsto`: valor monetário total planejado para a obra (R$), alimentado diretamente ou calculado pela soma das 20 etapas da PLS.

### OBRA_COMPARTILHAMENTO
- Permite ao criador compartilhar sua obra com outros usuários cadastrados.
- `papel`: define as permissões como `leitor` (somente visualização dos painéis) ou `editor` (leitura, lançamento de despesas e atualizações operacionais).

### ORCAMENTO_ETAPA
- Discrimina o orçamento previsto individualizado para as 20 macroetapas oficiais da tabela PLS da Caixa Econômica Federal.
- A soma dos valores previstos das etapas totaliza automaticamente o `orcamento_previsto` da obra.

### DESPESA
- Registra cada gasto ou custo incorrido na obra, com `descricao`, `categoria`, `valor` (> 0), `data_despesa` e `observacao_opcional`.
- `quantidade_opcional` e `unidade_medida_opcional`: preenchimento para insumos da categoria 'Material' (ex.: m², kg, sacos, un).
- `esta_paga`: flag indicando se a despesa foi liquidada (`true`) ou está pendente (`false`).
- `forma_pagamento`: modalidade financeira (PIX, Boleto, Cartão de Crédito/Débito, TED, Dinheiro).
- `data_debito_vencimento_opcional`, `tipo_pagamento_opcional` e `numero_parcelas_opcional`: controle de despesas não pagas (à vista vs. parcelado).
- `atividade_id_opcional`: permite opcionalmente associar o gasto a uma etapa/atividade específica da obra (`ON DELETE SET NULL`).

### ATIVIDADE
- `progresso_atual` é um campo de conveniência para consulta rápida, sincronizado com o `percentual` do registro mais recente de `ATUALIZACAO_PROGRESSO`.
- `ultima_atualizacao_progresso` é exibido junto aos alertas para que o usuário avalie a atualidade da informação.
- `status` aceita os valores: **Em Fila**, **Em Preparação**, **Em andamento**, **Bloqueada**, **Concluída**, **Cancelada**.

### DEPENDENCIA
- Liga uma atividade predecessora a uma sucessora. Um único registro representa a relação — não dois registros separados.
- Validações importantes na implementação: impedir que uma atividade dependa de si mesma; detectar e bloquear ciclos de dependência.
- `tipo`: na primeira versão, o tipo padrão é **Término–Início** (a sucessora começa após o término da predecessora).

### ATUALIZACAO_PROGRESSO
- Cada registro é imutável — o histórico nunca é substituído, apenas acrescido.
- O `percentual` mais recente alimenta o campo `progresso_atual` da atividade.

### PONTO_CURVA_PLANEJADA
- `origem` aceita dois valores: `linear` (calculado automaticamente) ou `manual` (ajuste feito pelo usuário).
- Pontos com origem `linear` podem ser recalculados quando as datas previstas atuais mudarem.

### HISTORICO_ALTERACAO
- Entidade unificada que registra qualquer alteração relevante na atividade: mudança de status, replanejamento de datas, ou outra informação que precise de rastreabilidade.
- `tipo_alteracao`: ex. `status`, `datas_previstas`, `responsavel`.
- `valor_anterior` e `valor_novo` são texto para aceitar qualquer tipo de dado. Na implementação, é recomendável também registrar o nome do campo alterado (pode ser o próprio `tipo_alteracao`).
- Mudanças para **Bloqueada** ou **Cancelada** exigem `justificativa_opcional` preenchida — a validação é feita na aplicação antes de salvar.

### ACAO_CORRETIVA
- `descricao` consolida a causa e a ação definida em um único campo no ERD. A implementação pode optar por separá-los em `causa` e `acao_definida` para maior estrutura.
- `status` da ação: ex. **Aberta**, **Em execução**, **Concluída**.
- Uma atividade pode ter várias ações corretivas ao longo do tempo.

---

## 4. Regras importantes do modelo

1. **Integridade Referencial com Cascade Delete:** Todas as chaves estrangeiras (`obra_id` em `ATIVIDADE` e `DESPESA`, e `atividade_id` em tabelas filhas) utilizam `ON DELETE CASCADE` para evitar violações de chave estrangeira ao excluir obras ou atividades.
2. **Validação Temporal de Datas:** Todo registro de datas deve satisfazer a restrição `fim >= inicio` (`fim_linha_base >= inicio_linha_base` e `fim_previsto_atual >= inicio_previsto_atual`).
3. Uma obra pode possuir várias atividades; cada atividade pertence a uma única obra.
4. Toda atividade é criada com status **Em Fila**.
5. Status operacionais: **Em Fila**, **Em Preparação**, **Em andamento**, **Bloqueada**, **Concluída** e **Cancelada**.
6. **Atrasada é um alerta calculado**, não um status operacional — não aparece como coluna no Kanban nem como opção de seleção.
7. Mudanças de status podem ser feitas arrastando o cartão entre colunas ou pelo menu do cartão.
8. Ao mudar o status para **Bloqueada** ou **Cancelada**, a justificativa é obrigatória e deve ser registrada no `HISTORICO_ALTERACAO`.
9. As datas da linha de base (`inicio_linha_base`, `fim_linha_base`) são preservadas. Replanejamentos atualizam apenas as datas previstas atuais e são registrados no `HISTORICO_ALTERACAO`.
10. As atualizações de progresso são registros históricos acumulativos; a atividade mantém também o `progresso_atual` para consulta rápida.
11. **Dependências sem ciclo:** Uma atividade não pode depender de si mesma e dependências circulares diretas são bloqueadas. O MVP sinaliza sucessoras potencialmente impactadas quando a predecessora está atrasada.
12. O progresso geral da obra ignora atividades canceladas e trata casos de obras sem atividades cadastradas ($0\%$).
13. Alertas de progresso abaixo do planejado e antecedência de início usam configurações definidas por obra.

---

## 5. Decisões de modelagem a validar na implementação

| Questão | Impacto |
|---|---|
| `responsavel_opcional` como texto simples vs. entidade de usuário | Autenticação, perfis e permissões em versão futura |
| `valor_anterior` / `valor_novo` como texto vs. campos tipados | Facilidade de consulta e filtragem do histórico |
| `descricao` vs. campos separados `causa` + `acao_definida` em Ação Corretiva | Estrutura de dado e UX do formulário |
| Validação de ciclos de dependência | Pode ser simples (bloquear imediatamente) ou assíncrona |
| Valor padrão da `tolerancia_desvio_progresso` | A definir na implementação; deve ser configurável |
| Transições de status permitidas (ex.: pode voltar de Concluída?) | Regra de negócio a confirmar |

---

## 6. Referências

- [06 — Modelo de Dados](./06-modelo-de-dados.md) — descrição detalhada de cada entidade e campo.
- [04 — Histórias de Usuário](./04-historias-e-criterios.md) — US que originaram as entidades.
- [03 — Processos As-Is / To-Be](./03-processos-as-is-to-be.md) — regras de negócio que guiaram a modelagem.
