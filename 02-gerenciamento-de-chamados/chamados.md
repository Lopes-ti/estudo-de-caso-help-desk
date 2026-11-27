# Gerenciamento de Chamados — TechSolutions

## 1. Objetivo

Documentar o processo de gerenciamento de incidentes e solicitações de serviços de TI da empresa TechSolutions, utilizando o GLPI como ferramenta de Service Desk.

## 2. Ferramenta utilizada

**Sistema:** GLPI  
**Finalidade:** Registro, acompanhamento, classificação e resolução de chamados de suporte técnico.

O GLPI será utilizado para centralizar as solicitações dos funcionários e permitir o acompanhamento dos atendimentos pela equipe de TI.

## 3. Processo de atendimento

O atendimento dos chamados seguirá as seguintes etapas:

1. **Abertura:** o funcionário registra o problema ou solicitação no GLPI.
2. **Classificação:** o chamado recebe uma categoria correspondente ao tipo de ocorrência.
3. **Priorização:** são avaliados o impacto e a urgência para definição da prioridade.
4. **Atribuição:** o chamado é direcionado ao profissional responsável pelo atendimento.
5. **Diagnóstico:** o técnico investiga a causa do problema e registra os acompanhamentos.
6. **Resolução:** o técnico registra a solução aplicada no chamado.
7. **Encerramento:** após a resolução, o chamado é fechado conforme o procedimento de atendimento.

## 4. Categorias de atendimento

Os chamados serão classificados de acordo com o tipo de ocorrência:

| Categoria | Exemplos |
|---|---|
| Hardware | Computador não liga, teclado com defeito |
| Software | Aplicativo não abre, sistema apresenta erro |
| Rede | Sem internet, conexão instável |
| Impressão | Impressora não imprime |
| Acesso | Problemas de autenticação e permissões |
| Segurança | Suspeita de malware ou acesso indevido |

As categorias serão cadastradas ou ajustadas no GLPI conforme a necessidade do ambiente.

## 5. Informações registradas nos chamados

Os chamados serão registrados utilizando os campos e recursos disponíveis no GLPI:

- Identificação do chamado.
- Data e horário de abertura.
- Requerente (solicitante).
- Equipamento relacionado, quando aplicável.
- Categoria.
- Descrição da ocorrência.
- Urgência e impacto.
- Prioridade.
- Técnico responsável.
- Acompanhamentos técnicos.
- Solução aplicada.
- Status do atendimento.
- Datas de resolução e fechamento.

## 6. Status dos chamados

Serão utilizados os status disponíveis no GLPI:

- Novo.
- Em atendimento (atribuído).
- Em atendimento (planejado).
- Pendente.
- Solucionado.
- Fechado.

## 7. Indicadores de atendimento

A operação acompanhará indicadores de desempenho, como:

- Quantidade de chamados recebidos.
- Quantidade de chamados solucionados.
- Tempo médio de resolução.
- Chamados pendentes.
- Chamados dentro e fora dos prazos de SLA.

## 8. Evidências e documentação

Os atendimentos realizados no GLPI serão documentados neste projeto por meio de:

- Capturas de tela dos chamados.
- Registros de diagnósticos.
- Procedimentos de resolução.
- Relatórios de atendimento.
- Exemplos de classificação e priorização.

## 9. Observações

Este projeto utiliza uma empresa fictícia para simular a rotina de um departamento de suporte técnico.

Os procedimentos serão executados e documentados em um ambiente de laboratório utilizando o GLPI.
