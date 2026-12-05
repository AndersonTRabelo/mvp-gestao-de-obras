# Gestão de Obras — Problema e Objetivo

## 1. Contexto do projeto

O projeto propõe desenvolver um MVP de gestão de obras para apoiar engenheiros e gestores no acompanhamento da execução, dos prazos e dos custos, reunindo informações que atualmente podem estar distribuídas em diferentes ferramentas e documentos.

A proposta inicial é transformar dados operacionais em informações organizadas para identificar desvios, compreender seus impactos e direcionar ações corretivas.

## 2. Usuário principal

**Engenheiro ou gestor da obra.**

Esse profissional precisa acompanhar a execução das atividades, coordenar recursos e suprimentos, monitorar custos e prazos e tomar decisões diante de desvios do planejamento.

Outros perfis de usuário poderão ser considerados em versões futuras, após a validação das necessidades do usuário principal.

## 3. Problema identificado

O acompanhamento de uma obra envolve informações interdependentes sobre atividades, duração, mão de obra, orçamento e aquisição de materiais.

Quando essas informações não estão integradas, torna-se mais difícil:

- Estimar os custos e os prazos de execução.
- Acompanhar o avanço das etapas em relação ao planejamento.
- Identificar dependências entre atividades e consequências de atrasos.
- Avaliar oportunidades de executar atividades em paralelo ou ajustar a duração dos ciclos.
- Comparar diferentes cenários de dimensionamento da mão de obra.
- Acompanhar despesas e identificar desvios em relação ao orçamento previsto.
- Planejar aquisições para reduzir o risco de falta de materiais ou de entregas antecipadas.
- Identificar situações que podem provocar paralisações, retrabalho ou prolongamento da execução.

O problema central é a dificuldade de consolidar essas informações para acompanhar o desempenho da obra e orientar decisões oportunas.

## 4. Forma de controle atual

Conforme o levantamento inicial, o controle pode envolver:

- Planilhas do Microsoft Excel onde são descritas as etapas, um cronograma basico de estimativa de prazo na execução das atividades e uma pasta onde são armazenadas as informações das despesas obtidas ao longo da execução da obra.
Estas informações são obtidas através de:
- Notas fiscais físicas e eletrônicas.
- Recibos em papel.
- Informações e comunicações pelo WhatsApp.
O avanço físico das atividades, em geral, é obtido por:
- Fotografias e imagens do local.
- Informações e comunicações pelo WhatsApp.
- Informações passadas pela equipe de execução.
- Questionamentos ao responsável da execução.
- Visitas na obra.
O consumo de insumos e acompanhamento da prontidão e assiduidade da equipe é feito pelo contato frequente e próximo com a equipe de execução e/ou através de informações passadas pela equipe de execução e através de imagens obtidas pela camera instalada no canteiro. Ainda será necessário verificar como elas são utilizadas no processo real, quais informações são duplicadas e quais dificuldades ocorrem na consolidação dos dados.


## 5. Consequências dos problemas

As consequências identificadas são:

- Atrasos na execução.
- Gastos não previstos.
- Retrabalho.
- Paralisações por falta de insumos básicos.
- Prolongamento de atividades associado à falta de comprometimento da mão de obra com o planejamento.
- Impossibilidade de otmizar atividades em paralelo ou o dimensionamento de equipes para a execução das atividades.


## 6. Objetivo geral

Desenvolver uma aplicação que consolide informações relevantes da obra em um painel centralizado e intuitivo, permitindo acompanhar etapas, prazos, custos e desvios em relação ao planejamento, de modo a apoiar a priorização de ações corretivas e melhorias no processo de execução de obras.

## 7. Objetivos específicos iniciais

1. Organizar as etapas da obra e suas datas planejadas.
2. Permitir acompanhar o andamento e identificar atividades atrasadas ou pendentes.
3. Representar dependências entre atividades para facilitar a compreensão dos impactos na sequência executiva.
4. Comparar o planejamento com a execução registrada.
5. Disponibilizar informações básicas de orçamento como apoio ao acompanhamento.
6. Criar uma base para futuras funcionalidades de simulação de mão de obra, análise de caminho crítico e planejamento de aquisições.

Os itens 1 a 4 representam o foco funcional inicial. Os itens 5 e 6 deverão ser detalhados e priorizados durante a definição do escopo.

## 8. Critério inicial de sucesso

O MVP será considerado útil se permitir ao usuário visualizar, em um único painel, informações suficientes para identificar divergências entre o planejamento e a execução e determinar quais situações exigem atenção.

A validação deverá considerar, no mínimo:

- Visibilidade das etapas e dos respectivos prazos.
- Identificação de atividades atrasadas ou pendentes.
- Comparação entre datas planejadas e situação registrada.
- Facilidade para localizar as informações que justificam uma ação corretiva.

Metas quantitativas de sucesso ainda não foram definidas e deverão ser estabelecidas após a escolha dos cenários de validação.

## 9. Premissas e limitações

Nesta etapa, não foram definidos:

- O tipo e a dimensão da obra utilizada no MVP.
- O método de cálculo das durações das atividades.
- As regras para determinar atrasos e seus impactos.
- O nível de detalhamento das dependências entre atividades.
- A forma de cálculo do caminho crítico.
- O grau de integração entre cronograma, custos e suprimentos.
- A tecnologia de armazenamento dos dados.

Essas decisões não devem ser presumidas como requisitos já aprovados.

O MVP deverá priorizar a validação do acompanhamento de etapas e atrasos, evitando a implementação prematura de funcionalidades complexas.

## 10. Próxima etapa

Definir o escopo funcional do MVP, especificando quais informações serão cadastradas, quais cálculos serão realizados, quais indicadores serão exibidos e quais funcionalidades ficarão para versões futuras.
